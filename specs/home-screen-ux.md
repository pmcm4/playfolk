# Playfolk — Home Screen UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** All previous specs  
**Navigation Position:** Primary landing tab (leftmost in bottom nav)

---

## 1. Overview

### 1.1 Purpose
Specifies the **Home screen** — the default landing tab and activity hub. It surfaces timely, actionable updates: new connections, messages, connection activity, and quick actions to drive engagement.

### 1.2 Role in Navigation
```
[Home ●] [Discover] [Connections] [Messages] [Profile]
```
- **Home** = "What's happening now" (activity feed + quick actions)
- **Discover** = "Find new people" (recommendations + search)
- **Connections** = "Your network" (requests, friends, management)
- **Messages** = "Conversations" (active threads)
- **Profile** = "Your identity" (settings, preferences, game profiles)

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Community-first | Warm, personal feed; not algorithmic "content" |
| Progressive onboarding | Show onboarding progress card until complete |
| Mutual connections | Connection activity = mutual actions only |
| Focus on core loop | Quick actions: Discover, Message, Schedule Pick |

---

## 2. Screen Layout (Mobile)

```
┌────────────────────────────────────────┐
│  PLAYFOLK                        🔔  3 │  ← Top bar with notification bell
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👋 Welcome back, Alex!        │   │  ← Personalized greeting
│  │  Ready to find your people?    │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  QUICK ACTIONS                 │   │
│  │  ┌─────────┐ ┌─────────┐ ┌────┐ │   │
│  │  │ 🔍     │ │ 💬      │ │ 📅 │ │   │
│  │  │Discover│ │Messages │ │Pick│ │   │
│  │  └─────────┘ └─────────┘ └────┘ │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  ACTIVITY                      │   │
│  │  ────────────────────────────  │   │
│  │  🟢 Alex Stormcaller           │   │
│  │     accepted your connection   │   │
│  │     5m ago          [Message]  │   │
│  │  ────────────────────────────  │   │
│  │  🎮 Jamie HealerMain           │   │
│  │     sent you a WoW M+ invite   │   │
│  │     1h ago          [Join]     │   │
│  │  ────────────────────────────  │   │
│  │  👥 Casey TankLord             │   │
│  │     and 2 others are playing   │   │
│  │     Dota 2 right now           │   │
│  │     2h ago       [Spectate]    │   │
│  │  ────────────────────────────  │   │
│  │  📅 Your schedule pick         │   │
│  │     "Friday 8pm" confirmed by  │   │
│  │     3/4 players                │   │
│  │     3h ago       [View]        │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  NEW RECOMMENDATIONS           │   │
│  │  ────────────────────────────  │   │
│  │  3 new compatible players      │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ 👤 Riley "MidMain"     │   │   │
│  │  │ 89% · Dota 2 Immortal  │   │   │
│  │  └────────────────────────┘   │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ 👤 Morgan "HealerPro"  │   │   │
│  │  │ 82% · WoW Mythic+ 3k   │   │   │
│  │  └────────────────────────┘   │   │
│  │  [View All →]                  │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  ONBOARDING PROGRESS           │   │  ← Only if incomplete
│  │  ────────────────────────────  │   │
│  │  Step 3 of 4: Schedule         │   │
│  │  ████████████░░░░ 75%          │   │
│  │  [Continue Setup →]            │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 Top Bar
| Element | Spec |
|---------|------|
| **Logo** | "PLAYFOLK" Manrope Bold 20px, Soft Charcoal |
| **Notification Bell** | Icon 24×24px; badge (red, max "9+") if unread notifications |
| **Tap Bell** | Opens Notification Center (see §6) |

### 3.2 Greeting Card
- **Height:** 72px fixed
- **Background:** Soft Charcoal `#161B22` with Mint Frost 5% top border
- **Greeting:** Time-aware: "Good morning/afternoon/evening, {displayName}!"
- **Subtext:** Rotating: "Ready to find your people?" / "Your connections are online" / "New matches waiting"

### 3.3 Quick Actions (Horizontal Scroll)
| Action | Icon | Label | Deep Link | Badge |
|--------|------|-------|-----------|-------|
| **Discover** | 🔍 | Discover | `/discover` | New rec count |
| **Messages** | 💬 | Messages | `/messages` | Unread count |
| **Schedule Pick** | 📅 | Schedule | `/schedule/pick` | Active picks |
| **Game Invite** | 🎮 | Invite | `/invite/create` | — |

**Card Spec:** 80×80px rounded square (12px), Soft Charcoal bg, Mint Frost icon, Nunito Sans 12px label. Tap → navigate.

### 3.4 Activity Feed
**Purpose:** Reverse-chronological list of meaningful events from connections.

**Event Types (MVP):**

| Type | Trigger | Display | Action |
|------|---------|---------|--------|
| `connection_accepted` | Mutual connection established | "🟢 {Name} accepted your connection" | [Message] |
| `connection_request_received` | Incoming request | "🟢 {Name} wants to connect" | [View Request] |
| `game_invite_received` | Game invite in DM | "🎮 {Name} sent you a {Game} invite" | [Join] |
| `voice_invite_received` | Voice invite in DM | "🎙️ {Name} invited you to voice" | [Join] |
| `schedule_pick_confirmed` | Schedule slot confirmed | "📅 Your pick '{Label}' confirmed by {X}/{Y}" | [View] |
| `friend_online` | Connection comes online | "🟢 {Name} is now online" | [Message] |
| `friend_playing` | Connection starts game | "🎮 {Name} is playing {Game}" | [Spectate/Join] |
| `recommendation_new` | New high-match rec | "🔍 New match: {Name} ({X}%)" | [View] |

**Feed Rules:**
- Max 20 items
- Group by date: "TODAY", "YESTERDAY", "EARLIER THIS WEEK"
- Only show events from **mutual connections** (not outgoing pending)
- Dedupe: Multiple same-type events from same person in 1hr → single item with count
- Empty state: "No activity yet. Connect with players to see updates!"

### 3.5 New Recommendations Carousel
- Horizontal scroll, 3 cards visible
- Each card: Mini recommendation (avatar, name, compatibility %, top shared game)
- Tap → Discover screen filtered to that player
- "View All →" → Discover screen

### 3.6 Onboarding Progress Card (Conditional)
**Show if:** User has not completed all 4 onboarding steps
**Hide if:** Onboarding complete

| Step | Label | Completion |
|------|-------|------------|
| 1 | Universal Profile | ✓ |
| 2 | Pick Your Games | ✓ |
| 3 | Playstyle & Goals | ✓ |
| 4 | Schedule | ○ Current |

**Progress Bar:** 4 segments, Mint Frost for done, current = pulsing, upcoming = Cool Mist

---

## 4. Notification Center (Bell Tap)

```
┌────────────────────────────────────────┐
│  ← Back      Notifications        ✕   │
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🟢 Alex Stormcaller           │   │
│  │     accepted your connection   │   │
│  │     5m ago                     │   │
│  │     [Message]                  │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🎮 Jamie HealerMain           │   │
│  │     sent you a WoW M+ invite   │   │
│  │     1h ago                     │   │
│  │     [Join]                     │   │
│  └────────────────────────────────┘   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🔍 New Recommendations        │   │
│  │     3 new compatible players   │   │
│  │     2h ago                     │   │
│  │     [View All]                 │   │
│  └────────────────────────────────┘   │
│                                        │
│  [Mark All Read]                       │
│                                        │
└────────────────────────────────────────┘
```

- Mirrors Activity Feed but includes system notifications
- Swipe left → Mark read / Delete
- "Mark All Read" → Clears badge

---

## 5. Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| **Mobile** | Single column, stacked sections |
| **Tablet** | Two-column: Left (Greeting + Quick Actions + Activity), Right (Recommendations + Onboarding) |
| **Desktop** | Three-column: Left (Greeting + Quick Actions), Center (Activity), Right (Recommendations + Onboarding + Notifications preview) |

**Desktop Layout:**
```
┌──────────────────┬──────────────────────────────┬────────────────────┐
│  GREETING        │  ACTIVITY FEED               │  RECOS             │
│  QUICK ACTIONS   │  (scrollable, full height)   │  ONBOARDING        │
│                  │                              │  NOTIFICATIONS     │
│  (sticky top)    │                              │  (sticky)          │
└──────────────────┴──────────────────────────────┴────────────────────┘
```

---

## 6. Data Model

```typescript
interface HomeFeedItem {
  id: string;
  type: HomeFeedType;
  actor: PlayerPreview;           // Who did the action
  target?: PlayerPreview;         // Target (for game invites, etc.)
  metadata: Record<string, any>;  // Game ID, schedule pick ID, etc.
  action: HomeFeedAction | null;  // Primary action button
  createdAt: ISO8601;
  isRead: boolean;
}

type HomeFeedType = 
  | 'connection_accepted'
  | 'connection_request_received'
  | 'game_invite_received'
  | 'voice_invite_received'
  | 'schedule_pick_confirmed'
  | 'friend_online'
  | 'friend_playing'
  | 'recommendation_new';

interface HomeFeedAction {
  label: string;           // "Message", "Join", "View", "Spectate"
  deepLink: string;        // "/messages/thread_123", "/invite/join/abc"
  style: 'primary' | 'secondary';
}

interface PlayerPreview {
  userId: string;
  displayName: string;
  handle: string;
  avatarUrl: string | null;
  isOnline: boolean;
  currentGame?: string;
}
```

---

## 7. API Contracts

```yaml
# Get Home Feed
GET /api/v1/home/feed
  Query:
    limit: integer (default 20)
    cursor: string
  Response:
    items: HomeFeedItem[]
    nextCursor: string | null
    unreadNotificationCount: integer
    newRecommendationCount: integer

# Mark Notification Read
POST /api/v1/notifications/{notificationId}/read
  Response: 204

# Mark All Read
POST /api/v1/notifications/read-all
  Response: { readCount: integer }

# Get Onboarding Progress
GET /api/v1/onboarding/{userId}/progress
  Response:
    currentStep: 1-4
    completedSteps: number[]
    stepData: Record<number, any>
    isComplete: boolean
```

---

## 8. Real-Time Updates (WebSocket)

```
WS /api/v1/home/ws?token={jwt}

Events:
  feed.item_added     → Prepend to Activity Feed
  feed.item_updated   → Update item (e.g., schedule confirmation count)
  notification.new    → Increment bell badge, add to Notification Center
  recommendation.new  → Increment Discover badge, update New Recommendations
  onboarding.step_completed → Update Onboarding Progress card
```

---

## 9. Analytics Events

| Event | Properties |
|-------|------------|
| `home_viewed` | `hasOnboardingCard`, `activityCount`, `recommendationCount` |
| `quick_action_tapped` | `action` (discover/messages/schedule/invite) |
| `activity_item_tapped` | `type`, `actorId`, `actionTaken` |
| `recommendation_card_tapped` | `recommendedUserId`, `compatibilityScore` |
| `onboarding_continue_tapped` | `currentStep` |
| `notification_bell_tapped` | `unreadCount` |
| `notification_tapped` | `notificationId`, `type` |
| `mark_all_read_tapped` | `count` |

---

## 10. Edge Cases

| Scenario | Handling |
|----------|----------|
| **No connections yet** | Activity: "Connect with players to see activity!" + [Go to Discover] |
| **No new recommendations** | Hide New Recommendations section |
| **Onboarding complete** | Hide Onboarding Progress card |
| **Push notification received** | Bell badge increments; feed updates via WS |
| **App backgrounded > 5 min** | Full feed refresh on foreground |
| **Network error** | Show cached feed + "Pull to refresh" hint |
| **Rate limited** | Exponential backoff; show stale data |

---

## 11. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Bell → Greeting → Quick Actions → Activity items → Recommendations → Onboarding |
| **Screen reader** | "Activity feed. Alex Stormcaller accepted your connection 5 minutes ago. Button: Message." |
| **Live region** | Feed updates: `aria-live="polite"` on activity container |
| **Bell badge** | `aria-label="3 unread notifications"` |
| **Color** | Online indicator has "Online" text, not color-only |
| **Touch targets** | All cards 48px min height; action buttons 44×44px |
| **Reduced motion** | Disable feed item slide-in, badge pulse |

---

## 12. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Show "Friend joined your game" for non-mutual? | Product (no — mutual only) |
| 2 | Algorithmic "You might like" vs. pure activity? | Product (activity only for MVP) |
| 3 | Home screen widgets (iOS/Android)? | Future |
| 4 | "Weekly digest" email from home activity? | Future |
| 5 | Customizable quick actions? | Future |

---

## 13. Next Specs (If Needed)

All core MVP screens specified:
1. ✅ Discover Screen
2. ✅ Player Profile Screen
3. ✅ Connection Request Flow
4. ✅ Direct Messaging
5. ✅ Onboarding: Universal Profile (1/4)
6. ✅ Onboarding: Game Selection (2/4)
7. ✅ Onboarding: Essential Preferences (3/4)
8. ✅ Onboarding: Schedule (4/4)
9. ✅ Home Screen

**Remaining work:**
- Settings / Profile Management screens
- Moderation / Safety flows (Report, Block, Appeal)
- Game Account Linking management
- Push Notification preferences
- Privacy Settings

---

## 14. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**