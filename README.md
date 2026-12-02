# The Baseline Atlas — forecast ledger

Every tennis forecast published on [thebaselineatlas.com](https://thebaselineatlas.com/ledger/), as it was locked before play.

- `records/<name>.json` is the exact canonical JSON that was hashed at lock time (keys sorted, no spaces, no trailing newline).
- `SHA256SUMS` lists the SHA-256 of every record file. Check them all with:

      sha256sum -c SHA256SUMS

- `ledger.json` / `ledger.csv` add the current state of each record (locked, graded or voided) and its grade.
  The result and the grade are not part of the hashed record.

Records are only ever added, never edited or removed. A git commit time is written by our own server, so it is not proof on its
own; the independent timestamp is when GitHub received the push, shown in this repository's Activity view. Records locked
before this repository existed (before December 2026) were added afterwards, so for those the push came after the match; the
site marks them as "added after play".
