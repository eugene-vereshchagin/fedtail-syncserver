# fedtail-sync changelog

The server's versions are fedtail's: one number for both, released together (a version of
fedtail-sync with nothing new in it is the same server under the new number). The protocol
number (`GET /v1`, [PROTOCOL.md](PROTOCOL.md)) changes only when a client would have to.

## 0.26.3 — 2026-12-25

Nothing new in the server: the same one under fedtail 0.26.3's number (changes on
fedtail's side; protocol 2 as before).

## 0.26.2 — 2026-12-23

Nothing new in the server: the same one under fedtail 0.26.2's number (changes on
fedtail's side; protocol 2 as before).

## 0.26.1 — 2026-12-20

Nothing new in the server: the same one under fedtail 0.26.1's number (changes on
fedtail's side — its sync client packs a full journal by itself and keeps blobs under the
server's size limit; protocol 2 as before).

## 0.26.0 — 2026-12-20

Nothing new in the server: the same one under fedtail 0.26.0's number (changes on
fedtail's side — its Nostr key travels in the journal as before, no new slot; protocol 2
as before).

## 0.25.4 — 2026-12-13

Nothing new in the server: the same one under fedtail 0.25.4's number (changes on
fedtail's side; protocol 2 as before).

## 0.25.3 — 2026-12-08

Nothing new in the server: the same one under fedtail 0.25.3's number (changes on
fedtail's side; protocol 2 as before).

## 0.25.1 — 2026-12-02

Nothing new in the server: the same one under fedtail 0.25.1's number (changes on
fedtail's side; protocol 2 as before).

## 0.25.0 — 2026-11-30

Nothing new in the server: the same one under fedtail 0.25.0's number (changes on
fedtail's side; protocol 2 as before).

## 0.24.4 — 2026-11-29

Nothing new in the server: the same one under fedtail 0.24.4's number (changes on
fedtail's side; protocol 2 as before).

## 0.24.3 — 2026-11-28

Nothing new in the server: the same one under fedtail 0.24.3's number (changes on
fedtail's side; protocol 2 as before).

## 0.24.2 — 2026-11-26

Nothing new in the server: the same one under fedtail 0.24.2's number (changes on
fedtail's side; protocol 2 as before).

## 0.24.1 — 2026-11-25

Nothing new in the server: the same one under fedtail 0.24.1's number (changes on
fedtail's side; protocol 2 as before).

## 0.24.0 — 2026-11-24

Nothing new in the server: the same one under fedtail 0.24.0's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.9 — 2026-11-23

Nothing new in the server: the same one under fedtail 0.23.9's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.8 — 2026-11-22

Nothing new in the server: the same one under fedtail 0.23.8's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.7 — 2026-11-20

Nothing new in the server: the same one under fedtail 0.23.7's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.6 — 2026-11-20

Nothing new in the server: the same one under fedtail 0.23.6's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.5 — 2026-11-19

Nothing new in the server: the same one under fedtail 0.23.5's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.4 — 2026-11-18

Nothing new in the server: the same one under fedtail 0.23.4's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.3 — 2026-11-17

Nothing new in the server: the same one under fedtail 0.23.3's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.2 — 2026-11-13

Nothing new in the server: the same one under fedtail 0.23.2's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.1 — 2026-11-12

Nothing new in the server: the same one under fedtail 0.23.1's number (changes on
fedtail's side; protocol 2 as before).

## 0.23.0 — 2026-11-12

Nothing new in the server: the same one under fedtail 0.23.0's number (changes on
fedtail's side; protocol 2 as before).

## 0.22.9 — 2026-11-11

Nothing new in the server: the same one under fedtail 0.22.9's number (changes on
fedtail's side; protocol 2 as before).

## 0.22.8 — 2026-11-11

Nothing new in the server: the same one under fedtail 0.22.8's number (changes on
fedtail's side; protocol 2 as before).

## 0.22.7 — 2026-11-10

Nothing new in the server: the same one under fedtail 0.22.7's number (changes on
fedtail's side; protocol 2 as before).

## 0.22.6 — 2026-11-09

Nothing new in the server: the same one under fedtail 0.22.6's number (fixes on fedtail's
side, among them sync through WebDAV no longer re-making its folders every round;
protocol 2 as before).

## 0.22.5 — 2026-11-09

Nothing new in the server: the same one under fedtail 0.22.5's number (a bug fix on
fedtail's side: a server down for a moment no longer logs it out; protocol 2 as before).

## 0.22.4 — 2026-11-09

Nothing new in the server: the same one under fedtail 0.22.4's number (the phone on
Android 11, a picture's and a post's look-up, tags' menus are fedtail's side; protocol 2 as
before).

## 0.22.3 — 2026-11-03

Nothing new in the server: the same one under fedtail 0.22.3's number (the update check,
sync's set-up and "a device joined" are fedtail's side; protocol 2 as before).

## 0.22.2 — 2026-11-02

Nothing new in the server: the same one under fedtail 0.22.2's number (bug fixes on
fedtail's side).

## 0.22.1 — 2026-11-02

Nothing new in the server: the same one under fedtail 0.22.1's number (bug fixes on
fedtail's side).

## 0.22.0 — 2026-10-30

The first version in a repository of its own (until now it came inside fedtail's).

- **Protocol 2: a journal is its key's.** The devices derive from the key a journal id and a
  secret (`X-Fedtail-Journal`, `Authorization: Bearer`); the key never comes here, and no
  fediverse server is asked anything — the `read:accounts` token, `instances`, the token
  checks and their limits are gone (an older config still starts: they are said and
  ignored). Paths under `/v2`; `GET /v1` answers protocol 2, so an older client stops.
- **Invite codes**: a journal is made only with one (`X-Fedtail-Invite`), at most
  `new_journals_per_minute_per_ip`. `invite add <name> [code]`, `invite list`,
  `invite revoke <name>` on the command line; a code is shown once, only its hash kept;
  taken back, it takes the journals made with it away.
- The key under a password apart from the journal: `PUT/GET /v2/escrow`, its id in
  `X-Fedtail-Escrow` (never in a URL a log keeps), derived from the password and the
  fediverse account (one person's: a guess tests one, not everyone); asked at most
  `escrow_gets_per_minute_per_ip` (an IPv6 /64 counts as one) and
  `escrow_gets_per_minute` by everyone together; an id another journal holds is refused
  (409).
- `journals_per_invite` (5): one invite code makes at most so many journals.
- The journals of protocol 1 are dropped at the first start.
- A device packs its own journal: `DELETE /v1/devices/<device>?before=N` drops that
  device's blobs older than its snapshot (protocol 1 still — `GET /v1` says `compact`), and
  the quota they took is free again. The others' blobs are never touched.
- The pictures of drafts: `PUT` / `GET` / `DELETE /v1/media/<name>` (protocol 1 still —
  `GET /v1` says `media_kb` when the server keeps them). Sealed by the devices like the
  blobs, named by a keyed hash (the same picture stored once). Guarded against a loop of
  drafts: a quota of their own per account where the least used go first
  (`media_quota_mb`, 50), a size (`max_media_kb`, 4096), a pace (`media_per_minute`, 30),
  an age (`media_keep_days`, 30); counted in `total_mb`; gone with the journal.

- Protocol 1: store, fetch and delete an account's sealed blobs; who is who asked of each
  account's own fediverse server with a `read:accounts` token.
- No more `/.well-known/fedtail-sync`: the server is a service of its own, and a client
  takes its address from its config. `public_url` is ignored with a warning.
- Guards itself — it faces the internet: `timeout_seconds` for a silent connection (a whole
  request within twice that), `max_connections`, `requests_per_minute_per_ip`, token checks
  capped per address and in all (`verifications_per_minute_per_ip`,
  `verifications_per_minute`), an honest `Content-Length` required, `total_mb` for the
  disk, no redirects and (with `"*"`) public peers only for the token check, a plain
  "internal error" for anything broken inside. `client_ip_header` for a proxy on the same
  machine (`CF-Connecting-IP`, `X-Real-IP`), believed from loopback only.
- `--version`; its own tests (`tests/`, the standard library only) at 100 % of lines
  (`tools/coverage.py --fail-under 100`), bandit, in a CI job a release waits for.
