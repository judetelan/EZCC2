# Story 6.11: Build Charts with Recharts

Status: ready-for-dev

## Story

As a debt tracking user,
I want to visualize my debt trends and spending patterns with interactive charts,
so that I can understand my progress and make informed decisions.

## Acceptance Criteria

1. [AC: FR74] Users can view debt trend line chart (last 6 months)
2. [AC: FR74] Users can view utilization trend chart over time
3. [AC: FR74] Users can view spending by category pie/donut chart
4. [AC: FR74] Users can view monthly spending bar chart (month-over-month comparison)
5. [AC: FR74] Users can view payment history timeline (payments over time)
6. [AC: UX Design] Charts are interactive (tooltips on hover, click to view details)
7. [AC: UX Design] Charts use color coding matching utilization thresholds (green/yellow/red)
8. [AC: UX Design] Charts are responsive (mobile-friendly)
9. [AC: Architecture] Charts use Recharts library (from architecture decision)
10. [AC: Architecture] Charts component in `app/analytics/components/charts.tsx` (domain-specific)
11. [AC: Performance] Charts render quickly (< 1 second for typical data)
12. [AC: NFR2] Charts load as part of analytics page (< 2 seconds on 4G)

## Tasks / Subtasks

- [ ] Task 1: Install Recharts library (AC: 9)
  - [ ] Subtask 1.1: Run `npm install recharts`
  - [ ] Subtask 1.2: Verify recharts in package.json
  - [ ] Subtask 1.3: Import Recharts components (LineChart, BarChart, PieChart, etc.)
- [ ] Task 2: Create charts Server Component with data fetching (AC: 10-11-12)
  - [ ] Subtask 2.1: Create `app/analytics/components/charts.tsx` as Client Component
  - [ ] Subtask 2.2: Fetch payment/purchase data via props from parent Server Component
  - [ ] Subtask 2.3: Implement chart type selection or grid layout
- [ ] Task 3: Implement debt trend line chart (AC: 1, 6, 8, 11)
  - [ ] Subtask 3.1: Aggregate debt over last 6 months (sum of balances per month)
  - [ ] Subtask 3.2: Create LineChart with x-axis (months) and y-axis (total debt)
  - [ ] Subtask 3.3: Add tooltip showing debt amount and month
  - [ ] Subtask 3.4: Add area fill under line for visual impact
  - [ ] Subtask 3.5: Use primary color (#1E40AF) for line
- [ ] Task 4: Implement utilization trend chart (AC: 2, 7, 8)
  - [ ] Subtask 4.1: Aggregate utilization over last 6 months
  - [ ] Subtask 4.2: Create LineChart or AreaChart with x-axis (months) and y-axis (utilization %)
  - [ ] Subtask 4.3: Add color coding (green/yellow/red) based on thresholds
  - [ ] Subtask 4.4: Add threshold lines at 50% and 70% (dashed)
  - [ ] Subtask 4.5: Add tooltip showing utilization % and status
- [ ] Task 5: Implement spending by category pie/donut chart (AC: 3, 8, 11)
  - [ ] Subtask 5.1: Aggregate purchases by category (sum amounts per category)
  - [ ] Subtask 5.2: Create PieChart or DonutChart with category data
  - [ ] Subtask 5.3: Use category colors (from UX Design Spec or generate palette)
  - [ ] Subtask 5.4: Add tooltip showing category name and amount
  - [ ] Subtask 5.5: Add legend for categories
  - [ ] Subtask 5.6: Display percentage of total spending per category
- [ ] Task 6: Implement monthly spending bar chart (AC: 4, 11)
  - [ ] Subtask 6.1: Aggregate purchases by month (last 6 months)
  - [ ] Subtask 6.2: Create BarChart with x-axis (months) and y-axis (total spending)
  - [ ] Subtask 6.3: Add tooltip showing month and spending amount
  - [ ] Subtask 6.4: Use primary color (#1E40AF) for bars
- [ ] Task 7: Implement payment history timeline chart (AC: 5, 11)
  - [ ] Subtask 7.1: Fetch all payments across all cards
  - [ ] Subtask 7.2: Create LineChart with x-axis (date) and y-axis (total payments)
  - [ ] Subtask 7.3: Add separate line for principal vs interest (dual-line chart)
  - [ ] Subtask 7.4: Use different colors for principal (green) and interest (red)
  - [ ] Subtask 7.5: Add tooltip showing payment details
- [ ] Task 8: Integrate charts into analytics page (AC: 11, 12)
  - [ ] Subtask 8.1: Create `app/analytics/page.tsx` as Server Component
  - [ ] Subtask 8.2: Fetch all payment/purchase data from database
  - [ ] Subtask 8.3: Calculate chart data using utility functions
  - [ ] Subtask 8.4: Pass data to charts component via props
  - [ ] Subtask 8.5: Add grid layout for multiple charts (desktop) and stack (mobile)
- [ ] Task 9: Create chart data utilities (AC: 10, 11)
  - [ ] Subtask 9.1: Create `lib/chart-utils.ts` utility
  - [ ] Subtask 9.2: Implement `aggregateDebtByMonth(payments, purchases)` function
  - [ ] Subtask 9.3: Implement `aggregateUtilizationByMonth(cards)` function
  - [ ] Subtask 9.4: Implement `aggregateSpendingByCategory(purchases)` function
  - [ ] Subtask 9.5: Implement `aggregateMonthlySpending(purchases)` function
  - [ ] Subtask 9.6: Implement `aggregatePaymentsByMonth(payments)` function
- [ ] Task 10: Test charts functionality (AC: 1-12)
  - [ ] Subtask 10.1: Verify debt trend displays correctly with last 6 months
  - [ ] Subtask 10.2: Verify utilization trend with color coding (green/yellow/red)
  - [ ] Subtask 10.3: Verify spending pie chart aggregates correctly by category
  - [ ] Subtask 10.4: Verify monthly bar chart shows correct totals
  - [ ] Subtask 10.5: Verify payment timeline displays principal vs interest
  - [ ] Subtask 10.6: Verify tooltips work on hover (mobile/desktop)
  - [ ] Subtask 10.7: Verify charts are responsive (mobile layout vs desktop)
  - [ ] Subtask 10.8: Verify charts render quickly (< 1 second typical)
  - [ ] Subtask 10.9: Verify analytics page loads < 2 seconds on 4G (NFR2)
  - [ ] Subtask 10.10: Verify empty state handling (no data shows appropriate message)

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

4. **Fix Dashboard Page** (from code review report)
   - Convert to Server Component
   - Fetch real data from database
   - Remove hardcoded values

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Place charts component in `app/analytics/components/` (domain-specific)
- Place utility functions in `lib/chart-utils.ts`
- Use Recharts library as per architecture decision

### Architecture Compliance

**Analytics Page Structure:**
- `app/analytics/page.tsx` - Server Component for data fetching
- `app/analytics/components/charts.tsx` - Client Component for interactive charts
- Pass data via props (Client Component doesn't fetch)

**Recharts Usage Pattern:**
- Import from `recharts` (no namespace prefix needed)
- Use components: LineChart, BarChart, PieChart/DonutChart, ResponsiveContainer
- Configure chart props: data, width, height, margin
- Custom tooltips using built-in Tooltip component
- Use color prop for theming (matches Tailwind classes)

**Chart Type Configuration:**
- **Debt Trend:** LineChart with XAxis, YAxis, CartesianGrid, Tooltip, Legend
- **Utilization Trend:** LineChart or AreaChart with color coding
- **Spending by Category:** PieChart or DonutChart with Legend, Tooltip
- **Monthly Spending:** BarChart with XAxis, YAxis, Tooltip
- **Payment Timeline:** Dual LineChart (principal vs interest) with different colors

**Responsive Design:**
- Mobile (375px-767px): Stack charts vertically, one chart per view or scroll
- Tablet (768px-1023px): 2-column grid
- Desktop (1024px+): 3 or 4-column grid
- Use ResponsiveContainer from Recharts for auto-resizing

**Data Aggregation:**
- Calculate month boundaries: first day of month to last day
- Sum balances per month for debt trend
- Sum purchase amounts per category for spending chart
- Sum purchase amounts per month for monthly spending
- Sum payment amounts per month (principal vs interest)

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Fetch only user's own data (NFR24 - data isolation)
- Throw AUTH_ERROR if no valid session exists

**Performance Requirements:**
- Charts must render quickly (< 1 second typical data)
- Analytics page must load in < 2 seconds (NFR2)
- Use Server Component for data fetching (faster than client-side fetch)

**UX Design Compliance:**
- Use category colors from UX Design Spec (generate palette if needed)
- Color coding for utilization: Green (<50%), Yellow (50-70%), Red (>70%)
- Payment timeline: Principal (green), Interest (red) for visual distinction
- Tooltips: Clear, readable, formatted currency (PHP with 2 decimals)
- Legends: Descriptive labels for categories or metrics

### References

- Architecture: Project Structure - Directory Organization
- Architecture: Database Schema Architecture - Payment, Purchase models
- Architecture: Naming Patterns - Code naming conventions
- Architecture: Server Component Pattern (Client-First for dashboard interactivity)
- Architecture: Error Handling Patterns - User-friendly error messages
- UX Design Spec: Color System - Bank-specific colors, utilization color coding
- UX Design Spec: Dashboard Layout - Mobile/Desktop layouts
- PRD: FR74 (Users can view historical data for purchases and payments)
- PRD: NFR2 (Dashboard loads < 2 seconds on 4G)

### Testing Standards

- Test happy path: View all charts with data
- Test empty state: Charts show appropriate message when no data exists
- Test debt trend: Verify 6 months displayed correctly
- Test utilization trend: Verify color coding (green/yellow/red) correct
- Test spending pie: Verify categories aggregate correctly
- Test monthly bar: Verify months display correct totals
- Test payment timeline: Verify principal vs interest separated
- Test tooltips: Verify hover works on mobile and desktop
- Test responsiveness: Verify layout adapts (mobile/tablet/desktop)
- Test data isolation: Attempt to view another user's analytics (should fail)
- Test performance: Verify charts render in < 1 second
- Test page load: Verify analytics page loads < 2 seconds
- Test currency formatting: Verify PHP formatting with 2 decimals

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix OAuth, userId issues, and dashboard first)
- Recharts is new dependency to install

### File List

.codemachine/artifacts/stories/6-11-build-charts-with-recharts.md
