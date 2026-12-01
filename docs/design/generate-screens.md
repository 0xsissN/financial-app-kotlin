# PERSONALFINANCE — COMPLETE MOBILE APP UI/UX DESIGN

## 1. PROJECT OVERVIEW

You are a senior product designer and mobile UI/UX specialist with extensive experience designing premium fintech applications.

Design a complete, beautiful, modern, and highly functional personal finance application called **PersonalFinance**.

The application is designed for a single person who wants to manage personal income, expenses, savings, investments, budgets, and financial history.

**Target platforms:**
- Android and iOS smartphones.
- Mobile-first design.
- Native mobile application experience.
- Implementation technology: Kotlin Multiplatform + Compose Multiplatform.
- Primary currency: Bolivianos (BOB), displayed as "Bs".
- Prepare the design for future localization into English and Spanish.

The application must be simple enough to use every day but visually refined enough to feel like a premium financial product.

The user does not want spreadsheets, PDF reports, complicated accounting interfaces, or an overwhelming number of settings.

**Design philosophy:**

"Make personal finance effortless, beautiful, understandable, and secure."

---

## 2. VISUAL DESIGN DIRECTION

Create a premium fintech aesthetic inspired by the clarity, sophistication, and simplicity of modern financial applications.

### Colors

Use a refined, consistent color palette:

- Primary: Deep navy blue (#203A60).
- Secondary: Emerald teal (#16867A).
- Background: Very light blue-gray (#F7F9FC).
- Cards: White (#FFFFFF).
- Primary text: Dark navy (#17253D).
- Secondary text: Muted slate (#718096).
- Income: Emerald green (#16867A).
- Expenses: Soft coral red (#D65B67).
- Warnings: Warm amber (#D99236).
- Dividers: Light gray (#E8EDF3).

Support both light and dark themes.

Do not overuse gradients. Use subtle shadows, soft surfaces, and restrained color accents.

### Typography

Use a modern, highly readable sans-serif typeface suitable for Android and iOS.

Establish a consistent typography hierarchy:

- Large financial balance: 30–36px.
- Screen titles: 24–28px.
- Section titles: 18–20px.
- Body text: 14–16px.
- Secondary labels: 12–14px.

Financial figures must be highly legible and aligned consistently.

### Components

Create a reusable design system containing:

- Financial summary cards.
- Primary and secondary buttons.
- Floating action button.
- Bottom navigation bar.
- Transaction list items.
- Account cards.
- Category chips with icons.
- Progress bars.
- Financial charts.
- Date selectors.
- Month selectors.
- Segmented controls.
- Search bars.
- Bottom sheets.
- Dialogs and confirmations.
- Numeric keypad.
- Calculator.
- Empty states.
- Loading skeletons.
- Offline and synchronization indicators.
- Toast and snackbar notifications.

Use rounded corners of approximately 12–20px, an 8px spacing system, clear hierarchy, accessible contrast, and touch targets of at least 44×44px.

Keep interactions elegant and natural, with subtle animations and appropriate haptic feedback.

---

## 3. FINANCIAL BUSINESS MODEL

The application supports three types of accounts:

**SPENDING**
Money available for everyday expenses.

**SAVINGS**
Money being reserved or accumulated for future goals.

**INVESTMENT**
Money allocated to investments.

The application must visually distinguish the three types.

### Transaction types

- INCOME
- EXPENSE

### Investment movement types

- CONTRIBUTION
- WITHDRAWAL
- GAIN
- LOSS
- FEE

Do not introduce transfers between accounts in the initial design. Transfers are not currently part of the approved scope.

### Default expense categories

- Food — restaurant/utensils icon.
- Sports — dumbbell icon.
- Dates — heart icon.
- Parties — celebration icon.
- Transport — car icon.
- Shopping — shopping bag icon.
- Other — grid icon.

Allow additional custom categories.

### Critical financial requirements

- Support decimal amounts such as Bs 25.50.
- Allow historical transactions with custom dates.
- Allow corrections to recorded movements.
- Calculate account balances automatically.
- Distinguish savings and investments from spending.
- Provide monthly spending limits.
- Warn when spending approaches or exceeds limits.
- Display weekly, monthly, and yearly financial information.
- Never show fake financial totals that contradict the displayed transactions.

---

## 4. MAIN NAVIGATION

Create five primary destinations in a bottom navigation bar:

1. **Home** — Financial overview.
2. **Activity** — Transaction history.
3. **Add** — Create income or expense, visually emphasized with a central plus button.
4. **Accounts** — Spending, savings, and investment accounts.
5. **Insights** — Financial analytics and reports.

Additional functionality such as Budgets, Categories, Investments, Security, and Settings should be accessible from relevant screens.

Keep the bottom navigation visually consistent across the application.

---

# 5. DESIGN THE FOLLOWING SCREENS

## SCREEN 01 — WELCOME AND ONBOARDING

Create a beautiful welcome screen introducing PersonalFinance.

Include:

- Application logo.
- Minimal financial illustration or abstract graphic.
- Headline: "Your money, beautifully organized."
- Subtitle explaining income, expenses, budgets, and savings.
- Primary button: "Get Started".
- Secondary option: "Restore my data".
- A small privacy and security message.

Include a short onboarding flow showing:

1. Track every movement.
2. Control your spending.
3. Protect and recover your financial history.

The onboarding must be visually engaging but not unnecessarily long.

## SCREEN 02 — AUTHENTICATION AND RECOVERY

Design a minimal authentication screen.

Include:

- Continue with Google.
- A suitable alternative sign-in method for iOS, including Apple sign-in where supported.
- A restore financial history flow.
- A clear synchronization explanation.
- Optional biometric or PIN protection after authentication.

Include a recovery state showing:

"Restoring your financial information..."

Display progress, completion status, and clear error handling.

Do not imply that unsynchronized records are recoverable from the cloud.

## SCREEN 03 — HOME DASHBOARD

This is the most important screen.

Design a premium financial dashboard with exceptional visual hierarchy.

### Top section

- Greeting: "Good morning!"
- Current date.
- Small profile/settings icon.
- Cloud synchronization status.

### Main financial card

Prominently display:

**Available Balance**

Example: Bs 3,150.00

Include a small indicator showing the selected spending account.

### Financial summaries

Create two side-by-side cards:

**Monthly Income**
Bs 5,200.00

**Monthly Expenses**
Bs 1,850.00

Use green for income and coral red for expenses.

### Safe-to-spend section

Show:

**You can still spend**
Bs 650.00

This value should represent the remaining safe spending allowance after considering available cash, budget limits, reserved bills, and savings targets.

Include:

- Monthly spending progress.
- Remaining allowance.
- A status indicator such as "On track".

### Spending chart

Include a simple chart showing expenses throughout the selected month.

### Recent activity

Display the five most recent transactions with:

- Category icon.
- Category name.
- Date.
- Amount.
- Income/expense indicator.

### Quick actions

- Add Expense.
- Add Income.
- View Reports.

Make the dashboard feel informative, balanced, and not overcrowded.

## SCREEN 04 — ADD TRANSACTION

Design a fast and intuitive transaction registration screen.

At the top, include a segmented selector:

**Expense | Income**

The default selection should be Expense.

### Main amount input

Large numeric amount:

Bs 0.00

Provide a custom numeric keypad that supports decimals.

Include a calculator button for arithmetic operations.

### Fields

- Category selector with icons.
- Account selector.
- Transaction date.
- Optional description.
- Save button.

Use large touch targets and minimize unnecessary typing.

Provide immediate validation feedback.

After saving, show a subtle success confirmation and update the relevant balances.

The transaction must be savable without internet access.

## SCREEN 05 — INTEGRATED CALCULATOR

Design an elegant calculator as a bottom sheet or full-screen modal.

Support:

- Addition (+).
- Subtraction (−).
- Multiplication (×).
- Division (÷).
- Decimal calculations.
- Clear.
- Backspace.
- Confirm amount.

Example:

25.50 + 12.75 = 38.25

Add a prominent button:

**Use Bs 38.25**

The result should populate the transaction amount without automatically saving a transaction.

## SCREEN 06 — ACTIVITY / TRANSACTION HISTORY

Create a complete financial transaction history screen.

Include:

- Search bar.
- Weekly/monthly/yearly period selector.
- Calendar or date-range filtering.
- Income/expense filters.
- Account filter.
- Category filter.
- Chronologically grouped transactions.

Each transaction should display:

- Category icon.
- Category name.
- Account name.
- Date.
- Description when present.
- Amount with appropriate income/expense styling.

Include a summary of income and expenses for the selected period.

Provide an elegant empty state when no transactions exist.

## SCREEN 07 — TRANSACTION DETAILS AND EDITING

Design a transaction detail screen showing:

- Amount.
- Transaction type.
- Category.
- Account.
- Actual transaction date.
- Description.
- Creation and modification information where relevant.

Provide actions:

- Edit transaction.
- Delete transaction.
- Cancel.

Deletion must require confirmation.

Edits to historical transactions must be reflected in the dashboard and financial reports.

Include a subtle history indicator if a transaction has been corrected.

## SCREEN 08 — ACCOUNTS OVERVIEW

Design a screen presenting the user's financial accounts.

Include:

### Spending Account
Current balance: Bs 3,150.00

### Savings Account
Current balance: Bs 2,000.00

### Investment Account
Current value: Bs 3,000.00

Show a visually distinct card for each account.

Include account name, icon, type, balance, and an optional description.

Provide a button to create another account.

Include a financial overview of:

- Spending cash.
- Savings.
- Investment value.
- Combined total, when values are in the same currency.

Do not treat savings or investment contributions as ordinary spending.

Do not show an account transfer action.

## SCREEN 09 — ACCOUNT DETAILS

Design a detailed account screen.

Include:

- Account name.
- Account type.
- Current balance.
- Opening balance.
- Currency.
- Financial activity.
- Date filters.
- Account-specific analytics.

Provide options to edit the account name and description.

For an investment account, provide access to investment movements.

## SCREEN 10 — INVESTMENTS

Create an elegant investment overview screen.

Show:

- Total investment value.
- Contributions.
- Withdrawals.
- Gains.
- Losses.
- Fees.
- Investment movement history.

Provide an "Add Movement" action.

Allow selecting:

CONTRIBUTION, WITHDRAWAL, GAIN, LOSS, or FEE.

Include amount, date, account, and optional description.

Represent investments using the existing account-based investment model.

Do not introduce stock trading, brokerage connections, cryptocurrency trading, or automatic live market pricing.

## SCREEN 11 — BUDGET MANAGEMENT

Design a financial budget screen.

Show:

- Monthly spending limit.
- Amount already spent.
- Amount remaining.
- Percentage of budget used.
- Status: On Track / Warning / Exceeded.

Include category-level budgets.

Example:

Food:
Bs 560.00 / Bs 800.00

Sports:
Bs 180.00 / Bs 300.00

Dates:
Bs 350.00 / Bs 500.00

Parties:
Bs 210.00 / Bs 400.00

Use attractive horizontal progress bars.

Include controls for setting:

- Monthly overall budget.
- Category budget.
- Alert percentage.

Include an 80% warning state and a 100% exceeded state.

Allow the user to save an actual expense even when the spending limit has been exceeded, after showing a warning.

## SCREEN 12 — ANALYTICS AND INSIGHTS

Create a premium financial reporting dashboard.

Include a segmented control:

**Week | Month | Year**

The user must be able to navigate between previous and future reporting periods.

### Key metrics

- Total income.
- Total expenses.
- Net cash flow.
- Largest spending category.
- Period-over-period comparison.

### Visualizations

- Spending breakdown donut chart.
- Income vs. expenses bar chart.
- Expense trend line chart.
- Category ranking.
- Comparison with the previous period.

Include clear chart legends, readable values, and interactive tooltips.

Avoid unnecessarily complex charts.

The reporting experience must remain fully available within the application without requiring PDF or Excel export.

## SCREEN 13 — MONTHLY FINANCIAL REVIEW

Create a dedicated monthly review screen.

On the first day of each month, the app should offer a summary of the completed previous month.

Example title:

**Your November Review**

Include:

- Total income.
- Total expenses.
- Net result.
- Top spending categories.
- Most expensive day.
- Spending compared with the previous month.
- Budget performance.
- Savings progress where calculable.

Add a visual summary such as:

"You spent 12% less on food than last month."

Only show comparisons when supporting data exists.

Include a friendly call to action:

**Explore My Spending**

The report should also be available from Insights at any time.

## SCREEN 14 — CATEGORIES MANAGEMENT

Design a simple category management screen.

Include:

- Expense categories.
- Income categories.
- Category icons.
- Assigned colors.
- Create category.
- Edit category.
- Archive category.

Use a clean icon grid or organized list.

The user should be able to personalize categories without making the interface complicated.

## SCREEN 15 — SETTINGS, PRIVACY AND SYNCHRONIZATION

Design a settings screen containing:

### Account
- Profile.
- Authentication settings.
- Security options.

### Preferences
- Default currency: BOB.
- Language.
- Light/dark theme.
- Notifications.

### Cloud synchronization
- Last successful synchronization.
- Pending changes.
- Manual Sync Now action.
- Cloud recovery information.
- Sync error indicator.

### Privacy
- PIN or biometric lock.
- Data protection information.
- Backup and recovery status.

The synchronization design is especially important because the user's primary requirement is recovering financial history after replacing a phone.

---

## 6. IMPORTANT APPLICATION STATES

In addition to the main screens, design the following reusable UI states:

### Empty dashboard

Show a welcoming illustration and an invitation to create the first account and transaction.

### No transactions

Use a simple message and an Add Transaction action.

### Offline mode

Display a subtle indicator:

"Offline — Your changes are saved on this device."

### Pending synchronization

Display:

"3 changes waiting to sync."

Do not display "Backed up" until synchronization succeeds.

### Successful synchronization

Display:

"All changes synced."

Include the last successful sync time.

### Synchronization error

Show a non-destructive error state with a Retry option.

### Budget exceeded

Show a clear warning:

"You're exceeding your monthly spending limit."

Provide options to review or confirm the expense.

### First-day monthly review

Show a subtle notification or dashboard card introducing the previous month's report.

### Loading

Use skeleton placeholders consistent with the application's design system.

---

## 7. NAVIGATION AND INTERACTIONS

Create an interactive prototype with connected navigation.

Required flows:

1. Welcome → Authentication → Home.
2. Home → Add Expense → Calculator → Save → Home.
3. Home → Activity → Transaction Detail → Edit.
4. Home → Accounts → Account Details.
5. Accounts → Investment Account → Add Investment Movement.
6. Home → Budgets → Edit Monthly Limit.
7. Home → Insights → Weekly/Monthly/Yearly Reports.
8. Home → Previous Month Review.
9. Settings → Sync Status → Recovery.

Each flow should feel intuitive and require minimal interaction.

Use native-style transitions, bottom sheets, gestures, and subtle feedback.

---

## 8. RESPONSIVE AND ACCESSIBLE DESIGN

Design primarily for smartphone screens.

Use realistic phone-sized frames around 393×852px as a starting point.

Support different Android and iPhone sizes, safe areas, system bars, and notches.

Requirements:

- Clear contrast in light and dark mode.
- Accessible financial indicators.
- Large interactive touch targets.
- Legible typography.
- Proper spacing.
- No horizontal scrolling for essential content.
- Clear error and success feedback.
- Never rely on color alone to distinguish income, expenses, or warnings.

Avoid tablet-specific and desktop layouts for the first design iteration.

---

## 9. SAMPLE DATA

Use consistent fictional financial information across screens.

Primary currency: BOB.

Example account balances:

- Main Account: Bs 3,150.00
- Savings Account: Bs 2,000.00
- Investment Account: Bs 3,000.00

Combined account value: Bs 8,150.00

Current-month example:

- Income: Bs 5,200.00
- Expenses: Bs 1,850.00
- Overall monthly expense budget: Bs 2,500.00
- Budget remaining: Bs 650.00
- Safe-to-spend: Bs 650.00

Treat account balances as current balances and monthly figures as period totals; they do not have to equal one another.

Use natural sample transactions such as groceries, gym membership, dinner, parties, and salary.

Do not use real personal financial data.

---

## 10. FINAL DESIGN DELIVERABLES

Generate:

1. A coherent visual design system.
2. All 15 primary screens.
3. Light and dark themes for representative screens.
4. Reusable financial UI components.
5. Consistent financial charts.
6. Connected navigation prototypes.
7. Transaction calculator interaction.
8. Offline and synchronization states.
9. Budget warnings and confirmation dialogs.
10. Empty, loading, success, and error states.

If possible, provide a design specification named DESIGN.md containing:

- Color palette.
- Typography.
- Spacing.
- Component styling.
- Icon conventions.
- Navigation patterns.
- Light/dark theme tokens.
- Accessibility requirements.

The final design should look like a polished, production-ready personal finance application: premium, modern, trustworthy, minimal, and enjoyable to use every day.

**Prioritize usability and visual consistency over decoration.**

Do not generate a desktop dashboard. Do not generate a web landing page. Do not introduce extra banking or financial features outside the requested scope.

The final result should be suitable for implementation using Kotlin Multiplatform and Compose Multiplatform.
