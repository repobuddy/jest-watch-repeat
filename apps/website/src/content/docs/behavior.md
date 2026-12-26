---
title: What a repeat runs
description: Which tests each repeat runs, when the repeats stop, and what stays changed afterwards.
---

This page was checked against Jest 30.2.

## How many times

| You enter | Test runs |
| --- | --- |
| 2 or more | that many |
| 1, 0 or nothing | none |

To run once, press `Enter` from the usage screen instead.
After 1, 0 or an empty number, the prompt text stays on screen although repeat mode has ended.

## Which tests run

A repeat puts Jest in `--watch` mode, and it stays there afterwards.

| Before you press `r` | Each repeat runs |
| --- | --- |
| A `p` file filter or a `t` name filter is set | the tests that match it |
| No filter, some files changed | the tests related to changed files |
| No filter, nothing changed | no tests: `No tests found related to files changed since last commit.` |

This holds when you started with `--watchAll`, and after pressing `a`. To repeat every test, set a filter
that matches them all: press `p`, type `.`, and press `Enter`.

`--watch` needs git or Mercurial. In a `--watchAll` session outside a repository, a repeat makes Jest print
`--watch is not supported without git/hg, please use --watchAll` and exit with code 1.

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
