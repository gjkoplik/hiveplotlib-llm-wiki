# Plan: lower the default curve resolution to 50

Spec: [lower-default-curve-resolution.md](../specs/lower-default-curve-resolution.md), signed 2026-08-31. Code is cited
as of commit `65b89f1`, the tip of `53-scale-hiveplotlib-to-larger-networks` when this was written.

## Approach

Set `_DEFAULT_NUM_STEPS_PER_EDGE` (`src/hiveplotlib/hiveplot.py:98`) to 50 and make every other default use it. Today the
three `HivePlotMatrix` builders, `P2CP.build_edges` and two private helpers each carry their own 100, so changing the
constant alone would leave matrices and P2CPs at 100. Defaults, docstrings, tests, stored JSON and the changelog entry
change together, because the test suite is red in between. The speed comparison follows, once the code is settled.

A `None` default for `P2CP.build_edges` was rejected: the spec leaves types unchanged, and a second bare call would
then keep an earlier call's rate instead of replacing it.

## Evidence behind 50

The maintainer confirmed 50 on 2026-12-30, after the spec's PDF/SVG check was run the same day (matplotlib, 60 nodes and
90 edges, 50 against 100 points). No workstream is needed for it.

- **Default curves:** the same at 400% zoom; faint corners at 1600%.
- **`control_rho_scale=4`:** corners visible at 400% at 50 points, not at 100. The maintainer looked and called it "not an
  issue". The docstrings suggest a higher value for this case.
- **Datashader** at 90, 5,000 and 100,000 edges: 50 is as close to a near-perfect render as 100 is.
- **Largest pixel difference (0-255) from a 1,000-point render:**

  | Figure | 100 points | 50 points | 25 points |
  |---|---|---|---|
  | 10 in, 100 DPI | 3 | 6 | 22 |
  | 10 in, 300 DPI | 6 | 16 | 57 |
  | 20 in, 300 DPI | 8 | 29 | 106 |
  | 40 in, 100 DPI | 7 | 20 | 75 |

How it was made: `example_hive_plot(num_nodes=60, num_edges=90, seed=7, repeat_axes=True, num_steps_per_edge=n)`, drawn
with matplotlib `hive_plot_viz(hp, figsize=(size, size))`. Each pixel number is the largest per-channel difference on the
rendered canvas. The datashader check used `datashade_hive_plot_mpl` at 60/90, 1,000/5,000 and 5,000/100,000 nodes/edges,
same seed; the largest was compared with a 400-point render, the others with 1,000. The maintainer saw side-by-side
figures in the project thread.

## Ground rules for every agent

- Work in a fresh clone with its own `.venv`, on a new branch `53-lower-curve-default` off the current tip of the 53
  branch. Log that commit. If it has moved past `65b89f1`, find sites by name, not by the line numbers here.
- Never touch the maintainer's checkout or any other existing clone. Throwaway commits and trial edits go in a
  scratch clone.
- Commit nothing on the branch, push nothing, post nothing on GitLab. The maintainer reviews the diff first.
- No `make install` and no `uninstall.sh`: they replace the user-wide Jupyter kernel.
- Never run two test suites at once, counting other sessions on this machine. Benchmarks need the machine to
  themselves: the hub asks for a slot first.
- Another change moves the memory tests' fixed points per curve from 100 to 50 and adds a line to `CLAUDE.md`. It may
  merge first; if so, rebase onto it. Do not edit `CLAUDE.md`,
  `tests/_performance_regression_workloads.py`, `tests/performance_regression_test.py`,
  `tests/performance_constants_consistency_test.py` or `runners/performance/README.md`.
- No notebook edits. No notebook states 100 as the default: the only mention, in
  `examples/creating_hive_plots_from_dask.ipynb`, says "at `num_steps=100`" and stays true. Do not re-run notebooks to
  refresh stored figures.
- Style: less code; no history in docstrings or comments; "streamed" / "not streamed"; "string ids". The wiki and
  repository are public: no personal details.

## Checks

Preflight, once: `uv venv --python 3.12 .venv && source .venv/bin/activate && uv pip install -e . --group dev
--group docs --group perf --group ruff --group testing --group ty`, then
`python -m ipykernel install --prefix .venv --name hiveplotlib-curve-default`.

Run with the venv active and `MPLBACKEND=Agg`:

- Tests: `make test` (parallel, warnings are errors, 100% coverage of `src/`)
- Lint and format: `ruff format --check && ruff check` (`make format` also upgrades packages)
- Types: `make ty`
- Build or docs: `make docs-strict`
- Notebooks: `KERNEL_NAME=hiveplotlib-curve-default make test-nb`, once at the end of workstream 1. Some download data;
  report a network failure, do not work around it.
- Structure: none
- Run the app: no UI

## Workstreams

In the order they run.

### 1. The new default, everywhere

- **Delivers:** `HivePlot`, the three `HivePlotMatrix` builders and `P2CP` all sample 50 points per curve by default, and
  the docstrings say how to get more.
- **Done when:**
  - `_DEFAULT_NUM_STEPS_PER_EDGE` is 50 and is the default of all of these. No type changes.
    - `HivePlotMatrix.from_partition`, `from_variable_sweep`, `from_tags` (`src/hiveplotlib/hiveplot_matrix.py:1107`,
      `1501`, `1982`)
    - `P2CP.build_edges` (`src/hiveplotlib/p2cp.py:231`). It still replaces the declared rate on every call.
  - `_construct_edge_subset_curves` and `_curves_from_id_pairs` (`src/hiveplotlib/hiveplot.py:1670`, `1737`) require
    `num_steps`. Every caller in `src/` already passes it.
  - `git grep -nE "num_steps(_per_edge)?: int = [0-9]" src` finds only the three `bezier*` functions in `utils.py` (`75`,
    `96`, `254`), which keep 100. Neither ``Default ``100`` `` for this setting survives (`hiveplot.py:581`, `2846`).
  - The docstrings read as under Settled details.
  - New tests, all in the mirroring test files:
    - `HivePlot`: style a plot with `update_edges(color=..., control_rho_scale=...)`, assign `num_steps_per_edge = 100`,
      call `build_hive_plot(preserve_original_edge_kwargs=True)`, and reapply only `control_rho_scale`. Edge keyword
      arguments and curves equal those of a plot built at 100 with the same update.
    - `HivePlotMatrix`, one test over the three builders: every cell of a bare build carries the library default, and
      after assigning 100 on each cell and calling its `build_hive_plot(preserve_original_edge_kwargs=True)`, edge keyword
      arguments and curves equal those of a matrix built at 100.
  - Every row of the test table below is handled as written, and no other existing test changes.
  - The four regenerated JSON files differ from the old ones only under `curves`, and each curve has 50 points.
  - Figures for the maintainer are handed to the hub, to show with the diff: every figure of
    `examples/customizing_edge_curves.ipynb` at 50 and at 100, rendered from copies of the notebook, plus one Bokeh or
    Plotly plot zoomed in at both. They stay outside the repo.
  - `CHANGELOG.rst` has one new entry, and no unreleased entry says the default is 100.
  - All Checks pass.
- **Builds on:** the existing constant and its test,
  `test_hive_plot_and_base_hive_plot_carry_the_library_num_steps_default` (`tests/hiveplot_test.py:2703`). Import the
  constant from `hiveplotlib.hiveplot` in both modules, as `hiveplot_matrix.py:27` already does for private names.
  Nothing new in `src/`. The datashader functions already default to `None` and take the plot's own rate
  (`src/hiveplotlib/viz/datashader.py:427`), so they need no edit.
- **Settled details, docstrings:** one pass, written with the defaults. Each says the default is 50, and that a higher
  value such as 100 suits publication figures, above all with strongly bent curves (`control_rho_scale` far from 1).
  Beyond that, each says:

  | Docstring | What it adds |
  |---|---|
  | `num_steps_per_edge` attribute (`hiveplot.py:579`) and `HivePlot` parameter (`2845`) | assign it, then call `build_hive_plot(preserve_original_edge_kwargs=True)` (`HivePlot` only; `BaseHivePlot` has no such method). This keeps styling set with `update_edges()`; only curve shape set there (`short_arc`, `control_rho_scale`, `control_angle_shift`) must be applied again. |
  | `from_partition` and `from_variable_sweep` parameters (`hiveplot_matrix.py:1219`, `1615`) | to change an existing matrix, assign it on each cell from `iter_populated_cells()`, then call that cell's `build_hive_plot(preserve_original_edge_kwargs=True)`. Same note about curve shape. |
  | `from_tags` parameter (`2110`) | the same, but all its cells share one hive plot (`hiveplot_matrix.py:2269`), so changing and rebuilding one cell is enough |
  | `P2CP.build_edges` (`p2cp.py:246`) | pass `num_steps` when building. Do not document `reset_edges()` then `build_edges()`: it leaves wrong tags (Follow-ups). |
  | `all_edge_kwargs` of `p2cp_n_axes` (`p2cp.py:525`) | one sentence: `{"num_steps": 100}` here reaches `build_edges` |

  Never point at `construct_curves(num_steps=...)` for a built plot: it skips stored curves. The three docstrings that
  resolve `None` against the attribute (`hiveplot.py:1532`, `1948`, `2372`) stay as they are.
- **Settled details, matrix route:** verified while planning, at a default of 50. For all three builders, with
  `unify_axes` on and off, per-cell assignment and `build_hive_plot(preserve_original_edge_kwargs=True)` reproduces a matrix
  built at 100 exactly, edge keyword arguments included. On a `HivePlot`, the same call keeps `update_edges()` styling and
  loses only curve shape; reapplying the shape reproduces a plot built at 100. No behavior change in `src/`.
  Do not document `HivePlotMatrix.unify_axes()`
  as the rebuild: on a matrix built without unified axes it also changes the axis ranges.
- **Settled details, changelog:** under Changed in 0.29.0, the change only, for example: "The default number of points
  sampled along each edge curve is now 50 (previously 100) for `HivePlot`, the three `HivePlotMatrix` builders, and
  `P2CP.build_edges()`." No advice, no speed figure. Also drop "defaulting to 100 and" from the unreleased
  `BaseHivePlot` entry (`CHANGELOG.rst:104`).
- **Settled details, tests and runners that encode 100:** with the defaults changed in a scratch clone, 14 of 1,762 tests
  failed. The first six rows are those 14.

  | Site | What to do |
  |---|---|
  | `tests/hiveplot_test.py` `test_to_json_example_hp`, `test_to_json_minimal_fixture`, `test_to_json_multi_tag_fixture`, `test_to_json_full_kwargs_fixture` (`5850`-`6330`): compare with `data/*.json` | Regenerate the four files at the new default; they exist to show what `to_json()` gives. For `example_hive_plot.json`, build the plot exactly as the test body does: the snippet in its failure message has the wrong arguments and no colors. Correct that snippet. |
  | `tests/hiveplot_test.py:1769` `TestBaseHivePlot::test_to_json`, `(101, 2)`; no stored file | `(hp.num_steps_per_edge + 1, 2)` |
  | `tests/p2cp_test.py` `test_to_json`, both cases (`646`, `653`, `658`, `686`) | Add `"num_steps": 100` to its `all_edge_kwargs`. The indices then stay, and the `p2cp_n_axes` route is tested. |
  | `tests/p2cp_test.py:414`, expects 100 from a bare call | `_DEFAULT_NUM_STEPS_PER_EDGE` |
  | `tests/hiveplot_test.py:2495`, private helper called without `num_steps` | Pass any value |
  | `tests/numba_mode_selection_test.py` calls to `_curves_from_id_pairs` (`179`, `185`, `195`, `266`, `288`, `324`; five failing cases) | Pass `num_steps=100` |
  | `tests/dask_test.py:550`, **fails silently**: a comment and `num_steps = 100` feed a size check that passes on a wrong number | `num_steps = hive_plot_dask.num_steps_per_edge`, and drop the comment. The check still bites at 50: partitions hold at least 509 curves, against a floor of 4,096 points. |
  | `runners/performance/profile_hiveplot_ds.py:201`, `num_steps = 100` for its thread and point counts | `hive_plot.num_steps_per_edge` |
  | Explicit 100s that do not mean "the default": `tests/hiveplot_test.py:898`, `2328`-`2346`, `2446`, `2841`; `tests/numba_mode_selection_test.py:81`-`143`; `tests/p2cp_test.py:459`; `tests/datashader_test.py:2134`, `2163`; the sampler stand-ins at `tests/dask_test.py:519`, `1152` | Leave |
  | Tests that read `_DEFAULT_NUM_STEPS_PER_EDGE` | Leave; they follow it |

- **Needs:** code, tests, docs
- **Interface change:** yes (a default value; no names or types)
- **UI:** no
- **After:** none
- **Hard to undo:** no

### 2. Speed comparison and merge request text

- **Delivers:** the speed table now required for changes to `src/`, and a merge request description ready to post. No
  repo change.
- **How:** `make benchmark-compare` compares commits and refuses uncommitted changes, so commit workstream 1's diff in a
  scratch clone whose `origin` is the GitLab repository, give that clone a `.venv` with the same groups, and run
  `make benchmark-compare BASE=origin/53-scale-hiveplotlib-to-larger-networks` there. About 6 minutes plus environment
  setup. The base it reports must be the commit the branch started from.
- **Done when:**
  - The run exits 0 and its output is in the description unedited. Rows marked `SLOWER` are rerun with `BENCH`; a mark
    that survives goes to the maintainer.
  - The description says that every benchmark uses the library's default, so the table compares 50 points with 100, not
    the same drawing made faster; and that the committed history on `master` will step at this merge for the same
    reason.
  - The description says the four `data/*.json` files were regenerated.
  - The description is saved outside the repo and its path is in the log. If a later review changes code in `src/`, not
    just docstrings, the table is run again.
  - The description says that this quick check covers only plots up to 5,000 edges, and that peak memory and the gains at
    scale are checked by the `FULL=1` run already required before merging to `master`. The spec closes only after that run.
    For reference, single runs at 2M edges on 2026-12-30:

    | | 100 points | 50 points |
    |---|---|---|
    | Drawing | 8.6 s | 4.5 s |
    | Peak memory, streamed with stored curves | 2.61 GB | 1.65 GB |
- **Builds on:** `runners/performance/benchmark_compare.py`; `benchmarks/benchmarks.py:52`, which sets no points per
  curve.
- **Needs:** measurement, docs
- **Interface change:** no
- **UI:** no
- **After:** 1, and a slot on the machine
- **Hard to undo:** no

## Delivery

- **Commits:** none. Leave changes in the working tree of the new clone for the maintainer's review.
- **Pace:** run through; the only wait is for the benchmark slot.

## Open decisions

- **Sign off the spec's open question (vector output).** The check has run and the maintainer called the result "not an
  issue", but the spec still lists it as open and only the maintainer can close it. Recommended: close it with a dated
  line and keep 50.

## Follow-ups, not this plan

- The hiveplotlib-javascript repository keeps copies of the four JSON files. The 100-point copies still render; refresh
  them there separately.
- `P2CP.reset_edges()` never clears `P2CP.tags`. Two ways to see it. Build one untagged set of loops, reset, and build
  again: the tag is listed twice, and `add_edge_kwargs()` without a tag raises an `AssertionError` about multiple tags.
  Build tags "a" and "b", reset, and build "c": all three stay listed, and `p2cp_legend()` raises a `KeyError` for "a".
- `num_steps` against `num_steps_per_edge` naming: GitLab issue #67.

## Amendments

Append-only. Each entry: the date, what triggered it, what changed, which workstreams it touches.

- **2026-12-30, rewritten before acceptance.** Replaces an earlier draft that was never accepted; git history has it.
- **2026-12-30, plan review.** Workstream 1: docstrings warn that a rebuild drops `update_edges()` changes, and the
  `HivePlot` test covers reapplying them; the `P2CP` reset route is gone from the docstrings and its tag bug is a
  follow-up; `from_tags` says its cells share one hive plot; the `p2cp_n_axes` sentence is decided; comparison figures go
  to the maintainer with the diff. Workstream 2: memory and gains at scale wait for `FULL=1`. Also: how the evidence was
  made, and leaving `CLAUDE.md` alone.
- **2026-12-30, maintainer's question about styling.** Styling set with `update_edges()` already survives
  `build_hive_plot(preserve_original_edge_kwargs=True)`; only curve shape is lost. Workstream 1: the docstrings, matrix
  route and both rebuild tests now use that call. This replaces the previous entry's warning that a rebuild drops all
  `update_edges()` changes.

## Log

Append-only, written by the hub. One entry per event: plan accepted, preflight result, each workstream's outcome with
the findings raised and what was done about each, each halt and how it resolved.

- **2026-12-30. Plan accepted** by the maintainer. This also settles the open decision above: the spec was re-signed the same day with its vector-output question answered. Delivery as written: changes left uncommitted for review.
- **2026-12-30. Build started** on the maintainer's go-ahead, after checking the open merge requests for overlap. Clone `hiveplotlib-lower-curve-default`, branch `53-lower-curve-default`, from `65b89f1`.
- **2026-12-30. Delivery changed** by the maintainer: commit to `53-lower-curve-default`, push, and open the merge request into the 53 branch once the checks pass. The maintainer reviews there; the figures go in the project thread. This replaces "commit nothing, push nothing" in the ground rules, for the hub only. Agents still do not commit or push.
- **2026-12-30. Preflight clean** at `65b89f1`: `make test` (1,762 passed, 100% coverage), lint, types, `make docs-strict` and `make test-nb` (54 passed). `make test` does not fail on lower coverage by itself, so read the TOTAL line.
- **2026-12-30. Spec gate, workstream 1: match.** A user types nothing new ("this exact code gets faster and lighter, with no visible change") and sets `num_steps_per_edge=100` for the old resolution, as the spec's Call shape says.
- **2026-12-30. Workstream 1, source and docs written** (tests in progress). One addition to the docstring table, agreed by the hub: the `update_edges()` note now names `preserve_original_edge_kwargs=True`. Figures made: all 6 of `customizing_edge_curves.ipynb` at 50 and 100 (largest pixel difference 10/255 at 100 DPI), and one Plotly plot, full and zoomed; no corners visible.
- **2026-12-30. Workstream 1 built and reviewed.** `make test`: 1,766 passed, 100% coverage. The new tests were shown to fail on planted mistakes. Three reviews:
  - Blind review, must-fix: an existing `P2CP` has no documented way to change its rate, and calling `build_edges()` again stacks a second set of loops. Resolved in the docstring: it now warns about this and says to build a new `P2CP`. The code fix stays with GitLab #88, which the maintainer chose to handle later.
  - Interface review, must-fix: the changelog entry left out `BaseHivePlot`. Fixed.
  - Notes taken: the rebuild rule moves to the `build_hive_plot()` docstring and the others point to it; the matrix recipe becomes a loop that can be pasted; a long failure message and an unneeded test argument go.
  - Note left open: the memory example in `creating_hive_plots_from_dask.ipynb` is worked at `num_steps=100`, still true but no longer the default.
- **2026-12-30. Workstream 1 passed.** On the final version: 1,766 tests, 100% coverage, lint, types, `make docs-strict`, 54 notebooks. Committed as `4f4b53e`.
- **2026-12-30. Workstream 2 passed.** `make benchmark-compare` marked 0 of 8. Merge request !59 is open into the 53 branch with the table. Still to do before the spec closes: the `FULL=1` run before merging to `master`.
- **2026-12-30. Second check against the spec, same reviewer: sound, no must-fix.** The three matrix recipes were run as written and work. One note for the maintainer at close: the spec's fourth failure mode says an unclean pass-through gets fixed, and an existing `P2CP` still has to be built again; that is deferred to #88 and could get a dated line in the spec.
- **2026-12-30. CI on !59: all 9 automatic jobs passed.** `pre_merge_checks` not started; the maintainer clicks it before merging.
- **2026-12-30. !59 updated** onto `4d628ef` (after !54) without conflicts, now `5cda2c3`. 1,825 tests pass, 100% coverage.
- **2026-12-31. !59 updated** onto `4ec9f93` (after !58) without conflicts, now `8e978e6`, same diff. 1,825 tests pass, 100% coverage. The memory test files named in the ground rules are now `tests/_memory_limits_workloads.py` and `tests/memory_limits_test.py`, run by `make test-memory`.
- **2026-12-31. !59 updated** onto `89aa10e` (after !60), now `356d4f5`. One small conflict in `CHANGELOG.rst`, both entries kept. 1,827 tests pass, 100% coverage.
- **2026-12-31. Problem found and fixed in !59.** All notebooks were run at 100 and at 50. Only one figure group got visibly worse: `hive_plots_for_large_networks` bins curve points by hand, so its edges turned dotted at 50. That section now sets 100. The saved figures are not rebuilt in !59; a separate merge request follows, if the maintainer agrees.
- **2026-12-31. Maintainer review of !59.** (1) The profiling runner goes back to a fixed 100 points, now passed to the plot it builds as well; this reverses the plan's test-table row for `profile_hiveplot_ds.py`. (2) The notebook's binning section says that `np.histogram2d` bins points, not lines. Two older runner problems are filed as #97.
- **2027-01-01. Maintainer review of !59:** publication advice removed from all seven docstrings; recorded for the notebook in #56. Spec re-signed for it.
- **2027-01-01. !59 merged** into the 53 branch, approved by the maintainer after review: merge commit `cf4f911`, squash `c397162`. All 47 pre-merge jobs passed.
- **2027-01-01. Saved figures rebuilt in !64**, a follow-up the maintainer asked for. Still to do before the spec closes: the `FULL=1` benchmark run before merging to `master`.
- **2027-01-01. !64 merged** (`2f57d64`), after the maintainer checked every figure. D3 was compared at 100 and 50 points too, and looked the same. Only the `FULL=1` benchmark run before `master` is left.
