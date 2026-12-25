# PULSE — Backend Schema, API & Privacy Design

**Working title:** PULSE
**Scope:** Privacy-first, real-time gay social / hookup discovery prototype
**Status:** Design document + prototype contract. Mock data only; no real user data.
**Stack (reference):** PostgreSQL 16 + PostGIS 3.4, Redis 7, Go or Node.js/Fastify API, WebSockets, S3-compatible encrypted object storage

> Design principles
> 1. **Never expose exact location by default.** Exact coordinates exist only server-side, briefly, and only for computing a fuzzy display point.
> 2. **Everything live expires.** Presence, pins, intent, exact-share grants, and private media all carry TTLs.
> 3. **Free core filters.** Position, hosting, traveling, online now, distance, age, looking-for, safe-sex / PrEP status are API-level filters, not paywalled.
> 4. **Safety is a feature, not a setting buried three screens deep.** Block, report, ghost, panic lock, screenshot alert, and check-in are first-class API operations.

---

## 1. PostgreSQL + PostGIS Schema

### 1.1 Extensions and conventions

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;   -- gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS pg_trgm;    -- fuzzy text search on display names / tags

-- Conventions:
--   * All ids are UUIDv4 (gen_random_uuid()).
--   * All timestamps are timestamptz, stored UTC.
--   * Geography columns use SRID 4326, geography(Point,4326) so ST_DWithin works in metres.
--   * Soft-delete via deleted_at where audit / safety review requires retention.
--   * No exact user location is ever returned by any public query (see §4.1).
```

### 1.2 Users & authentication

```sql
CREATE TABLE users (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    email           citext UNIQUE,                 -- nullable for anonymous / OAuth-only accounts
    phone_hash      text UNIQUE,                   -- SHA-256 of E.164 number, never plaintext
    password_hash   text,                          -- Argon2id; NULL for OAuth-only
    auth_provider   text NOT NULL DEFAULT 'email'
                    CHECK (auth_provider IN ('email','apple','google','anonymous')),
    date_of_birth   date NOT NULL,                 -- 18+ gate enforced in app + CHECK below
    is_adult_verified boolean NOT NULL DEFAULT false,
    account_status  text NOT NULL DEFAULT 'active'
                    CHECK (account_status IN ('active','suspended','banned','deleted')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    last_login_at   timestamptz,
    deleted_at      timestamptz,
    CHECK (date_of_birth <= (CURRENT_DATE - INTERVAL '18 years'))
);

CREATE TABLE auth_sessions (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    refresh_token_hash text NOT NULL UNIQUE,       -- hashed, rotating
    device_label    text,
    ip_hash         text,                          -- hashed, for abuse signals only
    expires_at      timestamptz NOT NULL,
    revoked_at      timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_sessions_user ON auth_sessions(user_id) WHERE revoked_at IS NULL;
```

### 1.3 Profiles

```sql
CREATE TABLE profiles (
    user_id         uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    display_name    text NOT NULL CHECK (char_length(display_name) BETWEEN 1 AND 40),
    bio             text CHECK (char_length(bio) <= 500),
    age_display     int,                           -- derived / user-confirmed, for grid
    height_cm       int CHECK (height_cm BETWEEN 120 AND 230),
    weight_kg       int CHECK (weight_kg BETWEEN 40 AND 250),
    body_type       text CHECK (body_type IN
                      ('slim','average','athletic','muscular','stocky','bear','other')),
    position        text CHECK (position IN
                      ('top','bottom','vers','vers_top','vers_bottom','side','not_saying')),
    looking_for     text[] NOT NULL DEFAULT '{}',  -- e.g. {right_now,dates,friends,chat,relationship}
    tribes          text[] NOT NULL DEFAULT '{}',
    hiv_status      text CHECK (hiv_status IN
                      ('negative','positive_undetectable','positive','not_saying')),
    prep_status     text CHECK (prep_status IN ('on_prep','not_on_prep','not_saying')),
    last_tested_on  date,
    safe_sex        text CHECK (safe_sex IN ('always','mostly','discuss','not_saying')),
    is_traveling    boolean NOT NULL DEFAULT false,
    is_hosting      boolean NOT NULL DEFAULT false,
    show_distance   boolean NOT NULL DEFAULT true, -- user can hide distance entirely
    show_online     boolean NOT NULL DEFAULT true,
    ghost_mode      boolean NOT NULL DEFAULT false, -- see §4.2
    fuzz_radius_m   int NOT NULL DEFAULT 400
                    CHECK (fuzz_radius_m BETWEEN 75 AND 1600), -- ~250 ft .. ~1 mi, user-controlled
    updated_at      timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_profiles_looking_for ON profiles USING gin (looking_for);
CREATE INDEX idx_profiles_tribes      ON profiles USING gin (tribes);
CREATE INDEX idx_profiles_hosting     ON profiles (is_hosting) WHERE is_hosting;
CREATE INDEX idx_profiles_traveling   ON profiles (is_traveling) WHERE is_traveling;
CREATE INDEX idx_profiles_name_trgm   ON profiles USING gin (display_name gin_trgm_ops);
```

Public photos (non-private) live in `profile_photos`; private media lives in albums (§1.8).

```sql
CREATE TABLE profile_photos (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    storage_key     text NOT NULL,                 -- S3 key; served only via signed URL
    sort_order      int NOT NULL DEFAULT 0,
    is_primary      boolean NOT NULL DEFAULT false,
    moderation_status text NOT NULL DEFAULT 'pending'
                    CHECK (moderation_status IN ('pending','approved','rejected')),
    created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_profile_photos_user ON profile_photos(user_id, sort_order);
CREATE UNIQUE INDEX idx_profile_photos_primary
    ON profile_photos(user_id) WHERE is_primary;
```

### 1.4 Fuzzy locations (the Location Vault)

Exact coordinates are **never** stored long-term in a queryable column that API code can select for another user. The vault stores:

- `exact_point` — server-only, short retention, used only to compute / refresh the fuzzy point and distance bands.
- `display_point` — randomized offset point actually returned to other users.
- `fuzz_seed_rotated_at` — offset re-rolls on a schedule so repeated observation cannot triangulate by averaging.

```sql
CREATE TABLE user_locations (
    user_id         uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    -- SERVER-ONLY. Never select into an API response for another user.
    exact_point     geography(Point,4326),
    -- Randomized-offset point safe to return.
    display_point   geography(Point,4326) NOT NULL,
    fuzz_radius_m   int NOT NULL DEFAULT 400,
    accuracy_m      int,                           -- device-reported GPS accuracy
    source          text NOT NULL DEFAULT 'gps'
                    CHECK (source IN ('gps','manual','traveling_pin')),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '4 hours')
);

CREATE INDEX idx_user_locations_display_gist
    ON user_locations USING gist (display_point);
-- Deliberately NO gist index exposed for exact_point in application queries.
-- Distance filtering uses display_point; see §1.11.
```

**Randomized offset (server-side, on every location update):**

```sql
-- Given exact lat/lng and the user's fuzz_radius_m, produce a display point
-- at a uniformly random bearing and a distance in [0.5R, R] (never 0,
-- so the display point is never the true point).
CREATE OR REPLACE FUNCTION make_display_point(
    exact geography, fuzz_radius_m int
) RETURNS geography AS $$
DECLARE
    bearing  double precision := random() * 2 * pi();
    dist_m   double precision := fuzz_radius_m * (0.5 + random() * 0.5);
BEGIN
    RETURN ST_Project(exact, dist_m, bearing)::geography;
END;
$$ LANGUAGE plpgsql VOLATILE;
```

Rules enforced in the service layer (not just SQL):

1. `exact_point` is purged / nulled when `expires_at` passes or ghost mode turns on.
2. Offset re-rolls at most every 15 minutes per user (stable enough to not jitter on the map, fresh enough to defeat averaging).
3. API serializers have an allow-list; `exact_point` is not on it. Add a CI test that greps response DTOs for `exact`.
4. Distance shown to other users is computed from `display_point`s and rounded to bands (`<0.5 mi`, `~1 mi`, `~2 mi`, …), never metres-precise.

### 1.5 Live pins ("Live Pulse") with TTL

User-dropped ephemeral pins: Hosting, Looking Now, Carplay, Outdoor/Spot, Bar/Event, Gym/Steam.

```sql
CREATE TABLE live_pins (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id        uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category        text NOT NULL CHECK (category IN
                      ('hosting','looking_now','carplay','outdoor','bar_event','gym_steam','other')),
    title           text CHECK (char_length(title) <= 80),
    note            text CHECK (char_length(note) <= 280),
    display_point   geography(Point,4326) NOT NULL, -- always fuzzed, same vault rules
    fuzz_radius_m   int NOT NULL DEFAULT 400,
    activity_count  int NOT NULL DEFAULT 0,         -- upvotes / "I'm here" taps
    created_at      timestamptz NOT NULL DEFAULT now(),
    refreshed_at    timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '90 minutes'),
    expired_at      timestamptz,                    -- set by sweeper; row kept briefly for analytics
    CHECK (expires_at > created_at)
);

CREATE INDEX idx_live_pins_display_gist ON live_pins USING gist (display_point);
CREATE INDEX idx_live_pins_active
    ON live_pins (expires_at) WHERE expired_at IS NULL;
CREATE INDEX idx_live_pins_owner ON live_pins(owner_id) WHERE expired_at IS NULL;
CREATE INDEX idx_live_pins_category ON live_pins(category) WHERE expired_at IS NULL;

CREATE TABLE live_pin_activity (
    pin_id          uuid NOT NULL REFERENCES live_pins(id) ON DELETE CASCADE,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    kind            text NOT NULL CHECK (kind IN ('upvote','here','watch_out')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (pin_id, user_id, kind)
);
```

**Expiry contract:** default TTL 90 minutes; owner may choose 30m / 1h / 2h / 4h at creation. One-tap refresh sets `expires_at = now() + chosen_ttl`. A sweeper (Redis keyspace notifications + a Postgres backstop job, §2.3) marks `expired_at`, deletes the Redis geo entry, and emits `pin_expire` over WebSocket. Expired pins are never returned by any read API.

### 1.6 Cruising spots & venues

Persistent places (bars, gyms, parks, venues) distinct from ephemeral pins.

```sql
CREATE TABLE spots (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    name            text NOT NULL,
    category        text NOT NULL CHECK (category IN
                      ('bar','club','gym','sauna','park','beach','cafe','other')),
    description     text,
    point           geography(Point,4326) NOT NULL, -- venue location is public
    address_hint    text,                           -- neighbourhood-level, optional
    created_by      uuid REFERENCES users(id) ON DELETE SET NULL,
    moderation_status text NOT NULL DEFAULT 'pending'
                    CHECK (moderation_status IN ('pending','approved','rejected')),
    created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_spots_point_gist ON spots USING gist (point);
CREATE INDEX idx_spots_category ON spots(category) WHERE moderation_status = 'approved';

-- Live headcount is derived, not stored: count of non-ghost users whose
-- display_point is within radius AND who opted into spot check-in.
CREATE TABLE spot_checkins (
    spot_id         uuid NOT NULL REFERENCES spots(id) ON DELETE CASCADE,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    checked_in_at   timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '2 hours'),
    PRIMARY KEY (spot_id, user_id)
);
CREATE INDEX idx_spot_checkins_active ON spot_checkins(spot_id, expires_at);

CREATE TABLE spot_tags (
    spot_id         uuid NOT NULL REFERENCES spots(id) ON DELETE CASCADE,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    tag             text NOT NULL CHECK (tag IN ('quiet','active','watch_out','busy','dead')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '3 hours'),
    PRIMARY KEY (spot_id, user_id, tag)
);

-- Ephemeral anonymous mini-chat scoped to a spot (messages auto-delete).
CREATE TABLE spot_messages (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    spot_id         uuid NOT NULL REFERENCES spots(id) ON DELETE CASCADE,
    author_id       uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE, -- server-only attribution
    body            text NOT NULL CHECK (char_length(body) BETWEEN 1 AND 500),
    created_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '6 hours')
);
CREATE INDEX idx_spot_messages_spot ON spot_messages(spot_id, created_at DESC);
```

Spot chat is displayed with a rotating anonymous handle (e.g. `Guest-4821` per spot per day), never the profile name, unless the user explicitly opts to reveal.

### 1.7 Intent matching ("Signal Match")

```sql
CREATE TABLE user_intents (
    user_id         uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    intents         text[] NOT NULL DEFAULT '{}',
    -- e.g. {right_now, hosting, group, friends, no_face_ok, chat_only}
    updated_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '4 hours')
);
CREATE INDEX idx_user_intents_gin ON user_intents USING gin (intents);
```

Match rule (service layer): two nearby, non-blocked, non-ghost users whose unexpired intent sets intersect on at least one *mutual* intent (`right_now`, `hosting`+`looking`, `group`, `friends`) get a `signal_match` highlight on grid card + map pin. Intent is never shown verbatim to non-matches; only the pulse highlight is visible.

### 1.8 Private albums & expiring media

```sql
CREATE TABLE private_albums (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id        uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name            text NOT NULL DEFAULT 'Private',
    created_at      timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE album_items (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    album_id        uuid NOT NULL REFERENCES private_albums(id) ON DELETE CASCADE,
    storage_key     text NOT NULL,                  -- encrypted at rest, signed URLs only
    media_type      text NOT NULL CHECK (media_type IN ('photo','video')),
    view_policy     text NOT NULL DEFAULT 'album'
                    CHECK (view_policy IN ('album','view_once','burn_24h')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz                     -- for burn_24h items
);
CREATE INDEX idx_album_items_album ON album_items(album_id);

CREATE TABLE album_grants (
    album_id        uuid NOT NULL REFERENCES private_albums(id) ON DELETE CASCADE,
    grantee_id      uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    granted_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz,                    -- NULL = until revoked
    revoked_at      timestamptz,
    PRIMARY KEY (album_id, grantee_id)
);
CREATE INDEX idx_album_grants_grantee
    ON album_grants(grantee_id) WHERE revoked_at IS NULL;

-- Per-item view receipts power view-once + screenshot alerts.
CREATE TABLE album_item_views (
    item_id         uuid NOT NULL REFERENCES album_items(id) ON DELETE CASCADE,
    viewer_id       uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    viewed_at       timestamptz NOT NULL DEFAULT now(),
    screenshot_reported_at timestamptz,
    PRIMARY KEY (item_id, viewer_id)
);
```

Revocation is instant: grant check happens on **every** signed-URL mint, and signed URLs live ≤ 5 minutes, so a revoked user loses access within one URL lifetime.

### 1.9 Conversations & messages

```sql
CREATE TABLE conversations (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    kind            text NOT NULL DEFAULT 'dm' CHECK (kind IN ('dm','group')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    last_message_at timestamptz
);

CREATE TABLE conversation_participants (
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at       timestamptz NOT NULL DEFAULT now(),
    last_read_at    timestamptz,
    muted           boolean NOT NULL DEFAULT false,
    PRIMARY KEY (conversation_id, user_id)
);
CREATE INDEX idx_participants_user ON conversation_participants(user_id);

-- Canonical DM uniqueness: one DM per unordered pair.
CREATE TABLE dm_pairs (
    user_a          uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    user_b          uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    conversation_id uuid NOT NULL UNIQUE REFERENCES conversations(id) ON DELETE CASCADE,
    PRIMARY KEY (user_a, user_b),
    CHECK (user_a < user_b)
);

CREATE TABLE messages (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    sender_id       uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    body            text CHECK (char_length(body) <= 4000),
    media_item_id   uuid REFERENCES album_items(id) ON DELETE SET NULL,
    -- Exact-share payloads are NOT stored as plaintext coordinates in messages;
    -- they reference an exact_share_grants row (§4.3).
    exact_share_id  uuid,
    client_msg_id   text,                           -- idempotency key from client
    created_at      timestamptz NOT NULL DEFAULT now(),
    edited_at       timestamptz,
    deleted_at      timestamptz,
    expires_at      timestamptz,                    -- disappearing messages
    CHECK (body IS NOT NULL OR media_item_id IS NOT NULL OR exact_share_id IS NOT NULL)
);
CREATE INDEX idx_messages_conversation
    ON messages(conversation_id, created_at DESC);
CREATE UNIQUE INDEX idx_messages_idempotent
    ON messages(sender_id, client_msg_id) WHERE client_msg_id IS NOT NULL;
```

### 1.10 Blocks, reports, verified badges, safety check-ins

```sql
CREATE TABLE blocks (
    blocker_id      uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    blocked_id      uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at      timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (blocker_id, blocked_id),
    CHECK (blocker_id <> blocked_id)
);
CREATE INDEX idx_blocks_blocked ON blocks(blocked_id);

CREATE TABLE reports (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    reported_user_id uuid REFERENCES users(id) ON DELETE SET NULL,
    reported_pin_id uuid REFERENCES live_pins(id) ON DELETE SET NULL,
    reported_spot_id uuid REFERENCES spots(id) ON DELETE SET NULL,
    category        text NOT NULL CHECK (category IN
                      ('bot','spam','harassment','fake_photos','underage_suspected',
                       'unsafe','scam','other')),
    detail          text CHECK (char_length(detail) <= 1000),
    status          text NOT NULL DEFAULT 'open'
                    CHECK (status IN ('open','reviewing','actioned','dismissed')),
    created_at      timestamptz NOT NULL DEFAULT now(),
    resolved_at     timestamptz
);
CREATE INDEX idx_reports_status ON reports(status, created_at);
CREATE INDEX idx_reports_reported_user ON reports(reported_user_id);

-- Liveness verification: badge only. No selfie, no ID document stored.
CREATE TABLE verified_badges (
    user_id         uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    method          text NOT NULL CHECK (method IN ('liveness_gesture','photo_match')),
    badge_hash      text NOT NULL,                  -- HMAC of verification event, for audit
    verified_at     timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT (now() + INTERVAL '180 days'),
    revoked_at      timestamptz
);

-- "Share my check-in": timed encrypted location link to a trusted friend.
CREATE TABLE safety_checkins (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash      text NOT NULL UNIQUE,           -- link token stored hashed
    encrypted_payload bytea NOT NULL,               -- client-encrypted; server cannot read
    expires_at      timestamptz NOT NULL,
    cancelled_at    timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now()
);
```

Blocks are enforced in **every** discovery, pin, spot-chat, and message query (both directions), not just in the UI.

### 1.11 Core spatial queries

**Grid + map sync (bounding box of the visible viewport):**

```sql
-- $1..$4 = minLng, minLat, maxLng, maxLat of map viewport
-- $5 = viewer id, $6 = limit
SELECT p.user_id, p.display_name, p.age_display, p.position, p.is_hosting,
       ST_Y(ul.display_point::geometry) AS lat,
       ST_X(ul.display_point::geometry) AS lng,
       (vb.user_id IS NOT NULL) AS is_verified
FROM user_locations ul
JOIN profiles p ON p.user_id = ul.user_id
LEFT JOIN verified_badges vb
       ON vb.user_id = ul.user_id AND vb.revoked_at IS NULL AND vb.expires_at > now()
WHERE ul.display_point && ST_MakeEnvelope($1, $2, $3, $4, 4326)::geography
  AND ul.expires_at > now()
  AND p.ghost_mode = false
  AND ul.user_id <> $5
  AND NOT EXISTS (SELECT 1 FROM blocks b
                  WHERE (b.blocker_id = $5 AND b.blocked_id = ul.user_id)
                     OR (b.blocker_id = ul.user_id AND b.blocked_id = $5))
ORDER BY ul.updated_at DESC
LIMIT $6;
```

**Radius search with free filters (`ST_DWithin`):**

```sql
-- $1 = viewer display_point, $2 = radius metres, $3 = viewer id
-- Optional filters appended by the API as bound parameters only.
SELECT p.user_id, p.display_name,
       ST_Distance(ul.display_point, $1) AS approx_distance_m
FROM user_locations ul
JOIN profiles p ON p.user_id = ul.user_id
WHERE ST_DWithin(ul.display_point, $1, $2)
  AND ul.expires_at > now()
  AND p.ghost_mode = false
  AND ul.user_id <> $3
  -- e.g. AND p.is_hosting = true
  -- e.g. AND p.position = ANY($4)
  -- e.g. AND p.prep_status = 'on_prep'
ORDER BY approx_distance_m ASC
LIMIT 100;
```

Distance returned to clients is **banded** in the serializer (`<0.5 mi`, `~1 mi`, `~2 mi`, `~5 mi`, `5+ mi`), never raw metres.

**Active pins in viewport:**

```sql
SELECT id, category, title, activity_count,
       ST_Y(display_point::geometry) AS lat,
       ST_X(display_point::geometry) AS lng,
       expires_at
FROM live_pins
WHERE display_point && ST_MakeEnvelope($1, $2, $3, $4, 4326)::geography
  AND expired_at IS NULL AND expires_at > now()
ORDER BY activity_count DESC, created_at DESC
LIMIT 200;
```

**Heat zones:** aggregate active pins + opted-in presence into geohash cells server-side; return cell centre + count bucket only. Never return a heat cell with count < 5 (k-anonymity floor) — sparse areas show nothing rather than pinpointing one person.

---

## 2. Redis Design

Redis is the hot path; Postgres is the source of truth. Anything in Redis can be rebuilt.

### 2.1 Key layout

| Key pattern | Type | TTL | Purpose |
|---|---|---|---|
| `presence:{user_id}` | Hash `{status, last_seen, ghost}` | 90 s, heartbeat-refreshed | Online / active-now |
| `geo:users` | GEO set (display points only) | — (members pruned on expiry) | Fast radius / viewport pre-filter |
| `geo:pins` | GEO set (pin display points) | — | Fast pin viewport queries |
| `pin:{pin_id}` | Hash `{owner, category, expires_at}` | = pin TTL | Expiry trigger via keyspace notification |
| `intent:{user_id}` | Set of intent tags | = intent TTL (≤ 4 h) | Signal Match intersection |
| `typing:{conversation_id}` | Hash user → timestamp | 10 s | Typing indicators |
| `ratelimit:{user_id}:{action}` | Counter | window | Anti-spam (messages, pins, reports) |
| `ws:session:{user_id}` | Set of connection ids | session | Multi-device fan-out |
| `album:url:{item_id}:{viewer_id}` | String (signed URL) | 5 min | Avoid re-minting; revoke by deleting |
| `spot:headcount:{spot_id}` | HyperLogLog / counter | 2 h | Live spot activity |

### 2.2 Presence & geohash

- Client heartbeat every 30 s → `HSET presence:{id} …; EXPIRE 90`. Missed heartbeats = offline; no stale "online" ghosts.
- Location update → server computes display point (§1.4) → `GEOADD geo:users lng lat user_id` with the **display** point only. Exact coordinates never enter Redis.
- Viewport query: `GEOSEARCH geo:users BYBOX …` (or `BYRADIUS`) for candidate ids → hydrate profiles from Postgres / cache → apply blocks, ghost, filters. Postgres `ST_DWithin` remains the correctness path; Redis is the accelerator.
- Ghost mode: `ZREM geo:users user_id` + `presence ghost=1` immediately; user can still browse.

### 2.3 TTL pin expiry

1. On pin create/refresh: `HSET pin:{id} …; EXPIRE pin:{id} ttl_seconds; GEOADD geo:pins …`.
2. Keyspace notifications (`notify-keyspace-events Ex`) → expiry worker receives `__keyevent@0__:expired` for `pin:*` → mark Postgres `expired_at`, `ZREM geo:pins`, broadcast `pin_expire` to viewport subscribers.
3. Backstop cron every minute: `UPDATE live_pins SET expired_at = now() WHERE expired_at IS NULL AND expires_at <= now()` — covers Redis restarts / missed notifications.
4. Same pattern for `intent:*`, spot check-ins, and exact-share grants.

### 2.4 Pub/Sub fan-out

- `pubsub:viewport:{geohash5}` — pin/profile updates bucketed by geohash-5 cell (~5 km). A client subscribed to a map viewport subscribes to the cells it covers; panning re-subscribes. This bounds fan-out instead of broadcasting city-wide.
- `pubsub:user:{user_id}` — DMs, album grants, screenshot alerts, safety events.
- Multi-instance API: Redis Pub/Sub (or Streams for at-least-once message delivery) bridges WebSocket servers.

---

## 3. REST API + WebSocket Contract

Base: `https://api.pulse.example/v1` · Auth: `Authorization: Bearer <access_token>` (short-lived JWT, rotating refresh) · All list endpoints cursor-paginated · Errors: `{ "error": { "code": "...", "message": "..." } }`

### 3.1 Auth & profile

| Method | Path | Notes |
|---|---|---|
| POST | `/auth/register` | Email/OAuth; 18+ DOB required |
| POST | `/auth/login` | Returns access + refresh tokens |
| POST | `/auth/refresh` | Rotating refresh; reuse = revoke family |
| POST | `/auth/logout` | Revokes session, clears presence |
| GET | `/me` | Own profile + settings |
| PATCH | `/me/profile` | Display name, bio, stats, position, looking-for, PrEP/testing, hosting/traveling |
| PATCH | `/me/privacy` | `ghost_mode`, `fuzz_radius_m`, `show_distance`, `show_online` |
| POST | `/me/photos` | Upload → moderation queue → signed-URL serving |
| DELETE | `/me/photos/:id` | |
| POST | `/me/verify/liveness` | Liveness gesture result → verified badge (§4.4) |
| DELETE | `/me` | Account deletion: purge locations, pins, media, then anonymize |

### 3.2 Discovery (map + grid)

| Method | Path | Notes |
|---|---|---|
| GET | `/discover?bbox=minLng,minLat,maxLng,maxLat&filters…` | Viewport-synced grid + pins in one payload |
| GET | `/discover/nearby?radius_m=5000&filters…` | Radius mode |
| GET | `/profiles/:user_id` | Quick profile sheet payload |
| GET | `/discover/heat?bbox=…` | Heat cells, k-anonymity floor applied |

Free filter query params (all optional, combinable):
`hosting=true`, `traveling=true`, `online=true`, `verified=true`,
`position=top,vers`, `age_min`, `age_max`, `looking_for=right_now,dates`,
`prep=on_prep`, `safe_sex=always`, `intent_match=true`.

Response profile card (allow-listed fields only):

```json
{
  "user_id": "…",
  "display_name": "Alex",
  "age": 31,
  "distance_band": "~1 mi",
  "display_point": { "lat": 39.531, "lng": -119.814 },
  "online": true,
  "last_active": "now",
  "is_hosting": true,
  "is_verified": true,
  "position": "vers",
  "intent_match": true,
  "primary_photo_url": "https://…signed…"
}
```

### 3.3 Location & status ("Pulse Control")

| Method | Path | Body / notes |
|---|---|---|
| PUT | `/me/location` | `{ lat, lng, accuracy_m }` → server fuzzes, returns display point only |
| DELETE | `/me/location` | Go dark; removes from geo + discovery |
| PUT | `/me/status` | `{ status: "hosting" \| "looking_now" \| "stealth" \| "off", ttl_minutes: 30\|60\|120\|240 }` |
| PUT | `/me/intents` | `{ intents: ["right_now","hosting"], ttl_minutes: 240 }` |
| POST | `/me/heartbeat` | Presence refresh (or via WebSocket) |

### 3.4 Live pins & spots

| Method | Path | Notes |
|---|---|---|
| POST | `/pins` | `{ category, title, note, ttl_minutes }` — location taken from vault, fuzzed |
| POST | `/pins/:id/refresh` | One-tap TTL reset |
| DELETE | `/pins/:id` | Owner only |
| POST | `/pins/:id/activity` | `{ kind: "upvote" \| "here" \| "watch_out" }` |
| GET | `/spots?bbox=…` | Approved spots + live headcount bucket |
| GET | `/spots/:id` | Detail: headcount, peak-hours chart data, tags |
| POST | `/spots/:id/checkin` / DELETE | Opt-in, 2 h expiry |
| POST | `/spots/:id/tags` | `quiet` / `active` / `watch_out` … |
| GET / POST | `/spots/:id/messages` | Anonymous ephemeral mini-chat |

### 3.5 Chat, albums, exact share

| Method | Path | Notes |
|---|---|---|
| GET | `/conversations` | Inbox, unread counts |
| POST | `/conversations` | `{ user_id }` → existing or new DM (block-checked) |
| GET | `/conversations/:id/messages?cursor=…` | |
| POST | `/conversations/:id/messages` | `{ body?, media_item_id?, client_msg_id }` |
| POST | `/conversations/:id/read` | Read receipts (respect recipient toggle) |
| GET | `/albums` / POST `/albums` | Own private albums |
| POST | `/albums/:id/items` | Upload private media, set view policy |
| POST | `/albums/:id/grants` | `{ grantee_id, expires_at? }` → emits `album_grant` |
| DELETE | `/albums/:id/grants/:grantee_id` | Instant revoke |
| GET | `/albums/:id/items/:item_id/url` | Mints ≤5-min signed URL after grant check |
| POST | `/albums/items/:item_id/screenshot` | Client-reported screenshot → alert owner |
| POST | `/conversations/:id/exact-share` | `{ ttl_minutes: 15\|60 }` → 1-on-1 exact pin grant (§4.3) |
| DELETE | `/conversations/:id/exact-share` | Revoke immediately |

### 3.6 Safety

| Method | Path | Notes |
|---|---|---|
| POST | `/blocks/:user_id` / DELETE | Instant, bidirectional invisibility |
| POST | `/reports` | `{ reported_user_id? \| pin_id? \| spot_id?, category, detail? }` |
| POST | `/safety/checkin` | Create timed encrypted check-in link |
| DELETE | `/safety/checkin/:id` | Cancel / "I'm safe" |
| POST | `/me/panic-lock` | Server-side: ghost + hide presence instantly (client shows decoy UI) |

### 3.7 WebSocket contract

Connect: `wss://api.pulse.example/v1/ws?token=<access_token>`
Client → server: `subscribe_viewport { bbox }`, `heartbeat`, `typing_start/stop { conversation_id }`, `message_send { conversation_id, body, client_msg_id }`
Server → client events:

| Event | Payload (essentials) | When |
|---|---|---|
| `pin_update` | `{ pin }` (fuzzed point, category, expires_at) | Pin created / refreshed / activity change in subscribed viewport |
| `pin_expire` | `{ pin_id }` | TTL elapsed or owner deleted |
| `profile_update` | `{ profile_card }` | User enters/leaves viewport, status or intent-match change |
| `presence` | `{ user_id, online, last_active }` | Watched user (chat partner / favourite) presence change |
| `message_new` | `{ conversation_id, message }` | New DM |
| `message_read` | `{ conversation_id, reader_id, read_at }` | If receipts enabled |
| `typing` | `{ conversation_id, user_id, is_typing }` | Typing indicator, 10 s auto-clear |
| `album_grant` | `{ album_id, owner_id }` / `album_revoke` | Private album access granted / revoked |
| `screenshot_alert` | `{ item_id, viewer_id, at }` | Screenshot detected on private media |
| `signal_match` | `{ user_id }` | Mutual intent overlap detected nearby |
| `exact_share` | `{ conversation_id, expires_at }` | Partner shared / revoked exact pin (coordinates fetched via REST, grant-checked) |
| `spot_activity` | `{ spot_id, headcount_bucket, tags }` | Spot gets busy / quiet / watch-out |

All payloads follow the same allow-list rule: **no exact coordinates, no email/phone, no DOB** in any event.

---

## 4. Privacy & Security Design

### 4.1 Fuzzy Location Vault
- Exact GPS is sent over TLS, used server-side to compute a randomized display point (offset 0.5R–R, R = user-chosen 75–1600 m, default 400 m), then retained only until location expiry (≤ 4 h) in a column no API serializer can read.
- Display point re-rolls at most every 15 min; distance is banded; heat maps enforce a k≥5 floor. Together these defeat trilateration and averaging attacks that plague exact-distance apps.
- Users can widen fuzz, hide distance, hide online status, or go fully dark (`DELETE /me/location`) without deleting their account.

### 4.2 Ghost Mode
- One toggle: removed from `geo:users`, discovery, pins, and spot headcounts; presence shows offline. Ghost users can browse; messaging someone reveals only that a conversation exists, not a location.
- Panic Lock = ghost mode + client-side decoy screen (weather/calculator) + optional quick-exit. Server state changes instantly even if the client is killed.

### 4.3 Exact Share (1-on-1 only)
- Explicit, per-conversation, time-boxed (15 min / 1 h), revocable grant. Stored as an `exact_share_grants` row (owner, grantee, conversation, expiry); coordinates are fetched through a grant-checked REST call, never broadcast over WebSocket, never stored in message bodies.
- Expiry/revoke emits `exact_share` revoked event; client must purge the pin from memory and map.

### 4.4 Verified Real-Human Signal (anti-bot)
- Optional 2-second liveness gesture (blink/turn) verified **on-device** where the platform supports it; server receives only a signed attestation + result, issues a badge with 180-day expiry. No selfie or ID document is stored. Fallback: photo-match against profile photo, image discarded immediately after scoring.
- Filter `verified=true` is free. Rate limits + report velocity + liveness together raise bot cost without invasive ID collection.

### 4.5 Private media: expiring photos, screenshot alerts, encrypted storage
- Media encrypted at rest (AES-256, per-object keys via KMS envelope encryption) in an S3-compatible bucket; served only via signed URLs ≤ 5 min, minted after a fresh grant check.
- View policies: `album` (while granted), `view_once` (URL mints once; view receipt burns it), `burn_24h` (auto-delete job removes object + row).
- Screenshot detection is best-effort and platform-dependent (Android `FLAG_SECURE` prevention where possible; iOS screenshot notification). On detection the client reports it, owner gets `screenshot_alert`, and the event is logged against the viewer for abuse review. Honest UX copy: "We'll tell you if we detect a screenshot — no app can stop a second phone camera."
- EXIF/GPS metadata stripped server-side on every upload; re-encode images to normalize.

### 4.6 Messaging & account security
- TLS 1.3 everywhere; HSTS; certificate pinning in native clients.
- Passwords Argon2id; refresh tokens hashed + rotating with reuse detection; sessions revocable per device.
- Message bodies encrypted at rest (database-level + application envelope for sensitive fields). Roadmap: end-to-end encryption for DMs (Signal protocol) — noted honestly as not in prototype scope.
- Rate limits: messages, pin creation, profile views, reports, and location updates per user/IP; shadow-throttle suspected bots rather than hard-banning on first signal.
- Moderation: photo queue before public display, report triage SLA, underage-suspected reports escalated immediately with account freeze pending review. 18+ gate at registration; no minors, no exceptions.

### 4.7 Data retention
| Data | Retention |
|---|---|
| Exact location | ≤ 4 h, then nulled |
| Display location / presence | Until expiry / heartbeat lapse |
| Live pins | TTL ≤ 4 h; expired rows purged after 7 days (aggregate analytics only) |
| Spot chat | 6 h |
| Messages | Until user deletes; disappearing messages per TTL |
| Private media | Until owner deletes / burn policy fires |
| Reports / blocks | Retained for safety enforcement |
| Deleted accounts | Locations/pins/media purged immediately; profile anonymized |

---

## 5. Deployment & Local Run

### 5.1 Docker Compose sketch

```yaml
# docker-compose.yml — local prototype only; use managed Postgres/Redis + secrets manager in production
services:
  db:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: pulse
      POSTGRES_USER: pulse
      POSTGRES_PASSWORD: pulse_dev_only
    ports: ["5432:5432"]
    volumes: ["pulse_db:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pulse -d pulse"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    command: >
      redis-server --appendonly yes
      --notify-keyspace-events Ex
    ports: ["6379:6379"]
    volumes: ["pulse_redis:/data"]

  api:
    build: ./api            # Go or Node/Fastify; see §5.2
    environment:
      DATABASE_URL: postgres://pulse:pulse_dev_only@db:5432/pulse
      REDIS_URL: redis://redis:6379
      JWT_SECRET: dev_only_change_me
      S3_ENDPOINT: http://minio:9000
      S3_BUCKET: pulse-media
      S3_ACCESS_KEY: pulse_dev
      S3_SECRET_KEY: pulse_dev_only
    ports: ["8080:8080"]
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_started }
      minio: { condition: service_started }

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: pulse_dev
      MINIO_ROOT_PASSWORD: pulse_dev_only
    ports: ["9000:9000", "9001:9001"]
    volumes: ["pulse_media:/data"]

volumes:
  pulse_db:
  pulse_redis:
  pulse_media:
```

### 5.2 Local run instructions

```bash
# 1. Start infrastructure
docker compose up -d db redis minio

# 2. Create the media bucket (once)
docker compose run --rm api ./scripts/create-bucket.sh   # or via MinIO console :9001

# 3. Run migrations (schema in §1, in order, via your migration tool)
docker compose run --rm api ./scripts/migrate.sh
#    e.g. goose / golang-migrate / Prisma migrate / node-pg-migrate

# 4. Seed mock data (prototype only — fictional profiles around a test city)
docker compose run --rm api ./scripts/seed-mock.sh

# 5. Start the API + WebSocket server
docker compose up api
#    REST:  http://localhost:8080/v1/health
#    WS:    ws://localhost:8080/v1/ws?token=<access_token>

# 6. Smoke test
curl http://localhost:8080/v1/health
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8080/v1/discover?bbox=-119.90,39.45,-119.70,39.60&online=true"
```

### 5.3 Production notes (beyond prototype)
- Managed Postgres with PostGIS + read replica for discovery; PgBouncer in transaction mode.
- Redis Cluster or managed Redis with keyspace notifications enabled; expiry worker as a separate deployment.
- API horizontally scaled behind a load balancer with sticky WebSocket sessions or Redis Pub/Sub fan-out (§2.4).
- Object storage with KMS envelope encryption, lifecycle rules enforcing burn policies, CDN only for public photos via signed URLs.
- Secrets in a manager (never in compose files); TLS termination + HSTS at the edge; WAF + rate limiting.
- Observability: structured logs with user-id hashing, metrics on pin expiry lag, WS connection count, discovery query latency; alerting on report-queue age.
- Backups: PITR for Postgres; Redis treated as rebuildable cache.

---

## 6. Prototype Boundaries (honest scope)

- Mock data only; no real users, locations, or photos.
- Liveness verification, screenshot detection, and E2E-encrypted DMs are specified as interfaces/stubs in the prototype; production requires platform attestation (Play Integrity / App Attest) and a Signal-protocol implementation.
- Cruising-spot data must be moderated and legally reviewed per jurisdiction before any real launch; spot chat and pins need active trust-and-safety staffing, not just code.
- App-store policies for hookup apps are restrictive; a PWA-first launch (like Sniffies) avoids store gatekeeping but must still meet payment, age-verification, and privacy law (GDPR/CCPA, data-subject deletion, breach notification).

---

## 7. Security & Age Assurance — No Minors, Zero Tolerance

> **Owner directive:** no minors on PULSE AFTER DARK (pulseafterdark.app), ever, no exceptions.
> This section is the design that enforces it. It is a technical design, not legal advice —
> a lawyer admitted in the launch jurisdictions must review it before real users (§11.5).

### 7.1 Layered defence (no single gate is trusted)

Age assurance is not one checkbox. It is five independent layers, so defeating one does not
defeat the system:

| Layer | What it does | When |
|---|---|---|
| 1. Hard 18+ gate | DOB entry + jurisdiction check; under-18 DOB ends signup, no account created | Registration / guest creation |
| 2. Liveness + age estimation | On-device selfie gesture + age-estimation model; only a signed pass/step-up/fail attestation reaches the server | Before first browse/message; re-checks (§7.4) |
| 3. ID verification (step-up) | Third-party vendor hosted flow for borderline cases and jurisdictions that require it; we store pass/fail + hash only | Borderline estimate, legal requirement, appeal |
| 4. Content safety scanning | CSAM hash-matching + age-risk/nudity classifiers on **every** upload before it can be served | Every photo/video upload, public and private |
| 5. Human moderation fast lane | Suspected-minor reports freeze the account immediately, reviewed P0 by a human | Any report, any time |

**Anonymous mode does not bypass any layer** (§8). A guest is anonymous to other users,
not exempt from age assurance. In a jurisdiction whose law requires verification before
access to adult content/services, verification happens before the grid is shown at all;
elsewhere, layers 1–2 happen before browsing/messaging and layer 3 is step-up only.
The jurisdiction decision is server-side config, updated as laws change (§7.8), never
hard-coded in the client.

### 7.2 Layer 1 — the 18+ gate

- Date of birth is collected once, checked server-side (`date_of_birth <= CURRENT_DATE - 18 years`,
  already enforced by the `users` CHECK in §1.2). An under-18 DOB creates **no account, no guest
  session, and no profile**; the attempt is rate-limited and logged as a hashed abuse signal only.
- Exact DOB is treated as restricted data: it lives in `users.date_of_birth`, is never returned
  by any serializer (allow-list rule, §3.7), never shown to other users (only derived
  `age_display`), and is excluded from analytics exports. Long-term, move it to an encrypted
  column / restricted schema with separate DB credentials for the API's normal role.
- The gate copy is plain: "PULSE AFTER DARK is for adults 18+. If you're under 18, you can't
  use this app." No dark patterns, no "click here if you're 18" link farm.

### 7.3 Layers 2–3 — liveness + age estimation, ID step-up

**Liveness + age estimation (default path).**

- Runs **on-device** where the platform supports it (vendor SDK of the Yoti / Veriff /
  Persona class — evaluate vendors on accuracy across skin tones and ages 18–30, PAD
  certification to ISO/IEC 30107-3, and data-deletion terms). The camera frames and any
  face template never leave the phone; the server receives a vendor-signed attestation:
  `{ result, age_band_estimate, confidence, nonce, device_attestation, timestamp }`.
- Anti-replay: server issues a one-time nonce before the check; attestation must echo it,
  be < 5 minutes old, and carry Play Integrity (Android) / App Attest (iOS) or WebAuthn-backed
  device signals on web. A screenshot of someone else's face, a recorded video, or a replayed
  attestation fails.
- Decision bands (tune with vendor accuracy data; age estimation is probabilistic, so the
  margin matters more than the point estimate):
  - Estimated age **≥ 25** with high confidence → pass, assurance level `age_estimated`.
  - Estimated age **18–24**, or low confidence → **step up to ID verification** (§7.3 below).
    Most real 18–24-year-olds will land here; that friction is intentional and must be
    explained in UX copy, with the ID path kept to ~60 seconds.
  - Estimated age **< 18** → fail. Account/guest session is not activated; appeal is ID
    verification only.
- Biometrics law note: on-device processing with no template storage is the design goal
  specifically to stay out of biometric-identifier regimes (e.g. Illinois BIPA, Texas CUBI,
  Washington). If any vendor flow sends face data off-device, that needs explicit consent
  copy, a retention schedule in the privacy policy, and lawyer review before launch.

**ID verification (step-up path).**

- Fully vendor-hosted flow (document scan + selfie match on the vendor's infrastructure).
  **We never receive, store, or log ID images, document numbers, or selfies.** The vendor
  returns only: pass/fail, assurance level, jurisdiction, timestamp, and an opaque vendor
  reference, which we store **hashed**.
- Vendor contract requirements: deletion of document/selfie data within a defined window
  (target ≤ 30 days, ideally immediate after decision), DPA + subprocessor list, breach
  notification SLA, and a ban on using our users' documents to train models.
- Cost honesty: ID verification is per-check paid (typically ~$0.50–$2.00/check at small
  volume). Budget for it; it is a launch cost, not an optional extra. Age estimation is
  usually cheaper per check. Free core filters (§1) do not mean free verification — the
  business absorbs it or gates it behind account creation, never behind a user paywall
  that incentivises lying about age.

```sql
-- Age assurance audit trail. Stores outcomes and hashes only — never images/documents.
CREATE TABLE age_assurance_events (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid REFERENCES users(id) ON DELETE SET NULL, -- NULL for rejected signups
    method          text NOT NULL CHECK (method IN
                      ('dob_gate','liveness_age_estimate','id_vendor','manual_review')),
    result          text NOT NULL CHECK (result IN ('pass','fail','step_up','error')),
    assurance_level text CHECK (assurance_level IN
                      ('self_attested','age_estimated','id_verified')),
    age_band        text,                  -- e.g. '18-24','25+' — never exact age from vendor
    jurisdiction    text,                  -- ISO country / US state code that set the requirement
    vendor_ref_hash text,                  -- HMAC of vendor reference; no document data
    device_signal_hash text,               -- hashed, for ban-evasion correlation (§7.7)
    created_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz            -- when re-verification is due (§7.4)
);
CREATE INDEX idx_age_events_user ON age_assurance_events(user_id, created_at DESC);

ALTER TABLE users
    ADD COLUMN age_assurance_level text NOT NULL DEFAULT 'self_attested'
        CHECK (age_assurance_level IN ('self_attested','age_estimated','id_verified')),
    ADD COLUMN age_verified_at   timestamptz,
    ADD COLUMN age_reverify_by   timestamptz;
-- is_adult_verified (§1.2) is kept as the boolean projection of age_assurance_level
-- for existing queries; the level column is the source of truth going forward.
```

### 7.4 Re-verification triggers

Assurance is not forever. Re-run layer 2 (and step up to layer 3 if borderline) when:

- `age_reverify_by` passes (default 12 months; 180 days aligns with the verified badge, §1.10).
- A suspected-minor or fake-photos report is filed against the account (§7.5).
- Profile photos change and face-match against the original liveness check fails.
- Account recovery (password reset + new device), email/phone change, or ban appeal.
- The user moves into / accesses from a jurisdiction with a stricter legal requirement.
- Dormancy > 180 days followed by login from a new device.

Until re-verification passes, the account is browse-only at most — no messaging, no pins,
no video — and in strict jurisdictions, no grid access either.

### 7.5 Suspected-minor fast lane (report → freeze → human review)

- `underage_suspected` already exists in `reports.category` (§1.10). Filing one (or an
  automated age-risk flag from §7.6) triggers, **immediately and automatically**:
  `account_status = 'suspended'`, all sessions revoked, removal from `geo:users`/discovery/
  pins/spot headcounts, messaging frozen both ways. No "we'll look into it while they keep
  chatting." Freeze first, adjudicate second.
- The report lands in the **P0 moderation queue** (§7.6) with a target first-human-review
  SLA of **1 hour, 24/7**. That SLA is a staffing commitment (§11.5), not just a code path;
  if coverage cannot be staffed, launch scope shrinks until it can.
- Moderators do **not** message the suspect asking their age (that tips off and produces
  unreliable evidence). Review is based on profile, photos, reports, and assurance history.
  Outcomes: cleared (restore + note), inconclusive (ID verification required to restore),
  confirmed/suspected minor (permanent ban, §7.7 identifiers hashed, content handled per
  §7.6 legal-hold rules).
- Reporter identity is never disclosed to the reported user. Retaliatory false reporting is
  itself a bannable offence, tracked via reporter-accuracy signals — but a good-faith
  underage report is never punished, even if wrong.

### 7.6 CSAM hash-matching, upload scanning & the moderation queue

**Every upload is scanned before it can be served** — public profile photos, private album
items, chat media, video-chat is live-only and never recorded (§11.2). Pipeline:

1. Upload lands in a **quarantine bucket** via presigned URL. Nothing in quarantine has a
   public or signed URL.
2. Server-side processing: virus scan, EXIF/GPS strip, re-encode (§4.5), perceptual hash.
3. **CSAM hash-matching** against known-CSAM hash sets (PhotoDNA-class technology, accessed
   through Microsoft/NCMEC-approved channels or a vendor such as Thorn's Safer — access is
   restricted and must be applied for; it is not a public API). Also hash video frames.
4. Classifiers: nudity level (for public-photo policy, §10.3) and **age-risk** (apparent-age
   flag). Classifiers flag for humans; they never make a CSAM determination alone.
5. Clean → approved bucket, moderation_status `approved`. Flagged → human queue.
   Hash match → the workflow below, immediately.

**Hash-match / apparent-CSAM workflow (legal, not optional):**

- Object is quarantined permanently, never served, never downloaded to staff devices,
  access restricted to named trust-and-safety staff under dual control.
- Account banned, sessions revoked, identifiers hashed (§7.7).
- **Report to NCMEC's CyberTipline** as required by 18 U.S.C. § 2258A, preserving the
  content and associated records for the statutory preservation period (currently 1 year;
  confirm with counsel) under legal hold, exempt from normal deletion jobs.
- No notification to the user beyond account termination; no moderator "investigation"
  beyond what the reporting workflow requires. Staff are trained, supported (this work is
  psychologically hazardous — rotation, counselling access, and opt-out are operational
  requirements), and never work P0 alone.

Note the honest tension: scanning private albums means private media is not end-to-end
encrypted in a way that blinds the server. The privacy policy must say so plainly
("private albums are encrypted at rest and access-controlled, and uploads are scanned
for child safety"). If E2E DMs ship later (§4.6 roadmap), client-side hash-matching
before encryption is the only compatible design and needs its own legal review.

```sql
CREATE TABLE media_safety_scans (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    media_kind      text NOT NULL CHECK (media_kind IN
                      ('profile_photo','album_item','chat_media')),
    media_id        uuid NOT NULL,
    uploader_id     uuid REFERENCES users(id) ON DELETE SET NULL,
    perceptual_hash text,                  -- for duplicate / ban-evasion matching
    csam_hash_match boolean NOT NULL DEFAULT false,
    nudity_score    real,                  -- 0..1 classifier output
    age_risk_score  real,                  -- 0..1 apparent-age risk flag
    decision        text NOT NULL DEFAULT 'pending' CHECK (decision IN
                      ('pending','approved','rejected','quarantined','reported')),
    scanned_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_scans_decision ON media_safety_scans(decision, scanned_at);
CREATE INDEX idx_scans_phash    ON media_safety_scans(perceptual_hash);

-- Moderation queue: one case per report / automated flag, full audit trail.
CREATE TABLE moderation_cases (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    priority        text NOT NULL CHECK (priority IN ('p0_child_safety','p1_imminent_harm',
                      'p2_harassment_scam','p3_spam_policy')),
    source          text NOT NULL CHECK (source IN
                      ('user_report','upload_scan','classifier','staff')),
    report_id       uuid REFERENCES reports(id) ON DELETE SET NULL,
    subject_user_id uuid REFERENCES users(id) ON DELETE SET NULL,
    status          text NOT NULL DEFAULT 'open' CHECK (status IN
                      ('open','in_review','actioned','dismissed','escalated_legal')),
    assigned_to     text,                  -- staff id (internal system, not a user FK)
    sla_due_at      timestamptz NOT NULL,  -- p0: +1h, p1: +4h, p2: +24h, p3: +72h
    created_at      timestamptz NOT NULL DEFAULT now(),
    resolved_at     timestamptz
);
CREATE INDEX idx_mod_queue ON moderation_cases(priority, status, sla_due_at);

CREATE TABLE moderation_actions (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id         uuid NOT NULL REFERENCES moderation_cases(id) ON DELETE CASCADE,
    actor           text NOT NULL,         -- staff id or 'system'
    action          text NOT NULL CHECK (action IN
                      ('freeze','unfreeze','warn','suspend','ban','content_remove',
                       'require_id_verification','ncmec_report','dismiss','note')),
    detail          text,                  -- internal only; never shown to users
    created_at      timestamptz NOT NULL DEFAULT now()
);

-- NCMEC reporting log: restricted table, separate DB role, legal-hold aware.
CREATE TABLE ncmec_reports (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id         uuid REFERENCES moderation_cases(id) ON DELETE SET NULL,
    cybertipline_id text,                  -- id returned by NCMEC on submission
    submitted_at    timestamptz,
    preserve_until  timestamptz NOT NULL,  -- statutory preservation deadline
    created_at      timestamptz NOT NULL DEFAULT now()
);
```

### 7.7 Ban evasion signals

Banning an account is useless if the same person re-registers in 90 seconds. On ban
(confirmed minor, CSAM, trafficking, repeat severe abuse), hash and retain:

```sql
CREATE TABLE banned_identifiers (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    identifier_kind text NOT NULL CHECK (identifier_kind IN
                      ('phone_hash','email_hash','device_fingerprint_hash',
                       'photo_phash','payment_token_hash','vendor_ref_hash')),
    identifier_hash text NOT NULL,         -- HMAC-SHA256 with server-side pepper, never raw
    reason          text NOT NULL CHECK (reason IN
                      ('minor','csam','trafficking','severe_abuse','spam_farm')),
    banned_at       timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz,           -- NULL = permanent (minor/csam/trafficking)
    UNIQUE (identifier_kind, identifier_hash)
);
CREATE INDEX idx_banned_lookup ON banned_identifiers(identifier_kind, identifier_hash);
```

- Checked at registration, guest creation, phone/email attach (§8.4 upgrade), and photo
  upload (perceptual hash). A match blocks creation silently with a generic error — never
  tell an evader which signal caught them.
- Device fingerprinting is **abuse-prevention only**: hashed with a rotating pepper,
  never used for ads, analytics identity, or cross-app tracking, disclosed in the privacy
  policy, retained only while the ban stands. IP address alone is a weak signal (shared
  NAT, VPNs) — used for rate limiting, never as sole ban evidence.
- False positives happen (recycled phone numbers, shared devices). Appeal path is ID
  verification + human review; a successful appeal deletes the identifier row and is logged.

### 7.8 Legal compliance notes (lawyer required — this is a map, not advice)

- **Section 230** generally shields platforms from liability for user content, but it does
  not cover federal criminal law, and it does not protect a platform's own conduct
  (e.g. its own recommendation/design choices are increasingly litigated). Do not design
  as if 230 makes safety optional.
- **FOSTA-SESTA** carved sex-trafficking facilitation out of Section 230. Design consequences:
  no features that facilitate commercial sex transactions, no payment flow for meetups,
  rubdown/bodywork listings framed and moderated as massage only with explicit-sexual-services
  advertising banned in ToS and enforced (§10.4), trafficking indicators in the P1 queue,
  and a law-enforcement request process documented before launch.
- **State age-verification laws** (a growing patchwork — e.g. Texas, Utah, Louisiana and
  others have enacted laws aimed at adult content/services, with litigation ongoing and
  requirements varying by state) plus, if expanding, the UK Online Safety Act and EU DSA.
  Architecture consequence: jurisdiction is a server-side rules table
  (`jurisdiction → required assurance level`), evaluated from IP geolocation + declared
  residence, updatable without an app release. Some states may need to be geo-blocked at
  launch until verification there is compliant and affordable.
- **18 U.S.C. § 2258A** (NCMEC reporting + preservation), **COPPA** (under-13; we are 18+
  but the data-minimisation posture aligns), **state privacy laws** (CCPA/CPRA etc.: deletion,
  export, sensitive-data limits — location and sexual-orientation-adjacent data are sensitive),
  **biometric laws** (§7.3), **DMCA** (§11.5) and **non-consensual intimate imagery** removal
  obligations (state laws + the federal TAKE IT DOWN Act process) for private-photo abuse.
- **Record-keeping (18 U.S.C. § 2257)** applies to producers of sexually explicit content;
  whether/how it touches a user-generated platform must be determined by counsel, not assumed
  either way.
- Payments, if monetised later: adult-adjacent businesses face processor restrictions;
  confirm acceptable-use in writing before building billing.

### 7.9 Age-assurance API additions

| Method | Path | Notes |
|---|---|---|
| POST | `/age-assurance/start` | Returns nonce + vendor session config for on-device check |
| POST | `/age-assurance/attestation` | Signed vendor attestation → pass / step_up / fail |
| POST | `/age-assurance/id/start` | Vendor-hosted ID flow URL (step-up / strict jurisdiction / appeal) |
| GET | `/me/age-assurance` | `{ level, verified_at, reverify_by }` — never DOB or vendor data |
| POST | `/reports` | Existing endpoint; `category=underage_suspected` triggers §7.5 freeze |

---

## 8. Account or Anonymous — Two Modes, One Identity Model

Owner requirement: *"you can choose to get an account or be anonymous."* Both modes are
first-class, and anonymous is a **limited, expiring** mode — not a loophole. Age assurance
(§7), blocks, reports, and ban-evasion checks apply identically to both.

### 8.1 Capability matrix

| Capability | Anonymous guest | Full account |
|---|---|---|
| Age assurance (§7) | Required before browsing | Required before browsing |
| Browse map + grid | Yes — fuzzed, coarser minimum fuzz (800 m), banded distance only | Yes — user-controlled fuzz (75–1600 m) |
| Visible in grid/map | Optional, off by default; if on, public fields only, "Guest" badge | Yes, per privacy settings |
| See hosting pins / spots | Spots yes; hosting pins only if host opted in to guests | Yes |
| Messaging | Rate-limited: ≤ 5 new conversations/day, ≤ 20 messages/hour, text only, only to users who accept guest messages | Full, incl. media per album rules |
| Private albums (view / share) | **No** | Yes |
| Exact Share (§4.3) | **No** — neither send nor receive | Yes, 1-on-1 time-boxed |
| Video chat | **No** | Yes, consent-first (§11.2) |
| Drop pins / offer rubdowns | **No** | Yes (rubdown offers also require verified badge, §10.4) |
| Signal Match / AI score (§9) | Receive basic intent match; no AI score | Full |
| Profile photos | 1 photo, moderated (§10.3); no private album | Up to 9 public + private albums |
| Persistence | Auto-expires: 7-day identity, 24 h session, presence/pins on normal TTLs | Persistent until deleted |
| Recovery | None — lose the device/token, lose the guest identity (by design) | Email/phone/OAuth recovery |

Registered users control guest exposure: `accept_guest_messages` and `show_to_guests`
profile flags (defaults: messages **off** until opted in, grid visibility **on** for public
fields only — revisit defaults with beta feedback; safety wins ties).

### 8.2 Schema changes

A guest is a real `users` row with `account_kind = 'anonymous'`, so every existing FK
(profiles, blocks, reports, conversations) works unchanged. What differs is credentials
(none), expiry, and capability scopes enforced in the API layer.

```sql
ALTER TABLE users
    ADD COLUMN account_kind text NOT NULL DEFAULT 'account'
        CHECK (account_kind IN ('account','anonymous')),
    ADD COLUMN anon_expires_at timestamptz,        -- guests only; identity auto-deletes after
    ADD COLUMN upgraded_at     timestamptz;        -- set on anon -> account upgrade (§8.4)

-- Guests have no DOB on file (age assurance outcome is stored instead, §7.3),
-- so date_of_birth becomes nullable with a kind-aware check:
ALTER TABLE users ALTER COLUMN date_of_birth DROP NOT NULL;
ALTER TABLE users ADD CONSTRAINT users_dob_by_kind CHECK (
    (account_kind = 'account'   AND date_of_birth IS NOT NULL)
    OR (account_kind = 'anonymous')
);
-- auth_provider already allows 'anonymous' (§1.2). Guests: email/phone/password all NULL.
ALTER TABLE users ADD CONSTRAINT users_guest_no_credentials CHECK (
    account_kind <> 'anonymous'
    OR (email IS NULL AND phone_hash IS NULL AND password_hash IS NULL)
);
CREATE INDEX idx_users_anon_expiry ON users(anon_expires_at)
    WHERE account_kind = 'anonymous';

ALTER TABLE profiles
    ADD COLUMN accept_guest_messages boolean NOT NULL DEFAULT false,
    ADD COLUMN show_to_guests        boolean NOT NULL DEFAULT true;

-- Guest creation abuse signals (hashed only, short retention).
CREATE TABLE guest_creation_events (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid REFERENCES users(id) ON DELETE SET NULL,
    device_signal_hash text,
    ip_hash         text,
    created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_guest_creation_device
    ON guest_creation_events(device_signal_hash, created_at DESC);
```

Guest lifecycle job (worker, hourly): guests past `anon_expires_at` or inactive 72 h are
deleted — profile, photo, location, pins purged immediately; conversations show
"Guest left PULSE" tombstone to the other party; blocks/reports/ban identifiers retained
per §7.7. Activity extends `anon_expires_at` up to a hard cap of 30 days from creation,
after which upgrade-or-expire is forced. This prevents permanent throwaway identities.

### 8.3 Guest creation & sessions

1. Client requests guest session → server checks ban identifiers (§7.7), rate limits
   (per device-signal and IP: e.g. ≤ 3 guest identities/device/day), bot attestation
   (Play Integrity / App Attest / Turnstile-class challenge on web).
2. Age assurance (§7) runs **before** any grid data is returned. Fail/step-up handling is
   identical to accounts.
3. Server creates `users` + minimal `profiles` row (generated display name the user can
   edit, `age_display` from assurance band only — guests never display an exact age),
   issues a short-lived access JWT (15 min) + rotating refresh token (24 h) bound to a
   device key. JWT claims include `account_kind` and `scopes`
   (e.g. `discover:read`, `message:limited`); every endpoint checks scopes, so a guest
   token physically cannot call album/exact-share/video endpoints.
4. Redis: `ratelimit:{user_id}:guest_msg` counters enforce §8.1 limits; presence and
   fuzzing work as §2/§4.1 with the 800 m guest fuzz floor applied server-side.

### 8.4 Upgrade path: anonymous → account, nothing lost

`POST /auth/upgrade` with the guest refresh token + new credentials (email+password,
phone OTP, or Apple/Google). Same `user_id`, so profile, photo, conversations, blocks,
favourites, and Signal Match intents carry over untouched. Steps:

1. Verify guest session + device binding; re-run ban-identifier checks on the new
   email/phone hash (a banned person cannot launder identity through upgrade).
2. Attach credentials, set `account_kind = 'account'`, `upgraded_at = now()`,
   `anon_expires_at = NULL`, collect DOB (18+ CHECK applies), widen scopes, lift guest
   rate limits. Age assurance level carries over; if it was `age_estimated` and the
   jurisdiction requires more for full features, step up then (§7.3).
3. **Collision rule:** if the email/phone already belongs to an existing account, do not
   silently merge. Offer sign-in to that account instead; merging two identities with
   separate block/report histories is a support-assisted, audited operation only.
4. UX prompts at natural moments (hitting a guest limit, day-5 expiry warning), framed
   honestly: "Keep your profile and chats — add an email. Still no real name required."

### 8.5 API additions

| Method | Path | Notes |
|---|---|---|
| POST | `/auth/guest` | Create guest identity (age assurance required next; no grid before pass) |
| POST | `/auth/upgrade` | Guest → account, same `user_id` (§8.4) |
| GET | `/me` | Includes `account_kind`, `anon_expires_at`, capability `scopes` for UI gating |
| DELETE | `/me/guest` | Guest self-delete, immediate purge |

All existing endpoints remain, scope-checked per §8.1. Error shape for a guest hitting a
full-account feature: `{ "error": { "code": "account_required", "feature": "albums" } }`
so the client can show the upgrade prompt instead of a dead end.

---

## 9. AI Match Probability — "Reply Odds"

Owner requirement: *"an AI in the app that learns the users and gives them a score on
people they are interested in to see if they will message them back or not, like a
probability rating."*

**Definition (precise, because vague scores become snake oil):**

> **Reply Odds** = estimated probability (0–100%) that this person replies within 24 hours
> if you send them a first message now.

It is private to the viewer. The scored person never sees it, it is never a public
ranking, never an attractiveness score, and never a gate — every profile remains
messageable regardless of score. UI copy says "estimated chance they reply", never
"compatibility" or "match quality" without that definition attached.

### 9.1 Feature set

| Group | Features | Source |
|---|---|---|
| Mutual intent | Signal Match overlap (§1.7): both looking-now/hosting/etc., intent freshness | `user_intents`, Redis `intent:*` |
| Availability | Online now, minutes since active, typical active hours vs now, hosting/traveling flags | Presence (§2.2), profiles |
| Distance | Banded distance (never exact), same-spot/venue proximity | Location Vault display point |
| Recipient responsiveness | Historical first-message reply rate (Bayesian-smoothed, §9.3), median reply latency bucket, reply rate to profiles similar to viewer | Aggregated interaction events |
| Viewer profile strength | Profile completeness (§10.5), verified badge, photo count, bio present | Profiles |
| Recipient profile strength | Completeness, verified, looking-for tags | Profiles |
| Stated-preference fit | Overlap of looking-for, tribes/interests, position complementarity **as self-declared by both users**, age within each other's stated range | Profiles (self-declared only) |
| Learned preference | Cosine similarity between viewer's preference embedding (from taps/likes/passes) and candidate's profile embedding | §9.2 embeddings |
| Prior interaction | They viewed/tapped your profile, favourite, prior conversation, prior no-reply | Interaction events |
| Context | Time of day, day of week, city-level baseline reply rate | Server |

**Hard exclusions — never features, never inferred:** HIV status, PrEP status, health
data, race/ethnicity, exact location, message content, private-album contents, off-app
data. Sexual-health fields exist for user-to-user disclosure and filtering (§1.3); feeding
them into a desirability model would be discriminatory and would punish honesty. Position/
tribe/looking-for are used only as *stated mutual fit*, and users can see that in the
"why" chips (§9.5).

### 9.2 Model approach (phased, honest about data needs)

- **v0 — heuristic logistic model (launch).** Hand-set weights over §9.1 features through a
  logistic function, calibrated against the city baseline. No training data needed; ships
  with the MVP. Weights are config, reviewed monthly against observed reply rates.
- **v1 — learned model (after ~50k labelled first-messages).** Logistic regression first,
  then gradient boosting (LightGBM-class) if it beats logistic on calibration, not just AUC.
  Trained nightly on a rolling 90-day window; model version pinned per score (§9.6).
- **v2 — two-tower embeddings (at scale).** Viewer tower learns from likes/passes/taps/
  replies; candidate tower from profile attributes/tags/photo-embedding (moderated public
  photos only). Similarity feeds the v1 model as one feature — embeddings never replace
  the interpretable features, so "why" chips keep working.

**Labels & feedback loop.** Every first message creates a label: replied ≤ 24 h (positive),
no reply by 24 h (negative, censored if recipient was inactive the whole window — excluded,
not counted against them). Likes/passes/taps/dwell update the preference embedding;
blocks/reports are strong negatives for that pair and excluded from training the recipient's
responsiveness (being blocked by one person must not tank a global score). Watch for
feedback loops: high scores → more messages → more replies → higher scores. Mitigations:
score is shown as information, default sort stays distance/recency, "Best reply odds" sort
is opt-in, and a small exploration slot in that sort surfaces lower-scored profiles.

**Cold start.** New viewer: score = recipient responsiveness + intent/availability features
only, labelled low-confidence. New recipient: responsiveness = city/intent prior with
Bayesian smoothing `(replies + α·prior) / (messages + α)`, α ≈ 20, so 1/1 replies ≠ 100%.
New city: global prior until local volume exists. Confidence (`low|medium|high`, from
recipient message volume + viewer history) ships with every score; low-confidence scores
render as a range ("~40–60%") instead of false precision.

**Evaluation.** Offline: AUC, Brier score, calibration curve (predicted 70% should reply
~70% of the time — calibration is the product promise). Online: reply-rate lift for
score-sorted vs distance-sorted, message-volume distribution (is the model concentrating
all attention on 5% of users?), report/block rate on AI-surfaced conversations.

### 9.3 Inference: server-side, cached, cheap

- Scores computed server-side for the candidates already in the discovery viewport
  (≤ 100 profiles), batch-scored in one request; cached in Redis
  `score:{viewer_id}:{target_id}` TTL 15 min, invalidated on intent/presence change.
- Why not on-device: recipient responsiveness is aggregate server data that must never
  ship raw to clients. The viewer's preference embedding *can* move on-device in v2
  (compute similarity locally, send only the scalar) — noted as a privacy upgrade path,
  not launch scope.
- Latency budget: scoring adds ≤ 50 ms p95 to discovery; on timeout, grid renders without
  scores rather than blocking.

### 9.4 Privacy, control, anti-gaming, fairness

- **Opt-out:** `ai_scoring_enabled` toggle (default on for accounts, unavailable to guests).
  Off = no scores shown, preference embedding deleted, interaction events stop feeding the
  model (safety/moderation logging unaffected). "Delete my AI profile" is separate from
  account deletion and honoured within 24 h.
- **No sale, no ads, no sharing.** Interaction data is used for this feature and safety
  only, stated in the privacy policy; retention: raw events 180 days, then aggregated.
- **Anti-gaming:** targets never see their score; reply-rate farming via bot accounts is
  excluded by verified/liveness signals and velocity checks; score endpoints rate-limited;
  paying users (if monetised) cannot buy a higher score — paid boosts, if ever, are labelled
  as ads and excluded from the model.
- **Fairness:** monthly audit of score distribution and message-volume concentration across
  age bands and body types (self-declared, aggregated, k-anonymised); if the model
  systematically buries a group beyond what reply behaviour explains, features/weights are
  adjusted and the change logged. The score predicts *reply behaviour*, and the UI must
  never imply it measures worth or attractiveness.

### 9.5 UI placement & explainability

- **Profile sheet:** prominent pill — "Reply Odds ~72%" — with a "Why?" tap opening
  explainability chips: top contributing factors in plain language
  ("Both looking now", "Active 5 min ago", "Usually replies to first messages",
  "Shared interests: hiking, bears", "They viewed your profile").
  Chips never reveal exact recipient statistics ("replies to 83% of messages" is their
  private data; "usually replies" is the ceiling).
- **Grid card:** small optional pill (user-toggleable; off by default to keep the grid
  clean), colour-banded (≥70 emerald, 40–69 cyan, <40 muted — never red/shaming).
- **Sort:** "Best reply odds" alongside distance/recency in the filter bar, free like all
  core filters (§1). A one-line explainer sits in Settings → AI: what it is, what data it
  uses, how to turn it off.

### 9.6 Schema & API

```sql
CREATE EXTENSION IF NOT EXISTS vector;   -- pgvector, for preference embeddings (v2)

-- Append-only interaction log: the training data. Minimised, 180-day retention.
CREATE TABLE interaction_events (
    id              bigserial PRIMARY KEY,
    viewer_id       uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    target_id       uuid REFERENCES users(id) ON DELETE CASCADE,
    event_kind      text NOT NULL CHECK (event_kind IN
                      ('profile_view','tap','like','pass','favourite',
                       'first_message','reply','no_reply_24h','block','report')),
    context         jsonb NOT NULL DEFAULT '{}',  -- intent overlap, distance band, score shown
    created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_events_viewer ON interaction_events(viewer_id, created_at DESC);
CREATE INDEX idx_events_target ON interaction_events(target_id, event_kind, created_at DESC);

CREATE TABLE user_ai_settings (
    user_id            uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    ai_scoring_enabled boolean NOT NULL DEFAULT true,
    show_score_on_grid boolean NOT NULL DEFAULT false,
    updated_at         timestamptz NOT NULL DEFAULT now()
);

-- Learned preference embedding per viewer (v2); deleted on opt-out.
CREATE TABLE user_preference_embeddings (
    user_id     uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    embedding   vector(128) NOT NULL,
    model_version text NOT NULL,
    updated_at  timestamptz NOT NULL DEFAULT now()
);

-- Cached scores (also mirrored in Redis; Postgres is the audit trail).
CREATE TABLE match_scores (
    viewer_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    target_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    score         real NOT NULL CHECK (score BETWEEN 0 AND 1),
    confidence    text NOT NULL CHECK (confidence IN ('low','medium','high')),
    top_factors   text[] NOT NULL DEFAULT '{}',  -- explainability chip codes
    model_version text NOT NULL,
    computed_at   timestamptz NOT NULL DEFAULT now(),
    expires_at    timestamptz NOT NULL,
    PRIMARY KEY (viewer_id, target_id)
);
```

| Method | Path | Notes |
|---|---|---|
| GET | `/discover?include=reply_score` | Grid payload gains `reply_score { pct, confidence }` per card |
| GET | `/profiles/:id/reply-score` | `{ pct, confidence, factors: [{code, label}] }`; account-only, opt-out respected |
| POST | `/events` | Batched client events (`profile_view`, `tap`, `like`, `pass`); server derives message/reply labels itself |
| PUT | `/me/ai-settings` | `{ ai_scoring_enabled, show_score_on_grid }` |
| DELETE | `/me/ai-profile` | Deletes embedding + cached scores; stops model training use |

Example response:

```json
{
  "target_id": "…",
  "pct": 72,
  "confidence": "medium",
  "factors": [
    { "code": "mutual_intent", "label": "Both looking now" },
    { "code": "recently_active", "label": "Active 5 min ago" },
    { "code": "responsive", "label": "Usually replies to first messages" }
  ],
  "model_version": "v0-heuristic-2026.12"
}
```

---

## 10. Profile System — Photos, Bio, Stats, Tags

Extends §1.3. A profile is the product's storefront: rich enough to express identity,
structured enough to filter and score (§9), moderated enough to keep minors, bots, and
scams out (§7).

### 10.1 Profile fields (additions to §1.3)

```sql
ALTER TABLE profiles
    ADD COLUMN headline        text CHECK (char_length(headline) <= 80),
    ADD COLUMN pronouns        text CHECK (char_length(pronouns) <= 30),
    ADD COLUMN interests       text[] NOT NULL DEFAULT '{}',  -- curated tag ids, §10.2
    ADD COLUMN age_range_min   int CHECK (age_range_min BETWEEN 18 AND 99),
    ADD COLUMN age_range_max   int CHECK (age_range_max BETWEEN 18 AND 99),
    ADD COLUMN completeness    int NOT NULL DEFAULT 0
                               CHECK (completeness BETWEEN 0 AND 100),
    -- Rubdown / bodywork offers (§10.4). Massage framing only; see legal note.
    ADD COLUMN offers_rubdown  boolean NOT NULL DEFAULT false,
    ADD COLUMN rubdown_styles  text[] NOT NULL DEFAULT '{}',  -- deep_tissue, swedish, sports…
    ADD COLUMN rubdown_incall  boolean NOT NULL DEFAULT false,
    ADD COLUMN rubdown_outcall boolean NOT NULL DEFAULT false,
    ADD COLUMN rubdown_rate_note text CHECK (char_length(rubdown_rate_note) <= 80);
CREATE INDEX idx_profiles_interests ON profiles USING gin (interests);
CREATE INDEX idx_profiles_rubdown   ON profiles (offers_rubdown) WHERE offers_rubdown;

-- Optional social links: hidden by default, shown only if the user opts in per link.
CREATE TABLE profile_social_links (
    user_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform    text NOT NULL CHECK (platform IN ('instagram','x','tiktok','other')),
    handle      text NOT NULL CHECK (char_length(handle) BETWEEN 1 AND 60),
    is_visible  boolean NOT NULL DEFAULT false,
    PRIMARY KEY (user_id, platform)
);
```

Existing §1.3 fields stand: display name, bio (≤ 500 chars), age display, height/weight,
body type, position, looking-for, tribes, HIV/PrEP/testing/safe-sex (always optional,
`not_saying` respected, never used by the AI score §9.1), hosting/traveling, distance/
online visibility, ghost mode, fuzz radius.

### 10.2 Tags: tribes, interests, looking-for

- **Curated vocabularies, not free text**, for anything filterable: tribes (bear, otter,
  twink, jock, leather, …), interests (hiking, gym, gaming, …), looking-for (right now,
  dates, friends, chat, relationship, rubdown, …). Curated lists keep filters meaningful,
  keep slurs/hate tags out, and give §9 clean features. Vocabulary lives in a versioned
  config table served by `GET /tags`, so new tags ship without an app release.
- Free expression lives in headline + bio, moderated per §10.3.
- Tag selection caps (e.g. ≤ 5 tribes, ≤ 10 interests) prevent tag-stuffing the grid.

### 10.3 Photo system & upload moderation pipeline

- **Limits:** full account ≤ 9 public photos + private albums (§1.8); guest 1 public photo
  (§8.1). One primary photo (grid card + map pin); drag-to-reorder sets `sort_order`;
  crop/focal-point stored as metadata, originals re-encoded server-side.
- **Pipeline (every upload, no exceptions):** presigned upload to quarantine bucket →
  virus scan → EXIF/GPS strip + re-encode → CSAM hash-match + nudity/age-risk classifiers
  (§7.6) → auto-approve if clean, human queue if flagged → approved bucket, signed-URL
  delivery via CDN. `moderation_status` (`pending|approved|rejected`, §1.3) gates serving;
  pending photos are visible only to their owner, badged "in review".
- **Public-photo policy:** no explicit nudity in public photos (keeps the PWA/app-store
  options open and the grid usable in public); explicit content belongs in private albums
  under §4.5 rules, still hash-scanned. Face photos encouraged (verified badge §4.4
  requires liveness/photo match) but not mandatory — discretion is a feature for this
  audience; "no face pic" is a filterable stated preference, not a penalty.
- **Bio/headline moderation:** text classifiers + rules for contact-info spam, scam
  patterns, drug sales, and any solicitation involving minors (P0, §7.5). Flagged text is
  held from public view pending review; the user is told why in plain language with an
  appeal path.

```sql
ALTER TABLE profile_photos
    ADD COLUMN width_px        int,
    ADD COLUMN height_px       int,
    ADD COLUMN perceptual_hash text,
    ADD COLUMN safety_scan_id  uuid REFERENCES media_safety_scans(id) ON DELETE SET NULL,
    ADD COLUMN rejected_reason text;   -- user-facing code, e.g. 'explicit_public','not_you'
CREATE INDEX idx_profile_photos_phash ON profile_photos(perceptual_hash);
```

### 10.4 Rubdown / bodywork offers

- First-class intent (§1.7 Signal Match) + profile section (§10.1) + free filter pill.
  Offering requires a full account **and** the verified badge (§4.4) — bodywork means
  meeting strangers for touch; identity assurance is the minimum bar.
- **Legal framing, enforced in ToS + moderation:** listings are for massage/bodywork only.
  Advertising sexual services, prices for sexual acts, or coded equivalents is removed and
  repeat offences banned. Massage licensing law varies by state/city; the ToS places
  licensing compliance on the provider, and counsel reviews this section specifically
  under FOSTA-SESTA (§7.8) before launch. Rate note is free text for massage pricing;
  no in-app payment for rubdowns at launch (payments + bodywork + hookup context is a
  processor/regulatory minefield — revisit only with counsel and a willing processor).

### 10.5 Profile completeness meter

Server-computed weighted score stored on `profiles.completeness`, recomputed on every
profile/photo change: primary photo 25, ≥ 3 photos 15, bio 15, headline 5, looking-for 10,
tribes/interests 10, stats (height/body type/position) 10, verified badge 10.
Shown to the owner as a progress ring with the single most valuable next step
("Add a bio — profiles with bios get more replies"); used as a §9 feature; **never**
shown to other users as a grade, never paywalled.

### 10.6 Profile API additions

| Method | Path | Notes |
|---|---|---|
| GET | `/me/profile` | Full own profile incl. completeness + next-step hint |
| PATCH | `/me/profile` | Partial update; bio/headline pass §10.3 text moderation |
| POST | `/me/photos` | Returns presigned quarantine upload URL; photo starts `pending` |
| PUT | `/me/photos/order` | `{ photo_ids: [...] }` reorder + primary selection |
| DELETE | `/me/photos/:id` | Removes object + row; promotes next photo if primary |
| GET | `/profiles/:id` | Public sheet payload (allow-listed; guest view further reduced, §8.1) |
| GET | `/tags` | Versioned curated vocabularies (tribes / interests / looking-for / rubdown styles) |
| PUT | `/me/social-links` | Optional links, per-link visibility |

---

## 11. Build Plan — From Prototype to Real Users

### 11.1 Stack choice (recommendation)

| Layer | Choice | Why |
|---|---|---|
| API + WebSocket | **Node.js 22 + TypeScript + Fastify** (`ws` for WebSockets) | Fastest iteration for a small team; shared types with the web client; the spatial/Redis logic is I/O-bound, not CPU-bound. Go is the credible alternative if the team prefers it — the schema/API contract above is stack-agnostic. |
| Database | **PostgreSQL 16 + PostGIS + pgvector** | Spatial queries (§1.11), embeddings (§9.6), one system to operate. |
| Cache / realtime | **Redis 7** | Presence, geo pre-filter, TTL expiry, Pub/Sub fan-out, rate limits, score cache (§2). |
| Jobs | **BullMQ** (on Redis) | Upload scanning pipeline, pin/guest expiry, score recomputation, deletion jobs. |
| Media | **S3-compatible** (Cloudflare R2 or AWS S3) + CDN | Quarantine/approved buckets (§10.3), signed URLs, KMS envelope encryption (§4.5). |
| Video chat | **LiveKit** (cloud or self-hosted) + TURN | Do **not** build an SFU. LiveKit gives WebRTC rooms, consent-gated joins via server-minted tokens, mute/flip/end, and recording **disabled by configuration**. 1-on-1 only at launch. |
| Web client | **React + Vite PWA** | Installable, no app-store gatekeeping at launch (Sniffies model, §6); Capacitor wrap later if stores become viable. |
| Admin / moderation | Separate internal web app, same API, staff-only auth (SSO + hardware-key MFA) | Queue (§7.6), case actions, audit log. Never reachable from the public client bundle. |
| Age assurance / CSAM | Vendor SDKs (§7.3, §7.6) | Bought, not built. Budget per-check + platform fees. |

### 11.2 Repo structure (monorepo)

```
pulse-after-dark/
  apps/
    web/            # React + Vite PWA (map+grid, chat, video, onboarding)
    api/            # Fastify REST + WebSocket server
    worker/         # BullMQ jobs: scanning, expiry, scores, deletions
    admin/          # Moderation console (staff only)
  packages/
    shared/         # Types, API contracts, tag vocabularies, validation schemas
    db/             # Migrations (node-pg-migrate), seed scripts (mock data only)
  infra/
    docker-compose.yml
    livekit/        # LiveKit + TURN config (recording disabled)
  docs/
    backend-schema-and-api.md   # this document
    safety-runbooks/            # P0 minor report, CSAM/NCMEC, breach, LE requests
  .github/workflows/            # CI: typecheck, tests, migration check, secret scan
```

### 11.3 Local development (extends §5.1 compose)

Add to the §5.1 services: `worker` (same image as api, different command), `livekit`
(dev mode), `mailpit` (local email capture). Then:

```bash
docker compose up -d db redis minio livekit mailpit
pnpm install
pnpm --filter @pulse/db migrate        # applies §1 + §7–§10 migrations in order
pnpm --filter @pulse/db seed:mock      # fictional profiles around a test city — never real data
pnpm dev                               # api :8080, web :5173, worker, admin :5174
curl http://localhost:8080/v1/health
```

Age-assurance and CSAM vendors run in **sandbox/mock mode** locally (deterministic
pass/step-up/fail test personas). No real ID documents or real user photos in dev, ever.
Safety flows are tested with synthetic fixtures and tabletop exercises, not real content.

### 11.4 Milestones (MVP → launch)

Rough ranges for one experienced full-stack dev + part-time help; honesty over optimism.

| Milestone | Scope | Gate to proceed |
|---|---|---|
| **M0 — Foundations** (2–3 wks) | Repo, CI, migrations (§1), auth (account + guest §8), age gate + vendor sandbox (§7.2–7.3), legal entity + counsel engaged | Counsel reviews §7.8; vendor contracts signed or in negotiation |
| **M1 — Core discovery** (3–4 wks) | Profiles + photos + moderation pipeline (§10), Location Vault, split map+grid, free filters, Signal Match | Upload scanning live in staging; no unscanned media can be served (tested) |
| **M2 — Social** (3–4 wks) | Chat, albums/expiring media, exact share, pins/spots, blocks/reports, panic lock, guest limits | P0/P1 queues staffed in beta hours; report→freeze path load-tested |
| **M3 — Video + rubdowns** (2–3 wks) | LiveKit video chat (consent-first, no recording), rubdown offers/filter (§10.4) | Counsel sign-off on rubdown framing; video abuse controls (block/report mid-call, screenshot warning) |
| **M4 — AI v0** (1–2 wks) | Reply Odds heuristic (§9.2), events pipeline, opt-out, why-chips | Calibration check on beta data; fairness audit baseline |
| **M5 — Closed beta, Reno-first** (4+ wks) | Invite-only real users, one city, moderation coverage matched to hours, feedback loop | Report SLA met for 4 consecutive weeks; age-assurance false-pass rate within vendor spec; no P0 backlog |
| **M6 — Public launch** | pulseafterdark.app live, jurisdiction rules table (§7.8) enforced, status page, incident runbooks | §11.5 checklist complete — all of it, not most of it |

### 11.5 Must exist before real users (non-negotiable checklist)

**Safety & legal**
- [ ] Age-assurance vendor contracted, integrated, and tested incl. step-up and appeal (§7.3)
- [ ] CSAM hash-matching access approved + pipeline live; NCMEC CyberTipline reporting
      registered and runbook rehearsed (§7.6)
- [ ] Moderation staffing covering P0 SLA (1 h, 24/7) or launch hours/scope reduced to match
- [ ] Report/block/freeze flows live; suspected-minor fast lane tested end-to-end (§7.5)
- [ ] Privacy policy, Terms of Service, Community Guidelines (18+, no sexual-services
      advertising, no minors, consent rules) — lawyer-drafted/reviewed
- [ ] DMCA designated agent registered with the U.S. Copyright Office; takedown process live
- [ ] NCII (non-consensual intimate imagery) removal process live
- [ ] Jurisdiction rules table + geo-blocking for non-compliant states (§7.8)
- [ ] Law-enforcement request + emergency-disclosure process documented
- [ ] Business entity, insurance, and payment-processor acceptable-use confirmed in writing
      (before any monetisation)

**Security & privacy**
- [ ] Pen test (auth, IDOR on albums/exact-share, location triangulation attempts) + fixes
- [ ] Data export + account deletion (self-serve, honoured ≤ 30 days, legal-hold aware)
- [ ] Breach notification plan; secrets management; staff access least-privilege + audit logs
- [ ] Location-privacy red team: averaging/trilateration against fuzz + banding (§4.1)

**Operations**
- [ ] Backups + restore drill (Postgres PITR), uptime/error alerting, report-queue-age alerting
- [ ] Support channel with published response times; ban-appeal path (§7.7)
- [ ] Moderator training, wellbeing rotation, and P0 escalation roster (§7.6)

### 11.6 What this plan deliberately does not promise

- App-store approval (hookup apps face restrictive review; PWA-first is the launch path, §6).
- E2E-encrypted DMs at launch (conflicts with upload scanning; §7.6 — roadmap item with
  client-side scanning design, not a launch claim).
- AI accuracy before data exists (§9.2 v0 is a calibrated heuristic, labelled as an estimate).
- Legal compliance by architecture alone: §7.8 is a map for counsel, and state age-verification
  law is moving. The jurisdiction rules table exists precisely so the product can adapt
  without a rewrite.

---

*Sections 7–11 added Dec 24, 2026, per owner requirements: zero-tolerance age assurance,
account-or-anonymous modes, AI Reply Odds probability, full profile system, and the
concrete build plan for PULSE AFTER DARK (pulseafterdark.app). Design only; mock data;
no real user data.*
