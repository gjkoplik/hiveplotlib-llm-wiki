# Plan: workstream 3 review fixes

Spec: [ws3-review-fixes.md](../../specs/archived/ws3-review-fixes.md), signed 2026-12-29. Code is cited as of commit `d006b2a`.

## Approach

Settle the one uncertain promise first: whether a quick speed check can reliably show a 20% slowdown. Then build
`make benchmark-compare` as a thin Python script around ASV, which already builds two commits and alternates between
them. The script only chooses benchmarks and commits, prints the table, and keeps results out of the repo. After that,
strengthen the tests, and only then remove `control_angle_axis_ids`, so the stronger curve tests guard the removal.
The memory tests come last: two of the tests they delete are replaced by earlier workstreams.

A shell-only `asv continuous` target was rejected. It cannot name the benchmarks it left out, prints no table when a
benchmark fails on the older commit, and exits 1 on a slowdown.

## Ground rules for every agent

- Work only in this worktree (`hiveplotlib-53-ws3-fixes`, branch `53-ws3-review-fixes`) and in a scratch directory
  outside the repo. `~/repos/hiveplotlib` is the maintainer's checkout: never edit, switch branches, or run
  anything that writes there.
- Push nothing and post nothing on GitLab. The wiki repo is public: no personal details in this file.
- Do not run `make install` or `uninstall.sh`. They remove and replace the user-wide `hiveplotlib` Jupyter kernel,
  which points at the maintainer's environment.
- Set `MPLBACKEND=Agg`. Never run two test suites at once. Run benchmarks and memory tests with nothing else going.
- Mutation checks, slowed-down commits and changed defaults go in a scratch clone, never in this worktree.
- The 53 branch has moved one commit past `d006b2a` (`9e5d923`, `CLAUDE.md` only). Keep `CLAUDE.md` edits small and
  away from the paragraphs it changed, so the two merge cleanly.
- Do not edit any notebook. Do not commit the `wiki` submodule pointer; stage files by name.
- Later specs will change 100 points per curve to 50, move the 1,000,000 streaming threshold, and may make plots
  without stored curves stream at every size. Tests must not depend on today's values, except the ones the spec pins.
- Style: tests state their route in code. Comments are short and lined, and keep the machine and the reason for each
  number. No history in docstrings. No code for one particular benchmark or version. Prefer less code.
- Rewritten tests say "stored curves" or "curves built during the render", and "streamed" or "single-shot". Existing
  constants, helpers and tests that only need a small edit keep their names; the full rename is a later job.

## Checks

Preflight, once: `uv venv --python 3.12 .venv && source .venv/bin/activate && uv pip install -e . --group dev
--group docs --group perf --group ruff --group testing --group ty`, then
`python -m ipykernel install --prefix .venv --name hiveplotlib-ws3-fixes`.

Run with the venv active and `MPLBACKEND=Agg`:

- Tests: `make test` (parallel, warnings are errors, 100% coverage of `src/`)
- Performance tests: `make test-performance` (serial; includes the two 10M-edge tests, about 6 minutes, 24 GB total RAM)
- Lint and format: `ruff format --check && ruff check` (`make format` also upgrades packages)
- Types: `make ty`
- Build or docs: none needed; no file here is part of the Sphinx docs
- Structure: `tests/performance_constants_consistency_test.py`, part of the performance tests
- Run the app: no UI

Known red CI, not ours: `uv_audit` (docutils, pillow, soupsieve) and one `dataweb.usitc.gov` docs link (403).

## Workstreams

In the order they run.

### 1. Trial: can the quick check show 20%?

- **Starts only after the maintainer rules on the mark** (Open decisions). Until then nothing is built.
- **Delivers:** a yes or no at the ruled mark, before anything is built on it. No repo change.
- **How:** in a scratch clone, commit the branch as is, an empty commit on top, and three slowed commits, one each for
  building (`example_hive_plot`), datashader drawing (`datashade_hive_plot_mpl`) and matplotlib drawing
  (`hive_plot_viz`), each slowed by 20% of its own run time. Judge each slowed commit only on the rows that time that
  operation. Never combine slowdowns: ASV repeats `setup` for every sample, and a slowed builder there distorts the
  drawing rows. Use plain ASV commands on the tiny and small timings, with results in a throwaway directory and
  `--interleave-rounds -a rounds=6 -a repeat=5`. Log the machine load before each run.
- **Done when:** in three runs in a row, every row of the slowed operation is marked and no row of the unchanged commit
  is marked; a two-commit run finishes within the run-time ceiling (Open decisions); and the log has every ratio.
- **If it fails:** stop and report the ratios to the maintainer. Do not change the mark or loosen this test.
- **What planning measured** (ringtail, 2026-12-29, three runs, 8 rounds of 10):

  | | Ratios | Marked at 20% | Marked at 15% | Marked at 10% |
  |---|---|---|---|---|
  | Slowed by 20% | 1.154 to 1.226 | 8 of 24 | 24 of 24 | 24 of 24 |
  | Unchanged | 0.967 to 1.022 | 0 of 24 | 0 of 24 | 0 of 24 |

  Fewer rounds are faster and noisier. "Caught" is per row, from resampling those same runs. Times are for two commits:

  | Rounds x repeats | Time | Caught at 15% | Caught at 10% | Highest unchanged ratio in real runs |
  |---|---|---|---|---|
  | 3 x 5 | 3:00 | 86.5% | 98.3% | 1.044 (1 run) |
  | 4 x 10 | 5:16 | 94.1% | 99.8% | 1.111 (1 run, machine slower than usual) |
  | 6 x 5 | 5:56 | 96.6% | 100% | 1.067 (3 runs) |

- **Builds on:** `benchmarks/benchmarks.py`, `asv.conf.json`.
- **Needs:** measurement only
- **Interface change:** no
- **UI:** no
- **After:** none
- **Hard to undo:** no

### 2. `make benchmark-compare`, the new benchmark, and how to use them

- **Delivers:** the command in the spec's User API, history for drawing with datashader without stored curves, and
  instructions in the three documents.
- **Done when:**
  - Each call in the spec's User API works, run from a clone whose submodules cannot be reached and with an empty
    `HOME` (a machine that never ran ASV). `git status --short` is identical before and after, and
    `benchmarks/results/` is untouched.
  - Without `FULL=1`, only 78-edge and 5,000-edge timings run and appear, whatever `BENCH` says, and any timing
    benchmark with no such size is named. With `FULL=1`, every benchmark and size in `benchmarks/benchmarks.py` runs.
  - Adding a throwaway benchmark to `benchmarks/benchmarks.py` puts it in both checks with no other edit.
  - The output is ready to paste into a merge request: a header with the mode, any `BENCH` filter and both commits; a
    Markdown table with both numbers and the ratio, and the word `SLOWER` (or `MORE MEMORY`) on marked rows; one line with
    the number marked; and the timing benchmarks left out.
  - Against `dff7ead`, which has no `persist_curves`, the new benchmark shows as `not available`, unmarked, with the
    older commit's own error in one line under the table. The rest compare. This works for any benchmark.
  - A marked row exits 0. A benchmark that fails on this branch shows as `failed` in the full table, and the command then
    exits non-zero. So does a run where no benchmark has a number for both commits.
  - These stop before any benchmark runs, exit non-zero, and say what is wrong and what to type next: uncommitted
    changes to measured files (checked first), nothing on top of the base, a missing remote (shows `git remote add`),
    a `BENCH` that matches nothing, a `BENCH` that matches only benchmarks the quick check leaves out (says add
    `FULL=1`), a `FULL` that is not empty or `1`, and a missing `.venv` or `asv` (says `make install`). An unknown `BASE`
    or a failed fetch shows git's own message.
  - Through the finished command: each slowed commit from workstream 1 has all its own rows marked, and the quick check
    and `FULL=1` each mark nothing in three runs in a row on an unchanged commit. The quick check stays within its
    ceiling. Both run times are in the log and in the README.
  - The new benchmark's plot holds no `"curves"` entry before or after a render (checked once by hand). ASV's
    `version` for each existing benchmark still equals the one in `benchmarks/results/benchmarks.json`, so history
    is not cut.
  - `CONTRIBUTING.md` says to run the quick check for changes in `src/` and paste the output into the merge request
    description; whoever merges to `master` runs `FULL=1`. It shows a fork how to add the `upstream` remote and use
    `BASE=upstream/master`, and gives run times and the memory `FULL=1` needs.
  - `CLAUDE.md` says the same in one line and lists the command under Common Commands.
  - `runners/performance/README.md` says when to use `benchmark-dev`, `benchmark-compare` and `benchmark-capture`; that CI
    never runs them but contributors do; and that "recovery-only" is about the committed history. The docs point to the
    command's output for the mark instead of repeating the number.
  - `benchmark_compare.py` is about 200 lines and its test file about 150, comments included. Going well over needs a
    reason in the log. If something listed here costs more than it earns, report it rather than build it.
- **Builds on:** `asv.conf.json`; the Makefile's `benchmark-*` targets (`Makefile:10`); `_build_hive_plot` and
  `_rasterize` (`benchmarks/benchmarks.py:52`, `75`), with `persist_curves=False` passed through to
  `example_hive_plot`; the class shape of `TimeRasterize` and `PeakMemRasterize`; `SCALE_SIZES`
  (`benchmarks/benchmarks.py:39`) to decide which sizes are small.
  New: `runners/performance/benchmark_compare.py`, beside `build_results_index.py`, because choosing benchmarks and
  naming the omitted ones does not fit in a Makefile. New: `tests/performance_benchmark_compare_test.py`, marked
  `perf_harness`, for the choosing, the finding of the base commit, and the exit codes, without running benchmarks.
- **Settled details:**
  - `BASE` always means the merge base with `HEAD`, whether it is a remote branch, tag, hash or local branch. It is
    fetched only when it starts with the name of a remote. A base equal to `HEAD` means there is nothing to compare.
  - ASV discovers the benchmarks (`-b just-discover`). The script applies `BENCH` to the same `name('param')` text that
    `benchmark-dev` matches, then passes exact names.
  - The quick check uses 6 rounds of 5. `FULL=1` adds two passes into the same results directory: all other timings,
    alternating commits, 4 rounds of 2; and peak memory once per commit, because it barely varies. Planning ran
    the larger timings three times on unchanged code at 6 rounds of 2 (14:20 each): 0.972 to 1.032. Any 4 of those rounds
    stay within 0.958 to 1.040. Peak memory took 1:04 and stayed within 0.996 to 1.002. Expect `FULL=1` to take about 17
    minutes; if 4 rounds mark anything unchanged, use 6 (about 22 minutes).
  - The mark is one constant in the script, used for time and memory in both modes. The output prints its value.
  - The script builds the table from ASV's saved results, not from `asv compare`, whose words for a benchmark that
    could not run ("failed", `*`) and rows for sizes that were not run would all need rewriting. ASV does not save
    error text, so the older commit's error comes from the run's output.
  - ASV gets a temporary config with absolute paths and a temporary results directory. Build environments stay in the
    ignored `.asv/env`.
  - ASV checks out submodules over SSH, which fails for a contributor without a GitHub key. Turn that off for the run
    with `GIT_CONFIG_COUNT` variables setting `submodule.<name>.update=none`; the package does not use them.
  - Run `asv machine --yes` only when ASV has no entry it can use for this machine. The file existing is not enough, and a
    single entry under another name is fine; adding a second one would break the history's `ringtail` tag.
  - `asv run` exits 2 when any benchmark failed, which is normal for an older base.
  - The `.venv` and `asv` check is one line in the Makefile, not script code.
  - The new benchmark warms up in `setup` with one small build and render. A tiny one would leave the parallel curve
    sampler to compile inside the timed call. It uses the default route, which is what users get.
- **Needs:** code, tests, docs
- **Interface change:** yes (a new developer command; nothing public in the library)
- **UI:** no
- **After:** 1
- **Hard to undo:** no

### 3. Datashader and curve tests that can fail

- **Delivers:** the spec's Datashader tests and Curve tests sections.
- **Done when:**
  - Each of these changes to `src/`, made alone in a scratch clone, fails a pandas test in the file named:
    - `datashader_test.py`: reverse the values in `_edge_chunk_metadata_values`; make the streaming decision always
      false; set the default threshold to 1; stop `datashade_hive_plot_mpl` passing the threshold to edges, and
      separately to nodes; store the curves a render builds, on the last chunk only; change a stored curve array in place.
    - `hiveplot_test.py`: print the other direction's tags on either line of either method's ambiguous-tag error.
  - The route each test took, recorded with the default threshold at 1, 50,000, 1,000,000 and 10**18, differs only for
    tests about the default.
  - `pytest --collect-only -q` before and after, with a table in the log mapping every removed or renamed case to the
    case that covers it. Only cases under the spec's Deleted have no match.
  - Both files' docstrings were read against their tests; none describes something the test does not do, or what the
    code used to do. `make test` passes.
- **Builds on:** `_edge_raster` (`tests/datashader_test.py:1746`), `_reduction_from_name`, `_assert_rasters_match`,
  `_STREAMED_REDUCTION_EXACTNESS`, `_assert_no_curves_persisted`, and `FORCE_STREAMED_THRESHOLD` /
  `FORCE_SINGLE_SHOT_THRESHOLD` (`tests/_performance_regression_workloads.py:58`) in place of a second pair of names.
  New: a fixture that records calls to `_streamed_edge_raster` and `_streamed_node_raster`, because streamed and
  single-shot pictures are identical by design. New: one helper that snapshots every chunk's ids and curves and checks
  them afterwards, replacing the four hand-written copies.
- **Settled details:**
  - `_edge_raster` requires the threshold, so no caller can leave it out. Renders through `HivePlot.plot()` pass it too.
  - Stored curves vs. curves built during the render is one parametrized test: `1094`, `1139`, `1178` and `1364`, all
    13 cases. Single-shot, `var` and `std` stay exact matches; only streamed `sum` and `mean` get a tolerance.
  - The tests that render the same stored curves streamed and single-shot (edges and nodes, plain and NaN values, and
    the `var` / `std` ones) become one parametrized test. The full-plot forwarding and `var` tests (`812`, `837`)
    become another that checks which route edges and nodes each took.
  - "Stores nothing" and "no warning" (`1212`, `1233`) become one test through both `datashade_edges_mpl` and
    `datashade_hive_plot_mpl`. The full-plot image comparison (`1405`) goes.
  - The mixed-chunks test (`1328`) checks every chunk before and after, and says so in its name.
  - Known values: a few edges sharing one chunk, with separate paths and different values, reduced with `ds.sum`. The
    density correction then leaves each pixel holding its own edge's value. Check on both routes.
  - The default-threshold test uses a small plot with stored curves only, since plots without them may later stream.
  - `test_datashade_edges_empty_curves_dataframe_path` stays, with a name and docstring for what it now does.
  - The non-persisting twin tests from workstream 9 (`2369`, `2416`) stay separate; they only gain an explicit route.
  - `hiveplot_test.py`: the fixed values' docstring gives the formula (a quadratic Bezier curve whose control point sits
    halfway between the axes at the mean radius), and one test checks both paths against them. The two ambiguous-tag
    tests become one, parametrized over the method, with different tags in each direction.
- **Needs:** tests
- **Interface change:** no
- **UI:** no
- **After:** none (runs after 2 so only one thing uses the machine)
- **Hard to undo:** no

### 4. Remove `control_angle_axis_ids`

- **Delivers:** the private parameter gone, in its own commit that touches only `src/hiveplotlib/hiveplot.py`.
- **Done when:**
  - `grep -rn control_angle_axis_ids src tests` finds nothing. The control point is always anchored on (from axis,
    to axis). `make test` and `make ty` pass.
  - `customizing_edge_curves.ipynb` and `hive_plots_more_than_three_groups.ipynb` run from copies before and after the
    removal. Every stored curve matches to 1e-6 and the figures are the same. Neither notebook file changes.
  - Both also pass `KERNEL_NAME=hiveplotlib-ws3-fixes pytest -c tests/pytest_examples.ini -k "customizing_edge_curves
    or more_than_three_groups"`. One downloads map data; report a network failure, do not work around it.
- **Builds on:** `_construct_edge_subset_curves` (`src/hiveplotlib/hiveplot.py:1650`), `_curves_from_id_pairs`
  (`1723`), and the one caller that passes the parameter (`1646`). The datashader callers never pass it
  (`src/hiveplotlib/viz/datashader.py:464`, `797`). Nothing new.
- **Needs:** code
- **Interface change:** no
- **UI:** no
- **After:** 3
- **Hard to undo:** no

### 5. Memory tests that survive the coming default changes

- **Delivers:** the spec's Memory tests section and its two deleted timing tests and one deleted picture test.
- **Done when:**
  - Every peak-memory workload is fixed at 100 points and names its route in code. The Dask workload has its own route
    and ignores the threshold; its note says so.
  - In a scratch clone with the default at 50 points and the threshold at 50,000, each memory ratio is within 5% of its
    reading with today's defaults. Both sets of ratios are in the log.
  - Every constant that sets a limit has the spec's lined note: compares, catches, measured (with machine), limit, why.
    No fact in today's comments is lost. Long docstrings in the file, the workload sizes and forced thresholds, and
    the two peak-memory notes in `profiling_utils.py` get the same treatment.
  - Notes say 100 points and the forced route are not necessarily what users get.
  - Nothing claims a test always runs where it can be skipped, including the skip messages
    (`tests/performance_regression_test.py:333`, `444`) and `runners/performance/README.md`.
  - The three tests are gone, with their constants, imports and the workloads only they used, and the README no longer
    says the performance tests guard small-plot speed. No limit's value changes.
  - `make test-performance` passes with the two 10M-edge tests run, not skipped. `make test` passes.
- **Builds on:** the existing workloads and `FORCE_*` thresholds in `tests/_performance_regression_workloads.py`;
  `num_steps_per_edge`, which both stored and render-built curves already follow. New: one constant for 100 points.
- **Settled details:** `build_ids_only_scenario_hive_plot` (`tests/_performance_regression_workloads.py:87`) is also used
  by `datashader_test.py`. It takes an optional `num_steps_per_edge`; only the performance workloads pass 100.
  Otherwise the datashader tests would be locked to 100 and break when the default moves.
- **Needs:** code, tests, docs
- **Interface change:** no
- **UI:** no
- **After:** 2, 3
- **Hard to undo:** no

## Delivery

- **Commits:** one local commit per workstream that changes the repo (2 to 5) on `53-ws3-review-fixes`, never pushed.
  **Pending the maintainer's acceptance:** `CLAUDE.md` says agents do not commit, but the spec needs a separate commit
  for workstream 4 and `make benchmark-compare` compares commits.
- **Pace:** stop after workstream 1 if it fails; otherwise run through.

## Open decisions

- **The mark for a slowdown (the spec's open question; needs a re-sign; blocks workstream 1).** A real 20% slowdown
  measures between about 1.15 and 1.23, so a mark at 20% missed 16 of 24. The promise to flag a deliberate 20% slowdown
  stays; only the mark moves.
  - **10% (recommended).** Catches 20% slowdowns reliably in a 6-minute run. Unchanged code reached 1.067 in those runs,
    so a busy machine can cause a false mark now and then; rerun before believing a lone mark near 10%.
  - **15%.** Almost no false marks, but it misses about 1 slowed row in 30 at 6 minutes. Workstream 1 needs all 24 rows
    marked, so it would need 8 rounds, about 8 minutes.
- **Run-time ceiling for the quick check.** Recommended: 7 minutes for two commits on ringtail, after the first run has
  built its environment. Under 2 minutes is not reachable: 2 rounds took 2:23, and in resampling its unchanged ratios
  went past 2. Most of the time is datashader compiling in each fresh process.
- **Agents commit locally on this branch.** Recommended: yes, one commit per workstream, nothing pushed.

## Amendments

Append-only. Each entry: the date, what triggered it, what changed, which workstreams it touches.

- **2026-12-29, two plan reviews.** The first planning trial slowed all three operations in one commit, which distorted
  the matplotlib rows. A clean trial replaced it. Workstream 1: one slowed commit per operation, waits for the ruling
  on the mark, and has a run-time ceiling. Workstream 2: output format, refusals, one meaning for `BASE`, benchmarks the
  older code cannot run, alternating commits in `FULL=1`, three unchanged runs instead of one, documentation for forks, and
  a line budget. Open decisions: the mark now offers 10% and 15%, and the ceiling is new. Workstreams 3 to 5 unchanged.

## Log

Append-only, written by the hub. One entry per event: plan accepted, preflight result, each workstream's outcome with
the findings raised and what was done about each, each halt and how it resolved.

- **2026-12-29, plan accepted** by the maintainer, with the 10% mark (spec re-signed). The 7-minute ceiling for the quick check,
  one local commit per workstream (never pushed) and running through without pausing were in the summary the maintainer accepted.
  the maintainer's one condition was that building now makes sense against the rest of 0.29. Checked: the 0.29 list puts this
  work first, before the node and edge data spec and the datashader route spec. No conflict in either; both later
  specs promise that ordinary small plots do not get slower, which workstream 2's command checks.
- **2026-12-29, workstream 1 counted as done** by the planning trial (24 of 24 slowed rows marked at 10%, 0 of 24
  unchanged). What it did not run, slowed commits at 6 rounds of 5, is already a gate in workstream 2. Slowed commits
  are in the planning scratch clone; recreate them, one operation each, if it is gone.
- **2026-12-29, shared machine.** Another session is timing on this computer. Agree a quiet window before any benchmark,
  memory test or full test suite.
- **2026-12-29, preflight, light part: clean.** Environment, local kernel, format, lint, types and test collection pass;
  the maintainer's checkout and kernel are untouched. `make test` waits for a quiet window. The spec and plan stay
  uncommitted in the wiki submodule.
- **2026-12-29, workstream 2 spec gate: match.** The user types `make benchmark-compare`, with `BASE`, `BENCH` or
  `FULL=1`, and it "prints both times and the ratio for every benchmark, marking any that are 10% or more worse" (spec,
  User API).
- **2026-12-29, after the merge.** When this work has merged into `53-scale-hiveplotlib-to-larger-networks`, tell the
  project's coordinator straight away: Python 3.11 to 3.15 with the CI cleanup, faster builds with text ids, and the
  node and edge data build all wait on it. The maintainer still reviews and merges.
- **2026-12-29, workstream 2 built and reviewed, benchmark gates still to run.** Baseline before any change: 1,744 tests
  pass, 14 skip, 100% coverage.
  - Over the line budgets (script 270 before rework, tests 236). Two reviewers found no dead code; reaching 200 would
    mean dropping agreed refusals, the older commit's error, the submodule workaround or the left-out list. Accepted.
  - The new timing benchmark warms up with a tiny and a small render, not just a small one: tiny plots use the serial
    curve sampler and larger ones the parallel sampler, so either could compile inside a timed call.
  - Being fixed: import before the uncommitted-changes check, `BENCH` refusing names the report prints, invalid
    `BENCH` patterns, no reason shown for a timeout or killed process, a long `main()`, git missing from the
    `performance_gates` CI image, fork instructions placed too late.
  - To check in the measurement step: whether `repeat=2` lets numba compile inside `time_construct('medium')` (raise it to
    3 or more if so); replace the two readings in the `MARK_RATIO` comment with ones from the finished command.
  - Not doing: extra hints when git's own message is clear, naming the benchmark in error lines, `track_` labels.
- **2026-12-29, workstream 2 rework applied** (script now 286 lines). Its benchmark gates wait for the computer, which
  other sessions are using. Workstream 3 starts meanwhile: it shares no files with workstream 2.
- **2026-12-29, workstream 3 spec gate: match.** Nothing for a library user to type. The spec promises "a pandas test
  fails if edge values land on the wrong edges, if a render that should stream does not, if a small plot with stored
  curves streams by default, or if the full-plot function does not pass the threshold on", and "no case that runs today
  is lost, except those listed under Deleted".
- **2026-12-29, workstream 3 written, reviews running.** Net 208 fewer lines. 147 cases in `datashader_test.py` (139
  before), 399 in `hiveplot_test.py`. All 13 deliberate breaks fail a pandas test, plus two extra. With the default
  threshold at 1, 50,000, 1,000,000 and 10**18, only the default test changes route.

  | Removed or renamed (datashader names drop `test_datashade_`) | Now covered by |
  |---|---|
  | `edges_` / `nodes_mpl_streamed_matches_single_shot`, their `_nan_metadata` and `var_std_ignore` twins, `edges_mpl_std_reduction_ignores_stream_chunk_threshold` | `forced_streaming_matches_single_shot` |
  | `hive_plot_mpl_var_reduction_ignores_...`, `hive_plot_mpl_stream_chunk_threshold_forwards` | the same, and `hive_plot_mpl_forwards_stream_chunk_threshold_and_reductions` |
  | `edges_mpl_forced_single_shot_matches_default` | `small_hive_plot_with_stored_curves_is_single_shot_by_default` |
  | `edges_mpl_fused_streamed_matches_two_stage` and `_nan_metadata`, `..._ids_only_single_shot_...`, `..._var_std_ids_only_...` | `edges_mpl_curves_built_during_render_match_stored_curves` |
  | `..._fused_render_never_persists_curves`, `..._ids_only_render_raises_no_warning` | `curves_built_during_render_are_not_stored_and_raise_no_warning` |
  | `hive_plot_mpl_ids_only_matches_two_stage` | the same; its image comparison is under the spec's Deleted |
  | `..._streamed_render_leaves_persisted_curves_untouched` | `edges_mpl_leaves_stored_curves_unchanged` |
  | `..._mixed_persisted_and_ids_only_chunks_match_two_stage` | `edges_mpl_partly_stored_curves_leave_every_chunk_unchanged` |
  | `_chunk_edge_curves_returns_persisted_and_builds_transiently` | `_chunk_edge_curves_returns_stored_curves_or_builds_equal_ones` |
  | `edges_empty_curves_dataframe_path` | `edges_mpl_all_empty_curve_arrays_renders_empty` |
  | `edges_` / `nodes_density_correction_applies` | `density_correction_applies` |
  | `edges_` / `nodes_mpl_streamed_missing_metadata_column_raises` | `edges_` / `nodes_missing_metadata_column_raises[streamed]` |
  | `_construct_edge_subset_curves_pinned_golden_values` | `edge_curves_match_fixed_bezier_values` |
  | both `..._ambiguous_tag_error_names_both_directions` | `ambiguous_tag_error_lists_each_directions_own_tags` |

  For the curve-resolution work: at 50 points, 5 `to_json` tests in `hiveplot_test.py` fail against stored 100-point output.
- **2026-12-29, order change.** "Drop Python 3.10, support 3.15" (also requires pandas 3) now merges into the 53 branch
  before this work. When told it has merged, at a break between workstreams: commit, rebase onto the 53 branch, rebuild
  `.venv`, rerun `make test`. All benchmark gates of workstream 2, and workstream 5's measurements, run after that.
- **2026-12-29, workstream 3 review findings.** Being fixed: two older docstrings that did not match their tests, the
  forwarding test not telling edge and node reductions apart, the mixed-chunks test not checking its setup, unreadable
  test ids, and small readability notes. The full-plot picture comparison goes back into the forwarding test, since the
  spec allows only one to be dropped. Additions to the table above: 32 more cases in six tests changed only their ids
  (`None` / `0` to `single_shot` / `streamed`), and the two missing-column tests gained ids. The breaks: 7 for datashader
  (reversed values, never streaming, default threshold 1, threshold dropped for edges, dropped for nodes, curves stored
  on the last chunk, curves changed in place) and 4 for tags (two lines in two methods), with two run on both routes.
  - Open note, outside this spec: nothing fails if `datashade_hive_plot_mpl` drops `construct_curves_kwargs` or
    `pixel_spread_edges`, or passes `vmin_nodes` as the edge `vmin`. Offer it to the maintainer at the end.
- **2026-12-29, workstreams 2 and 3 committed locally.** `make test` 1,753 passed, 14 skipped, 100% coverage; the 45
  `perf_harness` tests, format, lint and types pass. Workstream 3 is done. Workstream 2 still has its benchmark gates and
  the `TODO-MEASURE` values open; fold those changes into its commit.
- **2026-12-29, workstream 4 spec gate: match.** Nothing to type: "plots look the same and no public function changes",
  and `control_angle_axis_ids` goes "in its own commit".
- **2026-12-29, workstream 4 built, reviews running.** Both notebooks: 23,276 curves in 397 builds, 140 of them in the
  reversed order the parameter was for, none differ; 12 of 12 figures pixel-identical. `make test`, `make ty` and both
  notebook tests pass.
- **2026-12-29, workstream 5 spec gate: match.** Nothing to type. The limits "mean the same thing after the default curve
  resolution or the streaming threshold changes", "are fixed at 100 points and say in code whether they stream", and
  "every constant that sets a limit gets" a short, lined note. Its measurements wait for the rebase.
- **2026-12-29, workstream 4 done and committed locally.** Both reviews found nothing. The adversary's own sweep of 314
  axis-angle pairs (10,048 curve arrays) was bit-identical, and two deliberate breaks to the anchoring were caught by
  `hiveplot_test.py`. Its follow-up against the spec was skipped: the change is one deletion the spec names, and the code
  critic read it against the spec.
- **2026-12-29, workstream 5 edits written, reviews running.** Net 174 fewer lines. Measurements wait for the rebase;
  scripts are in the scratch folder `ws5`. Found on the way: the streamed vs single-shot picture check had a default
  baseline, so it would have compared streamed with streamed once the default threshold moved. Fixed.
  - Dates and two numbers in the notes came from the log of `scaling-large-networks.md`. Dropped as wrong: "2M edges is
    too slow for per-MR CI" (that job runs them). Corrected: curves take 8 bytes per point, not 4.
- **2026-12-29, workstream 5 edits committed locally** (net 205 fewer lines). Reviews found the code sound; the note
  fixes are in. `make test` passes (1,753). A reviewer confirmed the notes' dates and numbers against the log of
  `scaling-large-networks.md`. Open: the ratio comparison and `make test-performance`.
- **2026-12-29, trial rebase.** All four commits rebase cleanly onto the head of !51 (`051fd4d`), done in a scratch
  clone (`gate`). The measurement gates of workstreams 2 and 5 run there now. They count for the real rebase only if !51
  merges with the same content; otherwise rerun what the difference could affect.
- **2026-12-29, !51 gained `8bb8248`** (reported: a docstring line, metadata text, notebook text; no executed code). After
  the merge, check `git diff 051fd4d <merged>` for `src`, `benchmarks`, `pyproject.toml` before reusing the measurements.
- **2026-12-29, measurement gates passed** (scratch clone on !51's `051fd4d`, ringtail, pandas 3).
  - Slowed commits, one operation each: 8 of 8 slowed rows marked (1.182 to 1.228), no other row marked.
  - Quick check on unchanged code, three in a row: 0 of 8 marked, 0.971 to 1.024, 6:07 to 6:16 (ceiling 7:00).
  - `FULL=1` on unchanged code, three in a row: 0 of 23 marked, 20:36 to 21:08, about 4 GiB over what was in use. One row
    read 0.876, so a lone false mark is possible; the comment above the mark says to rerun.
  - numba does compile inside `time_construct('medium')` when `utils.py` differs between the commits. `repeat=3` makes it
    2 of 12 samples, so the median ignores it.
  - Memory ratios at 100 points / 1,000,000 vs. 50 / 50,000: all within 1.6% (limit 5%). Both 10M-edge tests ran and
    passed. `STREAMED_PEAK_RSS_MAX_FRACTION_LARGE` reads 0.481 against 0.5, about 4% of room; tell the maintainer.
- **2026-12-29, all workstreams done.** Commits: `913eda5` command, `2f61302` tests, `a2a8e16` parameter, `0119f4f`
  memory tests. Final sizes: script 288 lines, its tests 261. Left: rebase after !51 merges, rerun `make test`, run the
  quick check for the merge request description, then close. Pushing and opening a merge request need the maintainer's yes.
- **2026-12-30, the maintainer approved** pushing the branch and opening a merge request into the 53 branch once !51 has merged and
  conflicts are resolved. the maintainer reviews and merges it, and will have questions.
- **2026-12-30, rebased onto `4020350` and pushed as !52** (into the 53 branch, not squashed). 1,753 tests pass; quick check 0 of 8 marked, 6:46.
- **2026-12-30, the maintainer reviewing !52, commit by commit.** the maintainer doesn't want developer commands tested in CI. Removed, uncommitted:
  `tests/performance_benchmark_compare_test.py`, git in `performance_gates`, `perf` in `ty_check`. The command was rerun
  for real afterward. Commit and push nothing until the maintainer says so.
  the maintainer then asked to collect changes and make them at the end. The edits were taken back out of the worktree and saved;
  the list is `mr-52-review-changes.md`, kept beside the review findings file.
- **2026-12-30, !52 merged** into the 53 branch as `65b89f1` after the maintainer's review. Left: harness close, which archives the spec and plan, waiting on the maintainer.
- **2026-12-30, close check.** Format, lint, types and `make test` pass, and every User API call works. One spec item no longer matched: a picture
  comparison listed under Deleted came back during review, with the maintainer's approval. The spec now says so. `CLAUDE.md` does not say to paste the
  `FULL=1` table; `CONTRIBUTING.md` does.
- **2026-12-30, not closed yet.** The spec was re-signed the same day to fix the memory tests at 50 points and 1M edges, and that change has not
  merged. Close and archive the spec and this plan when it has.
- Two test gaps found on the way are GitLab issue #87.
