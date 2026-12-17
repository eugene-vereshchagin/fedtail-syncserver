# fedtail-sync: planned work

## Nostr key backup (author's decision 2026-12-17)

fedtail gains full Nostr support (fedtail `docs/en/dev/protocols.md`, stages N1–N7). Stage N7: fedtail-sync
becomes the backup place for a Nostr private key.

- The key is encrypted **on the device** before it leaves it: NIP-49 `ncryptsec` (scrypt + XChaCha20-Poly1305,
  a password only the user knows). The server stores opaque bytes, as with every blob; it never sees, decrypts
  or uses the key.
- Unlike journal blobs, a key backup must survive compaction: a named slot per journal (for example
  `PUT/GET/DELETE /v2/slots/{name}`, a few KiB, latest value wins, with version / If-Match), not a blob in the
  sequence. Exact calls to be written into `PROTOCOL.md` when implemented, with tests.
- Guarding: slot size limit, a rate limit on reads of the slot (password guessing happens offline, but reads
  are still rationed and logged per device), deletion from any device of the account.
- Restore: a new fedtail device joins the journal as now, reads the slot, asks the password, decrypts locally.
- Not done without a separate decision: acting as a NIP-46 remote signer (that needs the key decrypted on the
  server).
