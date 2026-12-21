# Secure Storage Checklist

A quick pass to run before storing user records in a file or database.

## Before you store anything

- [ ] Is this field actually needed? Data you never collect cannot leak.
- [ ] Is the input validated for type, length, and allowed characters?
- [ ] Are sample and test records clearly fake, with no real passwords?

## Passwords and secrets

- [ ] Passwords are hashed with a slow, salted password hash, never
      stored in plain text and never encrypted reversibly.
- [ ] Each password gets its own random salt.
- [ ] Secrets live outside the repo, in environment variables or a
      secret manager.

## Integrity and tampering

- [ ] Each record carries an integrity hash so silent edits are visible.
- [ ] On read, the hash is recomputed and compared before the record
      is trusted.
- [ ] A mismatch is treated as an error to investigate, not quietly
      overwritten.

## Access and backups

- [ ] The data file is readable only by the account that runs the app.
- [ ] Backups are encrypted and tested by actually restoring one.
- [ ] Deleting a user also deletes or anonymises their backups on a
      stated schedule.
