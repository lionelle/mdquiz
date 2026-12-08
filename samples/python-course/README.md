# Example: auto-generated question banks for an intro Python course

This folder is a full-size, real-world example of what `mdquiz` banks look like
at scale: **12 item banks, 356 questions** (89 distinct questions, each in
four variations), one bank per module of an introductory Python programming
course. Its companion,
[`../c-data-structures-course/`](../c-data-structures-course/), was made the
same way for a C and data structures course.

## How these were made

The questions were **generated with Claude from the course's lecture
transcripts**, then checked in two stages before anyone used them:

1. **Generate.** For each module, Claude read that module's transcripts and
   wrote questions directly in `mdquiz` format (Markdown prompt + YAML front
   matter), following the authoring conventions below. Every question comes in
   several **variations** (`-v2`, `-v3`, `-v4`) that test the same idea with
   different values, so a quiz can give each student a different version.
2. **Answer independently.** Two separate "student" agents took the quizzes.
   They used only the transcripts as their source of truth and never saw the
   answer key.
3. **Flag disagreements.** Any question where a student agent's answer differed
   from the key was flagged and reviewed. The fault could lie with the key,
   with a prompt that was ambiguous, or with something the transcripts didn't
   actually cover.
4. **Instructor review.** Only after that did the instructor review the banks.

This makes the folder a reference for two things:

- what a large, consistently structured bank looks like in `mdquiz` format; and
- a workflow for LLM-written questions in which the questions are checked
  against the source material by independent solvers before a human reviews
  them. The conventions section below is close to what the generator was told.

## Layout

One directory per module. Each directory is one item bank, and files are
ordered by their numeric filename prefix:

```
01-getting-started/       07-recursion/
02-booleans-conditionals/ 08-error-handling/
03-functions-testing/     09-dictionaries-sets/
04-while-loops/           10-classes-objects/
05-strings-lists/         11-stacks-queues/
06-for-loops/             12-efficiency/
```

Each module's `parts/` folder holds the flowchart and code snippets pulled in
with `file:` partials. They are not questions on their own.

## Authoring conventions

- **No true/false** questions.
- Multiple choice is authored as **`multiple_select`** (choose all that apply),
  not single-answer multiple choice. The one exception is **match code to its
  flowchart** (and the reverse), which is inherently single-answer
  `multiple_choice`; its diagram/code choices live in `parts/` and are pulled
  in with `file:` partials.
- **Type hints:** from module 03 on, every function shown includes type hints
  (e.g. `def f(x: int) -> str:`). Questions never ask *about* the hints; they
  are just part of well-formed code.
- Each bank mixes question **types** at roughly the same difficulty:
  - **theory**: concept checks (`multiple_select`)
  - **code output**: "what does this evaluate to / print" (`fill_in_blank`)
  - **find the error**: numbered code that misbehaves; pick the line(s) to fix
    (`multiple_select`)
  - **code reading**: match expressions/calls to their results (`matching`)
  - **flowchart**: trace a `mermaid` diagram for given inputs
    (`multiple_select`)
  - **code / flowchart matching**: given code, pick its flowchart, or the
    reverse (`multiple_choice` + `file:` partials in `parts/`)
  - module 02 also includes a **truth table** (`fill_in_blank`)

## Exporting

One module as a Canvas QTI package, to import into an item bank:

```bash
mdquiz export samples/python-course/01-getting-started -o 01-getting-started.zip -f canvas
```

Every module, one `<module>.zip` per bank:

```bash
for d in samples/python-course/[0-9][0-9]-*/; do
  mod="$(basename "$d")"; mdquiz export "$d" -o "$mod.zip"
done
```

Export each module on its own rather than with `-r/--recursive`. Recursing
would pick up the `parts/` partials as if they were questions.

As a print-ready sheet (no answer key):

```bash
mdquiz export samples/python-course/01-getting-started -o sheet.md -f markdown
```

Mermaid flowcharts are rendered to images on export, which needs the mermaid
CLI (`mmdc`, or `npx @mermaid-js/mermaid-cli`). In Canvas, create the item bank
first, then import the QTI `.zip` into it.
