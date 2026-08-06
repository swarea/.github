# Repository baseline

This baseline applies to active, maintained repositories owned by this
organization, including applications, libraries, websites, games, and
infrastructure. Archived repositories, unchanged forks, and generated mirrors
are excluded.

These rules describe outcomes, not specific tools. If one does not apply to a
repository, that repository says why and what it does instead. Local rules may
be stricter.

## 1. Document how work is verified

Each repository documents how a change is considered ready. Automated checks
must have one primary entry point. If checks differ by platform or environment,
document a small verification matrix instead.

CI, when present, must run the same underlying checks. It must not define a
separate verification contract.

## 2. Record why the change was made and what was verified

The durable change record, usually the pull request or otherwise the commit,
explains the problem being addressed and lists the automated and manual checks
actually performed.

Do not report checks that were not run.

## 3. Keep one source for each binding policy

A binding policy has one canonical source. Documentation, tool-specific
adapters, automation, and platform settings must not contradict it.

If the platform cannot enforce the policy, write down the gap and the
alternative safeguard that covers it.

Examples:

- If a repository requires a merge method, disable conflicting methods in the
  repository settings.
- If `AGENTS.md` is canonical, `CLAUDE.md` imports it with `@AGENTS.md` instead
  of copying it.

A repository does not need a policy for every setting. Platform defaults are
acceptable when no binding policy has been declared.

## 4. Guard irreversible risks before they cause harm

Use technical safeguards where practical for secrets, destructive operations,
releases, and data migrations. Safeguards may include permissions, scanners,
protected environments, explicit approvals, backups, and tested restoration.

Where none of those is available, write down the gap and the approval or
recovery step that stands in for it.

## Changing this baseline

A change to this baseline explains the problem it addresses, which rule it
replaces or why a new rule is needed, which repositories are affected
immediately, and which require a local migration.
