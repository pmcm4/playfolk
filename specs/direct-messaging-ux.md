# Playfolk — Direct Messaging UX Specification

**Version:** 1.0  
**Date:** 6 December 2026  
**Status:** Draft for Review  
**Author:** Claude (AI Collaborator)  
**Depends on:** `specs/connection-request-flow-ux.md`

---

## 1. Overview

### 1.1 Purpose
Specifies the **Direct Messaging (DM) experience** — the coordination layer where connected players arrange play sessions, share voice links, and maintain ongoing communication. This completes the core loop: **Discover → Profile → Connect → Message → Play → Return/Reconnect**.

### 1.2 Scope
- Message thread list (Conversations screen)
- Individual thread view (Chat screen)
- Message composition, sending, states
- Play coordination features (schedule, voice, game invites)
- Rich content: game links, voice invites, schedule picks
- Notifications & push
- Search, archive, mute, block

### 1.3 Key Product Decisions Applied
| Decision | Application |
|----------|-------------|
| Mutual connections required to message | Thread list only shows connected users |
| Progressive onboarding | Can message before full profile complete |
| Community-first, supportive voice | No read receipts pressure; "Typing..." optional |
| Evidence over claims | Game context chips show verified stats in-thread |

---

## 2. Screen Hierarchy & Navigation

```
Connections Tab → MESSAGES (Thread List) → CHAT (Thread) → Play Coordination
                                    ↓
                              [Home] [Discover] [Connections] [Messages●] [Profile]
```

---

## 3. Messages Screen — Thread List

### 3.1 Layout (Mobile)
```
┌────────────────────────────────────────┐
│  Messages                        🔍    │  ← Top bar
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👤 Alex "Stormcaller"         │   │
│  │  @alexstorm                    │   │
│  │  "Ready for Dota tonight?"     │   │
│  │  ────────────────────────────  │   │
│  │  5m        ● 2                 │   │  ← Time, Unread badge
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👤 Jamie "HealerMain"         │   │
│  │  @jamieheals                   │   │
│  │  🎮 WoM+ key this week?        │   │
│  │  ────────────────────────────  │   │
│  │  2h                                │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │
│  │  👤 Casey "TankLord"           │   │
│  │  @caseytank                    │   │
│  │  [Voice: Discord] Join?        │   │  ← Rich content preview
│  │  ────────────────────────────  │   │
│  │  Yesterday                       │   │
│  └────────────────────────────────┘   │
│                                        │
│  [Empty State if no conversations]    │
│                                        │
└────────────────────────────────────────┘
```

### 3.2 Thread List Item Anatomy

| Element | Spec |
|---------|------|
| **Avatar** | 48×48px, rounded square (8px), online indicator (8px Mint Frost dot) |
| **Name + Handle** | Manrope SemiBold 15px + Nunito Sans 13px Cool Mist |
| **Preview** | Last message text (1 line, truncate), or rich content label |
| **Timestamp** | Relative: "5m", "2h", "Yesterday", "Mon", "Jan 15" |
| **Unread Badge** | Mint Frost circle, white count (max "9+") |
| **Mute Icon** | Bell-slash (Cool Mist) if muted |
| **Pin Icon** | Pin (Mint Frost) if pinned |

### 3.3 Rich Content Previews (In Thread List)

| Content Type | Preview Format |
|--------------|----------------|
| **Text** | First 60 chars of message |
| **Voice Invite** | `🎙️ [Voice: Discord] Join voice channel` |
| **Schedule Pick** | `📅 [Schedule] Fri 7pm · Sat 2pm · Sun 10am` |
| **Game Invite** | `🎮 [Dota 2] Party invite · Ancient 5` |
| **Link** | `🔗 [Link] stratz.com/matches/12345` |
| **Image** | `🖼️ [Image]` |
| **System** | `ℹ️ You're now connected!` |

### 3.4 Thread List Interactions

| Interaction | Action |
|-------------|--------|
| **Tap thread** | Open Chat screen |
| **Long press** | Context menu: Pin, Mute, Archive, Block, Delete |
| **Swipe left** | Reveal: [Mute] [Archive] [Delete] |
| **Swipe right** | Mark unread / Pin |
| **Pull to refresh** | Sync new messages |
| **Search 🔍** | Filter threads by name, handle, message content |

### 3.5 Empty State
```
┌────────────────────────────────────────┐
│                                        │
│       💬                               │
│                                        │
│   No conversations yet                 │
│                                        │
│   Connect with players in Discover     │
│   to start messaging.                  │
│                                        │
│   ┌────────────────────────────┐       │
│  │     Go to Discover →       │       │
│  └────────────────────────────┘       │
│                                        │
└────────────────────────────────────────┘
```

---

## 4. Chat Screen — Individual Thread

### 4.1 Layout (Mobile)
```
┌────────────────────────────────────────┐
│  ← Back    Alex "Stormcaller"    ⋮ More │  ← Top bar
├────────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │  ← Date separator
│  │         TODAY                  │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │  ← Incoming message
│  │ 👤          "Hey! Ready for    │   │
│  │     Dota tonight?"             │   │
│  │                          7:32p │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │  ← Outgoing message
│  │                    "Yep! Queue │   │
│  │                     at 8?"     │   │
│  │                    ✓✓ 7:33p   │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │  ← Rich content: Voice invite
│  │ 🎙️  Voice Invite              │   │
│  │     Discord · General          │   │
│  │     [Join]                     │   │
│  │                          7:34p │   │
│  └────────────────────────────────┘   │
│                                        │
│  ┌────────────────────────────────┐   │  ← Rich content: Schedule pick
│  │ 📅  Schedule Pick              │   │
│  │     Fri 8pm · Sat 2pm · Sun 10a│   │
│  │     [Confirm Fri 8pm]          │   │
│  │                          7:35p │   │
│  └────────────────────────────────┘   │
│                                        │
│  ────────────────────────────────────  │
│                                        │
│  ┌────────────────────────────────┐   │  ← Composer (fixed bottom)
│  │ 🎮  🎙️  📅  🎁  📎  Type...   │   │
│  │                    [Send ▸]    │   │
│  └────────────────────────────────┘   │
└────────────────────────────────────────┘
```

### 4.2 Top Bar
| Element | Behavior |
|---------|----------|
| **Back** | Returns to Thread List |
| **Name** | Tap → Player Profile (read-only view) |
| **More ⋮** | Bottom sheet: [Voice Call], [Game Invite], [Schedule Pick], [Mute], [Block], [Clear History], [Report] |

### 4.3 Message Bubbles

#### 4.3.1 Incoming (Other Player)
```
┌────────────────────────────────────────┐
│ 👤  "Message text here..."             │
│                              7:32 PM   │
└────────────────────────────────────────┘
```
- Aligned left, max 75% width
- Background: Soft Charcoal `#161B22` (slightly lighter than screen bg)
- Avatar: 32×32px (only on first message in sequence)
- Timestamp: Nunito Sans 11px, Cool Mist

#### 4.3.2 Outgoing (Current User)
```
┌────────────────────────────────────────┐
│  "Message text here..."              ✓✓│
│                         7:33 PM        │
└────────────────────────────────────────┘
```
- Aligned right, max 75% width
- Background: Mint Frost `#B7F7D4` (20% opacity) / Soft Charcoal text
- Status: ✓ (sent) → ✓✓ (delivered) → 👁 (read, optional)
- No avatar

#### 4.3.3 Message Sequence Grouping
- Consecutive messages from same sender within 5 min → single bubble group
- Only first shows avatar (incoming) / timestamp on last only
- 5+ min gap → new group with date separator

### 4.4 Rich Content Messages

#### Voice Invite
```
┌────────────────────────────────────────┐
│ 🎙️  Voice Invite                      │
│     Discord · General                  │
│     Expires in 24h                     │
│     ┌────────────────────────────┐    │
│     │         Join Voice         │    │  ← Mint Frost button
│     └────────────────────────────┘    │
│                              7:34 PM   │
└────────────────────────────────────────┘
```
- Platform: Discord / TeamSpeak / In-app (future)
- Join → Deep link to Discord / opens in-app WebRTC (future)
- Sender can set expiry (1h, 24h, 7d, never)

#### Schedule Pick
```
┌────────────────────────────────────────┐
│ 📅  Schedule Pick                       │
│     Fri 8pm · Sat 2pm · Sun 10am       │
│     ┌─────────────┐ ┌─────────────┐   │
│     │ Confirm Fri │ │  Propose    │   │
│     │    8pm      │ │  Other Time │   │
│     └─────────────┘ └─────────────┘   │
│     2/3 confirmed                      │
│                              7:35 PM   │
└────────────────────────────────────────┘
```
- Sender proposes 1–5 time slots (timezone-aware)
- Recipients tap to confirm → Shows "X/Y confirmed"
- Confirmed slot → Highlighted, auto-adds to both calendars (future)

#### Game Invite
```
┌────────────────────────────────────────┐
│ 🎮  Dota 2 Party Invite                │
│     Ancient 5 · Ranked Roles           │
│     2/5 players · Need 3 more          │
│     ┌────────────────────────────┐    │
│     │       Join Party           │    │
│     └────────────────────────────┘    │
│                              7:36 PM   │
└────────────────────────────────────────┘
```
- Game-specific: Dota 2 (party), WoW (group), FFXIV (party)
- Shows current composition, needed roles
- Join → Opens game client via URL scheme / copies invite code

#### Link Preview
```
┌────────────────────────────────────────┐
│ 🔗  stratz.com/matches/123456789       │
│     "Match 123456789 - Ancient 5"      │
│     [Open]                             │
│                              7:37 PM   │
└────────────────────────────────────────┘
```
- Auto-fetch Open Graph / Twitter Card
- Gaming domains allowlisted: stratz, dotabuff, opendota, raider.io, warcraftlogs, fflogs, xivapi

---

## 5. Message Composer

### 5.1 Layout (Fixed Bottom)
```
┌────────────────────────────────────────┐
│ 🎮  🎙️  📅  🎁  📎  ┌─────────────┐  │
│                  │  Type a     │  │  │
│                  │  message... │  │  │
│                  └─────────────┘  │  │
│                         [Send ▸]    │  │
└────────────────────────────────────────┘
```

### 5.2 Composer Tools (Left to Right)

| Icon | Tool | Action |
|------|------|--------|
| 🎮 | **Game Invite** | Bottom sheet: Select game → Create invite → Send as rich message |
| 🎙️ | **Voice Invite** | Bottom sheet: Platform (Discord/TS/In-app) → Channel → Expiry → Send |
| 📅 | **Schedule Pick** | Bottom sheet: Date/time picker (multi-select) → Timezone → Send |
| 🎁 | **Gift/Emoji** | Emoji picker + Playfolk stickers (future) |
| 📎 | **Attach** | Image, File, Link (paste auto-detects) |

### 5.3 Composer Behavior
- **Text input**: Expands to 5 lines max, then scrolls
- **Send button**: Disabled when empty; Mint Frost when active
- **Enter key**: Send (Shift+Enter = new line)
- **Paste link**: Auto-converts to Link Preview (shows preview above composer, confirm to send)
- **Paste image**: Uploads → Shows thumbnail in composer → Send as image message
- **@mention**: Not in MVP (no group chats)

### 5.4 Message States (Outgoing)
| State | Indicator | Retry |
|-------|-----------|-------|
| **Sending** | Spinner (Mint Frost) | Auto-retry |
| **Sent** | ✓ (Cool Mist) | — |
| **Delivered** | ✓✓ (Cool Mist) | — |
| **Read** | 👁 (Mint Frost, optional) | — |
| **Failed** | ⚠️ (Warm Sand) + "Failed to send. Tap to retry." | Tap bubble → Retry |

---

## 6. Play Coordination Features (Core Differentiator)

### 6.1 Voice Invite Flow
```
Sender                          Recipient
  │                                 │
  ├─ Tap 🎙️ → Select platform ────►│
  │   (Discord/TS/Custom)           │
  ├─ Set channel + expiry ─────────►│
  ├─ Send rich message ────────────►│  Receive: Voice Invite card
  │                                 ├─ Tap [Join] → Deep link
  │                                 │   (Discord: discord.gg/xxx)
  │                                 │   (Custom: playfolk://voice/xxx)
  │                                 │
  │  "Joined" status update ◄──────┤  (Optional: presence webhook)
```

### 6.2 Schedule Pick Flow
```
Sender                          Recipient(s)
  │                                 │
  ├─ Tap 📅 → Pick slots ──────────►│
  │   (Timezone-aware, multi-select)│
  ├─ Send ─────────────────────────►│  Receive: Schedule Pick card
  │                                 ├─ Tap [Confirm Fri 8pm]
  │                                 │   → Updates card: "2/3 confirmed"
  │                                 │
  │  Real-time confirmation ◄──────┤  (WebSocket / polling)
  │                                 │
  │  All confirmed → Auto-remind ───►│  (24h before, 1h before)
```

### 6.3 Game Invite Flow
```
Sender                          Recipient
  │                                 │
  ├─ Tap 🎮 → Select game ─────────►│
  │   (Dota 2/WoW/FFXIV)            │
  ├─ Fill details ─────────────────►│
  │   (Mode, roles needed, note)    │
  ├─ Send ─────────────────────────►│  Receive: Game Invite card
  │                                 ├─ Tap [Join Party]
  │                                 │   → Opens game client
  │                                 │     (steam://joinlobby/...)
  │                                 │
  │  Party update ◄────────────────┤  (Game API webhook, future)
```

---

## 7. Notifications

### 7.1 Push Notification Rules
| Event | Condition | Template |
|-------|-----------|----------|
| **New message** | Not in Chat screen | "{Name}: {Preview}" |
| **Voice invite** | App backgrounded | "{Name} invited you to voice ({Platform})" |
| **Schedule pick** | App backgrounded | "{Name} proposed times: {Slot1}, {Slot2}..." |
| **Game invite** | App backgrounded | "{Name} invited you to {Game} ({Mode})" |
| **Mention** | Future (group chats) | — |

**Payload:**
```json
{
  "title": "New Message",
  "body": "Alex: Ready for Dota tonight?",
  "data": { "type": "message", "threadId": "thread_abc", "senderId": "user_xyz" },
  "category": "MESSAGE",
  "thread-id": "thread_abc"
}
```

### 7.2 In-App Badge
- **Messages tab**: Total unread count across all threads
- **Thread list**: Per-thread unread badge
- **Chat screen**: Clears unread on open (mark-read API call)

---

## 8. Thread Management

### 8.1 Context Menu (Long Press / Swipe)
```
┌────────────────────────────────────────┐
│  Thread Actions                   ✕    │
│  ────────────────────────────────────  │
│                                        │
│  📌 Pin to top                         │
│  🔕 Mute notifications                 │
│  📦 Archive                            │
│  🗑️ Delete conversation               │
│  🚫 Block user                         │
│                                        │
└────────────────────────────────────────┘
```

| Action | Effect |
|--------|--------|
| **Pin** | Thread moves to top, pin icon shows (max 5 pinned) |
| **Mute** | No push/in-app notifications; badge still updates |
| **Archive** | Hidden from main list; accessible via "Archived" filter |
| **Delete** | Local only (other user still has history); "Delete for me" |
| **Block** | Severs connection, hides thread, prevents new messages |

### 8.2 Search
- **Scope**: All messages (text, links, rich content labels)
- **Filters**: Date range, Sender (Me/Other), Content type (Text/Voice/Schedule/Game/Link/Image)
- **Results**: Grouped by thread, highlighted matches, tap → scrolls to message

---

## 9. Data Model

```typescript
interface MessageThread {
  threadId: string;
  participants: [string, string];  // Exactly 2 (MVP)
  lastMessage: MessagePreview;
  unreadCount: number;
  isPinned: boolean;
  isMuted: boolean;
  isArchived: boolean;
  updatedAt: ISO8601;
  createdAt: ISO8601;
}

interface MessagePreview {
  type: 'text' | 'voice_invite' | 'schedule_pick' | 'game_invite' | 'link' | 'image' | 'system';
  text: string;           // For text: content. For rich: label.
  senderId: string;
  sentAt: ISO8601;
  status: 'sent' | 'delivered' | 'read' | 'failed';
}

interface Message {
  messageId: string;
  threadId: string;
  senderId: string;
  type: MessageType;
  content: MessageContent;
  status: 'sending' | 'sent' | 'delivered' | 'read' | 'failed';
  sentAt: ISO8601;
  deliveredAt: ISO8601 | null;
  readAt: ISO8601 | null;
  editedAt: ISO8601 | null;
  replyTo: string | null;  // Future: reply threading
}

type MessageType = 'text' | 'voice_invite' | 'schedule_pick' | 'game_invite' | 'link' | 'image' | 'system';

interface TextContent { type: 'text'; text: string; }
interface VoiceInviteContent { type: 'voice_invite'; platform: 'discord' | 'teamspeak' | 'custom'; channelUrl: string; channelName: string; expiresAt: ISO8601 | null; }
interface SchedulePickContent { type: 'schedule_pick'; slots: ScheduleSlot[]; confirmations: Record<string, string>; }  // userId -> slotId
interface ScheduleSlot { slotId: string; start: ISO8601; end: ISO8601; label: string; }
interface GameInviteContent { type: 'game_invite'; gameId: 'dota2' | 'wow' | 'ffxiv'; mode: string; rolesNeeded: string[]; partyUrl: string; note?: string; }
interface LinkContent { type: 'link'; url: string; title: string; description: string; imageUrl: string; domain: string; }
interface ImageContent { type: 'image'; url: string; width: number; height: number; thumbnailUrl: string; }
interface SystemContent { type: 'system'; event: 'connection_accepted' | 'connection_removed' | 'user_blocked'; }

type MessageContent = TextContent | VoiceInviteContent | SchedulePickContent | GameInviteContent | LinkContent | ImageContent | SystemContent;
```

---

## 10. API Contracts

```yaml
# List Threads
GET /api/v1/messages/threads
  Query:
    status: 'active' | 'archived' | 'all'
    limit: integer (default 50)
    cursor: string
  Response:
    threads: MessageThread[]
    nextCursor: string | null
    totalUnread: integer

# Get Thread Messages
GET /api/v1/messages/threads/{threadId}
  Query:
    before: ISO8601 (pagination)
    limit: integer (default 50)
  Response:
    messages: Message[]
    hasMore: boolean

# Send Message
POST /api/v1/messages/threads/{threadId}
  Body: { type: MessageType, content: MessageContent, replyTo?: string }
  Response: { messageId: string, sentAt: ISO8601 }

# Mark Read
POST /api/v1/messages/threads/{threadId}/read
  Body: { lastReadMessageId: string }
  Response: 204

# Thread Actions
POST /api/v1/messages/threads/{threadId}/pin
POST /api/v1/messages/threads/{threadId}/mute
POST /api/v1/messages/threads/{threadId}/archive
DELETE /api/v1/messages/threads/{threadId}  # Delete for me

# Search
GET /api/v1/messages/search
  Query:
    q: string
    threadId?: string
    type?: MessageType
    fromDate?: ISO8601
    toDate?: ISO8601
    limit: integer
  Response:
    results: SearchResult[]
    
SearchResult:
  threadId: string
  threadName: string
  messages: Message[]  # Matching messages with context
```

---

## 11. Real-Time (WebSocket)

### 11.1 Connection
```
WS /api/v1/messages/ws?token={jwt}
```

### 11.2 Events
| Event | Direction | Payload |
|-------|-----------|---------|
| `message.new` | Server → Client | `{ threadId, message: Message }` |
| `message.status` | Server → Client | `{ messageId, status: 'delivered'|'read' }` |
| `message.edit` | Server → Client | `{ messageId, content, editedAt }` |
| `message.delete` | Server → Client | `{ messageId }` |
| `thread.update` | Server → Client | `{ threadId, unreadCount, lastMessage }` |
| `schedule.confirm` | Server → Client | `{ threadId, schedulePickId, slotId, userId }` |
| `voice.join` | Server → Client | `{ threadId, voiceInviteId, userId }` |
| `typing.start` | Client ↔ Server | `{ threadId, userId }` |
| `typing.stop` | Client ↔ Server | `{ threadId, userId }` |

### 11.3 Typing Indicator (Optional)
- Show "Alex is typing..." after 500ms of typing
- Hide after 3s of inactivity or message sent
- Respect `prefers-reduced-motion` and mute settings

---

## 12. Responsive Behavior

| Breakpoint | Thread List | Chat Screen |
|------------|-------------|-------------|
| **Mobile** | Full width | Full width |
| **Tablet** | Left sidebar (35%) | Right detail (65%) |
| **Desktop** | Left sidebar (30%) | Right detail (70%) |
| **Wide** | Left sidebar (25%) | Right detail (75%) |

**Tablet/Desktop Split View:**
```
┌─────────────────────┬─────────────────────────────────────┐
│ THREAD LIST         │  CHAT DETAIL                        │
│ (sticky, scrollable)│  (scrollable, composer fixed bottom)│
│                     │                                     │
│ [Pinned]            │  ← Back   Alex Stormcaller    ⋮     │
│ 👤 Alex      2      │                                     │
│ 👤 Jamie             │  [Messages...]                      │
│ 👤 Casey             │                                     │
│                     │  [Composer]                          │
│ [Archived]          │                                     │
└─────────────────────┴─────────────────────────────────────┘
```

---

## 13. Accessibility

| Requirement | Spec |
|-------------|------|
| **Focus order** | Thread list → Thread → Composer input → Send → Tools |
| **Screen reader** | "Message from Alex, 7:32 PM. Ready for Dota tonight." |
| **Live region** | New messages: `aria-live="polite"` on message container |
| **Color** | Status icons have text labels (✓ = "Sent", ✓✓ = "Delivered") |
| **Touch targets** | Composer tools 48×48px; message bubbles full-width tap |
| **Keyboard** | Enter=Send, Shift+Enter=Newline, Escape=Blur input |
| **Reduced motion** | Disable typing indicator animation, message slide-in |

---

## 14. Analytics Events

| Event | Properties |
|-------|------------|
| `message_sent` | `threadId`, `type`, `hasRichContent`, `charCount` |
| `message_received` | `threadId`, `type`, `senderId` |
| `voice_invite_sent` | `threadId`, `platform`, `expiryHours` |
| `voice_invite_joined` | `threadId`, `voiceInviteId`, `platform` |
| `schedule_pick_sent` | `threadId`, `slotCount` |
| `schedule_slot_confirmed` | `threadId`, `schedulePickId`, `slotId`, `isProposer` |
| `game_invite_sent` | `threadId`, `gameId`, `mode` |
| `game_invite_joined` | `threadId`, `gameInviteId` |
| `thread_muted` | `threadId`, `duration` |
| `thread_pinned` | `threadId` |
| `thread_archived` | `threadId` |

---

## 15. Open Questions

| # | Question | Decision Needed By |
|---|----------|-------------------|
| 1 | Read receipts: Default on/off? Per-thread toggle? | Product |
| 2 | Message editing/deletion: Time window? (15 min?) | Product |
| 3 | In-app voice (WebRTC) vs. Discord-only for MVP? | Engineering |
| 4 | Schedule pick calendar integration (.ics export)? | Engineering |
| 5 | Group chats (3+ players) for static groups? | Future iteration |
| 6 | Message search: Full-text indexing (MeiliSearch/Typesense)? | Engineering |
| 7 | Media storage: S3 + CDN, max file size? | Engineering |
| 8 | Encryption: E2E for messages? | Security |

---

## 16. Next Specs (Priority Order)

1. **Game Selection (Onboarding)** — Multi-game picker with launch game highlighting
2. **Essential Preferences (Onboarding)** — Playstyle, schedule, goal, social vibe
3. **Universal Profile (Onboarding)** — Name, handle, avatar, timezone, bio
4. **Home Screen** — Activity feed, connection updates, quick actions

---

## 17. Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-06 | Claude | Initial specification |

---

**End of Specification**