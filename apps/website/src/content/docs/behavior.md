---
title: What a repeat runs
description: Which tests each repeat runs, when the repeats stop, and what stays changed afterwards.
---

This page was checked against Jest 30.2.

## How many times

Enter a positive whole number. A count of 1 runs the tests once. A blank, zero or a number
outside the safe integer range closes the prompt without starting a test run.

## Which tests run

A repeat keeps the current watch mode and any file or name filters.

| Before you press `r` | Each repeat runs |
| --- | --- |
| A `p` file filter or a `t` name filter is set | the tests that match it |
| `--watchAll` or `a`, no filter | all tests, even outside a Git or Mercurial repository |
| `--watch`, no filter | the tests related to changed files |

## When a run fails

| Answer to `Run only failed tests?` | `always-repeat` | After a failed run |
| --- | --- | --- |
| no | `false` | the repeats stop |
| no | `true` | the repeats go on |
| yes | either | the repeats go on |

## Run only failed tests

The first run is the usual one. With `y`, the second and later runs keep only the test files that failed
in the run before.

- If nothing failed, the later runs find no tests and print `No failed test found.` They still count.
- "Only failed tests" mode stays on after the repeats end. Press `f` to leave it.

With `n`, the second and later runs turn that mode off, even if you had turned it on with `f`.

## Stopping

Once the runs start, pressing `Enter`, `r`, `q` or another key does not cancel the remaining ones.
A failed run stops them only in the case in the table above. To stop at once, quit Jest with `Ctrl+C`.
