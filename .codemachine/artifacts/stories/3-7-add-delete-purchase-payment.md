# Story 3.7: Add Delete Purchase/Payment

Status: ready-for-dev

## Story

As a debt tracking user,
I want to delete incorrect or test purchase/payment records,
so that I can keep my debt tracking clean and accurate.

## Acceptance Criteria

1. [AC: FR22] Users can delete purchase records from purchase history page
2. [AC: FR22] Users can delete payment records from payment history page
3. [AC: FR22] Delete action shows confirmation dialog before deletion
4. [AC: FR22] Confirmation dialog warns about balance adjustment
5. [AC: FR22] Confirmation dialog requires explicit user confirmation (not accidental clicks)
6. [AC: FR22] System validates userId matches record's userId before deletion (data isolation)
7. [AC: FR22] After deletion, purchase/payment is removed from database
8. [AC: FR23] Card balance adjusts to remove purchase/payment amount
9. [AC: FR23] Dashboard and history pages reflect deletion immediately
10. [AC: NFR7] Deletion completes within 1 second
11. [AC: Architecture] Delete uses Prisma cascade delete or transaction (schema has cascade)

## Tasks / Subtasks

- [ ] Task 1: Add delete button to purchase history (AC: 1)
  - [ ] Subtask 1.1: Update `app/purchases/page.tsx` to add delete button per purchase
  - [ ] Subtask 1.2: Add confirmation dialog component (shadcn/ui Alert/Dialog)
  - [ ] Subtask 1.3: Style delete button as destructive (red variant)
- [ ] Task 2: Add delete button to payment history (AC: 2)
  - [ ] Subtask 2.1: Update `app/payments/page.tsx` to add delete button per payment
  - [ ] Subtask 2.2: Add confirmation dialog component (shadcn/ui Alert/Dialog)
  - [ ] Subtask 2.3: Style delete button as destructive (red variant)
- [ ] Task 3: Create delete purchase server action (AC: 3, 4, 5, 6, 7, 8)
  - [ ] Subtask 3.1: Create `app/purchases/[id]/delete/actions.ts` with `deletePurchase` Server Action
  - [ ] Subtask 3.2: Implement `getServerSession()` to get actual userId
  - [ ] Subtask 3.3: Validate userId matches purchase's userId (data isolation)
  - [ ] Subtask 3.4: Delete purchase using Prisma (cascade deletes or transaction)
  - [ ] Subtask 3.5: Update card balance: decrement balance by purchase amount
  - [ ] Subtask 3.6: Call revalidatePath("/purchases") and revalidatePath("/dashboard")
  - [ ] Task 4: Create delete payment server action (AC: 3, 4, 5, 6, 7, 8)
  - [ ] Subtask 4.1: Create `app/payments/[id]/delete/actions.ts` with `deletePayment` Server Action
  - [ ] Subtask 4.2: Implement `getServerSession()` to get actual userId
  - [ ] Subtask 4.3: Validate userId matches payment's userId (data isolation)
  - [ ] Subtask 4.4: Delete payment using Prisma
  - [ ] Subtask 4.5: Update card balance: increment balance by payment amount (reversing payment)
  - [ ] Subtask 4.6: Call revalidatePath("/payments") and revalidatePath("/dashboard")
- [ ] Task 5: Update purchase list to show confirmation dialog (AC: 3, 4, 5)
  - [ ] Subtask 5.1: Add confirm/cancel buttons to dialog
  - [ ] Subtask 5.2: Show warning message about balance adjustment
  - [ ] Subtask 5.3: Prevent accidental deletion (require explicit click)
- [ ] Task 6: Update payment list to show confirmation dialog (AC: 3, 4, 5)
  - [ ] Subtask 6.1: Add confirm/cancel buttons to dialog
  - [ ] Subtask 6.2: Show warning message about balance adjustment
  - [ ] Subtask 6.3: Prevent accidental deletion (require explicit click)
- [ ] Task 7: Test data isolation (AC: 6)
  - [ ] Subtask 7.1: Verify user can only delete their own purchases
  - [ ] Subtask 7.2: Verify user can only delete their own payments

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
- Place delete actions in dynamic routes: `app/purchases/[id]/delete/` and `app/payments/[id]/delete/`
- Use confirmation dialog from shadcn/ui (Dialog or Alert component)
- Delete buttons in history pages link to delete actions

### Architecture Compliance

**Server Action Pattern:**
- Delete purchase/payment MUST use Server Action (not API route)
- Use 'use server' directive
- Call revalidation paths after deletion
- Use database transaction to ensure atomicity (balance adjustment + deletion)

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Validate userId matches purchase/payment's userId before deletion (data isolation - NFR24)
- Throw AUTH_ERROR if no valid session exists
- Return user-friendly error if unauthorized

**Data Integrity:**
- Deleting purchase MUST adjust card balance: decrement balance by purchase amount
- Deleting payment MUST adjust card balance: increment balance by payment amount (reversing)
- Confirmation dialog MUST warn user about balance adjustment
- Require explicit user confirmation (not accidental deletion)

**UX Requirements:**
- Delete button should use destructive variant (red color)
- Confirmation dialog should be prominent and clear
- Show clear warning: "This will reverse [purchase/payment] and adjust card balance by [amount]"
- Use clear language: "Are you sure you want to delete this record?"

**Performance:**
- Deletion should complete in < 1 second (NFR7)
- Use efficient Prisma query with transaction for balance adjustment

**Prisma Schema Note:**
- Purchase model has cascade delete but does NOT adjust card balance
- Payment model has cascade delete but does NOT adjust card balance
- MUST explicitly update card balance in transaction with deletion

### References

- Architecture: Project Structure - Directory Organization
- Architecture: API Architecture Pattern - Server Actions
- Architecture: Database Schema Architecture - Purchase, Payment models
- Architecture: Error Handling Patterns - User-friendly error messages
- Architecture: Security Requirements - Data isolation (NFR24)
- Architecture: Naming Patterns - Code naming conventions
- PRD: FR22 (Users can delete purchase/payment records)
- PRD: FR23 (Balance updates reflect within 1 second)
- PRD: NFR7 (Balance updates reflect within 1 second)

### Testing Standards

- Test happy path: Delete purchase with valid user confirmation
- Test happy path: Delete payment with valid user confirmation
- Test validation: Attempt to delete another user's purchase/payment (should fail with AUTH_ERROR)
- Test balance adjustment: Verify card balance decreases correctly after purchase deletion
- Test balance adjustment: Verify card balance increases correctly after payment deletion
- Test data loss warning: Verify confirmation dialog shows balance adjustment
- Test accidental prevention: Verify deletion requires explicit confirmation click
- Test revalidation: Verify dashboard and history pages update immediately after deletion
- Test destructive button: Verify button is red/destructive styled

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix hardcoded userId and implement custom OAuth first)
- Note: Cascade delete in schema does not adjust card balances - must do manually

### File List

.codemachine/artifacts/stories/3-7-add-delete-purchase-payment.md
