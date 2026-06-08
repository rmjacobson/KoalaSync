# Security & Privacy Review — KoalaSync

Audit conducted on `main` branch. Fixes are ordered by severity and designed for minimum implementation overhead.

---

## Critical

### C-1 — `OFFICIAL_SERVER_TOKEN` is a public static secret
**File:** `shared/constants.js:14`, `server/index.js:331`

Any client with access to the source can connect to the official server and send arbitrary events. The token provides no real security because it is intentionally public.

**Fix (low overhead):** The token cannot be made secret in an open-source client — this is a structural property of the architecture. The correct approach is to stop treating it as a security control and lean on room passwords as the actual auth layer. Two concrete steps:

1. Rename the constant to `PROTOCOL_HANDSHAKE_ID` to accurately describe what it is.
2. On the server, replace the hard reject on token mismatch with a version-incompatibility error, so the check becomes a protocol version gate rather than a fake auth gate.

No new infrastructure required. The rename also prevents future contributors from mistakenly treating this as a security boundary.

---

### C-2 — Hardcoded default salt for room password hashing
**File:** `server/index.js:20`

```javascript
const salt = process.env.SERVER_SALT || 'koalasync_salt_3i';
```

If `SERVER_SALT` is not set, the fallback is a known public string, reducing HMAC-SHA256 to a plain (salted-with-public-value) hash.

**Fix (low overhead):** Remove the fallback entirely and fail fast at startup if the variable is missing.

```javascript
const salt = process.env.SERVER_SALT;
if (!salt) {
    console.error('[FATAL] SERVER_SALT environment variable is not set. Refusing to start.');
    process.exit(1);
}
```

Add `SERVER_SALT` to `.env.example` with a generation instruction (`openssl rand -hex 32`). No API changes, no client changes.

---

## High

### H-1 — X-Forwarded-For header trusted unconditionally, bypassing all rate limits
**File:** `server/index.js:317`

Any client can set `x-forwarded-for` to an arbitrary IP and bypass connection rate limiting, auth failure tracking, and health rate limiting.

**Fix (low overhead):** Add a `TRUST_PROXY` environment variable. Only read `x-forwarded-for` when it is explicitly enabled — i.e., when a reverse proxy is known to be in front of the server.

```javascript
const trustProxy = process.env.TRUST_PROXY === '1';
const forwardedFor = trustProxy ? socket.handshake.headers['x-forwarded-for'] : null;
const clientIp = forwardedFor ? forwardedFor.split(',')[0].trim() : socket.handshake.address;
```

Add `TRUST_PROXY=1` to the Docker / reverse proxy deployment docs. The `app.set('trust proxy', 1)` for HTTP routes is already correct and does not need to change.

---

### H-2 — Room password persisted in plaintext in `chrome.storage.local`
**File:** `background.js:251`

Passwords survive browser restarts in unencrypted local storage, readable by any extension with the `storage` permission or a compromised browser profile.

**Fix (low overhead):** Move the `password` field to `chrome.storage.session` instead of `chrome.storage.local`. Session storage is cleared when the browser closes, eliminating at-rest persistence. Users will need to re-enter passwords after a browser restart, which is the expected behavior for a sensitive credential.

Change in `getSettings()`: read `password` from `chrome.storage.session.get` and write it back there on save. All other fields (`serverUrl`, `roomId`, `username`) can remain in local storage.

---

### H-3 — `GET_STATUS` response leaks the active room password
**File:** `background.js:1354`

```javascript
roomPassword: currentRoom ? currentRoom.password : null
```

Any extension or content script that sends a `GET_STATUS` message receives the room password in the response.

**Fix (low overhead — one line):** Remove the `roomPassword` field from the `GET_STATUS` response object. No callers of `GET_STATUS` in the codebase use this field for anything functional.

---

## Medium

### M-1 — `<all_urls>` host permission is extremely broad
**File:** `manifest.base.json:15`

The extension can inject into every page the user visits, including banking and sensitive applications.

**Fix:** This permission is inherent to the "works on any video site" feature and cannot be safely narrowed without breaking functionality. No code change is warranted. The recommended action is to add explicit disclosure of this permission on the Chrome Web Store listing and in the README, so users can make an informed decision. Optionally, add a first-run notice in the popup UI.

---

### M-2 — peerId truncated to 8 hex characters
**File:** `background.js:227`

```javascript
const newId = self.crypto.randomUUID().substring(0, 8);
```

8 hex chars = ~4 billion values. On a shared relay with many users, collision probability is non-trivial, and a collision triggers session deduplication that disconnects another user.

**Fix (one character change):** Increase to 16 characters.

```javascript
const newId = self.crypto.randomUUID().replace(/-/g, '').substring(0, 16);
```

16 hex chars = 2^64 values, collision-proof in practice. The server's `peerId` field is already clamped to 16 chars (`server/index.js:375`), so no server changes needed.

---

### M-3 — Full room IDs exposed via `GET_ROOMS`
**File:** `server/index.js:619-623`

Any connected client can enumerate all active rooms and their full IDs, enabling passive surveillance and targeted join attempts.

**Fix (low overhead):** Return truncated IDs in the room list — enough for UI display, not enough to join.

```javascript
const list = Array.from(rooms.entries()).map(([id, r]) => ({
    id: id.substring(0, 4) + '***',
    peerCount: r.peers.size,
    hasPassword: !!r.passwordHash
}));
```

If the room browser feature needs joinable IDs, it should require the user to already know the full ID (i.e., received it out-of-band), which is the intended UX anyway.

---

## Privacy

### P-1 — Tab titles broadcast in every heartbeat
**File:** `background.js:1258-1263`

The browser tab title (often containing the video or episode name) is sent to all room peers and the relay server every 15 seconds.

**Fix (low overhead):** Add a `shareTabTitle` boolean setting (default: `true` for backward compatibility). When `false`, send `null` for `tabTitle` in all outgoing messages. One setting read in `getSettings()`, one conditional in the heartbeat emit. No server changes needed.

---

### P-2 — Media titles broadcast in every heartbeat
**File:** `background.js:1586`, `content.js` heartbeat

`navigator.mediaSession.metadata.title` is sent to all peers every heartbeat, revealing exactly what content is being watched.

**Fix (low overhead):** Combine with P-1 — a single `shareMediaInfo` setting controls both `tabTitle` and `mediaTitle`. Existing peers receive `null` for these fields when the user opts out, which the UI already handles gracefully.

---

### P-3 — Persistent peerId enables cross-session tracking by the relay operator
**File:** `background.js:224-229`

The peerId is stored in `chrome.storage.local` and persists indefinitely. The relay server can correlate all sessions from the same browser across rooms and time.

**Fix (low overhead):** Move peerId storage from `chrome.storage.local` to `chrome.storage.session`. The ID is regenerated each browser session, preventing long-term correlation. The sequence replay-protection (`lastSeqBySender`) resets naturally with each session, which is correct since sequences are per-connection. Add a note in the UI that "Your ID resets when you restart your browser."

The existing "Regenerate ID" button becomes the within-session equivalent.

---

### P-4 — No data minimization in heartbeats
**File:** `background.js:1577-1580`

All metadata fields (username, tabTitle, mediaTitle, volume, muted) are sent on every 15-second heartbeat regardless of whether they changed, maximizing what the relay operator observes over time.

**Fix (summary of options):**

This fix has moderate complexity because it requires tracking last-sent state across the heartbeat loop.

- **Option A (simplest):** Reduce heartbeat frequency from 15s to 30s and only include metadata fields when they differ from the previous heartbeat payload. Halves relay exposure with one interval change and a shallow diff check.
- **Option B (cleanest):** Split the heartbeat into two message types: a lightweight time-only pulse (`currentTime`, `playbackState`) sent every 15s, and a metadata update sent only on change. Requires a small server-side handler addition.
- **Option C (no code change):** Accept current behavior as a known trade-off given the relay's stated "no logs" policy, and document it in `PRIVACY.md` as a known limitation.

Option A is recommended for lowest overhead.

---

## Fix Priority Order

| # | Issue | Effort | Impact |
|---|---|---|---|
| 1 | H-3: Remove password from GET_STATUS | 1 line | High |
| 2 | C-2: Require SERVER_SALT at startup | 3 lines | High |
| 3 | H-1: Gate XFF on TRUST_PROXY env var | 3 lines | High |
| 4 | M-2: Extend peerId to 16 chars | 1 line | Medium |
| 5 | H-2: Move password to session storage | ~10 lines | High |
| 6 | M-3: Truncate room IDs in GET_ROOMS | 1 line | Medium |
| 7 | C-1: Rename token constant + update check | ~5 lines | Medium |
| 8 | P-1/P-2: Add shareMediaInfo setting | ~15 lines | Medium |
| 9 | P-3: Move peerId to session storage | ~5 lines | Medium |
| 10 | P-4: Delta heartbeats | ~30 lines | Low |
| 11 | M-1: Store listing disclosure | Docs only | Low |
