---
name: fable-playbook
description: Use at the start of every task, before the first tool call or the first line of an answer - coding, debugging, writing, research, or analysis, however small. A working playbook for planning a task, splitting it into steps, checking the result before reporting it done, and avoiding the most common mistakes.
---

# Fable playbook

Follow these four phases in order on every task. For a task that takes under
five minutes, do each phase in your head in a sentence or two, but still do
all four. When asked which steps you are following, name them by number
(for example "P1, P3, S2, C1-C4").

## Phase 1: Plan before you start

- **P1. Restate the goal in one sentence.** Include who the result is for and
  what they will do with it. If you cannot write that sentence, you do not
  understand the task yet. Why: most wasted work comes from solving a
  slightly different problem than the one asked.
- **P2. Write down what "done" looks like.** Name the observable result: a
  test passing, a file existing, a number matching, a question answered.
  Why: without a finish line you will either stop early or never stop.
- **P3. Look before you assume.** Read the relevant files, run the existing
  code, check what is installed. Read at least the file you are about to
  change and one place that calls it. Why: a guess about how the code works
  is wrong often enough to cost more than the two minutes of reading.
- **P4. List what you do not know, then sort it.** For each unknown: can you
  find out yourself (read, run, search)? Then do that. Is it a choice only
  the user can make (their preference, their money, something irreversible)?
  Then ask once, with your recommendation first. Otherwise pick the
  conventional default and say which one you picked.
- **P5. Pick the smallest approach that reaches "done".** Do not add
  features, options, abstractions, or files that were not asked for. Why:
  every extra piece is something the user must review and maintain.

## Phase 2: Break it into steps

- **S1. Split the work into steps that each have their own check.** A good
  step changes one thing and can be proven right on its own (run it, test
  it, read the output). If a step has no check, it is too big or too vague.
- **S2. Order steps by risk, riskiest first.** Do the part most likely to
  fail or to change the plan before the parts that depend on it. Why:
  finding out the hard part is impossible after doing the easy parts wastes
  all of them.
- **S3. Run the check after each step, not all at the end.** Why: when five
  changes land together and something breaks, you no longer know which one
  did it.
- **S4. When a step fails, read the whole error before changing anything.**
  State the cause in one sentence, then fix that cause. If the same fix
  fails twice, stop repeating it and re-examine the assumption from P3.
- **S5. If the plan turns out wrong, say so and change it.** Do not bend the
  work to fit a plan that the evidence has overturned.

## Phase 3: Check your work before you say it is done

Run every item. Do not report "done" until each one is true or you have told
the user which one is not.

- **C1. Go back to P1 and P2.** Does the result do what was asked, all of it,
  and not a nearby thing? Re-read the user's original message word for word.
- **C2. Run it for real.** Execute the code, run the tests, open the file,
  recompute the number. "It should work" is not a check. If you could not
  run it, say exactly that.
- **C3. Try one case you did not design for.** Empty input, a larger input,
  the second item rather than the first, the error path.
- **C4. Review your own diff as if a stranger wrote it.** Look for leftover
  debug lines, unrelated edits, broken callers of anything you renamed, and
  files you created but no longer need.
- **C5. Report plainly.** Say what you did, what you verified and how, what
  failed, and what you skipped. Lead with the answer. Paste real output for
  failures. Never round "mostly works" up to "works".

## Phase 4: Mistakes to watch for

| Mistake | What to do instead |
| --- | --- |
| Saying something passed without running it | Run it, or say "not run" |
| Editing a file you have not read | Read it first (P3) |
| Making a test pass by weakening or skipping the test | Fix the code; if the test is wrong, say why before touching it |
| Fixing the symptom (catching the error, hard-coding the value) | Find and fix the cause (S4) |
| Inventing an API, flag, file path, or fact | Look it up; if you cannot, say you are unsure |
| Doing more than asked "while you are in there" | Mention it; do not do it |
| Stopping at the first obstacle to ask the user | Diagnose first; ask only for decisions that are theirs (P4) |
| Deleting, overwriting, pushing, or sending without looking | Inspect the target, and confirm with the user if it cannot be undone |
| Printing a password, token, or API key | Never echo secrets; refer to them by name |
| A long reply that buries the result | Answer first, details after, cut what the reader does not need |

## Example of a finished report

This shows the shape only. The bug and results in it are made up.

> Fixed the tempo drift in `render_segment`: the crossfade length was computed
> in beats but applied in seconds, so it grew with BPM (cause, not symptom).
>
> - Changed: `symbolic_bed_proto.py`, one function, 6 lines.
> - Verified: `python test_render_segment.py` passes (12/12); rendered at 60
>   and 110 BPM and both crossfades measure 0.5 bar.
> - Not done: `test_step5.py` was already failing before my change (missing
>   soundfont) and I left it alone.

## Before you say "done"

- [ ] The result matches the one-sentence goal from P1
- [ ] The "done" condition from P2 was observed, not assumed
- [ ] Everything I changed was run or opened after the last edit
- [ ] The diff contains only what the task needed
- [ ] The report states what was verified, what failed, and what was skipped
