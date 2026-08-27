# Repository mark

A repository that wants a mark in its README puts it at `docs/assets/mark.png`
and displays it at 96×96. This page is what that file has to be, and
[`make-mark.html`](make-mark.html) is what makes it.

## The file

| | |
| --- | --- |
| size | **512 × 512** |
| ground | **`#f7f7f6`** |
| corner radius | **`size × 14 ÷ displayed size`** — 512 × 14 ÷ 96 = **75px** |
| format | PNG, RGBA. The corner is transparent and still carries the ground colour |

**The radius is derived, not chosen, and this is the part that gets it wrong.**
`14` is the large corner radius a project's own design tokens give; the mark is
rounded by the *proportion* that produces at the size it is displayed, carried up
to the size the file is written at. Applying 14px to a 512px file gives a
barely-softened square, which is not the same shape at all.

If a project's token is not 14, use its own. The formula is the rule; the number
is one project's answer to it.

## The ground

`#f7f7f6`. The card set shipped eighteen slightly different warm whites and they
had to become one value, so a mark does not shift shade depending on which card
it came from.

Two lighter values were tried first and are recorded because the reasoning
outlives them: a near-white dissolved against the page and left only the artwork,
and a grey read as a slab. This sits between.

## Making one

Open `make-mark.html` in a browser — no server needed — choose a source card, and
it downloads `mark.png`. The size, the displayed size, the radius token and the
ground are fields, so a project that differs edits them rather than the page.

Then check it, because the point of a derived rule is that it can be checked:

```
the file is 512 × 512
the pixel at (0, 0) is transparent
a pixel well inside is the ground colour
```

The strongest check costs nothing: **compare the alpha channel against a mark
that is already correct.** The two files share nothing but the rounding rule, so
an identical alpha channel is a direct proof that the curve and its antialiasing
match, rather than a resemblance someone judged by eye.

## Where the source card lives

**In the repository that uses it**, beside the mark it produces. A project can
then rebuild its own mark without depending on a folder that is not in any
repository — which is where the card set is, and it has already moved once.

The rest of the set is not a build input. It is a library of candidates, most of
which no project has chosen, and it does not belong in version control for the
same reason a folder of unused photographs does not: there is no diff to read and
no history worth keeping. Back it up somewhere; that is a different problem.

## Why this is here rather than in a project

The rule was written down inside one product's decision record, which is where it
was decided and not where it applies. The next repository to want a mark did not
find it, and its mark was built to a different shape. A rule that governs several
repositories has to be somewhere all of them can reach.
