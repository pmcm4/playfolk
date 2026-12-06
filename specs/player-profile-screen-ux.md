# Playfolk — Player Profile Screen UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/discover-screen-ux.md`

---

## 1. Overview

### 1.1 Purpose
Specifies the **Player Profile screen** — the detailed view of another player navigated to from a Discover recommendation card. This screen enables users to evaluate compatibility in depth, review verified vs. self-reported information, and initiate a mutual connection.

### 1.2 Entry Points
| Source | Context Passed |
|--------|----------------|
| Discover → "View Profile" | `playerId`, `compatibilityBreakdown` (pre-computed) |
| Connections → "View Profile" | `playerId`, `connectionStatus` |
| Search result → "View Profile" | `playerId`, `compatibilityBreakdown` |
| Message thread → "View Profile" | `playerId`, `connectionStatus: connected` |

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Universal identity + game-specific profiles | Two-section layout: Universal + Per-game tabs |
| Evidence over claims | Verified ✅ vs Self-reported 📝 badges on every data point |
| 5 compatibility dimensions | Full breakdown with evidence, not just a score |
| Mutual friend acceptance | Connect button shows request state; cannot message until accepted |
| Progressive profile completion | Missing sections show "Not shared yet" not empty holes |

---

## 2. Screen Hierarchy & Navigation

```
Discover → PLAYER PROFILE → Connection Request → Messaging
                    ↓
              [Back] [Share] [⋮ More]
```

### 2.1 Top Bar
```
┌─────────────────────────────────────────────────────────────────┐
│  ← Back                    Alex "Stormcaller"          ⋮ More   │
└─────────────────────────────────────────────────────────────────┘
```
- **Back**: Returns to Discover (preserves scroll position)
- **Title**: Player's display name (truncated if long)
- **More ⋮**: Bottom sheet: [Share Profile], [Report/Block], [Copy Handle]

---

## 3. Layout — Mobile (Primary)

```
┌────────────────────────────────────────┐
│  Top Bar                               │
├────────────────────────────────────────┤
│  ┌──────────────────────────────────┐  │
│  │  HERO SECTION                    │  │
│  │  ┌──────┐  Alex "Stormcaller"    │  │
│  │  │ 👤   │  @alexstorm            │  │
│  │  │      │  🟢 Online · NA East   │  │
│  │  └──────┘  ────────────────────  │  │
│  │  Compatibility: ●●●○○ 62%        │  │
│  │  [View Breakdown ▼]              │  │
│  │                                  │  │
│  │  ┌─────────────┐ ┌────────────┐  │  │
│  │  │ + Connect   │ │  Message   │  │  │  ← Primary actions
│  │  └─────────────┘ └────────────┘  │  │
│  └──────────────────────────────────┘  │
├────────────────────────────────────────┤
│  TABS:  [Universal] [Dota 2] [WoW] [FFXIV]  │  ← Game tabs (only games in common + user's games)
├────────────────────────────────────────┤
│                                        │
│  TAB CONTENT (scrollable)              │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  SECTION: Gaming Identity      │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ Bio: "Support player     │   │   │
│  │  │  who loves coordinating  │   │   │
│  │  │  team fights. Looking    │   │   │
│  │  │  for regular group."     │   │   │
│  │  └──────────────────────────┘  │   │
│  │  ────────────────────────────  │   │
│  │  Playstyle: Cooperative 📝     │   │
│  │  Goal: Regular Play 📝         │   │
│  │  Social: Chill / Low pressure 📝│   │
│  │  Schedule: Weekday eve, Wknd aft│   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  SECTION: Dota 2 Profile       │   │  (Game tab content)
│  │  ────────────────────────────  │   │
│  │  ✅ Verified (Steam linked)    │   │
│  │  Rank: Ancient 5 ★★★★★         │   │
│  │  Behavior Score: 9,842 ✅      │   │
│  │  Top Heroes: Puck, Void, Invoker│   │
│  │  ────────────────────────────  │   │
│  │  Preferred Roles: Mid, Offlane 📝│   │
│  │  Playstyle: Aggressive 📝      │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  SECTION: WoW Profile          │   │
│  │  ...                           │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 4. Component Specifications

### 4.1 Hero Section (Fixed Height ~280px)

| Element | Spec |
|---------|------|
| **Avatar** | 88×88px, rounded square (12px), Soft Charcoal bg, Mint Frost ring (3px) if online |
| **Display Name** | Manrope Bold 22px, Soft Charcoal `#161B22` |
| **Handle** | Nunito Sans 16px, Cool Mist `#C9D1D9` |
| **Presence Line** | "🟢 Online · NA East" / "⚫ Offline · Last seen 2h ago" — Nunito Sans 14px |
| **Compatibility Summary** | Single-line: "Compatibility: ●●●○○ 62%" — Manrope Medium 15px, Mint Frost |
| **View Breakdown** | Tap → expands inline accordion (see §4.2) |
| **Action Buttons** | Full-width on mobile, side-by-side on tablet+ |

#### 4.1.1 Action Button States

| Connection Status | Primary Button | Secondary Button |
|-------------------|----------------|------------------|
| **None** | `+ Connect` (Mint Frost, 48px h) | `Message` (disabled, Cool Mist border) |
| **Pending Outgoing** | `Requested` (disabled, Cool Mist bg) | `Cancel Request` (ghost, Soft Charcoal text) |
| **Pending Incoming** | `Accept` (Mint Frost) | `Decline` (ghost) |
| **Connected** | `Message` (Mint Frost) | `Remove Connection` (ghost, destructive) |
| **Blocked** | `Unblock` (Warm Sand) | — |

**Connect Flow:** Tap → Modal: "Send connection request?" + optional note (200 chars) → POST `/api/v1/connections/request` → Button updates to "Requested".

### 4.2 Compatibility Breakdown Accordion (Expanded)

```
┌────────────────────────────────────────────────────────────┐
│  WHY YOU'RE COMPATIBLE                          [Collapse] │
│  ────────────────────────────────────────────────────────  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 🎮 GAME          ●●●○○  3/5  Strong                  │  │
│  │   ✅ Dota 2: Both Ancient 5 (verified)               │  │
│  │   ✅ WoW: Both Mythic+ (verified)                    │  │
│  │   ⚪ FFXIV: You: no profile | Alex: Savage           │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 🎯 PLAYSTYLE     ●●●●○  4/5  Strong                  │  │
│  │   📝 Both: Cooperative focus                         │  │
│  │   📝 You: Flexible | Alex: Cooperative               │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 📅 SCHEDULE      ●●○○○  2/5  Partial                 │  │
│  │   📝 Overlap: Weekday evenings (3 days)              │  │
│  │   ⚪ No weekend overlap                              │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 🏆 GOAL          ●●●○○  3/5  Strong                  │  │
│  │   📝 Both: Regular Play                              │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 👥 SOCIAL        ●●●○○  3/5  Strong                  │  │
│  │   📝 Both: Chill / Low pressure                      │  │
│  └──────────────────────────────────────────────────────┘  │
│  ────────────────────────────────────────────────────────  │
│  Overall: 62%  •  3 Strong, 1 Partial, 1 No Data         │
└────────────────────────────────────────────────────────────┘
```

**Rules:**
- Evidence items: ✅ = verified (API), 📝 = self-reported, ⚪ = no data/mismatch
- Each dimension shows max 3 evidence lines; "Show more" if >3
- Overall % = average of 5 dimension scores (0–5 each → 0–100%)

### 4.3 Game Tabs

**Tab Bar:** Sticky below hero, horizontal scroll if >4 tabs.

| Tab | Condition | Badge |
|-----|-----------|-------|
| **Universal** | Always shown | — |
| **Dota 2** | Either user has Dota 2 profile | ✅ / 📝 / ⚪ |
| **WoW** | Either user has WoW profile | ✅ / 📝 / ⚪ |
| **FFXIV** | Either user has FFXIV profile | ✅ / 📝 / ⚪ |
| **+ Add Game** | User has other games not in common | — |

**Badge Colors:**
- ✅ Verified: Mint Frost `#B7F7D4` text on Soft Charcoal
- 📝 Self-reported: Warm Sand `#FFE2B8` text
- ⚪ No data: Cool Mist `#C9D1D9` text

**Active Tab:** Mint Frost underline (3px), Manrope Medium label.

---

## 5. Tab Content — Universal Tab

### 5.1 Sections (In Order)

| Section | Fields | Notes |
|---------|--------|-------|
| **Bio** | Free text (max 500 chars) | "Not shared yet" if empty |
| **Playstyle** | Single select: Competitive / Cooperative / Casual / Flexible | Badge: 📝 Self-reported |
| **Goal** | Single select: Quick Play / Regular Play / Long-term | Badge: 📝 Self-reported |
| **Social Vibe** | Single select: Chill / Competitive / Social | Badge: 📝 Self-reported |
| **Schedule** | Multi-select time windows (timezone-aware) | Visual: Mini calendar heatmap |
| **Region Preference** | Multi-select: NA East, NA West, EU Central, AP SE, etc. | — |
| **Languages** | Multi-select | — |
| **Pronouns** | Select + custom | — |

**Visual Pattern per Field:**
```
Label: Value                          Badge
─────────────────────────────────────────
Playstyle: Cooperative                📝 Self-reported
Goal: Regular Play                    📝 Self-reported
Schedule: Weekday evenings, Weekend   📝 Self-reported
```

### 5.2 Schedule Visualization (Mini Heatmap)

```
        Mon  Tue  Wed  Thu  Fri  Sat  Sun
6am     ░    ░    ░    ░    ░    ░    ░
9am     ░    ░    ░    ░    ░    █    █
12pm    ░    ░    ░    ░    ░    █    █
3pm     ░    ░    ░    ░    ░    █    █
6pm     █    █    █    █    █    █    █
9pm     █    █    █    █    █    █    █
12am    █    █    █    █    █    ░    ░
```
- █ = Available (Mint Frost 20% opacity)
- ░ = Unavailable
- User's own availability overlaid in Mint Frost 40% opacity for comparison

---

## 6. Tab Content — Game-Specific Tabs (Dota 2 / WoW / FFXIV)

### 6.1 Section Structure (Per Game)

```
┌────────────────────────────────────────────────────────────┐
│  SECTION: Verified Stats (API)              ✅ Verified    │
│  ────────────────────────────────────────────────────────  │
│  [Game-specific verified fields — see table below]        │
│                                                            │
│  SECTION: Self-Reported Preferences         📝 Self-reported│
│  ────────────────────────────────────────────────────────  │
│  [Game-specific self-reported fields]                     │
└────────────────────────────────────────────────────────────┘
```

### 6.2 Verified Fields by Game

#### Dota 2 (OpenDota / Steam API)
| Field | Display Format | Source |
|-------|----------------|--------|
| **Rank** | "Ancient 5" + medal icon | OpenDota |
| **Behavior Score** | "9,842 / 10,000" + bar | Steam |
| **Top 3 Heroes** | Hero icons + names + win% | OpenDota |
| **Recent Match Performance** | Last 10: W/L, avg KDA, GPM | OpenDota |
| **Account Age** | "Created 2018" | Steam |

#### World of Warcraft (Blizzard API / Raider.IO)
| Field | Display Format | Source |
|-------|----------------|--------|
| **Mythic+ Score** | "2,487" + seasonal badge | Raider.IO |
| **Raid Progress** | "Mythic 8/9" + boss icons | Blizzard |
| **PvP Rating** | "2,150 (Duelist)" + icon | Blizzard |
| **Main Spec** | "Restoration Druid" + icon | Blizzard |
| **Item Level** | "489 ilvl" | Blizzard |
| **Achievement Points** | "24,560" | Blizzard |

#### Final Fantasy XIV (XIVAPI / Lodestone)
| Field | Display Format | Source |
|-------|----------------|--------|
| **Highest Savage** | "P12S (Clear)" + tier icon | XIVAPI |
| **Highest Ultimate** | "TEA (Clear)" + icon | XIVAPI |
| **Job Levels** | Job icons + levels (90/100) | XIVAPI |
| **Main Job** | "Black Mage" + icon | XIVAPI |
| **Minion/Mount Count** | "342 / 412" | XIVAPI |

### 6.3 Self-Reported Fields by Game

| Game | Fields |
|------|--------|
| **Dota 2** | Preferred Roles (multi), Playstyle (Aggressive/Supportive/Flex), Captain Experience (Y/N), Voice Chat (Y/N) |
| **WoW** | Content Focus (M+/Raid/PvP/All), Main Spec, Off-specs, Raid Leading Exp (Y/N), Voice Chat (Y/N) |
| **FFXIV** | Content Focus (Savage/Ultimate/Ex Trials/All), Main Job, Static Experience (Y/N), Voice Chat (Y/N), Parse Uploads (Y/N) |

---

## 7. Responsive Behavior

| Breakpoint | Hero | Tabs | Content |
|------------|------|------|---------|
| **Mobile** (< 640px) | Full-width, stacked actions | Horizontal scroll | Single column |
| **Tablet** (640–1024px) | Side-by-side avatar + info | Full width | Two-column grid |
| **Desktop** (> 1024px) | Left: avatar/info (40%), Right: actions + breakdown (60%) | Full width | Two-column, sticky tabs |

**Desktop Hero Layout:**
```
┌──────────────────────────┬────────────────────────────────────┐
│  Avatar (120px)          │  Name, Handle, Presence            │
│  Name, Handle            │  Compatibility + Breakdown         │
│  Presence                │  [Connect] [Message] (side-by-side)│
└──────────────────────────┴────────────────────────────────────┘
```

---

## 8. Empty & Partial States

| Scenario | Treatment |
|----------|-----------|
| **No game profile** (tab exists but no data) | "Alex hasn't added their Dota 2 profile yet." + [Notify me when added] |
| **Game not in common** | Tab shows ⚪ badge; content: "You don't share this game. Add it to your profile to compare." |
| **Private profile** (user hid game) | "This profile is private." (respects privacy settings) |
| **API error loading verified stats** | "⚠️ Couldn't load verified stats. [Retry]" — self-reported still shows |
| **No bio/preferences** | "Not shared yet" in muted text; no empty card |

---

## 9. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Back → More → Connect/Message → Tabs → First section → ... |
| **Screen reader** | Tabs: `role="tablist"`, each `role="tab"`, `aria-selected` |
| **Accordion** | `aria-expanded`, `aria-controls` on breakdown trigger |
| **Badges** | `aria-label="Verified via API"` / `aria-label="Self-reported"` |
| **Color** | Badges have text labels, not color-only |
| **Touch targets** | All buttons ≥ 48×48px |
| **Reduced motion** | Accordion instant, no slide animation |

---

## 10. Data Model (Client Shape)

```typescript
interface PlayerProfile {
  playerId: string;
  universalProfile: UniversalProfile;
  gameProfiles: GameProfile[];
  compatibility: CompatibilityBreakdown;  // vs current user
  connectionStatus: ConnectionStatus;
  privacySettings: PrivacySettings;
}

interface UniversalProfile {
  displayName: string;
  handle: string;
  avatarUrl: string;
  bio: string | null;
  timezone: string;
  isOnline: boolean;
  lastSeen: string | null;  // ISO 8601
  playstyle: 'competitive' | 'cooperative' | 'casual' | 'flexible' | null;
  goal: 'quick' | 'regular' | 'longterm' | null;
  socialVibe: 'chill' | 'competitive' | 'social' | null;
  scheduleWindows: ScheduleWindow[];
  regions: string[];
  languages: string[];
  pronouns: string | null;
}

interface GameProfile {
  gameId: 'dota2' | 'wow' | 'ffxiv';
  gameName: string;
  isLinked: boolean;           // Account connected
  isPrivate: boolean;          // User hid this game
  verified: VerifiedStats | null;
  selfReported: GameSelfReported | null;
  lastSynced: string | null;   // ISO 8601
}

interface VerifiedStats {
  // Dota 2
  rank?: string;
  behaviorScore?: number;
  topHeroes?: HeroStat[];
  recentMatches?: MatchSummary[];
  // WoW
  mythicPlusScore?: number;
  raidProgress?: RaidProgress;
  pvpRating?: number;
  mainSpec?: string;
  itemLevel?: number;
  achievementPoints?: number;
  // FFXIV
  highestSavage?: string;
  highestUltimate?: string;
  jobLevels?: Record<string, number>;
  mainJob?: string;
}

interface GameSelfReported {
  // Dota 2
  preferredRoles?: string[];
  playstyle?: 'aggressive' | 'supportive' | 'flexible';
  captainExperience?: boolean;
  voiceChat?: boolean;
  // WoW
  contentFocus?: ('mplus' | 'raid' | 'pvp')[];
  mainSpec?: string;
  offSpecs?: string[];
  raidLeadingExperience?: boolean;
  // FFXIV
  contentFocus?: ('savage' | 'ultimate' | 'extreme')[];
  mainJob?: string;
  staticExperience?: boolean;
  parseUploads?: boolean;
}

interface PrivacySettings {
  showUniversalProfile: boolean;
  showGameProfiles: Record<string, boolean>;
  showOnlineStatus: boolean;
  showLastSeen: boolean;
}
```

---

## 11. API Contracts

```yaml
# Get Player Profile
GET /api/v1/players/{playerId}/profile
  Query:
    includeCompatibility: boolean (default true)  # vs current user
  Response: PlayerProfile

# Connection Actions
POST /api/v1/connections/request
  Body: { targetPlayerId: string, note?: string }
  Response: { connectionId: string, status: 'pending' }

POST /api/v1/connections/{connectionId}/accept
  Response: { connectionId: string, status: 'connected' }

POST /api/v1/connections/{connectionId}/decline
  Response: { connectionId: string, status: 'declined' }

DELETE /api/v1/connections/{connectionId}
  Response: 204

# Report/Block
POST /api/v1/moderation/report
  Body: { targetPlayerId: string, reason: enum, details?: string }
  Response: { reportId: string }

POST /api/v1/moderation/block
  Body: { targetPlayerId: string }
  Response: { blocked: true }
```

---

## 12. Navigation Flow Summary

```
Discover Rec Card
       │
       ├─→ "View Profile" → Player Profile (Universal tab)
       │                        │
       │                        ├─→ [Connect] → Modal → Request Sent → "Requested"
       │                        │
       │                        ├─→ [Message] → (disabled unless connected)
       │                        │
       │                        ├─→ Tab: Dota 2 → Verified + Self-reported
       │                        ├─→ Tab: WoW → Verified + Self-reported
       │                        ├─→ Tab: FFXIV → Verified + Self-reported
       │                        │
       │                        └─→ [⋮ More] → Share / Report / Block
       │
       └─→ "+ Connect" (on card) → Modal → Request Sent → Card updates to "Requested"
```

---

## 13. Open Questions for Implementation

| # | Question | Impact |
|---|----------|--------|
| 1 | Cache `PlayerProfile` for 5min? Stale verified stats risk. | Performance vs. accuracy |
| 2 | Real-time presence (WebSocket) or 30s polling? | "Online" indicator accuracy |
| 3 | Pre-fetch game tabs on profile load or lazy? | Initial load time |
| 4 | "Notify me when added" → push notification or in-app only? | Engagement |
| 5 | Deep link to profile: `playfolk://profile/{playerId}` or web? | Sharing, QR codes |

---

## 14. Next Specs (Priority Order)

1. **Connection Request Flow** — Modal, states, notifications, acceptance
2. **Direct Messaging** — Chat UI, play coordination, voice placeholder
3. **Game Selection (Onboarding)** — Multi-game picker with launch game highlighting
4. **Essential Preferences (Onboarding)** — Playstyle, schedule, goal, social vibe
5. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio
6. **Home Screen** — Activity feed, connection updates, quick actions

---

## 15. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**