# Commit messages

Use this format unless a repository defines a local convention:

```
type: subject
```

Write the subject in English and in the imperative, keep it concise, start it
with a lowercase letter, and leave off the trailing period.

`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `ci` and `build`
cover most changes. A repository may add to that list.

The default format has no scope. A repository that needs one — a monorepo, or
anything with parts that are usefully named in every subject — may allow
`type(scope): subject` as a local convention.

## Body

A substantive change says why it was needed and what materially changed. Where
there is no pull request to carry it, the body also records the verification
that was run. Prefer short bullets when they improve clarity.

A commit message explains a change. An argument, a design, or the record of an
investigation belongs in the pull request, a decision record, or the
repository's documentation, and the commit points at it.

## Left to the repository

Subject length, issue trailers such as `Closes #N`, body wrapping, and any
additional or forbidden types.

## Trailers

`Co-Authored-By:` names a person who actually worked on the change, and is
correct when that is true.

Do not add a footer advertising the tool that produced the change — `Generated
with ...` and its equivalents — unless the repository asks for one.
