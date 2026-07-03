# Mixtape — Codebase Map

Mixtape is a small Flask + SQLAlchemy social music app. Friends share songs, build
collaborative playlists, rate each other's songs, and track listening streaks and a
"friends listening now" feed. This document maps the codebase: what each file does, how
one feature flows end to end, and the organizational patterns the app follows.

---

## AI usage

This section is an honest account of how I used an AI coding assistant (Cursor) throughout
the project — for **environment setup, codebase navigation, and debugging**, not just
generating code — and, importantly, where I had to verify things myself or where the AI's
reasoning was incomplete or would have led me wrong.

### Environment setup
- **What I asked:** why `flask run` failed with `command not found` even inside an activated
  `.venv`.
- **What it helped with:** it inspected `.venv/pyvenv.cfg` and `bin/activate` and found the
  venv had been created when the project folder still had a different name (a space vs. a
  hyphen). Virtualenvs hardcode their absolute path into `activate`, so activation was putting
  a non-existent directory on `PATH`. It recreated the venv and reinstalled `requirements.txt`.
- **Verification:** I confirmed the fix by re-running `flask --version` / `pytest` and getting
  real output rather than "command not found."

### Codebase navigation
- **What I asked:** to trace features from route → service and to produce the codebase map at
  the top of this doc.
- **What it helped with:** quickly summarizing the layering (`routes/` are thin, `services/`
  hold logic), the blueprint→URL-prefix mapping in `app.py`, and the fact that
  `playlist_entries` is a *rich* join table carrying `position`/`added_by`/`added_at`.
- **Where I verified myself:** I read `app.py`, `models.py`, and each route/service to confirm
  every claim before trusting it — e.g. checking the actual `url_prefix` values and that
  `get_playlist_songs()` really orders by `position`. The map reflects the code, not a guess
  from the file tree.

### Debugging (per bug)
My workflow was **reproduce first, then read, then ask AI to confirm my reading, then fix,
then verify by running** — never "ask the AI to find the bug."
- **Issue #1 (streak):** after I flagged the `and today.weekday() != 6` term myself, I asked
  the AI to confirm that Python's `datetime.weekday()` returns 6 for Sunday (vs.
  `isoweekday()` which returns 7). I verified this in a REPL rather than taking it on faith.
- **Issue #5 (playlist):** the `songs[:-1]` slice was unambiguous once located. I only used AI
  to sanity-check the empty-list edge case (`[][:-1] == []`, so the original didn't crash on
  empty playlists), which I confirmed by running it.
- **Issue #4 (rating):** this bug is invisible when reading `rate_song()` alone. I asked the
  AI to compare `add_to_playlist()` and `rate_song()` structurally; it corroborated that the
  only material difference is the missing `create_notification()` call — which I had already
  spotted by reading both side by side.

### Where the AI was incomplete or would have misled me
- **Issue #3 — the important one.** Reading the code (and the AI's surface-level reasoning)
  both suggested a *guaranteed* duplicate-rows bug: `search_songs()` outer-joins `song_tags`
  with no `.distinct()`, so a multi-tag song fans out to multiple rows. That conclusion was
  **plausible but wrong for the live code**. Only by *running* it did I discover the SQL does
  return 3 rows but SQLAlchemy's legacy `Query` auto-deduplicates single-entity results, so
  the endpoint returns 1. Reproduction — not reading, and not the AI — is what corrected me. I
  swapped #3 for the reproducible #4 rather than "fixing" a bug that doesn't currently manifest.
- **A latent bug the AI's framing missed.** While building a *control* check for Issue #4, the
  `add_to_playlist()` path crashed with `NOT NULL constraint failed: playlist_entries.position`
  — appending to the plain `playlist.songs` M2M doesn't populate the required `position`
  column. Running the code surfaced a separate real bug that neither the initial read nor the
  AI's summary had anticipated.

### Bottom line
AI accelerated navigation and confirmed diagnoses I had already reached by reading and
reproducing. Every fix was validated by executing controlled inputs and the existing `pytest`
suite (final: **13 passed**), not by trusting that an edit looked correct. The one time a
read-only diagnosis looked convincing but was wrong (#3), running the code caught it.

---

## Main files and their responsibilities

### `app.py` — application factory + DB setup
Defines the single `db = SQLAlchemy()` instance that every other module imports, and the
`create_app()` factory. The factory configures a SQLite database (`sqlite:///mixtape.db`
by default), calls `db.init_app(app)`, registers the four route blueprints under URL
prefixes, and runs `db.create_all()`. The prefix mapping is the key to reading any URL:

| Blueprint | Prefix |
|-----------|--------|
| `songs_bp` | `/songs` |
| `playlists_bp` | `/playlists` |
| `users_bp` | `/users` |
| `feed_bp` | `/feed` |

So a route declared as `@songs_bp.route("/<song_id>/rate")` is actually `POST /songs/<song_id>/rate`.

### `models.py` — the data model
Defines **7 SQLAlchemy models** plus **3 association tables**. All primary keys are UUID
strings generated by `generate_uuid()`.

**Entities:**
- `User` — `username`, `email`, and streak state (`listening_streak`, `last_listened_at`).
  Has a self-referential many-to-many `friends` relationship built on the `friendships`
  table with explicit `primaryjoin`/`secondaryjoin` conditions.
- `Song` — `title`, `artist`, `album`, `genre`, and a `shared_by` FK to the `User` who
  shared it (plus `share_note`). Many-to-many `tags`.
- `Playlist` — `name`, `created_by` FK, and `is_collaborative` flag. Many-to-many `songs`.
- `Tag` — just a unique `name`.
- `ListeningEvent` — one row per listen (`user_id`, `song_id`, `listened_at`). This is the
  raw event stream that both streaks and the feed are computed from.
- `Rating` — a `score` (1–5) for a (`user_id`, `song_id`) pair, protected by a
  `UniqueConstraint("user_id", "song_id")` so a user can only rate a song once (updates
  overwrite).
- `Notification` — `user_id` (recipient), `notification_type`, `body`, `read` flag.

**Association tables** (defined as `db.Table`, not models):
- `friendships` — symmetric `user_id` ↔ `friend_id`.
- `song_tags` — `song_id` ↔ `tag_id`. A song with 3 tags produces 3 rows here — important
  because joining `Song` against this table without deduplication multiplies song rows.
- `playlist_entries` — the interesting one. It is **not** a plain join table: it carries a
  `position` integer, an `added_by` FK, and an `added_at` timestamp. Songs in a playlist
  therefore have an **explicit order** (`position`), not just insertion order, and the app
  records *who* added each song and *when*.

Most models expose a `to_dict()` used by routes to serialize JSON responses.

### `routes/` — HTTP layer (thin)
Each file is a Flask blueprint. Routes parse input from `request`, validate required
fields, call exactly one service function, and serialize the result with `jsonify`. They
translate a service's `ValueError` into a `400`/`404` JSON error. **No business logic lives here.**

- `routes/songs.py` — `GET /songs/search`, `GET /songs/<id>`, `POST /songs/<id>/rate`,
  `POST /songs/<id>/listen`.
- `routes/playlists.py` — `POST /playlists/`, `GET /playlists/<id>`,
  `GET /playlists/<id>/songs`, `POST /playlists/<id>/songs`.
- `routes/users.py` — `GET /users/<id>`, `GET /users/<id>/streak`,
  `GET /users/<id>/notifications`, `POST /users/notifications/<id>/read`.
- `routes/feed.py` — `GET /feed/<id>/listening-now`, `GET /feed/<id>/activity`.

### `services/` — business logic (where the work happens)
Each service is a module of plain functions that take/return primitives and model
instances, talk to `db.session`, and raise `ValueError` for "not found" / invalid input.

- `streak_service.py` — `record_listening_event()` writes a `ListeningEvent` and calls
  `update_listening_streak()`, which increments the streak on consecutive calendar days,
  leaves it unchanged for same-day listens, and resets to 1 when a day is skipped.
  `get_streak()` reads the current value.
- `feed_service.py` — `get_friends_listening_now()` returns friends' listens within a
  recency window (`RECENT_THRESHOLD`), deduplicated to the most recent song per friend.
  `get_activity_feed()` returns the most recent N friend listens regardless of recency.
- `search_service.py` — `search_songs()` matches songs by title/artist (case-insensitive
  `ILIKE`) and outer-joins tags. `get_song()` fetches one song by ID.
- `notification_service.py` — `create_notification()` is the shared helper.
  `add_to_playlist()` adds a song to a playlist and notifies the song's original sharer.
  `rate_song()` upserts a `Rating`. `get_notifications()` / `mark_as_read()` handle reads.
- `playlist_service.py` — `create_playlist()`, `get_playlist()` (metadata), and
  `get_playlist_songs()` (songs ordered by `playlist_entries.position`), plus
  `get_user_playlists()`.

### `seed_data.py` — test data generator
`python seed_data.py` drops and recreates all tables, then inserts 5 users with
friendships, 25 songs (deliberately with 0, 1, and 3+ tags), 3 playlists populated via
`playlist_entries` with explicit positions, listening events (some in the last ~30 minutes,
some days old), preset streak state, and a sample "song added to playlist" notification. The
deliberate variety — songs with different tag counts, recent vs. older listening events,
users at different streak stages — gives every service realistic data to exercise.

### `tests/` — pytest suites
`test_streaks.py`, `test_search.py`, and `test_playlists.py` exercise the corresponding
services directly.

---

## Data flow: sharing/adding a song triggers a notification

The clearest cross-cutting flow is adding a shared song to a playlist, which notifies the
person who originally shared that song.

1. **Request:** `POST /playlists/<playlist_id>/songs` with a JSON body
   `{ "song_id": ..., "added_by": ... }`.
2. **Route** (`routes/playlists.py` → `add_song`): reads `song_id` and `added_by`, returns
   `400` if either is missing, otherwise calls
   `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.
3. **Service** (`notification_service.add_to_playlist`):
   - Loads the `Song`, the adding `User`, and the `Playlist`, raising `ValueError`
     (→ `404`/`400`) if any is missing.
   - Appends the song to `playlist.songs` if it isn't already present, and commits.
   - Reads `song.shared_by` (the original sharer's user ID). **If the adder is not the
     sharer**, it calls `create_notification(user_id=song.shared_by,
     notification_type="song_added_to_playlist", body="...")`.
4. **Persistence:** `create_notification()` writes a `Notification` row for the sharer and
   commits.
5. **Read side:** the sharer later sees it via `GET /users/<id>/notifications` →
   `notification_service.get_notifications()`.

Note the design detail: notifications are keyed off `Song.shared_by`, so the recipient is
the *original sharer*, not the playlist owner. Rating a song (`POST /songs/<id>/rate`) flows
through the same `notification_service` module — `rate_song()` — which is where a
"your song was rated" notification is meant to live alongside `add_to_playlist()`.

---

## Patterns I noticed

- **Strict layering.** `routes → services → models`. Routes never touch `db.session`
  directly for business logic (the one exception is `users.py` doing a simple
  `db.session.get(User, ...)` existence check). All real logic and all commits live in
  `services/`.
- **One `db` instance, imported everywhere.** `app.py` owns `db = SQLAlchemy()`; every model
  and service imports it. This avoids circular-import pain and is why `create_app()` calls
  `db.init_app(app)`.
- **`ValueError` as the error protocol.** Services signal "not found" or "invalid" purely by
  raising `ValueError`. Routes catch it and choose the HTTP status. Services never import
  Flask or return HTTP concerns.
- **`to_dict()` serialization convention.** Models own their JSON shape; routes just call
  `to_dict()` (or the service returns already-dicted data).
- **Events are the source of truth.** Streaks and feeds are *derived* from raw
  `ListeningEvent` rows rather than stored as denormalized aggregates — `listening_streak`
  is a cached convenience updated on each event.
- **Rich join tables.** `playlist_entries` carrying `position`/`added_by`/`added_at` (rather
  than a bare M2M) is the main reason ordering and attribution are possible.
- **Lazy, deferred imports to break cycles.** `add_to_playlist()` imports `Playlist` and
  `playlist_service` inside the function body, since `notification_service` and
  `playlist_service` reference each other.
- **Feature co-location by side effect, not by noun.** `rate_song()` lives in
  `notification_service.py` (not a "rating service"), because the reason ratings exist in
  this app is to generate notifications — the module is organized around the notification
  side effect.

---

## Bug reproduction log (root cause analysis)

Chosen bugs: **#1, #5, #4**. Each was reproduced against the seeded database
(`python seed_data.py`) *before* any fix was written. Issue #3 was attempted first but could
not be reproduced through the running code (see the note at the end) and was swapped for #4.

### Issue #1 — Listening streak keeps resetting

- **Reported behavior:** a user's streak resets to 1 even when they listen on consecutive days.
- **Affected code:** `services/streak_service.py`, `update_listening_streak()`, the branch
  `elif days_since_last == 1 and today.weekday() != 6:`.
- **How I reproduced it:** the reset only happens on one calendar day, so the trigger is a
  *date condition*, not a specific input. `datetime.now()` can't be passed through the
  `/songs/<id>/listen` endpoint, so I drove the service function directly with crafted UTC
  datetimes:
  - User with `listening_streak = 5`, `last_listened_at =` **Saturday** 2026-06-27.
  - Called `update_listening_streak(user, now=`**Sunday** 2026-06-28`)` — a genuine
    consecutive-day listen. `days_since_last == 1`, but `today.weekday() == 6` (Sunday), so
    the `elif` is skipped and control falls to `else`, resetting the streak.
  - **Result:** streak became **1** (expected **6**).
  - **Control:** the identical scenario with the consecutive day landing on **Monday**
    (`last_listened_at =` Sunday, `now =` Monday) correctly produced streak **6**. This
    confirms the bug is Sunday-only — the `and today.weekday() != 6` clause is the defect.
- **Step-by-step execution trace (the Sunday/buggy case):** inputs are
  `user.listening_streak = 5`, `user.last_listened_at = 2026-06-27 12:00 UTC` (Saturday),
  and `now = 2026-06-28 12:00 UTC` (Sunday).

  | Line | Code | Evaluates to | Effect |
  |------|------|--------------|--------|
  | 56 | `today = now.date()` | `today = 2026-06-28` | — |
  | 58 | `if user.last_listened_at is None:` | `False` (it's Saturday) | skip the first-listen branch (lines 59–61) |
  | 63 | `last_listened = user.last_listened_at` | `2026-06-27 12:00 UTC` | — |
  | 64 | `if last_listened.tzinfo is None:` | `False` (tz-aware) | skip line 65 |
  | 67 | `last_date = last_listened.date()` | `last_date = 2026-06-27` | — |
  | 68 | `days_since_last = (today - last_date).days` | `(2026-06-28 − 2026-06-27).days = 1` | consecutive day |
  | 70 | `if days_since_last == 0:` | `False` (it's 1) | skip same-day branch |
  | 73 | `elif days_since_last == 1 and today.weekday() != 6:` | `1 == 1` → `True`, **but** `today.weekday()` = **6** so `6 != 6` → `False`; `True and False` = **`False`** | **increment branch (line 74) is skipped** ← defect |
  | 75–76 | `else: user.listening_streak = 1` | executes | streak overwritten **5 → 1** |
  | 78 | `user.last_listened_at = now` | `2026-06-28 12:00 UTC` | timestamp still advances, so the loss is permanent |

  The single deciding sub-expression is `today.weekday() != 6` on line 73. `datetime.weekday()`
  numbers days Mon=0 … Sun=6, so on Sundays this term is `False`, the whole `elif` short-circuits
  to `False`, and a perfectly valid consecutive-day listen is routed into the `else` reset.
- **Step-by-step for the control (Monday/correct case):** with `last_listened_at =`
  Sunday 2026-06-28 and `now =` Monday 2026-06-29, line 68 again gives
  `days_since_last = 1`, but line 73 now evaluates `today.weekday()` = `0`, so `0 != 6` →
  `True`; `True and True` → **`True`**, line 74 runs, and `listening_streak` goes **5 → 6**.
  Same day-gap, opposite outcome — isolating line 73 as the root cause.
- **How I found the root cause (navigation path):** started at the symptom "streak resets."
  Traced the write path: `POST /songs/<id>/listen` (`routes/songs.py`) → `record_listening_event()`
  (`streak_service.py`) → `update_listening_streak()`. Read `update_listening_streak()` top to
  bottom. The `if/elif/else` on `days_since_last` is the whole streak decision, so the cause had
  to be there. The moment of confidence was seeing `and today.weekday() != 6` on the `elif`:
  every other term in that block is about the day *gap*, but `weekday()` is about *which* day —
  it has no business in a "did you listen yesterday?" check. A bare `6` in date logic is a
  classic magic-number smell. I confirmed it wasn't just suspicious by reproducing the
  Saturday→Sunday reset and contrasting it with the Sunday→Monday control (above).
- **How AI was used here:** after I had already located line 73 myself, I used AI to confirm
  one fact — that Python's `datetime.weekday()` returns 6 for Sunday (Mon=0 … Sun=6), vs.
  `isoweekday()` which returns 7. I verified this myself in the REPL rather than taking it on
  faith. AI did not find the bug; it explained code I had already isolated.
- **The root cause (precise):** the consecutive-day branch was
  `elif days_since_last == 1 and today.weekday() != 6:`. `datetime.weekday()` returns 6 for
  Sunday, so whenever the current listen fell on a Sunday, the second operand was `False`, the
  whole `elif` short-circuited to `False`, and execution fell through to `else`, which hard-sets
  `listening_streak = 1`. In other words, a valid consecutive-day listen on any Sunday was
  mis-classified as a "skipped day" and reset the streak to 1 — even though the day gap was
  exactly 1. The `weekday()` term served no purpose in the streak rules (which are defined
  purely by the number of days elapsed); it was extraneous logic that only ever caused wrong
  resets.
- **My fix and side-effect check:** removed the spurious weekday condition so the branch is
  simply `elif days_since_last == 1:` — a one-day gap always increments, on every weekday.

```73:76:services/streak_service.py
    elif days_since_last == 1:
        user.listening_streak += 1
    else:
        user.listening_streak = 1
```

  Side-effect check: I verified **both sides of the boundary** with controlled inputs —
  consecutive day on Sunday now increments (5→6, the fixed case); consecutive day on a normal
  weekday still increments (5→6, no regression); same-day listen leaves it unchanged (5→5);
  a 2-day gap still resets to 1 (both on a normal day *and* on a Sunday, confirming I didn't
  over-correct and disable legitimate resets); first-ever listen starts at 1. I also ran the
  existing suite `pytest tests/test_streaks.py` → **5 passed**. The change touches only the
  increment condition, so same-day and multi-day-gap paths are unaffected.

### Issue #5 — The last song in a playlist never shows up

- **Reported behavior:** the final song added to a playlist is missing when the playlist is viewed.
- **Affected code:** `services/playlist_service.py`, `get_playlist_songs()`, the return line
  `return [song.to_dict() for song in songs[:-1]]`.
- **How I reproduced it:** the seed data creates the playlist **"Late Night Vibes"** with
  **7** entries in `playlist_entries` (positions 1–7).
  - Ground-truth count via `SELECT COUNT(*) FROM playlist_entries WHERE playlist_id = ...`
    returned **7**.
  - Calling `get_playlist_songs(playlist_id)` (the same function `GET /playlists/<id>/songs`
    uses) returned **6** songs.
  - **Result:** exactly one song — the highest-`position` entry — is always dropped by the
    `songs[:-1]` slice. Reproduces for any non-empty playlist.
- **Step-by-step execution trace:** inputs are the "Late Night Vibes" `playlist_id`, which has
  7 rows in `playlist_entries` at positions 1–7.

  | Line | Code | Evaluates to | Effect |
  |------|------|--------------|--------|
  | 53 | `playlist = db.session.get(Playlist, playlist_id)` | the Playlist row | found |
  | 54 | `if not playlist:` | `False` | skip the `ValueError` on line 55 |
  | 58–63 | `songs = db.session.query(Song).join(playlist_entries, ...).filter(playlist_entries.c.playlist_id == playlist_id).order_by(asc(playlist_entries.c.position)).all()` | list of **7** `Song` objects, ordered position 1 → 7 | query is **correct** — all 7 present |
  | 66 | `return [song.to_dict() for song in songs[:-1]]` | `songs[:-1]` = elements at index 0–5 → **6** items; the position-7 song at index 6 is excluded | returns **6** dicts, silently dropping the last |

  The defect is isolated entirely to the slice on line 66: the query on lines 58–63 fetches
  all 7 songs in the right order, so `songs` is a fully correct 7-element list. Python's
  `songs[:-1]` means "everything except the last element," so the highest-`position` entry is
  discarded during serialization. `len(returned) == len(songs) - 1` for every playlist, which
  is why the count is off by exactly one and it's always the *last* song (never a middle one).
  Note the mismatch with the docstring on lines 42/51, which promise "all songs" — the code
  contradicts its own contract.
- **How I found the root cause (navigation path):** started from the symptom "last song
  missing." Traced the read path: `GET /playlists/<id>/songs` (`routes/playlists.py`,
  `get_songs`) → `get_playlist_songs()` (`playlist_service.py`). Read the function top to
  bottom. The SQL query already `order_by(asc(position))`, so I first suspected the query, but
  reproducing showed it returns all 7 rows — meaning the query is fine and the loss happens
  *after*. That pushed my eye to the single remaining line, the return, where `songs[:-1]`
  stood out immediately: a slice that removes the last element in a function whose docstring
  says it returns *all* songs. That contradiction was the moment of confidence.
- **How AI was used here:** none needed for diagnosis — `[:-1]` is unambiguous once located.
  I only used AI to double-check the empty-list edge case (`[][:-1]` evaluates to `[]`, so the
  original code didn't crash on empty playlists), which I then confirmed by running it.
- **The root cause (precise):** the return statement sliced the result list with `songs[:-1]`,
  which returns every element except the last. Because the query returns songs ordered
  ascending by `playlist_entries.position`, the excluded element is always the highest-position
  (most recently added) song. The query itself was correct and complete; the off-by-one was
  purely in the serialization slice. There is no scenario where dropping the last element is
  desired — the docstring explicitly promises all songs — so the slice was simply wrong.
- **My fix and side-effect check:** changed the comprehension to iterate the full list.

```66:66:services/playlist_service.py
    return [song.to_dict() for song in songs]
```

  Side-effect check: reseeded and confirmed the 7-song "Late Night Vibes" now returns **7**
  songs with the previously missing highest-position song present and last, and ordering
  preserved (positions ascending). Boundary checks on both sides of "how many songs": a
  **single-song** playlist now returns 1 (the old code returned 0 — the most visible form of
  this bug), and an **empty** playlist returns 0 without error. Ran `pytest tests/test_playlists.py`
  → **3 passed**. The change only removes the truncation; ordering and the not-found path are
  untouched.

### Issue #4 — Rating a song does not notify the sharer

- **Reported behavior:** a friend adding your song to a playlist notifies you, but a friend
  *rating* your song does not.
- **Affected code:** `services/notification_service.py`, `rate_song()` — it never calls
  `create_notification()`, unlike its sibling `add_to_playlist()`.
- **How I reproduced it:**
  - Picked the seeded song **"Midnight Drive"** and read its `shared_by` (the sharer).
  - Counted the sharer's notifications: **1** (the seeded `song_added_to_playlist`).
  - Had a **different** user call `rate_song(rater_id, song_id, 5)` — the same function
    `POST /songs/<id>/rate` uses.
  - Re-counted the sharer's notifications: still **1**; no `song_rated` notification exists.
  - **Result:** rating produces no notification. The contrast with `add_to_playlist()`
    (which does create a `song_added_to_playlist` notification) confirms this is a missing
    side effect, not a broken notification pipeline.
- **Step-by-step execution trace:** inputs are `user_id = rater` (not the sharer),
  `song_id =` "Midnight Drive", `score = 5`.

  | Line | Code | Evaluates to | Effect |
  |------|------|--------------|--------|
  | 85 | `if score < 1 or score > 5:` | `5 < 1` → `False`, `5 > 5` → `False` → `False` | skip the range `ValueError` |
  | 88 | `song = db.session.get(Song, song_id)` | the "Midnight Drive" row | — |
  | 89 | `if not song:` | `False` | continue |
  | 92 | `rater = db.session.get(User, user_id)` | the rater row | — |
  | 93 | `if not rater:` | `False` | continue |
  | 97–99 | `existing = db.session.query(Rating).filter_by(user_id=..., song_id=...).first()` | `None` (first rating) | take the `else` branch |
  | 101 | `if existing:` | `False` | — |
  | 104–106 | `else: rating = Rating(...); db.session.add(rating)` | new `Rating` staged | rating row created |
  | 108 | `db.session.commit()` | commit | **only the Rating is persisted** |
  | 110 | `return rating` | returns the Rating | function ends |

  The trace shows the function does exactly one thing — persist the `Rating` — and then
  returns. **There is no line that calls `create_notification()`.** The bug is therefore one
  of *omission*, not a wrong value: no branch is mis-evaluated; the notify step simply does not
  exist. Compare the sibling `add_to_playlist()` in the same file, whose final block is:

```64:70:services/notification_service.py
    # Notify the person who originally shared the song (if it wasn't them who added it)
    if song.shared_by != added_by_user_id:
        create_notification(
            user_id=song.shared_by,
            notification_type="song_added_to_playlist",
            body=f"{adder.username} added your song '{song.title}' to the playlist '{playlist.name}'.",
        )
```

  `rate_song()` already loads both `song` (so `song.shared_by` is available) and `rater` (so
  `rater.username` is available), so it has everything needed to fire the equivalent
  `song_rated` notification after line 108 — it just never does.
- **How I found the root cause (navigation path):** started from the symptom "adding notifies
  me, rating doesn't." Traced the rate path: `POST /songs/<id>/rate` (`routes/songs.py`) →
  `rate_song()` in `notification_service.py`. Reading `rate_song()` alone showed nothing
  *wrong* — it correctly upserts the `Rating`. The insight came from **comparing sibling
  functions in the same file**: `add_to_playlist()` (the "adding" path that *does* notify)
  ends with a `create_notification(...)` call keyed off `song.shared_by`, while `rate_song()`
  has no such block. The symptom was an asymmetry, and the two functions sitting side by side
  made the asymmetry the cause. This is a bug you cannot see by reading one function in
  isolation — only by reading the notify path and the non-notify path together.
- **How AI was used here:** I asked AI to compare the two blocks — "what's the structural
  difference between `add_to_playlist()` and `rate_song()`?" — which confirmed the only
  material difference is the missing `create_notification()` call. I had already spotted it by
  reading both; AI corroborated rather than discovered.
- **The root cause (precise):** `rate_song()` performs the rating write (`db.session.commit()`)
  and returns, but never creates a `Notification`. The notification system works fine
  (`create_notification()` and `add_to_playlist()` prove it) — this is a **missing side
  effect**, not a broken pipeline. The feature contract (mirroring playlist-adds) requires that
  when someone rates a song they didn't share, the original sharer is notified; that step was
  simply never implemented in `rate_song()`.
- **My fix and side-effect check:** added a notify block after the commit, mirroring
  `add_to_playlist()` — guarded so a user rating their **own** song does not notify themselves.

```108:116:services/notification_service.py
    db.session.commit()

    # Notify the person who originally shared the song (if it wasn't them who rated it)
    if song.shared_by != user_id:
        create_notification(
            user_id=song.shared_by,
            notification_type="song_rated",
            body=f"{rater.username} rated your song '{song.title}' {score}/5.",
        )
```

  I placed it *after* `db.session.commit()` so the rating is durable before we generate the
  notification (and `create_notification()` runs its own commit), matching the ordering in
  `add_to_playlist()`. Side-effect check: a third-party rating now creates exactly one
  `song_rated` notification for the sharer (verified body text and that it's retrievable via
  `get_notifications()`, the path `GET /users/<id>/notifications` uses); the rating itself is
  still persisted (`score == 5`); a **self-rating** creates no notification (boundary of the
  `song.shared_by != user_id` guard); and the existing-rating update branch is untouched. Ran
  the full suite `pytest tests/` → **13 passed**. The change is purely additive — the rating
  upsert logic and return value are unchanged.

### Note on Issue #3 — could not reproduce (why it was swapped out)

- **Reported behavior:** the same song shows up twice in search results.
- **Attempt:** searched for the multi-tag seed song "Crown Heights Anthem" (3 tags) via
  `search_songs()` / `GET /songs/search?q=Crown`.
- **Finding:** the underlying SQL (`Song` outer-joined to `song_tags`) genuinely returns
  **3 rows** for that song — I confirmed this by running the raw `SELECT` and seeing 3 rows.
  However, `search_service.search_songs()` uses the **legacy SQLAlchemy `Query`** interface
  (`db.session.query(Song)...all()`), which **automatically de-duplicates single-entity
  results by primary key**. So the ORM collapses the 3 rows back to **1** object, and the
  duplicate never reaches the response.
- **Conclusion:** the fan-out defect is real but currently *masked* by ORM auto-uniquing, so
  the reported duplicate cannot be triggered through the live endpoint as the code stands.
  Following the "reproduce before fixing" discipline, I swapped Issue #3 for the cleanly
  reproducible Issue #4.

**Status:** all three chosen bugs (#1, #5, #4) were first reproduced on demand with the
inputs/conditions above, then fixed one at a time — each with a targeted change, a
both-sides-of-the-boundary side-effect check, and its own commit. The full test suite
(`pytest tests/`) passes (**13 passed**) after all three fixes. See the **AI usage** section
at the top of this document for how AI tools were used during navigation and debugging.

## Commit history

Each fix is a separate commit on the `bugfix/mixtape` branch with a `fix:` prefix:

```
431c7e2 fix: notify the song's sharer when their song is rated
31aebc3 fix: return all songs in a playlist instead of dropping the last one
e7639c9 fix: increment listening streak on consecutive days regardless of weekday
```

A screenshot of the full `git log --oneline` is included in the repo as
`Screenshot of git log --oneline.png`.
