# The New York World's FUN puzzles: notes for the reader (world reader notes, version 2)

These puzzles ran in FUN, the New York World's Sunday supplement, from 1913 on, and were reprinted the same day or
later by other papers (the Milwaukee Sentinel, the Minneapolis Journal). The pages are newspaper scans, often worn.
READ.md holds as written. These notes add what this paper does differently.

## Clue labels: square pairs

The World labels each clue by the two numbered squares its word runs between, in one list, not under Across and
Down: `1-2. Part of a fish.` The printed numbers sit in the end squares of each word and do not follow the modern
numbering. Write every clue in READ.md's form, and the printed pair on its own line after it:

```
A2. Part of a fish. ~ FIN
A2 ^Printed: 1-2
D1. A coin. ~ DIME
D1 ^Printed: 33-34
```

- `A` when the word runs left to right, `D` when it runs top to bottom.
- The number after `A` or `D` is the **modern number of the word's first square in your grid**, not a printed
  number: number the squares that start a word, left to right along each row, top to bottom, from 1. A square starts a
  word when a letter square follows it to the right (an across word) or below it (a down word), and the square
  before it in that direction is the edge, `#` or `_`. Check your numbering with a small script (allowed), and say
  in notes.md that you did.
- `^Printed:` is the label as printed: the two numbers joined by one hyphen, whatever separator was printed (a
  space, a comma, a dash). Write it as printed even when it looks wrong. If the pair is misprinted (it names squares
  the word does not run between, or a number is blotted), add a doubt with `where` = the clue's printed line,
  `A2^Printed`, saying which squares the word really runs between.
- The clue text leaves out the label and the dash or period printed after it.
- A word in the grid that has no printed clue gets no clue line (READ.md): list it in notes.md.
- **Printed letters win over sense.** When the letters you can see in a clue spell a word that does not fit (the
  print shows "Mad knowledge of." and the answer is KNEW), write what is printed ("Mad"), not the word that makes
  sense, and add a doubt for that clue with `why` = `misprint?` and the word that makes sense as `alternative`.
  Never write a word from context over letters you can read; if a letter is truly blotted, say so (`how` =
  `context`) and give what is visible in `why`. (nyw-1914-s2, No. 50: both readers wrote "Had" over a printed "Ma…".)

## The grid

- The figures are diamonds, X shapes, crosses and other outlines. Every position of the smallest rectangle around
  the figure that is not a square of the puzzle is `_` (READ.md).
- The centre of a figure is often a shaded cross or panel with the puzzle's number printed in it ("No 35"). It is
  not squares: write it as `_`, and give the number in notes.md as `NUMBER: 35` (`NUMBER: none` when none is printed
  in or over the grid).
- Letters printed in the blank puzzle (a starter word, a "partly filled in" puzzle) are letters like any other, and
  are mentioned in notes.md.

## Which page is which

- The puzzle's page often also prints **last week's solution** (a small filled figure): that is another puzzle's
  key, never this one's.
- The solution page (the next Sunday's) often also prints **that week's new puzzle**. Take letters only from the
  filled figure headed as the solution to last week's puzzle, and check its outline is this puzzle's. If no filled
  figure on the solution page is this puzzle's, write every letter square as `.` and say so in notes.md
  (`Key used: none: <why>`); otherwise give `Key used: <image name>: <the heading printed over it>`.

## Headers

- `Title`: the heading printed over this puzzle, as printed ("FUN'S CROSS-WORD PUZZLES", "Cross-Word Puzzle No. 37"),
  number and all. Not the page's banner.
- `Byline`: a credit line, as printed ("Today's cross-word puzzle was sent in by Harold Smith of Waterford, N. Y.").
  `Author`: the person's name in it, as printed, without a title (Mr., Mrs., Miss) or address; leave Author out
  when no person is named.
- Leave out `Feature` and `Difficulty`: the World prints neither.
