---
name: cover-set
description: Read and replan a film or video shoot schedule kept in Jira with the Cover Set app, through its MCP tools. Use when someone asks what is being shot on a day, who is called and when, what a call sheet says, how many days an actor works or is held, or what to do when an actor drops out, a location falls through, rain stops exterior work, or a shoot day is lost.
---

# Cover Set: shoot schedules in Jira

Cover Set turns a screenplay into a strip board inside a Jira project and replans it when something goes wrong. You reach it through five MCP tools on the Atlassian MCP server. Your client may show them by name or by key, sometimes with a prefix:

| Tool | Key | Changes anything? |
| --- | --- | --- |
| Get the shoot schedule | `get-schedule` | No |
| Get a call sheet | `call-sheet` | No |
| Get the Day Out of Days | `day-out-of-days` | No |
| Propose a replan | `propose-replan` | No |
| Apply a replan option | `apply-replan` | Yes, for everyone on the production |

Every call runs as the signed-in person, with their own Jira permissions.

## Always pass the project key

Outside Jira there is no "current project", so give `projectKey` on every call (for example `FILM`). If you don't know it, ask the person which Jira project holds the shoot. Each project holds at most one shoot.

## Start with the schedule

Call `get-schedule` before anything else in a conversation. It returns:

- `today`, in the shoot city's own time zone. Use it, not your own clock, to work out "tomorrow" or "Thursday".
- `days`: every shoot day as `YYYY-MM-DD`, with call and wrap times, its scenes in order, and any problems already on it.
- `cast` (with their cast numbers), `locations`, `totals`, and `knownTrouble` that has already been planned around.

Only use dates, names and scene numbers that appear in this result. Never invent them.

## Answering questions about a day

For "what are we shooting tomorrow", "who is called", "what time is crew call", or "when is sunset", call `call-sheet` with `date` as `YYYY-MM-DD`. It gives crew call, each actor's call and on-set time, the scenes in order with times (`lunchBefore` marks the scene that follows lunch), sunrise, sunset, lunch, wrap, the production office's `notes` for the day and what comes next. `needs` lists what each department brings (`label` such as Props, Wardrobe or Special effects, then `items` with the `scenes` that use each), so it also answers "what props do we need on Tuesday?". Keep the answer short; people read it standing on set.

## If it rains

On a day with exterior scenes, `call-sheet` also returns `cover`: the weather cover. It names one `location` and the interior `scenes` from later days the unit can shoot there instead, with the day each was planned for (`from`), and `alsoCall` lists actors who are not already called. `enough` is false when the cover holds less work than the exteriors it replaces. `cover` is null on a day with no exteriors, and its `scenes` list is empty when no interiors are left to bring forward.

For "what if it rains tomorrow", give the cover first. It changes nothing. If the person wants the board changed for the rain, use `propose-replan` with `kind: weather`.

## Who works when, and who is held

For "how many days is Maya on", "who is waiting around", or "what does the Day Out of Days look like", call `day-out-of-days`. Each actor gets a code on every shoot day: `SW` start work, `W` work, `WF` work finish, `SWF` one day only, `H` held. A held day is paid with no work, so held days are the cost to point out, and `longestHold` names who waits most. The totals match `holdDays` in `get-schedule`.

A replan can change this. After proposing one, compare each option's `after.holdDays` with `before.holdDays`; once one is applied, call `day-out-of-days` again for the new picture.

## When something goes wrong

1. Turn what the person said into one `propose-replan` call:
   - `kind`: `cast` (an actor is out), `location` (a location fell through), `weather` (no exterior work possible) or `day` (the whole day is lost).
   - `name`: the actor or location, needed for `cast` and `location`. Any case works, and a unique part of the name is enough ("maya" finds MAYA).
   - `dates`: the affected shoot days as `YYYY-MM-DD`, separated by commas. They must be shoot days on the board and not already shot.
2. The result says what broke and gives up to three options. Each has an `optionId`, a `title`, a `why`, the `scenesMoved`, the totals `after`, and anything `stillBroken`. `before` holds the totals as they are now.
3. Show each option in two short lines: what it costs (scenes moved, shoot days, last day, hold days) and what it buys. Say which one you would take and why.
4. Nothing has changed yet. Wait for the person to choose.

## Applying a choice

Call `apply-replan` only after the person has clearly picked an option, using that option's exact `optionId`. Applying moves scenes on the shared board for the whole production, and it updates the due dates of any Jira work items linked to those scenes. Afterwards, report what was applied, how many scenes moved, and how many due dates Jira updated or refused.

An `optionId` only works for the latest options on an unchanged board. If the board changed or newer options were made, propose again rather than guessing.

## Errors are questions

When a tool returns `error`, it is written for the person: "Which actor? On this board: Maya, Ines, Tomas.", "Sat 12 Dec is not a shoot day. Shoot days: Fri 11 Dec, Mon 14 Dec.", "You can look at this board, but changing it needs permission to edit work items in this project." Pass it on, or answer it from what you already know and call again. Don't retry blindly.

Messages and the `day` field write dates the way a call sheet does ("Fri 11 Dec"), but every tool input takes `YYYY-MM-DD`. Match one to the other with the `days` list from `get-schedule`.

## What the tools can't do

- Create a shoot. Someone opens **Cover Set** in the Jira project and pastes the script there.
- Edit a single scene, move one strip by hand, or start the board over. Those happen on the board in Jira.
- See weather. Cover Set has no forecast feed; the person tells you about the rain.

## If the tools are missing

The tools appear only when a site admin has switched them on (admin.atlassian.com > Apps > Sites > the site > Connected apps > Cover Set > Details tab > Tools > Enable tools) and the client has this server added:

```
https://mcp.atlassian.com/forge/a9fd8f84-4a5a-4d13-986b-a0eeea2501cd
```

Tell the person that instead of trying to work around it.
