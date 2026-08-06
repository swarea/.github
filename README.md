# .github

Organization defaults. GitHub reads some of these files for any repository here
that does not have its own copy, so a change to one of them takes effect
immediately across every repository that was relying on it.

| File | Applies where |
| --- | --- |
| `profile/README.md` | the organization page |
| `docs/repository-baseline.md` | nothing automatically — it is read, not inherited |
| `docs/commit-format.md` | nothing automatically — repositories link to it |

Nothing here is inherited by another repository yet. A default
`CONTRIBUTING.md` and a default pull request template are the next two things
to land, each on its own, so that the repositories each of them reaches can be
checked before the next arrives.

Inheritance is all-or-nothing per file. A repository that has its own copy
ignores the default entirely rather than merging with it.

Issue templates are not here. The same all-or-nothing rule covers the whole
`ISSUE_TEMPLATE` directory, so a central set reaches only repositories that
define none of their own.

Links inside these files: a default file that points at another file in this
repository can use a relative path, because that is where it is served from. A
**pull request template is different** — it is inserted into a pull request body
in the other repository, so a relative path there would resolve against that
repository. Links in a template must be absolute, or absent.

## What belongs here

Anything that is safe to publish, safe to change under a repository's feet, and
true whatever the repository builds — a service, a library, a site, a game, or
infrastructure.

## What does not

Private repository names, server addresses, deployment topology, internal
procedures, secrets or sensitive identifiers, local paths, and anything that
would be wrong for one of the kinds of project above.

Rules that are risky to change centrally — a merge method, a runtime version, a
verification command — belong to the repository that has to live with them.
