# Playfolk --- Product Strategy & Decisions

**Document status:** Working product direction\
**Last updated:** 6 December 2026

## 1. Product vision

Playfolk is a social discovery platform for gamers. It helps people find
compatible players, form gaming groups, and build lasting gaming
relationships across different games.

> A social network for gamers where your gaming identity defines who you
> are, your achievements establish your reputation, and compatibility
> helps you find people worth playing with.

**Core philosophy:** Organize games around people, not people around
individual games. Connections should persist even when players move
between games.

## 2. Product direction

-   **Product type:** Both a gaming social network and a gamer-matching
    platform.
-   **Audience:** Broad, multi-genre gamers, including competitive
    multiplayer, MMORPG, and other popular genres.
-   **Brand/product name:** Playfolk (working name; legal and
    availability checks remain outstanding).
-   **Brand personality:** Community-first.

## 3. Identity and profiles

### Universal gaming identity

-   Each user has one universal gaming identity, primarily represented
    by an IGN.
-   A universal profile connects the user's games, relationships,
    activity, and history.
-   Each supported game has its own linked game profile, including its
    game-specific IGN, statistics, achievements, preferences, and
    relevant details.
-   Public profiles should not use gender or age as identity fields.
    Private age-eligibility and safety checks may still be required.

### Account connection and verification

Use clear, separate states: - **Not connected:** No game account
linked. - **Connected:** Account linked, but ownership has not yet been
verified. - **Verified:** Account ownership successfully authenticated.

Account ownership verification is not the same as verification of every
statistic. Only label statistics as verified when the underlying
authorized source supports them. Show the last sync time where
applicable. If a game does not support verified statistics, communicate
that limitation clearly; do not present self-reported figures as
verified.

## 4. Player status framework

Keep three distinct dimensions rather than combining everything into one
score:

1.  **Achievement:** Ranks, achievements, raid clears, tournament
    results, and other objective milestones.
2.  **Experience:** Playtime, years active, progression, and game
    history. Experience is not automatically equivalent to skill.
3.  **Reputation:** Reliability, consistency, teamwork, and
    participation, based on platform interactions.

Statistics visibility: **Public**.

Do not create one universal leaderboard or a single status score that
collapses these dimensions. Reputation should avoid simplistic public
star ratings. Prefer evidence-based indicators such as reliable
attendance, consistent participation, and completed sessions. Design
safeguards against coordinated abuse and disproportionate effects from
one bad session.

## 5. Player discovery and compatibility

Discovery supports both: - Smart recommendations. - Manual search and
filters.

Compatibility has five dimensions:

1.  **Game compatibility:** Game, server, region, modes, roles, and
    progression.
2.  **Playstyle compatibility:** Casual, competitive, hardcore,
    exploratory, achievement-oriented, or social.
3.  **Schedule compatibility:** Time zone, days, available hours, and
    session duration.
4.  **Goal compatibility:** Ranking up, leveling, raiding, farming,
    learning, achievements, or social play.
5.  **Social compatibility:** Voice/text preference, communication
    style, group size, and desired relationship duration.

Skill or rank should not dominate matching. Different skill levels can
still make good matches when goals, schedules, and playstyles align.
Compatibility scores should explain why two players match and should be
presented as guidance, not guarantees.

## 6. Connection intentions

Support all three intentions, selectable by game and changeable over
time:

-   **Quick Play:** One-time or short-term sessions.
-   **Regular Play:** Recurring gaming partners.
-   **Long-term:** Enduring gaming relationships and Gaming Circles.

A one-time teammate may later become a regular partner or part of a
Gaming Circle.

Friendship requires mutual acceptance. Participating in an LFG post or
playing together does not automatically create a friendship.

## 7. Groups and recruitment

Support several group formats: - **Duo:** Find one consistent partner. -
**Party:** Recruit several players for a particular activity. -
**Squad:** Build a recurring group. - **Gaming Circle:** A persistent
group with its own identity, member profiles, shared history,
achievements, and activity. A Circle can play different games together
over time.

Recruitment should support one-time sessions, recurring groups, and
longer-term relationships.

## 8. Social experience

Proposed main navigation: - **Home:** Gaming activity feed, friends'
updates, achievements, and group recruitment. - **Discover:** Compatible
players, parties, squads, and communities. - **Connections:** Friends,
Gaming Circles, and groups. - **Messages:** Direct and group
conversations for coordination. - **My Profile:** Universal identity,
linked accounts, statistics, achievements, and reputation.

The feed should focus on gaming activity rather than general lifestyle
content. It is secondary to player discovery, not the core product.

## 9. Launch and MVP direction

### Launch strategy

Use a focused launch: build a multi-genre-capable architecture, but concentrate initial communities and integrations around 3–5 games. Dota 2, World of Warcraft, and Final Fantasy XIV have been discussed as candidates, not confirmed launch selections.

Choose launch games based on reachable communities and viable authorized data access. Do not assume every game provides the same statistics or API access.

### Finalized first-time experience decisions

The following decisions were explicitly confirmed on 6 December 2026:

1. **Game account connection is not required before discovery.** Users can discover players with a basic profile. Connecting a game account is optional during initial onboarding and can improve profile completeness and the available verified game information.
2. **Users can select multiple games from the beginning.** Playfolk is built around one universal gaming identity spanning multiple game-specific profiles.
3. **Recommendations prioritize all five compatibility dimensions:** game, playstyle, schedule, goals, and social preferences. Skill/rank should not dominate the recommendation logic.
4. **Discover becomes available immediately after essential onboarding.** Users do not need to complete every profile field or connect every game account before exploring recommendations. Profile setup should continue progressively.

### MVP essentials

- Universal IGN-based profile with a lightweight initial setup.
- Ability to select multiple games from the beginning.
- Game-specific profiles, progressively completed.
- Optional game-account linking during onboarding.
- Clear account states: not connected, connected, verified.
- Verified statistics for a limited set of supported games, where authorized sources permit; never represent self-reported data as verified.
- Essential matching preferences across playstyle, goals, communication, and availability.
- Player recommendations using all five compatibility dimensions.
- Explanations showing why a player is recommended.
- Manual search and useful filters.
- Player profiles.
- Mutual friend requests and direct messaging.

LFG/recruitment posts are a supporting MVP capability to validate and prioritize against the core player-discovery flow. If included in the first release, keep the first version simple (for example, one-time activity posts and basic party recruitment).

### Later capabilities

- Richer social activity feed.
- Full Gaming Circle management.
- Voice chat.
- Advanced analytics.
- Complex reputation systems.
- Broader game integrations.

A broad game catalog may exist before every game has a full integration. Clearly distinguish supported integrations and active communities.

## 10. Onboarding and core user journey

### Guiding principle

**Help users discover compatible players as quickly as possible.** Onboarding should gather only the information needed to create a basic gaming identity and produce useful initial recommendations. Do not make game-account verification or complete profile setup a prerequisite for discovery.

### First-time user journey

1. **Welcome and registration**
   - Explain the promise: “Find your people. Play your way.”
   - Register using email or a supported sign-in method.

2. **Create a basic universal gaming identity**
   - Choose a universal IGN.
   - Add an avatar if desired.
   - Add an optional short bio.
   - Keep this step lightweight.

3. **Select multiple games**
   - Let users choose all games they currently play, not just one primary game.
   - Create a game profile for each selected title.
   - Ask only essential game-specific questions needed for matching; collect additional details later.

4. **Set essential matching preferences**
   - Playstyle.
   - Gaming goals.
   - Preferred roles or activities where relevant to the selected game.
   - Communication preferences (for example, voice or text).
   - Availability and preferred session times.
   - Matching intention: Quick Play, Regular Play, or Long-term.
   - Avoid turning this into a long questionnaire. Use progressive prompts and sensible defaults where possible.

5. **Optional game-account connection**
   - Offer account linking for supported games, but make it skippable.
   - Explain the benefits: verified ownership where supported, authorized statistics, and richer game profiles.
   - Distinguish “not connected,” “connected,” and “verified.”
   - Do not label statistics as verified unless the data source supports that claim.

6. **Enter Discover**
   - Make Discover available immediately after essential onboarding.
   - Show relevant player recommendations using the information already provided.
   - Do not block access because a user skipped account linking or has incomplete optional profile fields.
   - Clearly communicate when recommendations could improve with additional preferences or a linked account.

7. **Explore recommendations and player profiles**
   - Show why each person is recommended, using the five compatibility dimensions.
   - Let users inspect game-specific information and available verified stats.
   - Provide manual search and filters alongside smart recommendations.

8. **Send or receive connection requests**
   - A user can send a connection request from a player profile.
   - Friendship is established only after mutual acceptance.
   - Viewing a profile, joining a recruitment post, or playing together does not automatically create a friendship.

9. **Message and coordinate**
   - Enable direct messaging for accepted connections.
   - Help players coordinate a session and move toward playing together.

10. **Progressively improve the profile**
    - Prompt users to link accounts, add game details, refine preferences, and update availability when relevant.
    - Keep these prompts contextual and optional unless a particular feature genuinely requires the missing information.

### Discover experience requirements

Discover is the primary value moment of the first-time experience.

It should include:
- **For You:** smart recommendations.
- **Search:** manual player search and filters.
- **Groups:** a place for relevant parties or recruitment posts, if included in the release.

Each recommendation should explain relevant compatibility, rather than relying on an unexplained single percentage. Useful reasons may include:
- Same game, region, server, or preferred mode.
- Similar playstyle.
- Overlapping availability.
- Shared gaming goals.
- Compatible communication preferences and desired relationship duration.

The matching model should consider all five compatibility dimensions. Skill/rank may provide context where relevant, but should not become the dominant measure of whether two people are compatible.

### Progressive onboarding rules

- Do not require a linked or verified game account to access Discover.
- Do not require users to complete every game profile before discovery.
- Collect enough essential preferences to make initial recommendations meaningful.
- Allow users to select multiple games from the start.
- Ask game-specific questions only for games the user selects.
- Let users improve their recommendations over time by completing more of their profile.
- Be transparent about missing information and verification status.

## 11. Product principles and risks

-   Gaming identity over personal identity.
-   Gaming achievements and history over vanity social metrics.
-   Compatibility over popularity or follower counts.
-   Relationships should persist across games.
-   Statistics establish context and credibility; they do not determine
    a player's worth.
-   Keep the product focused on gaming relationships, not dating.
-   Protect reputation systems from harassment, brigading, and unfair
    feedback.
-   Solve community density by concentrating launch efforts within
    selected games, regions, and schedules.

## 12. Open decisions and validation

The following remain open and should not be treated as finalized:

- Final 3–5 launch games.
- Specific authorized data integrations and their permissions.
- Technical implementation of account verification and stat synchronization.
- Detailed reputation scoring and moderation safeguards.
- Final scope of LFG/recruitment functionality in the first release.
- Monetization and business model.
- Trademark, domain, and social-handle availability for Playfolk.
- Validation of demand through gamer interviews and prototype testing.

### MVP success measures

Track whether Playfolk helps users move from discovery to meaningful gaming relationships:

- Onboarding completion.
- Time to first player recommendation.
- Player profile views.
- Connection request rate.
- Mutual connection acceptance rate.
- First conversation rate.
- First play-session rate.
- Repeat play rate with people discovered through Playfolk.

The most meaningful longer-term signal is whether users return to play with people they first discovered through Playfolk.
