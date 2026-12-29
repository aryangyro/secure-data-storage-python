# FAQ

Questions that come up when people first read this project, answered
shortly. The README explains each idea in full; this file is for the
"yes, but why?" moments.

## Why hash the password instead of encrypting it?

Encryption is reversible: whoever has the key can get every password
back. Hashing is one-way, so there is nothing to steal that turns
back into passwords. The system never needs the original password —
it only needs to check whether the password you just typed matches
the one on file, and comparing hashes does that.

## If the hash is stored in the file, can't an attacker just use the hash to log in?

No. Login hashes what you type and compares it to the stored hash.
Typing the stored hash itself gets hashed again, producing something
different. The stored hash is a fingerprint, not a key.

## What does the salt actually buy me?

Two users with the same password get different hashes, so a leaked
file does not reveal who shares a password. It also defeats
precomputed tables: an attacker has to attack each user separately
instead of cracking the whole file in one pass. The salt is not
secret — it is stored next to the hash on purpose.

## bcrypt is installed on one machine and not another. Is that a problem?

The project falls back to PBKDF2 when bcrypt is missing, and each
stored hash records which method made it, so verification still works
either way. What you should not do is silently mix methods without
recording which one was used — then a future reader cannot verify
anything. Here the format string carries that information.

## The integrity hash is just SHA-256 of the record. Can't an attacker recompute it after editing?

Yes — and the README says so plainly. The integrity hash catches
accidental corruption and casual tampering, and it proves the record
changed. It does not stop a determined attacker who can edit the
whole file. That needs an HMAC with a key kept somewhere the file
is not. Knowing which of those two problems you have is the point.

## Why validate the input again when reading the file back?

Because the file may not have been written by this program. It could
have been edited by hand, restored from an old backup, or produced
by a buggy version. Validating on read means bad data is rejected at
the door instead of being trusted because it was already inside.

## Can I use this for real user accounts?

Not as-is. It is a learning project: one JSON file, no database, no
concurrent access, no password reset flow, no rate limiting. The
ideas — salted slow hashing, integrity checks, validate on read —
are the real ones. The storage layer is deliberately simple so the
ideas stay visible.

## What is the first thing you would change for a real system?

Move the records into a database with proper access control, keep
the integrity key (as an HMAC) outside the data store, and add
logging that records that an event happened without ever logging a
password or a full record.
