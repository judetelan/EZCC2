# Credit Card Debt Tracker - Project Specification

---

## Part 1: The Essentials

---

### 1.0 Project Overview

**Project Name:** DebtFree - Credit Card Debt Tracker

**Project Goal:** A web application that helps users track credit card purchases, automatically calculates interest-based payments, provides AI-powered insights for debt payoff strategies, and syncs payment reminders to Google Calendar.

**Target Audience:** Individuals managing credit card debt who want visibility into their spending, understand how interest compounds, and need structured guidance to become debt-free.

---

### 2.0 Core Functionality & User Journeys

#### Core Features

- **Credit Card Management** - Add, edit, and manage multiple credit cards with bank name, card name, limits, statement date, due date, interest rate, and minimum payment
- **Purchase Tracking** - Log transactions with categories, amounts, and descriptions
- **Payment Logging** - Manually record monthly payments with custom amounts, track payment history
- **Interest Calculator** - Auto-compute next month's payment with principal/interest breakdown
- **Debt Dashboard** - Visualize total debt, growth trends, and credit utilization
- **Analytics Dashboard** - Comprehensive charts and metrics for spending patterns, debt trends, payment history, and financial health
- **AI Insights** - Gemini-powered recommendations for debt payoff strategies
- **Calendar Sync** - Google Calendar integration for payment due date reminders

#### User Journeys

**UJ-1: First-Time Setup**

1. User MUST authenticate via Google OAuth
2. User MUST add at least one credit card with:
   - Bank name (e.g. BDO, BPI, Metrobank)
   - Card name (e.g. Gold Mastercard, Platinum Visa)
   - Credit limit
   - Current balance/amount owed
   - Statement date (day of month)
   - Due date/deadline (day of month)
   - Interest rate (monthly %)
   - Minimum payment amount
3. System SHOULD display empty dashboard with prompts to add purchases
4. User MAY connect Google Calendar for payment reminders

**UJ-2: Log a Purchase**

1. User MUST select a credit card from their list
2. User MUST enter purchase amount and date
3. User SHOULD select a category (food, gas, subscriptions, etc.)
4. User MAY add a description
5. System MUST update card balance and recalculate next payment

**UJ-3: View Dashboard**

1. System MUST display credit summary at top:
   - Total Credit Limit (sum of all cards)
   - Total Balance/Debt (sum of all outstanding)
   - Total Available Credit (total limit - total balance)
   - Overall Utilization %
2. System MUST show per-card summary:
   - Bank name + Card name
   - Credit Limit
   - Current Balance
   - Available Credit
   - Utilization %
   - Next payment amount and due date
3. System SHOULD display debt trend chart (last 6 months)
4. System SHOULD highlight cards with high utilization (>70%)

**UJ-4: Get AI Insights**

1. User MUST have at least one card with purchases to receive insights
2. System MUST generate 3-5 personalized insights using Gemini
3. Insights SHOULD include: payoff strategy, spending alerts, interest savings tips
4. User MAY dismiss or mark insights as "applied"

**UJ-5: Log a Payment**

1. User MUST select a credit card from their list
2. User MUST enter payment amount (custom amount, not just minimum)
3. User MUST enter payment date
4. System MUST calculate principal vs. interest breakdown
5. System MUST deduct payment from card balance
6. System SHOULD mark the month as "paid" on the dashboard
7. System MUST recalculate next month's payment with updated balance

**UJ-6: View Payment History**

1. User MUST be able to see all payments made per card
2. System MUST display: date, amount, principal paid, interest paid
3. User SHOULD see running total of interest paid over time
4. User MAY filter payments by date range

**UJ-7: Sync Calendar**

1. User MUST authorize Google Calendar access via OAuth
2. System MUST create calendar events for each card's payment due date
3. System SHOULD set reminders at 1 day and 3 days before due date
4. System MUST update events when payment amounts change
5. System SHOULD mark calendar event as complete when payment is logged

**UJ-8: View Analytics Dashboard**

1. User MUST be able to access analytics from main navigation
2. System MUST display the following charts/metrics:
   - **Credit Summary Cards**:
     - Total Credit Limit (₱)
     - Total Available Credit (₱)
     - Total Balance/Debt (₱)
     - Overall Utilization (%)
   - **Debt Overview**: Total debt across all cards (in PHP), debt by bank/card
   - **Debt Trend**: Line chart showing debt over time (3/6/12 months)
   - **Available Credit Trend**: Line chart showing available credit over time
   - **Spending by Category**: Pie/donut chart of purchases by category
   - **Monthly Spending**: Bar chart comparing spending month-over-month
   - **Payment History**: Timeline of all payments made
   - **Interest Paid**: Total interest paid (monthly and cumulative)
   - **Credit Utilization**: Per-card and overall utilization percentage with visual bars
   - **Upcoming Payments**: Cards due in next 7/14/30 days
   - **Per-Bank Summary**: Credit limit, balance, available credit grouped by bank
3. User SHOULD be able to filter by date range
4. User SHOULD be able to filter by bank (BDO, BPI, etc.)
5. User SHOULD be able to filter by specific card(s)
6. User MAY export analytics data as PDF or CSV
7. System MUST display AI-powered suggestions based on analytics:
   - Spending pattern insights ("You spent 45% more on dining this month")
   - Optimal payment strategy ("Pay BDO card first - highest interest rate")
   - Debt-free projection ("At current rate, debt-free by March 2026")
   - Savings opportunities ("Reducing subscriptions could save ₱2,500/month")
   - Warning alerts ("Credit utilization above 80% - may affect credit score")

---

### 3.0 Data Models

```
User:
  id          (REQUIRED, uuid, primary key)
  email       (REQUIRED, string, unique, max 255)
  name        (REQUIRED, string, max 100)
  googleId    (REQUIRED, string, unique)
  calendarSyncEnabled (OPTIONAL, boolean, default false)
  createdAt   (REQUIRED, timestamp, auto-generated)
  updatedAt   (REQUIRED, timestamp, auto-updated)

CreditCard:
  id              (REQUIRED, uuid, primary key)
  userId          (REQUIRED, uuid, foreign key -> User.id)
  bankName        (REQUIRED, string, max 100, e.g. "BDO", "BPI", "Metrobank")
  cardName        (REQUIRED, string, max 100, e.g. "Gold Mastercard", "Platinum Visa")
  lastFour        (OPTIONAL, string, exactly 4 digits)
  creditLimit     (REQUIRED, decimal, min 0, total credit limit for this card)
  currentBalance  (REQUIRED, decimal, default 0, current outstanding amount)
  availableCredit (COMPUTED, decimal, = creditLimit - currentBalance)
  statementDate   (REQUIRED, integer, range 1-31, day of month statement is generated)
  dueDate         (REQUIRED, integer, range 1-31, payment deadline day)
  interestRate    (REQUIRED, decimal, range 0.00-99.99, monthly interest rate %)
  minimumPayment  (REQUIRED, decimal, min 0, fixed minimum payment amount)
  createdAt       (REQUIRED, timestamp)
  updatedAt       (REQUIRED, timestamp)

  // Computed fields (not stored, calculated on read):
  // availableCredit = creditLimit - currentBalance
  // utilizationPercent = (currentBalance / creditLimit) * 100

UserCreditSummary (Computed/Virtual - aggregated from all cards):
  totalCreditLimit     (COMPUTED, decimal, sum of all card creditLimit)
  totalBalance         (COMPUTED, decimal, sum of all card currentBalance)
  totalAvailableCredit (COMPUTED, decimal, = totalCreditLimit - totalBalance)
  overallUtilization   (COMPUTED, decimal, = (totalBalance / totalCreditLimit) * 100)

Purchase:
  id          (REQUIRED, uuid, primary key)
  cardId      (REQUIRED, uuid, foreign key -> CreditCard.id)
  amount      (REQUIRED, decimal, min 0.01)
  date        (REQUIRED, date)
  category    (REQUIRED, enum: [food, gas, groceries, subscriptions, shopping, travel, utilities, healthcare, entertainment, other])
  description (OPTIONAL, string, max 255)
  createdAt   (REQUIRED, timestamp)

Payment:
  id          (REQUIRED, uuid, primary key)
  cardId      (REQUIRED, uuid, foreign key -> CreditCard.id)
  amount      (REQUIRED, decimal, min 0.01)
  date        (REQUIRED, date)
  billingMonth (REQUIRED, string, format "YYYY-MM", e.g. "2024-12")
  principalPaid (REQUIRED, decimal)
  interestPaid  (REQUIRED, decimal)
  balanceAfter  (REQUIRED, decimal, balance remaining after payment)
  notes       (OPTIONAL, string, max 255)
  createdAt   (REQUIRED, timestamp)

MonthlyStatement:
  id          (REQUIRED, uuid, primary key)
  cardId      (REQUIRED, uuid, foreign key -> CreditCard.id)
  billingMonth (REQUIRED, string, format "YYYY-MM")
  openingBalance (REQUIRED, decimal)
  purchases   (REQUIRED, decimal, total purchases this month)
  interestCharged (REQUIRED, decimal)
  minimumDue  (REQUIRED, decimal)
  totalDue    (REQUIRED, decimal)
  amountPaid  (REQUIRED, decimal, default 0)
  isPaid      (REQUIRED, boolean, default false, true if amountPaid >= minimumDue)
  paidInFull  (REQUIRED, boolean, default false, true if amountPaid >= totalDue)
  dueDate     (REQUIRED, date)
  createdAt   (REQUIRED, timestamp)

Insight:
  id          (REQUIRED, uuid, primary key)
  userId      (REQUIRED, uuid, foreign key -> User.id)
  type        (REQUIRED, enum: [payoff_strategy, spending_alert, savings_tip, utilization_warning])
  title       (REQUIRED, string, max 100)
  message     (REQUIRED, string, max 500)
  potentialSavings (OPTIONAL, decimal)
  isRead      (REQUIRED, boolean, default false)
  isDismissed (REQUIRED, boolean, default false)
  createdAt   (REQUIRED, timestamp)

CalendarEvent:
  id          (REQUIRED, uuid, primary key)
  cardId      (REQUIRED, uuid, foreign key -> CreditCard.id)
  googleEventId (REQUIRED, string)
  dueDate     (REQUIRED, date)
  syncedAt    (REQUIRED, timestamp)
```

---

### 4.0 Essential Error Handling

| Scenario                                | App Behavior                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| Google OAuth fails                      | Display "Authentication failed. Please try again." with retry button         |
| Invalid APR entered (>100% or negative) | Show inline validation: "APR must be between 0 and 99.99%"                   |
| Purchase amount <= 0                    | Prevent submission: "Amount must be greater than $0.00"                      |
| Payment amount <= 0                     | Prevent submission: "Payment must be greater than $0.00"                     |
| Payment exceeds balance                 | Warn but allow: "Payment ($X) exceeds balance ($Y). Continue?"               |
| Payment for future date                 | Prevent submission: "Payment date cannot be in the future"                   |
| Duplicate payment same day              | Warn: "You already logged a payment for this date. Add another?"             |
| Gemini API unavailable                  | Show cached insights if available, else "Insights temporarily unavailable"   |
| Google Calendar API fails               | Log error, show toast: "Calendar sync failed. We'll retry automatically."    |
| Database connection lost                | Show "Connection error. Your data is safe. Retrying..." with spinner         |
| Card deletion with existing purchases   | Confirm dialog: "This will delete X purchases and Y payments. Are you sure?" |
| Duplicate card name                     | Warn but allow: "You already have a card named X. Continue anyway?"          |

---

## Part 2: Advanced Specifications

---

### 5.0 Formal Project Controls & Scope

**Document Control**
| Field | Value |
|-------|-------|
| Version | 1.0 |
| Status | Draft |
| Last Updated | 2024-12-31 |
| Author | System Generated |

**In Scope**

- Single-user web application
- Manual purchase entry
- Support for 1-10 credit cards per user
- Monthly compound interest calculation
- AI insights via Google Gemini
- Google Calendar integration
- Responsive web design (mobile-friendly)

**Out of Scope**

- Bank API integration (Plaid) - Future enhancement
- Receipt OCR/scanning - Future enhancement
- Multi-user/household accounts - Future enhancement
- Native mobile apps - Future enhancement
- Budgeting features - Separate product
- Actual payment processing - Users pay cards directly

**Glossary**
| Term | Definition |
|------|------------|
| APR | Annual Percentage Rate - yearly interest rate on the card |
| Utilization | Percentage of credit limit currently used |
| Avalanche Method | Pay highest APR card first to minimize interest |
| Snowball Method | Pay smallest balance first for psychological wins |
| Principal | The original amount borrowed (purchase amount) |

---

### 6.0 Granular & Traceable Requirements

| ID      | Requirement               | Description                                                  | Priority |
| ------- | ------------------------- | ------------------------------------------------------------ | -------- |
| REQ-001 | Google OAuth Login        | Users authenticate exclusively via Google OAuth 2.0          | P0       |
| REQ-002 | Add Credit Card           | User can add card with name, APR, limit, due day             | P0       |
| REQ-003 | Log Purchase              | User can log purchase with amount, date, category            | P0       |
| REQ-004 | Calculate Interest        | System computes monthly interest: balance \* (APR/12)        | P0       |
| REQ-005 | Display Next Payment      | Show minimum payment: max(balance \* minPaymentPercent, $25) | P0       |
| REQ-006 | Debt Dashboard            | Display total debt, per-card balances, utilization           | P0       |
| REQ-007 | Log Payment               | User can manually enter payment amount for any card          | P0       |
| REQ-008 | Mark Month Paid           | System marks billing month as paid when payment logged       | P0       |
| REQ-009 | Payment History           | Display all payments with principal/interest breakdown       | P0       |
| REQ-010 | Balance Update            | System deducts payment and recalculates next payment         | P0       |
| REQ-011 | AI Insights               | Generate 3-5 insights using Gemini on dashboard load         | P1       |
| REQ-012 | Calendar Sync             | Create Google Calendar events for payment due dates          | P1       |
| REQ-013 | Calendar Paid Status      | Mark calendar event complete when payment logged             | P1       |
| REQ-014 | Debt Trend Chart          | Show 6-month debt trend line chart                           | P1       |
| REQ-015 | Edit/Delete Card          | User can modify or remove credit cards                       | P1       |
| REQ-016 | Edit/Delete Purchase      | User can modify or remove purchases                          | P1       |
| REQ-017 | Edit/Delete Payment       | User can modify or remove payment records                    | P1       |
| REQ-018 | Interest Paid Total       | Show cumulative interest paid across all cards               | P1       |
| REQ-019 | Category Analytics        | Pie chart of spending by category                            | P1       |
| REQ-020 | Analytics Dashboard       | Comprehensive dashboard with all charts and metrics          | P1       |
| REQ-021 | Debt Trend Chart          | Line chart showing debt over 3/6/12 months                   | P1       |
| REQ-022 | Monthly Spending Chart    | Bar chart comparing month-over-month spending                | P1       |
| REQ-023 | Filter by Bank            | Filter all views by bank name                                | P1       |
| REQ-024 | Filter by Card            | Filter all views by specific card                            | P1       |
| REQ-025 | Filter by Date Range      | Filter all views by custom date range                        | P1       |
| REQ-026 | AI Analytics Insights     | Gemini-powered suggestions based on analytics data           | P1       |
| REQ-027 | Debt-Free Projection      | AI calculates projected debt-free date                       | P1       |
| REQ-028 | Export Data               | Export transactions and payments as CSV/PDF                  | P2       |
| REQ-029 | Payment Notes             | User can add notes to payment records                        | P2       |
| REQ-030 | PHP Currency              | All amounts displayed in Philippine Peso (₱)                 | P0       |
| REQ-031 | Available Credit Per Card | Display available credit (limit - balance) per card          | P0       |
| REQ-032 | Total Credit Limit        | Display sum of all card credit limits                        | P0       |
| REQ-033 | Total Available Credit    | Display total available credit across all cards              | P0       |
| REQ-034 | Credit Summary Dashboard  | Show credit summary cards at top of dashboard                | P0       |
| REQ-035 | Per-Bank Credit Summary   | Group and display credit metrics by bank                     | P1       |
| REQ-036 | Available Credit Trend    | Line chart showing available credit over time                | P1       |

---

### 7.0 Measurable Non-Functional Requirements

**Performance**
| Metric | Acceptance Criteria |
|--------|---------------------|
| Page Load | Dashboard MUST load in < 2 seconds on 4G connection |
| API Response | All API endpoints MUST respond in < 500ms |
| AI Insights | Gemini insights MUST generate in < 5 seconds |

**Accuracy**
| Metric | Acceptance Criteria |
|--------|---------------------|
| Interest Calculation | MUST be accurate to 2 decimal places |
| Balance Updates | MUST reflect purchases within 1 second of submission |

**Reliability**
| Metric | Acceptance Criteria |
|--------|---------------------|
| Uptime | 99.5% availability (excluding planned maintenance) |
| Data Durability | Zero data loss - PostgreSQL with daily backups |

**Security**
| Metric | Acceptance Criteria |
|--------|---------------------|
| Authentication | Google OAuth 2.0 with secure token storage |
| Data Encryption | All data encrypted at rest and in transit (TLS 1.3) |
| No Card Numbers | System MUST NOT store full credit card numbers |

**Scalability**
| Metric | Acceptance Criteria |
|--------|---------------------|
| Users | Support up to 10,000 concurrent users |
| Data | Support up to 100,000 purchases per user |

---

### 8.0 Technical & Architectural Constraints

**Technology Stack**
| Layer | Technology |
|-------|------------|
| Architecture | Monolith (single Next.js application) |
| Frontend | Next.js 14+ (App Router), React 18, Tailwind CSS |
| Backend | Next.js API Routes / Server Actions |
| Database | PostgreSQL via Prisma ORM |
| Database UI | Teable (self-hosted, connects to same PostgreSQL) |
| Auth | NextAuth.js with Google Provider |
| AI | Google Gen AI SDK (`@google/genai`) - Gemini 2.0 Flash |
| Calendar | Google Calendar API (`googleapis`) |
| CI/CD | Dagger.io (TypeScript SDK) |
| Hosting | Railway (Next.js + PostgreSQL + Teable) |

**Key Dependencies**

```json
{
  "next": "^14.x",
  "@google/genai": "^1.x",
  "googleapis": "^144.x",
  "@prisma/client": "^6.x",
  "next-auth": "^4.x",
  "tailwindcss": "^3.x",
  "recharts": "^2.x"
}
```

**Dev Dependencies**

```json
{
  "@dagger.io/dagger": "^0.14.x",
  "typescript": "^5.x",
  "vitest": "^2.x",
  "@testing-library/react": "^16.x",
  "eslint": "^9.x",
  "prettier": "^3.x"
}
```

**Code Examples**

_Google Gen AI SDK - Insights Generation:_

```typescript
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

// Generate insights from spending data (Philippine Peso)
const response = await ai.models.generateContent({
  model: "gemini-2.0-flash",
  contents: `Analyze this credit card data for a user in the Philippines.
    All amounts are in Philippine Peso (₱).

    - Total Debt: ₱${totalDebt.toLocaleString()}
    - Cards: ${JSON.stringify(cards)} // includes bankName, cardName, interestRate
    - Recent Spending by Category: ${JSON.stringify(spendingByCategory)}
    - Payment History: ${JSON.stringify(payments)}
    - Monthly Interest Rates per Card: ${JSON.stringify(interestRates)}

    Provide 5 actionable insights:
    1. Spending pattern analysis (compare to previous month)
    2. Optimal payment strategy (which card to pay first and why)
    3. Debt-free projection (estimated date at current payment rate)
    4. Savings opportunities (specific category recommendations)
    5. Warning alerts (utilization, missed payments, high interest)

    Return as JSON array with { type, title, message, potentialSavings, priority } objects.
    Types: "spending", "strategy", "projection", "savings", "warning"`,
});

const insights = JSON.parse(response.text);
```

_Google Calendar API - Payment Reminder:_

```typescript
import { google } from "googleapis";

const calendar = google.calendar({ version: "v3", auth: oauthClient });

// Create payment reminder (Philippine Peso)
await calendar.events.insert({
  calendarId: "primary",
  requestBody: {
    summary: `💳 ${bankName} ${cardName} Payment Due - ₱${amount.toLocaleString()}`,
    description: `Bank: ${bankName}\nCard: ${cardName}\nMinimum: ₱${minPayment.toLocaleString()}\nBalance: ₱${balance.toLocaleString()}`,
    start: { date: dueDate },
    end: { date: dueDate },
    reminders: {
      useDefault: false,
      overrides: [
        { method: "popup", minutes: 1440 }, // 1 day before
        { method: "popup", minutes: 4320 }, // 3 days before
      ],
    },
  },
});
```

**Architecture: Monolith**

- Single Next.js application containing all features
- No microservices - all logic in one deployable unit
- Shared database, shared codebase, single deployment
- Simpler to develop, test, and deploy for MVP stage

**Project Structure**

```
debtfree/
├── src/                          # Source code
│   ├── app/                      # Next.js App Router
│   │   ├── (auth)/              # Auth routes (login, callback)
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── callback/
│   │   │       └── page.tsx
│   │   ├── (dashboard)/         # Protected dashboard routes
│   │   │   ├── page.tsx         # Main dashboard
│   │   │   ├── layout.tsx       # Dashboard layout with nav
│   │   │   ├── cards/           # Credit card management
│   │   │   │   ├── page.tsx     # List all cards
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx # Add new card form
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx # View card details
│   │   │   │       └── edit/
│   │   │   │           └── page.tsx
│   │   │   ├── purchases/       # Purchase tracking
│   │   │   │   ├── page.tsx     # List purchases
│   │   │   │   └── new/
│   │   │   │       └── page.tsx # Log new purchase
│   │   │   ├── payments/        # Payment logging
│   │   │   │   ├── page.tsx     # Payment history
│   │   │   │   └── new/
│   │   │   │       └── page.tsx # Log new payment
│   │   │   └── analytics/       # Analytics dashboard
│   │   │       └── page.tsx
│   │   ├── api/                 # API routes
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts
│   │   │   ├── cards/
│   │   │   │   ├── route.ts     # GET all, POST new
│   │   │   │   └── [id]/
│   │   │   │       └── route.ts # GET, PUT, DELETE
│   │   │   ├── purchases/
│   │   │   │   ├── route.ts
│   │   │   │   └── [id]/
│   │   │   │       └── route.ts
│   │   │   ├── payments/
│   │   │   │   ├── route.ts
│   │   │   │   └── [id]/
│   │   │   │       └── route.ts
│   │   │   ├── insights/
│   │   │   │   └── route.ts     # Gemini AI endpoints
│   │   │   ├── analytics/
│   │   │   │   └── route.ts     # Analytics data
│   │   │   └── calendar/
│   │   │       ├── sync/
│   │   │       │   └── route.ts # Sync to Google Calendar
│   │   │       └── webhook/
│   │   │           └── route.ts # Calendar webhooks
│   │   ├── layout.tsx           # Root layout
│   │   ├── page.tsx             # Landing page
│   │   └── globals.css
│   │
│   ├── components/              # React components
│   │   ├── ui/                  # Reusable UI components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── modal.tsx
│   │   │   ├── toast.tsx
│   │   │   └── loading.tsx
│   │   ├── forms/               # Form components
│   │   │   ├── card-form.tsx
│   │   │   ├── purchase-form.tsx
│   │   │   └── payment-form.tsx
│   │   ├── cards/               # Card-related components
│   │   │   ├── card-list.tsx
│   │   │   ├── card-summary.tsx
│   │   │   └── credit-summary.tsx
│   │   ├── charts/              # Recharts visualizations
│   │   │   ├── debt-trend-chart.tsx
│   │   │   ├── spending-pie-chart.tsx
│   │   │   ├── monthly-bar-chart.tsx
│   │   │   ├── utilization-chart.tsx
│   │   │   └── available-credit-chart.tsx
│   │   ├── insights/            # AI insights display
│   │   │   ├── insight-card.tsx
│   │   │   └── insights-panel.tsx
│   │   ├── dashboard/           # Dashboard components
│   │   │   ├── credit-summary-cards.tsx
│   │   │   ├── upcoming-payments.tsx
│   │   │   └── quick-actions.tsx
│   │   └── layout/              # Layout components
│   │       ├── navbar.tsx
│   │       ├── sidebar.tsx
│   │       └── footer.tsx
│   │
│   ├── lib/                     # Business logic & utilities
│   │   ├── services/            # Core business services
│   │   │   ├── card.service.ts
│   │   │   ├── purchase.service.ts
│   │   │   ├── payment.service.ts
│   │   │   ├── interest.service.ts
│   │   │   ├── analytics.service.ts
│   │   │   ├── insights.service.ts
│   │   │   └── calendar.service.ts
│   │   ├── validators/          # Zod schemas for validation
│   │   │   ├── card.schema.ts
│   │   │   ├── purchase.schema.ts
│   │   │   └── payment.schema.ts
│   │   ├── hooks/               # Custom React hooks
│   │   │   ├── use-cards.ts
│   │   │   ├── use-analytics.ts
│   │   │   └── use-insights.ts
│   │   ├── db.ts                # Prisma client singleton
│   │   ├── auth.ts              # NextAuth configuration
│   │   ├── gemini.ts            # Google Gen AI client
│   │   ├── calendar.ts          # Google Calendar client
│   │   ├── utils.ts             # General utilities
│   │   └── constants.ts         # App constants (categories, banks)
│   │
│   ├── types/                   # TypeScript types
│   │   ├── card.types.ts
│   │   ├── purchase.types.ts
│   │   ├── payment.types.ts
│   │   ├── analytics.types.ts
│   │   └── insight.types.ts
│   │
│   └── styles/                  # Additional styles
│       └── charts.css
│
├── prisma/                      # Database
│   ├── schema.prisma            # Database schema
│   ├── migrations/              # Migration files
│   └── seed.ts                  # Seed data for development
│
├── devend/                      # DevOps & Deployment
│   ├── dagger/                  # Dagger.io CI/CD pipelines
│   │   ├── pipeline.ts          # Main CI/CD pipeline
│   │   ├── build.ts             # Build pipeline
│   │   ├── test.ts              # Test pipeline
│   │   └── deploy.ts            # Vercel deploy pipeline
│   ├── scripts/                 # DevOps scripts
│   │   ├── setup.sh             # Initial setup script
│   │   ├── migrate.sh           # Database migration script
│   │   └── seed.sh              # Seed database script
│   ├── docs/                    # Deployment documentation
│   │   └── DEPLOYMENT.md        # Step-by-step deployment guide
│   └── .env.example             # Environment template
│
├── tests/                       # Test files
│   ├── unit/                    # Unit tests
│   │   ├── services/
│   │   └── utils/
│   ├── integration/             # Integration tests
│   │   └── api/
│   └── e2e/                     # End-to-end tests
│       └── flows/
│
├── public/                      # Static assets
│   ├── icons/
│   └── images/
│
├── .github/                     # GitHub workflows
│   └── workflows/
│       └── ci.yml               # Triggers Dagger pipeline
│
├── .env.example                 # Environment template
├── .env.local                   # Local environment (git ignored)
├── .gitignore
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── vitest.config.ts
├── package.json
└── README.md
```

**Architectural Principles**

- Server-side rendering for SEO and performance
- API routes for all data mutations
- Optimistic UI updates for better UX
- Incremental Static Regeneration for dashboard
- Collocated business logic (services in `/lib` or `/services`)
- Single PostgreSQL database with Prisma ORM

**CI/CD: Dagger.io**

- Portable, programmable CI/CD pipelines
- TypeScript SDK for pipeline definitions
- Runs locally and in any CI environment (GitHub Actions, GitLab, etc.)
- Container-based builds for consistency

```typescript
// devend/dagger/pipeline.ts
import { connect } from "@dagger.io/dagger";

connect(async (client) => {
  const source = client.host().directory(".", {
    exclude: ["node_modules", ".next"],
  });

  // Build and test pipeline
  const node = client
    .container()
    .from("node:20-alpine")
    .withDirectory("/app", source)
    .withWorkdir("/app")
    .withExec(["npm", "ci"])
    .withExec(["npm", "run", "lint"])
    .withExec(["npm", "run", "test"])
    .withExec(["npx", "prisma", "generate"])
    .withExec(["npm", "run", "build"]);

  // Run all checks
  await node.sync();

  console.log("✅ All checks passed! Ready for Railway deployment.");
});
```

```typescript
// devend/dagger/deploy.ts
import { connect } from "@dagger.io/dagger";

connect(async (client) => {
  const source = client.host().directory(".", {
    exclude: ["node_modules", ".next"],
  });

  // Deploy to Railway using Railway CLI
  const railway = client
    .container()
    .from("node:20-alpine")
    .withDirectory("/app", source)
    .withWorkdir("/app")
    .withExec(["npm", "install", "-g", "@railway/cli"])
    .withSecretVariable(
      "RAILWAY_TOKEN",
      client.setSecret("railway-token", process.env.RAILWAY_TOKEN!),
    )
    .withEnvVariable("RAILWAY_TOKEN", process.env.RAILWAY_TOKEN!)
    .withExec(["railway", "up", "--service", "debtfree-app"]);

  const result = await railway.stdout();
  console.log("🚀 Deployed to Railway:", result);
});
```

**Deployment Environment**

- Platform: Railway (https://railway.app)
- Services:
  - **PostgreSQL** - Primary database
  - **Teable** - Self-hosted database UI (connects to same PostgreSQL)
  - **Next.js App** - Main application
- CI/CD: Dagger.io pipelines triggered by GitHub Actions
- Environment Variables: Managed via Railway dashboard

**Railway Architecture**

```
┌─────────────────────────────────────────────────────────┐
│                      Railway Project                      │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │  PostgreSQL │◄───│   Teable    │    │  Next.js    │  │
│  │  (Database) │    │  (Admin UI) │    │    App      │  │
│  └──────▲──────┘    └─────────────┘    └──────┬──────┘  │
│         │                                      │         │
│         │         Prisma ORM                   │         │
│         └──────────────────────────────────────┘         │
│                                                           │
└─────────────────────────────────────────────────────────┘

External Services:
- Google OAuth (Authentication)
- Google Gemini API (AI Insights)
- Google Calendar API (Payment Reminders)
```

---

## Appendix B: Deployment Guide

**devend/docs/DEPLOYMENT.md**

````markdown
# DebtFree Deployment Guide (Railway + Teable)

## Architecture Overview

\`\`\`
Railway Project
├── PostgreSQL (shared database)
├── Teable (admin UI - connects to PostgreSQL)
└── Next.js App (connects to PostgreSQL via Prisma)
\`\`\`

---

## Prerequisites

1. Node.js 20+ installed
2. Railway account (https://railway.app)
3. Google Cloud Console project with:
   - OAuth 2.0 credentials (for Google login)
   - Gemini API enabled
   - Calendar API enabled
4. GitHub repository

---

## Step 1: Initial Setup

### Clone and Install

\`\`\`bash
git clone https://github.com/your-org/debtfree.git
cd debtfree
npm install
\`\`\`

### Set Up Environment

\`\`\`bash
cp devend/.env.example .env.local
\`\`\`

---

## Step 2: Railway Project Setup

### 2.1 Create Railway Project

1. Go to https://railway.app/new
2. Click "Empty Project"
3. Name it "debtfree"

### 2.2 Add PostgreSQL

1. Click "New" → "Database" → "PostgreSQL"
2. Wait for provisioning
3. Click on PostgreSQL → "Variables" tab
4. Copy `DATABASE_URL` for later

### 2.3 Deploy Teable (Admin UI)

1. Click "New" → "Template" → Search "Teable"
   OR Click "New" → "Docker Image" → `ghcr.io/teableio/teable:latest`
2. Configure environment variables:
   \`\`\`env

# Connect Teable to the same PostgreSQL

PRISMA_DATABASE_URL=${{Postgres.DATABASE_URL}}
PUBLIC_ORIGIN=https://teable-production-xxxx.up.railway.app
SECRET_KEY=generate-a-random-32-char-string
\`\`\` 3. Deploy and note the Teable URL

### 2.4 Deploy Next.js App

1. Click "New" → "GitHub Repo"
2. Select your repository
3. Configure environment variables (see Step 4)
4. Set build command: `npm run build`
5. Set start command: `npm start`

---

## Step 3: Google Cloud Setup

### OAuth 2.0 Credentials

1. Go to Google Cloud Console → APIs & Services → Credentials
2. Create OAuth 2.0 Client ID (Web application)
3. Add authorized origins:
   - `http://localhost:3000` (development)
   - `https://your-app.up.railway.app` (production)
4. Add authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google`
   - `https://your-app.up.railway.app/api/auth/callback/google`

### Enable APIs

1. Enable "Google Calendar API"
2. Enable "Generative Language API" (for Gemini)

### Get Gemini API Key

1. Go to Google AI Studio (https://aistudio.google.com)
2. Create API key
3. Copy to `GEMINI_API_KEY`

---

## Step 4: Configure Environment Variables

In Railway, click on your Next.js service → Variables:

\`\`\`env

# Database (reference Railway PostgreSQL)

DATABASE_URL=${{Postgres.DATABASE_URL}}

# Auth

GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
NEXTAUTH_SECRET=generate-with-openssl-rand-base64-32
NEXTAUTH_URL=https://your-app.up.railway.app

# AI

GEMINI_API_KEY=your-gemini-api-key

# Teable Admin URL (for reference)

TEABLE_URL=https://teable-production-xxxx.up.railway.app
\`\`\`

---

## Step 5: Database Migration

### Option A: Railway CLI

\`\`\`bash
railway link
railway run npx prisma migrate deploy
railway run npx prisma generate
\`\`\`

### Option B: Via Teable UI

1. Open your Teable URL
2. Create tables matching your Prisma schema
3. Teable will create them in the shared PostgreSQL

---

## Step 6: Verify Deployment

1. **Next.js App**: Visit `https://your-app.up.railway.app`
   - Test Google login
   - Add a credit card
   - Log a purchase

2. **Teable Admin**: Visit `https://teable-xxxx.up.railway.app`
   - You should see the same data in a spreadsheet view
   - Can manually edit records here

3. **Calendar Sync**: Add a card and check Google Calendar

---

## CI/CD with GitHub Actions

Create `.github/workflows/ci.yml`:
\`\`\`yaml
name: CI/CD

on:
push:
branches: [main]
pull_request:
branches: [main]

jobs:
test:
runs-on: ubuntu-latest
steps: - uses: actions/checkout@v4 - uses: actions/setup-node@v4
with:
node-version: '20' - run: npm ci - run: npm run lint - run: npm run test - run: npm run build

deploy:
needs: test
runs-on: ubuntu-latest
if: github.ref == 'refs/heads/main'
steps: - uses: actions/checkout@v4 - uses: railwayapp/railway-cli-action@v1
with:
railway-token: \${{ secrets.RAILWAY_TOKEN }} - run: railway up --service debtfree-app
\`\`\`

---

## Using Teable as Admin UI

### View & Edit Data

1. Open Teable URL
2. You'll see tables: Users, CreditCards, Purchases, Payments, etc.
3. Click any table to view data in spreadsheet format
4. Edit cells directly - changes reflect in the app immediately

### Useful for:

- Manually adjusting user data
- Bulk importing credit cards
- Fixing data issues
- Viewing analytics data
- Exporting to CSV

### Important Notes:

- Teable and Next.js share the SAME PostgreSQL database
- Changes in Teable are immediately visible in the app
- Be careful editing - there's no undo!

---

## Environment Variables Reference

| Variable             | Description                | Where to Get                     |
| -------------------- | -------------------------- | -------------------------------- |
| DATABASE_URL         | Postgres connection string | Railway → PostgreSQL → Variables |
| GOOGLE_CLIENT_ID     | OAuth client ID            | Google Cloud Console             |
| GOOGLE_CLIENT_SECRET | OAuth client secret        | Google Cloud Console             |
| GEMINI_API_KEY       | Gemini AI API key          | Google AI Studio                 |
| NEXTAUTH_SECRET      | Session encryption key     | `openssl rand -base64 32`        |
| NEXTAUTH_URL         | App URL                    | Your Railway domain              |
| TEABLE_URL           | Teable admin URL           | Railway → Teable service         |

---

## Railway Costs Estimate

| Service     | Estimated Cost        |
| ----------- | --------------------- |
| PostgreSQL  | ~$5/month (Starter)   |
| Teable      | ~$5/month (512MB RAM) |
| Next.js App | ~$5/month             |
| **Total**   | **~$15/month**        |

_Railway offers $5 free credit for hobby projects_

---

## Troubleshooting

### "OAuth redirect_uri mismatch"

- Ensure redirect URIs in Google Console match your Railway domain exactly
- Check for trailing slashes

### "Database connection failed"

- Use Railway's variable reference: `${{Postgres.DATABASE_URL}}`
- Ensure all services are in the same Railway project

### "Teable can't connect to database"

- Verify `PRISMA_DATABASE_URL` uses the same PostgreSQL
- Check Teable logs in Railway dashboard

### "Gemini API error"

- Verify API key is valid
- Check API quotas in Google Cloud Console

### "Data not syncing between app and Teable"

- They share the same database - check DATABASE_URL is identical
- Run `npx prisma migrate deploy` to ensure schema is current

### Calendar sync not working

- Ensure Calendar API is enabled
- Check OAuth scopes include calendar access
  \`\`\`

---

### 9.0 Assumptions, Dependencies & Risks

**Assumptions**
| ID | Assumption |
|----|------------|
| A1 | Users have a Google account for authentication |
| A2 | Users will manually enter purchases (no bank sync) |
| A3 | Interest is calculated using simple monthly compounding |
| A4 | Users are in the Philippines (PHP currency - Philippine Peso) |
| A5 | Gemini API will remain available and affordable |
| A6 | Philippine bank naming conventions (BDO, BPI, Metrobank, Security Bank, etc.) |

**Dependencies**
| ID | Dependency | Impact if Unavailable |
|----|------------|----------------------|
| D1 | Google OAuth | Users cannot log in |
| D2 | Google Gemini API | AI insights unavailable |
| D3 | Google Calendar API | Payment reminders won't sync |
| D4 | Vercel | Application inaccessible |
| D5 | PostgreSQL | All data operations fail |

**Risks**
| ID | Risk | Likelihood | Impact | Mitigation |
|----|------|------------|--------|------------|
| R1 | Gemini API rate limits | Medium | Medium | Implement caching, queue requests |
| R2 | Google deprecates Calendar API | Low | High | Abstract calendar service for easy swap |
| R3 | User enters incorrect APR | High | Medium | Validate against typical ranges, warn on outliers |
| R4 | Data breach | Low | Critical | Encrypt all data, no card numbers, security audit |
| R5 | Cost overrun from AI API | Medium | Medium | Set usage limits, monitor costs, cache responses |

---

## Appendix: Environment Variables

```env
# Database
DATABASE_URL="postgresql://..."

# Auth
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="https://..."

# AI
GEMINI_API_KEY="..."

# Calendar (uses same Google OAuth credentials)
```
````

---

## Functional Requirements

### User Authentication & Management

- FR1: Users can authenticate via Google OAuth 2.0
- FR2: Users can view and manage their profile (name, email, calendar sync preference)

### Credit Card Management

- FR3: Users can add credit cards with bank name, card name, credit limit, current balance, statement date, due date, interest rate, and minimum payment
- FR4: Users can view all their credit cards in a list
- FR5: Users can view detailed information for a specific credit card
- FR6: Users can edit credit card details
- FR7: Users can delete credit cards (with confirmation of related data)
- FR8: System computes available credit per card (credit limit - current balance)
- FR9: System computes utilization percentage per card ((current balance / credit limit) \* 100)

### Purchase Management

- FR10: Users can log purchases for any of their credit cards with amount, date, category, and description
- FR11: Users can select from predefined purchase categories (food, gas, groceries, subscriptions, shopping, travel, utilities, healthcare, entertainment, other)
- FR12: Users can view all purchases across their cards
- FR13: Users can edit purchase records
- FR14: Users can delete purchase records
- FR15: System updates card balance immediately when purchases are logged

### Payment Management

- FR16: Users can log payments for any of their credit cards with custom amount and date
- FR17: System calculates principal vs interest breakdown for each payment
- FR18: System deducts payment amount from card balance
- FR19: Users can view payment history per card showing date, amount, principal paid, interest paid
- FR20: System tracks billing month for each payment
- FR21: System marks billing months as paid when minimum payment is met
- FR22: System marks billing months as paid in full when total due is covered
- FR23: Users can filter payment history by date range
- FR24: Users can add notes to payment records

### Analytics & Insights

- FR25: System displays credit summary dashboard with total credit limit, total balance, total available credit, and overall utilization
- FR26: System displays per-card summaries with bank name, card name, limit, balance, available credit, utilization, next payment amount, and due date
- FR27: System displays debt trend chart showing debt over last 6 months
- FR28: System displays spending by category chart (pie/donut)
- FR29: System displays monthly spending bar chart comparing month-over-month spending
- FR30: System displays available credit trend over time
- FR31: System displays per-bank credit summaries
- FR32: System displays interest paid metrics (monthly and cumulative)
- FR33: System displays upcoming payments for cards due in next 7, 14, and 30 days
- FR34: System generates 3-5 AI-powered insights including payoff strategies, spending alerts, savings tips, and utilization warnings
- FR35: Users can dismiss or mark insights as applied
- FR36: System calculates and displays debt-free projection estimates
- FR37: System identifies and warns about cards with high utilization (>70%)

### Calendar Integration

- FR38: Users can authorize Google Calendar access via OAuth
- FR39: System creates calendar events for each card's payment due dates
- FR40: System sets calendar reminders at 1 day and 3 days before due dates
- FR41: System updates calendar events when payment amounts change
- FR42: System marks calendar events as complete when payments are logged

### Data Management

- FR43: Users can filter dashboard views by custom date range
- FR44: Users can filter analytics views by bank name
- FR45: Users can filter analytics views by specific credit card(s)
- FR46: Users can export purchase and payment data as CSV
- FR47: Users can export analytics data as PDF
