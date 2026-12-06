# Playfolk — UX Specification Index

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Complete MVP Specification Set  
**Author:** Claude (AI Collaborator)

---

## 1. Complete Screen Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PLAYFOLK MVP USER JOURNEY                           │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   WELCOME    │───►│  AUTH        │───►│  ONBOARDING  │───►│  ONBOARDING  │
│   SCREEN     │    │  (Apple/     │    │  STEP 1/4:   │    │  STEP 2/4:   │
│              │    │  Google/     │    │  UNIVERSAL   │    │  GAME        │
│  "Get        │    │  Email)      │    │  PROFILE     │    │  SELECTION   │
│  Started"    │    │              │    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                                                    │
                                                                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   HOME       │◄───│  DISCOVER    │◄───│  ONBOARDING  │◄───│  ONBOARDING  │
│   (Landing)  │    │  (Core Loop) │    │  STEP 4/4:   │    │  STEP 3/4:   │
│              │    │              │    │  SCHEDULE    │    │  PREFERENCES │
└──────────────┘    └──────┬───────┘    └──────────────┘    └──────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
       ┌───────────┐ ┌───────────┐ ┌───────────┐
       │  PLAYER   │ │ CONNECTION│ │  DIRECT   │
       │  PROFILE  │ │  REQUEST  │ │  MESSAGING│
       └───────────┘ └───────────┘ └───────────┘
              │            │            │
              └────────────┼────────────┘
                           ▼
                    ┌──────────────┐
                    │   PLAY       │
                    │  (External)  │
                    └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  RETURN TO   │
                    │  HOME /      │
                    │  DISCOVER    │
                    └──────────────┘
```

---

## 2. Specification Documents

| # | Document | Screen / Flow | Priority | Status |
|---|----------|---------------|----------|--------|
| 1 | [`discover-screen-ux.md`](discover-screen-ux.md) | Discover (Recommendations + Search) | **P0** | ✅ Complete |
| 2 | [`player-profile-screen-ux.md`](player-profile-screen-ux.md) | Player Profile (from Discover) | **P0** | ✅ Complete |
| 3 | [`connection-request-flow-ux.md`](connection-request-flow-ux.md) | Connect → Accept/Decline → Message | **P0** | ✅ Complete |
| 4 | [`direct-messaging-ux.md`](direct-messaging-ux.md) | Chat + Play Coordination | **P0** | ✅ Complete |
| 5 | [`onboarding-universal-profile-ux.md`](onboarding-universal-profile-ux.md) | Onboarding 1/4: Identity | **P1** | ✅ Complete |
| 6 | [`onboarding-game-selection-ux.md`](onboarding-game-selection-ux.md) | Onboarding 2/4: Games | **P1** | ✅ Complete |
| 7 | [`onboarding-essential-preferences-ux.md`](onboarding-essential-preferences-ux.md) | Onboarding 3/4: Playstyle/Goal/Social | **P1** | ✅ Complete |
| 8 | [`onboarding-schedule-ux.md`](onboarding-schedule-ux.md) | Onboarding 4/4: Timezone + Availability | **P1** | ✅ Complete |
| 9 | [`home-screen-ux.md`](home-screen-ux.md) | Home (Activity Feed + Quick Actions) | **P1** | ✅ Complete |

---

## 3. Navigation Map (Bottom Tabs)

```
┌─────────┬────────────┬──────────────┬───────────┬─────────┐
│  HOME   │  DISCOVER  │  CONNECTIONS │  MESSAGES │ PROFILE │
│  🏠     │  🔍        │  👥          │  💬       │  👤     │
├─────────┼────────────┼──────────────┼───────────┼─────────┤
│ Activity│ Smart Recs │ Incoming     │ Threads   │ Universal│
│ Feed    │ Manual     │ Outgoing     │ Voice     │ Profile │
│ Quick   │ Search     │ Friends      │ Schedule  │ Game    │
│ Actions │ Filters    │ Blocked      │ Picks     │ Profiles│
│ Onboard │ New Recs   │              │ Game      │ Settings│
│ Progress│ Carousel   │              │ Invites   │ Privacy │
└─────────┴────────────┴──────────────┴───────────┴─────────┘
```

---

## 4. Core Loop (The Heart of Playfolk)

```
DISCOVER
    │
    ▼ (View Profile)
PLAYER PROFILE
    │
    ▼ (+ Connect)
CONNECTION REQUEST
    │
    ▼ (Accept)
CONNECTED
    │
    ▼ (Message)
DIRECT MESSAGING
    │
    ▼ (Schedule Pick / Voice / Game Invite)
PLAY COORDINATION
    │
    ▼ (Play Session)
EXTERNAL GAME
    │
    ▼ (Return)
HOME / DISCOVER  ◄─── REPEAT
```

---

## 5. Key Design Decisions Reference

| Decision | Spec Reference | Implementation Note |
|----------|----------------|---------------------|
| **5 Compatibility Dimensions** | All specs | Equal weighting; all shown on every rec card |
| **Verified vs Self-Reported** | Discover, Profile | ✅ Verified (API) / 📝 Self-reported badges everywhere |
| **Mutual Connections Only** | Connection Request, Messaging | No messaging until both accept |
| **Progressive Onboarding** | Onboarding 1-4 | 4 steps; only name+handle+1game+playstyle+schedule required |
| **Launch Games** | Discover, Onboarding 2 | Dota 2, WoW, FFXIV (verified stats via API) |
| **Brand: Mint Frost Accent** | All specs | Primary actions, online indicator, focus states |
| **Community-First Voice** | All copy | Friendly, natural, no jargon |
| **Evidence Over Claims** | Profile, Discover | Every match reason shows verified/self-reported source |

---

## 6. Data Models Summary

### User Profile (Universal)
```typescript
UniversalProfile {
  userId, displayName, handle, avatarUrl, timezone, bio,
  authProvider, createdAt, updatedAt
}
```

### Game Profiles (Per Game)
```typescript
GameProfile {
  gameId: 'dota2' | 'wow' | 'ffxiv',
  isLinked, isPrivate,
  verified: VerifiedStats,      // API data
  selfReported: GamePrefs       // User-entered
}
```

### Matching Preferences
```typescript
Preferences {
  desiredGames: string[],
  playstyle: 'competitive'|'cooperative'|'casual'|'flexible',
  goal: 'quick'|'regular'|'longterm',
  socialVibe: 'chill'|'competitive'|'social',
  scheduleWindows: ScheduleWindow[],
  regions: string[],
  skillRanges: Record<gameId, {min, max}>
}
```

### Compatibility Breakdown (5 Dimensions)
```typescript
CompatibilityBreakdown {
  game: DimensionMatch,      // 0-5 dots
  playstyle: DimensionMatch,
  schedule: DimensionMatch,
  goal: DimensionMatch,
  social: DimensionMatch,
  overallPercent: number     // Average of 5
}
```

---

## 7. API Endpoints Summary

| Domain | Endpoints |
|--------|-----------|
| **Auth** | `POST /auth/apple`, `POST /auth/google`, `POST /auth/email`, `POST /auth/link/{platform}` |
| **Onboarding** | `PATCH /onboarding/{userId}` (steps 1-4), `GET /handles/check` |
| **Discover** | `GET /discover/recommendations`, `GET /discover/search` |
| **Profiles** | `GET /players/{id}/profile`, `PATCH /users/{id}/preferences`, `PATCH /users/{id}/schedule` |
| **Connections** | `POST /connections/request`, `POST /connections/{id}/accept`, `POST /connections/{id}/decline`, `GET /connections` |
| **Messaging** | `GET /messages/threads`, `GET /messages/threads/{id}`, `POST /messages/threads/{id}`, `WS /messages/ws` |
| **Home** | `GET /home/feed`, `WS /home/ws` |
| **Moderation** | `POST /moderation/report`, `POST /moderation/block` |

---

## 8. Brand Tokens (For Implementation)

```css
:root {
  --color-bg-primary: #161B22;     /* Soft Charcoal */
  --color-accent-primary: #B7F7D4; /* Mint Frost */
  --color-accent-secondary: #FFE2B8; /* Warm Sand */
  --color-neutral: #C9D1D9;        /* Cool Mist */
  --color-text-primary: #E6EDF3;
  --color-text-secondary: #8B949E;
  
  --font-heading: 'Manrope', sans-serif;
  --font-body: 'Nunito Sans', sans-serif;
  
  --radius-sm: 8px;
  --radius-md: 12px;
  --shadow-card: 0 4px 12px rgba(0,0,0,0.3);
  --transition-fast: 150ms ease-out;
  --transition-normal: 250ms ease-out;
}
```

---

## 9. Accessibility Checklist (All Screens)

- [ ] Color contrast ≥ 4.5:1 (Mint Frost on Soft Charcoal = 12.8:1 ✅)
- [ ] Focus order logical (Top → Primary actions → Content → Bottom nav)
- [ ] Screen reader labels on all interactive elements
- [ ] Touch targets ≥ 44×44px (48×48px for primary actions)
- [ ] `prefers-reduced-motion` respected
- [ ] ARIA roles on tabs, accordions, modals, live regions
- [ ] Keyboard navigation (Tab, Enter, Space, Escape)

---

## 10. Analytics Events (Standardized)

| Category | Events |
|----------|--------|
| **Onboarding** | `onboarding_*_viewed`, `onboarding_*_completed`, `onboarding_*_abandoned` |
| **Discover** | `recommendation_viewed`, `recommendation_card_tapped`, `filter_applied`, `search_performed` |
| **Profile** | `profile_viewed`, `compatibility_breakdown_expanded`, `connect_tapped` |
| **Connections** | `connection_request_sent`, `connection_request_accepted`, `connection_request_declined` |
| **Messaging** | `message_sent`, `voice_invite_sent`, `schedule_pick_sent`, `game_invite_sent` |
| **Home** | `home_viewed`, `quick_action_tapped`, `activity_item_tapped` |

---

## 11. Open Questions Tracker

| # | Question | Spec | Owner | Decision By |
|---|----------|------|-------|-------------|
| 1 | Launch game API access verification | Discover, Onboarding 2 | Engineering | Pre-dev |
| 2 | Request expiration: 30d vs 14d | Connection Request | Product | Pre-dev |
| 3 | Read receipts default | Messaging | Product | Pre-dev |
| 4 | In-app voice (WebRTC) vs Discord-only | Messaging | Engineering | Pre-dev |
| 5 | Handle change policy | Universal Profile | Product | Pre-dev |
| 6 | Max custom games | Game Selection | Engineering | Pre-dev |
| 7 | E2E encryption for messages | Messaging | Security | Pre-dev |

---

## 12. Next Steps for Implementation

1. **Technical Architecture** — Define stack, database schema, API design
2. **API Feasibility** — Verify Steam/Battle.net/Square Enix API access & terms
3. **Design System** — Build component library from these specs
4. **Prototype** — Clickable Figma prototype for gamer validation
5. **User Research** — Validate with target gamers (Step 5 in handoff)
6. **MVP Scope Freeze** — Separate required vs deferrable vs later
7. **Sprint Planning** — Break specs into implementable tickets

---

## 13. File Structure

```
specs/
├── README.md                              ← This file
├── discover-screen-ux.md                  ← P0: Core discovery
├── player-profile-screen-ux.md            ← P0: Profile detail
├── connection-request-flow-ux.md          ← P0: Social mechanic
├── direct-messaging-ux.md                 ← P0: Coordination
├── onboarding-universal-profile-ux.md     ← P1: Step 1
├── onboarding-game-selection-ux.md        ← P1: Step 2
├── onboarding-essential-preferences-ux.md ← P1: Step 3
├── onboarding-schedule-ux.md              ← P1: Step 4
└── home-screen-ux.md                      ← P1: Landing tab
```

---

**End of Index — All MVP Screens Specified**