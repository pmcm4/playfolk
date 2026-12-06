# Playfolk — Discover Screen UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Based on:** `PLAYFOLK_PROJECT_HANDOFF.md`, `product-decisions/Playfolk_Product_Strategy_and_Decisions.md`, `product-decisions/Playfolk_Brand_Identity_and_Visual_Decisions.md`

---

## 1. Overview

### 1.1 Purpose
This document specifies the user experience, interaction behavior, and data requirements for the **Discover screen** — the highest-priority screen in the Playfolk MVP. It is the primary interface where users find compatible players, understand *why* they're recommended, and initiate connections.

### 1.2 Scope
- **In scope:** Discover screen layout, recommendation card anatomy, filtering/search, empty/loading/error states, accessibility, responsive behavior, API contracts.
- **Out of scope:** Player Profile screen, Connection Request flow, Messaging, Onboarding screens, Home screen (separate specs).

### 1.3 Key Product Decisions Applied
| Decision | Source | Application |
|----------|--------|-------------|
| 5 compatibility dimensions (Game, Playstyle, Schedule, Goal, Social) | Product Strategy | Equal weighting; all 5 shown on every card |
| No game account connection required before Discover | MVP Decisions | Verified + self-reported data coexist; badges distinguish |
| Multiple game selection from start | MVP Decisions | Game filter includes all 3 launch games by default |
| Discover available immediately after essential onboarding | MVP Decisions | Onboarding = universal name + 1 game + playstyle + schedule |
| Mutual friend acceptance | Product Principles | "Connect" button sends request; shows pending state |
| Brand: Playfolk, Mint Frost `#B7F7D4` accent, Pf icon | Brand Decisions | Applied to color tokens, component styling |

### 1.4 Launch Games (Confirmed)
1. **Dota 2** — Rank, top heroes, behavior score (API verified)
2. **World of Warcraft** — Mythic+ score, raid progress, PvP rating (API verified)
3. **Final Fantasy XIV** — Highest Savage/Ultimate cleared, job levels (API verified)

---

## 2. Screen Hierarchy & Navigation

```
Onboarding (3–4 screens) → DISCOVER ←→ Player Profile → Connection → Messaging
                                    ↓
                              [Home] [Discover●] [Connections] [Messages] [Profile]
```

### 2.1 Bottom Navigation (Persistent)
| Tab | Icon | Label | Badge | Deep Link |
|-----|------|-------|-------|-----------|
| Home | 🏠 | Home | — | `/home` |
| **Discover** | 🔍 | Discover | New recs count | `/discover` |
| Connections | 👥 | Connections | Pending requests | `/connections` |
| Messages | 💬 | Messages | Unread count | `/messages` |
| Profile | 👤 | Profile | — | `/profile` |

**Active state:** Mint Frost `#B7F7D4` icon/label; Soft Charcoal `#161B22` background pill.

---

## 3. Discover Screen — Layout Specification

### 3.1 Top Bar
```
┌─────────────────────────────────────────────────────────────────┐
│  PLAYFOLK                                    🔍 Search  ⚙️ Filter  │
│  ─────────────────────────────────────────────────────────────  │
│  "Find your people. Play your way."                              │
└─────────────────────────────────────────────────────────────────┘
```

| Element | Behavior |
|---------|----------|
| **Logo/Wordmark** | "PLAYFOLK" in Manrope Bold, Soft Charcoal `#161B22` |
| **Search 🔍** | Tap → Modal: text input + filter chips (game, playstyle, schedule, goal, region) |
| **Filter ⚙️** | Tap → Bottom sheet (mobile) / Sidebar (desktop) with all facets (§3.3) |
| **Subtitle** | "Find your people. Play your way." in Nunito Sans, Cool Mist `#C9D1D9`; hides on scroll |

### 3.2 Main Content Layout

#### Mobile (< 640px) — Stacked (Primary)
```
┌────────────────────────────────────┐
│  ┌──────────────────────────────┐  │
│  │  SMART RECOMMENDATIONS       │  │  ← Section header
│  │  ┌────────────────────────┐  │  │
│  │  │ 🎯 Rec Card 1          │  │  │
│  │  ├────────────────────────┤  │  │
│  │  │ 🎯 Rec Card 2          │  │  │
│  │  ├────────────────────────┤  │  │
│  │  │ 🎯 Rec Card 3          │  │  │
│  │  └────────────────────────┘  │  │
│  │  [Load More Recommendations] │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  MANUAL SEARCH & FILTERS     │  │  ← Collapsible, default open
│  │  ▼ Game: [Dota 2, WoW, FFXIV]│  │
│  │  ▼ Playstyle: [Competitive...]│ │
│  │  ▼ Schedule: [Weekday eve...] │  │
│  │  ▼ Goal: [Regular Play...]   │  │
│  │  ▼ Region: [NA East, EU...]  │  │
│  │  [Search] [Clear Filters]    │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

#### Tablet (640–1024px) — Side-by-Side
- **Left (30%):** Manual Search & Filters (sticky)
- **Right (70%):** Smart Recommendations (2 cards per row)

#### Desktop (> 1024px) — Side-by-Side
- **Left (25%):** Manual Search & Filters (sticky)
- **Right (75%):** Smart Recommendations (3 cards per row)

#### Wide (> 1440px) — Side-by-Side
- **Left (20%):** Manual Search & Filters (sticky)
- **Right (80%):** Smart Recommendations (4 cards per row)

### 3.3 Filter Panel (Bottom Sheet Mobile / Sidebar Desktop)

```
┌────────────────────────────────────────┐
│  FILTERS                    [Clear All] │
│  ────────────────────────────────────  │
│                                         │
│  🎮 GAMES                              │
│  ☑ Dota 2     ☑ WoW     ☑ FFXIV        │
│  + Add another game                     │
│                                         │
│  🎯 PLAYSTYLE                          │
│  ○ Competitive    ○ Cooperative        │
│  ○ Casual         ○ Flexible           │
│                                         │
│  📅 SCHEDULE (Timezone-aware)          │
│  ☑ Weekday evenings (6–11pm)           │
│  ☑ Weekend afternoons (12–6pm)         │
☐  Weekend late night (11pm–2am)         │
│                                         │
│  🏆 GOAL / INTENTION                   │
│  ○ Quick Play (1–2 sessions)           │
│  ● Regular Play (weekly+)              │
│  ○ Long-term (months, static group)    │
│                                         │
│  👥 SOCIAL VIBE                        │
│  ○ Chill / Low pressure                │
│  ○ Competitive / Improvement-focused   │
│  ○ Social / Community-building         │
│                                         │
│  🌍 REGION / SERVER                    │
│  ☑ NA East    ☑ NA West    ☑ EU Central│
│                                         │
│  ⚡ SKILL RANGE (per game)             │
│  Dota 2: [Ancient 3 ▸ Immortal]        │
│  WoW:    [2000 ▸ 2800 M+]              │
│                                         │
│  ────────────────────────────────────  │
│  [Apply Filters]  (Shows result count) │
└────────────────────────────────────────┘
```

**Filter Behavior:**
- Persist across sessions (localStorage → sync to server on login)
- Smart recommendations **respect active filters** (AND logic)
- "Clear All" resets to defaults: all 3 launch games, all playstyles, user's timezone evenings, Regular Play
- Result count updates live: "Showing 24 matches"
- Skill range sliders appear only when a game is selected

---

## 4. Recommendation Card — Detailed Anatomy

### 4.1 Full Card Structure
```
┌─────────────────────────────────────────────────────────────────┐
│  ┌─────┐  ┌──────────────────────────────────────────────────┐  │
│  │ 👤  │  │  Alex "Stormcaller"  @alexstorm                    │  │
│  │     │  │  ──────────────────────────────────────────────  │  │
│  │Avatar│  │  🎮 Dota 2        Ancient 5     ✅ Verified      │  │
│  │     │  │  🎮 WoW           Mythic+ 12    ✅ Verified      │  │
│  │     │  │  🎮 FFXIV         Savage Raider 📝 Self-reported │  │
│  └─────┘  │                                                │  │
│           │  WHY RECOMMENDED (5 dimensions, equal weight)  │  │
│           │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────┐  │  │
│           │  │ 🎮 GAME │ │ 🎯 STYLE│ │ 📅 SKED │ │ 🏆   │  │  │
│           │  │  ●●●○○  │ │  ●●●●○  │ │  ●●○○○  │ │ GOAL │  │  │
│           │  │ Strong  │ │ Strong  │ │ Partial │ │●●●○○ │  │  │
│           │  │ 3/5     │ │ 4/5     │ │ 2/5     │ │ 3/5  │  │  │
│           │  └─────────┘ └─────────┘ └─────────┘ └──────┘  │  │
│           │  ┌──────────────────────────────────────────┐   │  │
│           │  │ 👥 SOCIAL  ●●●○○  3/5  Cooperative focus │   │  │
│           │  └──────────────────────────────────────────┘   │  │
│           │                                                │  │
│           │  ┌─────────────────┐  ┌─────────────────────┐   │  │
│           │  │ View Profile →  │  │  + Connect          │   │  │
│           │  └─────────────────┘  └─────────────────────┘   │  │
│           └────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Component Breakdown

#### 4.2.1 Player Identity Row
| Element | Spec |
|---------|------|
| **Avatar** | 56×56px, rounded square (8px), Soft Charcoal bg, Mint Frost border if online |
| **Display Name** | "Alex 'Stormcaller'" — Manrope SemiBold 16px, Soft Charcoal |
| **Handle** | "@alexstorm" — Nunito Sans 14px, Cool Mist `#C9D1D9` |
| **Online Indicator** | 8px Mint Frost dot, bottom-right of avatar (pulse animation if in-game) |

#### 4.2.2 Game Profiles Section
Each game row: 40px height, Nunito Sans 14px.

| Game | Verified Fields (API) | Self-Reported Fields | Badge |
|------|----------------------|---------------------|-------|
| **Dota 2** | Rank (Herald → Immortal), Top 3 heroes, Behavior score | Preferred roles, Playstyle | ✅ Verified / 📝 Self-reported |
| **WoW** | Mythic+ score, Raid progress (LFR→Mythic), PvP rating | Main spec, Content focus, Playstyle | ✅ Verified / 📝 Self-reported |
| **FFXIV** | Highest Savage/Ultimate cleared, Job levels | Main job, Content focus, Playstyle | ✅ Verified / 📝 Self-reported |

**Visual:** Game icon (20×20) + Game name + Rank/Progress + Badge (Mint Frost for ✅, Warm Sand `#FFE2B8` for 📝)

#### 4.2.3 Why Recommended — 5 Dimension Breakdown (Core Differentiator)

**Principle:** Equal weighting. All 5 dimensions shown. No hidden algorithm. Match quality = 5-dot visualization.

| Dimension | Icon | Label | Visualization | Data Source Badge |
|-----------|------|-------|---------------|-------------------|
| Game | 🎮 | GAME | ●●●○○ (5 dots) | ✅ / 📝 |
| Playstyle | 🎯 | STYLE | ●●●●○ | ✅ / 📝 |
| Schedule | 📅 | SKED | ●●○○○ | 📝 |
| Goal | 🏆 | GOAL | ●●●○○ | 📝 |
| Social | 👥 | SOCIAL | ●●●○○ | 📝 |

**Dot Legend:**
- ● = Strong match (criteria align)
- ○ = No match / no data
- **5 dots max per dimension**

**Interaction:** Hover/Tap dimension → Tooltip with evidence:
```
🎮 GAME COMPATIBILITY — 3/5 (Strong)
✅ Dota 2: Both Ancient 5 (verified via API)
✅ WoW: Both Mythic+ (verified via API)
⚪ FFXIV: You: no profile | Alex: Savage (self-reported)
```

#### 4.2.4 Action Buttons
| Button | Style | State Variants |
|--------|-------|----------------|
| **View Profile →** | Secondary: Soft Charcoal text, Cool Mist border, 40px height | Hover: Mint Frost border; Active: Mint Frost bg |
| **+ Connect** | Primary: Mint Frost bg, Soft Charcoal text, 40px height | Pending: "Requested" (disabled, Cool Mist bg); Connected: "Messaging" → opens chat |

---

## 5. Empty States

| Scenario | Title | Message | Primary Action | Secondary Action |
|----------|-------|---------|----------------|------------------|
| **New user, no prefs** | "Welcome to Discover" | "Complete your preferences to see compatible players." | [Go to Preferences] | — |
| **Filters too narrow** | "No matches found" | "No players match your current filters. Try broadening your search." | [Reset Filters] | [Keep Filters] |
| **No players in region/timezone** | "Few players in your area" | "Consider expanding your schedule or region filters to find more people." | [Expand Schedule] | [Expand Region] |
| **Network error** | "Couldn't load" | "Check your connection and try again." | [Retry] | — |
| **Rate limited** | (Toast) | "Too many requests. Try again in 30s." | — | — |

---

## 6. Loading & Error States

| State | Visual Treatment |
|-------|------------------|
| **Initial load** | 3–4 skeleton cards with shimmer (Soft Charcoal → Cool Mist → Soft Charcoal, 1.5s loop) |
| **Load more** | Spinner (Mint Frost, 24px) centered at bottom of list |
| **Filter apply** | Overlay spinner (20% opacity) on card grid; cards cross-fade (200ms) |
| **Network error** | Inline banner: "⚠️ Couldn't load recommendations. [Retry]" (Warm Sand bg) |
| **Rate limited** | Toast (top-center): "Too many requests. Try again in 30s." (auto-dismiss 5s) |

---

## 7. Accessibility Requirements

| Requirement | Spec | Validation |
|-------------|------|------------|
| **Color contrast** | All text ≥ 4.5:1; Mint Frost on Soft Charcoal = 12.8:1 ✅ | axe-core / manual |
| **Focus order** | Top bar → Filter → First rec card → Load more → Bottom nav | Tab navigation test |
| **Screen readers** | Each dimension: "Game compatibility: 3 of 5, strong match, verified" | NVDA / VoiceOver test |
| **Touch targets** | Minimum 44×44px; Connect button 48×48px | Manual measurement |
| **Reduced motion** | Respect `prefers-reduced-motion`: disable shimmer, cross-fade | CSS media query |
| **Keyboard** | All interactive elements reachable; Enter/Space activates | Tab + Enter test |
| **ARIA** | Cards: `role="article"`, `aria-label="Alex Stormcaller, 3 of 5 game match"` | axe-core |

---

## 8. Responsive Breakpoints

| Breakpoint | Layout | Cards/Row | Filter Position |
|------------|--------|-----------|-----------------|
| **Mobile** (< 640px) | Stacked | 1 | Bottom sheet |
| **Tablet** (640–1024px) | Side-by-side | 2 | Left sidebar (30%) |
| **Desktop** (> 1024px) | Side-by-side | 3 | Left sidebar (25%) |
| **Wide** (> 1440px) | Side-by-side | 4 | Left sidebar (20%) |

**Container max-width:** 1440px, centered, 24px horizontal padding.

---

## 9. Brand Token Application

| Token | Value | Usage |
|-------|-------|-------|
| `--color-bg-primary` | `#161B22` (Soft Charcoal) | Screen background, card background |
| `--color-accent-primary` | `#B7F7D4` (Mint Frost) | Primary buttons, active nav, online indicator, focus rings |
| `--color-accent-secondary` | `#FFE2B8` (Warm Sand) | Self-reported badges, warning toasts |
| `--color-neutral` | `#C9D1D9` (Cool Mist) | Secondary text, borders, skeleton shimmer |
| `--color-text-primary` | `#E6EDF3` | Primary text (on Soft Charcoal) |
| `--color-text-secondary` | `#8B949E` | Secondary text, handles |
| `--font-heading` | Manrope | Logo, player names, section headers |
| `--font-body` | Nunito Sans | All other text |
| `--radius-sm` | 8px | Avatars, buttons, cards |
| `--radius-md` | 12px | Filter sheet, modals |
| `--shadow-card` | `0 4px 12px rgba(0,0,0,0.3)` | Recommendation cards |
| `--transition-fast` | 150ms ease-out | Hover states, button press |
| `--transition-normal` | 250ms ease-out | Card cross-fade, sheet slide |

---

## 10. Data Model & API Contracts

### 10.1 Recommendation Card Data (Client Shape)
```typescript
interface RecommendationCard {
  playerId: string;
  universalProfile: {
    displayName: string;           // "Alex 'Stormcaller'"
    handle: string;                // "@alexstorm"
    avatarUrl: string;
    isOnline: boolean;
    timezone: string;              // "America/New_York"
  };
  gameProfiles: GameProfile[];
  compatibility: CompatibilityBreakdown;
  connectionStatus: 'none' | 'pending_outgoing' | 'pending_incoming' | 'connected';
}

interface GameProfile {
  gameId: 'dota2' | 'wow' | 'ffxiv';
  gameName: string;
  verified: VerifiedStats | null;
  selfReported: SelfReportedPrefs | null;
}

interface VerifiedStats {
  // Dota 2
  rank?: 'herald' | 'guardian' | ... | 'immortal';
  topHeroes?: string[];
  behaviorScore?: number;
  // WoW
  mythicPlusScore?: number;
  raidProgress?: 'lfr' | 'normal' | 'heroic' | 'mythic';
  pvpRating?: number;
  // FFXIV
  highestSavageCleared?: string;
  highestUltimateCleared?: string;
  jobLevels?: Record<string, number>;
}

interface SelfReportedPrefs {
  playstyle: 'competitive' | 'cooperative' | 'casual' | 'flexible';
  goal: 'quick' | 'regular' | 'longterm';
  socialVibe: 'chill' | 'competitive' | 'social';
  // Game-specific
  preferredRoles?: string[];
  mainSpec?: string;
  mainJob?: string;
  contentFocus?: string[];
}

interface CompatibilityBreakdown {
  game: DimensionMatch;
  playstyle: DimensionMatch;
  schedule: DimensionMatch;
  goal: DimensionMatch;
  social: DimensionMatch;
}

interface DimensionMatch {
  score: number;           // 0–5
  label: 'none' | 'partial' | 'strong' | 'very_strong';
  evidence: EvidenceItem[];
  dataSource: 'verified' | 'self_reported' | 'mixed' | 'none';
}

interface EvidenceItem {
  type: 'game_overlap' | 'rank_proximity' | 'schedule_overlap' | 'playstyle_match' | 'goal_match' | 'social_match';
  description: string;     // "Both Ancient 5 in Dota 2 (verified)"
  isVerified: boolean;
}
```

### 10.2 API Endpoints

```yaml
# Smart Recommendations (infinite scroll)
GET /api/v1/discover/recommendations
  Query:
    limit: integer (default 20, max 50)
    cursor: string (opaque pagination token)
    filters: FilterSet (JSON)
  Response:
    cards: RecommendationCard[]
    nextCursor: string | null
    totalCount: integer

# Manual Search with Facets
GET /api/v1/discover/search
  Query:
    filters: FilterSet
    sort: 'best_match' | 'recently_active' | 'newest' | 'closest_region'
    page: integer (default 1)
    pageSize: integer (default 20)
  Response:
    cards: RecommendationCard[]
    totalCount: integer
    facets: FacetCounts

# Connection Request
POST /api/v1/connections/request
  Body: { targetPlayerId: string, message?: string }
  Response: { connectionId: string, status: 'pending' }

# Player Profile (nav from card)
GET /api/v1/players/{playerId}/profile
  Response: { universalProfile, gameProfiles[], compatibilityBreakdown vs current user }
```

### 10.3 FilterSet (Client → Server)
```typescript
interface FilterSet {
  games: ('dota2' | 'wow' | 'ffxiv')[];
  playstyles: ('competitive' | 'cooperative' | 'casual' | 'flexible')[];
  scheduleWindows: ScheduleWindow[];  // { days: number[], start: string, end: string, timezone: string }
  goals: ('quick' | 'regular' | 'longterm')[];
  socialVibes: ('chill' | 'competitive' | 'social')[];
  regions: string[];                  // 'na-east', 'na-west', 'eu-central', 'ap-southeast', etc.
  skillRanges: Record<string, { min: number; max: number }>;  // per gameId
}
```

### 10.4 Matching Inputs (Per User — Stored Server-Side)
```typescript
interface UserMatchingProfile {
  userId: string;
  universal: {
    displayName: string;
    handle: string;
    avatarUrl: string;
    timezone: string;
    bio?: string;
  };
  gameProfiles: {
    gameId: string;
    verifiedStats: VerifiedStats | null;
    selfReported: SelfReportedPrefs | null;
  }[];
  preferences: {
    desiredGames: string[];
    playstyleWeights: Record<string, number>;  // sums to 1.0
    scheduleWindows: ScheduleWindow[];
    goal: 'quick' | 'regular' | 'longterm';
    socialVibe: 'chill' | 'competitive' | 'social';
    regions: string[];
    skillRanges: Record<string, { min: number; max: number }>;
  };
}
```

---

## 11. Onboarding → Discover Data Flow

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  Screen 1   │   │  Screen 2   │   │  Screen 3   │   │  Screen 4   │
│  Universal  │   │  Game       │   │  Playstyle  │   │  Schedule   │
│  Identity   │   │  Selection  │   │  + Goal     │   │  (timezone) │
│             │   │             │   │             │   │             │
│ • Name      │   │ • Pick 1+   │   │ • Style     │   │ • Weekday   │
│ • Handle    │   │   from 3    │   │   (4 opts)  │   │   evenings  │
│ • Avatar    │   │   launch    │   │ • Goal      │   │ • Weekend   │
│ • Timezone  │   │   games     │   │   (3 opts)  │   │   blocks    │
│ • Bio (opt) │   │ • Highlight │   │ • Social    │   │ • Timezone  │
│             │   │   Dota 2,   │   │   vibe      │   │   confirmed │
│ [Continue]  │   │   WoW, FFXIV│   │   (3 opts)  │   │             │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │                 │
       └─────────────────┴─────────────────┴─────────────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │   DISCOVER      │
                        │  (immediate)    │
                        └─────────────────┘
```

**Minimum to enter Discover:** Universal name + handle + 1 game + playstyle + schedule (4 screens). Avatar, bio, social vibe, goal = optional (progressive).

---

## 12. Open Questions for Implementation

| # | Question | Impact | Decision Needed By |
|---|----------|--------|-------------------|
| 1 | Exact API rate limits for `/recommendations` | Load more frequency, caching strategy | Backend spec |
| 2 | Real-time "online/ingame" presence via WebSocket or polling? | Avatar indicator, "Join Game" future feature | Infra decision |
| 3 | Client-side filtering fallback if API slow? | Offline/poor network UX | Performance budget |
| 4 | How many recs to pre-fetch for instant "Load More"? | Perceived performance | Perf testing |
| 5 | A/B test: card density (comfortable vs. compact) | Engagement metrics | Launch experiment |

---

## 13. Next Specs to Create (Priority Order)

1. **Player Profile Screen** — Full profile view from recommendation card tap
2. **Connection Request Flow** — Send/accept/decline mutual connections + notifications
3. **Direct Messaging** — Chat + play coordination + voice/video placeholder
4. **Game Selection (Onboarding)** — Multi-game picker with launch game highlighting
5. **Essential Preferences (Onboarding)** — Playstyle, schedule, goal, social vibe
6. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio
7. **Home Screen** — Activity feed, connection updates, quick actions

---

## 14. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification based on confirmed product decisions |

---

**End of Specification**