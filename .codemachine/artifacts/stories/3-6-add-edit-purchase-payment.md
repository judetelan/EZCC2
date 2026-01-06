# Story 3.6: Add Edit Purchase/Payment

Status: review

## Story

As a debt tracking user,
I want to edit my purchase and payment records,
so that I can fix errors or update information after the fact.

## Acceptance Criteria

1. [AC: FR21] Users can edit purchase records from purchase history page
2. [AC: FR21] Edit purchase form is pre-populated with existing purchase data
3. [AC: FR21] Edit purchase form includes all editable fields: card selection, amount, date, category, description
4. [AC: FR21] System validates purchase amount > 0 (FR91)
5. [AC: FR21] System validates payment amount > 0 (FR92)
6. [AC: FR21] Users can edit payment records from payment history page
7. [AC: FR21] Edit payment form is pre-populated with existing payment data
8. [AC: FR21] Edit payment form includes all editable fields: card selection, amount, date, notes
9. [AC: FR21] Principal and interest fields are read-only (calculated, not editable)
10. [AC: FR21] System re-calculates interest on payment amount edit
11. [AC: FR27] System updates principal vs interest breakdown for edited payment
12. [AC: FR21] Users receive success confirmation after successful edit
13. [AC: FR21] Dashboard reflects updated payment immediately
14. [AC: FR23] Card balance updates within 1 second if amount changes (NFR7)

## Tasks / Subtasks

- [ ] Task 1: Create edit purchase page component (AC: 1, 2, 3, 4)
  - [ ] Subtask 1.1: Create `app/purchases/[id]/edit/page.tsx` as Server Component
  - [ ] Subtask 1.2: Add edit form component with pre-populated fields
  - [ ] Subtask 1.3: Add amount validation (> 0)
  - [ ] Subtask 1.4: Add submit and cancel buttons
- [ ] Task 2: Create edit purchase server action (AC: 4, 11)
  - [ ] Subtask 2.1: Create `app/purchases/[id]/edit/actions.ts` with `updatePurchase` Server Action
  - [ ] Subtask 2.2: Implement Zod validation schema (amount > 0)
  - [ ] Subtask 2.3: Validate userId matches purchase's userId (data isolation)
  - [ ] Subtask 2.4: If amount changes, update card balance accordingly
  - [ ] Subtask 2.5: Call revalidatePath("/purchases") and revalidatePath("/dashboard")
  - [ ] Subtask 2.6: Redirect to purchases page on success
- [ ] Task 3: Create edit payment page component (AC: 6, 7, 8, 5, 9)
  - [ ] Subtask 3.1: Create `app/payments/[id]/edit/page.tsx` as Server Component
  - [ ] Subtask 3.2: Add edit form component with pre-populated fields
  - [ ] Subtask 3.3: Set principal/interest fields as read-only (disabled inputs)
  - [ ] Subtask 3.4: Add amount validation (> 0)
  - [ ] Subtask 3.5: Add submit and cancel buttons
- [ ] Task 4: Create edit payment server action (AC: 5, 10, 11)
  - [ ] Subtask 4.1: Create `app/payments/[id]/edit/actions.ts` with `updatePayment` Server Action
  - [ ] Subtask 4.2: Implement Zod validation schema (amount > 0)
  - [ ] Subtask 4.3: Validate userId matches payment's userId (data isolation)
  - [ ] Subtask 4.4: Recalculate interest if amount changes
  - [ ] Subtask 4.5: Update card balance if amount changes (balance adjustment)
  - [ ] Subtask 4.6: Call revalidatePath("/payments") and revalidatePath("/dashboard")
  - [ ] Subtask 4.7: Redirect to payments page on success
- [ ] Task 5: Add edit buttons to history pages (AC: 1, 6)
  - [ ] Subtask 5.1: Update `app/purchases/page.tsx` to add edit button per purchase
  - [ ] Subtask 5.2: Update `app/payments/page.tsx` to add edit button per payment
  - [ ] Subtask 5.3: Link edit buttons to `/purchases/[id]/edit` and `/payments/[id]/edit`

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

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Place edit forms in dynamic routes: `app/purchases/[id]/edit/` and `app/payments/[id]/edit/`
- Place Server Actions co-located with pages
- Use Zod validation schemas from `lib/validations.ts`

### Architecture Compliance

**Server Component Pattern:**
- Edit pages MUST be Server Components (no "use client" directive)
- Fetch purchase/payment data using Prisma in Server Component
- Pass pre-populated data to form via props

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Validate userId matches purchase/payment's userId before update (data isolation - NFR24)
- Throw AUTH_ERROR if no valid session exists

**Server Action Pattern:**
- Update purchase/payment MUST use Server Action (not API route)
- Use 'use server' directive
- Call revalidation paths after update
- Use database transaction if updating card balance

**Input Validation:**
- MUST use Zod schema validation
- Validate amount: z.number().positive("Amount must be greater than 0")
- Return user-friendly error messages on validation failure

**Payment Recalculation:**
- If payment amount changes, MUST recalculate interest
- New principal = new amount - new interest
- Update card balance: currentBalance = oldBalance + oldAmount - newAmount
- Use transaction to ensure atomicity

**Purchase Balance Update:**
- If purchase amount changes, MUST update card balance
- Update card balance: currentBalance = oldBalance + oldAmount - newAmount
- Use transaction to ensure atomicity

### References

- Architecture: Project Structure - Directory Organization
- Architecture: API Architecture Pattern - Server Actions
- Architecture: Database Schema Architecture - Purchase, Payment models
- Architecture: Error Handling Patterns - User-friendly error messages
- Architecture: Naming Patterns - Code naming conventions
- PRD: FR21 (Users can edit purchase/payment records)
- PRD: FR91 (Prevent submission when purchase amount ≤ 0)
- PRD: FR92 (Prevent submission when payment amount ≤ 0)
- PRD: FR23 (Balance updates reflect within 1 second)
- PRD: FR27 (Calculate principal vs interest breakdown)
- PRD: NFR24 (Data isolation - users only access their own data)

### Testing Standards

- Test happy path: Edit purchase with valid updates
- Test happy path: Edit payment with valid updates
- Test validation errors: Purchase amount ≤ 0
- Test validation errors: Payment amount ≤ 0
- Test data isolation: Attempt to edit another user's purchase/payment (should fail)
- Test balance update: Verify card balance updates correctly after purchase edit
- Test balance update: Verify card balance updates correctly after payment edit
- Test interest recalculation: Verify principal/interest recalculated for payment edit
- Test read-only: Verify principal/interest fields cannot be edited
- Test revalidation: Verify dashboard updates immediately after edit

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix hardcoded userId and implement custom OAuth first)

### File List

.codemachine/artifacts/stories/3-6-add-edit-purchase-payment.md
