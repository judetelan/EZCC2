# Story 4.1: Integrate Google Gemini API

Status: ready-for-dev

## Story

As a debt management user,
I want AI-powered insights on my dashboard powered by Google Gemini,
so that I get actionable recommendations on which card to pay first and how to save money on interest.

## Acceptance Criteria

1. [AC: FR3] Users can grant permission to access Google Gemini for AI insights via separate OAuth consent flow
2. [AC: FR50] System limits users to generating maximum 10 insights per day
3. [AC: NFR85] Daily Gemini API spend is capped at $100 with hard block when reached
4. [AC: NFR86] System alerts admin team at 80% of daily budget usage
5. [AC: NFR6] AI insights generation completes in less than 5 seconds (including Gemini API call time)
6. [AC: NFR81] AI insights generation completes in less than 5 seconds for 95% of requests
7. [AC: FR99] System displays cached insights when Gemini API is unavailable
8. [AC: NFR84] When Gemini API exceeds 5 second timeout, system displays cached insights with "last updated" timestamp
9. [AC: NFR87] Google Gemini API can fail without breaking core application functionality
10. [AC: NFR88] Feature-specific unavailable notifications are displayed when Gemini integration is down
11. [AC: NFR89] System recovers automatically when Gemini integration returns online
12. [AC: NFR90] No formal SLA with Google Gemini API (best-effort integration)
13. [AC: Architecture] Google Gemini API client configured with authentication
14. [AC: Architecture] Rate limiting middleware enforces 10 insights/day per user
15. [AC: Architecture] Cost tracking monitors daily spend and alerts at $80/$100
16. [AC: Architecture] Graceful degradation pattern implemented for API failures
17. [AC: Architecture] Insight caching system stores last 24 hours of insights
18. [AC: UX] Users can view consent status for Gemini features
19. [AC: UX] Users can revoke Gemini consent at any time via account settings

## Tasks / Subtasks

- [ ] Task 1: Set up Google Gemini project and credentials (AC: 13)
  - [ ] Subtask 1.1: Create Google Cloud project for Gemini API
  - [ ] Subtask 1.2: Enable Gemini API in Google Cloud Console
  - [ ] Subtask 1.3: Create OAuth 2.0 credentials (client ID, client secret)
  - [ ] Subtask 1.4: Configure environment variables (GOOGLE_GEMINI_CLIENT_ID, GOOGLE_GEMINI_CLIENT_SECRET)
  - [ ] Subtask 1.5: Configure OAuth redirect URI (NEXT_PUBLIC_APP_URL/auth/gemini/callback)

- [ ] Task 2: Implement Gemini OAuth consent flow (AC: 1, 18)
  - [ ] Subtask 2.1: Create `lib/google/auth/scopes.ts` with GEMINI_SCOPES
  - [ ] Subtask 2.2: Create `lib/google/auth/oauth-client.ts` shared OAuth client
  - [ ] Subtask 2.3: Create `app/auth/gemini/consent/page.tsx` for consent page
  - [ ] Subtask 2.4: Create `app/api/auth/gemini/callback/route.ts` for OAuth callback
  - [ ] Subtask 2.5: Update User model with `geminiConsentEnabled` flag (add migration if needed)
  - [ ] Subtask 2.6: Update session to store Gemini consent status
  - [ ] Subtask 2.7: Update middleware to handle Gemini consent flow

- [ ] Task 3: Implement Gemini API service wrapper (AC: 13)
  - [ ] Subtask 3.1: Create `lib/google/gemini/gemini-service.ts` with API client
  - [ ] Subtask 3.2: Implement Gemini API authentication with OAuth tokens
  - [ ] Subtask 3.3: Implement error handling for API failures (network, rate limits, timeouts)
  - [ ] Subtask 3.4: Implement exponential backoff retry logic (3 retries max, 30-second delays)
  - [ ] Subtask 3.5: Add timeout handling (5 second hard limit per NFR6)

- [ ] Task 4: Implement rate limiting (AC: 2, 14)
  - [ ] Subtask 4.1: Create `lib/google/gemini/rate-limiter.ts` with InsightRateLimiter class
  - [ ] Subtask 4.2: Implement `canGenerateInsight(userId)` method (10/day limit)
  - [ ] Subtask 4.3: Implement `getInsightsCount(userId)` method
  - [ ] Subtask 4.4: Update Insight model with @@index([userId, generatedAt]) for efficient counting
  - [ ] Subtask 4.5: Throw RATE_LIMIT error when daily limit exceeded
  - [ ] Subtask 4.6: Return user-friendly message: "You've reached your daily insight limit. Upgrade to premium for unlimited insights."

- [ ] Task 5: Implement cost tracking and monitoring (AC: 3, 4)
  - [ ] Subtask 5.1: Create `lib/cost-monitoring.ts` with GeminiCostTracker class
  - [ ] Subtask 5.2: Implement `trackUsage(userId, tokensUsed)` method
  - [ ] Subtask 5.3: Implement `getDailySpend()` method
  - [ ] Subtask 5.4: Implement alert threshold check (alert at 80% of $100 daily cap)
  - [ ] Subtask 5.5: Implement hard block when $100 daily cap reached
  - [ ] Subtask 5.6: Create `sendCostAlert(spend)` method for admin notifications
  - [ ] Subtask 5.7: Store cost tracking in database or external monitoring service

- [ ] Task 6: Implement insight caching system (AC: 7, 8, 17)
  - [ ] Subtask 6.1: Create `lib/google/gemini/cache-manager.ts` with InsightCache class
  - [ ] Subtask 6.2: Implement `getInsights(userId)` method with cache lookup
  - [ ] Subtask 6.3: Implement `setInsights(userId, insights)` method with 24-hour TTL
  - [ ] Subtask 6.4: Implement `isCacheValid(insights)` method (check age < 24 hours)
  - [ ] Subtask 6.5: Return cached insights when API unavailable or rate limited
  - [ ] Subtask 6.6: Display "Last updated: [timestamp]" for cached insights

- [ ] Task 7: Implement graceful degradation pattern (AC: 7, 9, 10, 11, 12, 16)
  - [ ] Subtask 7.1: Create `lib/graceful-degradation.ts` with common patterns
  - [ ] Subtask 7.2: Implement fallback to cached insights on API failure
  - [ ] Subtask 7.3: Implement toast notifications: "AI insights temporarily unavailable"
  - [ ] Subtask 7.4: Implement automatic retry on next page load
  - [ ] Subtask 7.5: Implement "feature unavailable" status indicator (yellow warning icon)
  - [ ] Subtask 7.6: Log all API failures with full error context for debugging

- [ ] Task 8: Implement insight generation placeholder (AC: 5, 6)
  - [ ] Subtask 8.1: Create `lib/google/gemini/insight-generator.ts` with generateInsights method
  - [ ] Subtask 8.2: Implement prompt builder for debt data analysis
  - [ ] Subtask 8.3: Implement API call with timeout (5 seconds)
  - [ ] Subtask 8.4: Implement response parsing (extract insights from Gemini response)
  - [ ] Subtask 8.5: Store generated insights in database (Insight model)
  - [ ] Subtask 8.6: Update cache with new insights on successful generation

- [ ] Task 9: Create consent management UI components (AC: 18, 19)
  - [ ] Subtask 9.1: Add Gemini consent toggle to settings page (if exists) or user profile
  - [ ] Subtask 9.2: Show consent status indicator (enabled/disabled)
  - [ ] Subtask 9.3: Implement revoke consent functionality (clear Gemini tokens, update flag)
  - [ ] Subtask 9.4: Update User.geminiConsentEnabled flag in database
  - [ ] Subtask 9.5: Call Gemini API only when consent is enabled

- [ ] Task 10: Test integration and error scenarios (AC: All)
  - [ ] Subtask 10.1: Test OAuth consent flow (grant permission, callback, consent flag set)
  - [ ] Subtask 10.2: Test rate limiting (generate 10 insights, verify 11th fails with RATE_LIMIT)
  - [ ] Subtask 10.3: Test cost tracking (monitor spend, verify alert at $80, hard block at $100)
  - [ ] Subtask 10.4: Test graceful degradation (simulate API failure, verify cached insights shown)
  - [ ] Subtask 10.5: Test timeout handling (simulate >5s API response, verify cached fallback)
  - [ ] Subtask 10.6: Test consent revoke (verify flag updated, API calls blocked)
  - [ ] Subtask 10.7: Test permission denied (user refuses consent, verify no errors, app still functional)

## Dev Notes

### CRITICAL: Fix Existing Issues Before Starting This Story

**BLOCKER - Must Complete First:**

1. **Fix Custom OAuth Implementation** (from Story 2.4 and 2.5 Dev Notes)
   - Remove NextAuth.js dependency if present
   - Implement `lib/session.ts` with `getServerSession()`
   - Update all hardcoded userId references to use actual session userId
   - Fix middleware to validate session

2. **Fix Prisma Client** (from Story 2.4 and 2.5 Dev Notes)
   - Update `lib/prisma.ts` with proper globalThis pattern
   - Remove duplicate import and typo if present

3. **Update Prisma Schema** (MAY BE NEEDED)
   - Check if User model has `geminiConsentEnabled` field
   - Add migration if field doesn't exist: `geminiConsentEnabled Boolean @default(false)`
   - Add migration if field doesn't exist: `calendarConsentEnabled Boolean @default(false)`

### Project Structure Notes

- Follow naming conventions: camelCase for functions, PascalCase for components
- Create Google integration structure under `lib/google/`
  - `lib/google/auth/` (shared OAuth client, scopes)
  - `lib/google/gemini/` (Gemini-specific services, rate limiter, cache manager)
- Place API routes in `app/api/auth/gemini/`
- Use Server Actions for mutations, API routes for external callbacks
- Test files co-located with implementation in `__tests__/` subdirectories

### Architecture Compliance

**Custom Google OAuth Implementation:**
- MUST NOT use NextAuth.js (architecture decision)
- Implement shared OAuth client in `lib/google/auth/oauth-client.ts`
- Implement separate consent flow for Gemini (not main authentication)
- Store Gemini consent status in User.geminiConsentEnabled field
- Use `getServerSession()` from lib/session.ts for authentication

**API Pattern:**
- Use Server Actions for mutations (consent revoke, insight generation)
- Use API Routes for external callbacks (Gemini OAuth callback)
- Server Actions MUST use 'use server' directive
- API callback route: `app/api/auth/gemini/callback/route.ts`

**State Management:**
- No global state library needed (architecture decision)
- Use Server Components for data fetching
- Use Client Components for interactive UI (consent toggles, status indicators)
- Revalidation via `revalidatePath()` after mutations

**Graceful Degradation Pattern:**
- Create common patterns in `lib/graceful-degradation.ts`
- Each feature can fail independently (NFR87)
- Display cached data as fallback (NFR84, NFR99)
- Clear user communication: "AI insights temporarily unavailable"
- Automatic retry on next page load
- Error boundaries prevent component failures from crashing entire page

**Cost Monitoring:**
- Implement daily budget tracking ($100/day cap)
- Alert at 80% of daily budget (NFR86)
- Hard block when daily cap reached (NFR85)
- Track token usage per user
- Store cost data in database or external monitoring service

**Rate Limiting:**
- Per-user limit: 10 insights/day (NFR83, FR50)
- Check limit before API call
- Return user-friendly message: "You've reached your daily insight limit"
- Use database index on [userId, generatedAt] for efficient counting

**Database Schema:**
- Insight model already defined in schema (from architecture):
  ```prisma
  model Insight {
    id          String   @id @default(cuid())
    userId      String
    user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
    type        String   // payoff-strategy, interest-savings, debt-free-date, etc.
    title       String
    message     String
    savings     Float?
    isApplied   Boolean  @default(false)
    isDismissed Boolean  @default(false)
    generatedAt DateTime @default(now())
    @@index([userId, generatedAt])
  }
  ```
- User model needs `geminiConsentEnabled Boolean @default(false)` (add migration if missing)

**Error Handling:**
- Catch all API failures (network, timeout, rate limits, auth errors)
- Log full error context for debugging
- Display user-friendly messages (not technical stack traces)
- Use toast notifications for feature unavailability
- Implement exponential backoff for retries (3 retries max, 30-second delays)

**Performance Requirements:**
- Insight generation < 5 seconds (NFR6, NFR81)
- Use 5-second timeout for API calls
- Cache insights for 24 hours to reduce API calls
- Prioritize cached insights over API on slow connections

**Testing Standards:**
- Use vitest (established in Story 2.4)
- Test happy path: OAuth consent flow, insight generation
- Test error paths: API failure, rate limit, timeout, auth error
- Test data isolation: Users can only access their own insights
- Test graceful degradation: Verify cached insights shown on API failure
- Test cost tracking: Verify alert at $80, hard block at $100
- Test consent management: Verify revoke blocks API calls

### References

- Architecture: Custom Google OAuth 2.0 Implementation
- Architecture: Google Integration Architecture (Hybrid: shared OAuth client, separate services)
- Architecture: Graceful Degradation Pattern
- Architecture: Database Schema Architecture (Insight model, User model)
- Architecture: Error Handling Patterns (Global error handling, user-friendly messages)
- Architecture: API Architecture Pattern (Hybrid: Server Actions + API Routes)
- Architecture: Naming Patterns (Code naming conventions)
- PRD: FR3 (Users can grant permission to access Google Gemini)
- PRD: FR39 (System generates 3 to 5 AI insights for users on dashboard load)
- PRD: FR50 (System limits users to generating maximum 10 insights per day)
- PRD: NFR6 (AI insights generation completes in less than 5 seconds)
- PRD: NFR14 (System displays cached insights when Gemini API exceeds 5 seconds)
- PRD: NFR81-NFR86 (Gemini AI Integration requirements)
- PRD: NFR87-NFR90 (Integration Graceful Degradation)
- PRD: Story 4.1 Requirements (API client, rate limiting, cost tracking, caching)

### Previous Story Intelligence

**From Story 2.4 (Edit Card):**
- Critical dependencies: Custom OAuth implementation MUST be completed first
- Server Action pattern: 'use server' directive, revalidatePath() after mutations
- getServerSession() MUST be used for authentication (not hardcoded userId)
- Zod validation for all inputs
- Data isolation: Validate userId matches resource userId before any operation

**From Story 2.5 (Delete Card):**
- Graceful degradation: Toast notifications for feature unavailability
- Error boundaries prevent single component failures from crashing entire page
- Server Actions with userId validation for all mutations
- Test infrastructure: vitest with comprehensive test coverage

**Key Learnings to Apply:**
1. DO NOT proceed with this story until lib/session.ts is implemented and working
2. DO NOT proceed until Prisma client is fixed (globalThis pattern)
3. Use Server Actions, not API routes, for mutations
4. Always validate userId before database operations
5. Use revalidatePath() for UI updates after mutations
6. Implement comprehensive error handling with user-friendly messages
7. Use vitest for testing (infrastructure already set up)
8. Create test files in `__tests__/` subdirectories co-located with implementation

## Dev Agent Record

### Agent Model Used

claude-sonnet-3.5-20241022

### Debug Log References

None - This is initial story creation for Epic 4

### Completion Notes List

- Story file created successfully
- Comprehensive context extracted from epics, PRD, architecture, and previous stories
- Critical dependencies documented (custom OAuth MUST be completed first)
- All architectural patterns and guardrails specified
- Testing standards aligned with previous stories (vitest)
- Graceful degradation patterns documented for API failures

### Change Log

- 2026-01-06: Initial story creation for Epic 4.1 - Integrate Google Gemini API
  - Extracted Epic 4 requirements and business value
  - Mapped all acceptance criteria to FRs and NFRs
  - Created comprehensive task breakdown with 10 main tasks and 52 subtasks
  - Documented critical dependencies from previous stories (OAuth, Prisma fixes)
  - Specified all architectural compliance requirements
  - Aligned testing standards with vitest (established in Story 2.4)
  - Documented graceful degradation patterns for API failures
  - Specified cost tracking and rate limiting requirements
  - Included consent management UI requirements
  - Set status to ready-for-dev

### File List

.codemachine/artifacts/stories/4-1-integrate-google-gemini-api.md
