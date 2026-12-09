# Case Studies: Secure Data Storage

Three short case studies about what goes wrong when data is stored
badly, and what this project does about each one. The companies are
not named — these are the patterns that keep showing up in real
breaches, written as small stories so you can see the mistake, the
cost, and the fix in one place.

The code in this repo (`secure_app.py`) demonstrates the fix for
each case. Run it and watch the output: every case below maps to
something the program actually does.

---

## Case 1: The plain-text password file

**What happened:** a small website stored its users' passwords
exactly as they were typed, in a plain database table. The site
worked fine for years. Then a backup file was copied to the wrong
place and ended up downloadable from the internet. Anyone who
found the link could read every password.

**What it cost:** every account on the site was compromised at
once — not one password at a time, all of them. Worse, many users
had reused the same password on their email and banking, so the
damage spread far beyond one small site. The site had to force a
password reset for everyone, and a lot of users never came back.

**The mistake:** storing the password itself. There was no reason
to. A website never needs to know a user's password — it only
needs to check, at login time, whether the password the user just
typed matches the one they chose when they signed up.

**What this project does instead:** passwords are never stored.
They are hashed (see the "Hashing vs encryption" section in the
README), and only the hash is kept. There is no `password` field
in a stored record at all — just `username`, `email`,
`password_hash` and `integrity`. If this project's file leaked,
an attacker would get hashes, not passwords, and would still have
to guess each password one at a time.

**Try it:** run `secure_app.py` and look at the stored records.
There is no password in them anywhere — not even the fake example
ones.

---

## Case 2: The fast, unsalted hash

**What happened:** a team did hash their passwords — but they used
plain SHA-256 with no salt. That looked secure on paper. In
practice, two users with the same password got the same hash, and
attackers had already pre-computed the SHA-256 hashes of millions
of common passwords (a "rainbow table"). When the database leaked,
the attackers just looked the hashes up. Common passwords fell in
seconds; even uncommon ones fell fast, because a computer can try
billions of SHA-256 guesses per second.

**What it cost:** most of the accounts were cracked before the team
had even finished telling users about the breach. The team had
done the right thing in principle — hashing — and still lost,
because of two details they got wrong.

**The mistake:** two details, both covered in the README. No salt
meant identical passwords produced identical hashes, so a
pre-computed table worked. And a fast hash meant guessing was
cheap.

**What this project does instead:** every password gets a fresh
random salt before hashing, so the same password hashed twice
gives two completely different results — you can see this in the
program's output (`Same password hashed twice differs: True`).
And the hashing is slow on purpose: bcrypt first, PBKDF2 as a
fallback. Checking one guess takes a noticeable fraction of a
second, which turns a million guesses from seconds into days.

**Try it:** change the sample users so two of them share a
password, then run the program and compare their stored hashes.
They will be different, because the salts are different.

---

## Case 3: The record nobody noticed had changed

**What happened:** an attacker got limited access to a server —
enough to change data, but not enough to take the whole system
over. They changed one user's email address in the user file to
an address they controlled, then used "forgot password" to take
over the account. The change sat there for weeks, because nobody
re-read the file and compared it with what it should have been.
The system kept working, the logs looked normal, and the tampered
record was only found by accident.

**What it cost:** one account, fully taken over, and weeks of
not knowing when it happened or whether other records had been
changed too. Once you find one silent change, you have to assume
there could be more — and proving there are not is slow, manual
work.

**The mistake:** the file had no way to prove it had not been
changed. The team checked passwords at login, but nothing ever
checked whether the stored records themselves were still the ones
they had written.

**What this project does instead:** every stored record carries
its own integrity hash — a SHA-256 hash made from the username,
email and password hash of that record, stored next to it. When
the file is read back, the hash is recalculated for every record
and each one is reported as PASS or FAIL. The program also makes
a tampered copy on purpose, with one record changed, and shows
that only that record fails the check. It even compares a tampered
sample file field by field and names the username and the field
that changed — `bob` / `password` — without ever printing a
password value.

**Try it:** open the secure output file, change one character in
one record, and run the verification step again. That record —
and only that record — should fail.

---

## What the three cases have in common

| Case | The real problem | The fix in this project |
| --- | --- | --- |
| Plain-text passwords | The secret itself was stored | Store a hash, never the password |
| Fast, unsalted hash | Guessing was cheap and repeatable | Random salt + slow hashing (bcrypt / PBKDF2) |
| Silent tampering | Nothing checked the stored data | Per-record integrity hash, verified on read |

None of these fixes is complicated on its own. The point of the
cases is that skipping any one of them leaves a hole the others
do not cover: hashing without salt falls to rainbow tables,
salted hashes without integrity checks can be edited silently,
and integrity checks are useless if the password itself is sitting
in the file in plain text.

---

*Written as a personal learning project. The cases are illustrative
stories built from common breach patterns, not reports of specific
real incidents — the patterns are real, the details are simplified
so the lesson is visible.*
