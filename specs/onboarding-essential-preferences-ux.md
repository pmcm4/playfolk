# Playfolk — Onboarding: Essential Preferences UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/onboarding-game-selection-ux.md`  
**Flow Position:** Screen 3 of 4 (after Game Selection, before Schedule)

---

## 1. Overview

### 1.1 Purpose
Specifies the **Essential Preferences screen** — where users set their playstyle, goal/intention, and social vibe. These are the **non-schedule** compatibility dimensions (3 of 5) that drive matching. Users must complete this to proceed.

### 1.2 Flow Context
```
Screen 1: Universal Profile
Screen 2: Game Selection           (≥1 game required)
Screen 3: ESSENTIAL PREFERENCES ← THIS SPEC
Screen 4: Schedule (timezone windows)
    ↓
DISCOVER
```

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| 5 compatibility dimensions | This screen covers: Playstyle, Goal, Social (3/5) |
| Equal weighting, all shown | Each dimension = single-select card |
| Progressive onboarding | No "skip" — these are essential for matching |
| Community-first voice | Friendly, natural language; no jargon |

---

## 2. Screen Layout (Mobile)

```
┌────────────────────────────────────────┐
│  ← Back       Your Playstyle       3/4  │
├────────────────────────────────────────┤
│                                        │
│  How do you like to play?              │
│  This helps us find compatible         │
│  teammates.                            │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🎯 PLAYSTYLE                  │   │
│  │  Choose one that fits best     │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Competitive         │   │   │
│  │  │     "I play to win,    │   │   │
│  │  │      improve rank,     │   │   │
│  │  │      and optimize."    │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Cooperative         │   │   │
│  │  │     "I prefer teamwork,│   │   │
│  │  │      supporting        │   │   │
│  │  │      objectives."      │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Casual              │   │   │
│  │  │     "I play for fun,   │   │   │
│  │  │      low pressure,     │   │   │
│  │  │      no meta stress."  │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Flexible            │   │   │
│  │  │     "I adapt to the    │   │   │
│  │  │      group and game."  │   │   │
│  │  └────────────────────────┘   │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🏆 GOAL / INTENTION           │   │
│  │  What are you looking for?     │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Quick Play          │   │   │
│  │  │     "1-2 sessions,     │   │   │
│  │  │      fill a spot,      │   │   │
│  │  │      no commitment."   │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Regular Play        │   │   │
│  │  │     "Weekly sessions,  │   │   │
│  │  │      consistent group, │   │   │
│  │  │      build synergy."   │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Long-term           │   │   │
│  │  │     "Months together,  │   │   │
│  │  │      static team,      │   │   │
│  │  │      deep coordination."│   │   │
│  │  └────────────────────────┘   │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👥 SOCIAL VIBE                │   │
│  │  What's your ideal dynamic?    │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Chill / Low pressure│   │   │
│  │  │     "Relaxed,          │   │   │
│  │  │      forgiving,        │   │   │
│  │  │      good vibes only." │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Competitive /       │   │   │
│  │  │     Improvement        │   │   │
│  │  │     "Focused,          │   │   │
│  │  │      constructive,     │   │   │
│  │  │      rank-focused."    │   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ ☐  Social / Community  │   │   │
│  │  │     "Chatty,          │   │   │
│  │  │      make friends,    │   │   │
│  │  │      hang out."       │   │   │
│  │  └────────────────────────┘   │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Continue →             │   │  ← Disabled until all 3 selected
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 Progress Indicator
```
Step 1: Universal Profile    ✓ Done
Step 2: Pick Your Games      ✓ Done
Step 3: Playstyle & Goals    ● Current
Step 4: Schedule             ○ Upcoming
```

### 3.2 Dimension Card (Playstyle / Goal / Social Vibe)

```
┌────────────────────────────────────────────────────────────┐
│  🎯 PLAYSTYLE                        (Required)           │
│  Choose one that fits best                                  │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │  ☐  Competitive                                     │   │
│  │       "I play to win, improve rank, and optimize." │   │
│  └────────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────────┐   │
│  │  ☑  Cooperative                                     │   │
│  │       "I prefer teamwork, supporting objectives."  │   │
│  └────────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────────┐   │
│  │  ☐  Casual                                          │   │
│  │       "I play for fun, low pressure, no meta stress"│   │
│  └────────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────────┐   │
│  │  ☐  Flexible                                        │   │
│  │       "I adapt to the group and game."             │   │
│  └────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

**Option Card States:**

| State | Visual |
|-------|--------|
| **Unselected** | White/Soft Charcoal border (Cool Mist), checkbox empty |
| **Selected** | Mint Frost border (2px), Mint Frost 5% bg, checkbox filled Mint Frost |
| **Focus** | Mint Frost outline (4px), checkbox focused |
| **Disabled** | Not applicable (all options always available) |

**Option Card Anatomy:**
- **Checkbox**: 24×24px, left-aligned
- **Label**: Manrope Medium 15px, Soft Charcoal
- **Description**: Nunito Sans 13px, Cool Mist, max 2 lines
- **Tap target**: Entire card (horizontal padding 16px, vertical 16px)

### 3.3 Section Dividers
- Thin line: Cool Mist `#C9D1D9` at 20% opacity
- Section label: Manrope SemiBold 14px, Soft Charcoal, uppercase
- Section hint: Nunito Sans 13px, Cool Mist

### 3.4 Continue Button
| Condition | State |
|-----------|-------|
| **Any dimension unselected** | Disabled: Cool Mist bg, Cool Mist text, hint toast on tap |
| **All 3 dimensions selected** | Enabled: Mint Frost bg, Soft Charcoal text |

**Validation Toast (tap disabled):** "Please choose your playstyle, goal, and social vibe to continue"

---

## 4. Game-Specific Preferences (Future Enhancement)

**Not in MVP.** After Screen 3, for each selected launch game, we could ask:
- Dota 2: Preferred roles (Core/Support/Flex), Captain experience
- WoW: Main spec, Content focus (M+/Raid/PvP)
- FFXIV: Main job, Static experience

**Current approach:** These are collected **progressively** after Discover (Profile → Game Profile tab → Edit).

---

## 5. Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| **Mobile** | Stacked sections, full-width option cards |
| **Tablet** | Two-column option grid within each section |
| **Desktop** | Three-column option grid, side-by-side progress |

**Desktop Layout:**
```
┌─────────────────────────────────────────────────────────────────┐
│  ← Back       Your Playstyle       3/4                          │
├──────────────────┬──────────────────────────────────────────────┤
│  PROGRESS        │  🎯 PLAYSTYLE                                │
│  ┌────────────┐  │  ┌─────────────┐ ┌─────────────┐             │
│  │ 1 ✓        │  │  │ Competitive │ │ Cooperative │             │
│  │ 2 ✓        │  │  │ [☐]         │ │ [☑]         │             │
│  │ 3 ●        │  │  └─────────────┘ └─────────────┘             │
│  │ 4 ○        │  │  ┌─────────────┐ ┌─────────────┐             │
│  └────────────┘  │  │ Casual      │ │ Flexible    │             │
│                  │  │ [☐]         │ │ [☐]         │             │
│                  │  └─────────────┘ └─────────────┘             │
│                  │                                              │
│                  │  🏆 GOAL / INTENTION                         │
│                  │  [3-column grid: Quick / Regular / Long-term]│
│                  │                                              │
│                  │  👥 SOCIAL VIBE                              │
│                  │  [3-column grid: Chill / Competitive / Social]│
│                  │                                              │
│                  │                          [Continue →]       │
└──────────────────┴──────────────────────────────────────────────┘
```

---

## 6. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Back → Progress → Playstyle options → Goal options → Social options → Continue |
| **Screen reader** | "Playstyle. Choose one that fits best. Competitive: I play to win, improve rank, and optimize. Radio button, unchecked. Cooperative: I prefer teamwork, supporting objectives. Radio button, checked." |
| **Radio group** | Each dimension = `<fieldset><legend>Playstyle</legend>` with radio inputs |
| **Required** | `aria-required="true"` on each fieldset |
| **Color** | Selection has border + background, not color-only |
| **Touch targets** | Entire option card (min 48×48px effective) |
| **Reduced motion** | Disable selection ripple animation |

---

## 7. Data Model

```typescript
interface OnboardingEssentialPreferences {
  userId: string;
  playstyle: 'competitive' | 'cooperative' | 'casual' | 'flexible';
  goal: 'quick' | 'regular' | 'longterm';
  socialVibe: 'chill' | 'competitive' | 'social';
  step: 3;
  completedAt: ISO8601 | null;
}

// Stored as part of UserMatchingProfile.preferences
interface UserPreferences {
  playstyle: 'competitive' | 'cooperative' | 'casual' | 'flexible';
  goal: 'quick' | 'regular' | 'longterm';
  socialVibe: 'chill' | 'competitive' | 'social';
  // Schedule filled in Screen 4
  scheduleWindows: ScheduleWindow[];
  // Game-specific (progressive, post-onboarding)
  gameSpecific: Record<string, GameSpecificPrefs>;
}
```

---

## 8. API Contracts

```yaml
# Save Essential Preferences (Step 3)
PATCH /api/v1/onboarding/{userId}
  Body:
    step: 3
    preferences:
      playstyle: 'competitive' | 'cooperative' | 'casual' | 'flexible'
      goal: 'quick' | 'regular' | 'longterm'
      socialVibe: 'chill' | 'competitive' | 'social'
  Response: { success: true, nextStep: 4 }

# Update Preferences (Post-Onboarding)
PATCH /api/v1/users/{userId}/preferences
  Body:
    playstyle?: 'competitive' | 'cooperative' | 'casual' | 'flexible'
    goal?: 'quick' | 'regular' | 'longterm'
    socialVibe?: 'chill' | 'competitive' | 'social'
  Response: { success: true, preferences: UserPreferences }
```

---

## 9. Analytics Events

| Event | Properties |
|-------|------------|
| `onboarding_preferences_viewed` | `step: 3` |
| `playstyle_selected` | `value`, `previousValue` |
| `goal_selected` | `value`, `previousValue` |
| `social_vibe_selected` | `value`, `previousValue` |
| `onboarding_preferences_completed` | `playstyle`, `goal`, `socialVibe`, `timeSpentSeconds` |
| `onboarding_preferences_abandoned` | `completedDimensions`, `timeSpentSeconds` |

---

## 10. Edge Cases

| Scenario | Handling |
|----------|----------|
| **User taps Continue with incomplete** | Toast + shake disabled button; scroll to first unselected dimension |
| **App killed during screen** | Persist selections to localStorage; restore on return |
| **User goes back (Screen 4 → 3)** | Preserve selections; don't re-fetch |
| **Rapid tapping options** | Debounce 100ms; prevent double-selection |
| **Accessibility: VoiceOver swipes** | Each option announced as "Radio button, [label], [description], [checked/unchecked]" |

---

## 11. Copy Reference (All Options)

### Playstyle
| Value | Label | Description |
|-------|-------|-------------|
| `competitive` | Competitive | "I play to win, improve rank, and optimize." |
| `cooperative` | Cooperative | "I prefer teamwork, supporting objectives." |
| `casual` | Casual | "I play for fun, low pressure, no meta stress." |
| `flexible` | Flexible | "I adapt to the group and game." |

### Goal / Intention
| Value | Label | Description |
|-------|-------|-------------|
| `quick` | Quick Play | "1-2 sessions, fill a spot, no commitment." |
| `regular` | Regular Play | "Weekly sessions, consistent group, build synergy." |
| `longterm` | Long-term | "Months together, static team, deep coordination." |

### Social Vibe
| Value | Label | Description |
|-------|-------|-------------|
| `chill` | Chill / Low pressure | "Relaxed, forgiving, good vibes only." |
| `competitive` | Competitive / Improvement | "Focused, constructive, rank-focused." |
| `social` | Social / Community | "Chatty, make friends, hang out." |

---

## 12. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Allow multiple selections per dimension? (e.g., both Cooperative AND Competitive) | Product |
| 2 | Add "Not sure yet" option that defers to later? | Product |
| 3 | Show compatibility preview: "Players like you match with..." | Future |
| 4 | Game-specific preferences inline here vs. progressive? | Product (progressive chosen for MVP) |

---

## 13. Next Specs (Priority Order)

1. **Schedule (Onboarding)** — Timezone-aware availability windows (Screen 4)
2. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio (Screen 1)
3. **Home Screen** — Activity feed, connection updates, quick actions

---

## 14. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**