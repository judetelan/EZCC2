# Story 6.10: Display Interest Paid Metrics

Status: ready-for-dev

## Story

As a debt tracking user,
I want to see how much interest I've paid across all my credit cards,
so that I can understand the true cost of my debt and motivate myself to pay it down faster.

## Acceptance Criteria

1. [AC: FR72] Users can view total interest paid in current month across all cards
2. [AC: FR73] Users can view cumulative interest paid across all time
3. [AC: FR72] Interest paid metrics show total interest amount in PHP currency
4. [AC: FR72] Current month interest is calculated from payments in current billing month (YYYY-MM format)
5. [AC: FR73] Cumulative interest is calculated from sum of all payments across all time
6. [AC: FR31] Interest paid breakdown available (per-card summary shows interest portion)
7. [AC: UX Design] Interest metrics display prominently on dashboard or analytics page
8. [AC: NFR2] Interest metrics load in < 2 seconds (part of dashboard load)
9. [AC: Architecture] Data fetched via Server Component (no client-side fetch)
10. [AC: Data Isolation] Users can only view their own interest data (NFR24)

## Tasks / Subtasks

- [ ] Task 1: Create interest metrics Server Component (AC: 1-10)
  - [ ] Subtask 1.1: Create `app/dashboard/components/interest-metrics.tsx`
  - [ ] Subtask 1.2: Implement as Client Component (display component)
  - [ ] Subtask 1.3: Display current month interest prominently
  - [ ] Subtask 1.4: Display cumulative interest prominently
  - [ ] Subtask 1.5: Add comparison tooltip or detail view
- [ ] Task 2: Create interest metrics utility (AC: 2, 4, 5)
  - [ ] Subtask 2.1: Create `lib/interest-utils.ts` utility
  - [ ] Subtask 2.2: Implement `getMonthlyInterest(payments, currentMonth)` function
  - [ ] Subtask 2.3: Implement `getCumulativeInterest(payments)` function
  - [ ] Subtask 2.4: Calculate current month: filter payments by billingMonth = YYYY-MM
  - [ ] Subtask 2.5: Calculate cumulative: sum all payment.interestPaid across all payments
- [ ] Task 3: Integrate interest metrics into dashboard/analytics (AC: 7, 9, 10)
  - [ ] Subtask 3.1: Update `app/dashboard/page.tsx` (Server Component)
  - [ ] Subtask 3.2: Fetch all user's payments from database
  - [ ] Subtask 3.3: Call interest utility to calculate monthly and cumulative totals
  - [ ] Subtask 3.4: Pass calculated metrics to interest metrics component via props
  - [ ] Subtask 3.5: Add error handling for failed calculations
- [ ] Task 4: Add currency formatting (AC: 3)
  - [ ] Subtask 4.1: Format interest amounts in PHP with 2 decimal places
  - [ ] Subtask 4.2: Use `Intl.NumberFormat` with "en-PH" locale
  - [ ] Subtask 4.3: Ensure consistency with other currency displays
- [ ] Task 5: Test interest metrics functionality (AC: 1-10)
  - [ ] Subtask 5.1: Verify current month interest displays correctly
  - [ ] Subtask 5.2: Verify cumulative interest displays correctly
  - [ ] Subtask 5.3: Verify PHP currency formatting
  - [ ] Subtask 5.4: Verify prominent display on dashboard/analytics
  - [ ] Subtask 5.5: Verify dashboard load time < 2 seconds (NFR2)
  - [ ] Subtask 5.6: Verify data isolation (user can only see their own data)
  - [ ] Subtask 5.7: Test with no payments (should show ₱0.00 for both metrics)
  - [ ] Subtask 5.8: Test with single payment in current month
  - [ ] Subtask 5.9: Test with multiple payments across months

## Dev Notes

### CRITICAL: Fix Existing Issues Before Starting This Story

**BLOCKER - Must Complete First:**
1. **Fix Custom OAuth Implementation** (from code review report)
   - Remove NextAuth.js dependency
   - Implement `lib/session.ts` with `getServerSession()`
   - Update all hardcoded userId references to use actual session userId

2. **Fix Prisma Client** (from code review report)
   - Update `lib/prisma.ts` with proper globalThis pattern
   - Remove duplicate import and typo

3. **Fix Dashboard Page** (from code review report)
   - Convert `app/dashboard/page.tsx` to Server Component
   - Fetch real data from database
   - Remove hardcoded values (₱0.00)

4. **Fix Middleware** (from code review report)
   - Add session validation to `middleware.ts`

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Place interest metrics component in `app/dashboard/components/` (domain-specific)
- Place utility functions in `lib/interest-utils.ts`
- Use server-side calculation for data accuracy

### Architecture Compliance

**Server Component Pattern:**
- Dashboard/analytics page MUST be Server Component (no "use client" directive)
- Fetch payment data using Prisma in Server Component
- Calculate interest metrics using utility function
- Pass calculated metrics to interest metrics component via props

**Client Component for Display:**
- Interest metrics component can be Client Component (for display only)
- Use 'use client' directive
- Receive metrics via props (no data fetching in Client Component)

**Utility Pattern:**
- Create reusable utility functions in `lib/`
- Export named functions (not class/methods)
- Implement pure functions (no side effects, testable)

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Fetch only user's own payments (NFR24 - data isolation)
- Throw AUTH_ERROR if no valid session exists

**Data Calculation Logic:**
- Current month: `new Date().toISOString().slice(0, 7)` (YYYY-MM format)
- Monthly interest: Sum of `payment.interestPaid` where `payment.billingMonth === currentMonth`
- Cumulative interest: Sum of `payment.interestPaid` across all payments
- Use `Intl.NumberFormat("en-PH")` for PHP currency formatting

**UX Design Compliance:**
- Display metrics prominently (large, readable)
- Use PHP currency symbol (₱)
- Show 2 decimal places for precision
- Group metrics clearly (current month vs cumulative)
- Consider adding visual indicator (up/down trend) for engagement

### References

- Architecture: Project Structure - Directory Organization
- Architecture: Database Schema Architecture - Payment model (interestPaid field)
- Architecture: Naming Patterns - Code naming conventions
- PRD: FR72 (Interest paid metrics for current month)
- PRD: FR73 (Cumulative interest paid across all time)
- PRD: FR31 (Payment breakdown with principal vs interest)
- PRD: NFR2 (Dashboard loads < 2 seconds)
- PRD: NFR24 (Data isolation - users only access their own data)

### Testing Standards

- Test happy path: Display interest metrics with payments
- Test empty state: No payments shows ₱0.00 for both metrics
- Test current month: Single payment in current month displays correctly
- Test cumulative: Multiple payments across months sum correctly
- Test formatting: Verify PHP currency with 2 decimal places
- Test data isolation: Attempt to view another user's interest (should fail)
- Test performance: Verify dashboard loads in < 2 seconds (NFR2)
- Test with zero interest payments: Payments with principal only (interestPaid = 0)

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix dashboard, hardcoded userId, and custom OAuth first)

### File List

.codemachine/artifacts/stories/6-10-display-interest-paid-metrics.md
