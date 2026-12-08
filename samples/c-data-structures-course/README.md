# Example: auto-generated question banks for a C and data structures course

This folder is a second full-size, real-world example of `mdquiz` banks at
scale: **11 item banks, 386 questions** (97 base questions, nearly all with
three variations), one bank per module of a course on C programming, memory,
algorithms and data structures. Its companion,
[`../python-course/`](../python-course/), was made the same way for an intro
Python course.

## How these were made

The questions were **generated with Claude from the course's lecture
transcripts**, then checked in two stages before anyone used them:

1. **Generate.** For each module, Claude read that module's transcripts and
   wrote questions directly in `mdquiz` format (Markdown prompt + YAML front
   matter), following the authoring conventions below. Each question has
   **variations** (`-v2`, `-v3`, `-v4`) that keep the prompt but change the
   data: new values, arrays or graphs, or a statement or two inverted so that
   memorizing which boxes to tick no longer works.
2. **Answer independently.** Two separate "student" agents took the quizzes.
   They used only the transcripts as their source of truth and never saw the
   answer key.
3. **Flag disagreements.** Any question where a student agent's answer differed
   from the key was flagged and reviewed.
4. **Instructor review.** Only after that did the instructor review the banks.

Code that a question claims produces some output was compiled and run in
exactly the form shown, rather than checked by reading it.

## Layout

One directory per module. Each directory is one item bank, and files are
ordered by their numeric filename prefix:

```
01-hello-linux-hello-c/          07-trees-and-heaps/
02-c-and-the-memory-stack/       08-hash-tables/
03-c-the-heap-and-executables/   09-dynamic-programming/
04-analysis-and-quadratic-sorts/ 10-graphs/
05-divide-and-conquer-sorts/     11-greedy-algorithms/
06-vectors-and-linked-lists/
```

Where a module has a `parts/` folder, it holds diagram or code snippets pulled
in with `file:` partials. They are not questions on their own.

## Authoring conventions

- **No true/false** questions.
- Multiple choice is authored as **`multiple_select`** (choose all that
  apply), so a student cannot pattern-match their way to the answer.
  Single-answer `multiple_choice` is kept for questions that really have one
  answer, such as matching code to a diagram.
- Each bank mixes question **types** at roughly the same difficulty: theory
  (`multiple_select`), code output (`fill_in_blank`), find the error
  (`multiple_select`), code reading (`matching`), diagram tracing and
  code/diagram matching (mostly over Graphviz `dot` diagrams), and step
  ordering (`ordering`).

Specific to C:

- **If a question quotes a result, the code shown must produce it.** A snippet
  that is only there to trace can be a bare function. Once the question quotes
  program or compiler output, the block is a complete program with `main`,
  which a student can paste in and build with `gcc -Wall`.
- **Undefined behavior is a legitimate answer**, and often the interesting
  one. Where a question turns on UB, the feedback says so instead of asserting
  whatever one compiler happened to print.
- **Memory diagrams** (stack frames, heap blocks, pointer arrows) play the role
  flowcharts play in the Python banks, and are drawn with Graphviz (see
  [Diagrams](#diagrams-graphviz-for-data-structures) below).
- **Prefer a Markdown table when the content is tabular:** stack contents,
  array state across sort passes, DP grids, adjacency matrices, hash buckets.
  Tables render natively, are screen-reader accessible and diff cleanly.
- **Never refer to an option by position in feedback** ("the second diagram").
  Canvas reorders options, so describe an option by its content instead.
- Complexity is written in LaTeX, e.g. `$O(n \log n)$`.

## Caveat: answer position in the base questions

In the **base** questions (the files without `-v2`/`-v3`/`-v4`), the correct
options sit at the front of the list and the last option is never correct.
This is an artifact of how they were generated; the variations deliberately
spread the correct options out.

Canvas New Quizzes shuffles answer choices on delivery, which defuses this, so
keep that setting on. For anything that does not shuffle, such as a print
sheet, permute the options first. For a printed exam, `mdquiz quiz` with
`shuffle_choices: true` in the spec does that.

## Exporting

One module as a Canvas QTI package, to import into an item bank:

```bash
mdquiz export samples/c-data-structures-course/04-analysis-and-quadratic-sorts \
  -o 04-analysis-and-quadratic-sorts.zip -f canvas
```

Every module, one `<module>.zip` per bank:

```bash
for d in samples/c-data-structures-course/[0-9][0-9]-*/; do
  mod="$(basename "$d")"; mdquiz export "$d" -o "$mod.zip"
done
```

Export each module on its own rather than with `-r/--recursive`. Recursing
would pick up the `parts/` partials as if they were questions.

As a print-ready sheet (no answer key):

```bash
mdquiz export samples/c-data-structures-course/04-analysis-and-quadratic-sorts \
  -o sheet.md -f markdown
```

Diagrams are rendered to PNG on export and bundled into the package, so you
need the renderers installed: Graphviz (`dot`) for almost every module, and
the mermaid CLI (`mmdc`, or `npx @mermaid-js/mermaid-cli`) for module 01. In
Canvas, create the item bank first, then import the QTI `.zip` into it.

## Diagrams: Graphviz for data structures

This course is where ` ```dot ` (Graphviz) blocks earn their place. **202
question and partial files draw with Graphviz**, in every module from 02 on
except 04. Only module 01's eight flowchart files use Mermaid. About
three-quarters of the Graphviz files are `parts/` options for "which diagram
matches this code" questions, pulled in with `file:`.

Graphviz wins for data structures because it can draw what a textbook draws:

- **Field-level pointers.** `shape=record` nodes have named fields (ports), so
  an arrow can leave a node's `next` field or one slot of an array, not just
  the node as a whole. Linked lists, vectors and stack frames all use this.
- **Straight rows and columns.** `rankdir=LR` (or `TB`) and `rank=same` keep
  an array, a bucket array or a list on one line, where Mermaid lets the
  layout wander.
- **Trees, heaps and weighted graphs**, with `shape=circle` nodes and edge
  labels for the weights.

For example, a hash table with chaining (from
[`08-hash-tables/parts/`](08-hash-tables/parts/)) is a single record for the
buckets, with an arrow from bucket 2 into its chain:

```dot
digraph h { rankdir=LR; node [shape=record, fontname="Helvetica"];
  b [label="{<b0> 0 |<b1> 1 |<b2> 2 |<b3> 3 |<b4> 4 |<b5> 5 |<b6> 6 |<b7> 7}"];
  k1 [label="ash"]; k2 [label="cat"]; k3 [label="dog"]; k4 [label="elk"]; k5 [label="fox"]; k6 [label="gnu"];
  b:b2 -> k1; k1 -> k2 -> k3 -> k4 -> k5 -> k6; }
```

Mermaid is still the quicker choice for simple flowcharts like module 01's,
and it handles trees and weighted graphs well. Its known weak spots are the
ones above: arrows always leave a whole node, a hash table's bucket array will
not hold a straight column, and a doubly linked list drawn with `<-->` comes
out as one line (draw two labeled arrows instead).

See [`../../docs/diagrams.md`](../../docs/diagrams.md) for how both kinds of
block are written and rendered.
