# Spec: how a hive plot holds your node and edge data

For 0.29.0, on the issue 53 branch.

## Problem

A `HivePlot` should point at your data. For edges it mostly does. For nodes it makes several copies, and two `HivePlot`s built from the same data can change each other.

- **Node data is copied again and again, with every column.** `NodeCollection` copies your table (`node.py:174`). The `HivePlot` splits it by group into new tables, kept in `node_assignments` (`hiveplot.py:819`). `partition` holds on to the same tables, except for a pandas `HivePlot` with the default axis order (`hiveplot.py:4065`). Then every axis, repeats included, gets another copy (`hiveplot.py:896`, `axis.py:169`). With repeat axes and 10 extra columns, a `HivePlot` of 10 million pandas nodes holds 5.0 GB on top of a 1 GB table, and peaks at 7.7 GB while building.
- **Axis tables are pandas whatever you passed in** (`hiveplot.py:890-902`). Support for polars and Dask is unreleased, so changing this is free until 0.29.0 ships.
- **Changes leak.** Two `HivePlot`s built from one `NodeCollection` share it (`hiveplot.py:738`), so styling the nodes of one restyles the other. Edge styles set through `hp.edges` leak the same way (`hiveplot.py:789`). A column added to `hp.edges.data` also appears in your own table.
- **Nodes and edges differ for no reason.** `Edges` shares your table and has `add_edges`. `NodeCollection` does neither.

Paths are under `src/hiveplotlib/`, cited as of commit `9e5d923`. The leaks and sizes were checked by running that commit (pandas 3.0.5, 12 columns, repeat axes).

## Outcome

**Your data is held once.**
- `NodeCollection`, `Edges` and every `HivePlot` built from them share your tables' data. That includes every axis, repeat axes, and every cell of a `HivePlotMatrix`. Graph metrics add only their own new columns, to that `HivePlot` alone; the rest stays shared. The one exception is a table you hand to `place_nodes_on_axis(node_df=...)` when building by hand. It can be any table, not just rows of `hp.nodes`, so row numbers can't stand in for it, and it is kept as you gave it.
- For tables in memory, what a `HivePlot` keeps for each node is a small, fixed amount, whether your table has 2 columns or 50: a row number, and a distance along each axis it sits on. That is about 20 bytes with repeat axes, so 0.2 GB at 10 million nodes. Drawing, or working out edges, also builds a temporary table of ids and positions, and releases it afterwards. Styling by a node column looks that column up when drawing, once per column: about 0.04 seconds each at 10 million nodes for numbers, longer for strings.
- The trade-off: a `HivePlot` no longer holds its own copy of the nodes, so it has to keep hold of the table it was last built from. If you replace or sort `hp.nodes.data`, the `HivePlot` keeps using the old nodes until you call `hp.build_hive_plot()`, as it does today, and both tables stay in memory until then. Edges now work the same way.
- `hp.build_hive_plot()` always uses what is in `hp.nodes.data` now: added, removed, reordered or edited nodes, and new columns, in every library. It keeps settings such as an axis's range and name. Today it silently draws the old nodes, except that pandas with the default axis order picks up edited values and new columns. With a collapsed axis, it also works out again which nodes belong there: any group without an axis of its own, except groups you left out on purpose. Otherwise, if a rebuild leaves out more nodes than before because their group has no axis, it warns; groups you left out on purpose stay quiet. If a group has no nodes left, it raises an error. Both name `hp.set_partition()`.
- `hp.plot()` warns if nodes or edges were added, removed or reordered since the last build, and names `hp.build_hive_plot()`. The figure still shows the old data. New or changed edge columns that don't touch the ids work right away, as today. This extends the warning it already gives when a setting was changed without rebuilding. For Dask, the check compares how the id columns are made instead of reading them, so renaming a column or using `map_partitions` can warn when nothing moved. `HivePlotMatrix.plot()` gives the same warning, once for the whole matrix.
- Styling by a node column added since the last build works right away. Changed values, and new columns in hover text, still need `hp.build_hive_plot()`.
- For Dask nodes, building reads only the ids, the groups and the sorting columns, in one or two passes over the data. A `HivePlot` keeps the ids, a row number and the distances: about 28 bytes per node with repeat axes, so 0.3 GB at 10 million nodes (3.2 GB today). The other columns stay wherever your Dask table reads them from.
- Coloring Dask nodes by a column reads that column in one pass over the data, for every axis at once. Values are matched to positions by id, because Dask can return rows in a different order each time, and an id that has gone missing raises an error. Coloring 10 million nodes by a column took 0.33 seconds against 0.30 today for data already in memory, and 0.46 against 0.27 for a Parquet file. That fifth of a second is the price of holding 0.3 GB instead of 3.2 GB. At 1 million nodes and below, it is a few hundredths of a second for data in memory.

**Each `HivePlot` is its own.**
- Restyling nodes or edges, or adding a column, on one `HivePlot` never changes another `HivePlot`, the `NodeCollection` or `Edges` you passed in, or your own table. It also works the other way: once a `HivePlot` is built, later changes to the `nodes` and `edges` you passed in will no longer reach it. Today many of them do, because the `HivePlot` uses the same `NodeCollection` and the same edge tables and styles. Make those changes on `hp.nodes` and `hp.edges` instead.
- The same is true when you change a single value. `hp_1.nodes.data.loc[0, "low"] = 9` moves that node in `hp_1` after `hp_1.build_hive_plot()`. It does nothing to `hp_2`, `nodes` or your own table, even though they all shared that data until then. This works because pandas 3 makes a private copy of the part being changed (that column, and sometimes others stored with it) the moment you change it ([pandas' docs](https://github.com/pandas-dev/pandas/blob/v3.0.0/doc/source/user_guide/copy_on_write.rst)). Polars and Dask tables behave the same way.
- The same goes for each cell of a `HivePlotMatrix`. Its graph metrics are still computed once for all cells that share data. `hp.copy()` and a matrix's `copy()` stay independent of the original, and the cells of a copied matrix share data among themselves.
- Edge tags are separate too. Today `update_edge_viz_kwargs(reset_kwargs=True)` gives every tag the same style dictionary, so styling one tag later restyles the others.
- 0.29.0 requires pandas 3, because pandas 2 doesn't do that by default. It comes with dropping Python 3.10 ([issue 68](https://gitlab.com/hiveplotlib/hiveplotlib/-/issues/68)).

**You get back what you put in.**
- `node_placements` has the same rows and columns as today, in your own library, whichever supported one it is. For Dask it is lazy, and its rows can come in any order.

**Nothing else moves.** Figures, hover text and `to_json` output are the same as today for the same data, on every backend, except that Dask data draws only with datashader. Building doesn't get slower at any size, with integer or string ids. It no longer converts whole tables to pandas: the function that does (`eager_frame_to_pandas`, `frames.py:147`) is deleted, and only drawing hover text gathers every column. Ordinary small figures don't draw more slowly, nor do large pandas and polars ones beyond a few hundredths of a second, and neither do Dask edges, whose partitions share one lookup table per draw.

**Dask works with datashader only.**
- Drawing Dask nodes or edges with any other backend, or exporting them with `to_json`, raises one clear error. It says to draw with datashader, or to call `.compute()` on the tables before building the `HivePlot`.
- The error comes when you draw or export, not when you build, because the datashader functions can draw any `HivePlot` whatever its own backend is.
- Today Dask nodes work everywhere, but Dask edges give a figure with no edges and a warning on matplotlib, bokeh and plotly, and an error on holoviews and `to_json`. Dask support is unreleased, so nobody loses anything they have.

## User API

Two `HivePlot`s from the same data, styled separately:

```python
from hiveplotlib import HivePlot
from hiveplotlib.datasets import example_edges, example_node_collection

nodes = example_node_collection()
edges = example_edges(nodes=nodes)
groups = nodes.create_partition_variable(data_column="low", cutoffs=3, labels=["A", "B", "C"])

hp_1 = HivePlot(nodes=nodes, edges=edges, partition_variable=groups, sorting_variables="low")
hp_2 = HivePlot(nodes=nodes, edges=edges, partition_variable=groups, sorting_variables="high")

hp_1.update_node_viz_kwargs(color="red")
hp_1.edges.update_edge_viz_kwargs(color="lightgray")
```

The code is the same as today, but the result changes:

- **Today:** both `hp_1` and `hp_2` get red nodes and light gray edges, and so do the original `nodes` and `edges`.
- **After:** only `hp_1` does.

Draw Dask data with a backend other than datashader:

```python
import dask.dataframe as dd
from hiveplotlib import NodeCollection

dask_nodes = NodeCollection(dd.from_pandas(nodes.data, npartitions=2), unique_id_column="unique_id")
hp_dask = HivePlot(nodes=dask_nodes, edges=edges, partition_variable=groups, sorting_variables="low")

hp_dask.plot()  # raises a TypeError: matplotlib is the default backend
hp_dask.set_viz_backend("datashader")
hp_dask.plot()  # draws
```

Read where the nodes landed. The call is the same as today:

```python
hp_1.axes["A"].node_placements  # your columns plus x, y and rho
```

Add nodes. `NodeCollection.add_nodes` is new:

```python
import pandas as pd

new_nodes = pd.DataFrame({"unique_id": [1000], "low": [5.0], "med": [15.0], "high": [25.0], groups: ["B"]})

hp_1.nodes.add_nodes(new_nodes)
hp_1.build_hive_plot()  # places them on their axes; the same call works after adding edges

# whole shape: NodeCollection.add_nodes(data, check_uniqueness=None) -> None
```

Add them to `hp_1.nodes`, not to the `nodes` you started with. Those are separate objects once `hp_1` is built, so `nodes.add_nodes(new_nodes)` never reaches `hp_1`, even after a rebuild. It does reach any new `HivePlot` you make from `nodes`. Edges already work this way.

- `data` is a table from the same library, with the same columns. Anything else raises an error that names the difference, so a new node can't go missing because a column was forgotten. That includes columns the library made, such as `index_values`, and graph metrics, below. The one exception is the column a `HivePlot` adds for a collapsed axis, which is filled in for you, whole-number group names included. Values that don't fit a column's type raise an error that names the column.
- `check_uniqueness=None` uses the setting the `NodeCollection` was made with. A repeated id raises `RepeatUniqueNodeIDsError`. After any error the nodes are as they were. For Dask nodes, the check happens at the same point as it does for a new `NodeCollection`.
- New rows go at the end.
- Graph metrics are not recomputed when nodes or edges are added, and one new edge can change the metric of every node. That is already true for edges today, and fixing it is a separate piece of work. Until then, the docstrings of `add_nodes` and `add_edges` show how to refresh them:

  ```python
  hp.nodes.data = hp.nodes.data.drop(columns=["degree"])
  hp.edges.data = hp.edges.data.drop(columns=["edge_betweenness_centrality"])  # only with edge metrics
  hp.nodes.add_nodes(new_nodes)
  hp.edges.add_edges({tag: new_edges})
  hp.compute_graph_metrics(node_graph_metrics="degree", edge_graph_metrics="edge_betweenness_centrality")
  hp.build_hive_plot()
  ```

  They also say to pass the same metric options as the first time. If a metric was binned with `create_partition_variable`, drop that column too, and make it again under the same name after recomputing.
- `BaseHivePlot.add_nodes` also puts new rows at the end (today they go first), keeps the existing node styles (today it drops them), honors its `check_uniqueness` argument (today `False` is ignored), and requires the same columns, as above (today pandas fills the gaps with missing values).

Add a column to the polars edges of a `HivePlot` you have already built. In pandas you write `hp.edges.data["width"] = 2.0`. Polars has no such syntax: you make a new table and assign it back. That works for `hp.nodes.data` today but raises an error for `hp.edges.data`, so this makes the two match:

```python
import polars as pl
from hiveplotlib import Edges

hp_3 = HivePlot(
    nodes=nodes, edges=Edges(pl.from_pandas(edges.data)), partition_variable=groups, sorting_variables="low"
)
hp_3.edges.data = hp_3.edges.data.with_columns(width=pl.lit(2.0))
hp_3.edges.update_edge_viz_kwargs(linewidth="width")
```

What happens next depends on what you assign to `hp.edges.data`:

- **The same edges with new or changed columns:** the next `hp.plot()` uses them right away.
- **Different edges, or the same ones in another order:** `hp.plot()` warns and shows the old edges until you call `hp.build_hive_plot()`. Nodes work the same way.

`Edges` still stores a dictionary of tables, one for each tag, exactly as today. With one tag you assign a single table, and it is stored under that tag, whatever its name. With several tags you assign a dictionary with the same tags.

## What breaks

Each of these gets a changelog note:

- pandas 2 no longer works. Anyone who has to stay on it can use 0.28.
- Changing the original `nodes` or `edges` after building no longer reaches the `HivePlot`. Often nothing warns you: the `HivePlot` keeps its own values, even after a rebuild. The one case that raises an error is calling `hp.set_partition(...)` with a column that exists only on the original, and that error points to `hp.nodes`. All 53 example notebooks run on a trial version, and every figure that comes out the same twice today comes out the same on the trial. One notebook's hover text loses a column, because the column was added to the original `nodes` after the `HivePlot` was built (`hpm_from_variable_sweep.ipynb`).
- Restyling one cell of a `HivePlotMatrix` no longer restyles the others, except with `from_tags`, where every cell is the same `HivePlot`. A column the library adds to one cell for a collapsed axis no longer shows up in the others. Style `nodes` before building, or loop over `iter_populated_cells()`. No notebook relies on this: they style matrices with `node_kwargs`, `all_edge_kwargs` and `update_all_edge_plotting_keyword_arguments()`, or loop over the cells.
- `hp.partition` and `hp.node_assignments` give the same group tables as today. The `HivePlot` stores only which rows are in each group, and makes the tables when you read these attributes, in about 0.03 to 0.06 seconds at 1 million nodes. Building and drawing never make them. Editing what they return changes nothing. For pandas, `hp.partition` is always a list of pairs; today it is sometimes a groupby object. Assigning to either, or to an entry of `node_assignments`, raises an error that says what to do instead. On a `HivePlot`, that is `hp.set_partition(...)` to change the groups, or changing `hp.nodes` and calling `hp.build_hive_plot()` to change the nodes. On a `BaseHivePlot`, which has no groups, it is `place_nodes_on_axis(node_df=...)`.
- Editing the table from `node_placements` no longer moves points, because that table is made when you read it, too (about 0.01 seconds for an axis at 1 million nodes). Assigning a new table to it raises an error with the same advice.
- `Axis.set_node_placements` is removed. It was documented as internal; use `place_nodes_on_axis(node_df=...)`.
- `BaseHivePlot.add_nodes` raises an error if the columns don't match.
- `hp.set_axes_order([...], require_using_all_partition_names=False)` removes the axes of the groups you leave out, and spaces the rest evenly. Today those axes stay in the figure at their old angle, although `hp.axes_order` no longer lists them. By default, leaving out a group still raises an error that points to `hp.set_partition()`.

## Documentation changes

Besides the changelog, the build makes these four changes to the docs:

- **A note on adding data is added to the `HivePlot` class docstring.** It says to use `hp.nodes.add_nodes(new_nodes)` or `hp.edges.add_edges({tag: new_edges})`, then `hp.build_hive_plot()`. It also says that the lower-level methods from `BaseHivePlot` don't rebuild anything: `add_nodes`, `add_edges`, `add_axes`, `place_nodes_on_axis`, `add_edge_ids`, `add_edge_kwargs`, `add_edge_curves_between_axes`, `construct_curves` and `connect_axes`.
- **A note is added to the `Edges` class docstring.** It says: after adding, removing or reordering rows of `hp.edges.data`, call `hp.build_hive_plot()`. Until then the figure shows the old edges, and `hp.plot()` warns.
- **One notebook is fixed, `examples/hpm_from_variable_sweep.ipynb`.** Its "Drilling Down" section shows `value2_tier` on hover today only because of a leak. It will drill into `hpm_partition[0, 0]` instead of `hpm[0, 0]`: the same groups and sorting, from the matrix built after that column was added. The text will say why this is useful: hover shows each node's tier from the matrix's other partition.
- **The Dask notebook is corrected, `examples/creating_hive_plots_from_dask.ipynb`.** It says that other backends draw Dask data without edges, and that each axis loads its nodes into memory. Neither will be true.

## Out of scope

- Recomputing graph metrics when nodes or edges are added.
- A rebuild option on `add_nodes` or `add_edges`, or turning off inherited methods on `HivePlot`.
- Lazy polars tables (`LazyFrame`), and those of other libraries. The rule: any table already in memory works, and a lazy one works only if Hiveplotlib can keep it lazy through drawing, which today means Dask. Loading the whole table quietly would hide the cost, so the error names `.collect()` instead.
- Slow builds with string ids, which were a separate fix, already merged ([!53](https://gitlab.com/hiveplotlib/hiveplotlib/-/merge_requests/53)).
- Forcing Dask to hand back memory it has finished with. Leftovers from earlier `HivePlot`s level off instead of growing: at 2 million nodes a trial stopped at 1.1 GB after about 20 rebuilds, where today's code passed 1.5 GB and was still climbing.
- Dask nodes whose ids and positions don't fit in memory. That belongs to the datashader route spec, below.

## Build order

What this waited for has merged into the issue 53 branch: the workstream 3 fixes, pandas 3 (issue 68) and the smaller memory tests ([!58](https://gitlab.com/hiveplotlib/hiveplotlib/-/merge_requests/58)). Those tests (`tests/memory_limits_test.py`) compare the peak while drawing with what a `HivePlot` holds. A trial version stayed inside their limits, and their readings are refreshed as part of this build.

## With the datashader route spec

The unsigned [datashader route spec](datashader-route-at-scale.md) should be built after this one. It needed four changes to match, and its current draft has all of them:

- It says in-memory users keep a pandas `node_placements`, in its Outcome and in its third and fifth call shapes. That becomes "their own library".
- Its id-sorted lookup for in-memory nodes, built once at placement, is new memory on top of the amount above: about 12 bytes per node for integer ids, more for strings (calculated, assuming an axis and its repeat share one). It should say so.
- Its rule that a repeated id on Dask nodes raises when the node table is built should cover `add_nodes` too. From then on, that error comes from `hp.build_hive_plot()`, after the rows were added, so "after any error the nodes are as they were" stops holding for that one case.
- It no longer needs to say what Dask nodes do on other backends. The rule above covers nodes and edges, and is built here.

Its node table, in memory or on disk, replaces what this spec keeps for Dask nodes, about 28 GB per billion nodes, so that part should stay small.

## Failure modes

Named by Gary, 2026-12-29.

- **It shatters something.** Gary wants more than a promise that changing `hp.partition` is safe. Evidence so far, from a throwaway trial version:
    - No test, notebook or source file outside `hiveplot.py` uses `hp.partition`. One test reads `node_assignments`.
    - All 1,744 unit tests pass, after updating 14 whose expectation or setup this spec changes on purpose.
    - After each of reordering, collapsing and rotating axes, changing the partition and rebuilding, `hp.partition` had the same groups and sizes as today and the `to_json` export was identical, for pandas and polars. The build must keep this as a test, and compare whole group tables.
- **It changes the user API in a way that is ambiguous, unclear, or mattered to people.** A concern in principle; Gary isn't really worried about it here.
- **It fixes the wrong thing.** We are so close to the trees that we miss the forest, or we overcomplicate it.
- **It doesn't fit a broader, more sustainable design.**

## Open questions

- None.

## Sign-off

Only the user signs. A change to what this spec promises is a re-sign, recorded as a new line below. Lines here are never edited or removed.

```
Unsigned draft, 2026-12-29. Revised the same day after two cold reviews, again to hold no copy of the node columns, again after a third cold review, and again after Gary's read. Revised 2026-12-30: Dask draws with datashader only.
Signed 2026-12-31 by Gary.
Re-signed 2026-12-31 by Gary, after the plan reviews: edges are protected like nodes, so changed edges make `hp.plot()` warn and keep the old figure instead of raising an error when assigned; groups left out on purpose don't warn; `BaseHivePlot.add_nodes` requires matching columns; `Axis.set_node_placements` is removed; edge tags stop sharing one style after a reset; and the Dask notebook is corrected.
Re-signed 2027-01-01 by Gary, with the plan's acceptance: groups left out on purpose stay off a collapsed axis; styling by a new node column works without a rebuild; `HivePlotMatrix.plot()` warns too.
Re-signed 2027-01-01 by Gary: restyling one cell of a `from_tags` matrix still restyles the others, because every cell is the same `HivePlot`.
Re-signed 2027-01-01 by Gary: `set_axes_order(..., require_using_all_partition_names=False)` removes the axes of the groups left out.
```
