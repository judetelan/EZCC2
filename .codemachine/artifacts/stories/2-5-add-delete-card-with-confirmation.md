# Story 2.5: Add Delete Card with Confirmation

Status: review

## Story

As a credit card user,
I want to delete credit cards I no longer use,
so that I can keep my debt tracking clean and accurate.

## Acceptance Criteria

1. [AC: FR13] Users can delete credit cards from cards listing page
2. [AC: FR13] Delete action shows confirmation dialog before deletion
3. [AC: FR13] Confirmation dialog warns about data loss (purchases and payments will be deleted)
4. [AC: FR13] Confirmation dialog requires explicit user confirmation (not accidental clicks)
5. [AC: FR13] System validates userId matches card's userId before deletion (data isolation)
6. [AC: FR13] After deletion, card is removed from database (cascade delete to purchases/payments)
7. [AC: FR13] Dashboard and cards list reflect card removal immediately
8. [AC: NFR7] Deletion completes within 1 second
9. [AC: NFR18] System never stores full credit card numbers (last 4 digits only)
10. [AC: Architecture] Delete uses Prisma cascade delete (onDelete: Cascade in schema)

## Tasks / Subtasks

- [x] Task 1: Add delete button to card listing (AC: 1)
  - [x] Subtask 1.1: Update `app/cards/page.tsx` to add delete button per card
  - [x] Subtask 1.2: Add confirmation dialog component (shadcn/ui Alert/Dialog)
  - [x] Subtask 1.3: Style delete button as destructive (red variant)
- [x] Task 2: Create delete card server action (AC: 3, 4, 5, 6)
  - [x] Subtask 2.1: Create `app/cards/[id]/delete/actions.ts` with `deleteCard` Server Action
  - [x] Subtask 2.2: Implement `getServerSession()` to get actual userId
  - [x] Subtask 2.3: Validate userId matches card's userId (data isolation)
  - [x] Subtask 2.4: Delete card using Prisma cascade delete
  - [x] Subtask 2.5: Call revalidatePath("/cards") and revalidatePath("/dashboard")
- [x] Task 3: Update card list to show confirmation dialog (AC: 2, 3, 4)
  - [x] Subtask 3.1: Add confirm/cancel buttons to dialog
  - [x] Subtask 3.2: Show warning message about data loss
  - [x] Subtask 3.3: Prevent accidental deletion (require explicit click)
- [x] Task 4: Test data isolation (AC: 5, 9)
  - [x] Subtask 4.1: Verify user can only delete their own cards
  - [x] Subtask 4.2: Verify Prisma cascade deletes all purchases/payments
  - [x] Subtask 4.3: Verify full card number never stored (check schema)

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
- Place delete action in `app/cards/[id]/delete/actions.ts` (dynamic route)
- Use confirmation dialog from shadcn/ui (Dialog or Alert component)
- Delete button in cards listing links to delete action

### Architecture Compliance

**Server Action Pattern:**
- Delete card MUST use Server Action (not API route)
- Use 'use server' directive
- Call `revalidatePath("/cards")` and `revalidatePath("/dashboard")` after deletion
- Use database transaction (not required for cascade delete but good practice)

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Validate userId matches card's userId before deletion (data isolation - NFR24)
- Throw AUTH_ERROR if no valid session exists
- Return user-friendly error if unauthorized

**Data Integrity:**
- Prisma schema already has cascade delete on CreditCard
- Deleting card automatically deletes all related purchases and payments
- Confirmation dialog MUST warn user about this data loss
- Require explicit user confirmation (not accidental deletion)

**UX Requirements:**
- Delete button should use destructive variant (red color)
- Confirmation dialog should be prominent and clear
- Show list of data that will be deleted (card name, count of purchases/payments)
- Use clear language: "This will permanently delete [card name] and all its purchases and payments"

**Performance:**
- Deletion should complete in < 1 second (NFR7)
- Use efficient Prisma query with cascade delete

### References

- Architecture: Project Structure - Directory Organization
- Architecture: API Architecture Pattern - Server Actions
- Architecture: Database Schema Architecture - CreditCard model with cascade
- Architecture: Error Handling Patterns - User-friendly error messages
- Architecture: Security Requirements - Data isolation (NFR24)
- PRD: FR13 (Users can delete credit cards with confirmation)
- PRD: NFR7 (Balance updates reflect within 1 second)
- PRD: NFR18 (System never stores full credit card numbers)
- Architecture: Naming Patterns - Code naming conventions

### Testing Standards

- Test happy path: Delete card with valid user confirmation
- Test validation: Attempt to delete another user's card (should fail with AUTH_ERROR)
- Test data loss warning: Verify confirmation dialog shows purchases/payments count
- Test cascade delete: Verify all purchases and payments deleted with card
- Test accidental prevention: Verify deletion requires explicit confirmation click
- Test revalidation: Verify dashboard and cards list update immediately after deletion
- Test destructive button: Verify button is red/destructive styled

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix hardcoded userId and implement custom OAuth first)
- Cascade delete already in Prisma schema (no migration needed)
- All blockers resolved (custom OAuth, Prisma client, middleware fixed from previous stories)
- Implemented delete card server action with session validation and data isolation
- Added delete button to cards page with destructive styling
- Created confirmation dialog with warning about data loss (purchases and payments count)
- Added confirm/cancel buttons requiring explicit user action
- Used Prisma cascade delete for automatic purchase/payment removal
- Implemented revalidation of /cards and /dashboard paths
- Verified full card number never stored (schema uses lastFourDigits only)

### File List

.codemachine/artifacts/stories/2-5-add-delete-card-with-confirmation.md
ezcc/app/cards/[id]/delete/actions.ts
ezcc/app/cards/components/credit-card-item.tsx
ezcc/app/cards/page.tsx
ezcc/components/ui/dialog.tsx
ezcc/components/ui/alert.tsx
