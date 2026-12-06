# Playfolk — Onboarding: Game Selection UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/discover-screen-ux.md`  
**Flow Position:** Screen 2 of 4 (after Universal Profile, before Essential Preferences)

---

## 1. Overview

### 1.1 Purpose
Specifies the **Game Selection screen** — where users pick one or more games from the launch roster. This is the primary signal for matching. Users must select **at least 1 game** to proceed.

### 1.2 Flow Context
```
Screen 1: Universal Profile (name, handle, avatar, timezone, bio)
    ↓
Screen 2: GAME SELECTION ← THIS SPEC
    ↓
Screen 3: Essential Preferences (playstyle, schedule, goal, social vibe)
    ↓
Screen 4: Schedule (timezone-aware windows)
    ↓
DISCOVER
```

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Multiple game selection from start | No single-game limit; checkbox UI |
| No game account connection required | "Link Account" optional, secondary action |
| Focused launch: Dota 2, WoW, FFXIV | These 3 highlighted; "More games coming" |
| Progressive onboarding | Can skip account linking; preferences next |

---

## 2. Screen Layout (Mobile)

```
┌────────────────────────────────────────┐
│  ← Back         Pick Your Games    2/4  │  ← Progress: Step 2 of 4
├────────────────────────────────────────┤
│                                        │
│  Select the games you play.            │
│  We'll match you with players          │
│  who share your games.                 │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🟢 LAUNCH GAMES               │   │  ← Highlighted section
│  │  These have verified stats     │   │     and account linking
│  │  and dedicated profiles.       │   │
│  │                                │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ ☐  Dota 2                │  │   │
│  │  │     MOBA · Valve         │  │   │
│  │  │     Rank, heroes, behavior│ │   │
│  │  │     [Link Steam Account] │  │   │
│  │  └──────────────────────────┘  │   │
│  │                                │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ ☑  World of Warcraft     │  │   │
│  │  │     MMORPG · Blizzard    │  │   │
│  │  │     M+, Raid, PvP        │  │   │
│  │  │     [Link Battle.net]    │  │   │
│  │  └──────────────────────────┘  │   │
│  │                                │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ ☐  Final Fantasy XIV     │  │   │
│  │  │     MMORPG · Square Enix │  │   │
│  │  │     Savage, Ultimate, Jobs│ │   │
│  │  │     [Link Square Enix]   │   │
│  │  └──────────────────────────┘  │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🟡 OTHER GAMES                │   │  ← Self-reported only
│  │  Add more — we'll build        │   │     dedicated profiles later
│  │  dedicated profiles soon.      │   │
│  │                                │   │
│  │  [+ Add Another Game]          │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Continue →             │   │  ← Disabled until ≥1 game selected
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 Progress Indicator
```
Step 1: Universal Profile    ✓ Done
Step 2: Pick Your Games      ● Current
Step 3: Playstyle & Goals    ○ Upcoming
Step 4: Schedule             ○ Upcoming
```
- Visual: 4 dots, connecting lines; current = Mint Frost, done = Mint Frost check, upcoming = Cool Mist

### 3.2 Launch Game Card (Primary)

```
┌────────────────────────────────────────────────────────────┐
│  ☐  ┌────┐  Dota 2                    [Link Steam Account] │
│     │ 🟢 │  MOBA · Valve                                 │
│     │    │  Verified: Rank, Top Heroes, Behavior Score   │
│     └────┘                                                │
└────────────────────────────────────────────────────────────┘
```

| Element | Spec |
|---------|------|
| **Checkbox** | 24×24px, Mint Frost when checked, Cool Mist border unchecked |
| **Game Icon** | 48×48px, rounded square (8px), game brand color bg |
| **Game Name** | Manrope SemiBold 16px, Soft Charcoal |
| **Genre + Publisher** | Nunito Sans 13px, Cool Mist |
| **Verified Stats Summary** | Nunito Sans 12px, Mint Frost 80% opacity, bullet list |
| **Link Account Button** | Ghost, Nunito Sans 13px, Mint Frost text, right-aligned |

**Checked State:**
- Card background: Soft Charcoal with Mint Frost 5% overlay
- Left border: 3px Mint Frost
- Checkbox: Filled Mint Frost with white checkmark

### 3.3 Link Account Flow (Optional, Secondary)

**Trigger:** Tap `[Link Steam Account]` / `[Link Battle.net]` / `[Link Square Enix]`

```
┌────────────────────────────────────────┐
│  ← Back      Link Dota 2 Account   ✕   │
├────────────────────────────────────────┤
│                                        │
│  Connect your Steam account to         │
│  automatically import your verified    │
│  stats: rank, top heroes, behavior     │
│  score, and recent matches.            │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  What we'll access:                    │
│  ✅ Public profile & friends           │
│  ✅ Match history (public)             │
│  ✅ Hero stats & rankings              │
│  ❌ Private matches, chat, inventory   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  You can unlink anytime in Settings.   │
│  Self-reported preferences always      │
│  take priority over imported data.     │
│                                        │
│  ┌────────────────────────────────┐   │
│  │      Continue to Steam →       │   │  ← Primary, Mint Frost
│  └────────────────────────────────┘   │
│                                        │
│  [Skip for now]                        │  ← Ghost, bottom
│                                        │
└────────────────────────────────────────┘
```

**OAuth Flow:**
1. Tap Continue → Opens system browser / ASWebAuthenticationSession
2. User authorizes on Steam / Battle.net / Square Enix
3. Redirect back to app → `playfolk://oauth/callback?code=...`
4. App exchanges code for token → Stores encrypted
5. Background sync: Fetch verified stats → Update profile
6. Success toast: "Dota 2 linked! Rank imported: Ancient 5"
7. Game card updates: Shows ✅ Verified badge, stats preview

**Account Linked State (on Game Card):**
```
┌────────────────────────────────────────────────────────────┐
│  ☑  ┌────┐  Dota 2                    ✅ Linked · Ancient 5 │
│     │ 🟢 │  MOBA · Valve                                 │
│     │    │  Verified: Rank, Top Heroes, Behavior Score   │
│     │    │  [Manage Connection]                          │
│     └────┘                                                │
└────────────────────────────────────────────────────────────┘
```

### 3.4 Other Games Section (Self-Reported)

```
┌────────────────────────────────────────┐
│  🟡 OTHER GAMES                        │
│  Add games not in our launch roster.   │
│  We'll build dedicated profiles later. │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  ☐  League of Legends          │   │
│  │  ☐  Counter-Strike 2           │   │
│  │  ☐  Valorant                   │   │
│  │  ☐  Apex Legends               │   │
│  │  ☐  Destiny 2                  │   │
│  │  ☐  Other...                   │   │
│  └────────────────────────────────┘   │
│                                        │
│  [+ Add Custom Game]                   │
└────────────────────────────────────────┘
```

**Custom Game Modal:**
```
┌────────────────────────────────────────┐
│  Add Custom Game                    ✕  │
├────────────────────────────────────────┤
│                                        │
│  Game Name: [____________________]    │
│                                        │
│  Genre: [MOBA ▼]                      │
│                                        │
│  Platform: [PC ▼]                     │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Add Game               │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 4. Validation & Continue Button

| Condition | Continue Button |
|-----------|-----------------|
| **0 games selected** | Disabled (Cool Mist bg, Cool Mist text), hint: "Select at least 1 game" |
| **≥1 game selected** | Enabled (Mint Frost bg, Soft Charcoal text) |

**Tap Continue (0 games):**
- Shake animation on button
- Toast: "Please select at least one game to continue"

---

## 5. Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| **Mobile** | Single column, cards stacked |
| **Tablet** | Two-column grid for launch games |
| **Desktop** | Three-column grid, side-by-side with progress |

**Desktop Layout:**
```
┌─────────────────────────────────────────────────────────────────┐
│  ← Back         Pick Your Games    2/4                          │
├──────────────────┬──────────────────────────────────────────────┤
│  PROGRESS        │  LAUNCH GAMES                                │
│  ┌────────────┐  │  ┌──────────────┐ ┌──────────────┐          │
│  │ 1 ✓        │  │  │ Dota 2       │ │ WoW          │          │
│  │ 2 ●        │  │  │ [☐]          │ │ [☑]          │          │
│  │ 3 ○        │  │  │              │ │              │          │
│  │ 4 ○        │  │  └──────────────┘ └──────────────┘          │
│  └────────────┘  │  ┌──────────────┐                            │
│                  │  │ FFXIV        │                            │
│                  │  │ [☐]          │                            │
│                  │  └──────────────┘                            │
│                  │                                              │
│                  │  OTHER GAMES                                 │
│                  │  [Grid of checkboxes]                        │
│                  │                                              │
│                  │                    [Continue →]              │
└──────────────────┴──────────────────────────────────────────────┘
```

---

## 6. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Back → Progress → Launch game cards (each checkbox + link) → Other games → Continue |
| **Screen reader** | "Dota 2, MOBA by Valve. Verified stats: Rank, Top Heroes, Behavior Score. Checkbox, unchecked. Button: Link Steam Account." |
| **Checkbox** | Native `<input type="checkbox">` with `aria-label="Select Dota 2"` |
| **Link Account** | `aria-label="Link Steam Account for Dota 2"` |
| **Color** | Checked state has border + background, not color-only |
| **Touch targets** | Entire card tappable (checkbox toggles); Link button 44×44px min |
| **Reduced motion** | Disable card selection animation |

---

## 7. Data Model

```typescript
interface OnboardingGameSelection {
  userId: string;
  selectedGames: SelectedGame[];
  step: 2;
  completedAt: ISO8601 | null;
}

interface SelectedGame {
  gameId: 'dota2' | 'wow' | 'ffxiv' | string;  // Custom games have generated IDs
  gameName: string;
  isLaunchGame: boolean;
  isLinked: boolean;
  linkedAccount?: {
    platform: 'steam' | 'battlenet' | 'squareenix' | 'custom';
    accountId: string;
    linkedAt: ISO8601;
    lastSyncedAt: ISO8601 | null;
    verifiedStats: VerifiedStats | null;
  };
  selfReported?: GameSelfReported;  // Filled in later (Screen 3)
}
```

---

## 8. API Contracts

```yaml
# Save Game Selection (Step 2)
PATCH /api/v1/onboarding/{userId}
  Body:
    step: 2
    games: SelectedGame[]
  Response: { success: true, nextStep: 3 }

# Link Account (OAuth Initiation)
GET /api/v1/auth/link/{platform}?gameId={gameId}&redirectUri={uri}
  Response: { authUrl: string, state: string }

# OAuth Callback (Handled by App)
GET playfolk://oauth/callback?code={code}&state={state}
  → App exchanges code for token via backend
  POST /api/v1/auth/link/callback
    Body: { code, state, platform, gameId }
  Response: { linked: true, verifiedStats: VerifiedStats }

# Unlink Account
DELETE /api/v1/auth/link/{platform}?gameId={gameId}
  Response: 204

# Sync Verified Stats (Background Job)
POST /api/v1/games/{gameId}/sync
  Body: { userId }
  Response: { synced: true, stats: VerifiedStats }
```

---

## 9. Analytics Events

| Event | Properties |
|-------|------------|
| `onboarding_game_selection_viewed` | `step: 2` |
| `game_selected` | `gameId`, `isLaunchGame`, `source` (launch/other/custom) |
| `game_deselected` | `gameId` |
| `link_account_clicked` | `gameId`, `platform` |
| `link_account_completed` | `gameId`, `platform`, `hasVerifiedStats` |
| `link_account_skipped` | `gameId`, `platform` |
| `onboarding_game_selection_completed` | `gameCount`, `launchGameCount`, `linkedAccountCount`, `timeSpentSeconds` |
| `onboarding_game_selection_abandoned` | `gameCount`, `timeSpentSeconds` |

---

## 10. Edge Cases

| Scenario | Handling |
|----------|----------|
| **User selects 5+ games** | Allow (no hard limit), show "You've selected 5 games" info |
| **OAuth fails / user cancels** | Return to screen, card shows "Link Account" again, no error toast |
| **OAuth succeeds but stats sync fails** | Show "Linked! Stats syncing..." → Retry automatically |
| **User goes back (Step 1 → 2 → Back)** | Preserve selections; don't re-fetch |
| **App killed during onboarding** | Persist to localStorage; restore on restart |
| **Custom game name duplicate** | Case-insensitive dedupe; show existing checkbox |

---

## 11. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Max custom games? (Performance) | Engineering |
| 2 | Pre-populate from device game library (Steam, Battle.net)? | Product |
| 3 | Show "Popular in your region" badges on Other Games? | Product |
| 4 | Auto-suggest games based on handle/username? | Future |
| 5 | Game-specific onboarding questions after selection? (e.g., "Main role in Dota 2?") | Future |

---

## 12. Next Specs (Priority Order)

1. **Essential Preferences (Onboarding)** — Playstyle, goal, social vibe (Screen 3)
2. **Schedule (Onboarding)** — Timezone-aware availability windows (Screen 4)
3. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio (Screen 1)
4. **Home Screen** — Activity feed, connection updates, quick actions

---

## 13. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**