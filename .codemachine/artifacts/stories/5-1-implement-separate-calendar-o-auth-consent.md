# Story 5.1: Implement Separate Calendar OAuth Consent

Status: ready-for-dev

## Story

As a debt management user,
I want to grant permission to access Google Calendar for payment reminders via a separate OAuth consent flow,
so that I can receive automatic calendar events for credit card due dates with multi-level reminders without disrupting my main authentication.

## Acceptance Criteria

1. [AC: FR51] Users can authorize Google Calendar access via OAuth
2. [AC: FR2] Calendar consent is separate from main authentication OAuth
3. [AC: FR52] System creates calendar events for each credit card payment due date (via subsequent stories, infrastructure prepared)
4. [AC: Architecture] Google Calendar API client configured with authentication
5. [AC: Architecture] Separate OAuth consent flow implemented for Calendar access
6. [AC: Architecture] Calendar consent status stored in User.calendarConsentEnabled flag
7. [AC: NFR71] Google OAuth authentication flow completes in less than 3 seconds
8. [AC: NFR72] OAuth tokens are refreshed automatically when expired
9. [AC: NFR73] System handles OAuth token expiration gracefully with clear user messaging
10. [AC: Architecture] User can revoke Calendar consent at any time via settings
11. [AC: UX] Users can view consent status for Calendar features
12. [AC: Architecture] Calendar OAuth tokens stored separately from main auth tokens
13. [AC: NFR75] Failed calendar syncs are automatically retried (infrastructure prepared)
14. [AC: NFR76] Calendar sync status indicator shows last sync time and current state
15. [AC: NFR77] When Google Calendar API is unavailable, system displays "Calendar sync unavailable" toast notification but app remains functional
16. [AC: NFR87] Google Calendar API can fail without breaking core application functionality
17. [AC: NFR88] Feature-specific unavailable notifications are displayed when Calendar integration is down

## Tasks / Subtasks

- [ ] Task 1: Set up Google Calendar project and credentials (AC: 4)
  - [ ] Subtask 1.1: Create Google Cloud project for Calendar API
  - [ ] Subtask 1.2: Enable Google Calendar API in Google Cloud Console
  - [ ] Subtask 1.3: Create OAuth 2.0 credentials (client ID, client secret)
  - [ ] Subtask 1.4: Configure environment variables (GOOGLE_CALENDAR_CLIENT_ID, GOOGLE_CALENDAR_CLIENT_SECRET)
  - [ ] Subtask 1.5: Configure OAuth redirect URI (NEXT_PUBLIC_APP_URL/auth/calendar/callback)

- [ ] Task 2: Implement Calendar OAuth consent flow (AC: 1, 2, 5, 6, 12)
  - [ ] Subtask 2.1: Create `lib/google/auth/scopes.ts` with CALENDAR_SCOPES
  - [ ] Subtask 2.2: Create shared `lib/google/auth/oauth-client.ts` (reuse pattern from Story 4.1)
  - [ ] Subtask 2.3: Create `app/auth/calendar/consent/page.tsx` for consent page
  - [ ] Subtask 2.4: Create `app/api/auth/calendar/callback/route.ts` for OAuth callback
  - [ ] Subtask 2.5: Update User model with calendar tokens storage (add migration if needed)
  - [ ] Subtask 2.6: Update session to store Calendar consent status
  - [ ] Subtask 2.7: Update User.calendarConsentEnabled flag after successful OAuth

- [ ] Task 3: Implement Calendar API service wrapper (AC: 4)
  - [ ] Subtask 3.1: Create `lib/google/calendar/calendar-service.ts` with API client
  - [ ] Subtask 3.2: Implement Calendar API authentication with OAuth tokens
  - [ ] Subtask 3.3: Implement error handling for API failures (network, rate limits, timeouts)
  - [ ] Subtask 3.4: Implement exponential backoff retry logic (3 retries max, 30-second delays)
  - [ ] Subtask 3.5: Add timeout handling (2 second hard limit per NFR8)

- [ ] Task 4: Implement rate limiting (AC: 13-14)
  - [ ] Subtask 4.1: Create `lib/google/calendar/rate-limiter.ts` with CalendarSyncRateLimiter class
  - [ ] Subtask 4.2: Implement `canSync(userId)` method (10/hour limit)
  - [ ] Subtask 4.3: Implement `getSyncCount(userId)` method
  - [ ] Subtask 4.4: Throw RATE_LIMIT error when hourly limit exceeded
  - [ ] Subtask 4.5: Return user-friendly message: "You've reached your hourly calendar sync limit. Try again in an hour."

- [ ] Task 5: Implement graceful degradation pattern (AC: 7, 15-17)
  - [ ] Subtask 5.1: Create `lib/graceful-degradation.ts` with common patterns (reuse from Story 4.1)
  - [ ] Subtask 5.2: Implement fallback for Calendar API failures
  - [ ] Subtask 5.3: Implement toast notifications: "Calendar sync temporarily unavailable"
  - [ ] Subtask 5.4: Implement automatic retry on next page load
  - [ ] Subtask 5.5: Implement "feature unavailable" status indicator (yellow warning icon)
  - [ ] Subtask 5.6: Log all API failures with full error context for debugging

- [ ] Task 6: Create consent management UI components (AC: 10-11)
  - [ ] Subtask 6.1: Add Calendar consent toggle to settings page (if exists) or user profile
  - [ ] Subtask 6.2: Show consent status indicator (enabled/disabled)
  - [ ] Subtask 6.3: Implement revoke consent functionality (clear Calendar tokens, update flag)
  - [ ] Subtask 6.4: Update User.calendarConsentEnabled flag in database
  - [ ] Subtask 6.5: Call Calendar API only when consent is enabled

- [ ] Task 7: Test integration and error scenarios (AC: All)
  - [ ] Subtask 7.1: Test OAuth consent flow (grant permission, callback, consent flag set)
  - [ ] Subtask 7.2: Test rate limiting (attempt 10 syncs, verify 11th fails with RATE_LIMIT)
  - [ ] Subtask 7.3: Test graceful degradation (simulate API failure, verify toast shown)
  - [ ] Subtask 7.4: Test timeout handling (simulate >2s API response, verify retry logic)
  - [ ] Subtask 7.5: Test consent revoke (verify flag updated, API calls blocked)
  - [ ] Subtask 7.6: Test permission denied (user refuses consent, verify no errors, app still functional)
  - [ ] Subtask 7.7: Test OAuth expiration and automatic refresh

## Dev Notes

### CRITICAL: Fix Existing Issues Before Starting This Story

**BLOCKER - Must Complete First:**

1. **Verify User Model Has Required Fields** (from Prisma Schema)
   - ✅ User.calendarConsentEnabled field exists in schema (line 15)
   - ✅ User.calendarEvents relation exists in schema (line 21)
   - ⚠️ VERIFY: CalendarEvent model has token storage fields (googleEventId, syncStatus)
   - ⚠️ MAY NEED MIGRATION: Add fields to User model if not present:
     - `calendarAccessToken String?`
     - `calendarRefreshToken String?`
     - `calendarTokenExpiresAt DateTime?`

2. **Reuse Gemini OAuth Patterns** (from Story 4.1)
   - Use `lib/google/auth/oauth-client.ts` as shared OAuth client
   - Copy patterns from `lib/google/gemini/gemini-service.ts` for Calendar service
   - Adapt rate limiting pattern from `lib/google/gemini/rate-limiter.ts`

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Create Google integration structure under `lib/google/`:
  - `lib/google/auth/` (shared OAuth client, scopes) - REUSE from Story 4.1
  - `lib/google/calendar/` (Calendar-specific services, rate limiter)
  - `lib/google/gemini/` (Gemini services - ALREADY EXISTS from Story 4.1)
- Place API routes in `app/api/auth/calendar/`
- Use Server Actions for mutations, API routes for external callbacks
- Test files co-located with implementation in `__tests__/` subdirectories

### Architecture Compliance

**Custom Google OAuth Implementation:**
- MUST NOT use NextAuth.js (architecture decision)
- Implement shared OAuth client in `lib/google/auth/oauth-client.ts` (REUSE from Story 4.1)
- Implement separate consent flow for Calendar (not main authentication)
- Store Calendar consent status in User.calendarConsentEnabled field
- Store Calendar OAuth tokens separately from main auth tokens in User model
- Use `getServerSession()` from lib/session.ts for authentication

**API Pattern:**
- Use Server Actions for mutations (consent revoke, calendar sync operations)
- Use API Routes for external callbacks (Calendar OAuth callback)
- Server Actions MUST use 'use server' directive
- API callback route: `app/api/auth/calendar/callback/route.ts`

**State Management:**
- No global state library needed (architecture decision)
- Use Server Components for data fetching
- Use Client Components for interactive UI (consent toggles, status indicators)
- Revalidation via `revalidatePath()` after mutations

**Graceful Degradation Pattern:**
- Create common patterns in `lib/graceful-degradation.ts` (REUSE from Story 4.1)
- Each feature can fail independently (NFR87)
- Display user-friendly messages when Calendar API is unavailable
- Automatic retry on next page load
- Error boundaries prevent component failures from crashing entire page

**OAuth Token Management:**
- Implement token refresh automatically when expired (NFR72)
- Handle token expiration gracefully with clear messaging (NFR73)
- Store tokens securely in database (User model fields)
- Implement separate token storage for Calendar vs main auth

**Database Schema:**
- CalendarEvent model already defined in schema (from architecture):
  ```prisma
  model CalendarEvent {
    id            String   @id @default(cuid())
    userId        String
    user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
    googleEventId String   @unique
    cardId        String
    eventTitle    String
    eventDetails  String
    reminderDate  DateTime
    lastSyncedAt  DateTime @updatedAt
    syncStatus    String

    @@index([userId])
    @@index([googleEventId])
  }
  ```
- User model MAY NEED migration for Calendar OAuth token storage:
  ```prisma
  model User {
    // existing fields...
    calendarAccessToken  String?
    calendarRefreshToken String?
    calendarTokenExpiresAt DateTime?
    calendarConsentEnabled Boolean @default(false) // Already exists
  }
  ```

**Error Handling:**
- Catch all API failures (network, timeout, rate limits, auth errors)
- Log full error context for debugging
- Display user-friendly messages (not technical stack traces)
- Use toast notifications for feature unavailability
- Implement exponential backoff for retries (3 retries max, 30-second delays)

**Performance Requirements:**
- OAuth consent flow completes in < 3 seconds (NFR71)
- Calendar sync operations < 2 seconds per card (NFR8)
- Use 2-second timeout for API calls
- Implement rate limiting to prevent excessive API calls

**Testing Standards:**
- Use vitest (established in Story 2.4)
- Test happy path: OAuth consent flow, token refresh, consent revoke
- Test error paths: API failure, rate limit, timeout, auth error
- Test data isolation: Users can only access their own calendar events
- Test graceful degradation: Verify toast shown on API failure
- Test consent management: Verify revoke blocks API calls
- Test token refresh: Verify automatic refresh when expired

### References

- Architecture: Custom Google OAuth 2.0 Implementation
- Architecture: Google Integration Architecture (Hybrid: shared OAuth client, separate services)
- Architecture: Graceful Degradation Pattern
- Architecture: Database Schema Architecture (CalendarEvent model, User model)
- Architecture: Error Handling Patterns (Global error handling, user-friendly messages)
- Architecture: API Architecture Pattern (Hybrid: Server Actions + API Routes)
- Architecture: Naming Patterns (Code naming conventions)
- PRD: FR2 (Users can grant permission to access their Google Calendar)
- PRD: FR51 (Users can authorize Google Calendar access via OAuth)
- PRD: NFR71-NFR73 (Google OAuth Integration requirements)
- PRD: NFR75-NFR77 (Calendar Integration: sync success, retry logic, status indicator)
- PRD: NFR87-NFR88 (Integration Graceful Degradation)
- PRD: Story 5.1 Requirements (separate OAuth consent, Calendar API client, token management)
- Story 4.1: Reuse patterns from Gemini integration (shared OAuth client, graceful degradation)

### Previous Story Intelligence

**From Story 4.1 (Integrate Google Gemini API):**
- ✅ Session management implemented in `lib/session.ts` (JWT-based)
- ✅ Prisma client properly set up in `lib/prisma.ts` (globalThis pattern)
- ✅ User model has `geminiConsentEnabled` and `calendarConsentEnabled` fields
- ✅ Server Component pattern established (data fetching in Server Components)
- ✅ Client Component pattern established (interactive UI)
- ✅ Server Actions pattern established ('use server' directive)
- ✅ Graceful degradation patterns created in `lib/graceful-degradation.ts` (REUSE THIS)
- ✅ Shared OAuth client pattern created in `lib/google/auth/oauth-client.ts` (REUSE THIS)
- ✅ Rate limiting pattern established (adapt for Calendar)
- ✅ Testing infrastructure established (vitest)

**Key Learnings to Apply:**
1. REUSE `lib/google/auth/oauth-client.ts` - DO NOT create duplicate
2. REUSE `lib/graceful-degradation.ts` - DO NOT create duplicate
3. Follow Server Action pattern for mutations
4. Use getServerSession() for authentication (never hardcode userId)
5. Use vitest for testing (infrastructure already set up)
6. Create test files in `__tests__/` subdirectories co-located with implementation
7. Store Calendar OAuth tokens in User model (NOT in session cookies for security)

**From Story 2.4 and 2.5 (Card Edit/Delete):**
- Server Actions MUST use 'use server' directive
- Always validate userId before database operations
- Use revalidatePath() for UI updates after mutations
- Error boundaries prevent component failures from crashing entire page
- Implement comprehensive error handling with user-friendly messages

### Testing Standards

- Test happy path: OAuth consent flow (grant permission, callback, consent flag set)
- Test error paths: API failure, rate limit, timeout, auth error, permission denied
- Test data isolation: Users can only access their own calendar events
- Test graceful degradation: Verify toast notification shown on API failure
- Test consent management: Verify revoke functionality (flag updated, tokens cleared, API calls blocked)
- Test token refresh: Verify automatic refresh when expired
- Test OAuth timeout: Verify user-friendly message on timeout (>3 seconds)
- Test rate limiting: Verify 10 syncs/hour limit enforced
- Test performance: Verify OAuth consent flow < 3 seconds (NFR71)

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation for Epic 5

### Completion Notes List

- Story file created successfully
- Comprehensive context extracted from epics, PRD, architecture, and previous stories
- Critical dependencies documented (reuse patterns from Story 4.1)
- All architectural patterns and guardrails specified
- Testing standards aligned with previous stories (vitest)
- Graceful degradation patterns documented (reuse from Story 4.1)
- Database schema verified (User model fields checked)
- OAuth token management requirements specified
- Specified that User model MAY need migration for Calendar OAuth token storage

### Change Log

- 2026-01-06: Initial story creation for Epic 5.1 - Implement Separate Calendar OAuth Consent
  - Extracted Epic 5 requirements and business value
  - Mapped all acceptance criteria to FRs and NFRs
  - Created comprehensive task breakdown with 7 main tasks and 35 subtasks
  - Documented critical dependencies (reuse patterns from Story 4.1 OAuth and graceful degradation)
  - Specified all architectural compliance requirements
  - Aligned testing standards with vitest (established in Story 2.4)
  - Documented OAuth token management requirements
  - Noted potential User model migration needed for Calendar OAuth tokens
  - Set status to ready-for-dev

### File List

.codemachine/artifacts/stories/5-1-implement-separate-calendar-o-auth-consent.md
