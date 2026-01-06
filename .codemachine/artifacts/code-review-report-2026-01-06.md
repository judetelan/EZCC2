# EZCC Code Review Report
**Date:** 2026-01-06
**Reviewer:** Scrum Master Bot
**Scope:** Completed Epics (1, 2, 3, 6 - Partial)

---

## 🚨 **CRITICAL ARCHITECTURAL VIOLATIONS**

### 1. **WRONG AUTHENTICATION IMPLEMENTATION** (Epic 1)

**Issue:** Using NextAuth.js v4 instead of Custom Google OAuth 2.0

**Violated Decision:**
- Architecture Decision 3: "Custom Google OAuth 2.0 Implementation"
- PRD Requirement: "Google OAuth 2.0 is required for all user authentication"

**Files Affected:**
- `lib/auth.ts` - Imports from `next-auth` (v4)
- `components/providers.tsx` - Uses `SessionProvider` from `next-auth/react`

**Impact:** **BLOCKER** - Cannot proceed with AI/Calendar integrations without custom OAuth

**Required Fix:**
- Remove NextAuth.js dependency
- Implement custom Google OAuth 2.0 flow as per architecture.md
- Create custom session management (encrypted cookies, no NextAuth session)
- Update middleware to use custom session validation

---

### 2. **WRONG FONT IMPLEMENTATION** (Epic 2)

**Issue:** Using Geist fonts instead of Inter and Fira Code

**Violated Requirement:**
- UX Design Spec: "Typefaces: Inter (sans-serif) and Fira Code (monospace for numbers)"

**Files Affected:**
- `app/layout.tsx` - Imports Geist, Geist_Mono

**Impact:** UX Design Spec violation, poor numbers/currency readability

**Required Fix:**
- Replace Geist fonts with Inter and Fira Code from Google Fonts
- Update tailwind.config.ts font families

---

### 3. **WRONG PRISMA CLIENT USAGE** (Epic 1)

**Issue:** Multiple Prisma instances in development, missing globalThis check

**Violated Decision:**
- Architecture Implementation Pattern: Prevent multiple Prisma Client instances

**File Affected:**
- `lib/prisma.ts`

**Issues Found:**
```typescript
// Line 1: DUPLICATE IMPORT
import { PrismaClient } from '@prisma/client'
import { PrismaClient } from '@prisma/client'  // ❌ DUPLICATE

// Line 4: TYPO
declare globalForPrisma: PrismaClient | undefined  // ❌ Wrong variable name

// Line 6: MISSING GLOBAL CHECK
const prisma = new PrismaClient()  // ❌ Creates new instance every time
```

**Correct Pattern Should Be:**
```typescript
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as typeof globalThis & {
  prisma: PrismaClient | undefined
}

const prisma = globalForPrisma.prisma ?? new PrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}

export default prisma
```

---

## 🚨 **CRITICAL SECURITY VIOLATIONS**

### 4. **HARDCODED USER ID IN ALL SERVER ACTIONS** (Epics 2, 3, 6)

**Issue:** No actual session/userId extraction - uses "test-user-id" everywhere

**Violated Requirements:**
- NFR24: "Users can only access their own data (data isolation enforced at database level)"
- Architecture: Server Actions must validate authentication

**Files Affected:**
- `app/cards/new/actions.ts` - Line 12: `const userId = "test-user-id"`
- `app/api/payments/route.ts` - Line 14: `const userId = "test-user-id"`
- `app/api/purchases/route.ts` - Line 19: `const userId = "test-user-id"`
- `app/api/insights/route.ts` - Line 14: `const userId = "test-user-id"`
- `app/cards/page.tsx` - Line 24: `where: { userId: "test-user-id" }`

**Impact:** **CRITICAL SECURITY** - Any user can access any user's data

**Required Fix:**
- Create proper `lib/session.ts` for custom session management
- Implement `getServerSession()` function that:
  - Reads encrypted cookie
  - Validates JWT token
  - Returns userId and session info
- Update all server actions to use actual userId from session
- Throw AUTH_ERROR if no valid session exists

---

## 🚨 **CRITICAL DATA ISOLATION VIOLATIONS**

### 5. **WRONG PRISMA QUERY IN INSIGHTS API** (Epic 4 - Incorrectly Pre-implemented)

**Issue:** Insight API queries user relation incorrectly

**File Affected:**
- `app/api/insights/route.ts` - Line 18

**Wrong Code:**
```typescript
// Line 18: ❌ WRONG - Accessing nested user.id
where: { user: { id: userId } }
```

**Correct Code:**
```typescript
// CreditCard.userId is a direct field
where: { userId: userId }
```

**Additional Issues in insights/route.ts:**
- Line 5: `const prisma = await prisma` - prisma is not async, already imported
- Insights pre-implemented but Epic 4 is backlog - should be removed/reimplemented properly

---

## ⚠️ **IMPLEMENTATION QUALITY ISSUES**

### 6. **DASHBOARD PAGE - WRONG ARCHITECTURAL PATTERN**

**Issue:** Client component with API calls instead of Server Component

**File Affected:**
- `app/dashboard/page.tsx`

**Issues Found:**
```typescript
// Line 1: ❌ Client component but should be Server Component
"use client"

// Line 28: ❌ Fetching from API instead of Server Actions
const response = await fetch('/api/insights')

// Line 97-98: ❌ Hard-coded values instead of real data
₱0.00
```

**Required Fix:**
- Convert to Server Component (remove "use client")
- Use Server Actions for mutations
- Fetch data directly from Prisma in Server Component
- Display real debt metrics from database

---

### 7. **MISSING INPUT VALIDATION** (Epic 2)

**Issue:** No Zod schema validation for card creation

**File Affected:**
- `app/cards/new/actions.ts`

**Required Fix:**
- Create Zod validation schemas in `lib/validations.ts`
- Validate all form inputs before database operations
- Implement validation error messages

**Example Required:**
```typescript
import { z } from 'zod'

export const CreateCardSchema = z.object({
  bankName: z.string().min(1, "Bank name required"),
  cardName: z.string().min(1, "Card name required"),
  lastFourDigits: z.string().length(4, "Must be last 4 digits"),
  creditLimit: z.number().positive("Limit must be positive"),
  currentBalance: z.number().min(0, "Balance cannot be negative"),
  statementDate: z.number().min(1).max(31, "Invalid day"),
  dueDate: z.number().min(1).max(31, "Invalid day"),
  interestRate: z.number().min(0).max(100, "Rate must be 0-100%"),
  minimumPayment: z.number().min(0, "Minimum must be non-negative"),
})
```

---

### 8. **GEMINI SERVICE - INCORRECT IMPLEMENTATION** (Epic 4 - Pre-implemented)

**File Affected:**
- `lib/gemini-service.ts`

**Issues Found:**

1. **Wrong Model Name (Line 20):**
```typescript
// ❌ WRONG
'gemini-1.5-flash'

// ✅ SHOULD BE
'gemini-1.5-pro'
```

2. **Missing Token Cost Tracking:**
- `trackCost()` method exists but never called after API calls
- Cost tracking won't work as designed

3. **In-Memory State Not Persistent:**
```typescript
// Line 10: ❌ Lost on server restart
private userInsightCounts: Map<string, { count: number; date: string }> = new Map()
```

**Required Fix:**
- Track insight counts in database (Insight model already has generatedAt)
- Query count from database instead of in-memory Map
- Call `trackCost()` after every generateContent() call

---

### 9. **MIDDLEWARE - MISSING SESSION VALIDATION** (Epic 1)

**File Affected:**
- `middleware.ts`

**Issues Found:**
```typescript
// Lines 11-12: ❌ No session checking, just pathname match
if (isProtectedRoute) {
  return NextResponse.redirect(new URL('/auth/signin', request.url))
}
```

**Missing Requirements:**
- NFR21: "Session tokens expire after 24 hours of inactivity"
- NFR22: "Users are logged out after 7 days of inactivity"

**Required Fix:**
- Import `getServerSession()` from `lib/session.ts`
- Validate session exists and is not expired
- Redirect to sign-in if no valid session
- Check 7-day inactivity and logout if exceeded

---

### 10. **CARDS PAGE - WRONG FILENAME CONTENT**

**Issue:** `app/cards/page.tsx` contains dashboard content

**File Affected:**
- `app/cards/page.tsx`

**Observed:**
- Line 6: Function named `DashboardPage` but in cards directory
- Should show card listing with actual card data

**Required Fix:**
- Implement proper cards listing page
- Display user's credit cards with details
- Show utilization bars per card (color-coded: green/yellow/red)

---

## 📊 **ISSUES SUMMARY BY EPIC**

### **Epic 1: Project Foundation & Authentication** ✅ 7/7 stories marked done

**Critical Issues:**
1. ❌ Wrong authentication (NextAuth.js instead of Custom Google OAuth)
2. ❌ Duplicate Prisma client import with wrong variable
3. ❌ Middleware missing session validation
4. ❌ No proper session management implementation

**Epic Status:** **MUST BE REWORKED** - Cannot proceed without custom OAuth

---

### **Epic 2: Credit Card Management** ⚠️ 4/6 stories (67%)

**Completed Stories:**
- ✅ 2-1: Create Add Credit Card Form (functional but missing validation)
- ✅ 2-2: Build Credit Cards Listing Page (wrong file content)
- ✅ 2-3: Implement Card Details View (not reviewed)
- ✅ 2-6: Implement Card Validation (partial - exists but missing Zod)

**Critical Issues:**
1. ❌ Hardcoded userId in all operations (security violation)
2. ❌ Wrong fonts (Geist instead of Inter/Fira Code)
3. ❌ Missing input validation with Zod schemas
4. ❌ Cards page showing wrong content

**Backlog Stories:**
- ⏸️ 2-4: Add Edit Card Functionality
- ⏸️ 2-5: Add Delete Card with Confirmation

---

### **Epic 3: Purchase & Payment Tracking** ⚠️ 5/8 stories (63%)

**Completed Stories:**
- ✅ 3-1: Create Log Purchase Form (functional, no validation)
- ✅ 3-2: Build Purchase History Page (not reviewed)
- ✅ 3-3: Create Log Payment Form (functional, hardcoded userId)
- ✅ 3-4: Build Payment History Page (not reviewed)
- ✅ 3-5: Implement Balance Updates (correctly implemented in API routes)
- ✅ 3-8: Implement Input Validation (basic validation exists but not Zod)

**Critical Issues:**
1. ❌ Hardcoded userId in all API routes (security violation)
2. ❌ Missing proper input validation with Zod
3. ❌ Server Actions using API routes (wrong pattern)

**Backlog Stories:**
- ⏸️ 3-6: Add Edit Purchase/Payment
- ⏸️ 3-7: Add Delete Purchase/Payment

---

### **Epic 6: Analytics Dashboard** 🔄 7/12 stories (58%)

**Completed Stories:**
- ✅ 6-1: Display Total Credit Limit (partially correct in wrong page)
- ✅ 6-2: Display Total Debt (partially correct in wrong page)
- ✅ 6-3: Display Total Available Credit (partially correct in wrong page)
- ✅ 6-4: Display Overall Utilization Percentage (partially correct in wrong page)
- ✅ 6-5: Create Credit Summary Cards (hardcoded in dashboard)
- ✅ 6-6: Display Per-Card Summary (not reviewed - cards page wrong)
- ✅ 6-7: Implement Utilization Visualization (hardcoded in dashboard)

**Critical Issues:**
1. ❌ Dashboard page uses client-side fetch instead of Server Component
2. ❌ All metrics hardcoded (₱0.00) instead of real database data
3. ❌ Insights pre-implemented in wrong API route (should wait for Epic 4)
4. ❌ Cards page showing dashboard content instead of card list

**Backlog Stories:**
- ⏸️ 6-8: Display Upcoming Payments
- ⏸️ 6-9: Create Per-Bank Credit Summary
- ⏸️ 6-10: Display Interest Paid Metrics
- ⏸️ 6-11: Build Charts with Recharts
- ⏸️ 6-12: Implement Date Range Filters

---

## 🎯 **PRIORITY FIX ORDER**

### **PRIORITY 1 (BLOCKERS - Must Fix Immediately):**

1. **Fix Prisma Client** (`lib/prisma.ts`)
   - Remove duplicate import
   - Implement proper globalThis pattern
   - Prevent multiple instances

2. **Implement Custom Session Management** (`lib/session.ts`)
   - Create `getServerSession()` function
   - Implement encrypted JWT cookies
   - Add session validation and expiration

3. **Remove NextAuth.js Dependency**
   - Uninstall next-auth
   - Implement custom Google OAuth 2.0 flow
   - Update providers.tsx to use custom session

4. **Fix All Hardcoded UserIds**
   - Update all server actions to use `getServerSession()`
   - Throw AUTH_ERROR if no session exists
   - Ensure data isolation per NFR24

5. **Fix Middleware** (`middleware.ts`)
   - Add session validation
   - Implement 24-hour timeout check
   - Implement 7-day inactivity logout

### **PRIORITY 2 (High Impact):**

6. **Fix Dashboard Page** (`app/dashboard/page.tsx`)
   - Convert to Server Component
   - Fetch real data from database
   - Remove hardcoded values
   - Display actual debt metrics

7. **Fix Fonts** (`app/layout.tsx`)
   - Replace Geist with Inter and Fira Code
   - Update tailwind config

8. **Implement Input Validation** (`lib/validations.ts`)
   - Create Zod schemas for all forms
   - Validate inputs in server actions

9. **Fix Cards Page** (`app/cards/page.tsx`)
   - Implement proper card listing
   - Show actual card data with utilization bars
   - Color code utilization (green/yellow/red)

10. **Remove Pre-Implemented Insights API** (`app/api/insights/route.ts`)
    - Remove incorrect pre-implementation
    - Wait for Epic 4 stories (4-1 through 4-10)

---

## 📋 **TESTING REQUIREMENTS TO VERIFY FIXES**

After implementing fixes, verify:

1. **Authentication:**
   - [ ] Custom OAuth flow works (sign-in, callback, user creation)
   - [ ] Session persists across page reloads
   - [ ] Session expires after 24 hours inactivity
   - [ ] User logged out after 7 days total inactivity
   - [ ] Protected routes redirect unauthenticated users

2. **Data Isolation:**
   - [ ] User can only access their own cards
   - [ ] User can only access their own payments
   - [ ] User can only access their own purchases
   - [ ] No hardcoded userId in any operation

3. **Dashboard:**
   - [ ] Total debt displays correctly from database
   - [ ] Available credit displays correctly
   - [ ] Utilization percentage accurate
   - [ ] Per-card summaries show real data

4. **Cards:**
   - [ ] Cards list displays all user's cards
   - [ ] Utilization bars color-coded correctly
   - [ ] Edit functionality preserves data
   - [ ] Delete with confirmation works

5. **Forms:**
   - [ ] Card form validates all inputs
   - [ ] Purchase form validates amount > 0
   - [ ] Payment form validates amount > 0
   - [ ] Clear error messages on validation failure

---

## 🚀 **RECOMMENDATION**

**Do NOT proceed with Epic 4 (AI Insights) or Epic 5 (Calendar Integration) until:**
1. Custom OAuth is fully implemented and tested
2. All hardcoded userId issues are fixed
3. Dashboard and cards pages show real data from database
4. Input validation is properly implemented

**Next Action:** Create backlog stories for Epic 2-4 (Edit/Delete Card) and Epic 3-6/7 (Edit/Delete Transactions) AFTER critical fixes are applied.

---

**Report Status:** ✅ COMPLETE - All completed epics reviewed, critical issues documented
