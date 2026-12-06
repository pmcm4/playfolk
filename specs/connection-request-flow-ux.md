# Playfolk — Connection Request Flow UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/discover-screen-ux.md`, `specs/player-profile-screen-ux.md`

---

## 1. Overview

### 1.1 Purpose
Specifies the **mutual connection request flow** — the core social mechanic where users send, receive, accept, and decline connection requests. Based on the product principle: **"Mutual connections: Friendship requires mutual acceptance."**

### 1.2 Scope
- Sending a request (from Discover card, Player Profile, Search)
- Receiving a request (notification, Connections tab, banner)
- Accepting/Declining a request
- Request states and transitions
- Notifications (in-app, push, email)
- Post-connection: Messaging unlock

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Mutual friend acceptance | Two-sided: request → accept → connected |
| Progressive onboarding | Can connect before full profile complete |
| Evidence over claims | Request modal shows *why* compatible (dimension summary) |
| Safety | Report/Block accessible from request and connection |

---

## 2. Connection States & Transitions

```
                    ┌─────────────┐
                    │   NONE      │
                    └──────┬──────┘
                           │ Send Request
                           ▼
              ┌────────────────────────┐
              │  PENDING_OUTGOING      │  ───→ Cancel Request ──→ NONE
              │  (you sent)            │
              └───────────┬────────────┘
                          │ Recipient Accepts
                          ▼
              ┌────────────────────────┐
              │    CONNECTED           │  ◄──┐
              │  (mutual friends)      │     │ Remove Connection
              └───────────┬────────────┘     │
                          │                  │
              ┌───────────┴───────────┐     │
              ▼                       ▼     │
       ┌─────────────┐         ┌─────────────┐
       │  BLOCKED    │         │   REMOVED   │
       └─────────────┘         └──────┬──────┘
                                      │
                                      └──────────────────→ NONE
```

**Incoming Request States (Recipient View):**
```
NONE → PENDING_INCOMING → (Accept) → CONNECTED
                    │
                    └─→ (Decline) → NONE
                    └─→ (Ignore) → expires in 30 days → NONE
```

---

## 3. Sending a Request

### 3.1 Entry Points
| Source | Trigger | Context Available |
|--------|---------|-------------------|
| Discover Card | Tap `+ Connect` | Player preview, compatibility summary |
| Player Profile | Tap `+ Connect` (Hero) | Full profile, full compatibility breakdown |
| Search Result | Tap `+ Connect` | Player preview, compatibility summary |
| Player Profile (Incoming) | Tap `Accept` | Full profile, full compatibility breakdown |

### 3.2 Request Modal (Send Flow)

```
┌────────────────────────────────────────┐
│  Send Connection Request          ✕    │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👤 Alex "Stormcaller"         │   │
│  │  @alexstorm                    │   │
│  │  Compatibility: ●●●○○ 62%      │   │
│  └────────────────────────────────┘   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  Add a note (optional)                 │
│  ┌────────────────────────────────┐   │
│  │ "Hey! Saw we both main Dota 2  │   │
│  │  and play weeknights. Want to  │   │
│  │  queue sometime?"              │   │
│  └────────────────────────────────┘   │
│  200 characters remaining              │
│                                        │
│  ────────────────────────────────────  │
│  They'll see your:                     │
│  ☑ Universal profile (name, bio)       │
│  ☑ Game profiles (Dota 2, WoW)         │
│  ☑ Compatibility breakdown             │
│                                        │
│  ┌────────────────────────────────┐   │
│  │       Send Request             │   │  ← Primary, Mint Frost
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

**Modal Rules:**
- Note: Optional, max 200 chars, plain text
- "They'll see your..." section: Dynamic based on sender's privacy settings
- Send button: Disabled until API responds (prevent double-submit)
- On success: Modal closes → Toast "Request sent!" → Origin button updates to "Requested"

### 3.3 Origin Button Updates (Optimistic UI)

| Origin | Before | After Success | After Error |
|--------|--------|---------------|-------------|
| Discover Card | `+ Connect` | `Requested` (disabled, Cool Mist) | Shake + "Failed" toast |
| Player Profile Hero | `+ Connect` | `Requested` (disabled) | Inline error |
| Search Result | `+ Connect` | `Requested` | Shake + toast |

---

## 4. Receiving a Request

### 4.1 Notification Channels

| Channel | Trigger | Content | Action |
|---------|---------|---------|--------|
| **In-App Badge** | Request received | Connections tab: red dot + count | Navigate to Connections → Requests |
| **Push Notification** | App backgrounded | "Alex Stormcaller wants to connect — 62% compatible" | Deep link to Request Detail |
| **Email** | Push disabled / 24h unread | "You have a new connection request on Playfolk" | Link to web/app |
| **In-App Banner** | App foregrounded | Top banner: "New request from Alex" | Tap → Request Detail |

**Push Notification Payload:**
```json
{
  "title": "New Connection Request",
  "body": "Alex Stormcaller wants to connect — 62% compatible",
  "data": { "type": "connection_request", "requestId": "conn_abc123", "senderId": "user_xyz" },
  "category": "CONNECTION_REQUEST"
}
```

### 4.2 Connections Tab — Requests Section

```
┌────────────────────────────────────────┐
│  CONNECTIONS                    [⋮]    │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  INCOMING REQUESTS (3)         │   │
│  │  ────────────────────────────  │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ 👤 Alex "Stormcaller"    │  │   │
│  │  │ @alexstorm               │  │   │
│  │  │ 62% compatible · 2h ago  │  │   │
│  │  │ "Hey! Saw we both main..."│  │   │
│  │  │ ──────────────────────── │  │   │
│  │  │ [Accept] [Decline]       │  │   │
│  │  └──────────────────────────┘  │   │
│  │                                │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ 👤 Jamie "HealerMain"    │  │   │
│  │  │ @jamieheals              │  │   │
│  │  │ 78% compatible · 1d ago  │  │   │
│  │  │ [Accept] [Decline]       │  │   │
│  │  └──────────────────────────┘  │   │
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  OUTGOING REQUESTS (1)         │   │
│  │  ────────────────────────────  │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │ 👤 Casey "TankLord"      │  │   │
│  │  │ @caseytank               │  │   │
│  │  │ Sent 3h ago · Pending    │  │   │
│  │  │ ──────────────────────── │  │   │
│  │  │ [Cancel Request]         │  │   │
│  │  └──────────────────────────┘  │   │
│  └────────────────────────────────┘  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  YOUR CONNECTIONS (12)         │   │
│  │  ────────────────────────────  │   │
│  │  [List of connected players]   │   │
│  └────────────────────────────────┘  │
└────────────────────────────────────────┘
```

**Request Card (Incoming):**
- Sender avatar (48×48), name, handle
- Compatibility: ●●●○○ 62% (Mint Frost)
- Time received: Relative ("2h ago", "Yesterday", "3d ago")
- Note preview (1 line, truncated)
- **Accept** (Primary, Mint Frost) / **Decline** (Ghost, Soft Charcoal)

**Request Card (Outgoing):**
- Recipient avatar, name, handle
- "Sent X ago · Pending"
- **Cancel Request** (Ghost, destructive red on hover)

### 4.3 Request Detail Screen (Tap Incoming Request)

```
┌────────────────────────────────────────┐
│  ← Back          Connection Request  ⋮ │
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👤 Alex "Stormcaller"         │   │
│  │  @alexstorm                    │   │
│  │  🟢 Online · NA East           │   │
│  │  ────────────────────────────  │   │
│  │  Compatibility: ●●●○○ 62%      │   │
│  │  [View Full Breakdown ▼]       │   │
│  │  ────────────────────────────  │   │
│  │  Note: "Hey! Saw we both main  │   │
│  │  Dota 2 and play weeknights.   │   │
│  │  Want to queue sometime?"      │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  They'll see your profile:     │   │
│  │  ☑ Universal profile           │   │
│  │  ☑ Dota 2 (Ancient 5)          │   │
│  │  ☑ WoW (Mythic+ 2,487)         │   │
│  │  ☐ FFXIV (not linked)          │   │
│  └────────────────────────────────┘   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │
│  │         Accept                  │   │  ← Primary, Mint Frost
│  └────────────────────────────────┘   │
│  ┌────────────────────────────────┐   │
│  │         Decline                 │   │  ← Ghost
│  └────────────────────────────────┘   │
│                                        │
│  [Report / Block]                     │  ← Text link, bottom
│                                        │
└────────────────────────────────────────┘
```

**Accept Flow:**
1. Tap Accept → Optimistic: Button shows "Connecting..." (spinner)
2. POST `/api/v1/connections/{id}/accept`
3. Success → Toast "You're now connected!" → Navigate to Messaging (new thread) OR stay on Profile with "Message" button active
4. Error → "Failed to accept. Try again." → Button re-enables

**Decline Flow:**
1. Tap Decline → Confirmation modal: "Decline request from Alex? They won't be notified."
2. Confirm → POST `/api/v1/connections/{id}/decline`
3. Success → Request removed from list → Toast "Request declined"

---

## 5. Connected State (Post-Accept)

### 5.1 Immediate Feedback
```
┌────────────────────────────────────────┐
│  ✓  You're now connected with Alex!   │  ← Toast (auto-dismiss 3s)
│     [Message Now]                     │
└────────────────────────────────────────┘
```

### 5.2 Profile Updates
| Location | Before | After |
|----------|--------|-------|
| Discover Card | `+ Connect` | `Message` (Primary, Mint Frost) |
| Player Profile Hero | `+ Connect` / `Requested` | `Message` (Primary) + `Remove` (Ghost) |
| Connections Tab | In Incoming/Outgoing | Moves to "Your Connections" |
| Search Result | `+ Connect` | `Message` |

### 5.3 Messaging Unlock
- **Only connected users can message** (product principle)
- Tap `Message` → Opens Direct Messaging screen with new/pre-existing thread
- Pre-fill: "Hey! Thanks for accepting. When are you free to play?"

---

## 6. Request Expiration & Cleanup

| Scenario | Behavior |
|----------|----------|
| **Incoming request unanswered 30 days** | Auto-expires → NONE. Sender sees "Expired" in Outgoing. Recipient no longer sees it. |
| **Outgoing request unanswered 30 days** | Auto-expires → NONE. Sender can re-send. |
| **Sender deletes account** | Request removed → NONE. |
| **Recipient blocks sender** | Request auto-declined → NONE. Sender sees "Unable to connect." |
| **Either user removes connection** | CONNECTED → NONE. Both users see each other as "Remove Connection" → NONE. |

---

## 7. Safety & Moderation

### 7.1 Report/Block from Request

**Locations:**
- Request Detail screen: [Report / Block] link
- Connected Profile: [⋮ More] → [Report / Block]
- Messaging: [⋮] → [Report / Block]

**Report Modal:**
```
┌────────────────────────────────────────┐
│  Report Alex Stormcaller            ✕  │
│  ────────────────────────────────────  │
│                                        │
│  Reason:                               │
│  ○ Harassment or abuse                 │
│  ○ Inappropriate content               │
│  ○ Spam or scam                        │
│  ○ Impersonation                       │
│  ○ Cheating / unfair play              │
│  ○ Other                               │
│                                        │
│  Details (optional):                   │
│  ┌────────────────────────────────┐   │
│  │                                │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  [Block]    [Submit Report]    │   │
│  └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

**Block Action:**
- Immediate: Connection severed (if connected), request removed, mutual profile hiding
- Blocked user cannot: Send requests, Message, See profile, Appear in Discover
- Block list: Settings → Privacy → Blocked Users (manage/unblock)

---

## 8. Notifications Specification

### 8.1 In-App Notification Center (Bell Icon)

```
┌────────────────────────────────────────┐
│  NOTIFICATIONS                  [All]  │
│  ────────────────────────────────────  │
│                                        │
│  🔔 Alex Stormcaller accepted your    │
│     connection request — You're now   │
│     connected!                    2m  │
│                                        │
│  🔔 Jamie HealerMain sent you a       │
│     connection request — 78%          │
│     compatible                     1h  │
│                                        │
│  💬 Alex Stormcaller: "Hey! Ready    │
│     for Dota tonight?"              5m  │
│                                        │
└────────────────────────────────────────┘
```

**Notification Types:**
| Type | Icon | Priority | Deep Link |
|------|------|----------|-----------|
| `connection_request_received` | 🔔 | High | Request Detail |
| `connection_request_accepted` | ✅ | High | Messaging / Profile |
| `connection_request_declined` | ❌ | Low | Connections |
| `connection_request_expired` | ⏱️ | Low | Connections |
| `message_received` | 💬 | High | Messaging |
| `connection_removed` | 👤 | Medium | Profile |

### 8.2 Push Notification Rules
| Event | Send Push If | Template |
|-------|--------------|----------|
| Request received | App backgrounded > 30s | "{Name} wants to connect — {X}% compatible" |
| Request accepted | App backgrounded > 30s | "You're now connected with {Name}! 🎮" |
| Message received | Not in Messaging screen | "{Name}: {Preview}" |
| Request expired | Never | (In-app only) |

---

## 9. API Contracts

```yaml
# Send Request
POST /api/v1/connections/request
  Body: { targetPlayerId: string, note?: string }
  Response: { connectionId: string, status: 'pending', createdAt: ISO8601 }

# Accept Request
POST /api/v1/connections/{connectionId}/accept
  Response: { connectionId: string, status: 'connected', acceptedAt: ISO8601 }

# Decline Request
POST /api/v1/connections/{connectionId}/decline
  Response: { connectionId: string, status: 'declined', declinedAt: ISO8601 }

# Cancel Outgoing Request
DELETE /api/v1/connections/{connectionId}
  Response: 204

# Remove Connection (mutual)
DELETE /api/v1/connections/{connectionId}
  Response: 204

# List Connections (with pagination)
GET /api/v1/connections
  Query:
    status: 'incoming' | 'outgoing' | 'connected' | 'all'
    limit: integer (default 20)
    cursor: string
  Response:
    connections: Connection[]
    nextCursor: string | null

# Connection Object
Connection:
  connectionId: string
  status: 'pending' | 'connected' | 'declined' | 'expired'
  direction: 'incoming' | 'outgoing'
  otherPlayer: PlayerPreview
  compatibility: CompatibilitySummary
  note: string | null
  createdAt: ISO8601
  updatedAt: ISO8601
  expiresAt: ISO8601 | null  # 30 days from createdAt for pending
```

---

## 10. Edge Cases & Error Handling

| Scenario | Handling |
|----------|----------|
| **Duplicate request** (already pending) | API returns 409 → Show "Request already sent" toast |
| **Already connected** | API returns 409 → Button shows "Message" |
| **Self-request** | Client prevents; API returns 400 |
| **Blocked user** | API returns 403 → "Unable to connect" toast |
| **Rate limited** (5 req/min) | API returns 429 → "Slow down. Try again in 30s." |
| **Network error** | Optimistic UI rolls back → "Connection failed. Retry?" |
| **Request expired during accept** | API returns 410 → "Request expired" → Remove from list |

---

## 11. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Modal: Close → Note input → Send / Cancel |
| **Screen reader** | "Connection request from Alex Stormcaller, 62% compatible. Button: Accept. Button: Decline." |
| **Live region** | Toast announcements: `aria-live="polite"` |
| **Color** | Status badges have text labels (not color-only) |
| **Touch targets** | All buttons ≥ 48×48px |
| **Keyboard** | Enter/Space on Accept/Decline; Escape closes modal |

---

## 12. Analytics Events

| Event | Properties |
|-------|------------|
| `connection_request_sent` | `targetPlayerId`, `source` (discover_card, profile, search), `hasNote`, `compatibilityScore` |
| `connection_request_received` | `senderPlayerId`, `compatibilityScore` |
| `connection_request_accepted` | `connectionId`, `timeToAccept` (seconds), `source` (push, in_app, email) |
| `connection_request_declined` | `connectionId`, `timeToDecline` |
| `connection_request_cancelled` | `connectionId`, `timePending` |
| `connection_request_expired` | `connectionId`, `direction` (incoming/outgoing) |
| `connection_removed` | `connectionId`, `initiator` (me/other) |
| `connection_blocked` | `targetPlayerId`, `reason` |

---

## 13. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Request expiration: 30 days or 14 days? | Product |
| 2 | Max outgoing requests per day? (Anti-spam) | Trust & Safety |
| 3 | Show mutual connections count on request? ("3 mutual connections") | Product |
| 4 | Auto-accept option for "Low risk" users? | Product |
| 5 | Connection suggestions: "You're both connected to X" | Future iteration |

---

## 14. Next Specs (Priority Order)

1. **Direct Messaging** — Chat UI, play coordination, voice placeholder
2. **Game Selection (Onboarding)** — Multi-game picker with launch game highlighting
3. **Essential Preferences (Onboarding)** — Playstyle, schedule, goal, social vibe
4. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio
5. **Home Screen** — Activity feed, connection updates, quick actions

---

## 15. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**