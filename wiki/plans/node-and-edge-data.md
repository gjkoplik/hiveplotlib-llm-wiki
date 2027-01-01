# Plan: how a hive plot holds your node and edge data

Spec: [node-and-edge-data.md](../specs/node-and-edge-data.md), signed 2026-12-31, last re-signed
2027-01-01. Code is cited as of commit `89aa10e` (the spec cites `9e5d923`; every line here was checked again). Paths
are under `src/hiveplotlib/` unless they start with a folder of the repo.

## Approach

First give each `HivePlot` its own `NodeCollection` and `Edges` objects that share the user's columns, which pandas 3
makes safe. Then make edges and nodes safe to change after a build: the `HivePlot` keeps the tables it was built from,
`hp.plot()` warns, and `build_hive_plot()` always uses the current data. Only then replace the group and axis tables
with row numbers and distances, so the earlier tests guard the big change. Dask follows, because it needs its own
reading rules. The last step measures everything together.

The row-number storage is the riskiest part, but it comes fourth on purpose: without the regrouping step, rebuilding
would draw stale nodes in between. A throwaway trial already showed that the storage works.

Rejected: keeping one table per group and dropping only the axis copies. It still copies every column once, and
`partition` and `node_assignments` would still hold them.

## Ground rules for every agent

- Read the spec and the repo's `CLAUDE.md` first. The *hub* is the session that runs this plan and hands out work.
- Work only in this worktree (branch `53-node-edge-data`) and in a scratch directory outside the repo.
  `~/repos/hiveplotlib` is the maintainer's checkout: read only. Push nothing and post nothing on GitLab. The wiki repo
  is public: no personal details, thread ids or message links here.
- The computer is shared. The full test suite, memory tests, benchmarks, notebooks and anything above 1 million nodes
  need a slot from the hub **each time**. Never run two at once. Between slots, run single test files with `-n 2`.
- Do not run `make install` or `uninstall.sh`: they replace the user-wide Jupyter kernel.
- The spec and this plan are enough to build from. `~/repos/issue-53-node-edge-trial/` holds a throwaway trial and its
  measuring scripts, as evidence only. Do not copy its code: it catches bare `Exception`, checks for pandas in many
  places, and enters a context manager by hand.
- Simple code for one maintainer. Library differences live in `frames.py`, not in `hiveplot.py` or the backends. No
  handling of corner cases nobody has hit, beyond those named here.
- Never convert a user's table to pandas. Tests for other libraries run the same thing on pandas and compare, instead of
  hard-coding expected values. One case per test. No tests for developer commands.
- Words: `HivePlot` for the object and "figure" for the picture, never "the plot". "String ids", not "text ids".
  "Streamed" and "not streamed". "In-memory" means not Dask. Existing names keep their old words.
- A changelog entry states the change and stops: no advice, nothing a reader could infer. Each workstream adds its own
  entries, docstrings and tests, so its commit reads on its own.
- A small `HivePlot` may get a few milliseconds slower if that buys a lot at scale. Slowing it by accident is not fine.
- Stage files by name. Do not commit the `wiki` or `agent-harness` pointers.

## Checks

Run with the venv active and `MPLBACKEND=Agg`:

- Tests: `make test` (parallel, warnings are errors, 100% coverage of `src/`)
- Lint and format: `ruff format --check && ruff check` (`make format` also upgrades packages)
- Types: `make ty`
- Notebooks: `KERNEL_NAME=hiveplotlib-node-edge make test-nb`
- Memory: `make test-memory` (`FULL=1` adds 10M edges)
- Speed: `make benchmark-compare BASE=<start commit>` (compares committed work only)
- Docs: `make docs` (it runs `cleandocs` first)
- GPU: `PYTHONPATH=$PWD/src make test-gpu`, since that venv may point at another checkout
- Structure: none
- Run the app: no UI

### Preflight, once

**Blocked until** the merge that rebuilds all saved figures is in the 53 branch. (!59, 50 points per curve, merged as
`cf4f911`.) Take no baselines before it. The hub sends its commit, called the *start commit* below.

1. Fast-forward this branch to the start commit. Check the lines cited here again: !59 touches
   `_curves_from_id_pairs`, `hiveplot_matrix.py` and `p2cp.py`.
2. `uv venv --python 3.12 .venv && source .venv/bin/activate && uv pip install -e . --group dev --group docs
   --group perf --group ruff --group testing --group ty`, then
   `python -m ipykernel install --prefix .venv --name hiveplotlib-node-edge`.
3. `git archive` the start commit into the scratch directory. That is the *old version* for every comparison below; pick
   the version with `PYTHONPATH`, in the same venv.
4. In a slot each: `make test`; all notebooks on the old version; and the old version's readings from the table below.
   Put the readings in the Log.

Measurements, taken the same way on both versions. The scripts are in the trial folder; write them again if it is gone.

| Script | Measures |
|---|---|
| `nbrun.py` | runs every notebook in `examples/` on a chosen version and saves the results outside the repo |
| `cmp.py` | compares two such runs: PNG images pixel by pixel, text and HTML after removing memory addresses and random ids |
| `small.py` | median build and draw time over 25 runs: 100 nodes, 78 and 5,000 edges, repeat axes, nodes colored by a column, matplotlib |
| `big.py` | memory held and peak, build and draw time: 10 million nodes, 10 extra columns, repeat axes, `persist_curves=False`, datashader; pandas, polars, Dask |
| `draw.py`, `pq.py` | datashader draw time of the nodes, plain and `ds.mean` of one column: in memory, and Dask reading Parquet |

### If the 53 branch moves during the build

Merge it in between workstreams, never inside one, then run `make test`. Two pieces of work touch the same code and may
merge first:

- **#95, warn when no edge matches any node.** It adds `_warn_if_no_edges_match_nodes`, called at the end of
  `connect_adjacent_axes`, with a fixed `stacklevel`. An extra internal call layer here would break it.
  Its check has to read all node ids from `hp.nodes`, not from the axes, because a `HivePlot` can leave groups out.
- **!62, pyarrow and cuDF matrices.** It takes `_partition_values` out of `_partition_node_frame` and uses it in
  `hiveplot_matrix.py`. Keep `_partition_values` and reuse it for group names; workstream 4 replaces the rest. It relies
  on collapsed group names being strings outside pandas. This build leaves that as it is (#96).

## Workstreams

In the order they run.

### 1. Each `HivePlot` is its own, sharing your columns

- **Delivers:** restyling, adding a column or changing a value on one `HivePlot` no longer reaches another `HivePlot`,
  the `NodeCollection` or `Edges` passed in, or the user's table, and the other way round.
- **How:**
  - One function in `frames.py` returns a separate table object that shares its columns: a shallow copy for pandas and
    cuDF, Dask's own `copy()`, and narwhals `clone()` for the rest. (Checked: cuDF 26.12 also copies on change.)
  - Use it in `NodeCollection.__init__` (`node.py:174`), its `data` setter, and `Edges._validate_edge_data`. The setter
    matters: otherwise a column added after `hp.nodes.data = table` lands in the user's `table`.
  - `NodeCollection.copy()`, `Edges.copy()` and `__deepcopy__` on both share columns and copy styles. This keeps the
    cells of a copied matrix sharing among themselves. `NodeCollection.copy()` stops checking ids again.
  - `BaseHivePlot.add_nodes` keeps `nodes.copy()` instead of `nodes` (`hiveplot.py:783`). `Edges.__init__` copies each
    tag's style dictionary, not only the outer one (`edges.py:150`). `update_edge_viz_kwargs(reset_kwargs=True)` gives
    each tag its own dictionary (`edges.py:463`).
  - Shallow copies instead of full ones in `with_appended_column` (`frames.py:177`) and `_attach_node_metrics`
    (`graph_features/__init__.py:565`).
  - `HivePlotMatrix` groups cells by `id()` (`hiveplot_matrix.py:645`), which breaks once each cell has its own objects.
    Group them by equal values instead: same node ids in the same order, and equal edge tables per tag, with missing
    values equal. This also stays right after one cell's data is edited. Add the metric columns to each cell's own table
    by row position, because cells can have different collapsed-axis columns, instead of giving every cell the first
    cell's nodes (`hiveplot_matrix.py:670`).
  - The cells share the new metric columns too. For pandas, assign the first cell's column as a `Series`: assigning an
    array makes a copy per cell (checked). Give the `Series` the cell's own index first (`set_axis`, which still
    shares), or cells with equal rows but other index labels get the wrong values. For other libraries, pass the first
    cell's column on instead of making a new one from values.
  - Before writing to any cell, check every cell in the group for a column with a metric's name, for nodes and edges,
    and raise today's error.
  - The invalid-column error of `set_partition` names `hp.nodes`.
  - `examples/hpm_from_variable_sweep.ipynb`, "Drilling Down": use `hpm_partition[0, 0]` and say why, per the spec.
    Change only those cells and the output of the changed code cell.
- **Done when:**
  - Tests cover restyling nodes, restyling edges, adding a column and changing one value, in both directions, for two
    `HivePlot`s, the originals and the user's table, on pandas, polars and Dask where the action exists. The same for
    matrix cells, `hp.copy()`, and a matrix's `copy()`.
  - `np.shares_memory` tests on pandas: user table, `NodeCollection`, `Edges`, `HivePlot`, every matrix cell, and cells
    of a copied matrix. After graph metrics, every old column is still shared, and only that `HivePlot` has new ones.
  - In a matrix, one node metric and one edge metric share memory across cells, also for cells with different index
    labels. A metric name that already exists on a cell other than the first raises, and no cell has changed.
  - After `reset_kwargs=True` on several tags, styling one tag leaves the others alone.
  - Metrics are computed once for matrix cells that share data (also on pyarrow with a `NaN` in an edge column, where
    `Table.equals` says no), and again for a cell whose edge weights were edited.
  - The spec's first example (two `HivePlot`s styled separately) runs as a test.
  - The notebook's hover shows `value2_tier`. Checks pass.
- **Builds on:** `with_appended_column`, `as_frame` and `is_lazy_frame` in `frames.py`; `LazyEdgeSubset.__deepcopy__`
  (`frames.py:448`) as the pattern for sharing in a deep copy. New: the sharing function and one "same values" helper in
  `frames.py`, because nothing there does either.
- **Tests that must change:** `is` checks in `tests/dask_test.py` (281, 317) and `tests/hiveplot_matrix_test.py` (2262,
  4279) become "shares the data".
- **Also run:** `make test-gpu` in a slot, since cuDF tables are now shared.
- **Needs:** code, tests, docs
- **Interface change:** yes
- **UI:** no
- **After:** preflight
- **Hard to undo:** no

### 2. Edges can change after a build

- **Delivers:** `hp.edges.data = ...` works. New or changed columns show in the next figure. If edges were added,
  removed or reordered, `hp.plot()` warns and shows the old ones until `hp.build_hive_plot()`.
- **How:**
  - `Edges.data` setter: a single table goes under the one existing tag, a dictionary needs the same tags. Other tags
    raise an error that names `add_edges`. Check the tags before `_validate_edge_data`, which adds styles for every tag
    it sees. The ids are not compared here.
  - With several tags, `hp.edges.data` is the internal dictionary, so writing one entry skips the setter. Today a new
    tag then raises `KeyError` when drawn, and a later column edit reaches the user's table (checked). Make it a small
    `dict` subclass whose item assignment, `update` and `|=` go through `_validate_edge_data`, which also separates the
    table and adds the style entry. (`dict` runs the last two without item assignment.) Its deep copy must not drag the
    old `Edges` along.
  - Keep the table with the row numbers that point into it. `__store_edge_ids` (`hiveplot.py:1173`) is the one place
    that stores row numbers, for the constructor, `connect_adjacent_axes()` and `connect_axes()` alike, so keep the
    table there for each pair of axes and tag. A single table per tag saved in `connect_adjacent_axes()` is not enough:
    after `add_edges`, `connect_axes()` on one pair stores row numbers past the end of the older table (checked: up to
    399 of 200 rows), and that draws correctly today. Pairs of one tag use the same saved object while the ids match.
  - `LazyEdgeSubset` already keeps its table this way (`frames.py:409`). It must be a separate object, because Dask
    columns can be assigned in place.
  - The saved tables live on the `HivePlot`, not on `Edges`, because graph metrics replace `hp.edges`. `reset_edges`
    drops them wherever it drops `relevant_edges`. A plain table in a dictionary would be duplicated by `hp.copy()`, so
    keep each in a small holder in `frames.py` whose deep copy shares it. Workstreams 3 and 4 reuse the holder.
  - For the warning only, `connect_adjacent_axes()` also records each tag's table (the same objects). `reset_edges`
    leaves this record alone, so resetting edges never warns.
  - Unchanged: `connect_axes(edges=...)` with an array or another `Edges` under an existing tag stores row numbers of
    that input, which do not match `hp.edges.data`. Column styles are wrong there today too.
  - One method on `BaseHivePlot` returns the table to draw a stored subset from: the live one if its from and to ids are
    the same rows in the same order, otherwise the saved one, also when the tag is gone. Work this out once per tag and
    saved table in each draw, not once per pair of axes.
  - Every place that reads edge columns for drawing uses it: edge drawing in all five backends (both `_data[tag]` and
    column names, in `viz/matplotlib.py:461`, `viz/bokeh.py:604`, `viz/holoviews.py:643`, `viz/plotly.py:659`,
    `viz/datashader.py:507` and `718`), the Dask route in `viz/datashader.py`, and `HivePlot.to_json`
    (`hiveplot.py:5528`).
  - Comparing ids, in memory: missing ids are equal, and pandas index labels and `int32` against `int64` do not matter.
    First ask the library's own column equality (pandas `.array.equals`, polars `equals`; 0.01 ms for 5,000 strings, 7
    ms for 10 million whole numbers). Only if that says no and the lengths match, compare element by element. Types that
    cannot be compared count as changed. Never use `to_numpy()` on strings: 90 ms against 1 ms at 1 million (checked).
  - Number columns that are the same piece of memory need no comparison: same start address, length and step.
    `np.shares_memory` alone is wrong, since a reversed table (`df.iloc[::-1]`) also shares memory (checked).
  - `__store_edge_ids` runs for every tag and direction, so compare once per tag in each build, not on every call.
  - Comparing ids, Dask: `dask.base.tokenize(ddf[[from, to]].optimize())`, stored at the build. This is public, takes 1
    to 2 ms and reads no data. Checked in memory and on Parquet: the same after adding (also in place), changing or
    dropping other columns; different after filter, sort, concat, changed ids, rename, `map_partitions`, `repartition`
    and `.persist()`. The last four can warn although nothing moved, which the spec accepts. The private `_name` gives
    the same answers and is not needed.
  - `hp.plot()` and `HivePlotMatrix.plot()` share one small helper that asks each `HivePlot` whether its data changed.
    Each warns once per call, naming `hp.build_hive_plot()`. In `hp.plot()`, this and the existing "intermediate
    changes" warning never both fire. Edges added under a new tag count as added.
  - A style naming a column that only the live table has, while the saved one is drawn, raises an error that names
    `hp.build_hive_plot()`. Otherwise the name is passed on as if it were a color or a width. Workstream 3 uses the same
    check for nodes.
  - The note in the `Edges` class docstring, as the spec words it.
- **Done when:**
  - Per library (pandas, polars, Dask with datashader): a changed column and a new one show in the next figure with no
    warning; added, removed, reordered and id-edited edges warn once and the figure equals the one before; after a
    rebuild it equals a fresh `HivePlot` and nothing warns.
  - Removing edges while a column sets the line width, and with hover on, works on matplotlib and bokeh. Both raise
    `IndexError` today (checked).
  - Replacing, adding or deleting one entry of the `hp.edges.data` dictionary with several tags is noticed. After a
    rebuild a new tag draws, and later edits never reach the table that was assigned.
  - Resetting some or all edges never warns, and those edges stay gone.
  - `to_json()` gives the old edges and their old column values until the rebuild.
  - Added edges with `connect_adjacent_axes()` alone are drawn. So are added edges with `connect_axes()` for one pair of
    axes, with a column style.
  - A reversed table is noticed. Missing ids in the same places, a reset index and another whole-number type are not.
  - In a slot, `small.py` with whole-number and string ids: building and drawing within 10% of the old version, or the
    Log says why.
  - A test pins every Dask case listed above, so a Dask release that changes them fails it.
  - A matrix with changed edges in two cells warns once.
  - Edge metrics on a multigraph with repeated rows are still right after setting `hp.edges.data` (!60 matches by row
    position).
  - The spec's polars example runs as a test, with the new `width` column drawn as `linewidth`.
  - `hp.copy()` shares the saved tables. Checks pass.
- **Builds on:** `relevant_edges` and `__store_edge_ids`; `LazyEdgeSubset`; `column_values_at_positions` and
  `rows_at_positions_to_pandas` (`frames.py:325`, `349`), which only get another table; the "same values" helper from
  workstream 1; the `warn_on_plot` check in `HivePlot.plot` (`hiveplot.py:5402`). New: the holder, and the method that
  picks a table, since nothing keeps the table of an earlier build today.
- **Needs:** code, tests, docs
- **Interface change:** yes
- **UI:** no
- **After:** 1
- **Hard to undo:** no

### 3. Rebuilding uses your current nodes, and nodes can be added

- **Delivers:** `hp.nodes.add_nodes(...)` then `hp.build_hive_plot()` places the new nodes, in every library. Until the
  rebuild, `hp.plot()` warns and shows the old nodes.
- **How:**
  - `build_hive_plot()` (`hiveplot.py:5074`) groups `hp.nodes.data` again before `build_axes`, keeping the order of the
    axes and their settings. Not in `build_axes`, which the constructor calls twice (3087, 3157). `set_partition` has
    just grouped, so its own rebuild must not group twice. Check everything before changing anything, so an error leaves
    the `HivePlot` as it was.
  - Where nodes are grouped, keep the table they came from: a new separate object for each build that shares its
    columns. A `node_df` passed by hand is kept the same way. So sorting, dropping or editing in place never reaches
    what was placed.
  - Node styles come from the kept table: the backends take the list of column names from the live one today, and
    `to_json` the values too (`hiveplot.py:5571`). So changed values wait for a rebuild. Hover columns also come from
    the kept table.
  - A style naming a column that the kept table lacks and the live one has, such as a metric computed after the build,
    works right away on every backend and in `to_json()`. That includes the column a datashader reduction names. If the
    node ids are the same in the same order, read it from the live table: by id for now (`column_values_for_keys`,
    `frames.py:376`), by row number from workstream 4. If they differ, raise an error that names `hp.build_hive_plot()`.
  - One method gives an axis's values for a style column, and every backend calls it. Bokeh and holoviews draw from a
    whole table per axis, so add the styled column to that table. This must stay easy: a rough trial on pandas took
    about 8 lines plus one call each in matplotlib and plotly. Bokeh and holoviews were not tried. **If a backend needs
    real machinery, stop and tell the hub.**
  - An axis filled by hand with `node_df` uses only that table, since its rows need not be rows of `hp.nodes`. A style
    column it lacks raises an error that names `place_nodes_on_axis(node_df=...)`.
  - A collapsed axis: work out the `_collapsed_axis` column again from the true groups and the groups that have their
    own axis. Otherwise edited groups and metrics that were binned again are ignored. A missing group stays missing.
    Outside pandas, names stay strings, as today (#96). Collapsed axes on Dask nodes raise a `TypeError` today and stay
    unsupported.
  - Remember the groups left out on purpose: those without an axis after `set_partition()` or the constructor, when
    `axes_order` has no `None`, or after `set_axes_order(..., require_using_all_partition_names=False)`. A collapsed
    axis never takes them in, but does take in new groups. Today `set_axes_order(["A", None])` leaves them out the first
    time and takes them in the second time (checked). Now they stay out until named in `axes_order` or until the next
    `set_partition()`, and `set_axes_order` does not demand them.
  - Count nodes without an axis for each group, and those with no group. After a rebuild, warn when any of these counts
    grew since the last build or `set_partition()`, even if another one shrank. Groups that did not grow stay quiet,
    also in every matrix cell. Dask gets the counts from the groups it reads anyway.
  - A group with an axis but no nodes left raises `InvalidPartitionVariableError`.
  - Both messages are short and say what to change, not a full call to paste: with current values filled in, that call
    keeps the problem, and default groups (`Interval`) cannot be pasted. They name the original partition variable,
    never the `_collapsed_axis` one, and say that `hp.set_partition()` resets axis settings.
    - Warning: call it again with the named groups added to `axes_order`, which can be left out if the user never set
      it. If `sorting_variables` is a dictionary, add them there too. For nodes with no group, say to fill in their
      group in `hp.nodes.data` and rebuild, since no call can place them.
    - Error: call it again without the empty group in `axes_order`, which again can be left out if never set.
  - `update_partition_data` becomes `build_hive_plot(build_axes_from_scratch=True)`. Today it raises on polars with
    collapsed whole-number groups. Its docstring says that `build_hive_plot()` also picks up changed nodes, and keeps
    axis settings.
  - `NodeCollection.add_nodes(data, check_uniqueness=None)`: build the new table on the side and assign it last. Column
    order in `data` may differ. A value fits if converting it to the existing type changes nothing: polars silently
    turns 5.5 into 5, and pandas silently turns a whole-number column into a decimal one. Dask compares types only, and
    accepts a type that always converts without loss, such as whole numbers into a decimal column. The error names the
    column, both types and `.astype(...)`. A missing `_collapsed_axis` column is filled with missing values, and the
    rebuild works it out; that ending is already reserved (`node.py:380`).
  - Passing a `NodeCollection` to `NodeCollection.add_nodes` raises a `TypeError` that names `.data` or
    `hp.add_nodes(...)`. Passing a table to `hp.add_nodes` raises one that names `hp.nodes.add_nodes(table)`.
  - `BaseHivePlot.add_nodes` calls it: new rows last, styles kept, same columns required. Its `check_uniqueness`
    defaults to `None`, the collection's own setting.
  - The warning from workstream 2 covers nodes: compare the ids in order with the table of the last build, in memory by
    the same rule, and for Dask with the token of the id column. New or changed columns do not warn.
  - Docstrings: the metric-refresh example on both `add_nodes` and `add_edges`, with the spec's two notes, and to pass
    the same explicit `labels` when binning again, because default labels are ranges that change with the data; on
    `add_nodes`, that index labels are kept and may repeat; the note on adding data in the `HivePlot` class docstring.
- **Done when:**
  - Tests on pandas (default and given axis order), polars and Dask: added, removed, reordered and edited nodes, and new
    columns, match a `HivePlot` built fresh from the same data. Axis range and name are kept.
  - A test runs reorder, collapse, rotate, change partition and rebuild in turn. After each step it compares every whole
    table in `hp.partition` and `hp.node_assignments` with the groups worked out directly from `hp.nodes.data`, and
    `to_json()` with a fresh `HivePlot`, on pandas and polars.
  - The same steps give identical groups and `to_json()` on the old version, in a scratch script. Result in the Log.
  - After sorting, dropping rows, or editing one value in place, each on its own: `node_placements`, a column style,
    hover, the figure and `to_json()` stay the same until the rebuild. The same for a table passed as `node_df`.
  - Workstream 4 must pass the group-table test and the edited-table tests unedited, so write them to accept
    `node_placements` in pandas or in the user's library.
  - Each `add_nodes` error has a test that also checks the nodes are unchanged. Collapsed axes with whole-number groups
    are covered on pandas and polars. After adding nodes with repeated index labels, regrouping and drawing are right.
  - Added, removed, swapped (one out, one in) and reordered nodes warn once on `hp.plot()`, and in a matrix once. New
    columns do not warn. A Dask test covers the id token.
  - Leaving a group out on purpose does not warn, in a `HivePlot` or a matrix. A new group, more nodes in a left-out
    group, or more nodes without a group does, also while another left-out group shrinks.
  - After doing what each message says, the nodes are placed and nothing warns: for a new, a grown and an emptied group
    and for nodes without one, with text groups and default `Interval` groups, and on polars with collapsed whole-number
    groups.
  - A group left out on purpose stays off a collapsed axis after one and two `set_axes_order` calls and after a rebuild,
    while a new group joins it. Naming the left-out group gives it an axis.
  - On each backend (datashader by its reduction) and in `to_json()`, on pandas and polars: styling by a metric computed
    after the build equals the result after a rebuild, with no warning. With changed ids it raises. Changed values, and
    new columns in hover text, appear only after a rebuild.
  - A style naming a column that `node_df` lacks raises the error above.
  - The metric-refresh docstring example and the spec's `add_nodes` example run as tests. Checks pass.
- **Builds on:** `Edges.add_edges` (`edges.py`) as the model; `check_unique_ids`; `_partition_node_frame`
  (`hiveplot.py:474`); the collapse code in `set_axes_order`, moved into a method that both callers use; the holder, id
  comparison and warning helper from workstream 2. New: `NodeCollection.add_nodes`, a private regrouping method, and the
  counts and names of groups left out.
- **Needs:** code, tests, docs
- **Interface change:** yes
- **UI:** no
- **After:** 2
- **Hard to undo:** no

### 4. Row numbers instead of node tables

- **Delivers:** a `HivePlot` keeps a row number per node and a distance per node per axis, whatever the number of
  columns. `node_placements`, `partition` and `node_assignments` are made when read, in the user's library.
- **How:**
  - A small class in `frames.py`, next to `LazyEdgeSubset`: the kept table (in the holder from workstream 2) plus row
    numbers, or "all rows" for a table passed as `node_df`. It gives one column as an array, all rows as pandas for
    hover, and its table in the user's library. What it returns is always a separate object, or editing it would change
    the kept table in the "all rows" case. A second small class with the same methods holds Dask rows with their ids.
  - Group with pandas `groupby(...).indices` (checked: same groups, order and names as today for mixed, categorical,
    interval, date, tuple and missing values), and one filter per group for other libraries. Row numbers use
    `_edge_membership_index_dtype` (`hiveplot.py`), and an axis and its repeat share them.
  - `Axis` keeps those rows, the distances, and the angle they were placed at. Positions are worked out from these with
    `polar2cartesian`, as today.
  - `node_placements` keeps today's columns, column order and pandas index. A node column named `x`, `y` or `rho` is
    still replaced by the position.
  - `partition`, `node_assignments`, its entries, and `node_placements` raise the spec's errors on assignment: on a
    `HivePlot` the advice is `hp.set_partition(...)`, or changing `hp.nodes` and rebuilding; on a `BaseHivePlot` it is
    `place_nodes_on_axis(node_df=...)`. An `Axis` does not know its owner, so its message gives both. Reading one entry
    of `node_assignments` should not build the others.
  - All readers move over: `place_nodes_on_axis`, `add_edge_ids`, `_add_edge_ids_lazy`, `_curves_from_id_pairs` and both
    `to_json` in `hiveplot.py`; `p2cp.py:400`; `viz/input_checks.py:111`; and node drawing in all five backends. Styling
    gathers only the columns it names. Only hover gathers every column.
  - Within one build or one draw, make each axis's table of ids and positions once, then release it. Making it again for
    every pair of axes slowed small figures by 45% in the trial. Do not leave it on the `HivePlot`.
  - `get_hover_axis_metadata` copies `axis.__dict__` (`viz/base.py:251`). Name the attributes it shows instead, in
    today's order, so private ones never reach hover text.
  - `np.min` skips missing values on a pandas column but not on an array. Axis ranges must stay as today.
  - Delete `eager_frame_to_pandas` (`frames.py:147`), and `column_values_for_keys` once styles are read by row number.
  - Remove `Axis.set_node_placements` (`axis.py:137`). The changelog names `place_nodes_on_axis(node_df=...)`.
- **Done when:**
  - The tests from workstreams 1 to 3 pass unedited.
  - A test for each assignment error: `partition`, `node_assignments`, one entry of it, and `node_placements`, with the
    advice for `HivePlot` and for `BaseHivePlot`.
  - Editing each table they return changes nothing, on pandas and polars, also for a table passed as `node_df`.
  - A `tracemalloc` test: a `HivePlot` with repeat axes holds the same memory per node for a table with 2 and with 50
    columns, on pandas and polars, and at most 24 bytes per node with few edges. Another checks that reading
    `partition`, `node_assignments` or `node_placements`, or drawing, leaves nothing extra held.
  - `node_placements` matches pandas for polars and pyarrow, and is in the user's library. Building and drawing make no
    group tables.
  - `grep -rn "eager_frame_to_pandas\|column_values_for_keys\|set_node_placements" src tests` finds nothing, and no code
    in `src/` outside `axis.py` reads `.node_placements`.
  - A scratch script compares old and new versions on pandas and polars, for every backend, with hover, column styles,
    repeat axes and a collapsed axis: figure data, hover text and `to_json()` are identical.
  - `small.py` in a slot: building and drawing within 10% of the old version, or the Log says what the slowdown buys.
    Checks pass.
- **Builds on:** `column_values_at_positions` and `rows_at_positions_to_pandas` (`frames.py:325`, `349`), which already
  gather by row number for edges in every library. The two classes are new because `LazyEdgeSubset` describes edges by a
  filter, not by rows.
- **Tests that must change:** pandas-only comparisons in `tests/hiveplot_test.py` (8792) and `tests/polars_test.py`
  (490, 836), and `tests/graph_features_test.py` (2634); tests that write to `node_placements` in
  `tests/numba_mode_selection_test.py` (52) and `tests/viz_bokeh_test.py` (541); and tests of the deleted function in
  `tests/frames_test.py` (129, 287) and `tests/graph_features_test.py` (2844, 2859). The last two still have to prove
  that nothing is converted to pandas.
- **Also run:** `make test-gpu` in a slot, with `tests/cudf_test.py` updated where `node_placements` is now cuDF.
- **Needs:** code, tests, docs
- **Interface change:** yes
- **UI:** no
- **After:** 3
- **Hard to undo:** no

### 5. Dask: few passes, little memory, datashader only

- **Delivers:** Dask nodes are read in one or two passes to build and one pass to color. Any other backend, and
  `to_json`, raise one clear error.
- **How:**
  - All axes share one source: the lazy table and its ids, read once. Read ids and groups together, then every sorting
    column together, and keep those only until the build ends, also when it fails. The constructor builds its axes twice
    and `axis_kwargs` places nodes again, so count passes over the whole constructor: today it takes 13, and the trial
    8.
  - Before drawing nodes, read the one column the reduction needs, for all axes. If only the live table has it, and the
    id tokens match, read it from there (this is new here; workstream 3 covers in-memory nodes). Match by id, because
    Dask can return rows in another order. A missing id raises. Skip the matching when the order is unchanged. Release
    the column after the draw, also when it fails.
  - `LazyEdgeSubset` keeps a filter that holds Python lists of node ids, for both directions of every pair of axes
    (`_add_edge_ids_lazy`). Measured: 240 extra bytes per node, on top of the spec's 20. Keep references to the two
    axes' rows instead, and make the filter when drawing, on the table that workstream 2 picks.
  - `_lazy_partition_curve_frame_builder` (`viz/datashader.py:727`) holds the whole `HivePlot`, which Dask serializes
    for every pair of axes on every draw to name its tasks. Replace it with a small callable that holds only the ids and
    positions it needs, and names itself through `__dask_tokenize__`, unique per draw.
  - Make the id and position tables on the main thread and share them between partitions. pandas builds string indexes
    unsafely on several threads; keep the comments there that explain this.
  - One check in `viz/input_checks.py`, called first in `node_viz`, `edge_viz` and `hive_plot_viz` of the four other
    backends, before any figure exists. For a matrix on matplotlib, check every cell at the start of
    `hive_plot_matrix_viz` (`viz/hiveplot_matrix.py:629`), before `plt.subplots` (172, 415). It looks at what is placed
    and connected, not at `hp.nodes.data`, so tables added by hand count. `axes_viz` stays usable, since datashader
    draws its axes with it. Datashader never calls the check. `to_json` raises the same message for nodes and edges.
    Delete the Dask branch of `unconstructed_curves_check`.
  - `node_placements` and the group tables stay lazy.
  - `examples/creating_hive_plots_from_dask.ipynb`: correct "Node Data Stays in Memory" (building reads only the ids,
    groups and sorting columns, and the rest stays in Dask; `create_partition_variable()` still needs a table in
    memory), the text on other backends under "Create and Render the HivePlot" (they raise an error), and "No Dask
    Shuffle When Sorting Nodes" (still no shuffle, but no table per axis). Change text cells only.
- **Done when:**
  - A test records which columns are asked for and how often each partition is read. Building asks only for ids, groups
    and sorting columns, and a colored draw only for ids and the color column. Partitions are read at most twice for the
    constructor (with `axis_kwargs` and repeat axes too) and for `build_hive_plot()`, and once for a colored draw.
  - A `tracemalloc` test: at most 32 bytes per node held with Dask nodes and repeat axes, and Dask edges add nothing per
    node to what pandas edges hold.
  - Coloring Dask nodes by a column added after the build equals the result after a rebuild, still in one pass.
  - Dask nodes whose rows come back in another order draw the same raster as pandas. A missing id raises.
  - `TypeError` tests for Dask nodes alone and Dask edges alone, on each other backend (all three functions) and on both
    `to_json`. The message names datashader and `.compute()`, and no figure is left open, also for a matrix with Dask
    data only in its last cell. The spec's Dask example runs as a test, and `datashade_hive_plot_mpl` draws a `HivePlot`
    whose backend is matplotlib.
  - Dask edges with string ids and many partitions draw the pandas raster 20 times in a row.
  - A test shows that naming the tasks never serializes the `HivePlot` or its tables.
  - `draw.py` and `pq.py` in a slot: close to the spec's figures for coloring 10 million nodes. Dask edges draw no
    slower than on the old version.
  - The Dask notebook runs, and nothing in it contradicts the new behavior. Checks pass.
- **Builds on:** the Dask rows class from workstream 4; `LazyEdgeSubset`; `_require_in_memory_edge_subsets`
  (`hiveplot.py:2526`), widened to nodes; `partition_columns` in `_dask_native_edge_raster` as the pattern for sharing
  an index between partitions.
- **Tests that must change:** the warning test (809) and the `to_json` tests (800, 1319) in `tests/dask_test.py`.
- **Needs:** code, tests, docs
- **Interface change:** yes
- **UI:** no
- **After:** 4
- **Hard to undo:** no

### 6. Measure, compare and finish

- **Delivers:** evidence that nothing else moved, updated memory readings, and a branch ready for one merge request.
- **Done when**, one slot for each heavy run:
  - All notebooks run on the new version, and `cmp.py` against the preflight run shows only the fixed cells. Compare
    fresh runs only: many saved images were out of date before. Seven images, and `setting_partition_variable` cell 7,
    differ on every run. "Address already in use" at kernel start only needs a retry.
  - `make test-memory FULL=1` passes. Refresh the readings in `tests/memory_limits_test.py`, and tighten a limit that is
    no longer about halfway to the mistake it catches. The trial read 1.93 (1M edges) and 1.68 (10M) against the 2.4
    limit.
  - `big.py` at 10 million nodes with 10 extra columns: about 0.2 GB held for pandas and polars, and 0.3 GB for Dask.
    Small and large builds are no slower than on the old version, with whole-number and string ids. Large pandas and
    polars draws are within a few hundredths of a second.
  - `make benchmark-compare BASE=<start commit>` output is saved for the merge request. Marks that survive a rerun are
    explained.
  - `make test-gpu` passes on the final commit.
  - Every point under the spec's "Documentation changes" is done.
  - `CLAUDE.md` and the `frames.py` docstring no longer say that `node_placements` stays pandas. No docstring still says
    that Dask nodes load per axis, that `partition` holds a groupby object, or that `copy()` duplicates the tables.
  - The changelog covers every point under the spec's "What breaks" and each new feature, with no two entries that
    contradict each other. Its older 0.29.0 entry on edges without curves still matches the Dask error.
  - Every check passes on the final commit, `make docs` included.
- **Builds on:** the measuring scripts, the old version and readings from preflight, and the existing memory tests and
  benchmarks. No new structure.
- **Needs:** code, tests, docs
- **Interface change:** no
- **UI:** no
- **After:** 5
- **Hard to undo:** no

## Delivery

- **Commits:** one commit per workstream on branch `53-node-edge-data`, with review fixes folded in before the next
  starts. All six go in one merge request into the 53 branch.
- **Pace:** run through. Pushing and opening the merge request happen at the end, through the hub. Merging waits for the
  maintainer.

## Open decisions

None.

Follow-up, not here: whole-number names on collapsed axes outside pandas (#96).

## Amendments

Append-only. Each entry: the date, what triggered it, what changed, which workstreams it touches.

- **2026-12-31, before the build. Trigger:** reviews of the plan, the maintainer's answers to the open decisions, and the
  re-signed spec.
  - New workstream 2: edges are protected like nodes. The `Edges.data` setter moved there from workstream 1 and no longer
    rejects different edges. The old workstreams 2 to 5 are now 3 to 6.
  - Workstream 1: cells of a matrix share metric columns, name clashes are checked in every cell first, and the
    `reset_kwargs=True` bug is fixed.
  - Workstream 3 (was 2): the warnings compare ids instead of row counts, left-out nodes are counted, the messages show a
    call to paste, `BaseHivePlot.add_nodes` requires matching columns, and tests cover the kept node tables.
  - Workstream 4 (was 3): tests for every assignment error and for editing returned tables, and
    `Axis.set_node_placements` goes.
  - Workstream 5 (was 4): the read test records columns, a matrix is checked before its figure exists, and the Dask
    notebook is corrected.
  - GPU tests also run after workstreams 1 and 4. Baselines wait for the merge that rebuilds the figures. The
    measurements are described here, so the trial folder is not needed.
  - Two review points were changed after checking them. Edge tables are saved where row numbers are stored, not in
    `connect_adjacent_axes()`. Shared memory alone does not prove that ids are in the same order.
- **2026-12-31, before the build. Trigger:** a cold review of workstreams 2 and 3.
  - Workstream 2: writing one entry of the edge dictionary is as safe as the setter, resetting edges never warns, ids are
    compared with each library's own equality, and build time with string ids is checked.
  - Workstream 3: messages say what to change instead of showing a call to paste, groups left out on purpose stay off a
    collapsed axis, counts are per group, and styles naming a column that is not built yet raise.
- **2027-01-01, before the build. Trigger:** the maintainer accepted the plan and re-signed the spec.
  - Workstreams 3 to 5: styling by a node column added since the build works right away, which replaces the planned error
    and its changelog entry. The error stays for changed ids.
  - Confirmed as planned: groups left out on purpose stay off a collapsed axis, also after a second `set_axes_order`
    call, and `HivePlotMatrix.plot()` warns once.
  - Preflight now waits only for the merge that rebuilds the figures.

## Log

Append-only, written by the hub. One entry per event: plan accepted, preflight result, each workstream's outcome with
the findings raised and what was done about each, each halt and how it resolved.

- **Plan accepted 2027-01-01** by Gary, with the spec re-signed the same day. Delivery as written: one commit per
  workstream, running through without pauses, then one merge request into the 53 branch. Styling by a new node column
  was accepted on the condition that it stays easy.
- **Build started 2027-01-01**, before the figure rebuild, on the maintainer's go-ahead. The start commit is `cf4f911`
  (!59). Until the rebuild (!64) is merged: no figure baselines, notebook runs, timings or memory tests. The done-whens
  that need them, and both notebook edits, move to workstream 6, which starts after !64. Workstreams 1 to 5 compare old
  and new versions through `to_json()` and figure data at small sizes instead. !62, !63, !42 and !40 are merged into
  this branch between workstreams as they land.
- **Preflight passed** at `cf4f911`: 1,827 tests passed, 41 skipped (no cuDF in this venv), 100% coverage; lint, types
  and docs clean. Old version: `~/repos/issue-53-node-edge-trial/old-version`. Lines moved since `89aa10e`:
  `hiveplot.py` 783→789, 1173→1179, 2526→2532, 3087→3095, 3157→3165, 5074→5083, 5402→5412, 5528→5538, 5571→5581;
  `hiveplot_matrix.py` 645→646, 670→671; `p2cp.py` 400→403; `tests/dask_test.py` 800→799, 809→808, 1319→1318;
  `tests/hiveplot_matrix_test.py` 2262→2315, 4279→4332; `tests/hiveplot_test.py` 8792→8824. `_partition_values` exists
  only once !62 is merged.
- **Workstream 1, spec gate: match.** "Restyling nodes or edges, or adding a column, on one `HivePlot` never changes
  another `HivePlot`, the `NodeCollection` or `Edges` you passed in, or your own table."
- **The figure rebuild (!64, `2f57d64`) is merged 2027-01-01.** Workstream 6's notebook items are unblocked. Old figures:
  all 53 notebooks run from `2f57d64` with NetworkX 3.7 and Matplotlib 3.11.2, in
  `~/repos/issue-53-node-edge-trial/old-figures`. `old-version` is now `2f57d64` (same `src` as `cf4f911`). Random on every
  run: `collapsing_axes` 7, `create_partition_variable` 13 and 17, `datashading_statistical_summaries_of_metadata` 10,
  12, 21 and 23, `setting_partition_variable` 7. Do not commit notebooks whose figures have not changed.
- **Workstream 1 passed 2027-01-01.** 1,974 tests, 100% coverage, lint, types, docs and GPU tests clean. Rebased onto
  `2f57d64`. The maintainer has been asked to correct one spec sentence: `from_tags` cells are one shared `HivePlot`.
  - Adversary, fixed: nested Arrow columns counted as equal and gave wrong metrics; repeated column names crashed.
    The "same values" helper now means shared memory or the library's own equality, nothing else, so a different number
    type counts as different there. Workstream 2 still treats `int32` and `int64` ids as the same, as planned: compare
    whole-number ids by value when only their type differs. No general element-by-element comparison of other types.
  - Code critic, fixed: one shared name check in `graph_features`; expected degrees come from pandas; tests trimmed.
  - Notes accepted: style values such as a norm stay shared, so they survive a colorbar; `update_axis` has no `hp.nodes`
    hint; an array passed with `copy=False` still reaches the table.
- **Workstream 2, spec gate: match.** "`hp.plot()` warns if nodes or edges were added, removed or reordered since the last
  build, and names `hp.build_hive_plot()`. The figure still shows the old data." This workstream covers edges.
- **Figures after workstream 1:** all 53 notebooks run and every PNG matches the old version, except the seven random
  ones. HTML outputs (bokeh, HoloViews, Plotly) are compared in workstream 6.
- **#90 is in 0.29** (2027-01-01). It warns, in the constructor only, about nodes whose partition value is missing. This
  build warns on rebuilds only, and its starting counts never warn. Whichever merges first, the other reuses its count.
  Workstream 3 doesn't wait if #90 is not merged when workstream 2 is done, since 4 and 5 depend on it.
  - #90 is built on branch `90-nodes-with-no-group` (`3f29634`, on top of !62), not merged. Reuse its
    `_num_nodes_with_no_group(data, partition_variable)`. It also changes the collapsed-axis code in `set_axes_order`, so
    nodes with no group stay without one; `test_hive_plot_nodes_with_no_group_warn` covers that. New setting:
    `HivePlot(warn_on_nodes_with_no_group=False)`.
- **After this build merges:** #96 (collapsed axes turn whole-number group names into strings outside pandas) is a small
  merge request of its own, in 0.29. Keep it out of this build. In workstream 3, note here how hard it looks.
- **Workstream 2, timing:** medians of 40 runs, three rounds, whole-number and string ids, edges with a width column:
  building and drawing match the old version within 3% (78 edges: 31.5 ms and 11.7 ms; 5,000: 53 ms and 31 ms).
- **Workstream 2, first review round 2027-01-01.** Three reviews, rework applied, not yet committed.
  - Adversary, fixed: drawing with a new or changed column and then changing rows raised, or put old values back. Each
    draw now moves the saved table forward while the ids are the same, so "the old figure" is the last one shown.
  - API critic, fixed: a `from_tags` matrix raised a bare `KeyError` after its tag was deleted and rebuilt. The cell now
    draws without edges.
  - Code critic, fixed: one store of saved tables instead of two, and styles read with `.get(tag, {})`.
  - Deferred to an issue: `connect_axes(hp.edges, a, b, tag="a")` with several tags stores row numbers of all tags stacked
    together. The old version fails the same way.
  - Notes: `to_json()` does not warn (its docstring says so). Connecting Dask edges from another `Edges` by hand may warn
    on every plot (from reading the code).
- **The hub changed sessions 2027-01-01** after the rework. The reviewers for the recheck are new ones.
- **Workstream 2, timing after the rework:** three rounds of 40 runs again, all within 10% of the old version (78 edges:
  32 ms and 12 ms; 5,000: 54 ms and 31 ms).
- The multi-tag `connect_axes` follow-up is issue #99 (0.30).
- **Workstream 2, recheck 2027-01-01** (a new adversary). The three fixes above hold. QA passed: 2,109 tests, 100% coverage,
  lint, types and docs clean.
  - Being fixed: styling a tag added with `add_edges()` through `edge_viz_kwargs[tag]` raised `KeyError`, which worked
    before; and Dask edges connected by hand from another `Edges` warned on every plot, with harmful advice.
  - Accepted: `hp.edges.data["c"] = table` adds no style entry, although this plan said it would. Drawing and
    `update_edge_viz_kwargs()` work without one, and the old version had none either.
  - Accepted: `_edge_collection_backend` still reads the live table, since it only picks the library for temporary
    tables.
  - `make docs` exits 0 with Sphinx warnings, so read its log.
- **Spec re-signed 2027-01-01** by Gary: `from_tags` cells stay one shared `HivePlot`, so restyling one restyles all.
- **Workstream 2 passed 2027-01-01** (`ce2b7b4`). 2,111 tests, 100% coverage. Both findings being fixed above are fixed, each
  with a test. `SavedTable` records whether its ids matched `hp.edges` when it was saved, and is never changed in place.
- **Workstream 3, spec gate: match.** "`hp.build_hive_plot()` always uses what is in `hp.nodes.data` now: added, removed,
  reordered or edited nodes, and new columns, in every library." A user calls `hp.nodes.add_nodes(...)`, then
  `hp.build_hive_plot()`.
- **Workstream 3, code written 2027-01-01,** not reviewed yet. 2,111 existing tests pass.
  - The spec wins over this plan on one point: "groups you left out on purpose stay quiet" also when they grow. So the
    done-when "more nodes in a left-out group" does not warn. New groups with no axis, and nodes with no group, still do.
  - Asked the maintainer: `set_axes_order([...], require_using_all_partition_names=False)` now removes the axes of the
    groups left out. The old version kept them in the figure at their old angle, although `axes_order` no longer named
    them. Kept unless the maintainer says no; needs a changelog entry and a re-sign line.
  - Left for workstream 5: styling Dask nodes by a column added after the build, and the number of passes (10 to create a
    `HivePlot`, 6 to rebuild, with 4 groups).
  - #96 looks small: names only become strings because one column outside pandas can't hold numbers and "Other". After
    workstream 4, grouping by row number can keep the real names for the axes.
- **From #90 (!65, `c4839b4`, not merged yet):** the partition column is read as Python values when any are missing, since
  `to_numpy()` turned whole numbers into floats and named an axis "1.0". Keep that in the rewritten collapsed-axis code.
  `test_hive_plot_matrix_from_partition_whole_number_groups_missing` covers it.
- !62 is merged into the 53 branch (`99e8615`); take it in once workstream 3 is committed. It replaces four tests in
  `tests/polars_test.py` with `tests/_edge_styling_checks.py`.
- **Workstream 3, docs written.** To check with the tests: run the metric-refresh example; and, on a collapsed `HivePlot`,
  `set_axes_order()` with no `axes` and then a rebuild (a reviewer suspects a bare `KeyError`, from reading).
- For workstream 5: the `HivePlot.plot()` docstring and the changelog say that styling by a new node column works without a
  rebuild, which is not true for Dask nodes until then.
- Notebook text that still works but could now say `build_hive_plot()` instead of `update_partition_data()`:
  `hover_info.ipynb`. Not in the spec's documentation changes, so left alone.
- **Spec re-signed 2027-01-01** by Gary for `set_axes_order(..., require_using_all_partition_names=False)`. Checked against its
  docstring, error message and notebooks as the maintainer asked: all point to `set_partition()` for a subset, and that stays true.
- Checked: after `set_axes_order(..., require_using_all_partition_names=False)` the figure equals the one from
  `set_partition()` with the same groups, pixel by pixel. `to_json()` still lists empty edge entries for the group left out.
- **Workstream 3, tests written.** 2,247 pass, 100% coverage. Groups, `node_assignments` and `to_json()` are identical to the
  old version in all 66 recorded states, on pandas and polars. The tests found two bugs, both fixed: `add_nodes` on pyarrow
  with `large_string` columns, and `set_axes_order()` with no `axes` after collapsing in the constructor (the old version
  fails too).
- **Workstream 3, first review round 2027-01-01.** Changing `hp.partition` held: 1,516 random steps on old and new, on pandas
  and polars, differ only where the old version crashed or a fix was meant. Rework is under way for:
  - Adversary: setters such as `set_rotation()` raised halfway when a group had no nodes left, losing edges. Decided: setters
    rebuild from the last build's groups, and only `build_hive_plot()` takes in changed nodes. Also, a dash pattern such as
    `linestyle=(0, [1, 2])` crashed.
  - API critic: sorting by a column added since the build raised a bare `KeyError`; `set_axes_order()` with no `axes` left
    no axes on a collapsed `HivePlot`; three messages led nowhere or lost repeat axes.
  - Code critic: simplifications. Moved to workstream 4: `set_partition()` groups twice, deriving `_axes_from_groups`, and one
    copy of `_num_nodes_with_no_group` once #90 is merged.
  - Accepted: in a matrix, the "no axis" warning for a brand-new group names `hp.set_partition()`, although a new matrix is
    the better fix. `BaseHivePlot.add_nodes` requiring the same columns is in the signed spec.
  - Not in the plan's text: a group that gets its first axis is sorted like the others if they share one variable, and raises
    `MissingSortingVariableError` otherwise.
- **Workstream 3 passed 2027-01-01** (`e02306d`). 2,267 tests, 100% coverage, lint, types and docs clean. The recheck found that
  `set_axes_order()` still took in changed nodes and could lose every edge. Fixed: every setter uses the last build's nodes,
  except when sorting by a column that only the current nodes have, which groups those first. Small figures build and draw
  as fast as on the old version, with whole-number and string ids. In the random comparison, what still differs from the old
  version is old errors now gone and the order of keys in `to_json()["axes"]` after one sequence, with equal contents.
  - Accepted: after `update_axis(..., build_hive_plot=False)` on changed nodes, styling by another new column raises a bare
    `KeyError`, after the warning to rebuild. The old version fails too.
- **!62 merged in** (`afb281a`). Outside pandas, `_partition_values` now uses `_group_sizes`, since both list the groups.
- **Workstream 4, spec gate: match.** "For tables in memory, what a `HivePlot` keeps for each node is a small, fixed amount,
  whether your table has 2 columns or 50: a row number, and a distance along each axis it sits on."
- **Workstream 4, code written 2027-01-01,** not reviewed yet. A `HivePlot` holds 20.6 bytes per node with 2 or 50 columns, on
  pandas and polars (old: 97 to 1,306). In 564 comparisons with the old version, figure data, hover text and `to_json()`
  are identical, except that without hover, bokeh, HoloViews and plotly get only positions and styled columns. Needs a
  changelog entry. Large polars draws with string ids are 0.35 s slower at 1 million nodes; being fixed.
  - `test_failed_rebuild_changes_nothing` compared `hp.partition` with `==`, which only worked on stored tables. Edited.
- **!42 is merged into the 53 branch** (`7ce17fe`). Take it in after workstream 4. Use its `_find_user_stacklevel()` for the
  warnings added here. Rebuilds are now silent about overlapping edge settings unless asked.
- **Workstream 4, tests and docs written.** 2,362 pass, 100% coverage. Large draws are within about 0.02 s of the old version at
  1 million nodes, with whole-number and string ids, and large builds are 1.5 to 3 times faster.
- **From #90 (!65), decided by the maintainer 2027-01-01:** `warn_on_nodes_with_no_group` is stored as an attribute, and
  `set_partition()` warns when a user calls it. On taking !65 in: skip the "no group" part of the rebuild warning when it is
  `False`, and keep one warning per constructor call. The maintainer likes an attribute to switch a warning off, so check
  whether the changed-data warning on `plot()` needs one.
- **!65 as it stands** (`0ca0cce`, not merged): `set_partition()` warns once, and the constructor's warning comes from that
  call. `update_partition_data()` warns there too; here it must follow the "only if there are more" rule. Matrix builders
  switch the setting off while building cells, then set it back. Use `_num_unplaced_nodes[None]` for its count and drop its
  copy of `_num_nodes_with_no_group`.
- **Workstream 4, first review round 2027-01-01.** The core held: 810 random steps and 670 figure cases are identical.
  Rework is under way for:
  - Adversary and API critic: styling by a node column named `x`, `y` or `rho` changed on some backends. Decided: positions
    everywhere, as on the old version, because the spec says figures stay the same. A failed sort emptied the axis.
  - Code critic: two ways to take rows in `frames.py`. The growth of `src` is accepted: it pays for the Dask rows class, the
    assignment errors and reading only the needed columns.
  - Accepted: editing a numpy array that shares memory with the user's table reaches the ids a `HivePlot` uses. Copying them
    would cost the memory this work saves.
- **Workstream 4, GPU tests** found that every cuDF build failed since workstream 3: `_group_sizes` used `iter_rows`, which
  cuDF lacks. Fixed. Run `make test-gpu` after workstream 5 too.
- **Workstream 4, recheck 2027-01-01.** 810 random steps match, and the differences in 670 node and 160 edge figure cases are
  explained. Being fixed: one check of sorting columns before any setter changes something, since `set_axes_order()` with a
  column of words still lost the figure.
  - Accepted: hover text of whole-number edge columns with missing values on polars and pyarrow can show `4` instead of
    `4.0`, because rows are taken before converting, as for nodes. Support for these libraries is unreleased.
  - Accepted: plotly hover shows a position as the node's name when the id column is named `x`, `y` or `rho`. The old version
    showed the group there.
- **!65 is merged into the 53 branch** (`add0531`). Take it in with !42 after workstream 4.
- **Workstream 4 passed 2027-01-01** (`80c6d8d`). 2,396 tests, 100% coverage, lint, types, docs and GPU tests clean.
  - Accepted: `set_partition()` with a sorting column that is missing or holds words still raises after dropping the axes, as on
    the old version. A pandas `object` column with words in any group can't be sorted by. Dask string columns can't either.
  - Small figures build and draw as fast as on the old version. The timings at 1 million nodes are from before the rework, so
    workstream 6 repeats them.
- **!42 and !65 merged in** (`93fe075`). Warnings added here use `_find_user_stacklevel()`. The rebuild warning follows
  `warn_on_nodes_with_no_group`. `to_library` for tests now lives only in `tests/_dataframe_libraries.py`.
- **Workstream 5, spec gate: match.** "Drawing Dask nodes or edges with any other backend, or exporting them with `to_json`,
  raises one clear error", and "for Dask nodes, building reads only the ids, the groups and the sorting columns, in one or
  two passes over the data."
- **Workstream 5, code written 2027-01-01,** not reviewed yet. Passes over Dask nodes with 4 groups: 10 to 2 for the
  constructor, 6 to 2 for `build_hive_plot()`, one per axis to 1 for a colored draw, and none for a plain draw. 28.5 bytes
  held per node. Rasters equal the pandas ones, also with string ids and shuffled rows. At 1 million nodes and edges, a Dask
  edge draw takes 1.2 s instead of 14.4 s, a build 0.22 s instead of 0.8 s, and a colored node draw 0.15 s instead of 0.09 s.
  - Found on the way: datashader keeps every Dask dataframe it has drawn, so each Dask edge draw left 78 bytes per node
    behind. The functions are now emptied after each draw. About 0.1 MB of task names still stays per draw.
- **Workstream 5, tests and docs written.** 2,491 pass, 100% coverage, docs and GPU tests clean.
- **Workstream 5, first review round 2027-01-01.** Reads, memory, rasters, copies and schedulers held. Rework is under way for:
  - Adversary: a missing edge endpoint was matched to a node with a missing id (the old version does it too), and ids of
    different types could match where pandas doesn't.
  - Adversary, decided from the spec's wording: `node_viz` checks only nodes and `edge_viz` only the requested tags, so
    in-memory nodes can be drawn over datashaded Dask edges. This replaces "on each other backend (all three functions)" in
    the done-when for the part that isn't drawn.
  - API critic: the error for a missing node named no way out. Code critic: one function per pair of axes instead of two
    and a registry.
  - Not in the plan's text: curve geometry became a function of arrays that both routes use, and `HivePlotMatrix` lost its
    hand-counted `_warn_stacklevel`.
- **Workstream 5 passed 2027-01-01** (`680aeed`). 100% coverage, lint, types, docs and GPU tests clean. The recheck found
  nothing to fix: 385 random steps gave the same errors, warnings and figures for pandas and Dask data.
  - Accepted: two or more missing node ids on one axis raise for Dask edges (only with `check_uniqueness=False`), and date
    ids in different units convert the index on every search.
  - At 1 million nodes, a plain node draw takes 0.03 s longer than on the old version and a colored one 0.05 s. Measure at
    10 million in workstream 6, against the spec's numbers.
- **Workstream 6, notebooks 2027-01-01.** All 53 run, and all 293 PNG images match the old version except the eight random ones. With
  a fixed hash seed on both versions, the interactive outputs differ only as meant: figures without hover no longer hold
  every node column, `hpm_from_variable_sweep` shows `value2_tier` on hover, and a table in `hpm_from_partition` no longer
  lists another cell's `group_collapsed_axis`. Those two notebooks have new outputs for just those cells. Otherwise only
  tracebacks changed, by a line or two.
- **Workstream 6, 10 million nodes, 10 extra columns, repeat axes (old → new):** held 4.96 → 0.20 GB (pandas), 3.66 → 0.23
  (polars), 3.25 → 0.30 (Dask). Peak while building 7.32 → 0.99, 5.18 → 1.02, 4.94 → 1.34 GB. Building 8.1 → 2.7 s,
  6.8 → 2.9 s, 7.3 → 3.7 s. Small figures within 10%, with whole-number and string ids.
  - **Misses the spec:** drawing only the nodes takes 0.08 → 0.34 s, and 0.27 → 0.53 s colored by a column, on pandas and
    polars. The spec allows "a few hundredths of a second". A whole figure takes the same 18 s. Being looked into.
- **Workstream 6, draws of many nodes fixed** (`742e9d3`). At 10 million nodes, plain and colored draws (old → new, ms): pandas 77 → 117
  and 265 → 263, polars 79 → 126 and 257 → 283, Dask in memory 80 → 121 and 256 → 307, Dask from Parquet 79 → 122 and
  274 → 456. Within the spec's numbers. Peak while building 0.65 GB (pandas), 0.68 (polars) and 0.99 (Dask).
- **Workstream 6 passed 2027-01-01** (`9b61a38`). Tests, coverage, lint, types, docs, GPU and `make test-memory FULL=1`
  pass. Memory ratios are unchanged, so no limit was tightened. `make benchmark-compare`: building small figures is 18 to 24%
  faster, drawing the same or faster, no marks. On the final code, only the eight random images differ.
- **Next:** the merge request into the 53 branch, then `/harness:close` when the maintainer asks. #96 follows as its own.
- **!67 is open** into the 53 branch. The optional install checks found two tests that need two extras; fixed (`24d4315`) and checked in polars-only and bokeh-only installs. Run those checks again once !63 and !40 are in.
