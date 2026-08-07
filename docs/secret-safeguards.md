# Secret safeguards

Baseline rule 4 asks for a technical safeguard against secrets where one is
practical, and for the gap to be written down where none is. This records the
gap, because there is one and it is structural.

## What the platform gives, and where

Secret scanning and push protection are free on **public** repositories. They
are enabled on every public repository here, and enabled as the default for new
ones, so a repository does not start out unprotected and quietly stay that way.

On **private** repositories they are part of a paid tier this organization is
not on. There is no scanner. That is the gap.

## What stands in for it

Nothing automated. The substitute is a rule and a habit, and it is weaker than a
scanner — a rule catches a secret when someone remembers it, a scanner catches
one when someone forgets.

- A credential, session cookie, token, or key is never committed. An
  `.env.example` carries key names and no values.
- A tool that reads an authenticated API selects an explicit field allowlist
  before anything is logged, serialized, or compared. Dumping a whole response
  to find one field is how a short-lived token ends up in a transcript.
- A leaked credential is rotated first and cleaned up second. Removing it from
  history does not un-leak it, and history is not the only place it landed.

## Why this is written down rather than fixed

Paying for scanning on private repositories would close the gap properly. Until
that is worth it, the honest position is that private repositories here are
protected by a habit, and that a reader of the baseline should know which of the
two they are relying on.

Revisit this when a private repository starts holding something whose leak would
cost more than the tier does.
