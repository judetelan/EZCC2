# Story 6.9: Create Per-Bank Credit Summary

Status: ready-for-dev

## Story

As a debt tracking user with multiple cards from same banks,
I want to see aggregated credit metrics grouped by bank,
so that I can understand my total exposure per financial institution.

## Acceptance Criteria

1. [AC: FR71] Users can view per-bank credit summary on dashboard or analytics page
2. [AC: FR71] Per-bank summary shows: bank name, total credit limit, total debt, utilization percentage
3. [AC: FR71] Per-bank summary is aggregated from all cards belonging to each bank
4. [AC: FR71] Banks are sorted by total debt (highest debt bank first)
5. [AC: FR61] Total credit limit per bank = sum of credit limits for all cards at that bank
6. [AC: FR62] Total debt per bank = sum of current balances for all cards at that bank
7. [AC: FR64] Utilization per bank = (total debt / total limit) * 100
8. [AC: FR67] Utilization uses color coding (green <50%, yellow 50-70%, red >70%)
9. [AC: UX Design] Bank colors match UX Design Spec (BDO blue, BPI red, Metrobank green, Security Bank gold)
10. [AC: NFR2] Per-bank summary loads in < 2 seconds (part of dashboard load)
11. [AC: Architecture] Data fetched via Server Component (no client-side fetch)
12. [AC: Data Isolation] Users can only view their own bank data (NFR24)

## Tasks / Subtasks

- [ ] Task 1: Create per-bank summary Server Component (AC: 1-12)
  - [ ] Subtask 1.1: Create `app/dashboard/components/per-bank-summary.tsx`
  - [ ] Subtask 1.2: Implement as Client Component (for sorting interactions)
  - [ ] Subtask 1.3: Display bank list with aggregated metrics
  - [ ] Subtask 1.4: Apply bank color badges for visual identification
  - [ ] Subtask 1.5: Show color-coded utilization bars per bank
- [ ] Task 2: Create per-bank utility (AC: 5-7, 11)
  - [ ] Subtask 2.1: Create `lib/per-bank-utils.ts` utility
  - [ ] Subtask 2.2: Implement `aggregateByBank(cards)` function
  - [ ] Subtask 2.3: Calculate total limit, total debt, utilization per bank
  - [ ] Subtask 2.4: Sort banks by total debt (descending)
  - [ ] Subtask 2.5: Apply utilization color coding (green/yellow/red)
  - [ ] Subtask 2.6: Map bank names to colors (BDO, BPI, Metrobank, Security Bank)
- [ ] Task 3: Integrate per-bank summary into dashboard/analytics (AC: 1, 10)
  - [ ] Subtask 3.1: Update `app/dashboard/page.tsx` (Server Component) or create `app/analytics/page.tsx`
  - [ ] Subtask 3.2: Fetch all user's cards from database
  - [ ] Subtask 3.3: Call `aggregateByBank(cards)` to get bank summaries
  - [ ] Subtask 3.4: Pass cards and bank summaries to per-bank summary component
- [ ] Task 4: Add bank color mapping constants (AC: 9)
  - [ ] Subtask 4.1: Create `lib/bank-colors.ts` constants
  - [ ] Subtask 4.2: Export bank color objects with hex codes from UX Design Spec
  - [ ] Subtask 4.3: Use in per-bank summary for card badges
- [ ] Task 5: Test per-bank summary functionality (AC: 1-8, 10-12)
  - [ ] Subtask 5.1: Verify all bank summaries display correctly
  - [ ] Subtask 5.2: Verify aggregation math (sum limits, sums balances, calculates utilization)
  - [ ] Subtask 5.3: Verify sorting (highest debt bank first)
  - [ ] Subtask 5.4: Verify bank colors match UX Design Spec
  - [ ] Subtask 5.5: Verify utilization color coding (green/yellow/red)
  - [ ] Subtask 5.6: Verify data isolation (only user's own banks)
  - [ ] Subtask 5.7: Verify dashboard load < 2 seconds (NFR2)
  - [ ] Subtask 5.8: Test with multiple cards per bank (aggregation)
  - [ ] Subtask 5.9: Test with single cards per bank
  - [ ] Subtask 5.10: Test with cards from different banks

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
- Place per-bank summary component in `app/dashboard/components/` (domain-specific)
- Place utility functions in `lib/per-bank-utils.ts`
- Place bank color constants in `lib/bank-colors.ts`

### Architecture Compliance

**Server Component Pattern:**
- Dashboard/analytics page MUST be Server Component (no "use client" directive)
- Fetch card data using Prisma in Server Component
- Calculate bank summaries using utility function
- Pass data to per-bank summary component via props

**Client Component for Interactions:**
- Per-bank summary component can be Client Component (for sorting interactions)
- Use 'use client' directive
- Receive bank summaries via props (no data fetching in Client Component)

**Utility Pattern:**
- Create reusable utility function for bank aggregation
- Implement sorting logic (highest debt first)
- Apply color coding based on utilization thresholds
- Return structured bank summary data

**Bank Color Mapping:**
- Use colors from UX Design Spec:
  - BDO: #004596 (blue)
  - BPI: #D32F2F (red)
  - Metrobank: #007833 (green)
  - Security Bank: #FFD700 (gold)
- Apply colors to card badges, borders, or icons
- Handle unknown banks with default color (neutral gray)

**Aggregation Logic:**
- Group cards by bankName (case-insensitive)
- For each bank: totalLimit = sum of creditLimits
- For each bank: totalDebt = sum of currentBalances
- For each bank: utilization = (totalDebt / totalLimit) * 100
- Sort banks array by totalDebt (descending)

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Fetch only user's own cards (NFR24 - data isolation)
- Throw AUTH_ERROR if no valid session exists

**UX Design Compliance:**
- Use bank colors for visual identification
- Color-code utilization bars (green/yellow/red per thresholds)
- Mobile-first: Stack vertically on mobile, horizontal on desktop
- Clear data hierarchy: Bank name, total limit, total debt, utilization % prominent

### References

- Architecture: Project Structure - Directory Organization
- Architecture: Database Schema Architecture - CreditCard model
- Architecture: Naming Patterns - Code naming conventions
- UX Design Spec: Color System - Bank-specific colors
- UX Design Spec: Dashboard Layout - Mobile/Desktop layouts
- PRD: FR61 (Total credit limit per bank)
- PRD: FR62 (Total debt per bank)
- PRD: FR64 (Overall utilization per bank)
- PRD: FR67 (Utilization visualization with color coding)
- PRD: FR71 (Per-bank credit summary with aggregated metrics)
- PRD: NFR2 (Dashboard loads < 2 seconds)
- PRD: NFR24 (Data isolation - users only access their own data)

### Testing Standards

- Test happy path: View per-bank summary with multiple banks
- Test aggregation: Verify totals calculated correctly
- Test sorting: Verify highest debt bank shown first
- Test colors: Verify bank colors match UX Design Spec
- Test utilization: Verify color coding (green/yellow/red) correct
- Test single bank: Single card per bank displays correctly
- Test multiple cards: Multiple cards per bank aggregate correctly
- Test empty state: No cards shows appropriate message
- Test data isolation: User can only view their own banks
- Test performance: Verify dashboard loads in < 2 seconds
- Test mobile: Verify vertical stacking on mobile (375px-767px)
- Test desktop: Verify horizontal layout on desktop (1024px+)

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix dashboard, hardcoded userId, and custom OAuth first)

### File List

.codemachine/artifacts/stories/6-9-create-per-bank-credit-summary.md
