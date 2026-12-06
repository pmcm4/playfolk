# Playfolk — Project Handoff & Current Status

**Prepared:** 6 December 2026  
**Purpose:** Give a new AI collaborator (Claude) enough context to continue the Playfolk project without restarting discovery or unintentionally changing decisions.

> **Important:** The authoritative detailed product decisions are maintained separately in `project-decisions/Playfolk_Product_Strategy_and_Decisions.md` (or the equivalent product decisions file already stored in that folder). Read that file first. This handoff is a project overview and continuation guide, not a replacement for the decision record.

---

## 1. Project overview

**Playfolk** is a social discovery platform for gamers. Its purpose is to help gamers find compatible people, form gaming groups, and build enduring gaming relationships across different games.

The product combines two things:
- A gaming social network.
- A gamer discovery and matching platform.

The central product idea is:

> Help gamers find people they actually enjoy playing with.

Playfolk should organize gaming around people, rather than organizing people around individual games. A person's relationships and universal gaming identity should persist when they move between games.

**Selected working name:** Playfolk. It has not yet been legally cleared or checked for trademark, domain, or social-handle availability.

**Tagline:** “Find your people. Play your way.”

**Supporting phrase:** “Your games. Your people. Your story.”

## 2. Product principles

Use these principles to guide future decisions:

1. **People first:** The platform exists to help people find and maintain gaming relationships.
2. **Gaming identity:** Users have one universal gaming identity with separate profiles for each game.
3. **Compatibility over popularity:** Matching should be based on fit, not follower counts or popularity.
4. **Relationships across games:** Connections should remain meaningful even when users change games.
5. **Evidence over claims:** Clearly distinguish verified account data and verified statistics from self-reported information.
6. **Mutual connections:** Friendship requires mutual acceptance.
7. **Progressive onboarding:** Do not make users complete everything before they can experience the product's value.
8. **Focused launch:** Build a multi-game-capable foundation, but concentrate early communities and integrations.

The detailed, confirmed product decisions are in the `project-decisions` folder. If this handoff and the decision file appear to conflict, inspect the decision file and flag the discrepancy rather than silently choosing one.

## 3. Current product direction

The current MVP is centered on **Discover compatible players**.

The first-time experience should help a new user:
- Create a lightweight universal gaming identity.
- Select multiple games.
- Set essential gaming preferences.
- Enter Discover quickly.
- Explore compatible players and understand why they are recommended.
- View player profiles and send mutual connection requests.
- Message accepted connections and coordinate play.

Game-account connection is optional before discovery. It can enrich profiles and provide verified information where supported, but must not be a gate to the core experience.

Matching should consider all five compatibility dimensions:
1. Game compatibility.
2. Playstyle compatibility.
3. Schedule compatibility.
4. Goal compatibility.
5. Social compatibility.

Do not let rank or skill dominate matching. A match should explain its reasons rather than relying only on an unexplained compatibility percentage.

## 4. Brand identity and visual direction

### Brand personality

Community-first, welcoming, connected, authentic, supportive, and enduring. Playfolk should feel like a modern gaming community, not an aggressive esports team or a gaming hardware manufacturer.

### Selected palette

| Color | Hex | Role |
|---|---|---|
| Soft Charcoal | `#161B22` | Primary dark foundation |
| Mint Frost | `#B7F7D4` | Signature accent |
| Warm Sand | `#FFE2B8` | Secondary accent and warmth |
| Cool Mist | `#C9D1D9` | Supporting neutral |

Mint Frost is the signature accent. Warm Sand is secondary. Use contrast carefully and validate accessibility in actual interface states.

### Selected app icon / logo direction

The user approved the current Pf app-icon reference as “perfect.” Preserve its character:
- Rounded-square Soft Charcoal background.
- Connected **Pf** monogram in off-white.
- Mint Frost play triangle integrated into the **middle horizontal stroke of the f**.
- Smooth, rounded, minimal geometry.

The play triangle is an intentional part of the f letterform. Do not remove it, move it, or turn it into a separate decorative play button without asking the user.

Planned brand assets include the app icon, primary logo lockup with the Playfolk wordmark, monochrome version, light-background version, and a usage guide. Exact production vector geometry and exports are not yet finalized.

### Typography

Previously selected pairing:
- Manrope for headings.
- Nunito Sans for body and interface text.

### Brand voice

Friendly, natural, supportive, direct, and welcoming. Avoid corporate jargon, forced gamer slang, excessive competitive language, and popularity-driven messaging.

## 5. Product status — where the project stands

### Completed / decisions established

- Product vision and positioning established.
- Product direction selected: gaming social network plus player-matching platform.
- Universal identity and game-specific profile model established.
- Three distinct player-status dimensions established: achievement, experience, and reputation.
- Public statistics visibility selected, with clear verification semantics.
- Five-dimensional compatibility framework established.
- Mutual friend acceptance selected.
- Three matching intentions established: Quick Play, Regular Play, and Long-term.
- Focused launch strategy selected; initial game candidates have been discussed but not finalized.
- Community-first brand personality selected.
- Playfolk selected as the working name.
- Tagline selected.
- Brand color palette selected.
- Pf app icon direction approved.
- First-time experience prioritized around discovering compatible players.
- Four key MVP/onboarding decisions confirmed:
  1. No game account connection required before discovery.
  2. Users can select multiple games from the beginning.
  3. Recommendations consider all five compatibility dimensions.
  4. Discover is available immediately after essential onboarding.

### Current phase

**Transitioning from product strategy and brand exploration into UX definition and MVP specification.**

The project has not yet completed:
- Detailed screen-by-screen wireframes.
- A fully specified user flow and interaction behavior.
- Final launch-game selection.
- Technical architecture and integration feasibility research.
- Prototype validation with actual gamers.
- Production implementation.

Do not describe the product as built or launch-ready.

## 6. Recommended next work

The immediate next deliverable should be a **screen-by-screen UX flow and wireframe specification**, starting with the core discovery journey.

Recommended order:

### Step 1 — Define the core user flow

Map the complete first-time journey:
1. Welcome and registration.
2. Basic universal gaming identity.
3. Multi-game selection.
4. Essential matching preferences.
5. Optional account linking.
6. Discover entry.
7. Recommendation exploration.
8. Player profile view.
9. Mutual connection request and acceptance.
10. Direct messaging and play coordination.
11. Progressive profile completion.

Specify required fields, optional fields, skip paths, empty states, loading states, and error states. Keep account linking optional before Discover.

### Step 2 — Design the highest-value screens

Start with:
1. Discover screen (highest priority).
2. Player recommendation card.
3. Player profile.
4. Game selection.
5. Essential preferences setup.
6. Basic universal profile.
7. Connection request and messaging.

Then expand to the remaining navigation areas:
- Home.
- Discover.
- Connections.
- Messages.
- My Profile.

The Discover experience should clearly explain why each player is recommended and support both smart recommendations and manual search/filtering.

### Step 3 — Define the MVP scope precisely

Separate:
- Required for the first testable MVP.
- Valuable but deferrable.
- Later-release features.

Protect the core loop: discover → inspect profile → connect → message → play → return/reconnect.

Do not let the initial release become an attempt to implement every social feature. Treat full Gaming Circles, voice chat, advanced analytics, rich feed functionality, and broad game integrations as later capabilities unless user research demonstrates otherwise.

### Step 4 — Select launch games

Choose 3–5 games using:
- Reachable and concentrated communities.
- User demand for finding teammates.
- Availability and terms of authorized account/stat integrations.
- Technical feasibility and maintenance burden.
- Regional/community density.

Dota 2, World of Warcraft, and Final Fantasy XIV have been discussed as candidates, not confirmed launch games. Research current API access, authorization, platform terms, and data limitations before making commitments.

### Step 5 — Validate with gamers

Interview target gamers and test clickable prototypes. Validate:
- Whether people understand Playfolk's value proposition.
- Whether the onboarding feels short enough.
- Whether recommendations feel relevant and trustworthy.
- Whether compatibility explanations are useful.
- Whether users are willing to send and accept connections.
- Whether those connections lead to actual play sessions and repeat play.

### Step 6 — Technical planning

Only after the core flows and MVP scope are clear, specify:
- Authentication and account security.
- Universal and game-specific profile data model.
- Game account linking and verification.
- Authorized data integrations and sync behavior.
- Matching inputs and ranking/explanation logic.
- Connection requests, blocking/reporting, and messaging.
- Moderation, privacy, and safety.
- Hosting, observability, and operational costs.

## 7. Important open questions

Do not invent answers to these. Track them as decisions or research tasks:

- Which 3–5 games will be in the focused launch?
- Which games have viable, authorized account/stat integrations?
- Which regions and time zones should the initial community focus on?
- What is the precise minimum onboarding data needed for useful recommendations?
- How should the five compatibility dimensions be weighted and explained?
- What search filters are essential at launch?
- Is simple LFG/recruitment part of the first MVP or the next release?
- What are the detailed reputation rules and abuse safeguards?
- What is the monetization/business model?
- What are the privacy, age-eligibility, moderation, and safety requirements?
- Is the Playfolk name available for commercial use?

## 8. Guidance for continuing with Claude

Please act as a thoughtful product strategy, UX, and technical planning collaborator.

- Read the product decisions file in `project-decisions/` before proposing changes.
- Treat explicit user-approved decisions as established. Do not repeatedly ask the user to decide them again.
- Keep a clear distinction between **confirmed decisions**, **recommendations**, **assumptions**, and **open questions**.
- Do not silently change approved product or brand direction. Explain trade-offs and ask before reversing a decision.
- Be constructively critical. Do not agree automatically; identify risks, contradictions, complexity, and opportunities.
- Prefer focused, actionable deliverables over broad brainstorming.
- When proposing features, explain their user value, MVP priority, dependencies, and complexity.
- Preserve the community-first personality and approved visual identity.
- Do not invent API capabilities or claim integrations are available without current verification.
- When researching APIs, policies, pricing, competitors, or legal availability, use current authoritative sources and cite them.
- Keep project documentation updated as decisions are made. Record the date, decision, rationale, implications, and unresolved follow-ups.
- Avoid duplicating the detailed product decision file. Use this handoff for project context and status; use the decision file as the detailed record.

## 9. Suggested first instruction to Claude

“Read `project-decisions/Playfolk_Product_Strategy_and_Decisions.md` and `PLAYFOLK_PROJECT_HANDOFF.md`. Continue from the current project status without restarting discovery. Our immediate task is to define the screen-by-screen UX flow and wireframes for the MVP, starting with the Discover experience. Preserve all confirmed product and brand decisions. First, summarize the current state briefly, identify any inconsistencies or missing decisions that materially affect the UX, and then propose the Discover screen structure and its key interactions.”

---

**End of handoff.**
