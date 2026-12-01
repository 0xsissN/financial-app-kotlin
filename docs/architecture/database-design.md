## Overview

This document describes the initial Supabase database used to manage personal income, expenses, spending limits, savings accounts, and investment movements. It mirrors the agreed schema, with **singular table names** and **no account-transfer table**.

The cloud database is intended for account-based recovery when switching phones. The mobile app will keep a local Room database for offline operations. **Synchronization, reconciliation, and independent backups still need to be implemented.**

### Tables

| Table | Purpose |
|---|---|
| `auth.users` | Supabase-managed authentication; referenced, **not created** by this migration |
| `public.account` | Spending, savings, and investment accounts |
| `public.category` | Income and expense categories, optionally with a display icon and color |
| `public.transaction` | Income and expense movements associated with an account and category |
| `public.budget` | Overall or category-specific monthly spending limits |
| `public.investment_movement` | Contributions, withdrawals, gains, losses, and fees for investment accounts |

### Enumerations

| Enum | Allowed values |
|---|---|
| `public.account_type` | `SPENDING`, `SAVINGS`, `INVESTMENT` |
| `public.transaction_type` | `INCOME`, `EXPENSE` |
| `public.investment_movement_type` | `CONTRIBUTION`, `WITHDRAWAL`, `GAIN`, `LOSS`, `FEE` |

## Schema reference

### `public.account`

| Column | Type | Rules / meaning |
|---|---|---|
| `id` | `uuid` | Primary key; generated with `gen_random_uuid()` when not supplied |
| `user_id` | `uuid` | Required; owner; references `auth.users(id)`; defaults to `auth.uid()` |
| `name` | `varchar(100)` | Required; account name |
| `account_type` | `account_type` | Required: spending, savings, or investment |
| `currency_code` | `varchar(3)` | Required; defaults to `BOB`; must be three uppercase letters |
| `opening_balance` | `numeric(18,2)` | Required; defaults to `0` |
| `description` | `text` | Optional |
| `is_active` | `boolean` | Required; defaults to `true` |
| `created_at` | `timestamptz` | Required; defaults to `now()` |
| `updated_at` | `timestamptz` | Required; automatically updated by trigger |
| `deleted_at` | `timestamptz` | Optional; soft deletion |

**Additional constraint:** Unique `(id, user_id)` for ownership-safe composite foreign keys.

### `public.category`

| Column | Type | Rules / meaning |
|---|---|---|
| `id` | `uuid` | Primary key; generated when omitted |
| `user_id` | `uuid` | Required; owner; references `auth.users(id)` |
| `name` | `varchar(100)` | Required; e.g., Food, Sports, Dates, Parties, Salary |
| `category_type` | `transaction_type` | Required: `INCOME` or `EXPENSE` |
| `icon` | `varchar(50)` | Optional icon identifier for Compose UI |
| `color` | `varchar(20)` | Optional UI color value |
| `is_active` | `boolean` | Required; defaults to `true` |
| `created_at` | `timestamptz` | Required; defaults to `now()` |
| `updated_at` | `timestamptz` | Required; updated by trigger |
| `deleted_at` | `timestamptz` | Optional; soft deletion |

**Additional constraints:** Unique `(id, user_id)` and `(id, user_id, category_type)`; the latter supports checking that a transaction's type matches the category type.

### `public.transaction`

| Column | Type | Rules / meaning |
|---|---|---|
| `id` | `uuid` | Primary key; generated when omitted |
| `user_id` | `uuid` | Required; owner; references `auth.users(id)` |
| `account_id` | `uuid` | Required; account must belong to the same user |
| `category_id` | `uuid` | Required; category must belong to the same user |
| `transaction_type` | `transaction_type` | Required: `INCOME` or `EXPENSE` |
| `amount` | `numeric(18,2)` | Required; **greater than zero** |
| `description` | `text` | Optional |
| `transaction_date` | `date` | Required; real date of the movement (may be backdated) |
| `created_at` | `timestamptz` | Required; defaults to `now()` |
| `updated_at` | `timestamptz` | Required; updated by trigger |
| `deleted_at` | `timestamptz` | Optional; soft deletion |

**Relationships:** `(account_id, user_id)` → `account(id, user_id)`; `(category_id, user_id, transaction_type)` → `category(id, user_id, category_type)`.

> PostgreSQL SQL references this table as `public."transaction"` to quote the identifier safely.

### `public.budget`

| Column | Type | Rules / meaning |
|---|---|---|
| `id` | `uuid` | Primary key; generated when omitted |
| `user_id` | `uuid` | Required; owner; references `auth.users(id)` |
| `category_id` | `uuid` | Optional; `NULL` for total monthly budget; otherwise an expense category belonging to the user |
| `month_start` | `date` | Required; must be the first day of the month |
| `limit_amount` | `numeric(18,2)` | Required; greater than zero |
| `alert_percentage` | `integer` | Required; defaults to `80`; range 0–100 |
| `created_at` | `timestamptz` | Required; defaults to `now()` |
| `updated_at` | `timestamptz` | Required; updated by trigger |
| `deleted_at` | `timestamptz` | Optional; soft deletion |

**Uniqueness for non-deleted budgets:** At most one overall budget per user/month and one budget per category/user/month.

### `public.investment_movement`

| Column | Type | Rules / meaning |
|---|---|---|
| `id` | `uuid` | Primary key; generated when omitted |
| `user_id` | `uuid` | Required; owner; references `auth.users(id)` |
| `account_id` | `uuid` | Required; must belong to the user and be of type `INVESTMENT` |
| `movement_type` | `investment_movement_type` | Required: contribution, withdrawal, gain, loss, fee |
| `amount` | `numeric(18,2)` | Required; greater than zero |
| `description` | `text` | Optional |
| `movement_date` | `date` | Required |
| `created_at` | `timestamptz` | Required; defaults to `now()` |
| `updated_at` | `timestamptz` | Required; updated by trigger |
| `deleted_at` | `timestamptz` | Optional; soft deletion |

**Relationship:** `(account_id, user_id)` → `account(id, user_id)`; trigger validates account type.

## Security and integrity

- **Authentication:** `auth.users` is a Supabase-managed table, not a table to recreate in `public`.
- **Row Level Security:** RLS is enabled on every financial table. Authenticated users may `SELECT`, `INSERT`, and `UPDATE` only their own records (`auth.uid() = user_id`). Anonymous access and ordinary API `DELETE` privileges are revoked.
- **Ownership-safe references:** Composite foreign keys prevent cross-user account/category references.
- **Type consistency:** Income transactions must use income categories; expense transactions must use expense categories.
- **Budgets:** Category-specific budgets can use only expense categories. Active duplicate monthly budgets are disallowed.
- **Investment records:** Movements require an investment account.
- **Timestamps:** Every record includes `created_at`, `updated_at`, and nullable `deleted_at`. Triggers set `updated_at` on updates.

## Business logic to implement in the application

| Calculation | Rule |
|---|---|
| Spending/savings account balance | Opening balance + active income − active expenses |
| Investment tracked value | Opening value + contributions − withdrawals + gains − losses − fees |
| Monthly budget remaining | Budget limit − relevant non-deleted expenses for that month |
| Report periods | Weekly, monthly, and yearly summaries calculated from records using the intended dates and timezone |

**Financial precision:** Cloud currency amounts use PostgreSQL `numeric(18,2)`. The Kotlin/Room application should use a precise compatible representation, such as integer minor units for two-decimal currencies, and avoid `Float`/`Double` for currency.

**Known design boundaries:** Account transfers are not modeled in this version. Moving funds between spending, savings, and investment accounts cannot yet be represented as one reconciled transfer. Investment movements model monetary changes, not asset quantities or live market pricing. Multi-currency consolidated balances will require exchange-rate rules.

**Offline/recovery work still required:** Local Room entities, an outbox or persistent pending-change queue, network retry/idempotency, a conflict strategy, soft-delete synchronization, full restore on a replacement phone, and **independent versioned backups**. Schema timestamps alone do not implement synchronization. Additional integrity checks are advisable before production use, including preventing type changes on already referenced accounts/categories and rejecting new transactions against soft-deleted references.

## SQL migration (Supabase SQL Editor)

> Run **once** against a new Supabase project that does not already contain these five tables or three enum types. This script references the existing `auth.users` table and does **not** create it. Save the same SQL separately as a migration when you adopt Supabase CLI.

```sql
BEGIN;

CREATE TYPE public.account_type AS ENUM (
    'SPENDING', 'SAVINGS', 'INVESTMENT'
);

CREATE TYPE public.transaction_type AS ENUM (
    'INCOME', 'EXPENSE'
);

CREATE TYPE public.investment_movement_type AS ENUM (
    'CONTRIBUTION', 'WITHDRAWAL', 'GAIN', 'LOSS', 'FEE'
);

CREATE TABLE public.account (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL DEFAULT auth.uid() REFERENCES auth.users(id),
    name VARCHAR(100) NOT NULL,
    account_type public.account_type NOT NULL,
    currency_code VARCHAR(3) NOT NULL DEFAULT 'BOB',
    opening_balance NUMERIC(18,2) NOT NULL DEFAULT 0,
    description TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    CONSTRAINT account_owner_unique UNIQUE (id, user_id),
    CONSTRAINT account_currency_check CHECK (currency_code ~ '^[A-Z]{3}$')
);

CREATE TABLE public.category (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL DEFAULT auth.uid() REFERENCES auth.users(id),
    name VARCHAR(100) NOT NULL,
    category_type public.transaction_type NOT NULL,
    icon VARCHAR(50),
    color VARCHAR(20),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    CONSTRAINT category_owner_unique UNIQUE (id, user_id),
    CONSTRAINT category_owner_type_unique UNIQUE (id, user_id, category_type)
);

CREATE TABLE public."transaction" (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL DEFAULT auth.uid() REFERENCES auth.users(id),
    account_id UUID NOT NULL,
    category_id UUID NOT NULL,
    transaction_type public.transaction_type NOT NULL,
    amount NUMERIC(18,2) NOT NULL,
    description TEXT,
    transaction_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    CONSTRAINT transaction_amount_check CHECK (amount > 0),
    CONSTRAINT transaction_account_fk
        FOREIGN KEY (account_id, user_id)
        REFERENCES public.account(id, user_id),
    CONSTRAINT transaction_category_fk
        FOREIGN KEY (category_id, user_id, transaction_type)
        REFERENCES public.category(id, user_id, category_type)
);

CREATE TABLE public.budget (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL DEFAULT auth.uid() REFERENCES auth.users(id),
    category_id UUID,
    month_start DATE NOT NULL,
    limit_amount NUMERIC(18,2) NOT NULL,
    alert_percentage INT NOT NULL DEFAULT 80,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    CONSTRAINT budget_amount_check CHECK (limit_amount > 0),
    CONSTRAINT budget_alert_check CHECK (alert_percentage BETWEEN 0 AND 100),
    CONSTRAINT budget_month_check CHECK (EXTRACT(DAY FROM month_start) = 1),
    CONSTRAINT budget_category_fk
        FOREIGN KEY (category_id, user_id)
        REFERENCES public.category(id, user_id)
);

CREATE TABLE public.investment_movement (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL DEFAULT auth.uid() REFERENCES auth.users(id),
    account_id UUID NOT NULL,
    movement_type public.investment_movement_type NOT NULL,
    amount NUMERIC(18,2) NOT NULL,
    description TEXT,
    movement_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    CONSTRAINT investment_amount_check CHECK (amount > 0),
    CONSTRAINT investment_account_fk
        FOREIGN KEY (account_id, user_id)
        REFERENCES public.account(id, user_id)
);

CREATE INDEX idx_account_user ON public.account(user_id);
CREATE INDEX idx_category_user_type ON public.category(user_id, category_type);
CREATE INDEX idx_transaction_user_date ON public."transaction"(user_id, transaction_date);
CREATE INDEX idx_transaction_account_date ON public."transaction"(account_id, transaction_date);
CREATE INDEX idx_transaction_category ON public."transaction"(category_id);
CREATE INDEX idx_budget_user_month ON public.budget(user_id, month_start);
CREATE INDEX idx_budget_category ON public.budget(category_id);
CREATE INDEX idx_investment_user_date ON public.investment_movement(user_id, movement_date);
CREATE INDEX idx_investment_account_date ON public.investment_movement(account_id, movement_date);

CREATE UNIQUE INDEX idx_budget_month_unique
    ON public.budget(user_id, month_start)
    WHERE category_id IS NULL AND deleted_at IS NULL;

CREATE UNIQUE INDEX idx_budget_category_month_unique
    ON public.budget(user_id, month_start, category_id)
    WHERE category_id IS NOT NULL AND deleted_at IS NULL;

CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
SET search_path = ''
AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_account_updated_at
BEFORE UPDATE ON public.account
FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TRIGGER trg_category_updated_at
BEFORE UPDATE ON public.category
FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TRIGGER trg_transaction_updated_at
BEFORE UPDATE ON public."transaction"
FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TRIGGER trg_budget_updated_at
BEFORE UPDATE ON public.budget
FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TRIGGER trg_investment_updated_at
BEFORE UPDATE ON public.investment_movement
FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE OR REPLACE FUNCTION public.validate_investment_account()
RETURNS TRIGGER
LANGUAGE plpgsql
SET search_path = ''
AS $$
BEGIN
    IF NOT EXISTS (
        SELECT 1 FROM public.account a
        WHERE a.id = NEW.account_id
          AND a.user_id = NEW.user_id
          AND a.account_type = 'INVESTMENT'
          AND a.deleted_at IS NULL
    ) THEN
        RAISE EXCEPTION 'Investment movement requires an investment account';
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_validate_investment_account
BEFORE INSERT OR UPDATE ON public.investment_movement
FOR EACH ROW EXECUTE FUNCTION public.validate_investment_account();

CREATE OR REPLACE FUNCTION public.validate_budget_category()
RETURNS TRIGGER
LANGUAGE plpgsql
SET search_path = ''
AS $$
BEGIN
    IF NEW.category_id IS NOT NULL AND NOT EXISTS (
        SELECT 1 FROM public.category c
        WHERE c.id = NEW.category_id
          AND c.user_id = NEW.user_id
          AND c.category_type = 'EXPENSE'
          AND c.deleted_at IS NULL
    ) THEN
        RAISE EXCEPTION 'Budget category must be an expense category';
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_validate_budget_category
BEFORE INSERT OR UPDATE ON public.budget
FOR EACH ROW EXECUTE FUNCTION public.validate_budget_category();

ALTER TABLE public.account ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.category ENABLE ROW LEVEL SECURITY;
ALTER TABLE public."transaction" ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.budget ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.investment_movement ENABLE ROW LEVEL SECURITY;

CREATE POLICY account_select_own ON public.account
FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
CREATE POLICY account_insert_own ON public.account
FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) = user_id);
CREATE POLICY account_update_own ON public.account
FOR UPDATE TO authenticated
USING ((SELECT auth.uid()) = user_id)
WITH CHECK ((SELECT auth.uid()) = user_id);

CREATE POLICY category_select_own ON public.category
FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
CREATE POLICY category_insert_own ON public.category
FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) = user_id);
CREATE POLICY category_update_own ON public.category
FOR UPDATE TO authenticated
USING ((SELECT auth.uid()) = user_id)
WITH CHECK ((SELECT auth.uid()) = user_id);

CREATE POLICY transaction_select_own ON public."transaction"
FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
CREATE POLICY transaction_insert_own ON public."transaction"
FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) = user_id);
CREATE POLICY transaction_update_own ON public."transaction"
FOR UPDATE TO authenticated
USING ((SELECT auth.uid()) = user_id)
WITH CHECK ((SELECT auth.uid()) = user_id);

CREATE POLICY budget_select_own ON public.budget
FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
CREATE POLICY budget_insert_own ON public.budget
FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) = user_id);
CREATE POLICY budget_update_own ON public.budget
FOR UPDATE TO authenticated
USING ((SELECT auth.uid()) = user_id)
WITH CHECK ((SELECT auth.uid()) = user_id);

CREATE POLICY investment_select_own ON public.investment_movement
FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
CREATE POLICY investment_insert_own ON public.investment_movement
FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) = user_id);
CREATE POLICY investment_update_own ON public.investment_movement
FOR UPDATE TO authenticated
USING ((SELECT auth.uid()) = user_id)
WITH CHECK ((SELECT auth.uid()) = user_id);

REVOKE ALL ON TABLE
    public.account,
    public.category,
    public."transaction",
    public.budget,
    public.investment_movement
FROM anon;

REVOKE DELETE ON TABLE
    public.account,
    public.category,
    public."transaction",
    public.budget,
    public.investment_movement
FROM authenticated;

GRANT SELECT, INSERT, UPDATE ON TABLE
    public.account,
    public.category,
    public."transaction",
    public.budget,
    public.investment_movement
TO authenticated;

COMMIT;
```