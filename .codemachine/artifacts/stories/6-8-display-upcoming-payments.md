# Story 6.8: Display Upcoming Payments

Status: ready-for-dev

## Story

As a debt tracking user,
I want to see upcoming payment due dates in one place,
so that I can plan my payments and never miss a due date.

## Acceptance Criteria

1. [AC: FR68] Users can view payments due in next 7 days
2. [AC: FR69] Users can view payments due in next 14 days
3. [AC: FR70] Users can view payments due in next 30 days
4. [AC: FR68-FR70] Upcoming payments show card name, bank name, and due date
5. [AC: FR68-FR70] Upcoming payments show minimum payment amount
6. [AC: FR68-FR70] Upcoming payments show current balance
7. [AC: FR68-FR70] Upcoming payments are sorted chronologically (nearest due first)
8. [AC: UX Design] Users can filter by 7/14/30 days using UI controls
9. [AC: NFR2] Upcoming payments section loads in < 2 seconds (part of dashboard load)
10. [AC: UX Design] Upcoming payments use card colors for bank recognition
11. [AC: Architecture] Data fetched via Server Component (no client-side fetch)

## Tasks / Subtasks

- [ ] Task 1: Create upcoming payments Server Component (AC: 1-11)
  - [ ] Subtask 1.1: Create `app/dashboard/components/upcoming-payments.tsx`
  - [ ] Subtask 1.2: Implement as Client Component (filter interactions)
  - [ ] Subtask 1.3: Add 7/14/30 day filter tabs
  - [ ] Subtask 1.4: Fetch upcoming payments from parent Server Component via props
- [ ] Task 2: Create upcoming payments utility (AC: 4, 5, 6, 7, 10)
  - [ ] Subtask 2.1: Create `lib/upcoming-payments.ts` utility
  - [ ] Subtask 2.2: Implement `getUpcomingPayments(days, cards)` function
  - [ ] Subtask 2.3: Calculate days until due: (nextDueDate - today)
  - [ ] Subtask 2.4: Filter cards by days until due
  - [ ] Subtask 2.5: Sort by days until due (ascending)
  - [ ] Subtask 2.6: Return card name, bank name, due date, min payment, balance
- [ ] Task 3: Integrate upcoming payments into dashboard (AC: 11)
  - [ ] Subtask 3.1: Update `app/dashboard/page.tsx` (Server Component)
  - [ ] Subtask 3.2: Fetch all user's cards from database
  - [ ] Subtask 3.3: Call `getUpcomingPayments(30, cards)` for max range
  - [ ] Subtask 3.4: Pass cards and payments to upcoming payments component
- [ ] Task 4: Add bank color mapping (AC: 10)
  - [ ] Subtask 4.1: Create bank color constants (from UX Design Spec)
  - [ ] Subtask 4.2: Apply colors to card badges/borders (BDO blue, BPI red, etc.)
  - [ ] Subtask 4.3: Colors help users quickly identify cards
- [ ] Task 5: Test upcoming payments functionality (AC: 1-7, 9)
  - [ ] Subtask 5.1: Verify 7-day filter shows cards due within 7 days
  - [ ] Subtask 5.2: Verify 14-day filter shows cards due within 14 days
  - [ ] Subtask 5.3: Verify 30-day filter shows all upcoming cards
  - [ ] Subtask 5.4: Verify chronological sorting (nearest first)
  - [ ] Subtask 5.5: Verify all required data displayed (card, bank, due, min payment, balance)
  - [ ] Subtask 5.6: Verify bank colors applied correctly
  - [ ] Subtask 5.7: Verify dashboard load time < 2 seconds (NFR2)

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
- Place upcoming payments component in `app/dashboard/components/` (domain-specific)
- Place utility functions in `lib/upcoming-payments.ts`
- Use bank color constants from shared config

### Architecture Compliance

**Server Component Pattern:**
- Dashboard page MUST be Server Component (no "use client" directive)
- Fetch card data using Prisma in Server Component
- Calculate upcoming payments using utility function
- Pass data to upcoming payments component via props

**Client Component for Interactions:**
- Upcoming payments component can be Client Component (for filter interactions)
- Use 'use client' directive for filter state
- No data fetching in Client Component (receive via props)

**Date Calculation Logic:**
- Calculate days until due: `Math.ceil((nextDueDate - today) / (1000 * 60 * 60 * 24))`
- Handle month/year rollover (due date might be next month)
- Filter cards where days until due <= selected filter (7/14/30)
- Sort by days until due (ascending)

**Bank Color Mapping:**
- Use colors from UX Design Spec:
  - BDO: #004596 (blue)
  - BPI: #D32F2F (red)
  - Metrobank: #007833 (green)
  - Security Bank: #FFD700 (gold)
- Apply colors to card badges, borders, or icons

**UX Design Compliance:**
- Mobile-first: Stack vertically on mobile, horizontal on desktop
- Filter tabs: 7 days | 14 days | 30 days
- Clear visual hierarchy: Due date prominent, amount clearly visible
- Card identification: Bank name + card name with color badge

### References

- Architecture: Project Structure - Directory Organization
- Architecture: Database Schema Architecture - CreditCard model
- Architecture: Naming Patterns - Code naming conventions
- UX Design Spec: Color System - Bank-specific colors
- UX Design Spec: Dashboard Layout - Mobile/Desktop layouts
- PRD: FR68 (Payments due in 7 days)
- PRD: FR69 (Payments due in 14 days)
- PRD: FR70 (Payments due in 30 days)
- PRD: NFR2 (Dashboard loads < 2 seconds)
- Architecture: Server Component Pattern (Client-First for dashboard interactivity)

### Testing Standards

- Test happy path: View upcoming payments for all filters (7/14/30)
- Test data display: Verify all required data shown (card, bank, due, min payment, balance)
- Test sorting: Verify chronological order (nearest due first)
- Test bank colors: Verify colors match bank names correctly
- Test empty state: No cards due in selected period shows appropriate message
- Test performance: Verify dashboard loads in < 2 seconds (NFR2)
- Test mobile: Verify responsive layout on 375px-767px screens
- Test desktop: Verify grid layout on 1024px+ screens

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix dashboard, hardcoded userId, and custom OAuth first)

### File List

.codemachine/artifacts/stories/6-8-display-upcoming-payments.md
