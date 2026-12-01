## 1. Architectural goals

- Build a **mobile-first** personal finance application with shared Kotlin code for Android and iOS.
- Save financial movements **locally first**. The application must work without an internet connection.
- Synchronize local changes with Supabase when connectivity permits, and restore synchronized history on a replacement phone.
- Keep presentation, business rules, and data access separated and testable.
- Start with a small number of Gradle modules; organize the application using packages instead of creating a module for every feature.
- Maintain SQL migrations and project documentation in GitHub without committing credentials or private financial data.

## 2. Technology decisions

| Concern | Technology | Notes |
|---|---|---|
| Shared UI | Compose Multiplatform | Shared screens for Android and iOS |
| Language | Kotlin | Shared business logic |
| UI state | ViewModel + StateFlow | Unidirectional state updates |
| Architecture | MVVM + Clean Architecture principles | Presentation → domain abstractions → data implementations |
| Dependency injection | Koin | Kotlin Multiplatform support |
| Local database | Room Multiplatform (SQLite) | Local source of truth for offline operation |
| Backend / database | Supabase (PostgreSQL) | Authentication and cloud history recovery |
| Networking | Supabase Kotlin client + Ktor | Keep remote logic behind repository interfaces |
| Background work | Android WorkManager / iOS platform scheduling | Platform-dependent scheduling; also sync on app launch |
| Repository | GitHub | Code, DB migrations, and documentation |

> **Important:** Supabase synchronization does not happen automatically between Room and PostgreSQL. The app must implement a pending-change queue, retries, conflict handling, and restore logic. Cloud sync is not a replacement for independent, versioned backups.

## 3. Recommended folder structure

The names of generated Kotlin Multiplatform modules can differ by template version. **Keep your actual generated module names** (`composeApp` or `shared`, plus `iosApp` and possibly an Android launcher module). The package organization below is the *target structure*, shown using a `shared` module. If your template uses `composeApp`, put these packages under `composeApp/src/commonMain` instead.

```text
PersonalFinance/
├── androidApp/                         
│   └── src/main/
│
├── iosApp/                             
│
├── shared/                             
│   ├── src/
│   │   ├── commonMain/
│   │   │   ├── kotlin/com/personalfinance/
│   │   │   │   ├── App.kt
│   │   │   │   │
│   │   │   │   ├── core/
│   │   │   │   │   ├── database/
│   │   │   │   │   │   ├── AppDatabase.kt
│   │   │   │   │   │   ├── dao/
│   │   │   │   │   │   └── entity/
│   │   │   │   │   ├── network/
│   │   │   │   │   ├── di/
│   │   │   │   │   ├── sync/
│   │   │   │   │   ├── navigation/
│   │   │   │   │   ├── designsystem/
│   │   │   │   │   └── util/
│   │   │   │   │
│   │   │   │   ├── domain/
│   │   │   │   │   ├── model/
│   │   │   │   │   ├── repository/
│   │   │   │   │   └── usecase/
│   │   │   │   │
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/
│   │   │   │   │   ├── remote/
│   │   │   │   │   ├── mapper/
│   │   │   │   │   └── repository/
│   │   │   │   │
│   │   │   │   └── feature/
│   │   │   │       ├── auth/
│   │   │   │       ├── dashboard/
│   │   │   │       ├── account/
│   │   │   │       ├── category/
│   │   │   │       ├── transaction/
│   │   │   │       ├── budget/
│   │   │   │       ├── investment/
│   │   │   │       ├── report/
│   │   │   │       └── settings/
│   │   │   └── composeResources/
│   │   │
│   │   ├── androidMain/
│   │   │   └── kotlin/com/personalfinance/
│   │   │       ├── database/
│   │   │       ├── sync/
│   │   │       └── security/
│   │   │
│   │   ├── iosMain/
│   │   │   └── kotlin/com/personalfinance/
│   │   │       ├── database/
│   │   │       ├── sync/
│   │   │       └── security/
│   │   │
│   │   └── commonTest/
│   │       └── kotlin/com/personalfinance/
│   └── build.gradle.kts
│
├── supabase/
│   └── migrations/
│       └── 20261201000100_initial_schema.sql
│
├── docs/
│   ├── requirements/
│   │   └── user-stories.md
│   ├── architecture/
│   │   ├── database-design.md
│   │   └── folder-architecture.md       
│   ├── design/
│   └── planning/
│
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── .gitignore
└── README.md
```

**Start incrementally:** These are planned directories, not a checklist of empty folders you must create today. Create a package when its first class is needed.

## 4. Responsibilities by layer

### `feature/` — Presentation

User-facing application features. Each feature can contain:

- `*Screen.kt`: Compose UI.
- `*ViewModel.kt`: Actions, validation orchestration, and observable UI state.
- `*UiState.kt`: State model rendered by the screen.
- `components/`: Small, reusable components specific to the feature.

A feature should depend on domain use cases or repository interfaces, **not** directly on Room DAOs or Supabase tables.

### `domain/` — Business logic

- `model/`: Kotlin models for accounts, categories, financial transactions, budgets, and investment movements.
- `repository/`: Contracts such as `TransactionRepository` and `AccountRepository`.
- `usecase/`: Business operations like `AddTransactionUseCase`, `GetMonthlyReportUseCase`, and `CalculateSafeToSpendUseCase`.

Domain code should not require Compose, Room, Supabase, or an Android `Context`.

### `data/` — Data implementations

- `local/`: Local data sources using Room DAOs.
- `remote/`: Supabase APIs, DTOs, and remote access.
- `mapper/`: Conversion between Room entities, DTOs, and domain models.
- `repository/`: Implementations of domain repository interfaces.

For reading and recording transactions, **Room is the source of truth**. Repository implementations persist locally and coordinate pending synchronization separately.

### `core/` — Shared infrastructure

- `database/`: Room database, entities, and DAOs.
- `network/`: Supabase and networking configuration.
- `di/`: Dependency injection modules.
- `sync/`: Pending changes, synchronization orchestration, retry policy, and conflict management.
- `navigation/`: Routes and application navigation.
- `designsystem/`: Theme, typography, colors, and shared UI components.
- `util/`: Small, genuinely shared utilities.

Keep `core/` focused; feature-specific business logic belongs in its feature or the domain layer.

### Platform-specific source sets

- `androidMain/`: Android-only Room database builder, WorkManager integration, biometric/security integrations when used.
- `iosMain/`: iOS Room database builder, iOS background scheduling, and device security integrations.
- `commonTest/`: Shared unit tests for calculations and domain logic.

## 5. Example: Transaction feature

```text
commonMain/kotlin/com/personalfinance/
├── feature/transaction/
│   ├── TransactionScreen.kt
│   ├── TransactionViewModel.kt
│   ├── TransactionUiState.kt
│   └── components/
│       ├── TransactionItem.kt
│       └── AmountCalculator.kt
│
├── domain/
│   ├── model/Transaction.kt
│   ├── repository/TransactionRepository.kt
│   └── usecase/
│       ├── AddTransactionUseCase.kt
│       ├── GetTransactionsUseCase.kt
│       └── CalculateBalanceUseCase.kt
│
├── data/
│   ├── local/TransactionLocalDataSource.kt
│   ├── remote/TransactionRemoteDataSource.kt
│   ├── mapper/TransactionMapper.kt
│   └── repository/TransactionRepositoryImpl.kt
│
└── core/database/
    ├── AppDatabase.kt
    ├── entity/TransactionEntity.kt
    └── dao/TransactionDao.kt
```

### Registering an expense — data flow

```mermaid
flowchart TD
    A[TransactionScreen] --> B[TransactionViewModel]
    B --> C[AddTransactionUseCase]
    C --> D[TransactionRepository interface]
    D --> E[TransactionRepositoryImpl]
    E --> F[(Room local database)]
    F --> G[Flow emits updated data]
    G --> B
    E --> H[Pending sync queue]
    H --> I[Sync coordinator]
    I --> J[(Supabase PostgreSQL)]
```

1. User enters the amount, category, date, account, and optional description.
2. ViewModel calls the use case, which validates the movement.
3. Repository saves the record and its pending sync state in a **single local transaction**.
4. Room emits updated data; the UI displays the new balance immediately, offline.
5. The sync coordinator retries pending work when appropriate.
6. On another device, authenticated restore downloads synchronized records into Room.

## 6. Room entities for the agreed database

Your chosen Supabase schema uses **singular** application table names. Keep these corresponding Room entities:

```text
core/database/
├── AppDatabase.kt
├── entity/
│   ├── AccountEntity.kt           # public.account
│   ├── CategoryEntity.kt          # public.category
│   ├── TransactionEntity.kt       # public.transaction
│   ├── BudgetEntity.kt            # public.budget
│   └── InvestmentMovementEntity.kt # public.investment_movement
└── dao/
    ├── AccountDao.kt
    ├── CategoryDao.kt
    ├── TransactionDao.kt
    ├── BudgetDao.kt
    └── InvestmentMovementDao.kt
```

Supabase authentication uses **`auth.users`** (plural); the app does not create that table. You chose **no transfer table** and **no `user_settings` table** for now.

### Financial correctness

- Use UUIDs generated locally so new records have stable IDs before sync.
- Do not use binary floating-point types (`Float`/`Double`) for currency amounts. Map PostgreSQL `numeric(18,2)` to exact minor-unit storage or an exact decimal representation in Kotlin.
- Keep account balances derived from recorded movements and opening balances, rather than letting the UI write arbitrary totals.
- Keep dates of financial activity distinct from timestamps for creation and modification.
- Treat a movement of money to savings separately from an expense if that feature is introduced later.

## 7. Sync and recovery architecture

The primary requirement is to preserve financial history when replacing an Android phone or switching to iPhone.

```mermaid
flowchart LR
    A[Android or iOS UI] <--> B[(Room)]
    B --> C[Pending changes]
    C --> D[Sync service]
    D <--> E[(Supabase)]
    E --> F[Restore on new phone]
    F --> G[(New device Room)]
```

Minimum synchronization requirements:

1. **Local-first writes** and offline reads.
2. **Stable UUIDs** and idempotent uploads to avoid duplicate transactions.
3. **Persistent pending operations** so unsynced changes survive app restarts.
4. **Soft deletes** using `deleted_at` for deletions that need to sync.
5. **Conflict resolution** for edits made on multiple devices.
6. **Visible sync state** (`synced`, `pending`, `failed`) and last-successful-sync time.
7. **Secure access** through Supabase Auth and per-user Row Level Security (RLS).
8. **Independent backups** with restoration tests; synchronization alone cannot protect against accidental mass deletion or data corruption.

The existing SQL schema is a starting point. Actual two-way synchronization may require additional local metadata, a change queue, and server-side change tracking. Design those before promising full device-to-device consistency.

## 8. Gradle module strategy

**Start with one shared Gradle module** (called `shared` or `composeApp` by the selected template), plus the platform launchers supplied by the project template.

Use the `core`, `domain`, `data`, and `feature` **packages** inside that module. Split into separate Gradle modules only if build times, team organization, or clear dependency boundaries justify the extra complexity.

## 9. Suggested implementation order

| Phase | Scope | Expected result |
|---|---|---|
| 1. Foundation | Koin, navigation, theme, basic Room configuration | App launches and can access local storage |
| 2. Finance core | Account, Category, Transaction models, DAOs, repositories, use cases | Can register and list income/expenses offline |
| 3. Dashboard | Balances, current-month totals, activity feed | Useful offline overview |
| 4. Recovery | Supabase Auth, sync queue, restore, user-visible status | Data can be recovered on a replacement phone |
| 5. Spending control | Budgets, safe-to-spend logic, alerts | Monthly limits and warnings |
| 6. Investments and insights | Investment movements and weekly/monthly/yearly charts | Broader financial tracking |
| 7. Hardening | Sync conflict tests, migrations, independent backups, UI tests | Safer handling of real financial history |

> **Release gate:** Do not rely on the app as your only record of important financial history until a full backup-and-restore cycle has been tested.

## 10. GitHub and documentation conventions

Recommended repository documentation:

```text
docs/
├── requirements/user-stories.md
├── architecture/database-design.md
├── architecture/folder-architecture.md
├── design/
└── planning/

supabase/migrations/
└── 20261201000100_initial_schema.sql
```