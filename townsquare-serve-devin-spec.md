# Townsquare Serve — volunteer MVP spec for Devin and Cursor

Version 1.3 · 9 Dec 2026 · Audience: coding agents working in the real Townsquare repos.

This is the thing to build first. It is not the whole church suite. Child check-in is deferred. Giving is already done. Do not build a new community, a new Square, or a new group product. Serve is tabs and actions added to the Townsquare group that already exists (the BuddyBoss fork).

## 0. How to use this with many agents

1. One chat inspects the repos and locks contracts before anyone else writes feature code. Call that Chat 0.
2. After contracts are written to `docs/chms/contracts.md` in the repo, start the other chats the same day. They code against fakes until the real adapters exist.
3. Do not let two chats edit the same files. Ownership is in §8.
4. Every pull request must name the acceptance criteria it closes (VS-MVP-AC-*).
5. Out of scope for this pass: auto-scheduler, swaps, self-signup, iCal, child check-in, kiosks, label printers, new payment processors, a second people table, a general ledger.

Suggested chats:

| Chat | Owns | Starts |
|---|---|---|
| 0 | Inspection, `docs/chms/contracts.md`, adapter interfaces and fakes | First |
| 1 | Migrations, teams, positions, occurrences, plans, assignments, blockouts, conflict warnings | After Chat 0 locks tables and routes |
| 2 | Expo Serve tab: schedule, requests, shift, blockouts, my hours | Same day, against fakes |
| 3 | Groundhogg send, signed confirm/decline links, one reminder, leader notice on decline | After the send-path spike |
| 4 | Served / no-show, hours, CSV, CRM timeline | After the fact table exists |
| 5 | Tests named VS-MVP-AC-01 through 12, fixtures, merge order | Alongside |

## 1. Product

Townsquare already is the church’s community (BuddyBoss fork), memberships (MemberPress fork), automation (Groundhogg fork), CRM, and giving (LudaForce, a GiveWP fork, plus WinRed and Anedot). Serve is a thin layer on top.

A serving team **is** a BuddyBoss group. Group admins and moderators are team leads. Members accept, decline, and block out dates. Leaders build a plan, publish it, and later mark who served. Publishing sends one Groundhogg email or SMS plus a push, each with confirm and decline links. Opening a link does not change state. Only a POST does. Hours roll up per person, team, and campus. A served shift writes one CRM timeline line.

Near-term win: one pilot team runs the next four Sundays without a spreadsheet.

### Defaults until a human says otherwise

| Decision | Default |
|---|---|
| Who marks served | Team lead only. Self-log off. Window is occurrence start through 7 days after, then lead only. |
| Hours | `minutes_override` else position `default_minutes` else occurrence duration. |
| Team lead | BuddyBoss group admin or moderator. |
| Volunteer | Any member of a group linked to a team. |
| Reminder | One, 72 hours before start, campus timezone, push plus email or SMS per existing consent. No SMS if Groundhogg says they opted out. |
| Person id | `VARCHAR(64)` canonical CRM id. Children and volunteers may not be WP users. |
| Conflict | Warn, do not block. Lead may override. Record the reason. |
| Check-in | Not in this build. Kids teams can still have a serving roster. |

## 2. What already exists — inspect, do not rebuild

Chat 0 confirms each row in the real repos and writes the file path. If a row is false, stop and tell a human before designing around it.

| Id | Assumption | Why it matters |
|---|---|---|
| A-1 | Headless WordPress is the system of record and exposes REST. | New APIs may live in a WP plugin or the Node service. |
| A-2 | A Node service already sits beside WP (MCP, chat, RSS), behind Nginx. | Serve should be a module in that service, same conventions. |
| A-3 | Redis is already there. | Use the existing queue if one exists. Otherwise a DB job table is enough for MVP. |
| A-5 | DB is MySQL/MariaDB InnoDB. Node can connect, or must go through WP. | Decides who writes the new tables. |
| A-6 | CRM is the person record. Stable id is a WP user id, Groundhogg contact id, or a custom id. | `person_id` type and the adapter. |
| A-7 | CRM has custom fields, tags, and a timeline that code can append to. | “Served on …” entries. |
| A-9 | Groundhogg can send email and SMS from Node or via a PHP bridge, including a link. | Requests and the one reminder. Biggest schedule risk. |
| A-10 | BuddyBoss groups are `bp_groups*` and expose `groups_*` plus notifications. | Team = group. No second roster. |
| A-15 | Expo and the site auth with a token (JWT or equivalent). | Campus and role claims. |
| A-17 | Expo app exists, with push, deep links, and a navigation pattern. | Serve tab. |
| A-20 | Push tokens are already stored and a sender exists. | Request and reminder push. |
| A-21 | No check-in, rota, or attendance tables yet. Search before creating any. | Do not duplicate. |

Inspection, in order, before feature code:

1. List repos, frameworks, test runners, and CI.
2. Dump table names. Find the CRM person id and any household table. Record charset and engine.
3. Trace one authenticated Expo request to WP and to Node.
4. Find the one function that sends email or SMS and logs it on the CRM timeline. Serve must call that.
5. Find Expo push token storage and the send function.
6. Search for `checkin`, `attendance`, `schedule`, `roster`, `rota`, `waitlist`. List anything reusable with paths.
7. Record BuddyBoss group admin/moderator checks and how a WP user maps to a CRM person.

## 3. Where it lives

Serve is housed in a Townsquare group. The group is the BuddyBoss group. People already join it, post in it, and see its members. This pass adds a **Serve** tab on that group page, next to Activity and Members. It does not create a second group, a second feed, or a second roster.

The walkthrough that looks like its own Square was only a prototype shell. Ignore that shell. Match these surfaces:

**On the existing group page (web)**

- Activity: the group’s current BuddyBoss feed. Publishing a plan may add one post to this group. Do not build a new feed.
- Members: the current BuddyBoss member list. Group admins and moderators are the leads. Do not store a second membership table.
- Serve: the new tab. Inside it:
  - Plan — this group’s slots for a service. Assign from this group’s members. Blockout and overlap warnings. Publish.
  - My shifts, Requests, Shift, Blockouts, My hours — what a member of this group does.
  - Positions — positions that belong to this group.
  - Mark served and Hours — lead tools for this group.
  - Services — church-wide service times the plan hangs on. Linked from the tab, not a new site section.

**In the Expo app**

- The same Serve actions open from the group the person already belongs to, not from a separate “church app” home that replaces Townsquare.

**Groundhogg, not a group tab**

- Request email and the confirm link are messages. They are not new group screens. GET does not change state. POST accept or decline does.

## 4. Data

WordPress table prefix plus `ts_`. InnoDB. Store instants as UTC `DATETIME(3)`. Store `service_date` as the campus-local date. Person ids are `VARCHAR(64)`.

Create only these tables in this pass.

`ts_campus` — `id`, `slug`, `name`, `timezone` (IANA), `is_active`. MVP may seed one campus if the product has no campus model yet.

`ts_team` — `id`, `campus_id`, `name`, `bp_group_id` NOT NULL UNIQUE, `is_active`. Thin row. Membership stays in BuddyBoss.

`ts_position` — `id`, `team_id`, `name`, `default_needed`, `default_minutes`, `sort_order`.

`ts_event` — `id`, `campus_id`, `kind` (`service` for now), `title`, `status`.

`ts_service_time` — `id`, `event_id`, `rrule`, `start_local` TIME, `duration_min`, `generate_ahead_days` (56).

`ts_occurrence` — `id`, `event_id`, `campus_id`, `service_time_id`, `starts_at`, `ends_at`, `service_date`, `status` ENUM(`scheduled`,`cancelled`). UNIQUE(`event_id`,`starts_at`).

`ts_plan` — `id`, `occurrence_id`, `team_id`, `status` ENUM(`draft`,`published`,`locked`). UNIQUE(`occurrence_id`,`team_id`).

`ts_assignment` — `id`, `plan_id`, `position_id`, `slot_no`, `person_id` NULL, `status` ENUM(`open`,`pending`,`accepted`,`declined`,`cancelled`,`served`,`no_show`), `response_token` CHAR(64) NULL (sha256 hex of the link token, never the raw token), `token_expires_at`, `requested_at`, `responded_at`, `decline_reason`, `minutes_override` NULL, `served_confirmed_by`, `served_confirmed_at`. UNIQUE(`plan_id`,`position_id`,`slot_no`).

`ts_blockout` — `id`, `person_id`, `starts_on`, `ends_on` inclusive, `team_id` NULL means all teams, `reason`.

`ts_attendance_fact` — append-only. `id`, `occurrence_id`, `campus_id`, `service_date`, `person_id`, `kind` (`volunteer_served` only in this pass), `team_id`, `position_id`, `minutes_served`, `source_type` (`assignment`), `source_id`, `supersedes_id` NULL. First row uses `source_id = assignment id`. A correction inserts a new row with `source_id = "{assignmentId}:c{n}"` and `supersedes_id` pointing at the previous current row. Reports ignore any row that is superseded. No-show writes no hours. If a served row is later marked no-show, supersede it with `minutes_served = 0`.

`ts_audit_log` — assignment changes and overrides: actor, action, subject, detail JSON, time.

`ts_job_queue` — only if Redis/Bull does not already exist. `job_type`, `dedupe_key` UNIQUE, `payload_json`, `run_at`, `status`, `attempts`.

Do not create household, medical, check-in, station, printer, swap, or signup tables.

### State

Assigning on a draft stores the person and leaves status `open` (no message). Assigning on a published plan sets `pending` and enqueues one request. Publish moves every filled `open` row on that plan to `pending` and enqueues requests. Accept → `accepted`. Decline → clear `person_id`, status `open`, notify leads, keep the reason in the audit log. Unassign → `open`. Served and no-show are leader actions after the occurrence starts.

Idempotent transitions: `UPDATE … WHERE id=? AND status IN (…)`. If zero rows and the target status is already true, return success and do nothing else. That is what makes link replay and double-publish safe.

### Conflicts

On assign, if the person has a blockout covering `service_date`, reason `blockout`. If they already have a pending, accepted, or served row on the same occurrence, reason `overlap`. Return 409 with `reasons[]` unless the client sends `override: true` and a reason. Overrides are audited.

### Hours

`minutes_served = assignment.minutes_override ?? position.default_minutes ?? (ends_at − starts_at in minutes)`.

Report hours are the sum of current `volunteer_served` minutes, divided by 60 for display. Shifts are the count of those rows. Two positions at one service count twice. Filter on `service_date`. CSV has the same numbers as the screen. Prefix any cell that starts with `=`, `+`, `-`, or `@` with a quote.

### Time

Generate occurrences from `start_local` in the campus timezone, then store UTC. A 9:00 service stays 9:00 local when DST shifts. Reminder `run_at` is `starts_at` minus 72 hours. Blockouts compare campus-local dates to `service_date`.

### Links

```
token = base64url(payload) + "." + base64url(HMAC_SHA256(secret, payload))
payload = "1|" + assignmentId + "|" + nonce
stored = hex(SHA256(token))
```

Secret env `TS_SERVE_LINK_SECRET`. Expire at `starts_at`. GET `/serve/respond/{token}` shows the page. POST applies accept or decline. Never log the raw token.

Deep link shape, unless Expo already has one: `townsquare://serve/assignment/{id}`.

Templates: `serve.request`, `serve.reminder`, `serve.declined_leader`. Variables: first name, team, position, campus-local date and time, confirm URL, decline URL, app deep link. Decline notice to leads adds the volunteer name and reason.

## 5. HTTP

Base `/api/chms/v1`. Bearer token. JSON. Errors as `application/problem+json` with a `code`. UTC timestamps in the API. Campus-local dates as `YYYY-MM-DD`.

| Code | HTTP | When |
|---|---|---|
| UNAUTHENTICATED | 401 | Bad token |
| FORBIDDEN | 403 | Missing cap, wrong campus, or not the assignee |
| NOT_FOUND | 404 | Unknown id |
| VALIDATION_FAILED | 422 | Bad input |
| CONFLICT | 409 | Blockout or overlap. `reasons[]`. Retry with override |
| INVALID_STATE | 409 | Transition not allowed |
| TOKEN_EXPIRED | 410 | Link past the service start |
| TOKEN_INVALID | 404 | Bad signature |

| Method | Path | Who | Behavior |
|---|---|---|---|
| GET, POST | `/serve/teams` | lead / admin | Link a BuddyBoss group. Body `{campusId, bpGroupId, name}` |
| GET | `/serve/teams/{id}/roster` | lead | Members from BuddyBoss |
| GET, POST, PATCH | `/serve/teams/{id}/positions` | lead | `{name, defaultNeeded, defaultMinutes}` |
| POST | `/serve/services` | admin | `{campusId, title, rrule, startLocal, durationMin}` generates occurrences |
| GET | `/serve/occurrences?from&to&campusId` | scheduler | Upcoming services |
| POST | `/serve/plans` | scheduler | `{occurrenceId, teamId}` creates slots from positions. Idempotent |
| GET | `/serve/plans?teamId&from&to` and GET `/serve/plans/{id}` | scheduler | Plan with slots and warnings |
| POST | `/serve/plans/{id}/assignments` | scheduler | `{positionId, slotNo, personId, override?, overrideReason?}` |
| DELETE | `/serve/assignments/{id}` | scheduler | Slot back to open |
| POST | `/serve/plans/{id}/publish` | scheduler | `{queued}` |
| GET | `/serve/me/assignments` | volunteer | Mine |
| POST | `/serve/assignments/{id}/respond` | assignee | `{action: accept\|decline, reason?}` |
| GET, POST | `/serve/respond/{token}` | public token | Page, then apply |
| GET, POST, DELETE | `/serve/me/blockouts` | volunteer | `{startsOn, endsOn, reason?}` |
| POST | `/serve/assignments/{id}/served` | lead | `{served: boolean, minutes?}` |
| GET | `/serve/reports/hours` and `.csv` | lead for own teams, report cap for campus | `from, to, groupBy=person\|team\|campus` |

Capabilities, mapped onto WP roles plus BuddyBoss:

- `ts_chms_admin` — services, link a group.
- `ts_team_lead` and `ts_team_scheduler` — same people in this pass (group admin/moderator).
- `ts_serve` — group member.
- `ts_report_attendance` — pastor or director, campus-wide hours.

Every query is campus-scoped once more than one campus exists.

## 6. Adapters

Hide the forks behind these. Chat 0 writes the interfaces and in-memory fakes. Feature chats call the interfaces only.

- PersonAdapter: get, search, resolve the auth subject to `person_id`, channel preferences, `writeTimeline`.
- GroupAdapter: group, members, role (`member` or `leader`), groups for a person.
- MessagingAdapter: send `{to, channel, templateKey, vars, dedupeKey}` through Groundhogg. Skip SMS when consent is off.
- PushAdapter: existing Expo sender. `no_device` is not a hard failure.
- TasksAdapter: no-op unless a task API already exists.

Jobs, each with a dedupe key: `plan.published`, `assignment.responded` (decline notifies leads), `reminder.due`, `assignment.served`. Consumers must be safe to run twice.

## 7. Acceptance

- VS-MVP-AC-01. Marking a BuddyBoss group as a team shows its members as the roster. A group admin is a lead. No second member table.
- VS-MVP-AC-02. A team with positions and a weekly service has occurrences and open slots for the next 8 weeks, count equal to `default_needed`.
- VS-MVP-AC-03. Publishing sends each assignee a Groundhogg message and a push, with confirm and decline links.
- VS-MVP-AC-04. The link page changes state only on POST. Replay is a no-op. An expired link explains itself.
- VS-MVP-AC-05. Decline opens the slot and notifies the lead.
- VS-MVP-AC-06. Assigning someone who is blocked out returns CONFLICT `blockout`. Override with a reason is stored.
- VS-MVP-AC-07. Exactly one reminder per pending or accepted assignment. None for declined. Running the job again sends nothing new.
- VS-MVP-AC-08. Marking served writes one fact and one CRM timeline line.
- VS-MVP-AC-09. Changing hours supersedes the fact. The report shows the new hours. The old row remains.
- VS-MVP-AC-10. Hours by person, team, and campus match the CSV.
- VS-MVP-AC-11. Someone who is not a lead gets 403 on plan edits and on marking someone else served.
- VS-MVP-AC-12. A campus in another timezone, including the DST Sunday, keeps local service time and reminder time correct.

Definition of done: one real team publishes four upcoming services, volunteers accept and decline from the app and from a link, served hours show on the report and on the CRM timeline, and the twelve tests pass.

## 8. File boundaries

Adjust names to the repo Chat 0 finds. Do not invent a second service.

| Area | Chat |
|---|---|
| `docs/chms/contracts.md`, adapter interfaces, fakes | 0 |
| Migrations, serve routes for teams, plans, assignments, blockouts | 1 |
| Expo Serve screens | 2 |
| Messaging, tokens, reminder consumer | 3 |
| Hours, facts, CSV, timeline writer | 4 |
| Tests, fixtures, the AC matrix | 5 |

Shared route indexes get one registration line per chat. Contract changes go through Chat 0, not a drive-by edit inside a feature PR.

Feature flag `serve`, default off, per campus if the platform already has campus flags.

## 9. What not to do

- Do not rebuild CRM, BuddyBoss, Groundhogg, MemberPress, or LudaForce.
- Do not build a new Square, a new group type, or a second member list. Add a Serve tab to the existing Townsquare group.
- Do not charge cards in this pass. Giving already works. Event tickets are a later question.
- Do not store allergy or medical notes on the CRM person.
- Do not add check-in, printers, or background-check vendors.
- Do not let GET on a confirm link accept or decline. Mail scanners prefetch links.
- Do not edit a fact row in place.

## 10. After this MVP

Only after a pilot team is off spreadsheets: auto-scheduler, swaps, self-signup, iCal, then the optional check-in module. Check-in is a separate spec. Churches can keep their current check-in while they adopt Serve.
