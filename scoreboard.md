# Session games and scoreboard

Decided on 7 December 2026: a session can hold several games played at the table, and each game has its own scoreboard. During a game the scoreboard tracks life, poison and commander damage; when the game ends it records the winner or the placements. The session shows a summary of wins across its finished games. This document owns the rules for session games, their players and the scoreboard. Session lifecycle, membership and location privacy stay in [Product scope](./product-scope.md) and [Data and API](./data-and-api.md).

The scoreboard is a table aid for people who are already playing together. It is not a rating, a ranking across sessions, a tournament bracket or a rules engine: it never checks whether a life change is legal, and its results do not leave the session.

## Concepts

| Concept | Meaning |
| --- | --- |
| Session game | One game played during a session, numbered 1, 2, 3, … in creation order. A session has 0 to 30 games |
| Side | One life total in a game: a single player, or a team that shares life (Two-Headed Giant). A game has 1 to 8 sides |
| Side member | A person on a side: the host, an approved participant, or a guest of the session |
| Guest | A name added to the session for someone without an account (for example a friend who does not use the app). A guest is a scoreboard label only: it is not a membership, does not take a seat, has no access to the session and receives no notifications |
| Adjustment | A change of life, poison or commander damage by a delta, sent in small batches |
| Result | The placements of the sides when the game ends; placement 1 is the winner. Ties share a placement; a draw gives every side placement 1 |

## Who can see and change it

| Actor | Read | Change |
| --- | --- | --- |
| Host (playing or not) | Yes | Yes |
| Approved participant (active membership) | Yes | Yes |
| Pending, rejected or withdrawn player, other users | No (`404`) | No |
| Operator | Through the operator CLI only, for reports | No |

- Changes are allowed while the session is published or completed and the current time is before the session end plus 24 hours (grace period to finish or correct the last game). Earlier games can be created before the start time, for example to prepare seats.
- A cancelled session, or a completed session after the grace period, keeps its games read-only for the host and for players who were approved when it ended.
- Withdrawal, a block effect or account deletion removes the person's access immediately, under the same rules as the protected location. Their side membership stays in the game history; for a deleted account it shows "Deleted player".
- A guest can only be added by the host or an approved participant, uses the public-name filter (2-40 characters, plain text) and is visible only to the people who can read the scoreboard. A session has at most 20 guests. A guest used in a game cannot be deleted; rename it instead.

## Game setup

1. Choose the people: the host if playing, approved participants and guests. A person is on at most one side of a game. A playing host and the current user are preselected.
2. Choose the sides. The default is one side per person. When the session format plays in teams with shared life (Two-Headed Giant), the default is teams of two with one shared side each; the user can change it.
3. Starting life: the format profile's `startingLife` when the catalogue defines it; otherwise 40 when the profile requires a commander and 20 for everything else. Two-Headed Giant sides start at 30. Any value from 1 to 999 can be set for the whole game.
4. Counters: poison is always available. Commander damage is shown when the profile requires a commander, and can be switched on for any game (house rules).

The format snapshot of the session is used only to suggest these defaults. Changing the session format later does not change existing games.

## During the game

- Every side shows its life in large text, with +1/−1 buttons and ±5 on long press. Poison (0-99) and commander damage per opposing commander (0-99) are secondary counters on the same tile.
- The app applies a change on screen immediately and sends the pending changes in one batch after a short pause (about 600 ms) or when leaving the screen. Each batch carries a client-generated UUIDv7 `operationId`; the server applies it once, so a retry after a lost connection never counts a change twice.
- Changes are deltas, so two devices changing different sides, or the same side, add up correctly without conflicts. Life can go below zero (range −999 to 9,999). Commander damage does not change life by itself: the app sends the matching life change in the same batch, so a correction of either stays possible. Reaching 0 life, 10 poison or 21 commander damage from one commander shows a suggestion "This side may have lost", never an automatic result.
- There is no live sync between devices: another device shows the new totals when it opens the game or taps refresh (no polling, as for the rest of the app). The guide recommends one shared scorekeeper device per table; any player can take over at any time.
- A game can be undone step by step on the device that made the changes, until the batch is sent; after that a correction is a new opposite change.

## Ending a game

- Finish with a winner (one side gets placement 1, the others share placement 2), with full placements, or as a draw. Finishing requires `expectedVersion`; a stale version answers `409 CONFLICT` with the current game so the user can confirm again.
- A finished game can be reopened or its result corrected while changes are allowed. A game can also be voided: it stays in the list, marked void, and does not count in the summary.
- Life, poison and commander damage stay as they were at the end, as a record of the game.

## Session summary

The summary lists every person who played at least one finished game: games played, wins (placement 1, draws included) and average placement. Team wins count for every member of the winning side. Voided and unfinished games do not count. The summary is computed from the games when read; nothing is stored separately.

## Notifications and offline use

Scoreboard changes create no notifications, no push messages and no workflow events, so they do not use the free quotas for delivery. Starting or finishing a game is visible to others on their next read. If the device is offline, the pending batch stays on screen with "Not saved yet" and a retry action; it is kept in memory only while the screen is open.

## Data model

| Entity | Principal fields | Constraints |
| --- | --- | --- |
| SessionGuest | UUID, session ID, display name, created by, created/updated at | 20 per session; filtered name; deleted only when no side member refers to it |
| SessionGame | UUID, session ID, number, status (`in_progress`, `finished`, `void`), starting life, commander damage enabled, version, created by, started/finished at | Unique (session ID, number); 30 per session; version increases on every change |
| GameSide | UUID, game ID, position, label (optional, for teams), life, poison, placement | 1-8 per game; placement only when finished |
| GameSideMember | UUID, side ID, game ID, user ID or guest ID, display name at the time of the game | Exactly one of user/guest; unique (game ID, user ID) and (game ID, guest ID); at most 16 per game |
| CommanderDamage | Game ID, source member ID, target side ID, amount | Unique (source member, target side); 0-99 |
| GameAdjustment | Game ID, operation ID, actor ID, applied at | Unique (game ID, operation ID); removed by retention 30 days after the session end |

Scoreboard rows are deleted with the session by the retention schedule. Account deletion redacts the member's display name to "Deleted player" and keeps the numbers.

## API

All routes are under `/v1`, require a completed account and follow the [contract rules](./data-and-api.md#contract-rules).

| Method and route | Purpose |
| --- | --- |
| `GET /sessions/:id/games` | Games with sides, members and counters, the guest list, the people who can be put on a side, the suggested defaults (`startingLife`, `commanderDamage`, `teamSize`), `canChange` and the session summary. `Cache-Control: private, no-store` |
| `POST /sessions/:id/games` | Create a game with its sides and members, starting life and counters. Requires a UUIDv7 `Idempotency-Key` |
| `GET /sessions/:id/games/:gameId` | One game, for refresh |
| `POST /sessions/:id/games/:gameId/adjustments` | Apply a batch `{ operationId, changes: [{ sideId, kind: life \| poison \| commander, sourceMemberId?, delta }] }` (1-20 changes, delta −999 to 999). Replaying the same `operationId` returns the current game without applying it again |
| `PATCH /sessions/:id/games/:gameId` | With `expectedVersion`: finish with placements, mark a draw, reopen, void, or change starting life before any adjustment |
| `POST /sessions/:id/guests` | Add a guest |
| `PATCH /sessions/:id/guests/:guestId` | Rename a guest |
| `DELETE /sessions/:id/guests/:guestId` | Delete an unused guest (`409 GUEST_IN_USE` otherwise) |

Every write locks the game row (or the session row when creating a game or a guest), checks access and the time window, and updates the version in one transaction. Error codes: `SCOREBOARD_CLOSED` (outside the change window or cancelled session), `GAME_LIMIT_REACHED`, `GUEST_LIMIT_REACHED`, `GUEST_IN_USE`, `MEMBER_NOT_ELIGIBLE` (a person who is not the host, an approved participant or a guest of the session), `DUPLICATE_MEMBER`, `GAME_FINISHED` (adjustment on a finished or void game), plus `CONFLICT`, `CONTENT_NOT_ALLOWED` and `RATE_LIMITED`. Adjustments are limited to 120 requests per minute per user; other scoreboard writes share the ordinary write limit.

## App screens

- **Session detail → Games.** For the host and approved participants: the summary, the list of games (number, status, winner) and a "New game" action in the thumb zone.
- **New game.** People (with "Add guest"), sides/teams, starting life and counters, then "Start game".
- **Scoreboard.** One tile per side in a grid that fits the screen (two columns on phones, more on web and tablets), with the counters above, a refresh action, "Not saved yet" status and "End game".
- **End game.** Winner, placements or draw, then a clear success state back on the list.

All texts in English and Italian; tiles meet the 48 dp minimum, every counter has a screen-reader name and value ("Jace, life 17"), and the "may have lost" hint is shown by text and icon, not by colour alone. The screens follow the [visual design](./design.md).

## Tests

- API unit: default starting life by profile, side/member validation, delta limits, placement and draw rules, summary computation, time window.
- API integration and HTTP E2E: host and approved participant can create and change games; pending/withdrawn/other users get `404`; concurrent adjustment batches from two connections add up; a replayed `operationId` is applied once; stale finish answers `409`; cancelled session and expired window answer `SCOREBOARD_CLOSED`; limits; account deletion redacts names.
- App unit/integration: batching and debounce, retry after a network error without double counting, offline "Not saved yet", localized labels, accessibility names.
- Device E2E (Android) and web E2E: host creates a game with a guest, changes life, ends the game with a winner and sees the summary.
