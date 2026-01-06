---
title: 'UX Design Specification'
project: 'ezcc'
date: '2026-01-05'
author: ''
status: 'draft'
---

# ezcc - UX Design Specification

<!-- Content will be appended sequentially through collaborative workflow steps -->

## Executive Summary

### Project Vision

A web application that helps Filipinos track credit card debt across multiple banks, automatically calculates interest-based payments, provides AI-powered payoff strategies via Google Gemini, and syncs payment reminders to Google Calendar. The product delivers the "in control" moment - users add all cards in under 5 minutes, see their complete debt picture for the first time, get actionable AI insights on which card to pay first, and never miss another payment.

### Target Users

**Primary User Profile:** Filipinos aged 25-40 (working professionals) with 3-6 credit cards who feel overwhelmed by managing multiple due dates across different banks and seeing balances grow despite minimum payments.

**Representative Users:**
- **Maria Santos:** Marketing coordinator, 3 cards (BDO, BPI, Metrobank), ₱180k debt, paying minimums but balance keeps growing, missed 3 payments this year
- **Kuya Mark:** Freelance designer, 6 cards (3 maxed out), ₱420k debt, variable income, scattered due dates, paying ₱15,000+/month in minimums but balances barely move

**User Behaviors:**
- Tech-savvy enough for web apps and cloud services (Google Calendar, Gmail)
- Need simple, intuitive interfaces (not power users)
- Primarily mobile-first but use desktop for focused sessions
- Quick check-ins throughout the day (5-10 seconds)
- Monthly payment sessions (15-30 minutes focused)
- Log purchases on-the-go right after buying

### Key Design Challenges

1. **Multi-card visualization complexity** - Displaying multiple cards (3-6 for most users) with different banks, balances, due dates, and utilization rates in a clean, scannable way on mobile screens

2. **Interest calculation clarity without anxiety** - Making the concept of principal vs. interest understandable by showing both the pain ("You're paying ₱8,500/month in interest") and the hope ("Pay BDO first to save ₱1,230/month")

3. **AI trust and actionability** - Users need to trust the AI insights and understand exactly what to do (specific card, specific amount, why it matters)

4. **Graceful degradation** - Clear communication when Calendar or AI features are temporarily down without breaking user confidence in the app

5. **Frictionless mobile data entry** - Logging purchases on-the-go (right after buying) needs to be quick and minimal

6. **Progressive complexity revelation** - Start simple and reveal advanced features gradually as users engage more with the product

### Design Opportunities

1. **Dashboard clarity as competitive moat** - A single view showing the complete debt picture in seconds (vs. checking 3-6 bank apps)

2. **AI-driven simplicity** - Transform complex debt data into 1-2 sentence, specific recommendations like "Pay BDO ₱12,000 to save ₱1,230 this month"

3. **Calendar as the habit-forming hook** - Reminders that bring users back to the app repeatedly, building engagement and retention

4. **Progress visualization** - Show users their debt reduction over time to build motivation and reinforce the "in control" feeling

5. **5-minute onboarding advantage** - The speed from sign-up to complete dashboard is a major UX differentiator - fast path to value

### Core UX Principles

1. **Emotional hook first** - Prioritize "What to pay next" (AI insight) at the top of the dashboard as the immediate value moment; overall debt status is secondary summary below

2. **Interest with savings context** - Always show interest payments alongside potential savings to reduce anxiety and create action: "You're paying ₱8,500/month in interest. Pay BDO first and save ₱1,230/month"

3. **Progressive complexity** - Start with simple numbers and color-coded utilization bars (red/green); charts and analytics are "explore further" or scroll-down content that reveals gradually

4. **Mobile quick-check, desktop deep-dive** -
   - Mobile: 5-10 second glance → "What's due? Which card to pay?"
   - Desktop: 15-30 minute session → Analytics, history, detailed breakdown

5. **Fast onboarding, slow complexity** - Get users to dashboard in under 5 minutes without clutter; complexity reveals naturally as they use the app more

## Core User Experience

### Defining Experience

**The Core Loop:** 5-10 second dashboard quick-check repeated 3-4 times per week. Users open the app, see actionable AI insight ("Pay BDO ₱12,000 to save ₱1,230"), and close the app. This habit loop drives all retention and engagement. Everything else - onboarding, adding cards, logging purchases, making payments - is setup to enable those frequent value moments.

**Critical Success:** Dashboard quick-check. If users see actionable insight in <10 seconds every time, they keep coming back. If it takes > 10 seconds, the habit loop breaks and users won't return.

### Platform Strategy

**Primary Platform:** Web application built with Next.js 14+ (hybrid SSR + client-side navigation). Progressive Web App (PWA) approach for future v2 features.

**Device Strategy:** Mobile-first touch-based design for quick checks (5-10 second glances), fully accessible with mouse/keyboard for desktop deep-dive sessions (15-30 minutes focused analytics work).

**Connectivity Requirement:** Online-only for MVP. Core features (payments, purchases, AI insights, calendar sync) require connectivity. Future v2: PWA with cached dashboard viewing only for offline access.

**Device Capabilities Leverage:**
- Mobile: Camera for receipt OCR (v2+), local storage for user preferences
- Desktop: Multiple tabs/windows, larger screens for complex analytics
- Both: Web APIs (Fetch, LocalStorage, Canvas for charts)

**Accessibility Target:** WCAG 2.1 AA compliance across all authenticated pages, with full keyboard navigation and screen reader support.

### Effortless Interactions

**Dashboard Load (5-10 seconds):**
- Open app → See actionable AI insight immediately (no tapping, no waiting, no refresh)
- Due dates, totals, and recommendations visible above fold
- Zero thought required - just open and glance

**Purchase Logging (< 15 seconds):**
- Tap card → Type amount → Tap category → Done
- Today's date auto-selected, last used category pre-filled
- Minimal fields, smart defaults, fast completion

**Adding Cards (One-time setup):**
- Smart defaults: last 4 digits only (no full card numbers), due dates pre-filled with common Philippines patterns (15th, 30th)
- No mandatory fields beyond essentials
- Not rushed - can take time, but only happens once per card

**Complete Debt Picture (Automatic):**
- Add all cards → Dashboard instantly shows total debt, utilization, next payments
- No manual calculations or "refresh" button needed
- Aggregation happens automatically in background

**Calendar Sync (Set and forget):**
- Add card → Calendar event created automatically (multi-level reminders: 1 day and 3 days before due date)
- Updates automatically when payment amounts change
- Once synced, never adjust again

**Interest Calculation (Instant):**
- Payment logged → Principal vs. interest breakdown shows instantly
- "You saved ₱1,230 in interest this payment" displayed immediately
- No manual math or waiting

### Critical Success Moments

**First-Time User Success (5-minute onboarding):**
Google OAuth sign-up → Add all cards (3-6) → See complete debt picture → AI recommendation appears: "Pay BDO first to save ₱12,300 in interest over the next year." User thinks: "Aha, this is exactly what I needed."

**"This is Better" Moment (Calendar integration):**
3 days before BDO due date, user receives Google Calendar reminder: "BDO payment due in 3 days - ₱8,750 minimum. Pay ₱12,000 to cut interest by 40%." User realizes: "I used to miss these payments constantly. Now I never will."

**Payment Logging Success (Immediate payoff):**
Log ₱12,000 payment → Balance drops immediately from ₱45,000 to ₱33,000. "You saved ₱1,230 in interest this payment" displays instantly. User feels: "I'm in control. My action has impact."

**Debt Reduction Visible (3 months):**
Check dashboard after 3 months → Utilization dropped from 67% to 50%. Progress visualization shows downward trend. User thinks: "This is working. I'm making real progress."

**Interest Savings Realized (AI trust):**
Followed AI recommendation for 2 months → Dashboard shows "You saved ₱3,460 in interest by paying BDO first." Trust in AI skyrockets. User thinks: "This AI knows what it's doing."

**Error Recovery Handled Gracefully (Calendar API down):**
User opens app → Sees "Calendar sync unavailable, we'll retry automatically" toast → Keeps using core features → 3 hours later sees "Sync restored" notification → Payment event now in calendar. Trust maintained, not broken.

**Make-or-Break Flows:**
- Dashboard load time: If > 10 seconds, habit loop breaks and users won't return
- Payment accuracy: If payments aren't logged correctly, all data is wrong and trust is lost
- AI insight relevance: If recommendations aren't actionable or specific, users won't trust the system

### Experience Principles

**5-Second Value Principle:**
Dashboard must show actionable AI insight within 5-10 seconds of opening. No taps, no waiting, no navigation required. The value must be immediate and visible above the fold.

**Zero Friction for Daily Use Principle:**
Repeatable actions (dashboard check, purchase log) must be effortless and fast (< 15 seconds). Setup (onboarding, adding cards) can take time but happens only once. Daily use friction must be near zero.

**Automatic Intelligence Principle:**
Complex calculations happen invisibly - interest breakdown, calendar sync, AI recommendations. Users shouldn't think about how it works, they should just see results. Magic happens behind the scenes.

**Trust Through Transparency Principle:**
Show the math. Display balance drops immediately after payments. Show interest savings: "You saved ₱1,230 this payment." Show cumulative totals: "You saved ₱3,460 in interest by paying BDO first." Communicate errors clearly ("Calendar sync unavailable, we'll retry") and recover gracefully ("Sync restored").

**Progress as Motivation Principle:**
Make progress visible at multiple timeframes. Immediate (balance drop after payment), medium (interest savings this month), long (utilization dropped from 67% to 50% in 3 months). Progress visualization reinforces "this is working" and builds the "in control" feeling.

## Desired Emotional Response

### Primary Emotional Goals

**Relief + Confidence**
Move users from "overwhelmed and anxious" about debt scattered across multiple bank apps to "in control and capable" with a single, actionable dashboard. The emotional transformation is the core value proposition.

**What Makes Them Tell Friends:**
"You have to try this - I can finally see ALL my debt in one place. It tells me exactly which card to pay first, and I'm actually saving money on interest. I haven't missed a payment in 3 months, and my utilization dropped from 67% to 50%."

**After Accomplishing Goal:**
Pride + Motivation. "I did it. I'm making real progress. The AI recommendations actually work."

**Differentiation:**
- **Relief:** One dashboard vs. 3-6 siloed bank apps (cross-bank visibility)
- **Confidence:** Actionable AI ("Pay BDO first, save ₱1,230") vs. generic "spend less"
- **Peace of mind:** Calendar reminders that work vs. ignored in-app notifications

### Emotional Journey Mapping

**1. Discovery (Skeptical + Hopeful)**
- First impression: "This sounds too good to be true, but I'll try it"
- Emotional state: Guarded optimism, willingness to experiment

**2. First Dashboard (Relief + Confidence)**
- Seeing complete debt picture in one place for the first time
- AI recommendation: "Pay BDO first to save ₱12,300 in interest"
- Emotional state: "Aha! This is exactly what I needed"

**3. Action (Payment Logged)**
- User logs ₱12,000 payment
- Instant feedback: Balance drops from ₱45,000 to ₱33,000
- "You saved ₱1,230 in interest this payment" displays immediately
- Emotional state: Accomplishment + Delight

**4. Reward (Progress Visible)**
- Check dashboard after 3 months
- Utilization dropped from 67% to 50%
- "You saved ₱3,460 in interest by paying BDO first"
- Emotional state: Motivation + Reinforcement

**5. Return (Curiosity + Trust)**
- Opening app 3-4 times per week
- "I wonder if I saved more interest" or "How's my utilization today?"
- Emotional state: Anticipation + Trust in the system

**6. Goal Hit (Pride)**
- Paid off first card completely
- Emotional state: Pride + "I've got this" - full transformation from anxiety to confidence

### Micro-Emotions

**Priority Order:**

1. **Trust (Foundational)**
   - AI recommendations: "Pay BDO first" must be mathematically sound
   - Calculations: Interest breakdown must be accurate to 2 decimal places
   - If trust breaks, product fails
   - Reinforced by: Showing the math, citing specific numbers, transparent error messages

2. **Confidence (Decision-making)**
   - Never wonder "what do I do next?"
   - Clear next action always visible at top of dashboard
   - Reduces decision fatigue
   - Reinforced by: AI insight prominence, color-coded indicators, single clear action

3. **Relief (Primary Value)**
   - From "I don't know my total debt" → "I see everything in one dashboard"
   - Anti-anxiety feeling throughout the experience
   - Core differentiator from bank apps (siloed views)
   - Reinforced by: One dashboard, automatic aggregation, set-and-forget calendar

4. **Accomplishment (Reinforcement)**
   - Every payment logged feels like a win
   - Progress visible immediately (balance drops)
   - Drives repeat behavior
   - Reinforced by: Instant feedback, "You saved..." messages, progress tracking

5. **Curiosity (Engagement)**
   - "How's my progress today?"
   - "Did I save more interest?"
   - Drives 3-4x/week check-ins
   - Reinforced by: Progress teasers, "Last updated" timestamps, trend visibility

**Not Critical for MVP:**
- Delight (nice-to-have, not must-have)
- Excitement (debt is serious, not fun)
- Belonging (community is v2+ feature)

### Design Implications

**Trust → Design Choices:**
- Show the math: Breakdown of principal vs. interest for every payment
- Cite specific numbers: "Save ₱1,230 by paying BDO first" (not vague "save money")
- Transparent error messages: "Calendar sync unavailable, we'll retry automatically" with estimated time
- Consistent, predictable behavior across all interactions
- Graceful degradation: When integrations fail, users know you've thought about it, not that the app is broken

**Confidence → Design Choices:**
- AI insight always at top: "Pay BDO ₱12,000 to save ₱1,230" - single clear next action
- Clear progress indicators: Loading spinner → "Updating your balance..." → "Done!" (no ambiguity)
- Color-coded indicators (red/yellow/green) for quick scanning of utilization
- No ambiguous states or confusing options
- Single clear action path, never "what do I do next?"

**Relief → Design Choices:**
- One dashboard showing ALL debt (vs. checking 3-6 bank apps individually)
- Automatic aggregation (no manual calculations or refresh buttons needed)
- Calendar reminders work automatically (set and forget, multi-level reminders)
- Total debt visible at a glance above the fold
- Clutter-free mobile view focused on 3 things:
  1. What to pay next (AI insight)
  2. What's due soon (upcoming payments)
  3. Am I making progress? (utilization bars)
- Hide complexity (charts, history) in "Explore" section - progressive revelation

**Accomplishment → Design Choices:**
- Instant feedback after payment: Balance drops immediately on screen
- "You saved ₱1,230 in interest this payment" displays instantly after logging
- Progress tracking: "Utilization dropped from 67% to 50% in 3 months"
- Micro-celebrations for milestones: "First payment logged! You're on your way"
- Celebratory messaging for goals achieved
- Visible progress trends reinforce repeat behavior

**Curiosity → Design Choices:**
- "Last updated: 2 hours ago" on insights (what's new since last check?)
- Progress trends visible at glance (is debt going down?)
- Upcoming payments preview (what's coming in next 7/14/30 days?)
- Progress teasers before opening app: "Your utilization dropped 2% since yesterday" → "Hmm, let me see"
- Cumulative savings totals visible: "You saved ₱3,460 in interest this month"

### Emotional Design Principles

**1. Trust-First Principle**
Every design decision must build or maintain trust. Show the math, cite specific numbers, communicate transparently during failures, and be consistent. Trust is foundational - if it breaks, the product fails.

**2. Single Clear Action Principle**
Never let users wonder "what do I do next?" The dashboard must show one clear, specific action at the top ("Pay BDO ₱12,000 to save ₱1,230"). Color-coded indicators and progress states eliminate confusion.

**3. Progressive Revelation Principle**
Start simple (3 key things on mobile dashboard) and reveal complexity gradually (charts, history in "Explore" section). Overwhelmed users don't feel relief - they feel more anxiety.

**4. Instant Feedback Principle**
Every action must have immediate, visible feedback. Payment logged → balance drops instantly. Interest savings displayed immediately. Clear loading states ("Updating your balance..." → "Done!"). No ambiguity.

**5. Grace Under Pressure Principle**
When things go wrong, communicate clearly and handle failures gracefully. "Calendar sync unavailable, we'll retry automatically" with estimated time. Users think "Good, they're on top of this" not "This app is broken."

**6. Curiosity Teaser Principle**
Create anticipation before users open the app. "Your utilization dropped 2% since yesterday" → curiosity drives engagement. Progress teasers make users want to check their status.

**7. Micro-Celebration Principle**
Small wins deserve acknowledgment. "First payment logged! You're on your way." "You saved ₱1,230 in interest this payment." Reinforces habit loop through positive reinforcement.

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

**Google Calendar**

**Core Problem Solved:**
Schedule management across life events, not just one category. Elegant solution: Unified calendar view, recurring events set once forever.

**Onboarding:**
Near-zero. Sign in → create event → done. No wizard, no required fields beyond essentials.

**Navigation & Hierarchy:**
Month/week/day views at top. Events listed chronologically. Time slots visible at glance. Clean, minimal UI.

**Innovative/Delightful:**
Drag-and-drop rescheduling is magical. Smart suggestions (time, location) feel helpful without being intrusive.

**Visual Design:**
Clean white space, minimal color. Blue for time-sensitive elements. Focus on content, not chrome.

**Errors:**
"Event not created" toast with specific reason (duplicate time). Clear but non-intrusive.

---

**BPI/BDO Mobile Banking**

**Core Problem Solved:**
Instant access to account balance, recent transactions, bill payments. Elegant: Quick dashboard with actionable tasks.

**Onboarding:**
One-time setup. After that, Face ID/biometrics for instant access. No login friction.

**Navigation:**
Bottom nav for mobile (Accounts, Payments, Cards). Dashboard front and center. Recent transactions one tap away.

**Innovative:**
Bill reminders push notifications 3 days before due date. QR code payments within app.

**Visual:**
Bank colors (BPI red, BDO blue) for quick recognition. Large, touch-friendly numbers.

**Errors:**
"Network error" with retry button. Failed payment shows specific reason (insufficient funds) not generic "error."

---

**Spreadsheets (Google Sheets/Excel)**

**Core Problem Solved:**
Complete flexibility to track anything custom. Elegant: No constraints, infinite possibilities via formulas.

**Onboarding:**
Zero learning curve. Everyone knows spreadsheets. Just create new sheet and go.

**Navigation:**
Tabs/sheets at bottom. Formula bar at top. Left-to-right, top-to-bottom information hierarchy is universal.

**Innovative:**
Real-time collaboration (multiple people editing together). Autosave that just works without thinking about it.

**Visual:**
Grid of cells with subtle borders. Green/red conditional formatting for visual feedback. Data-dense but organized.

**Errors:**
Formula errors show specific cell reference. #REF! highlights problem. Clear but technical language.

---

**Telegram**

**Core Problem Solved:**
Async communication without social pressure. Elegant: Read messages when ready, no "online" status anxiety.

**Onboarding:**
Phone number → OTP code → done. No profile setup required. Start messaging immediately.

**Navigation:**
Chat list left, active chat right. Bottom nav for key actions. Focused, single-screen experience.

**Innovative:**
Message edits visible to both parties without sending new message. "Read" receipts eliminate "did they see it?" anxiety.

**Visual:**
Green checkmarks for read status. Timestamps subtle. Dark mode by default. Minimal distraction.

**Errors:**
"Connecting..." spinner shows something's happening. Failed sends tap to retry. No scary error language.

### Transferable UX Patterns

**Navigation Patterns:**
- **Bottom nav for mobile** (BPI/BDO, Telegram) - Dashboard/Cards/Payments/Purchases navigation
- **Time filters** (7/14/30 days) inspired by Google Calendar's month/week/day selector
- **Per-card summary lists** with left-to-right hierarchy (spreadsheets pattern)

**Interaction Patterns:**
- **Set-and-forget reminders** (Google Calendar's recurring events) - card added once, reminders work forever
- **"Connecting..." spinner + tap to retry** (Telegram) - excellent for graceful error recovery
- **Color-coded conditional formatting** (spreadsheets) - green/yellow/red utilization bars
- **Bill reminders 3 days before due** (BPI/BDO) - matches DebtFree's calendar integration
- **Smart defaults** - auto-fill date, last-used category pre-selected

**Visual Patterns:**
- **Clean white space, minimal color** (Google Calendar) - supports Relief emotional goal
- **Bank colors for card recognition** (BPI red, BDO blue) - quick visual identification
- **Large, touch-friendly numbers** (BPI/BDO) - perfect for mobile debt amounts
- **Green checkmarks for status** (Telegram) - sync status indicators
- **Data-dense but organized** (spreadsheets) - for desktop analytics view

**Setup/Onboarding Patterns:**
- **Near-zero onboarding** (Google Calendar, Telegram) - sign in, add cards, done
- **One-time setup, then biometrics for instant access** (BPI/BDO pattern) - pattern for returning users (adapt for web: skip OAuth after first login)

### Anti-Patterns to Avoid

**From Bank App Analysis:**
- **Siloed views per bank** - users hate checking 3-6 apps for complete debt picture
- **Generic error messages** - "Error" without explanation creates confusion
- **Slow dashboard load** - >2 seconds frustrates users

**From Spreadsheet Analysis:**
- **Manual calculations and maintenance** - requires too much effort for daily use
- **No clear next actions** - users can just stare at data without knowing what to do

**From General UX Anti-Patterns:**
- **Modal-heavy interfaces** - breaks mobile flow
- **Required fields without clear value** - "Why do they need this?"
- **No offline capability for core views** - users expect cached data on load

### Design Inspiration Strategy

**What to Adopt:**
- **Set-and-forget reminders** - supports calendar integration core feature
- **Bottom nav for mobile** - proven pattern for mobile navigation
- **Color-coded conditional formatting** - perfect for utilization visualization
- **Near-zero onboarding** - matches 5-minute onboarding goal
- **"Connecting..." spinner + retry** - excellent for graceful error recovery

**What to Adapt:**
- **Bank colors for card recognition** - adapt for Philippine banks (BDO, BPI, Metrobank, Security Bank)
- **Time filters (7/14/30 days)** - adapt for upcoming payments view
- **Large, touch-friendly numbers** - adapt for PHP currency formatting
- **Green checkmarks for status** - adapt for sync status indicators

**What to Avoid:**
- **Siloed views per bank** - unified dashboard is core differentiator
- **Manual calculations** - automatic interest calculations are must-have
- **Modal-heavy interfaces** - mobile-first, avoid blocking modals
- **Generic error messages** - specific, transparent error communication

## Design System Foundation

### Design System Choice

**shadcn/ui (Radix UI + Tailwind CSS)**

Themeable component system built on accessible primitives, providing proven UI patterns with full customization flexibility.

### Rationale for Selection

**1. Speed for 3-4 Month Timeline**
Proven components accelerate development significantly compared to building from scratch. shadcn/ui provides production-ready components that can be copied directly into the project, reducing initial design and development time.

**2. WCAG 2.1 AA Compliance by Default**
Radix UI primitives are fully accessible out of the box. This is non-negotiable for DebtFree and eliminates the need for extensive accessibility testing and remediation. Components support keyboard navigation, screen readers, and proper ARIA attributes automatically.

**3. Mobile-First Components**
All components are designed with touch interactions in mind. 44px minimum tap targets, responsive breakpoints, and mobile-optimized interactions align perfectly with DebtFree's mobile-first requirement.

**4. Brand Flexibility**
Unlike Material UI or Ant Design, shadcn/ui doesn't impose a rigid visual identity. Full customization of colors, typography, spacing, and border radius allows DebtFree to establish unique brand identity while leveraging proven component architecture.

**5. Performance**
Lightweight bundle size with tree-shaking support. Only used components are included in production build, supporting the <2 second dashboard load requirement.

**6. Strong Community & Documentation**
Active community, excellent documentation, and widespread adoption in Next.js ecosystem. Easy to find solutions, examples, and help when challenges arise.

**7. Next.js Integration**
Built specifically for modern React/Next.js applications, with Server Components support and App Router compatibility.

**Alternatives Considered:**
- **Tailwind UI:** Lighter weight but less component variety out of box
- **MUI:** Strong component library but rigid Material Design look
- **Custom Design System:** Too slow for 3-4 month timeline, reinventing proven patterns

**Not Chosen:**
- **Custom Design System:** Would require 6-9 months minimum for equivalent component library, exceeds timeline and budget

### Implementation Approach

**Installation & Setup:**
```bash
npx shadcn-ui@latest init
# Select Next.js, TypeScript, Tailwind CSS
# Choose default configuration for initial setup
```

**Component Architecture:**
- Copy components directly into project (not npm package) for full customization
- Store in `components/ui/` directory
- Use TypeScript for type safety
- Leverage Server Components where possible (Next.js 14+)

**Core Components to Use:**
- **Navigation:** Bottom Navigation (mobile), Breadcrumb, Tabs
- **Forms:** Input, Select, Button, Checkbox, Radio Group
- **Feedback:** Toast (for notifications), Alert, Dialog (modals)
- **Layout:** Card, Sheet (bottom sheet for mobile), Separator
- **Data Display:** Table, Badge (for status indicators), Progress Bar (utilization)
- **Charts:** Integrate with Recharts (not shadcn but compatible with Tailwind)

**Custom Components to Build:**
- **Dashboard Widgets:** AI Insight Card, Utilization Bar Card, Upcoming Payments Card
- **Payment/Purchase Forms:** Specialized input components for debt tracking
- **Bank-Branded Card Components:** Color-coded cards by bank (BDO red, BPI blue, etc.)
- **Sync Status Indicators:** Green checkmark for calendar/Gemini status

### Customization Strategy

**Design Tokens (Tailwind Configuration):**

**Color Palette:**
```javascript
// Primary brand colors (calm, trustworthy - supports Relief emotional goal)
colors: {
  primary: {
    DEFAULT: '#1E40AF', // Calm blue for primary actions
    foreground: '#FFFFFF',
  },
  secondary: {
    DEFAULT: '#64748B', // Neutral gray for secondary actions
    foreground: '#FFFFFF',
  },
  // Bank-specific colors for card recognition
  bdo: { DEFAULT: '#004596' },      // BDO blue
  bpi: { DEFAULT: '#D32F2F' },      // BPI red
  metrobank: { DEFAULT: '#007833' },  // Metrobank green
  securityBank: { DEFAULT: '#FFD700' }, // Security Bank gold
}
```

**Utilization Colors (Green/Yellow/Red):**
```javascript
colors: {
  success: { DEFAULT: '#10B981' },  // Green: < 50% utilization
  warning: { DEFAULT: '#F59E0B' },  // Yellow: 50-70% utilization
  destructive: { DEFAULT: '#EF4444' }, // Red: > 70% utilization
}
```

**Typography:**
```javascript
// System fonts for performance, Inter for headings if needed
fontFamily: {
  sans: ['Inter', 'system-ui', 'sans-serif'],
  mono: ['Fira Code', 'monospace'], // For numbers/currency
}
fontSize: {
  // Large, touch-friendly numbers for mobile (BPI/BDO pattern)
  currency: ['2.5rem', { lineHeight: '1', fontWeight: '600' }],
}
```

**Spacing Scale:**
```javascript
// Consistent spacing scale (4px, 8px, 16px, 24px, 32px)
spacing: {
  '18': '4.5rem', // For card padding and section spacing
}
```

**Border Radius:**
```javascript
borderRadius: {
  lg: '0.5rem',  // 8px - Modern, friendly but not too rounded
  md: '0.375rem', // 6px - For inputs and smaller elements
}
```

**Component Customization Guidelines:**

1. **Dashboard Cards:**
   - Use `Card` component with custom padding
   - Add bank color accents via border-left
   - Include utilization progress bar inline

2. **Mobile Bottom Navigation:**
   - 4 tabs: Dashboard, Cards, Payments, Purchases
   - Active state with brand color (primary)
   - Icons: Home, CreditCard, ArrowDownCircle, ShoppingCart

3. **Forms (Purchase/Payment Logging):**
   - Smart defaults: Date pre-filled to today
   - Last-used category pre-selected
   - Large touch targets (44px minimum)
   - Clear validation feedback inline

4. **AI Insight Card:**
   - Prominent placement at top of dashboard
   - Gradient background or accent color to draw attention
   - "Pay BDO ₱12,000 to save ₱1,230" format
   - Action button: "Log This Payment"

5. **Error States:**
   - Toast notifications for errors
   - "Connecting..." spinner with estimated time
   - Retry buttons for failed operations
   - Non-intrusive, specific error messages

6. **Sync Status Indicators:**
   - Green checkmark for successful sync
   - Yellow warning for delayed sync
   - Red dot for failed sync
   - "Last updated: 2 hours ago" timestamp

**Responsive Breakpoints:**
```javascript
screens: {
  'sm': '640px',   // Large phones
  'md': '768px',   // Tablets
  'lg': '1024px',  // Desktop
}
```

**Mobile-First Strategy:**
- Default styles for mobile (375px - 767px)
- Tablet enhancements at `md` breakpoint
- Desktop layouts at `lg` breakpoint
- Bottom nav on mobile, top nav on desktop

## Core User Experience

### Defining Experience

**"Check Dashboard, See AI Strategy" - 5-10 Second Glance**

The defining interaction that, if nailed, makes everything else follow. Users open the app, see an actionable AI recommendation at the top of the dashboard, and get what they came for in 5-10 seconds.

**Why This Defines DebtFree:**

- **Habit Loop:** Users open app 3-4x/week, see actionable recommendation, close app. This core loop drives all retention and engagement. Everything else (onboarding, adding cards, logging payments) supports this loop.

- **Instant Value:** No taps beyond opening app. AI insight is already visible at top, above the fold. No navigation, no searching, no waiting.

- **Emotional Payoff:** Relief (seeing complete debt picture) + Confidence (knowing exactly what to pay next) in one glance. Users think: "I've got this."

**What Users Tell Friends:**

"I use this app called DebtFree. You open it, it shows you exactly which card to pay first and how much you'll save in interest. Takes 5 seconds. That's it."

**If We Nail This:**
- Users keep coming back (habit loop formed)
- Everything else supports this core value
- Product succeeds

**If We Fail This:**
- Users wonder "what's the point?"
- Retention drops to zero
- Product fails

### User Mental Model

**Current Approach:**
Users currently solve this problem through:
- Checking 3-6 bank apps individually (siloed views, no complete picture)
- Using spreadsheets (manual calculations, no AI strategy)
- Relying on memory or scattered notes for due dates
- Guessing which card to pay first (no optimization guidance)

**What They Love About Current Solutions:**
- **Bank apps:** Instant balance check, recent transactions visible
- **Spreadsheets:** Complete control over data, can track anything custom

**What They Hate About Current Solutions:**
- **Bank apps:** Siloed view (only one bank at a time), no cross-bank picture, no strategy guidance
- **Spreadsheets:** Manual effort to maintain, no automatic calculations, no AI recommendations

**Mental Model:**
Users expect to "check my debt status" and "see what I owe." They bring the mental model of dashboard viewing from bank apps. However, they **don't expect** AI to tell them "Pay BDO first to save ₱1,230" - that's a novel, delightful surprise that exceeds expectations.

**Confusion Points to Avoid:**
- Don't require taps to see the AI insight (must be immediately visible)
- Don't hide actionable recommendation behind navigation
- Don't require manual calculations or refresh (expect automatic)
- Don't show vague recommendations ("pay off debt") without specificity

### Success Criteria

**"This Just Works" Criteria:**
- Open app → AI insight is immediately visible (no taps, no waiting)
- Specific, actionable recommendation ("Pay BDO ₱12,000 to save ₱1,230")
- Complete debt picture visible at a glance (total debt, utilization, upcoming payments)

**Smart/Accomplished Feelings:**
- User knows exactly what to do next (no decision fatigue)
- Recommendation is mathematically sound (builds trust)
- Action feels impactful ("I'll save ₱1,230 in interest by following this")

**Feedback Indicators:**
- AI insight appears instantly above fold (< 5 seconds)
- Color-coded utilization bars (green/yellow/red) provide visual confirmation
- "Last updated" timestamp shows freshness
- Progress visible (utilization trend, cumulative savings)

**Speed Requirements:**
- Dashboard loads in < 2 seconds on 4G connection
- AI insight visible in < 5 seconds of opening app
- Total experience: 5-10 seconds from app open to value received

**Automatic Behaviors:**
- Interest calculations happen invisibly
- Calendar syncs automatically once set up
- Data aggregates across cards without manual intervention
- No "refresh" button needed

**Success Indicators:**
- User thinks: "I know exactly what to do"
- User feels: "This saves me money"
- User says: "This just works"
- User returns: 3-4 times per week (habit loop formed)

### Novel UX Patterns

**Established Patterns Used:**
- Dashboard layout (familiar from bank apps, spreadsheets)
- Card-based information display (proven pattern for scannable content)
- Color-coded indicators (conditional formatting from spreadsheets)
- Bottom navigation (mobile pattern from BPI/BDO, Telegram)

**Novel Element:**
- **AI-Powered Specific Recommendations:** Instead of showing data and letting users decide, the dashboard provides a specific action: "Pay BDO ₱12,000 to save ₱1,230." This is novel in the debt tracking space.

**Why This Works Without User Education:**
- The recommendation is so specific and actionable that it requires zero explanation
- Familiar dashboard frame (established pattern) + novel AI insight (delightful surprise)
- "Pay [card] [amount] to save [money]" format is immediately understandable
- Builds on mental model users already have (checking debt status)

**No Novel Interaction Patterns Required:**
- No new gestures or input methods
- No complex learning curve
- Familiar patterns make novel AI feel intuitive

### Experience Mechanics

**1. Initiation:**

**How Does User Start This Action?**
- User opens the app (habit loop, no trigger needed)
- On mobile: Tap app icon
- On desktop: Navigate to URL or bookmark

**What Triggers or Invites Them to Begin?**
- Habit loop: "I wonder how my debt is doing today?"
- Curiosity: "Did I save more interest?"
- Calendar reminder: Opens app to see full dashboard context

**2. Interaction:**

**What Does User Actually Do?**
- **Primary path (mobile):** Open app → AI insight is visible above fold → read recommendation → close app (5-10 seconds)
- **Secondary path (desktop):** Open app → AI insight visible → scroll to see detailed breakdown → log payment (15-30 minutes)

**What Controls or Inputs Do They Use?**
- Primary path: Zero controls (just view)
- Secondary path: Tap "Log This Payment" button, enter amount, confirm

**How Does System Respond?**
- AI insight loads immediately (< 5 seconds)
- Dashboard refreshes automatically with latest data
- Color-coded indicators provide instant visual feedback

**3. Feedback:**

**What Tells Users They're Succeeding?**
- AI insight appears with specific action ("Pay BDO ₱12,000 to save ₱1,230")
- Utilization bars show current status (green/yellow/red)
- Upcoming payments section shows due dates
- Total debt visible at glance

**How Do They Know When It's Working?**
- Dashboard loads without errors
- AI insight is fresh ("Last updated: 2 hours ago")
- Numbers are accurate (match their recent payments/purchases)

**What Happens If They Make a Mistake?**
- Primary path: No mistakes possible (view-only)
- Secondary path: Payment logging validates inputs (amount can't exceed balance, dates can't be in future)
- Clear error messages guide correction

**4. Completion:**

**How Do Users Know They're Done?**
- Primary path: User got what they came for (actionable recommendation). App closes or stays minimized.
- Secondary path: Payment logged successfully, toast notification confirms, balance drops on screen

**What's the Successful Outcome?**
- Primary path: User thinks: "I know what to pay next. I'll save ₱1,230. Done."
- Secondary path: User thinks: "Payment logged. Balance updated. I made progress."

**What's Next?**
- Primary path: Return to day, feeling in control. Come back tomorrow or in a few days.
- Secondary path: Check progress, view charts, explore analytics. Return later when ready.

## Visual Design Foundation

### Color System

**Theme: Calm Blue (Primary Selection)**

Rationale: Matches "Relief + Confidence" emotional goals better than "Growth/Progress." Calm blue is trustworthy for financial products, supports "clean white space, minimal color" principle, works well with bank colors (won't clash), and is established as primary default in design tokens from Step 5.

**Color Palette:**

```javascript
// Primary brand colors (calm, trustworthy - supports Relief + Confidence)
colors: {
  // Primary actions, brand identity
  primary: {
    DEFAULT: '#1E40AF', // Deep blue - trustworthy, professional
    foreground: '#FFFFFF',
  },
  secondary: {
    DEFAULT: '#3B82F6', // Lighter blue - secondary actions
    foreground: '#FFFFFF',
  },

  // Semantic colors for status and feedback
  success: {
    DEFAULT: '#10B981', // Green - < 50% utilization, successful operations
    foreground: '#FFFFFF',
  },
  warning: {
    DEFAULT: '#F59E0B', // Yellow/amber - 50-70% utilization, caution
    foreground: '#FFFFFF',
  },
  destructive: {
    DEFAULT: '#EF4444', // Red - > 70% utilization, errors, critical alerts
    foreground: '#FFFFFF',
  },
  neutral: {
    DEFAULT: '#64748B', // Gray - secondary text, inactive states
    foreground: '#FFFFFF',
  },

  // Bank-specific colors for card recognition (from Step 5)
  bdo: { DEFAULT: '#004596' },      // BDO blue
  bpi: { DEFAULT: '#D32F2F' },      // BPI red
  metrobank: { DEFAULT: '#007833' },  // Metrobank green
  securityBank: { DEFAULT: '#FFD700' }, // Security Bank gold
}
```

**Utilization Color Coding (Green/Yellow/Red):**

- **Green (< 50%):** `#10B981` - Healthy utilization, no concern
- **Yellow (50-70%):** `#F59E0B` - Moderate utilization, monitor closely
- **Red (> 70%):** `#EF4444` - High utilization, take action

**Accessibility Compliance:**

- All text on primary/secondary backgrounds meets WCAG 2.1 AA (contrast ratio > 4.5:1)
- Success/warning/destructive colors tested for contrast against white text
- Bank colors used as accents (badges, borders) where contrast is not critical for readability

**Color Usage Guidelines:**

1. **Primary (#1E40AF):** AI insight card, primary action buttons, active navigation states
2. **Secondary (#3B82F6):** Secondary buttons, card accents, hover states
3. **Success (#10B981):** Successful operations, healthy utilization, sync status
4. **Warning (#F59E0B):** Moderate utilization, caution alerts, delayed sync
5. **Destructive (#EF4444):** High utilization alerts, error states, delete actions
6. **Neutral (#64748B):** Secondary text, inactive states, borders, backgrounds
7. **Bank colors:** Card recognition badges, border accents, progress indicators

### Typography System

**Typefaces:**

```javascript
fontFamily: {
  sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
  mono: ['Fira Code', 'Courier New', 'monospace'], // For numbers/currency
}
```

**Rationale:**
- **Inter:** Modern, readable, performance-optimized, excellent legibility at all sizes. Professional but approachable tone.
- **Fira Code:** Monospace font with clear digits, optimized for numbers/currency display. Prevents digit confusion (1 vs l, 0 vs O).

**Type Scale:**

```javascript
fontSize: {
  xs: ['0.75rem', { lineHeight: '1.4' }],    // 12px - Captions, timestamps
  sm: ['0.875rem', { lineHeight: '1.4' }],   // 14px - Secondary text
  base: ['1rem', { lineHeight: '1.5' }],       // 16px - Body text (WCAG base)
  lg: ['1.125rem', { lineHeight: '1.5' }],     // 18px - Emphasized text
  xl: ['1.25rem', { lineHeight: '1.5' }],      // 20px - Small headings
  '2xl': ['1.5rem', { lineHeight: '1.3' }],     // 24px - Section headings
  '3xl': ['1.875rem', { lineHeight: '1.3' }],   // 30px - Page headings
  '4xl': ['2.25rem', { lineHeight: '1.2' }],      // 36px - Dashboard numbers
  '5xl': ['3rem', { lineHeight: '1.2' }],         // 48px - Hero numbers

  // Currency/numbers (Fira Code, larger for mobile touch targets)
  currency: ['2.5rem', { lineHeight: '1', fontWeight: '600' }], // 40px - Debt amounts, balances
}
```

**Typography Hierarchy:**

1. **AI Insight Text (Most Prominent):**
   - Size: `2xl` (1.5rem / 24px)
   - Weight: 600 (semibold)
   - Color: White text on blue gradient background
   - Example: "Pay BDO ₱12,000 to save ₱1,230"

2. **Dashboard Numbers (Currency):**
   - Size: `currency` (2.5rem / 40px)
   - Font: Fira Code (monospace)
   - Weight: 600 (semibold)
   - Color: Primary blue or neutral depending on context
   - Example: ₱45,000

3. **Card/Section Headings:**
   - Size: `lg` (1.125rem / 18px)
   - Weight: 600 (semibold)
   - Color: Neutral gray (#64748B)

4. **Body Text:**
   - Size: `base` (1rem / 16px)
   - Weight: 400 (regular)
   - Color: Neutral gray (#64748B)

5. **Secondary Text (Timestamps, labels):**
   - Size: `sm` (0.875rem / 14px)
   - Weight: 400 (regular)
   - Color: Lighter neutral gray

6. **Captions (Bank badges, status):**
   - Size: `xs` (0.75rem / 12px)
   - Weight: 600 (semibold)
   - Color: White on bank color backgrounds

**Font Pairing Rationale:**
- Inter for headings and body text (readability, professional tone)
- Fira Code for numbers and currency (clear digits, prevents confusion)
- Consistent 16px base size (WCAG requirement)
- Line heights 1.3-1.5 (readability for headings, body text)

### Spacing & Layout Foundation

**Spacing Scale:**

```javascript
spacing: {
  '0': '0',
  '1': '0.25rem',  // 4px  - Tight spacing
  '2': '0.5rem',   // 8px  - Element internal padding
  '3': '0.75rem',  // 12px - Small gaps
  '4': '1rem',      // 16px - Standard spacing
  '5': '1.25rem',  // 20px - Card padding
  '6': '1.5rem',   // 24px - Section spacing
  '7': '1.75rem',  // 28px - Medium gaps
  '8': '2rem',      // 32px - Large gaps
  '9': '2.25rem',  // 36px - Extra large gaps
  '10': '2.5rem',   // 40px - Section separation
  '12': '3rem',     // 48px - Page sections
  '16': '4rem',      // 64px - Major sections
  '18': '4.5rem',   // 72px - Hero sections (from Step 5)
}
```

**Layout Principles:**

1. **Airy and Spacious:**
   - Supports Relief emotional goal (not cluttered)
   - 24px (space-6) as standard section spacing
   - 16px (space-4) minimum between related elements
   - Generous padding (20px/24px) on cards

2. **Mobile-First Grid:**
   - Single column on mobile (375px - 767px)
   - Two column grid on tablet (768px - 1023px)
   - Three column grid on desktop (1024px+)

3. **Component Spacing:**
   - Card internal padding: 20px (space-5)
   - Button padding: 10px 20px (vertical, horizontal)
   - Form input padding: 12px (space-3)
   - Input label to input: 8px (space-2)

4. **Touch Target Spacing:**
   - Minimum 44px height for all interactive elements (WCAG 2.1 AA)
   - 12px minimum padding around touch targets
   - No overlapping interactive elements on mobile

5. **Section Hierarchy:**
   - AI insight card: Top of dashboard, 48px margin below
   - Utilization summary: 24px margin below AI insight
   - Credit card list: 16px spacing between cards
   - Upcoming payments: 32px section separator

**Border Radius:**

```javascript
borderRadius: {
  none: '0',
  sm: '0.25rem',   // 4px  - Badges, tags
  md: '0.375rem',  // 6px  - Inputs, small elements
  DEFAULT: '0.5rem', // 8px  - Cards, buttons (modern, friendly)
  lg: '0.75rem',    // 12px - Large cards
  xl: '1rem',        // 16px - Hero elements
}
```

**Layout Strategy:**

**Mobile (375px - 767px):**
- Single column, stacked cards
- Bottom navigation (4 tabs: Dashboard, Cards, Payments, Purchases)
- AI insight card at top (full width)
- Utilization summary below AI insight (full width)
- Credit card list stacked vertically
- 44px minimum touch targets
- 16px vertical rhythm between sections

**Tablet (768px - 1023px):**
- Two column grid for dashboard widgets
- Bottom navigation or side navigation
- AI insight card spans full width
- Utilization and upcoming payments side by side
- Credit card list 2 columns

**Desktop (1024px+):**
- Three column grid for dashboard widgets
- Top navigation (logo, nav items, user menu)
- AI insight card prominent at left
- Utilization summary center, upcoming payments right
- Credit card list 3 columns
- Charts and analytics available (explore section)

**Component Spacing Relationships:**
- Card to card: 16px (space-4)
- Section to section: 24px (space-6)
- Page header to content: 32px (space-8)
- Mobile bottom padding: 64px (space-16) to account for nav
- Desktop max-width: 1200px centered

### Accessibility Considerations

**WCAG 2.1 AA Compliance (Non-Negotiable):**

1. **Color Contrast:**
   - All text on backgrounds meets minimum 4.5:1 contrast ratio
   - Large text (18px+) meets minimum 3:1 contrast ratio
   - Tested using WebAIM Contrast Checker

2. **Font Sizes:**
   - Base font size: 16px (scalable via rem/em)
   - Scalable up to 200% without horizontal scroll
   - No fixed pixel sizes for body text

3. **Touch Targets:**
   - Minimum 44px x 44px for all interactive elements
   - 12px minimum spacing between touch targets
   - No buttons smaller than 44px on mobile

4. **Keyboard Navigation:**
   - All interactive elements keyboard accessible
   - Logical tab order (AI insight → cards → navigation)
   - Focus indicators clearly visible (2px outline, primary color)
   - No keyboard traps

5. **Screen Reader Support:**
   - Semantic HTML (nav, main, article, section)
   - ARIA labels where semantic HTML insufficient
   - Alt text for all images
   - Live regions for dynamic content (toasts, loading states)

6. **Focus Management:**
   - Focus moves into modals when opened
   - Focus returns to trigger when modals closed
   - Skip to main content link on navigation focus
   - Visible focus states at all times

7. **Visual Hierarchy:**
   - Heading hierarchy (h1, h2, h3, h4) for structure
   - Color not sole indicator of meaning (text/icons accompany all color usage)
   - Error states use color + text + icon

8. **Reduced Motion:**
   - Respect `prefers-reduced-motion` media query
   - No auto-playing animations
   - Smooth transitions (300ms max) for all animations

9. **Error Handling:**
   - Inline error messages (aria-describedby)
   - Clear, specific error text (not just "error")
   - Error states clearly marked (red + text + icon)

10. **Form Accessibility:**
    - Labels for all form fields (visible, not placeholder only)
    - Required fields clearly indicated
    - Validation feedback immediate and clear
    - Form submission confirmation (success/error)

**Mobile Accessibility Specifics:**

- 44px minimum tap targets (motor impairments)
- Large, readable fonts (16px base)
- Sufficient spacing between interactive elements
- No gestures required for core interactions
- Orientation: Works in portrait and landscape

## Design Direction Decision

### Design Directions Explored

**8 Design Directions Generated:**

1. **Minimal Focus** - AI insight dominates with maximum white space. Clean, focused, supports Relief emotional goal through simplicity. Primary action unmissable.

2. **Balanced Dashboard** - AI insight + summary + equal widget space. Balanced information hierarchy, good for dashboard deep-dives. All key metrics visible at glance.

3. **Card-Centric** - Credit cards prominent, AI insight as widget. Emphasizes debt users are managing. Good for users with 3-6 cards.

4. **Data-Dense** - More information visible, analytics preview. Good for desktop deep-dives and power users. May overwhelm on first visit.

5. **Action-First** - Strong CTAs, AI insight as action card. Focuses on getting users to act (log payments). Good for driving engagement.

6. **Progress-Focused** - Emphasis on trends and progress visualization. Motivation through visible improvement. Good for long-term users tracking debt reduction.

7. **Mobile-Optimized** - Stacked, touch-optimized. Large touch targets, minimal scrolling. Perfect for Filipino market mobile-first behavior.

8. **Desktop-Focused** - Grid-based, multi-column layout. Dashboard widgets organized in columns. Optimized for 15-30 minute deep-dive sessions.

### Chosen Direction

**Hybrid Approach: Minimal Focus + Mobile-Optimized**

### Design Rationale

**Why This Hybrid Wins:**

1. **Minimal Focus Matches "Relief" Emotional Goal**
   - Clean white space, no clutter
   - AI insight is the hero (unmissable, prominent)
   - Supports Relief through simplicity (not overwhelming)
   - Directly aligns with "5-second value" principle

2. **Mobile-Optimized Critical for Filipino Market**
   - Filipino users primarily mobile (375px-767px screens)
   - Stacked layout = natural mobile pattern
   - Large touch targets (44px minimum)
   - Minimal scrolling required for core value

3. **Information Hierarchy Matches Priorities**
   - AI insight card at top (primary value - "what to pay next")
   - Utilization summary below AI insight (quick status check)
   - Upcoming payments scrollable list (what's due soon)
   - Credit cards stacked below (expandable for details)
   - "Explore" section hidden until scroll (progressive revelation)

4. **Progressive Revelation Strategy**
   - Core value (AI insight) visible above fold
   - Secondary content (utilization, payments) visible with minimal scroll
   - Tertiary content (charts, analytics) in "Explore" section
   - Complexity reveals gradually as users engage more
   - Prevents overwhelm on first visit

5. **Desktop Enhancement Preserves Mobile Logic**
   - Grid layout (3 columns) for widgets
   - Charts visible at glance (not hidden like mobile)
   - Analytics dashboard accessible from top navigation
   - Mobile-first design scales up gracefully

### Implementation Approach

**Mobile Layout (375px - 767px):**

```
┌─────────────────────────────────────┐
│ Header: DebtFree Logo              │
├─────────────────────────────────────┤
│ [AI INSIGHT CARD - Full Width]    │
│ "Pay BDO ₱12,000 to save         │
│  ₱1,230 in interest"              │
│ [Log This Payment]                  │
├─────────────────────────────────────┤
│ [UTILIZATION SUMMARY]               │
│ Total: 67% | BDO: 51% | BPI: 73% │
├─────────────────────────────────────┤
│ UPCOMING PAYMENTS                   │
│ • Jan 10 - BDO - ₱8,750         │
│ • Jan 15 - BPI - ₱6,200          │
│ • Jan 20 - MB - ₱4,500          │
├─────────────────────────────────────┤
│ CREDIT CARDS                        │
│ [BDO Gold] ₱23,000               │
│ [BPI Platinum] ₱22,000             │
│ [Metrobank MC] ₱34,000            │
│ [Security Bank] ₱33,000            │
├─────────────────────────────────────┤
│ [EXPLORE SECTION - Hidden below]    │
│ Charts • Analytics • History          │
└─────────────────────────────────────┘
[Bottom Nav: Home | Cards | Payments | Purchases]
```

**Desktop Layout (1024px+):**

```
┌───────────────────────────────────────────────────────────────────┐
│ [Logo] [Dashboard] [Cards] [Payments] [Analytics] [User]  │
├───────────────────────┬─────────────────────┬──────────────────┤
│ [AI INSIGHT CARD] │ [STATS GRID]      │ [UPCOMING]      │
│ "Pay BDO ₱12,000"  │ Total Debt: ₱112K  │ Jan 10: BDO     │
│ to save ₱1,230"      │ Utilization: 67%      │ Jan 15: BPI     │
│ [Log Payment]       │ Interest: ₱8,500/mo   │ Jan 20: MB      │
├───────────────────────┼─────────────────────┼──────────────────┤
│ [DEBT TREND CHART] │ [UTILIZATION BARS]  │ [CARDS LIST]    │
│ 📈 6-month trend   │ BDO: 51% [BAR]    │ BDO Gold: ₱23K │
│                    │ BPI: 73% [BAR]    │ BPI Plat: ₱22K │
│                    │ MB: 52% [BAR]      │ MB MC: ₱34K    │
└───────────────────────┴─────────────────────┴──────────────────┘
```

**Component Spacing (Mobile):**

- Header: 48px height
- AI Insight Card: 16px padding, 24px margin below
- Utilization Summary: 16px padding, 16px margin below
- Upcoming Payments: 16px padding, 24px margin below
- Credit Cards: 12px padding, 8px between cards
- Explore Section: 16px padding, 64px bottom padding (for nav)

**Component Spacing (Desktop):**

- Header: 60px height
- Grid Gap: 24px between columns
- Card Padding: 20px
- Section Margins: 32px vertical

**Progressive Revelation Strategy:**

**Above Fold (Immediate Value):**
- AI Insight Card - Primary action ("what to pay next")
- Utilization Summary - Quick status check
- Total Debt + Utilization - At a glance

**Below Fold (Secondary Value):**
- Upcoming Payments List - Scrollable
- Credit Cards - Stacked, expandable for details

**"Explore" Section (Tertiary Value):**
- Charts (debt trend, utilization)
- Analytics dashboard
- Payment history
- Purchase history
- Only visible on scroll (desktop) or tap "Explore" (mobile)

**Navigation Strategy:**

**Mobile:**
- Bottom navigation bar (4 tabs: Home, Cards, Payments, Purchases)
- Active tab highlighted (primary blue #1E40AF)
- Home tab shows dashboard layout above
- Other tabs replace dashboard content

**Desktop:**
- Top navigation bar
- Logo on left
- Nav items: Dashboard, Cards, Payments, Purchases, Analytics
- User menu on right
- Dashboard = home view, other views accessible via navigation

**Key Design Decisions:**

1. **AI Insight Always Hero**
   - Full width on mobile
   - Prominent placement on desktop (left column)
   - Gradient background (primary to secondary blue)
   - Never hidden or collapsed

2. **Utilization Visual First**
   - Color-coded bars (green/yellow/red) visible immediately
   - Total utilization + per-card breakdown
   - Supports "Progress as Motivation" principle

3. **Upcoming Payments Scannable**
   - Date + card + amount format
   - Chronological list (nearest due first)
   - 7/14/30 day filters via tap

4. **Credit Cards Expandable**
   - Default: Card name + balance (collapsed)
   - Tap/expand: Shows limit, utilization, next payment
   - Bank color badges for quick recognition

5. **Progressive Revelation via "Explore"**
   - Charts hidden from initial view (reduces complexity)
   - "Explore" CTA visible above charts (or scroll reveals)
   - Desktop: Charts visible in grid (more screen space)
   - Mobile: "Explore" section below main content

6. **White Space for Relief**
   - Generous padding (16-20px) on cards
   - 24-32px margins between sections
   - No clutter or overwhelming density
   - Supports Relief emotional goal

**Responsive Breakpoints:**

- **Mobile (375px - 767px):** Stacked, single column, bottom nav
- **Tablet (768px - 1023px):** Two column grid, side or bottom nav
- **Desktop (1024px+):** Three column grid, top nav, charts visible

**Accessibility in This Direction:**

- Logical tab order (AI insight → utilization → payments → cards)
- Skip to main content link (escapes nav)
- Focus indicators visible (2px outline, primary color)
- Screen reader: Semantic headings (h1 AI, h2 sections)
- Touch targets: 44px minimum (cards, buttons)
- Color contrast: All text meets 4.5:1 ratio

## User Journey Flows

### Dashboard Quick-Check Journey

**Journey Description:**
The core habit loop - users open app 3-4 times per week, see actionable AI insight in 5-10 seconds, and close. This is THE interaction that determines product success or failure. If dashboard loads quickly with unmissable AI insight, habit loop forms. If not, retention drops to zero.

**Primary Path (Mobile):**
```
User opens app
↓
App loads (< 2 seconds)
↓
AI Insight Card appears (< 5 seconds)
"Pay BDO ₱12,000 to save ₱1,230 in interest"
↓
Green checkmark appears (bottom-right)
↓
User glances at utilization (67% - green bar)
↓
User glances at upcoming payments (Jan 10 - BDO)
↓
[Success: User received value]
↓
User closes app (5-10 seconds total)
```

**Secondary Path (Desktop Deep-Dive):**
```
User opens app or navigates to dashboard
↓
Dashboard loads (< 2 seconds)
↓
AI Insight Card appears (subtle fade-in animation)
"Pay BDO ₱12,000 to save ₱1,230"
↓
Green checkmark appears
↓
[Success: Value received]
↓
User scrolls to see utilization details
↓
User taps "Explore" section
↓
Charts and analytics visible
↓
User reviews debt trend (6-month chart)
↓
User logs payment (optional action)
↓
[Success: Deep-dive completed]
↓
User returns to work (15-30 minutes total)
```

**Mermaid Flow Diagram:**

```mermaid
graph TD
    A[User Opens App] --> B{App Loads?}
    B -->|< 2 sec| C[AI Insight Appears]
    B -->|> 2 sec| D[Loading Skeleton]
    D --> C
    C --> E{Device Type?}
    E -->|Mobile| F[Primary Path]
    E -->|Desktop| G[Secondary Path]

    F --> H[Green Checkmark Appears]
    H --> I[Glance at Utilization]
    I --> J[Glance at Upcoming Payments]
    J --> K[Success: Value Received 5-10s]
    K --> L[User Closes App]

    G --> M[Subtle Fade-in Animation]
    M --> N[Green Checkmark Appears]
    N --> O[User Scrolls to Details]
    O --> P[Tap 'Explore' Section]
    P --> Q[View Charts/Analytics]
    Q --> R{Take Action?}
    R -->|Yes| S[Log Payment]
    R -->|No| T[Success: Value Received]
    S --> T
    T --> U[Return to Work 15-30m]

    style A fill:#1E40AF
    style K fill:#10B981
    style L fill:#10B981
    style T fill:#10B981
    style U fill:#10B981
```

**Error Recovery Paths:**

**Scenario 1: Slow Dashboard Load (> 5 seconds)**
```
User opens app
↓
"Loading dashboard..." message appears
↓
Estimated time shown: "This should take 3-5 seconds"
↓
Dashboard loads
↓
[Success: Recovery, expectation managed]
```

**Scenario 2: AI Insight Unavailable (Gemini API Down/Rate Limited)**
```
User opens app
↓
Dashboard loads without AI insight
↓
Toast notification: "AI insights temporarily unavailable"
↓
Cached insights displayed with timestamp
↓
"Last updated: 2 hours ago"
↓
Text: "Pay BDO ₱12,000 to save ₱1,230"
↓
[Success: Graceful degradation, value still delivered]
```

**Scenario 3: Gemini Rate Limit Hit**
```
User opens app
↓
Dashboard loads
↓
AI insight card shows rate limit message
↓
"You've reached daily insight limit. Come back tomorrow"
↓
Cached insights displayed below
↓
[Success: Transparent, not generic error]
```

**Scenario 4: Network Timeout**
```
User opens app
↓
"Connecting..." spinner with estimated time
↓
Timeout after 10 seconds
↓
Toast notification: "Network issue detected"
↓
"Check your connection and retry"
↓
Retry button appears in toast
↓
User taps retry OR app auto-retries
↓
[Success: Clear guidance, recovery path]
```

**Scenario 5: Calendar Sync Unavailable**
```
User opens app
↓
Dashboard loads
↓
Toast notification: "Calendar sync unavailable"
↓
"We're retrying automatically"
↓
Sync status indicator shows yellow warning
↓
3 hours later: "Sync restored" toast appears
↓
[Success: Trust maintained, not "this app is broken"]
```

**Success Indicators:**

**Mobile Success Indicators:**
- AI insight card appears with **green checkmark** in bottom-right corner
- Utilization bars render with color coding (green/yellow/red)
- "Last updated" timestamp shows freshness
- No loading spinners (value delivered)

**Desktop Success Indicators:**
- AI insight card appears with **subtle fade-in animation** (300ms)
- Green checkmark fades in (200ms delay, 200ms duration)
- Hover states on interactive elements (button lift, shadow increase)
- Skeleton screens replaced with actual content smoothly

**Flow Optimization Principles:**

**1. Minimize Steps to Value**
- Primary path: Open app → value received (1 interaction, 5-10 seconds)
- No taps beyond opening app required
- AI insight visible above fold (no scroll needed)

**2. Reduce Cognitive Load**
- Single clear action: "Pay BDO ₱12,000"
- No decision fatigue: Users don't need to choose what to do
- Color-coded indicators (green/yellow/red) provide instant understanding

**3. Clear Feedback and Progress**
- Green checkmark = "dashboard loaded successfully"
- "Last updated: 2 hours ago" = "data is fresh"
- Color-coded utilization = "health status at a glance"
- No ambiguous states

**4. Handle Edge Cases Gracefully**
- Rate limit: Specific message ("Come back tomorrow"), not generic "error"
- Network issues: Retry button + guidance ("check connection")
- Integration down: Cached insights as fallback
- "We're retrying automatically" = reassurance, not frustration

**5. Create Moments of Accomplishment**
- AI insight = "I know what to do next"
- Utilization visible = "I'm making progress"
- Savings shown = "I'm saving money"
- Each check-in reinforces habit loop
