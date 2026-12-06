# Playfolk — Onboarding: Universal Profile UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Flow Position:** Screen 1 of 4 (entry point, before Game Selection)

---

## 1. Overview

### 1.1 Purpose
Specifies the **Universal Profile screen** — the first onboarding step where users create their universal gaming identity. This establishes the persistent identity that carries across all games.

### 1.2 Flow Context
```
WELCOME → SCREEN 1: UNIVERSAL PROFILE ← THIS SPEC
    ↓
Screen 2: Game Selection
Screen 3: Essential Preferences
Screen 4: Schedule
    ↓
DISCOVER
```

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Universal gaming identity | Single name/handle/avatar across all games |
| Progressive onboarding | Only required: name + handle; avatar/bio optional |
| Community-first voice | Friendly, welcoming, no jargon |
| Evidence over claims | Verified badges only appear after account linking (later) |

---

## 2. Screen Layout (Mobile)

### 2.1 Welcome → Universal Profile Transition

**Welcome Screen (pre-onboarding):**
```
┌────────────────────────────────────────┐
│                                        │
│                                        │
│       🎮  PLAYFOLK                     │
│                                        │
│    Find your people.                   │
│    Play your way.                      │
│                                        │
│    Your games. Your people.            │
│    Your story.                         │
│                                        │
│                                        │
│  ┌────────────────────────────────┐   │
│  │      Get Started →             │   │
│  └────────────────────────────────┘   │
│                                        │
│  By continuing, you agree to our       │
│  Terms of Service and Privacy Policy.  │
│                                        │
└────────────────────────────────────────┘
```

**Tap "Get Started" → Auth (Apple/Google/Email) → Universal Profile Screen**

### 2.2 Universal Profile Screen

```
┌────────────────────────────────────────┐
│  ✕ Close        Your Profile        1/4 │
├────────────────────────────────────────┤
│                                        │
│  This is your universal gaming         │
│  identity — it stays with you          │
│  across every game.                    │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  📸 AVATAR                     │   │
│  │                                │   │
│  │        ┌──────────┐            │   │
│  │        │          │            │   │
│  │        │   👤     │            │   │  ← Default: generated initials
│  │        │          │            │   │     on Soft Charcoal bg
│  │        └──────────┘            │   │
│  │                                │   │
│  │  [Choose Photo]                │   │
│  │  [Generate Avatar]             │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  ✏️ DISPLAY NAME               │   │  ← REQUIRED
│  │  What should people call you?  │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ Alex Stormcaller       │   │   │
│  │  └────────────────────────┘   │   │
│  │  2/30 characters               │   │
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  @ HANDLE                      │   │  ← REQUIRED, unique
│  │  Your unique @handle           │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ @alexstorm             │   │   │
│  │  └────────────────────────┘   │   │
│  │  ✓ Available                   │   │  ← Real-time check
│  │  3/20 characters               │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🌍 TIMEZONE                   │   │  ← REQUIRED (for schedule)
│  │  Auto-detected:                │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ America/New_York (EST) │   │   │
│  │  │     UTC-5              │   │   │
│  │  └────────────────────────┘   │   │
│  │  [Change]                      │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  📝 BIO (Optional)             │   │
│  │  Tell people about yourself    │   │
│  │  ┌────────────────────────┐   │   │
│  │  │ Support player who     │   │   │
│  │  │ loves coordinating     │   │   │
│  │  │ team fights...         │   │   │
│  │  └────────────────────────┘   │   │
│  │  45/200 characters             │   │
│  └────────────────────────────────┘  │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Continue →             │   │  ← Enabled when name+handle valid
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 Progress Indicator
```
Step 1: Your Profile         ● Current
Step 2: Pick Your Games      ○ Upcoming
Step 3: Playstyle & Goals    ○ Upcoming
Step 4: Schedule             ○ Upcoming
```

### 3.2 Avatar Section

**Default State:**
- 100×100px circle
- Background: Soft Charcoal `#161B22`
- Initials: First letter of each name word, Manrope Bold 36px, Mint Frost `#B7F7D4`
- Example: "Alex Stormcaller" → "AS"

**Choose Photo:**
- Opens system image picker (camera roll)
- Crop to square, compress to 512×512 max, <500KB
- Preview updates immediately

**Generate Avatar:**
- Opens **Avatar Generator Modal** (see §3.2.1)

**Avatar Generator Modal:**
```
┌────────────────────────────────────────┐
│  ← Back      Generate Avatar       ✕  │
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │        [Preview: 120px]        │   │
│  └────────────────────────────────┘   │
│                                        │
│  STYLE: [Gaming ▼]  [Abstract ▼]      │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  Background:                   │   │
│  │  ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐     │   │
│  │  │██│ │██│ │██│ │██│ │██│     │   │  ← Soft Charcoal, Mint Frost, etc.
│  │  └──┘ └──┘ └──┘ └──┘ └──┘     │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  Foreground:                   │   │
│  │  ☐ Initials    ☐ Icon    ☐ Emoji│   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  Accent Color:                 │   │
│  │  ┌──┐ ┌──┐ ┌──┐ ┌──┐          │   │
│  │  │██│ │██│ │██│ │██│          │   │  ← Mint Frost, Warm Sand, Cool Mist
│  │  └──┘ └──┘ └──┘ └──┘          │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Use This Avatar        │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

### 3.3 Display Name Field
| Spec | Value |
|------|-------|
| **Required** | Yes |
| **Min length** | 2 characters |
| **Max length** | 30 characters |
| **Allowed chars** | Unicode letters, spaces, hyphens, apostrophes |
| **Validation** | Real-time: green check / red X |
| **Error states** | "Too short (min 2)", "Too long (max 30)", "Invalid characters" |

### 3.4 Handle Field
| Spec | Value |
|------|-------|
| **Required** | Yes |
| **Min length** | 3 characters |
| **Max length** | 20 characters |
| **Allowed chars** | Lowercase a-z, 0-9, underscore (_) |
| **Format** | Must start with letter |
| **Uniqueness** | Real-time API check (debounced 300ms) |
| **Reserved** | System handles: admin, support, playfolk, mod, etc. |
| **Validation states** | Typing → Checking... → ✓ Available / ✗ Taken |

**Handle Check API:**
```yaml
GET /api/v1/handles/check?handle={handle}
Response: { available: boolean, suggestions?: string[] }
```

### 3.5 Timezone Field
| Spec | Value |
|------|-------|
| **Required** | Yes |
| **Default** | `Intl.DateTimeFormat().resolvedOptions().timeZone` |
| **Change** | Opens Timezone Selector (same as Schedule screen) |
| **Display** | "America/New_York (EST) — UTC-5" |

### 3.6 Bio Field
| Spec | Value |
|------|-------|
| **Required** | No |
| **Max length** | 200 characters |
| **Placeholder** | "Tell people about your playstyle, favorite games, what you're looking for..." |
| **Counter** | Shows "X/200" (Cool Mist → Warm Sand at 180+ → Mint Frost at 200) |

---

## 4. Validation & Continue Button

| Condition | Continue Button |
|-----------|-----------------|
| **Name invalid OR Handle invalid/unavailable** | Disabled (Cool Mist bg/text) |
| **Name valid AND Handle valid/available** | Enabled (Mint Frost bg, Soft Charcoal text) |

**Tap Disabled:** Shake + Toast "Please enter a valid name and available handle"

---

## 5. Authentication Flow (Pre-Screen 1)

```
┌────────────────────────────────────────┐
│  Welcome to Playfolk              ✕   │
├────────────────────────────────────────┤
│                                        │
│  Create your account to continue       │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🍎  Continue with Apple       │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  🌐  Continue with Google      │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  📧  Continue with Email       │   │
│  └────────────────────────────────┘   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  By continuing, you agree to our       │
│  Terms of Service and Privacy Policy.  │
│                                        │
└────────────────────────────────────────┘
```

**Auth Providers (MVP):** Apple, Google, Email/Password
**Post-Auth:** Redirect to Universal Profile screen with pre-filled email (if email auth)

---

## 6. Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| **Mobile** | Single column, stacked sections |
| **Tablet** | Centered card (max 480px), same layout |
| **Desktop** | Centered card (max 480px), side-by-side progress |

---

## 7. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Close → Avatar options → Name → Handle → Timezone → Bio → Continue |
| **Screen reader** | "Display name, required. Edit text. Alex Stormcaller. 2 of 30 characters." |
| **Handle check** | `aria-live="polite"` on availability status |
| **Avatar** | `role="img" aria-label="Your avatar. Currently showing initials A S."` |
| **Color** | Validation states have icons + text, not color-only |
| **Touch targets** | All inputs 48px height; buttons 48×48px |
| **Reduced motion** | Disable avatar generator transitions |

---

## 8. Data Model

```typescript
interface OnboardingUniversalProfile {
  userId: string;
  displayName: string;      // "Alex Stormcaller"
  handle: string;           // "@alexstorm" (stored without @)
  avatarUrl: string | null; // Generated or uploaded
  timezone: string;         // "America/New_York"
  bio: string | null;       // Optional
  authProvider: 'apple' | 'google' | 'email';
  authProviderId: string;
  step: 1;
  completedAt: ISO8601 | null;
}

// Stored in User.universalProfile
interface UniversalProfile {
  userId: string;
  displayName: string;
  handle: string;           // Unique, lowercase, no @
  avatarUrl: string | null;
  timezone: string;
  bio: string | null;
  createdAt: ISO8601;
  updatedAt: ISO8601;
}
```

---

## 9. API Contracts

```yaml
# Check Handle Availability
GET /api/v1/handles/check?handle={handle}
  Response: { available: boolean, suggestions: string[] }

# Reserve Handle (During Onboarding)
POST /api/v1/handles/reserve
  Body: { handle: string, userId: string }
  Response: { reserved: boolean, expiresAt: ISO8601 }  # 10 min TTL

# Complete Universal Profile (Step 1)
PATCH /api/v1/onboarding/{userId}
  Body:
    step: 1
    universalProfile:
      displayName: "Alex Stormcaller"
      handle: "alexstorm"
      avatarUrl: "https://cdn.playfolk.com/avatars/..."
      timezone: "America/New_York"
      bio: "Support player who loves coordinating team fights..."
  Response: { success: true, nextStep: 2, handleReserved: true }

# Upload Avatar
POST /api/v1/upload/avatar
  Body: multipart/form-data (file: image, max 500KB, 512×512)
  Response: { url: string, expiresAt: ISO8601 }  # Signed URL

# Generate Avatar (Server-side)
POST /api/v1/avatars/generate
  Body: { style: 'gaming'|'abstract', backgroundColor, foregroundType: 'initials'|'icon'|'emoji', accentColor }
  Response: { url: string }
```

---

## 10. Analytics Events

| Event | Properties |
|-------|------------|
| `onboarding_universal_profile_viewed` | `step: 1`, `authProvider` |
| `avatar_uploaded` | `source`: 'camera' | 'library' | 'generated' |
| `avatar_generated` | `style`, `backgroundColor`, `foregroundType`, `accentColor` |
| `display_name_entered` | `length`, `isValid` |
| `handle_checked` | `handle`, `available`, `suggestionsShown` |
| `handle_reserved` | `handle` |
| `timezone_selected` | `timezone`, `wasAutoDetected` |
| `bio_entered` | `length`, `hasContent` |
| `onboarding_universal_profile_completed` | `hasAvatar`, `hasBio`, `timeSpentSeconds` |
| `onboarding_universal_profile_abandoned` | `completedFields`, `timeSpentSeconds` |

---

## 11. Edge Cases

| Scenario | Handling |
|----------|----------|
| **Handle taken during reservation** | Race condition: API returns 409 → Show "Just taken! Try: @alexstorm1, @alexstorm2" |
| **Avatar upload fails** | Retry 2x → Toast "Upload failed. Try again or generate one." |
| **User closes app mid-onboarding** | Persist draft to localStorage keyed by `userId`; restore on return |
| **Email auth: unverified email** | Allow onboarding; prompt "Verify email" in Settings later |
| **Timezone auto-detect wrong** | User taps Change → Selector modal |
| **Display name with emoji** | Allow (Unicode); sanitize for storage |
| **Handle with uppercase** | Auto-lowercase; show "Handles are lowercase" hint |

---

## 12. Copy Reference

### Field Labels & Hints
| Field | Label | Hint | Placeholder |
|-------|-------|------|-------------|
| Avatar | "Avatar" | "Choose a photo or generate one" | — |
| Display Name | "Display Name" | "What should people call you?" | "Alex Stormcaller" |
| Handle | "Handle" | "Your unique @handle" | "@alexstorm" |
| Timezone | "Timezone" | "Auto-detected from your device" | — |
| Bio | "Bio (Optional)" | "Tell people about yourself" | "Support player who loves coordinating team fights..." |

### Validation Messages
| Field | Error | Success |
|-------|-------|---------|
| Display Name | "Name must be 2-30 characters" | "✓ Great name!" |
| Display Name | "Only letters, spaces, hyphens, apostrophes" | — |
| Handle | "Handle must be 3-20 characters" | "✓ Available!" |
| Handle | "Only lowercase letters, numbers, underscore" | — |
| Handle | "Must start with a letter" | — |
| Handle | "@alexstorm is taken. Try: @alexstorm1, @alexstorm_gaming" | — |
| Handle | "This handle is reserved" | — |

---

## 13. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Allow handle change later? (Once? With cooldown?) | Product |
| 2 | Display name uniqueness? (No — only handle unique) | Confirmed: No |
| 3 | Pronouns field in universal profile? | Future (Screen 3 has social vibe) |
| 4 | Age gate / COPPA compliance? | Legal/Compliance |
| 5 | Avatar moderation (auto-detect inappropriate)? | Trust & Safety |

---

## 14. Next Specs (Priority Order)

1. **Home Screen** — Activity feed, connection updates, quick actions

---

## 15. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**