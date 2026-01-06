# Story 6.12: Implement Date Range Filters

Status: ready-for-dev

## Story

As a debt tracking user,
I want to filter my purchases, payments, and analytics by date range,
so that I can analyze specific time periods and understand my trends.

## Acceptance Criteria

1. [AC: FR24] Users can filter purchases by date range (start date to end date)
2. [AC: FR33] Users can filter payments by date range (start date to end date)
3. [AC: FR74] Users can filter insights by date range (optional enhancement)
4. [AC: UX Design] Date range picker is easy to use (calendar input or preset ranges)
5. [AC: UX Design] Preset filters available: Last 7 days, Last 30 days, Last 90 days, This Month, Last 3 Months, Last 6 Months, This Year, All Time
6. [AC: UX Design] Date range filters persist across page navigation (using URL params or state)
7. [AC: Architecture] Filters use URL params for shareable links (e.g., /purchases?startDate=2024-01-01&endDate=2024-01-31)
8. [AC: Performance] Applying date range filter is fast (< 500ms response)
9. [AC: Performance] Filtered results load quickly (< 1 second NFR7)
10. [AC: Validation] End date must be on or after start date

## Tasks / Subtasks

- [ ] Task 1: Create date range filter component (AC: 1, 4, 5)
  - [ ] Subtask 1.1: Create `app/analytics/components/date-range-filter.tsx`
  - [ ] Subtask 1.2: Add preset buttons (7 days, 30 days, 90 days, This Month, 3 Months, 6 Months, This Year, All Time)
  - [ ] Subtask 1.3: Add custom date range picker (start date, end date)
  - [ ] Subtask 1.4: Apply filters using URL params (preserve state on navigation)
  - [ ] Subtask 1.5: Validate end date >= start date
  - [ ] Subtask 1.6: Show clear "Apply" and "Reset" buttons
- [ ] Task 2: Update purchases page to support date range filtering (AC: 1, 6, 7, 8, 9)
  - [ ] Subtask 2.1: Update `app/purchases/page.tsx` (Server Component)
  - [ ] Subtask 2.2: Read date range from URL params (searchParams)
  - [ ] Subtask 2.3: Filter purchases by date range using Prisma where clause
  - [ ] Subtask 2.4: Pass date range filter to page via props from layout
  - [ ] Subtask 2.5: Display filtered count (e.g., "Showing 15 purchases")
- [ ] Task 3: Update payments page to support date range filtering (AC: 2, 6, 7, 8, 9)
  - [ ] Subtask 3.1: Update `app/payments/page.tsx` (Server Component)
  - [ ] Subtask 3.2: Read date range from URL params (searchParams)
  - [ ] Subtask 3.3: Filter payments by date range using Prisma where clause
  - [ ] Subtask 3.4: Pass date range filter to page via props from layout
  - [ ] Subtask 3.5: Display filtered count (e.g., "Showing 8 payments")
- [ ] Task 4: Update analytics/charts to support date range filtering (AC: 3, 6, 7, 8, 9)
  - [ ] Subtask 4.1: Update `app/analytics/components/charts.tsx` (Client Component)
  - [ ] Subtask 4.2: Receive date range via props from parent Server Component
  - [ ] Subtask 4.3: Filter chart data (debt trend, spending, etc.) by date range
  - [ ] Subtask 4.4: Update chart x-axis to show only selected date range
- [ ] Task 5: Update analytics page to use date range filter (AC: 7)
  - [ ] Subtask 5.1: Update `app/analytics/page.tsx` (Server Component)
  - [ ] Subtask 5.2: Include date range filter component in layout or page
  - [ ] Subtask 5.3: Pass date range to charts and other components via props
  - [ ] Subtask 5.4: Ensure charts update when date range changes
- [ ] Task 6: Create date range utility (AC: 8, 10)
  - [ ] Subtask 6.1: Create `lib/date-range-utils.ts` utility
  - [ ] Subtask 6.2: Implement `parseDateRange(params)` function
  - [ ] Subtask 6.3: Implement `formatDateRangeForURL(start, end)` function
  - [ ] Subtask 6.4: Implement `getPresetDateRange(preset)` function (7 days, 30 days, etc.)
  - [ ] Subtask 6.5: Export utility functions for use across pages
- [ ] Task 7: Test date range filtering (AC: 1-10, 9)
  - [ ] Subtask 7.1: Verify preset filters work correctly (7 days, 30 days, etc.)
  - [ ] Subtask 7.2: Verify custom date range works (start/end dates)
  - [ ] Subtask 7.3: Verify validation (end date >= start date)
  - [ ] Subtask 7.4: Verify purchases filter returns correct data
  - [ ] Subtask 7.5: Verify payments filter returns correct data
  - [ ] Subtask 7.6: Verify charts update with filtered data
  - [ ] Subtask 7.7: Verify URL params persist correctly on navigation
  - [ ] Subtask 7.8: Verify filtered count displays accurately
  - [ ] Subtask 7.9: Verify performance (< 500ms filter, < 1s results)
  - [ ] Subtask 7.10: Verify reset button clears filters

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

3. **Fix Middleware** (from code review report)
   - Add session validation to `middleware.ts`

4. **Fix Dashboard and Purchases and Payments Pages** (from code review report)
   - Convert all to Server Components
   - Fetch real data from database
   - Remove hardcoded values

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Place date range filter component in `app/analytics/components/` (domain-specific)
- Place utility functions in `lib/date-range-utils.ts`
- Use URL params for filter state (shareable, persists on navigation)

### Architecture Compliance

**Server Component Pattern:**
- Purchases/payments/analytics pages MUST be Server Components
- Read date range from URL searchParams
- Fetch filtered data using Prisma in Server Component
- Pass data to Client Components via props

**Client Component for Interactions:**
- Date range filter component can be Client Component (for date picker)
- Use 'use client' directive for filter component
- Update URL params on filter change (not local state)

**URL Params Pattern:**
- Use `searchParams` to read date range: `const { startDate, endDate } = searchParams`
- Format dates as ISO strings: `YYYY-MM-DD` for URL params
- Build URLs: `/purchases?startDate=2024-01-01&endDate=2024-01-31`

**Prisma Query Pattern:**
- Filter purchases: `where: { date: { gte: startDate, lte: endDate } }`
- Filter payments: `where: { date: { gte: startDate, lte: endDate } }`
- Use gte (greater than or equal) and lte (less than or equal)

**Utility Pattern:**
- Create reusable utility functions in `lib/`
- Export named functions (not class methods)
- Implement date parsing, formatting, preset calculations

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Fetch only user's own data (NFR24 - data isolation)
- Throw AUTH_ERROR if no valid session exists

**UX Design Compliance:**
- Preset buttons: Last 7 days | Last 30 days | Last 90 days | This Month | Last 3 Months | Last 6 Months | This Year | All Time
- Custom picker: Start date and end date inputs with calendar UI
- Validation: End date cannot be before start date
- Clear actions: "Apply" and "Reset" buttons prominently displayed

**Performance Requirements:**
- Filter response < 500ms (NFR4)
- Results load < 1 second (NFR7)
- Use indexed database fields (date already indexed in schema)

### References

- Architecture: Project Structure - Directory Organization
- Architecture: Database Schema Architecture - Purchase, Payment models (date field indexed)
- Architecture: Naming Patterns - Code naming conventions
- Architecture: Server Component Pattern (Client-First for interactions)
- Architecture: Error Handling Patterns - User-friendly error messages
- PRD: FR24 (Filter purchases by date range)
- PRD: FR33 (Filter payments by date range)
- PRD: FR74 (View historical data)
- PRD: NFR4 (API response < 500ms)
- PRD: NFR7 (Balance updates reflect within 1 second)

### Testing Standards

- Test happy path: Apply preset filters and verify results
- Test happy path: Apply custom date range and verify results
- Test validation: Attempt end date before start date (should show error)
- Test empty state: No purchases/payments in date range (should show appropriate message)
- Test URL persistence: Verify filters persist when navigating between pages
- Test reset: Verify reset button clears all filters
- Test data isolation: Attempt to filter another user's data (should fail)
- Test performance: Verify filter response < 500ms
- Test performance: Verify results load < 1 second
- Test URL sharing: Copy URL with filters and verify same filters applied
- Test edge cases: Date range with only start date (end = today), only end date (start = 30 days ago)

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix OAuth, userId issues, and existing pages first)
- Date range filters require Server Components and URL params

### File List

.codemachine/artifacts/stories/6-12-implement-date-range-filters.md
