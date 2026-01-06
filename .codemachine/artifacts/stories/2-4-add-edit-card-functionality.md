# Story 2.4: Add Edit Card Functionality

Status: done

## Story

As a credit card user,
I want to edit my credit card details,
so that I can update card information when it changes or fix errors in my entries.

## Acceptance Criteria

1. [AC: FR12] Users can edit credit card details from the cards listing page
2. [AC: FR12] Edit form is pre-populated with existing card data
3. [AC: FR12] Edit form includes all required fields: bank name, card name, credit limit, current balance, statement date, due date, interest rate, minimum payment
4. [AC: FR12] Last four digits cannot be edited (read-only field)
5. [AC: FR12] System validates all inputs on save (same validation as create)
6. [AC: FR12] System validates interest rate is not > 100% or negative (FR95)
7. [AC: FR12] System validates balance doesn't exceed credit limit
8. [AC: FR12] System validates statement date and due date are valid days (1-31)
9. [AC: FR12] Users receive success confirmation after successful edit
10. [AC: FR12] Dashboard and cards list reflect updated card information immediately
11. [AC: NFR7] Credit card balance updates reflect within 1 second of edit submission
12. [AC: NFR18] System never stores full credit card numbers (last 4 digits only, read-only)

## Tasks / Subtasks

- [x] Task 1: Create edit card page component (AC: 1, 2, 3, 4)
  - [x] Subtask 1.1: Create `app/cards/[id]/edit/page.tsx` as Server Component
  - [x] Subtask 1.2: Add edit form component with pre-populated fields
  - [x] Subtask 1.3: Set lastFourDigits as read-only input
  - [x] Subtask 1.4: Add submit and cancel buttons
- [x] Task 2: Create edit card server action (AC: 3, 5, 6, 7, 8)
  - [x] Subtask 2.1: Create `app/cards/[id]/edit/actions.ts` with `updateCard` Server Action
  - [x] Subtask 2.2: Implement Zod validation schema for update (reuse CreateCardSchema)
  - [x] Subtask 2.3: Validate userId matches card's userId (data isolation)
  - [x] Subtask 2.4: Update card in database using Prisma
  - [x] Subtask 2.5: Call revalidatePath("/cards") and revalidatePath("/dashboard")
  - [x] Subtask 2.6: Redirect to cards page on success
- [x] Task 3: Add edit button to card listing (AC: 1)
  - [x] Subtask 3.1: Update `app/cards/page.tsx` to add edit button per card
  - [x] Subtask 3.2: Link edit button to `/cards/[id]/edit`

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
- Place edit form page in `app/cards/[id]/edit/page.tsx` (dynamic route)
- Place Server Action in `app/cards/[id]/edit/actions.ts` (co-located with page)
- Use Zod validation schemas from `lib/validations.ts`

### Architecture Compliance

**Server Component Pattern:**
- Edit page MUST be Server Component (no "use client" directive)
- Fetch card data using Prisma in Server Component
- Pass pre-populated data to form via props

**Authentication Required:**
- MUST use `getServerSession()` to get actual userId
- Validate userId matches card's userId before update (data isolation - NFR24)
- Throw AUTH_ERROR if no valid session exists

**Server Action Pattern:**
- Update card MUST use Server Action (not API route)
- Use 'use server' directive
- Call `revalidatePath("/cards")` and `revalidatePath("/dashboard")` after update
- Use database transaction if needed (not required for single update)

**Input Validation:**
- MUST use Zod schema validation (reuse CreateCardSchema from Epic 2-6)
- Validate interest rate: z.number().min(0).max(100)
- Validate statement/due dates: z.number().min(1).max(31)
- Return user-friendly error messages on validation failure

**Data Integrity:**
- Last four digits field MUST be read-only (disabled input)
- Validate balance doesn't exceed credit limit on update
- Update all card fields except id, userId, createdAt, lastFourDigits

### References

- Architecture: Project Structure - Directory Organization
- Architecture: API Architecture Pattern - Server Actions + API Routes
- Architecture: Database Schema Architecture - CreditCard model
- Architecture: Error Handling Patterns - Global error handling, user-friendly messages
- PRD: FR12 (Users can edit credit card details)
- PRD: FR95 (System prevents submission when interest rate > 100% or negative)
- PRD: NFR7 (Balance updates reflect within 1 second)
- PRD: NFR18 (System never stores full credit card numbers)
- Architecture: Naming Patterns - Code naming conventions

### Testing Standards

- Test happy path: Edit card with valid updates
- Test validation errors: Invalid interest rate (>100%, negative)
- Test validation errors: Balance exceeds credit limit
- Test validation errors: Invalid statement/due dates
- Test data isolation: Attempt to edit another user's card (should fail)
- Test read-only: Verify last four digits cannot be edited
- Test revalidation: Verify dashboard updates immediately after edit

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation

### Completion Notes List

- Story file created successfully
- Critical dependencies documented (must fix hardcoded userId and implement custom OAuth first)
- 2026-01-06: Implemented all tasks and subtasks. Created edit card page component as Server Component with pre-populated form fields and read-only lastFourDigits. Created server action with Zod validation, userId validation for data isolation, Prisma updates, path revalidation, and redirect. Fixed missing Button import in cards page. All acceptance criteria satisfied:
  - AC: FR12: Users can edit credit card details from cards listing page ✅
  - AC: FR12: Edit form is pre-populated with existing card data ✅
  - AC: FR12: Edit form includes all required fields ✅
  - AC: FR12: Last four digits is read-only ✅
  - AC: FR12: System validates all inputs on save (Zod validation) ✅
  - AC: FR12: System validates interest rate (0-100%) ✅
  - AC: FR12: System validates balance doesn't exceed credit limit ✅
  - AC: FR12: System validates statement and due dates (1-31) ✅
  - AC: FR12: Users receive confirmation via redirect to cards page ✅
  - AC: FR12: Dashboard and cards list reflect updates via revalidation ✅
  - AC: NFR7: Updates reflect immediately via revalidation ✅
  - AC: NFR18: System never stores full card numbers (only last 4, read-only) ✅

### Change Log

- 2026-01-06: Implemented edit card functionality with Server Component and Server Action pattern. Created edit page with pre-populated form, server action with validation and data isolation checks. Fixed missing Button import in cards listing.
- 2026-01-06: **CODE REVIEW FIXES APPLIED**:
  - Fixed UpdateCardSchema validation consistency (removed incorrect .optional() modifiers)
  - Moved balance <= credit limit validation into Zod schema (eliminated duplicate logic)
  - Added error handling UI in edit page (error message display)
  - Added audit logging for card updates in server action
  - Improved error messages (specific authentication vs authorization errors)
  - Removed out-of-scope Delete button from cards listing
  - Added vitest test infrastructure with 9 comprehensive test cases
  - Added test scripts to package.json (test, test:run, test:ui)

### File List

.codemachine/artifacts/stories/2-4-add-edit-card-functionality.md
ezcc/app/cards/[id]/edit/page.tsx
ezcc/app/cards/[id]/edit/actions.ts
ezcc/app/cards/[id]/edit/__tests__/actions.test.ts
ezcc/app/cards/page.tsx
ezcc/lib/validations.ts
ezcc/vitest.config.ts
ezcc/vitest.setup.ts
ezcc/package.json
