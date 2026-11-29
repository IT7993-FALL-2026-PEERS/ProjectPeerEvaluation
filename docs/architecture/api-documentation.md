# API Documentation

**Gantt task:** Technical Assessment — *"Review software architecture & technology stack"* (M1)
**Milestone:** 1 — Assessment & Planning
**Status:** Complete for review. Documents the API as it is on `main` (commit `11cfd3d`, 26 Sep 2026)
**Updated:** 19 Nov 2026: read through against the route files, every route is listed; 17 Oct 2026 for the participation scale (D-19, now 1–5): §10 scoring and §11 ratings; 30 Sep 2026 for evaluation link expiry and log redaction (CICD-17): §1, §9, §11 and API-1 in §13; and for evaluation target checks (CICD-18): §11 and API-2 in §13; and for roster upload checks (CICD-19): §7 and API-3 in §13; and for team and student request bodies (CICD-45): §7, §8 and API-4 in §13; and for the team report lookup (CICD-51): §10; and for rate limiting (CICD-34): §1 and API-5 in §13; and for text-only request values (CICD-24): §4, §6, §7 and API-9 in §13
**Related:** [system-architecture.md](system-architecture.md) ·
[database-schema.md](database-schema.md) · [../csv-upload-format.md](../csv-upload-format.md)

This is a reference for the REST API served by the Express backend in `src/backend/`. It
was written from the route files (`src/backend/routes/`) and controllers
(`src/backend/controllers/`). It replaces the previous team's API contract document, which
no longer matched the code and was removed in the final clean-up.

---

## 1. Conventions

**Base URL**

| Environment | Base URL |
|---|---|
| Local development | `http://localhost:5000/api` |
| Staging (Render) | Set at build time through `REACT_APP_API_URL` (see `render.yaml`) |

**Content type.** Requests and responses are JSON (`Content-Type: application/json`),
except the roster upload (multipart form) and the report download (CSV).

**Authentication.** Professor endpoints need a JSON Web Token from `POST /auth/login`:

```
Authorization: Bearer <access_token>
```

Tokens are signed with `JWT_SECRET` (HS256) and expire after **60 minutes of inactivity**
(`SESSION_IDLE_MINUTES`, FR-04). Any request made a minute or more after the token was issued
is answered with a fresh token in the `X-Access-Token` response header (exposed through CORS),
which the frontend stores, so a professor who keeps working stays logged in. Every authenticated answer also carries the server's time in `X-Server-Time` (milliseconds, also exposed through CORS), because the browser works out how long the login has left from the token's dates and its own clock can be minutes off. The browser places the stamp halfway through the request's round trip and ignores a sample whose round trip took longer than 5 seconds, because the server stamps the time when the request arrives, not when the answer does. A session is
capped at 8 hours since login (`SESSION_MAX_HOURS`). The browser counts clicks, key presses,
scrolling and touch as activity (not mouse movement) and, at most every 5 minutes, calls
`POST /auth/refresh` so the login is extended even when the page makes no other request; with 5
minutes left and no activity it asks "Stay logged in?" (it reads the expiry from the token; the
server still decides whether the token is valid). The inherited requirement says 30 minutes (D-18, the
sponsor still has to confirm). When a logged-in request gets a 401 (not a login or password-reset call),
the app shows "Session timed out. Log in again to keep your work." with a Log in button. The page behind it is left
as it was; Log in asks for the password of the professor who was logged in and, on success, stores the new token
where the old one was (the same `POST /auth/login`; no new endpoint), so open forms keep what was typed (with a form open the dialog opens by itself above it; an attempt that is
given up or whose stored login changed meanwhile stores nothing). "Use the
login page" clears the stored login and opens the login page. Student endpoints under `/evaluate` use no login: the evaluation token in
the URL is the only credential. It is 32 random bytes (64 hex characters) and expires at the
**evaluation deadline** the instructor chose when sending (CICD-67); after it every student endpoint
answers **410** `EVALUATION_LINK_EXPIRED`. The request log redacts it.

**Course ownership.** Every `/courses/:course_id/...` endpoint first checks that the
course belongs to the logged-in professor (`middleware/courseOwner.js`). Another
professor's course answers **404**, exactly like a course that doesn't exist, so course IDs
can't be probed. A malformed ID answers **400**.

**IDs.** `course_id`, `team_id` and most `student_id` path parameters are MongoDB
ObjectIds (24 hex characters). The one exception is `/reports/student/:student_id`, which
takes the student's **university ID** string (for example `S0012345`).

**Errors.** Every error goes through `middleware/errorHandler.js` and has the same shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Course name, number, section, and semester are required.",
    "details": {},
    "timestamp": "2026-09-26T05:04:49.496Z"
  }
}
```

| HTTP | `code` | Meaning |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Missing or invalid input, malformed ID |
| 400 | `TOKEN_ERROR` | Password reset token unknown or expired |
| 401 | `UNAUTHORIZED` | No token, or an invalid or expired token |
| 401 | `AUTH_ERROR` | Wrong email or password |
| 404 | `NOT_FOUND` | Resource missing, or a course owned by someone else |
| 404 | `EVALUATION_CANCELLED` / `INVALID_TOKEN` | Student evaluation token no longer valid |
| 409 | `DUPLICATE` | Email or student ID already exists |
| 410 | `EVALUATION_LINK_EXPIRED` | The evaluation deadline has passed: "The deadline for this evaluation has passed. Ask your instructor for an extension." |
| 409 | `ALREADY_COMPLETED` | Student already submitted their evaluation |
| 409 | `LINK_CHANGED` | The student's link was replaced, or its deadline passed, while the request ran; nothing was saved or activated |
| 409 | `NOT_SUBMITTED` | A resubmission was asked for a student who has not submitted |
| 409 | `NO_TEAMMATES` | A submission or a resubmission for a student with nobody to rate (alone on their team, or with no team): "You have no teammates to rate yet. Ask your instructor to check your team." |
| 502 | `EMAIL_FAILED` | The resubmission email could not be sent; nothing was changed |
| 429 | `RATE_LIMITED` | Too many requests from this address; `details.retry_after_seconds` and the `Retry-After` header say how long to wait |

**Rate limits** (per client IP address, kept in memory, so right for one server instance):

| Route | Default limit | Counts |
|---|---|---|
| `POST /auth/login` | 10 per 15 minutes | failed attempts only; a successful login is free |
| `POST /auth/register` | 10 per hour | every request |
| `POST /auth/reset-password` | 5 per hour | every request (each one sends an email) |
| `POST /auth/verify-email` and `POST /auth/verify-email/check` | 20 per hour, shared between the two | every request (opening the link and confirming use two) |
| `POST /auth/update-password` | 20 per hour, separate | every request; kept apart from the row above so a burst of reset requests from a shared address cannot stop someone using the link they were just sent |
| `/evaluate/*` (student links) | 600 per 15 minutes | every request; generous because a class can share one campus address |
| everything else under `/api` | 1000 per 15 minutes | every request; `/api/health` is never limited |

The counts can be changed with `RATE_LIMIT_LOGIN_MAX`, `RATE_LIMIT_SIGNUP_MAX`, `RATE_LIMIT_RESET_MAX`,
`RATE_LIMIT_UPDATE_MAX`, `RATE_LIMIT_EVALUATE_MAX` and `RATE_LIMIT_GENERAL_MAX` (whole numbers above 0; anything else keeps the
default). The client address is read from `X-Forwarded-For` with `trust proxy` set to 2: Render sends
every request through Cloudflare and then its own load balancer, each appending to the header
(`TRUST_PROXY` overrides it, for example `0` with no proxy). The limits are per address, not per account, so one account can still be
guessed at slowly from many addresses, many students behind one address share one count, and a victim's
inbox can still be flooded with reset emails from many addresses.
| 409 | `CONSTRAINT_ERROR` | Team still has students |
| 500 | `SERVER_ERROR` | Unexpected failure (the message is the raw internal error) |
| 501 | `NOT_IMPLEMENTED` | Endpoint exists but does nothing yet |

Two professor endpoints (`/professor/ai-words`) return `{ "error": "Professor not found" }`
on 404 instead of this shape.

---

## 2. Endpoint summary

🔒 = needs a professor token. 🎟 = student evaluation token in the URL. 🌐 = public.

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | 🌐 | Service and database health |
| POST | `/auth/register` | 🌐 | Create a professor account (instructor email domains only) |
| POST | `/auth/verify-email` | 🌐 | Confirm a new account's email address |
| POST | `/auth/verify-email/check` | 🌐 | Is this confirmation link still usable? Changes nothing |
| POST | `/auth/login` | 🌐 | Log in, get a token |
| POST | `/auth/logout` | 🔒 | No-op; the client discards the token |
| POST | `/auth/reset-password` | 🌐 | Email a password reset link |
| POST | `/auth/update-password` | 🌐 | Set a new password with the reset token |
| POST | `/auth/refresh` | 🔒 | Keep-alive: extends the session while the professor is active |
| POST | `/auth/verify-mfa` | 🌐 | **501** — not implemented (D-17) |
| GET | `/professor/ai-words` | 🔒 | The professor's concerning-words list |
| POST | `/professor/ai-words` | 🔒 | Add, edit or delete a word |
| GET | `/courses` | 🔒 | List own courses |
| POST | `/courses` | 🔒 | Create (or reactivate) a course |
| POST | `/courses/migrate` | 🔒 | One-off migration of own legacy courses |
| GET | `/courses/:course_id` | 🔒 | One course with its student count |
| PUT | `/courses/:course_id` | 🔒 | Edit a course |
| DELETE | `/courses/:course_id` | 🔒 | Deactivate a course (soft delete) |
| GET | `/courses/:course_id/students` | 🔒 | List students |
| POST | `/courses/:course_id/students` | 🔒 | Add one student |
| PUT | `/courses/:course_id/students/:student_id` | 🔒 | Edit a student, move teams |
| DELETE | `/courses/:course_id/students/:student_id` | 🔒 | Delete a student |
| POST | `/courses/:course_id/students/bulk-delete` | 🔒 | Delete several students |
| DELETE | `/courses/:course_id/students` | 🔒 | Delete all students, teams and evaluations |
| POST | `/courses/:course_id/roster` | 🔒 | Upload a roster CSV |
| GET | `/courses/:course_id/teams` | 🔒 | List teams |
| POST | `/courses/:course_id/teams` | 🔒 | Create teams |
| PUT | `/courses/:course_id/teams/:team_id` | 🔒 | Edit a team |
| PUT | `/courses/:course_id/teams/:team_id/grade` | 🔒 | Set or clear the instructor's team grade (Contribution Multiplier) |
| PUT | `/courses/:course_id/students/:student_id/grade` | 🔒 | Set or clear the instructor's final score for a student (Contribution Multiplier) |
| DELETE | `/courses/:course_id/teams/:team_id` | 🔒 | Delete an empty team |
| DELETE | `/courses/:course_id/teams` | 🔒 | Delete all teams |
| POST | `/courses/:course_id/teams/auto-assign` | 🔒 | **501** — not implemented |
| POST | `/courses/:course_id/teams/:team_id/students/:student_id` | 🔒 | Add a student to a team |
| DELETE | `/courses/:course_id/teams/:team_id/students/:student_id` | 🔒 | Remove a student from a team |
| POST | `/courses/:course_id/evaluations/send` | 🔒 | Email evaluation invitations to the course |
| POST | `/courses/:course_id/teams/:team_id/evaluations/send` | 🔒 | Email invitations to one team |
| GET | `/courses/:course_id/evaluations/send-preview` | 🔒 | What a course send would do: who it cannot reach (CICD-80) |
| GET | `/courses/:course_id/teams/:team_id/evaluations/send-preview` | 🔒 | The same for one team |
| GET | `/courses/:course_id/evaluations/status` | 🔒 | Who has and hasn't submitted |
| POST | `/courses/:course_id/evaluations/remind` | 🔒 | Email reminders to students who haven't submitted |
| POST | `/courses/:course_id/evaluations/extend` | 🔒 | Extend the deadline with a new link (one student, one team, or everyone not submitted) |
| POST | `/courses/:course_id/students/:student_id/evaluations/resubmit` | 🔒 | Allow one student who has submitted to submit again |
| DELETE | `/courses/:course_id/evaluations/reset` | 🔒 | Delete all evaluations and tokens |
| GET | `/courses/:course_id/reports` | 🔒 | Course report with grades |
| GET | `/courses/:course_id/reports/download` | 🔒 | Course report as CSV |
| POST | `/courses/:course_id/reports/generate` | 🔒 | Same as `GET /reports` |
| GET | `/courses/:course_id/reports/student/:student_id` | 🔒 | One student's report |
| GET | `/courses/:course_id/reports/team/:team_id` | 🔒 | One team's report |
| GET | `/evaluate/:token` | 🎟 | Evaluation form for a student |
| POST | `/evaluate/:token` | 🎟 | Submit evaluations |
| GET | `/evaluate/:token/status` | 🎟 | Check whether a token is valid and used |
| POST | `/ai/summarize`, `/ai/red-flags`, `/ai/sentiment` | 🔒 | **501** — not implemented |

---

## 3. Health

### `GET /api/health`

Used by Render before switching traffic to a new deploy, and planned as the CD
readiness check. Returns **200** when the database is connected, **503** otherwise.

```json
{ "status": "OK", "database": "connected", "timestamp": "2026-09-26T05:04:42.245Z",
  "commit": "6db1d1fdeed5fe1d3f7a9505f8ac76a56f881acb" }
```

`status` is `OK` or `DEGRADED`. `commit` comes from Render's `RENDER_GIT_COMMIT` and is
`null` elsewhere.

---

## 4. Authentication — `/api/auth`

Every value in a login, registration, password reset or password update body has to be **text**. A number,
array or object (for example `{"token": {"$ne": null}}`) is a **400** `VALIDATION_ERROR` naming the field,
before the database is queried (API-9).

### `POST /auth/register`

Limited to instructor email addresses (CW-11, sponsor decision of 12 Oct 2026). The email's
domain must be one of `ALLOWED_EMAIL_DOMAINS` (comma-separated, default `kennesaw.edu`; exact match, so
`students.kennesaw.edu` and `kennesaw.edu.evil.com` are refused; there is no wildcard). **No password is
sent:** the account is created unconfirmed and without one, and its owner chooses it from the link
emailed to the address (`POST /auth/verify-email`). A `password` field in the body is ignored.

| Body field | Required | Notes |
|---|---|---|
| `email` | yes | Must be unique, on an allowed domain |
| `name` | yes | |
| `department` | yes | |

**201** `{ "message", "professor_id": "<id>", "verification_email_sent": true }`. If the email
could not be sent the account is still created (without a link) and `verification_email_sent` is
`false`. Registering again with an address that is still unconfirmed changes nothing about the
account; within **15 minutes** of the last link it also sends nothing (201, `verification_email_sent`
`false`, no `professor_id`), and after that it sends a new link, which replaces the old one only
once it has been sent (a failed send leaves the old link working). Requests at the same moment are safe: the send slot is taken with one conditional update (or the account insert, protected by the unique email index), so only one of them sends an email, and a link is published only while the account is still pending and only by the request that took the send slot, so a slow send that finishes after a newer request has taken over changes nothing. · **400** missing field ·
**403** `EMAIL_NOT_ALLOWED` (the message lists the allowed domains) · **409** `DUPLICATE` email
already registered and confirmed.

### `POST /auth/verify-email`

Body: `{ "token", "password" }`: the token from the emailed link (`FRONTEND_URL/verify-email/<token>`)
and the password the owner of the mailbox chooses (stored as a bcrypt hash, 10 rounds; no strength rule
is enforced). The token is 32 random bytes valid for 48 hours; only its SHA-256 hash is stored, and it
works once: confirming is one conditional update that needs the account to be pending and the token unexpired, so two confirmations at once cannot both succeed. **200** `{ "message": "Email confirmed. You can now log in." }` · **400** `VALIDATION_ERROR`
missing or non-text token or password (checked before the lookup, so the link is not used up) ·
**400** `TOKEN_ERROR` unknown, already used or expired.

### `POST /auth/verify-email/check`

Body: `{ "token" }`. The confirmation page calls it when it opens, so a dead link is said before a
password is typed. It reads only: nothing is confirmed and the link is not used up. It is a POST so the
token stays out of URLs and request logs. **200** `{ "valid": true }` · **400** `VALIDATION_ERROR`
missing or non-text token · **400** `TOKEN_ERROR` unknown, already used or expired (one answer for
all three, with no account details). If the check cannot be made, the page shows the form anyway;
`POST /auth/verify-email` still decides.

### `POST /auth/login`

Body: `{ "email", "password" }`.

**200**
```json
{
  "access_token": "<JWT>",
  "professor": { "id": "<id>", "email": "...", "name": "...", "department": "...",
                 "mfa_enabled": false, "created_at": "...", "last_login": "..." }
}
```
If `mfa_enabled` is true the response is `{ "mfa_required": true, "professor_id": "<id>" }`
instead, and the user can't finish logging in because `/auth/verify-mfa` is not
implemented (D-17). **400** missing field · **403** `EMAIL_NOT_VERIFIED` the account has not been confirmed yet (it has no password until it is) · **401** `AUTH_ERROR` (same message for an
unknown email and a wrong password).

The token payload is `{ id, email, name, iat, exp }`.

### `POST /auth/logout` 🔒

**200** `{ "message": "Logout successful." }`. The server keeps no session, so this
does nothing; the frontend deletes the token.

### `POST /auth/reset-password`

Body: `{ "email" }`. Always answers **200**
`{ "message": "If the email is registered, a reset link will be sent." }` so it doesn't
reveal which emails exist. For a registered email it stores a random 32-byte token valid
for **1 hour** and emails `FRONTEND_URL/reset-password/<token>`. **400** without email.

### `POST /auth/update-password`

Body: `{ "token", "password" }`. **200** `{ "message": "Password updated successfully." }`
and the token is cleared, so it works once. **400** `VALIDATION_ERROR` missing field ·
**400** `TOKEN_ERROR` unknown or expired token.

### `POST /auth/refresh`

Keep-alive (FR-04). Needs a valid login token. **200** `{ "message": "Session extended.",
"expires_in_seconds": 3600 }`; when the token is a minute or more old the response also carries a
fresh token in `X-Access-Token` (see section 1). **401** without a valid token. The handler does
nothing else: the renewal is done by the authentication middleware, which does it for every
authenticated request.

### `POST /auth/verify-mfa`

Returns **501** `NOT_IMPLEMENTED`.

---

## 5. Professor settings — `/api/professor` 🔒

### `GET /professor/ai-words`

**200** `{ "words": ["cheat", "abuse", ...] }`. New accounts get a default list of 46
words (`models/Professor.js`).

### `POST /professor/ai-words`

| `action` | Other fields | Effect |
|---|---|---|
| `add` | `word` | Append a word |
| `edit` | `index`, `word` | Replace the word at `index` |
| `delete` | `index` | Remove the word at `index` |

**200** `{ "words": [...] }` with the updated list. An unknown action or a bad index is
ignored and the list comes back unchanged. The course report uses this list to flag
feedback (FR-22).

---

## 6. Courses — `/api/courses` 🔒

### `GET /courses`

Lists the logged-in professor's courses. Optional query filters (case-insensitive
partial match): `course_name`, `course_number` (also matches the legacy `course_code`),
`course_section`, `semester`. The text is matched **literally** (characters such as `[` or `*` are not
pattern syntax) and is limited to 100 characters. `course_status` defaults to `Active`; pass `Inactive` for
deactivated courses or an empty value for all. A filter value that is not text is a **400**.

**200** an array of courses, each with a live `team_count`.

### `POST /courses`

Body: `{ "course_name", "course_number", "course_section", "semester" }`, all required.

**201** `{ "id": "<id>", "message": "Course created." }`. If an **Inactive** course with
the same four values exists, it is reactivated instead: **200**
`{ "id": "<id>", "message": "Course reactivated." }`.

### `GET /courses/:course_id`

**200** the course document plus `student_count`, counted live from the students
collection.

### `PUT /courses/:course_id`

Body: any of `course_name`, `course_number`, `course_section`, `semester`,
`course_status` (`Active` or `Inactive`). Other fields, including `professor_id`, are
ignored. A supplied field must be non-blank text (it is trimmed), and `course_status` must be one of
the two values; anything else, including `null`, is a **400**. **200** `{ "message": "Course updated." }`.

### `DELETE /courses/:course_id`

Soft delete: sets `course_status` to `Inactive`. Students, teams and evaluations are
kept, and creating the same course again reactivates it.
**200** `{ "message": "Course deleted successfully." }`.

### `POST /courses/migrate`

One-off helper that fills in `course_number`, `course_section`, `course_status` and the
counters on the professor's courses created by the previous version of the app.
**200** `{ "message", "migratedCount", "totalFound" }`.

---

## 7. Students — `/api/courses/:course_id/students` 🔒

A student record belongs to one course. `student_id` in request bodies is the
**university ID**; `:student_id` in paths is the record's ObjectId.

### Team names

Teams are named **Team 1, Team 2, Team 3, ...** everywhere a team is named: `team_name` on
the team endpoints, `group_assignment` on the student endpoints, and the team column of a
roster upload. The service writes a name typed another way that means the same team (`team 3`,
`Team3`, `Team 03`, a bare `3`) as `Team 3`, and refuses any other (`Alpha`, `Team A`,
`Team 0`) with `400` and the message `Team names are numbered: Team 1, Team 2, Team 3, ...`.
A team that already has another name (made before this rule) keeps it; it can be edited while
its name is left alone, and renamed only to a numbered name (`backend/utils/teamName.js`).

### `GET .../students`

**200** an array of students (`_id`, `student_id`, `name`, `email`, `team_id`,
`group_assignment`, `evaluation_token_expires_at`, `evaluation_completed`, `created_at`). The link token
itself is never sent (CICD-94): it opens the student's form, and only the student's email carries it.

### `POST .../students`

Body: `{ "student_id", "name", "email", "group_assignment"? }`. A non-empty
`group_assignment` puts the student in that team, creating the team if needed; it must be a
numbered team name (see [Team names](#team-names)), and `team 6` or `6` is `Team 6`. The team is optional: a
missing or empty `group_assignment` adds the student with no team. A student with no team rates nobody and is
not sent an evaluation: they are named as having nobody to rate (see `no_teammates` under the evaluation endpoints), so
the instructor can assign a team (the Add and Edit Student dialogs show a small "No team assigned" alert).
**201** `{ "message": "Student added.", "student": {...} }` · **400** missing field, or a team
name that is not numbered · **409** `DUPLICATE` university ID already in this course.

### `PUT .../students/:student_id`

Body: any of `student_id`, `name`, `email` and `group_assignment`, each as text; other
fields in the body (`course_id`, `team_id`, `evaluation_token`, ...) are ignored. Changing
`group_assignment` moves the student to that team in this course (creating it if needed),
and an empty value removes them from their team. Team and course counts are updated.
**200** `{ "message": "Student updated." }` · **400** `VALIDATION_ERROR` a field that isn't
text, or a new team name that is not numbered (a student's team named before the rule can be
kept as it is) · **404** not in this course.

### `DELETE .../students/:student_id`

**200** `{ "message": "Student deleted." }`. Team and course counts are updated.

### `POST .../students/bulk-delete`

Body: `{ "student_ids": ["<ObjectId>", ...] }`. Also deletes the evaluations other
students wrote about them. **200** `{ "message": "Students deleted.", "deleted_count": 3 }`.

### `DELETE .../students`

Deletes **every** student, team and evaluation in the course.
**200** `{ "message", "deleted_students", "deleted_evaluations", "deleted_teams" }`.

### `POST /courses/:course_id/roster`

Multipart form with the CSV in the field `file` (format: [csv-upload-format.md](../csv-upload-format.md)).
New students are created, existing ones (same university ID) are updated, and teams are
created from the group column. Team names are numbered (**Team 1, Team 2, ...**, see
[Team names](#team-names)): `team 4`, `Team4` and `4` are all `Team 4`, and a row naming
any other team (such as `Alpha`) is skipped and reported in `errors`.

> A roster upload **never deletes submitted evaluations or clears evaluation links** (sponsor
> decision of 12 Oct 2026, API-3). It adds the students who are new and applies the team names in
> the file to students already in the course; students not in the file stay. A student who is moved
> to another team is taken out of the old team (both lists and counts are updated). A student who has
> **submitted or received evaluations keeps their team**, and the answer says so in `errors`, because a
> move would leave the saved evaluations pointing at a team they are no longer in; their team can be
> changed by hand. This is decided by the team the student is really in (their team id), not by
> the name stored on the student, and it is checked a second time just before each move; an evaluation
> saved in the few milliseconds between that check and the move is still a theoretical gap. Each
> student is written first, then added to the new team's list, then taken out of every other team's
> list, so a failed write leaves them somewhere consistent and uploading the file again finishes the
> job; every team's count in the course is recalculated at the end. A student id that appears twice in the file is added once (the first row) and
> reported. If the database saves only some of the new students, `students_failed` lists the ones it did
> not save and the message says so. Clearing evaluations is a separate, explicit action
> (`DELETE /courses/:course_id/evaluations/reset`).

**200** `{ "message", "students": [ids added], "students_updated": [...], "teams_created",
"team_names": [...], "students_failed": [...], "errors": [...] }`. Rows with problems come back in an
`errors` array, and the other rows are still added. **400** `VALIDATION_ERROR` when there
is no file, or the file has no usable rows (empty, header only, wrong column names, or every
row missing `student_id`, `name` or `email`); nothing is changed in that case, and the
message quotes up to three problem rows.

---

## 8. Teams — `/api/courses/:course_id/teams` 🔒

| Method and path | Body | Success |
|---|---|---|
| `GET .../teams` | — | **200** array of teams, with each member's student record **without** `evaluation_token` or its expiry |
| `POST .../teams` | `{ "teams": [{ "team_name": "Team 4", "team_status"? }, ...] }`. Only the name and status are read. Teams are created empty: add members with `POST .../teams/:team_id/students/:student_id` | **201** `{ "message": "Teams created.", "teams": [ids] }`. **400** `VALIDATION_ERROR` for a missing, blank or not numbered name (one bad name refuses the whole list), an unknown status, or a non-empty `students` list |
| `PUT .../teams/:team_id` | `team_name` and/or `team_status` (`Active` or `Inactive`); other fields are ignored | **200** `{ "message", "team" }`. Renaming also updates each member's `group_assignment`. **400** for a blank name, a new name that is not numbered (a team named before the rule keeps its name while the name is left alone) or an unknown status |
| `PUT .../students/:student_id/grade` | `{ "final_score": 0..100 }` or `{ "final_score": null }` (CICD-81: the instructor's final score for one student in the Contribution Multiplier report, used exactly as typed, not rounded; `null` goes back to the calculated grade) | **200** `{ "message", "student": { "_id", "student_id", "name", "final_grade_override" } }`. **400** `VALIDATION_ERROR` for anything that is not a finite number from 0 to 100 or `null`, or for an invalid student id. **404** for a student of another course (the student is looked up within the course in the URL) |
| `PUT .../teams/:team_id/grade` | `{ "team_grade": 0..100 }` or `{ "team_grade": null }` (CICD-81: the instructor's grade for the team, used by the Contribution Multiplier report; `null` goes back to the grade the report proposes) | **200** `{ "message", "team" }`. **400** `VALIDATION_ERROR` for anything that is not a finite number from 0 to 100 or `null` (a missing field, a string, `101`), or for an invalid team id. **404** for a team of another course (the team is looked up within the course in the URL) |
| `DELETE .../teams/:team_id` | — | **200** `{ "message" }`. **409** `CONSTRAINT_ERROR` if the team still has students |
| `DELETE .../teams` | — | **200** `{ "message", "teams_deleted" }`. Students are kept and unassigned |
| `POST .../teams/auto-assign` | — | **501** `NOT_IMPLEMENTED` |
| `POST .../teams/:team_id/students/:student_id` | — | **200** `{ "message", "team", "student" }`. **409** `DUPLICATE` if already a member |
| `DELETE .../teams/:team_id/students/:student_id` | — | **200** `{ "message", "team", "student" }`. **404** if not a member |

---

## 9. Evaluation management — `/api/courses/:course_id/evaluations` 🔒

Sending runs inside the request: emails go out one at a time, `EMAIL_SEND_INTERVAL_MS`
apart (11 s on staging, because Mailtrap's free plan allows one email every 10 s). A large
class therefore makes a long request, and the frontend waits only 3 minutes. A send or reminder that
cannot finish in `EMAIL_REQUEST_BUDGET_MS` (default 150 s; so at most 14 recipients at 11 s) is
refused up front with **400** `TOO_MANY_RECIPIENTS` and advice to send team by team, before any link
is issued or email sent. With no interval (`EMAIL_SEND_INTERVAL_MS` unset or 0) there is no limit.

### `POST .../evaluations/send` and `POST /courses/:course_id/teams/:team_id/evaluations/send`

Body (required): `{ "deadline": "2026-10-17T03:59:00.000Z", "deadline_zone": "America/New_York" }`.
`deadline` is an exact moment: an ISO date and time with `Z` or an offset, in the future, at most 366 days
ahead. `deadline_zone` is optional (default `UTC`); it must be an IANA zone and is used only to write the
deadline in emails. Anything else is **400** `VALIDATION_ERROR`, and nothing is sent or stored (CICD-67).

The send reaches only students who have **no active link and have not submitted**. Students with a
working link keep it and its deadline, and get no new email; students who have submitted are skipped. A student with
nobody to rate (alone on their team, or with no team assigned: the form would be empty
and a submission could never be accepted) is not invited either and is named in `no_teammates` (CICD-72). When nobody is left to invite and `no_teammates` is not
empty, the message is "Nobody was invited: the students left have nobody to rate." instead of "Nobody needs an invitation".
Each recipient's link is claimed with one conditional update before its email goes out, so two sends at
the same moment cannot both issue one; if the email fails, the link is given back, so a later send
reaches that student. The link's expiry is the deadline. After a send that emailed someone, the course
keeps `last_evaluation_deadline` and `last_evaluation_deadline_zone`, which prefill the next send.

**200**
```json
{ "message": "Evaluation invitations sent successfully.", "emails_sent": 2,
  "total_students": 3, "failed": ["Carol (carol@example.com): <error message>"],
  "deadline": "2026-10-17T03:59:00.000Z", "already_invited": 1, "already_submitted": 0,
  "no_teammates": [] }
```
`total_students` counts the recipients. When nobody needs an invitation the answer is still **200**,
with a message saying so and `emails_sent: 0`. Partial failures still answer 200: check `failed`, a list of `"Name (email): error"` strings. **404** no students in the course or team.

### `GET .../evaluations/send-preview` and `GET /courses/:course_id/teams/:team_id/evaluations/send-preview`

What the send above would do, without doing it (CICD-80): **200** `{ "no_teammates": ["<names>"], "will_invite": <count>, "estimated_seconds": <seconds> }`.
`no_teammates` names the students the send cannot reach because they have nobody to rate (alone on their team, or with
no team assigned); `will_invite` is how many students it would email (no active link, not submitted, someone to rate). `estimated_seconds` is about how long that send takes at the current pace: one `EMAIL_SEND_INTERVAL_MS` for every email after the first, `0` when emails are not spaced (CICD-86). The Evaluation Status dialog shows both while the send runs ("Sending 5 invitations. This takes about 45 seconds. Keep this page open.") with a bar that moves at that pace; the bar is an estimate, not a report of emails sent.
It uses the same students and the same rule as the send (`planInvitations`), and changes nothing: no link is issued and
no email is sent. The Send dialogs call it when they open and warn the instructor, who can then check the assignment
before choosing a deadline. **404** for a course that is not the caller's, or a team that is not in the course.

### `GET .../evaluations/status`

**200**
```json
{ "total_count": 3, "completed_count": 1, "pending_count": 2, "completion_rate": 33,
  "evaluations_sent": true,
  "students": [{ "student_id": "S001", "name": "Alice", "email": "...", "team": "Team A",
                 "completed": true, "last_activity": "...",
                 "id": "<ObjectId>", "team_id": "<ObjectId or null>", "resubmission_allowed": false,
                 "ratings_on_file": true }] }
```

A student counts as submitted (`completed`) when their submitted mark is set or evaluations by them exist; send,
reminders, extend and resubmit use the same rule (CICD-70). The mark survives the deletion of the evaluations a
student wrote (which happens when the people they rated are deleted); only a reset clears it. `ratings_on_file`
is `false` for a student who has the mark but no evaluations, and `last_activity` is then `null`. The counts are
the enrolled students who submitted. For such a student **Allow resubmission** works, and the next submission
fills in their ratings. A student who has not submitted and has nobody to rate (alone on their team, or with no team) has
`nobody_to_rate: true` on their row and is left out of `total_count`, `completed_count`, `pending_count` and the
rate, so the course can reach 100% (CICD-72); one who submitted before their team shrank still counts. Before anything
is sent the answer has `evaluations_sent: false`, no rows, and `no_teammates: ["<names>"]` naming the students a send
cannot invite.

### `POST .../evaluations/remind`

Body (optional): `{ "student_ids": [...] }` reminds only those students; without it everyone who
hasn't submitted is considered. A reminder goes only to students whose link is still active, reuses that
link, and never changes it or its deadline (CICD-67); the email shows the deadline in the zone of the send
that invited the student. **200** `{ "message", "reminders_sent", "total_reminded", "failed": [...],
"deadline_passed": ["<names>"], "not_invited": <count>, "no_teammates": ["<names>"] }`: students whose deadline
has passed need an extension first, students never invited need a send, and students with nobody to rate (alone on
their team, or with no team) are named and never reminded or counted as not invited (CICD-72). A student marked as submitted is not reminded (CICD-70). `reminders_sent: 0` when everyone is done.

### `POST .../evaluations/extend`

Gives more time with a new link (CICD-68). Body: `{ "deadline", "deadline_zone", "scope": "student" | "team" |
"unsubmitted", "student_id" | "team_id" }` (the id the scope needs). The deadline is checked like a send's.
Students in scope who were invited (active or expired link) and have not submitted are each emailed a new
link; only after that email went out is the new link swapped in, and only if the student's link is still
the one read before (compare-and-set), so a failed email leaves the old link working and two overlapping
extensions cannot both win. The old link then answers **404**. Students who submitted are never changed;
students never invited are skipped (they need a send), and so are students with nobody to rate (CICD-72). Pacing and
the recipient limit apply.

**200** `{ "message", "extended": ["<names>"], "failed": ["Name (email): reason"], "skipped": { "submitted",
"not_invited", "changed", "no_teammates" }, "deadline" }`: `changed` counts students whose link changed while their email
went out (they submitted, or another extension won); their new link was not activated. **400**
`VALIDATION_ERROR` for a bad deadline, scope or id; **404** for a student or team not in this course.

### `POST /courses/:course_id/students/:student_id/evaluations/resubmit`

Allows one student who has submitted to submit again (CICD-68). Body: `{ "deadline", "deadline_zone" }`.
A new link is emailed first; then it is swapped in with `resubmission_allowed` set, and the old link dies.
The student's form then opens normally and the token status reports `completed: false`. Their next
submission replaces their earlier evaluations and clears the approval, all or nothing in a transaction
(on a database without transactions, best effort: a failed save puts the earlier evaluations and the
approval back); no copy of the earlier evaluations is kept. **200** `{ "message", "deadline" }` · **400** · **404** · **409**
`NOT_SUBMITTED` · **409** `LINK_CHANGED` · **502** `EMAIL_FAILED`.

### `DELETE .../evaluations/reset`

Deletes every evaluation in the course and clears all tokens, each student's submitted mark and any approved resubmission, so old links stop working and the next send reaches everyone again. It also clears the grades the instructor typed in the Contribution Multiplier report for this course (each student's `final_grade_override` and each team's `team_grade`), because they belong to the round being cleared (CICD-87); a roster upload does not clear them.
**200** `{ "message", "tokens_cleared", "evaluations_deleted", "grades_cleared" }` (`grades_cleared`: typed final scores plus typed team grades).

---

## 10. Reports — `/api/courses/:course_id/reports` 🔒

No report carries an `evaluation_token`, on a student or on an evaluation, nested ones included (CICD-94).

### `GET .../reports` (and `POST .../reports/generate`)

| Query parameter | Default | Meaning |
|---|---|---|
| `gradingMethod` | `curved` | `curved` (the default, the sponsor's method), `mean` (the regular method) or `multiplier` (the Contribution Multiplier, the team's proposal; CICD-81) |

The old `boostFactor` and `protectionThreshold` parameters are ignored: the curve has fixed parameters.

**Scoring.** Each student's score is the mean of all ratings they received, as a
percentage (mean × 20). Participation is rated 1–5 like every other criterion (D-19, fixed 17 Oct 2026). Letter
grades: A ≥ 90, B ≥ 80, C ≥ 70, D ≥ 60, otherwise F.

**Curved grading (the default; CICD-75, the sponsor's sheet of 19 Oct 2026).** The class is standardised to a
target mean of 85 and a target standard deviation of 20: with *S* a student's score as above, *m* the mean and *s*
the population standard deviation of the scores of the students who have evaluations, the final score is
`85 + 20 × (S − m) ÷ s`, at most 100 and at least 0. If every score is the same (*s* = 0) everyone gets 85. With
fewer than two students who have evaluations nothing is curved and `gradingSettings.curveApplied` is `false`. A student
with no evaluations is not part of the statistics and has no grade. The choices that the sheet does not state were
made by the team, with the three defaults shown to the sponsor: the whole class (not each team), the cap at 100
and the 85 for equal scores; they are to be confirmed with her. `mean` returns the plain scores. The per-student and
per-team report endpoints below always show the regular scores.

**Contribution Multiplier (`gradingMethod=multiplier`; CICD-81, built before the sponsor's decision at Khoa's request).** The rule is in
`docs/requirements/contribution-multiplier-proposal.md`, the constants (cap 1.00, flag below 70) in `utils/contributionMultiplier.js`. Each team is
graded on its own, not against the rest of the class. A student's `contributionScore` is the median of the scores of the
ratings they received (a rating's score is the mean of its six criteria × 20; their own rating of themselves is not used).
The team grade is the instructor's (`Team.team_grade`, set with `PUT .../teams/:team_id/grade`) or, when none is set, the highest
`contributionScore` in the team. `multiplier` = the student's score ÷ the average score of the other scored teammates, at most 1
(1 for a student alone, and for a student with no team, who is graded alone). `finalScore` = `teamGrade × multiplier`, rounded to the nearest 5 (halves up, at most 100; so it can end up to 2.5 above
`teamGrade`, e.g. 99 becomes 100). There is no floor: a student the multiplier takes below 70 (and below `teamGrade`) keeps
the real grade and has `flagged: true` (checked on the rounded grade, and only for a multiplier below 1), so the instructor can review the ratings behind it. A student nobody rated has `contributionScore`, `multiplier` and the grade of `null`
and keeps `letterGrade: "No evaluations"`. `originalScore` stays the pooled mean, and the other methods' responses are unchanged. In this
method each student also has `contributionScore`, `multiplier`, `flagged`, `teamGrade` and `teamGradeSource` (`automatic` or `instructor`),
each team has `teamGrade`, `teamGradeSource` (`null` when nobody in the team has a rating and no grade was set),
`automaticTeamGrade` (the proposed grade, `null` when nobody has a rating) and `team_grade` (the instructor's grade or `null`),
`summary.flaggedStudents` counts the flagged students, `gradingSettings` is `{ "cap": 1, "flagBelow": 70 }`, and the CSV export has a
`Flag` column ("Review: grade below 70" for a flagged student). The instructor can replace the final score of any student
(`PUT .../students/:student_id/grade`, stored as `Student.final_grade_override`, `null` = calculated): in this method the student's
`finalScore` is then the typed number, `finalScoreSource` is `instructor` (otherwise `calculated`, or `null` when nobody rated the
student and no score was typed), `calculatedScore` is the grade the formula gives (`null` without ratings), `flagged` is `false`
and `letterGrade` follows the typed score. A student with a typed score counts as graded in the class average, the grade
distribution and the team average (`summary.studentsWithEvaluations` still counts only students somebody rated). The other
methods ignore the typed score. The CSV has `Calculated Score` and `Final Score Source` columns.

**200**
```json
{
  "course": { ... },
  "students": [{ "...student fields": "", "originalScore": 79.17, "finalScore": 79.17,
                 "letterGrade": "C", "evaluationsReceived": 2, "improvement": 0,
                 "evaluationDetails": [{ "...evaluation": "",
                   "aiFlags": { "allFive": false, "concerning": true, "flagged": true } }] }],
  "teams": [{ "...team fields": "", "students": [...], "averageScore": 70,
              "letterGrade": "C" }],
  "summary": { "totalStudents": 8, "studentsWithEvaluations": 8, "averageScore": 74.5,
               "gradeDistribution": { "A": 1, "B": 2, "C": 2, "D": 2, "F": 1 } },
  "gradingMethod": "curved",
  "gradingSettings": { "targetMean": 85, "targetStandardDeviation": 20, "curveApplied": true,
                       "classStats": { "mean": 70, "standardDeviation": 18.71,
                                       "targetMean": 85, "targetStandardDeviation": 20 } }
}
```
With `gradingMethod=mean`, `gradingSettings` is `null` and `improvement` is 0. `improvement` is the final score
minus the original score; with the curve it can be negative.
With no students or no evaluations yet, the response has a `message` and empty lists.
`aiFlags.flagged` is true when all five 1–5 ratings are 5, or when the feedback contains
a word from the professor's list (substring match, ignoring case).

### `GET .../reports/download`

Same query parameters. Returns `text/csv; charset=utf-8` as
`course_<id>_report.csv` with the columns Student ID, Name, Email, Team, Original
Score, Final Score, Letter Grade, Evaluations Received, Improvement (with `gradingMethod=multiplier`: Student ID, Name, Email, Team,
Original Score, Contribution Score, Team Grade, Team Grade Source, Multiplier, Final Score, Letter Grade, Evaluations Received).
Fields are quoted per
RFC 4180, and text starting with `=`, `+`, `-` or `@` gets a leading `'` so spreadsheets
don't run it as a formula.

### `GET .../reports/student/:student_id`

`:student_id` is the **university ID**. **200** `{ "student", "meanScore", "letterGrade",
"evaluationsReceived", "evaluationsGiven", "detailedEvaluations": [...] }` · **404** unknown.

### `GET .../reports/team/:team_id`

**200** `{ "team", "members": [{ ..., "meanScore", "letterGrade", "evaluationsReceived" }],
"teamAverage", "teamLetterGrade" }` · **404** the team does not exist **in this course**.

---

## 11. Student evaluation — `/api/evaluate/:token` 🎟

These are the only endpoints students use. The token comes from the invitation email.

### `GET /evaluate/:token`

**200** the form:
```json
{
  "evaluator": { "name": "Alice", "student_id": "S001", "team": "Team A" },
  "course": { "name": "...", "number": "...", "section": "...", "semester": "..." },
  "teammates": [{ "_id": "<ObjectId>", "name": "Bob", "student_id": "S002" }],
  "rubric": { "title": "...", "criteria": [ ... ] },
  "token": "<token>",
  "deadline": "2026-10-17T03:59:00.000Z"
}
```
Teammates are the other members of the student's team; a student with no team has none (the list is empty and a
submission is refused with `NO_TEAMMATES`, CICD-79). If already submitted: **200** `{ "message": "Evaluation already
completed.", "completed": true, "submitted_at": "...", "deadline": "..." }`. **404**
`EVALUATION_CANCELLED` for an unknown or reset token. **410** `EVALUATION_LINK_EXPIRED`
("The deadline for this evaluation has passed. Ask your instructor for an extension.") once the deadline has passed; the token status (`GET /evaluate/:token/status`) and the
submission answer the same, and the status also carries `deadline`.

### `POST /evaluate/:token`

```json
{
  "evaluations": [{
    "student_id": "<teammate ObjectId>",
    "ratings": { "professionalism": 4, "communication": 4, "work_ethic": 5,
                 "content_knowledge_skills": 4, "overall_contribution": 4, "participation": 3 },
    "overall_feedback": "Reliable teammate, always met deadlines."
  }]
}
```
Ratings, `participation` included, are whole numbers 1–5 (D-19, fixed 17 Oct 2026: it was 1–4); 4.5, "4", `true`, 0 or 6 get a 400. `overall_feedback` must be text of 50 to 500
characters once spaces at both ends are removed (FR-14, D-22 fixed 25 Oct 2026; the limits are in `config/rubric.js`). Every evaluation is validated before any is
saved (FR-16), and they are saved together in one transaction (or, on a database without
transactions, one by one with a rollback if anything fails), so a submission is all-or-nothing. A
unique index on evaluator, student and course makes two requests at the same moment save once:
the second gets the 409 below. The `student_id`s must be exactly the
teammates the form lists (the rest of the team; none without a team),
each once: rating yourself, someone else, the same teammate twice, or leaving a teammate out
is a **400** `VALIDATION_ERROR` (API-2). The save also checks, inside the same all-or-nothing step, that
the link is still the student's and still before its deadline; if an extension replaced it or the
deadline passed meanwhile, nothing is saved and the answer is **409** `LINK_CHANGED`. With an approved
resubmission the new evaluations replace the earlier ones (CICD-68).

**201** `{ "message": "Evaluation submitted successfully.", "evaluations_count": 2,
"submitted_at": "..." }` · **400** `VALIDATION_ERROR` · **404** `EVALUATION_CANCELLED` ·
**409** `ALREADY_COMPLETED` · **409** `LINK_CHANGED` · **410** `EVALUATION_LINK_EXPIRED`.

### `GET /evaluate/:token/status`

**200** `{ "valid": true, "completed": false, "student_name": "Alice", "course_name":
"..." }` · **404** `INVALID_TOKEN` · **410** `EVALUATION_LINK_EXPIRED`.

---

## 12. Not implemented

`/auth/verify-mfa`, `/courses/:course_id/teams/auto-assign` and the three
`/ai/*` endpoints are routed but return **501**. The frontend's AI-flagging feature does
not use `/ai/*`; flags are computed inside the course report (section 10).

## 13. Known API issues

Found while writing this document. Defect IDs refer to the
[technical assessment report](../technical-assessment/technical-assessment-report.md).

| # | Issue | Risk |
|---|---|---|
| API-1 | **Fixed (CICD-17).** Tokens were generated with `Math.random()`, never expired, and were written to the request log | Tokens now come from `crypto.randomBytes(32)`, expire at the evaluation deadline the instructor sets with each send (CICD-67), and are redacted from logs. Links sent before the fix have no expiry and are refused until the professor sends again |
| API-2 | **Fixed (CICD-18).** `POST /evaluate/:token` did not check that each `student_id` is one of the evaluator's teammates, or that it appears only once | Submissions must now cover exactly the teammates the form lists, each once; anything else is a 400 and nothing is saved |
| API-3 | **Fixed (CICD-19, then CICD-66).** Uploading a roster deleted every submitted evaluation in the course. An empty or unusable file, or a database error, stopped deleting anything in CICD-19; a successful upload no longer deletes or clears anything either, following the sponsor's decision of 12 Oct 2026 | Re-uploading or updating a roster mid-evaluation keeps student work and the links already sent |
| API-4 | **Fixed (CICD-45).** `PUT .../students/:student_id`, `PUT .../teams/:team_id` and `POST .../teams` saved the request body as sent, and the team list returned each member's evaluation token | They now read only the editable fields, teams are created empty (members go through the add-student endpoint, which checks the course), and the team list omits tokens. The team report is now looked up within the course (CICD-51) |
| API-5 | **Fixed (CICD-34).** There was no rate limiting on `/auth/login`, `/auth/reset-password` or `/evaluate/*` | Limits are now in place (see the table in §1) and the API has a general limit. Per-address only, in memory |
| API-6 | 500 responses include the raw internal error message | Can leak database or library details |
| API-7 | Sending invitations and reminders happens inside the HTTP request | About 16 students fit in the frontend's 3-minute timeout on staging's email pace |
| API-9 | **Fixed (CICD-24).** Request body and query values went straight into MongoDB filters, so an object such as `{"$ne": null}` acted as an operator (CodeQL `js/sql-injection`). The worst case was `POST /auth/update-password`: `{"token": {"$ne": null}}` matched any professor with a pending password reset, so an attacker who requested a reset for a victim's email could set that account's password | Login, registration, password reset and update, course list, create and update, and manual student add now require text and return 400 otherwise, before any query; course search text is matched literally; `updateStudent` looks students up by ObjectId |
| API-8 | `remindEvaluations` builds its query with `_id` twice, so the second key replaces the first and `student_ids` is ignored | Latent: the frontend never sends `student_ids` today, but a client that does would email every student who hasn't submitted |
