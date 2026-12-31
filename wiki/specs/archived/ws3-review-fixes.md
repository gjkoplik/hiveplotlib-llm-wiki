# Spec: workstream 3 review fixes

## Problem

The maintainer's review of workstream 3 of [!36](https://gitlab.com/hiveplotlib/hiveplotlib/-/merge_requests/36) (drawing with datashader without storing every curve) found no wrong output. But some of the tests cannot fail, many are hard to read, and nothing says whether a branch is slower until after it merges.

- **Tests that pass when the code is wrong.** With edge values reversed inside each chunk, or small plots streaming by default, all 139 tests in `tests/datashader_test.py` still pass. With streaming switched off, only unit tests of private routing functions fail.
- **Tests that repeat each other or hide what they test.** Four tests are the same comparison (`tests/datashader_test.py:1094`, `1139`, `1178`, `1364`), and most of the file gets a single-pass render by leaving out the threshold on a small plot.
- **Speed tests that do not protect ordinary users.** Two tests compare today's code with itself (`tests/performance_regression_test.py:259`, `365`). With streaming forced on by default, they caught it 0 and 7 times out of 15.
- **Memory limits tied to a default that is about to change.** At the 50 points per curve in the signed [curve resolution spec](../lower-default-curve-resolution.md), one reading is 0.515 against a limit of 0.55 (`tests/performance_regression_test.py:138`) with nothing wrong.
- **No speed check before merging.** Benchmark history is captured on `master` only (`Makefile:10`).

Code is cited as of commit `d006b2a`.

## Outcome

**Datashader tests** (`tests/datashader_test.py`)
- A pandas test fails if edge values land on the wrong edges, if a render that should stream does not, if a small plot with stored curves streams by default, or if the full-plot function does not pass the threshold on.
- Every render test shows in its code whether it streams. Changing the default threshold changes the route of no render in this file, except in tests about the default.
- Each repeated comparison or render check exists once, and is as strict as today. No case that runs today is lost, except those listed under Deleted.
- Tests that check a render leaves the plot alone compare every chunk before and after.
- No docstring describes something its test does not do (today: `tests/datashader_test.py:456`).

**Curve tests** (`tests/hiveplot_test.py`)
- The fixed expected values say how they are derived, and are checked against stored curves as well as curves built during a render.
- The ambiguous-tag error is one test, opens with a clear sentence on what it checks, and fails if either direction lists the other's tags.
- No docstring describes what the code used to do.

**Memory tests** (`tests/performance_regression_test.py`)
- Their limits mean the same thing after the default curve resolution or the streaming threshold changes. They are fixed at 50 points and say in code whether they stream, and their comments say that is not necessarily what users get.
- **The long explanations above the constants at the top of the file become short, lined notes.** Every constant that sets a limit gets one, with one key point per line: what is compared, what it catches, what was measured and on which machine, the limit, and why that number. The full story stays. Long docstrings in the same file get the same treatment. For example:

  ```python
  # Drawing 10M edges must use far less memory than storing all their curves.
  #   Compares: drawing without stored curves vs. building and storing every curve
  #   Catches:  a render that keeps the curves it builds (ratio 1.0 or more)
  #   Measured: 3.63 GB vs. 8.46 GB, ratio 0.43 (canonical host, ringtail)
  #   Limit:    0.55
  #   Why 0.55: 28% above what we measured, but still far below 1.0
  ```
- No docstring claims a test always runs on a machine where it can be skipped.
- The same short, lined notes replace the long explanations in two related places: the scenario sizes and forced thresholds (`tests/_performance_regression_workloads.py:19`), and how peak memory is measured (`runners/performance/profiling_utils.py:124`, `150`).

**Speed before merging**
- One command says whether ordinary small plots got slower, quickly enough to run routinely. The same command with `FULL=1` compares every benchmark at every size, up to 2 million edges, including peak memory, so nothing in the benchmark history is a surprise after merging.
- This work adds a benchmark to `benchmarks/benchmarks.py` for drawing with datashader without stored curves, the main feature of workstream 3, which has no history today. It covers both time and peak memory.
- Neither check keeps its own list. Both run what is in `benchmarks/benchmarks.py`, the same file the history uses, so a benchmark added there joins them with no other change. The quick check picks by size, and names any timing benchmark it left out for having no small size.
- The quick check has been shown to flag a deliberate 20% slowdown in building, datashader drawing and matplotlib drawing, and both checks have been shown to flag nothing when a commit is compared with itself.
- `CONTRIBUTING.md` and `CLAUDE.md` say to run the quick check for any merge request that changes code in `src/`, to run the full one once before merging to `master`, and to paste the tables there. `runners/performance/README.md` says which benchmark command to use when.

**For library users:** plots look the same and no public function changes. Stored curves for one direction of an edge pair may change by floating-point rounding (largest seen: about 0.0000001).

## User API

With the work committed:

```bash
make benchmark-compare                            # this branch vs the point where it left origin/master
make benchmark-compare BASE=origin/v0.28.x        # vs where it left another branch
make benchmark-compare BASE=upstream/master       # from a fork
make benchmark-compare BENCH=matplotlib           # only the small-plot benchmarks matching a pattern
make benchmark-compare FULL=1                     # every benchmark at every size, before merging
```

The command is new. Without `FULL=1` it times only 78-edge and 5,000-edge plots, whatever `BENCH` says. With `FULL=1`, `BENCH` picks from everything. It fetches `BASE` first, names the two commits, and prints both times and the ratio for every benchmark, marking any that are 10% or more worse.

- A marked result does not make the command fail; being unable to compare does.
- A benchmark the older code cannot run shows as not available, and the rest still compare. This works for any new benchmark, with no code written for a particular one or a particular version.
- The quick check repeats each timing many times, alternating between the two commits, so a busy moment on the machine does not look like a slowdown.
- `git status` is the same before and after.
- It works on a machine that has never run ASV.

The new benchmark builds `HivePlot(..., persist_curves=False)` and draws it with datashader, timing it at the sizes `TimeRasterize` uses and recording peak memory at the sizes `PeakMemRasterize` uses.

## Deleted

- `test_time_call_ids_only_default_path_within_two_stage_band_tiny_scenario` and `test_time_call_default_path_within_single_shot_band_tiny_scenario`: replaced by the check that small plots do not stream by default, and by `make benchmark-compare`.
- `test_assert_raster_equivalent_fused_vs_two_stage_small_scenario`: repeats a datashader test.
- The test `test_datashade_hive_plot_mpl_ids_only_matches_two_stage`. Its check that the full-plot function stores no curves, and its comparison of the edge picture, move into a test that covers both functions.
- The private parameter `control_angle_axis_ids` (`src/hiveplotlib/hiveplot.py:1660`), in its own commit. The test suite, both custom-axis notebooks and 169 random two-layer hive plots gave the same results without it.

## Out of scope

- Replacing the words "fused" and "two-stage" across the branch. It waits for the end of the review; tests rewritten here use plainer words.
- Running benchmarks automatically in CI, [already rejected as too heavy](https://gitlab.com/hiveplotlib/hiveplotlib/-/blob/d006b2a/runners/performance/README.md#L42).
- Changing the default curve resolution or the streaming threshold. The threshold is expected to move from 1,000,000, so its explanation in the code is left for [that spec](../scale-thresholds-and-very-big-notebook.md) to rewrite.
- Making plots without stored curves stream at every size, which the unsigned [datashader route spec](../datashader-route-at-scale.md) proposes. Nothing here may assume they do not.
- Workstreams 4 and later, and all notebooks.

This page is the whole promise. The review notes behind it are evidence, not extra scope.

## Failure modes

Maintainer-named, 2026-12-29. The overall worry is "creating some AI slop here with these big work streams that we've done":

- "the code becomes harder to interpret"
- "there becomes gaps in the testing"
- "we're not actually profiling what we think we're profiling"
- "we break downstream support"

## Open questions

- None. The first one, whether a deliberate 20% slowdown can be flagged reliably, was settled by trial on 2026-12-29: a mark at 20% caught 8 of 24 slowed timings, and a mark at 10% caught 24 of 24 with no false marks on unchanged code.

## Sign-off

Only the user signs. A change to what this spec promises is a re-sign, recorded as a new line below. Lines here are never edited or removed.

```
Signed 2026-12-29 by Gary.
Re-signed 2026-12-29 by Gary: the mark moves from 20% to 10% worse. Flagging a deliberate 20% slowdown stays promised.
Re-signed 2026-12-30 by Gary: the memory tests are fixed at 50 points instead of 100. CI measures 1M edges, and the 10M-edge limits move to a local run before merging to `master`. Agreed in the "Move to 50 points per curve" thread at 19:07 UTC.
Changed 2026-12-30, approved by Gary while reviewing !52: the picture comparison listed under Deleted comes back for edges, because it was the only test that noticed the full-plot function drawing at the wrong resolution. It overlaps another comparison on purpose.
Closed 2026-12-30 by Gary.
```
