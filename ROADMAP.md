# fedtail-sync: planned work

## Nostr key backup — done on fedtail's side, no server change (2026-12-19)

fedtail's stage N7 (fedtail 0.26.0) keeps a Nostr key in the sync journal without anything new here: the key
is sealed **on the device** as NIP-49 `ncryptsec` (scrypt + XChaCha20-Poly1305, a password only the user
knows) and travels as one more "setting carried whole" (kv `nostr_backup`) inside the sealed journal — opaque
bytes to the server, as every blob. It survives compaction because a packed journal's snapshot carries every
newest-wins value. Protocol 2 unchanged.

The named slot planned on 2026-12-17 (`/v2/slots/{name}`, with its own size and read-rate limits) is not
needed for this; it stays an idea should a slot outside the journal ever be wanted.

- Not done without a separate decision: acting as a NIP-46 remote signer (that needs the key decrypted on the
  server).
