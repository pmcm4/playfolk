# Playfolk — Onboarding: Schedule UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/onboarding-essential-preferences-ux.md`  
**Flow Position:** Screen 4 of 4 (after Essential Preferences, before Discover)

---

## 1. Overview

### 1.1 Purpose
Specifies the **Schedule screen** — where users set their timezone and weekly availability windows. This is the **Schedule compatibility dimension** (1 of 5), critical for matching players who can actually play together.

### 1.2 Flow Context
```
Screen 1: Universal Profile
Screen 2: Game Selection
Screen 3: Essential Preferences
Screen 4: SCHEDULE ← THIS SPEC
    ↓
DISCOVER (immediate entry)
```

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| 5 compatibility dimensions | Schedule = 1 of 5; timezone-aware matching |
| Progressive onboarding | Must set at least 1 window to proceed |
| Community-first | Friendly language: "When do you usually play?" |
| Timezone-aware | All times stored in UTC, displayed in user's TZ |

---

## 2. Screen Layout (Mobile)

```
┌────────────────────────────────────────┐
│  ← Back         Your Schedule       4/4  │
├────────────────────────────────────────┤
│                                        │
│  When do you usually play?             │
│  We'll match you with players          │
│  available at the same times.          │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🌍 TIMEZONE                   │   │
│  │  Auto-detected:                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ America/New_York (EST) │   │   │
│  │  │     UTC-5              │   │   │
│  │  └────────────────────────┘   │   │
│  │  [Change Timezone]             │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  📅 WEEKLY AVAILABILITY        │   │
│  │  Tap days and drag to set      │   │
│  │  your play windows.            │   │
│  │                                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ Mon  ████████░░░░ 6-11p │   │   │
│  │  │ Tue  ████████████░░ 5-11p │   │   │
│  │  │ Wed  ████████░░░░ 6-11p │   │   │
│  │  │ Thu  ██████████░░░ 6-10p │   │   │
│  │  │ Fri  ██████████████ 4-12a │   │   │
│  │  │ Sat  ████████████████ 12-12│   │   │
│  │  │ Sun  ████████████░░░ 12-10p│   │   │
│  │  └────────────────────────┘   │   │
│  │                                │   │
│  │  [+ Add Custom Window]         │   │
│  │  [Quick Presets ▼]             │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Continue →             │   │  ← Disabled until ≥1 window
│  └────────────────────────────────┘   │
│                                        │
│  [Skip for now]                        │  ← Ghost, secondary
│                                        │
└────────────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 Progress Indicator
```
Step 1: Universal Profile    ✓ Done
Step 2: Pick Your Games      ✓ Done
Step 3: Playstyle & Goals    ✓ Done
Step 4: Schedule             ● Current
```

### 3.2 Timezone Selector

**Default:** Auto-detected via `Intl.DateTimeFormat().resolvedOptions().timeZone`

**Display:** `America/New_York (EST) — UTC-5`

**Change Timezone Modal:**
```
┌────────────────────────────────────────┐
│  Select Timezone                    ✕  │
├────────────────────────────────────────┤
│                                        │
│  Search: [____________________] 🔍    │
│                                        │
│  SUGGESTED                            │
│  📍 America/New_York (EST)            │
│  📍 America/Los_Angeles (PST)         │
│  📍 Europe/London (GMT)               │
│  📍 Europe/Paris (CET)                │
│  📍 Asia/Tokyo (JST)                  │
│  📍 Australia/Sydney (AEST)           │
│                                        │
│  ALL TIMEZONES                        │
│  [Searchable list, grouped by region] │
│                                        │
└────────────────────────────────────────┘
```

### 3.3 Weekly Availability Visualizer

**Visual: Horizontal bars per day**

```
Mon  ████████░░░░  6 PM – 11 PM
Tue  ████████████░░  5 PM – 11 PM
Wed  ████████░░░░  6 PM – 11 PM
Thu  ██████████░░░  6 PM – 10 PM
Fri  ██████████████  4 PM – 12 AM
Sat  ████████████████  12 PM – 12 AM
Sun  ████████████░░░  12 PM – 10 PM
```

| Element | Spec |
|---------|------|
| **Day label** | 3-char: Mon/Tue/Wed/Thu/Fri/Sat/Sun — Manrope Medium 13px |
| **Bar** | 200px wide (mobile: full-width minus labels), 24px tall |
| **Available segment** | Mint Frost `#B7F7D4` |
| **Unavailable segment** | Cool Mist `#C9D1D9` at 20% opacity |
| **Time label** | Right-aligned, Nunito Sans 12px, Cool Mist |
| **Tap day** | Opens Time Window Editor for that day |

### 3.4 Time Window Editor (Per Day)

```
┌────────────────────────────────────────┐
│  ← Back         Monday               ✕  │
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │  Window 1                      │   │
│  │  ┌────────┐  ┌────────┐       │   │
│  │  │ 6:00 PM│– │ 11:00 PM│      │   │
│  │  └────────┘  └────────┘       │   │
│  │  [🗑 Delete]                   │   │
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  Window 2                      │   │
│  │  ┌────────┐  ┌────────┐       │   │
│  │  │ 12:00 AM│– │ 2:00 AM │      │   │
│  │  └────────┘  └────────┘       │   │
│  │  [🗑 Delete]                   │   │
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  + Add Another Window          │   │  ← Max 3 per day
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Save                   │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

**Time Picker:** Native iOS/Android time picker (12h format with AM/PM)

**Constraints:**
- Min window: 30 minutes
- Max windows per day: 3
- Windows cannot overlap
- Overnight windows allowed (e.g., 10 PM – 2 AM)

### 3.5 Quick Presets (Dropdown)

```
┌────────────────────────────────────────┐
│  Quick Presets                    ▼    │
├────────────────────────────────────────┤
│                                        │
│  ☐  Weekday Evenings (Mon-Fri 6-11p)  │
│  ☐  Weekend All Day (Sat-Sun 12p-12a) │
│  ☐  Late Night (Daily 10p-2a)         │
│  ☐  Early Bird (Daily 6-10a)          │
│  ☐  Custom...                         │
│                                        │
│  [Apply Selected]                      │
│                                        │
└────────────────────────────────────────┘
```

**Behavior:** Check multiple → Apply → Overwrites existing windows for those days

### 3.6 Continue Button
| Condition | State |
|-----------|-------|
| **0 windows set** | Disabled, hint: "Add at least one play window" |
| **≥1 window set** | Enabled, Mint Frost |

**Skip for now:** Ghost button → Saves empty schedule → User can add later in Profile → Discover shows schedule match as "No data" (⚪)

---

## 4. Data Model

```typescript
interface OnboardingSchedule {
  userId: string;
  timezone: string;           // IANA tz: "America/New_York"
  scheduleWindows: ScheduleWindow[];
  step: 4;
  completedAt: ISO8601 | null;
}

interface ScheduleWindow {
  id: string;                 // UUID
  days: number[];             // 0=Sun ... 6=Sat (or 1=Mon...7=Sun)
  startTime: string;          // "18:00" (24h, local to timezone)
  endTime: string;            // "23:00"
  label?: string;             // "Weekday evenings" (from preset)
}

// Stored in UserMatchingProfile.preferences.scheduleWindows
// All times converted to UTC for matching:
//   UTC_start = local_start - timezone_offset(at_date)
//   UTC_end = local_end - timezone_offset(at_date)
// DST handled by IANA tz database
```

---

## 5. Matching Logic (Schedule Dimension)

### 5.1 Overlap Calculation
For two users A and B:
1. Convert both users' windows to UTC for a reference week
2. For each day, compute intersection of A's windows and B's windows
3. Total overlap minutes = sum of all daily intersections
4. **Score (0–5):**
   - 5: ≥ 600 min (10+ hours) overlap/week
   - 4: 360–599 min (6–10 hours)
   - 3: 180–359 min (3–6 hours)
   - 2: 60–179 min (1–3 hours)
   - 1: 1–59 min
   - 0: No overlap

### 5.2 Evidence Display (on Profile/Discover)
```
📅 SCHEDULE  ●●○○○  2/5  Partial
   Overlap: Tue 7-10p, Fri 8-11p (5 hrs/week)
   You: Mon-Fri 6-11p | Alex: Tue/Thu 7-11p, Fri 8-12a
```

---

## 6. Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| **Mobile** | Stacked: Timezone → Visualizer (scrollable) → Presets → Continue |
| **Tablet** | Two-column: Left (Timezone + Visualizer), Right (Editor/Presets) |
| **Desktop** | Three-column: Timezone (sticky), Visualizer, Editor |

**Desktop Visualizer (Interactive):**
```
┌─────────────────────────────────────────────────────────────────┐
│  Mon  ████████░░░░  6-11p    [Edit]                            │
│  Tue  ████████████░░  5-11p    [Edit]                            │
│  Wed  ████████░░░░  6-11p    [Edit]                            │
│  Thu  ██████████░░░  6-10p    [Edit]                            │
│  Fri  ██████████████  4-12a    [Edit]                            │
│  Sat  ████████████████  12-12a  [Edit]                           │
│  Sun  ████████████░░░  12-10p  [Edit]                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Back → Progress → Timezone → Change TZ → Visualizer (each day) → Presets → Continue → Skip |
| **Screen reader** | "Monday. Available 6 PM to 11 PM. Button: Edit. Tuesday. Available 5 PM to 11 PM. Button: Edit." |
| **Visualizer** | `role="img" aria-label="Weekly schedule. Monday: 6 PM to 11 PM. Tuesday: 5 PM to 11 PM..."` |
| **Time inputs** | Native `<input type="time">` with `aria-label="Start time for Monday window 1"` |
| **Color** | Bar has pattern + label, not color-only (Mint Frost + "Available" text) |
| **Touch targets** | Day rows 48px height; Edit buttons 44×44px |
| **Reduced motion** | Disable bar fill animation |

---

## 8. API Contracts

```yaml
# Save Schedule (Step 4)
PATCH /api/v1/onboarding/{userId}
  Body:
    step: 4
    timezone: "America/New_York"
    scheduleWindows:
      - id: "win_1"
        days: [1,2,3,4,5]  # Mon-Fri
        startTime: "18:00"
        endTime: "23:00"
      - id: "win_2"
        days: [5,6]        # Fri-Sat
        startTime: "20:00"
        endTime: "02:00"
  Response: { success: true, onboardingComplete: true, nextScreen: "discover" }

# Update Schedule (Post-Onboarding)
PATCH /api/v1/users/{userId}/schedule
  Body:
    timezone?: string
    scheduleWindows?: ScheduleWindow[]
  Response: { success: true, schedule: UserSchedule }

# Get Schedule (For Matching)
GET /api/v1/users/{userId}/schedule
  Response: { timezone, scheduleWindows: ScheduleWindow[] }
```

---

## 9. Analytics Events

| Event | Properties |
|-------|------------|
| `onboarding_schedule_viewed` | `step: 4`, `timezone` |
| `timezone_changed` | `from`, `to` |
| `window_added` | `day`, `startTime`, `endTime`, `source` (manual/preset) |
| `window_edited` | `windowId`, `changes` |
| `window_deleted` | `windowId` |
| `preset_applied` | `presetIds[]` |
| `onboarding_schedule_completed` | `windowCount`, `totalHoursPerWeek`, `timezone`, `timeSpentSeconds` |
| `onboarding_schedule_skipped` | `timeSpentSeconds` |
| `onboarding_completed` | `totalTimeSeconds`, `gamesSelected`, `preferencesSet`, `hasSchedule` |

---

## 10. Edge Cases

| Scenario | Handling |
|----------|----------|
| **DST transition** | IANA tz handles automatically; UI shows current offset |
| **Overnight window (10 PM – 2 AM)** | Stored as two windows: 22:00–24:00 and 00:00–02:00 next day |
| **User in multiple timezones (travel)** | Single primary TZ; future: "Travel mode" |
| **No windows + Skip** | Schedule dimension = ⚪ No data in matching |
| **App killed during editor** | Persist draft to localStorage; restore on return |
| **Overlapping windows** | Prevent save; inline error: "Windows cannot overlap" |
| **Window < 30 min** | Prevent save; inline error: "Minimum 30 minutes" |

---

## 11. Copy Reference

### Presets
| Preset ID | Label | Days | Time |
|-----------|-------|------|------|
| `weekday_eve` | Weekday Evenings | Mon–Fri | 6 PM – 11 PM |
| `weekend_all` | Weekend All Day | Sat–Sun | 12 PM – 12 AM |
| `late_night` | Late Night | Daily | 10 PM – 2 AM |
| `early_bird` | Early Bird | Daily | 6 AM – 10 AM |

### Hints
- Timezone: "Auto-detected from your device. Tap to change."
- Visualizer: "Tap a day to adjust. Drag handles to resize."
- Presets: "Quick setup for common schedules."
- Skip: "You can add your schedule later in your profile."

---

## 12. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Show "Typical playtime" heatmap from other players in region? | Future |
| 2 | Allow "Available now" temporary status? | Future |
| 3 | Calendar sync (Google/Outlook) for reminders? | Future |
| 4 | Different schedules per game? (e.g., WoW raid nights vs Dota evenings) | Future (game-specific prefs) |

---

## 13. Next Specs (Priority Order)

1. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio (Screen 1)
2. **Home Screen** — Activity feed, connection updates, quick actions

---

## 14. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**