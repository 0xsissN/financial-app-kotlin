# PersonalFinance — Development Rules

> Project-wide engineering and product rules for contributors and AI coding assistants.
>
> **Stack:** Kotlin Multiplatform (Android + iOS), Compose Multiplatform, MVVM, Clean Architecture principles, Room, Koin, Supabase Auth + PostgreSQL, and Ktor / Supabase Kotlin client.
>
> **Goal:** A beautiful, private, offline-first personal finance app for one owner, with reliable cloud recovery when moving to a new phone.

## 1. Principles and priorities

1. **Financial correctness first.** Never sacrifice accurate balances or transaction history for UI convenience.
2. **Offline-first, always.** Viewing balances, entering movements, and generating reports must work without internet.
3. **Local database drives the UI.** Read observable data from Room, not directly from Supabase screens.
4. **Cloud is for recovery and optional sync.** Remote synchronization must never block local financial operations.
5. **One owner, multiple accounts.** Do not add team roles, organizational permissions, or multi-tenant UI flows. Retain `user_id` in cloud tables for security.
6. **Android and iOS compatibility.** Share code in `commonMain` where practical; isolate platform-specific implementations.
7. **Keep it simple.** Start with one shared Gradle module and feature-oriented packages. Add complexity only for an actual requirement.
8. **Never assume sync is a backup.** Design for recoverable, versioned backups and a tested restore path.

## 2. Approved technology decisions

| Concern | Rule |
| --- | --- |
| Languages | Kotlin for shared/domain/mobile application code |
| Mobile UI | Compose Multiplatform; shared UI where possible |
| Presentation | MVVM, unidirectional data flow, `StateFlow` for screen state |
| Concurrency | Kotlin Coroutines and `Flow`; no blocking I/O on UI thread |
| Dependency injection | Koin for shared Kotlin Multiplatform dependencies |
| Local persistence | Room Multiplatform (SQLite) |
| Cloud | Supabase PostgreSQL and Supabase Auth |
| Networking | Ktor with compatible platform engines; Supabase Kotlin client where suitable |
| Background work | Platform-specific scheduling; Android WorkManager and appropriate iOS mechanisms |
| Code versioning | Git + GitHub; no private financial data or credentials in the repo |
| Documentation | Markdown under `docs/` |

Do not introduce ASP.NET Core, Firebase, a transfer feature, or a new storage layer without an explicit product decision.

### Layer boundaries

- **`feature/` (presentation):** Compose screens, small UI components, ViewModels, immutable UI states, events. No SQL, database access, or direct Supabase calls.
- **`domain/`:** Pure models, repository contracts, use cases, validation, and finance calculations. Avoid framework/UI/database dependencies.
- **`data/`:** Implement repository contracts; coordinate Room and Supabase; define local entities, remote DTOs, and explicit mappers.
- **`core/`:** Shared infrastructure only. Do not place arbitrary business features in `core`.
- **`androidMain` / `iosMain`:** Platform APIs, secure storage integration, database builders, schedulers, and platform-specific behavior.

**Expected path for a write:** `Compose Screen → ViewModel → Use Case → Repository → Room → Pending Sync → Supabase`.

**Expected path for a read:** `Room Flow → Repository → Use Case (if needed) → ViewModel StateFlow → Compose Screen`.

## 3. Kotlin and Compose coding conventions

1. Follow Kotlin naming conventions: `PascalCase` for classes, `camelCase` for properties/functions, clear feature-oriented names.
2. Prefer immutable `data class` models and `val`; use `var` only when necessary.
3. Use sealed types/enums for finite states. Avoid fragile magic strings in domain code.
4. Prefer constructor injection. Do not instantiate repositories, databases, or clients inside Composable functions.
5. ViewModels expose read-only `StateFlow<UiState>`; keep mutable state private.
6. Composables render state and emit actions. Do not perform business calculations or network requests from rendering code.
7. Keep one clear responsibility per class/use case; avoid interfaces and wrappers that add no value.
8. Handle loading, empty, success, error, and offline states explicitly.
9. Use Kotlin serialization for API models; do not leak API DTOs into the UI.
10. Never log passwords, tokens, financial descriptions, or full transaction payloads.
11. Keep dependencies pinned and reviewed; use versions compatible with both Android and iOS.

## 4. Database contract — do not casually change

Cloud tables use **singular** names in the `public` schema:

- `public.account`
- `public.category`
- `public.transaction`
- `public.budget`
- `public.investment_movement`

Supabase authentication reference is **`auth.users`** (plural). Never create or modify Supabase's `auth.users` table as an app-owned table.

Enums:

```text
account_type: SPENDING | SAVINGS | INVESTMENT
transaction_type: INCOME | EXPENSE
investment_movement_type: CONTRIBUTION | WITHDRAWAL | GAIN | LOSS | FEE
```

Requirements:

- Use UUID primary keys; generate record IDs locally before synchronization.
- Every cloud financial row has `user_id` pointing to its authenticated owner.
- Preserve ownership-aware foreign keys. Never reference another owner's account/category.
- Keep `created_at`, `updated_at`, and `deleted_at` fields for history and synchronization.
- Use **soft deletion** (`deleted_at`) for synchronizable financial records; do not hard-delete through ordinary app flows.
- Ensure positive monetary amounts for recorded income, expenses, budgets, and investment movements.
- Income transactions only use INCOME categories; expense transactions only use EXPENSE categories.
- Investment movements must reference an INVESTMENT account.
- Keep DBML/docs and Supabase migrations consistent. Never silently rename columns/tables or alter enum values.
- Apply schema changes through versioned Supabase migrations and tested Room migrations.

The approved schema is described in `docs/architecture/database-design.md` (or the checked-in database documentation). **Read the actual migration before editing production schema.**

## 5. Financial business rules

### Amounts and currencies

- **Never use `Float` or `Double` for money.** Use explicit fixed-precision decimal handling in business logic; Room may store integer minor units for two-decimal currencies.
- PostgreSQL uses `numeric(18,2)` for monetary amounts in the initial schema. Convert safely between representations; never round invisibly.
- Default currency is `BOB`, but each account explicitly stores `currency_code`.
- Never add balances from different currencies without a defined conversion rule and exchange rate.
- Show decimal values formatted for the user's locale while preserving their exact stored value.
- Basic calculator supports `+`, `-`, `×`, `÷`, decimals, clear, and validation (including division by zero). A calculator result is not a saved movement until confirmed.

### Transactions and balances

- Expense and income amounts are **positive values**; `transaction_type` determines direction.
- For a SPENDING or SAVINGS account: `balance = opening_balance + sum(INCOME) - sum(EXPENSE)` for non-deleted records.
- Transactions may be entered late with their actual `transaction_date`; distinguish that from `created_at`.
- Editing a transaction must refresh the relevant balance and historical reports.
- Never silently overwrite a movement; make corrections deliberate, and retain traceability where possible.
- Do not create a `transfer` table or treat internal account transfers as supported until explicitly approved.

### Investments

- Investment movements are separate from everyday income/expense transactions.
- Simple movement-based value estimate: `opening_balance + CONTRIBUTION - WITHDRAWAL + GAIN - LOSS - FEE`.
- Contributions are not income; withdrawals are not expenses; gains/losses are investment performance.
- Do not claim this estimate is a live market valuation, tax calculation, or realized-return report.
- Never double-count investment deposits/withdrawals in consolidated spending reports.

### Budgets and reports

- A budget is defined for a calendar month and optionally a category. A null category means an overall monthly budget.
- `remaining_budget = budget_limit - qualifying_expenses_in_period`.
- Budget alerts use a configurable threshold, initially 80%, plus an over-limit warning.
- An alert **warns but does not prevent** recording a legitimate expense.
- Dashboard/report periods: current day/month overview and weekly, monthly, yearly history.
- At the start of each month, show the previous month's spending summary inside the app.
- Compute reports from the underlying records, including backdated corrections; avoid editable report totals.
- No mandatory PDF or Excel export. Reports are displayed in the app.

## 6. Offline-first and synchronization rules

1. **Write locally first:** A valid new movement must save to Room before any network attempt.
2. **Observable local state:** All screens must update from local Room flows after a write.
3. **Persist pending operations:** Maintain a durable outbox/dirty-state mechanism for create, update, and soft delete. The existing five Supabase tables remain unchanged unless a new schema change is explicitly approved; local sync metadata may be separate.
4. **Safe retries:** Sync must be idempotent using stable UUIDs; never duplicate expenses because a request was retried.
5. **Server acknowledgment:** Mark data synchronized only after confirmed remote persistence.
6. **Preserve deletions:** Propagate deletion tombstones so deleted records do not reappear when restoring a new phone.
7. **Handle conflicts:** Define and test an explicit strategy for edits from different devices. Do not assume device clocks or naive last-write-wins are always correct.
8. **Respect connectivity and platform limits:** Sync on app launch/foreground and when feasible in background. Never promise instantaneous background sync.
9. **Show status:** Display last successful sync, pending records, and actionable failure states.
10. **Restore safely:** After sign-in on a replacement phone, retrieve all owned, non-deleted records and reconstruct local state without duplicates.
11. **Do not erase unsynced records** during logout, account changes, schema migration, or restore; require an intentional safe resolution.
12. **Independent backup:** Cloud sync is not a backup. Design versioned, recoverable backups and test restoration before relying on the app for irreplaceable financial history.

## 7. Authentication, privacy, and security

- Use Supabase Auth; do not create a custom password database.
- All public financial tables must have **Row Level Security enabled** and restrict operations to `auth.uid() = user_id`.
- Use the Supabase **publishable/anon client key** only; **never embed `service_role` / secret keys** in the app.
- Store credentials and tokens using secure platform mechanisms; do not place secrets in Git, screenshots, logs, or unprotected preferences.
- Always use HTTPS. Validate user identity and ownership on the server; client-side checks alone are insufficient.
- Support an optional local biometric/PIN lock for privacy; it is not a replacement for cloud authentication.
- Never commit actual financial histories or database dumps to GitHub.
- Keep minimal personal data and avoid analytics that disclose amounts/categories without explicit consent.
- Treat account deletion, migration, logout, and backups as high-risk operations requiring careful handling of unsynced records.

## 8. UI/UX rules

- The app is **mobile-first** with consistent Android/iOS behavior.
- Main destinations: **Home, Activity, Add, Accounts, Insights**; settings accessible from navigation/profile.
- Registering an income or expense should be fast and intuitive; the calculator is available within amount entry.
- Use clean typography, spacing, clear financial hierarchy, accessible contrast, and polished charts.
- Support light and dark themes where feasible.
- Always distinguish **available spending money**, **savings**, and **investment value**.
- Show explicit dates, currencies, signs, and period labels; avoid ambiguous totals.
- Show meaningful offline/sync state without blocking normal use.
- Avoid destructive actions without confirmation or an undo/correction path.
- No ads, social features, or complex enterprise UI in the initial product.

## 9. Testing and quality gates

Before merging a feature:

- [ ] Project builds for relevant configured targets; shared code is compatible with Android and iOS.
- [ ] Business rules have unit tests, particularly decimal precision and balances.
- [ ] Room repository and migrations are tested.
- [ ] New income/expense works with airplane mode enabled.
- [ ] Backdated, edited, and deleted movements update historical reports correctly.
- [ ] A failed sync does not lose or duplicate local data.
- [ ] Repeat sync/retry is idempotent.
- [ ] RLS prevents access to another user's rows (test with separate test accounts).
- [ ] Restoring onto a clean device/database produces the expected financial history.
- [ ] UI covers empty, loading, offline, error, and success states.
- [ ] No secrets or real financial data were committed.
- [ ] Relevant `docs/` and `supabase/migrations/` files are updated.

## 10. Git and delivery conventions

- Prefer small, focused commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`.
- Use feature branches for nontrivial work, such as `feat/offline-transactions`.
- Avoid mixing database migrations, UI redesigns, and unrelated refactors in one change.
- Never commit `.env` secrets, `local.properties`, signing keys, build output, tokens, or exported financial data.
- Update documentation when architecture, API contracts, or business rules change.
- Prefer working code and focused tests over scaffolding unused abstractions.

## 11. Instructions for AI coding assistants

When asked to implement a feature:

1. Read `README.md`, relevant `docs/requirements/`, `docs/architecture/`, and existing code before changing files.
2. Preserve the generated KMP project shape and package names. Do not rebuild the project structure without an explicit request.
3. Follow the layers in this document: UI → ViewModel → Use Case → Repository → Room; sync separately to Supabase.
4. Preserve the five approved singular cloud tables and enums. Correct Supabase auth references to `auth.users`.
5. Do not invent unapproved product features (especially account transfers, subscriptions, multi-user roles, or live investment pricing).
6. For material changes, explain tradeoffs and show exactly which files changed.
7. Prefer the smallest complete working implementation with appropriate tests.
8. Ensure offline behavior and financial precision before polishing UI.
9. Never claim compilation, migration, synchronization, or tests succeeded unless actually executed.
10. Never deploy, overwrite cloud data, delete production records, or change credentials without explicit authorization.
