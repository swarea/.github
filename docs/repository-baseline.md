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
- If the same guidance has to reach more than one agent, the copies must not be
  able to disagree. Importing one file from the other, generating one from the
  other, and a test that fails when they diverge all satisfy this. Two hand-kept
  copies do not.

The second example is written as an outcome on purpose. An earlier version
prescribed one mechanism — `CLAUDE.md` importing `AGENTS.md` — and a repository
here that had chosen a different one, a test pinning the two files together, was
read as violating this rule when it was enforcing it more strictly than the
example asked. A rule that names a mechanism turns every other working solution
into a false finding.

A repository does not need a policy for every setting. Platform defaults are
acceptable when no binding policy has been declared.

## Reading a difference before calling it a defect

A repository that differs from another is not thereby wrong. Rule 3 asks for one
source per policy, not one policy across repositories, and the section above
already says a repository that departs from a rule states why and what it does
instead.

So the question to ask of a difference is not what it is but **where its reason
is written**. Both of these have been mistaken here for drift:

- two agent files kept byte-identical by a test, whose docstring says the
  duplication is deliberate and asks that the contract and the test be changed
  together
- continuous integration left on manual dispatch, whose workflow says why —
  metered Actions minutes on a private repository, where a permanently red check
  would hide real failures

Both were read as defects from the outside — one by comparing file sizes, the
other by noticing a workflow file existed. Neither reading opened the file that
carried the reason.

**But a written reason is not a correct one.** A reason rests on a premise, and a
premise expires: a cost that is no longer charged, a tool limitation that has
since been lifted, a constraint that belonged to a different stage of the
project. A rule with its reasoning attached survives *longer* than one without,
because the reasoning makes it look settled — which is the failure mode, not a
defence against it.

So a difference has three states, not two:

| | what to do |
| --- | --- |
| no reason written | ask what it is |
| a reason written, premise still true | leave it alone |
| a reason written, premise no longer true | retire the rule, not just the reasoning |

Which means a rule should say **what would make it obsolete**, so the third case
can be detected by checking rather than by re-reading. Both examples above
already do this — one asks that its contract and its test change together, the
other names the condition under which its manual trigger goes back to automatic
**and how to confirm that condition without being misled**, because a refused run
presents as a failure rather than as a refusal. A rule written that way can be
tested against the world. A rule that only explains itself can only be agreed
with.

Note what that second clause is doing. A retirement condition still has to be
observed, and observation can go wrong in its own way — the same trap one layer
down. A rule that names the condition but not how to read it hands the next
person a test they can fail while believing they passed.

### The check can be what breaks the premise

A premise that names a finite resource has a further trap: **measuring it spends
it.** One rule here was kept because continuous integration minutes were metered
and runs were being refused. Confirming that the refusal had lifted meant running
the gates that had not run — which consumed enough of the allowance to bring the
refusal back within the hour. The measurement was honest, the conclusion was
correct at the moment it was drawn, and acting on it made it false.

So for a premise about capacity, quota, cost, or rate:

- a passing check proves the premise held **a moment ago**, not that it holds now
- the cheapest confirmation is someone else's evidence, not a fresh run of your
  own — another repository on the same account had been running CI all along,
  which cost nothing to observe
- when the change that follows will itself consume the resource, say so in the
  change, and say what to do when it runs out again

That last part is what saved this from being a mess rather than a lesson: the
change that turned the triggers on wrote down what to do if runs were refused
again — name the date, take the trigger out, leave no red check standing — and
when it happened, there was nothing to work out.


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
