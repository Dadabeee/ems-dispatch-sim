# ems-dispatch-sim

A comparison, offline and educational, of Dijkstra with A* for shortest paths that are static and for selecting an
ambulance in order of priority. Both searches now return routes of minimum cost that are verified independently. A
dispatch decision is what the project models, not an emergency service that works.

## Running and reproducing

Python 3.12 or a newer version is needed. Only the standard library is used by the runtime, the demo, the benchmark and
the tests, so installing packages is not required. From the root of the repository:

```sh
python -m unittest discover -s tests -v
python demo.py --seed 2026 --output artifacts/demo.json
python performance_tester.py --seed 2026 --trials 9 --queries 100 --repeats 3 --side 8 --output artifacts/benchmark
```

The demo prints counts of dispatches that were verified and writes each vehicle that was selected, its route, its cost
and the order of priority. For each algorithm, it checks 100 requests that are bundled and 12 requests that are
generated against an oracle that is independent, Bellman-Ford on the list of edges, and this includes selecting the
vehicle with the minimum cost. The demo that is generated has 36 nodes and 60 edges that are undirected.
[Recorded demo](examples/demo.json) is deterministic when the seed is fixed and the input files are unchanged, and
timestamps and timings are excluded on purpose. Tests also compare its bytes under different seeds for hashing in
Python and from another working directory.

To use the workflow for the console that was there originally:

```sh
python dijkstra_dispatcher.py
python astar_dispatcher.py
```

These load their inputs relative to the directory of the source and write a CSV log, explicitly, to
`artifacts/dispatch.csv`. A dispatcher used programmatically can pass `verbose=False, log_file=None` to turn off output
to the console and the log. Errors while logging propagate instead of quietly changing where output goes. Paths for the
output of the demo and the benchmark are relative to the directory that calls them. Files generated under `artifacts/`
are ignored.

[CI](.github/workflows/ci.yml) runs the tests, the demo and a small benchmark with a seed, on Ubuntu and Windows with
Python 3.12. Correctness is verified, the outputs are uploaded, and no threshold on timing is set.

## The model and the contracts for input

The fixtures that are bundled, unchanged, contain seven locations and three ambulances, along with 100 requests and 20 types of call.
`Data/location_network.csv` has 42 rows, which include both orientations of each of the 21 distinct pairs of locations.
Every row creates an edge in both directions. Rows that are reversed often carry different weights, so they stay as
alternatives in parallel: 42 input edges that are undirected and 84 entries of adjacency. This keeps the semantics of
the existing undirected multigraph, and the two orientations do not stand for roads that are one-way.

| Input | Required CSV columns |
| --- | --- |
| `Data/location_network.csv` | `Start,End,Distance,Travel Time,Traffic Delay` |
| `Data/ambulance.csv` | `Ambulance Number,Staging Location` |
| `Data/calls.csv` | `Call ID,Location,Call Type` |
| `Data/call_priority.csv` | `Call Type,Priority` |

The cost of a route is `Travel Time + Traffic Delay`, read as minutes in the model. `Distance` is validated but plays
no part in choosing a route, and its physical unit was not recorded. Costs have to be numbers that are finite and not
negative. Edges with zero cost and edges in parallel are allowed. Rows that are malformed, headers that are missing or
duplicated, identifiers that are duplicated, types of call or locations that are unknown, weights that are negative or
not finite, and overflow in arithmetic are rejected. Extra columns in the CSV are allowed. Where these fixtures came
from, how they were collected and whether they are valid in the real world were not recorded, so treat them as
examples for education.

Numbers of priority that are lower are processed first, and priorities that are equal keep the order of the input. The
ambulance that is available and has the least cost of route is selected, and the order of the fleet breaks ties when
costs are equal. After every dispatch that is recorded, it goes straight back to its location for staging and is
available again. Requests are decisions that are independent, not incidents happening at the same time. Traffic in the
model is static, and there is no duration of service, no arrivals, no constraints on capacity, no selection of a
hospital and no live data about geography.

`route(start, end)` returns `(path, cost)`. A node that is known, routed to itself, returns `([node], 0.0)`, and a
destination that is known but cannot be reached returns `(None, math.inf)`. Endpoints that are unknown raise
`ValueError`, and this includes routes from an unknown node to itself. Costs of routes or priorities of search that
cannot be represented raise `OverflowError` instead of being labelled unreachable. Costs use floats in Python rather
than exact arithmetic on decimals, and verification compares within a tolerance of `1e-10` absolute and `1e-12`
relative.

## Correctness of the search and assumptions about the heuristic

The search on a heap that both share is in `routing.py`. Dijkstra supplies `h=0`, and A* supplies a lower bound that is
consistent and specific to the goal. Whenever the cost of a path strictly improves, a fresh priority is pushed, and
entries in the heap that have been superseded are skipped. The engine that is shared avoids bookkeeping for dispatch
and search that is duplicated, and comparing the two algorithms is not by itself an oracle for correctness.

For coordinates `p`, let `d(u,v)` be the distance in Manhattan terms, and choose:

```text
alpha = min(cost(u,v) / d(u,v)) over edges with d(u,v) > 0
h(u,goal) = alpha * d(u,goal)
```

If there are no such edges, `alpha=0` is used. For every edge, `alpha*d(u,v) <= cost(u,v)`. From the triangle
inequality, `h(u) <= cost(u,v) + h(v)`, and with `h(goal)=0` this is a lower bound that is consistent and admissible.
Edges whose coordinates coincide satisfy the same inequality, since the estimates at their endpoints are equal. An edge
with zero cost and a positive span forces `alpha=0`.

A scale that is positive is rounded down by the implementation, which also bounds the extent of the coordinates and
checks the inequalities of consistency in actual floating point for every entry of adjacency and for each goal. If a
bound that is computed is unsafe, the search falls back to `h=0`. Coordinates that are supplied have to cover every
node and have components that are finite and an overall span that is finite. These safeguards matter because a proof in
mathematics over the real numbers does not remove the hazards of rounding in floating point.

The network that is bundled has no coordinates from geography. Its default coordinates are a grid that is deterministic
and assigned to the names of locations once sorted, which gives a bound that is valid but weak and artificial, not a
distance from geography. Networks that are generated use their actual coordinates on a synthetic grid, edges along the
cardinal directions, and costs in quarter minutes with a seed. Neither example is a network of real roads.

For every change to the graph between queries, use `RoadNetwork.add_node` and `add_edge`. Their counter of revisions
invalidates coordinates that are cached and bounds for goals, and a node that is newly added needs a coordinate that is
supplied if a custom map was used. Editing the public `graph` or `nodes`, cached coordinates or the values of supplied
coordinates directly is not supported. Do not change a network while a query is running. Bounds for goals are cached
within a dispatcher, which needs up to `O(V^2)` of extra storage across all the distinct goals, and building them and
checking consistency on edges add cost for preprocessing.

### Evidence that is independent

Among the 18 methods of unittest are these checks that are substantive:

- Counterexamples worked by hand, in which the old A* returned a cost of 5 instead of 3 after a priority in the open
  set improved, and a cost of 5 instead of 2 with a heuristic that overestimates.
- Enumeration that is exhaustive of simple paths for each ordered pair in five graphs of six nodes with seeds, and
  Bellman-Ford run synchronously over the original lists of edges for every pair in eight graphs of nine nodes with
  seeds and for all 49 pairs that are bundled.
- Endpoints of the path that is returned, simplicity, edges that exist, the cost summed up, and agreement with the
  optimum that is independent; rows in parallel or reversed, cycles of zero cost, self-loops, nodes that are isolated
  and queries that cannot be reached.
- Consistency of the heuristic in native floats, coordinates that are invalid, collapsed or extreme, changes of
  revision of the graph, weights that are invalid and overflow of cost.
- Ordering by priority and FIFO, ties between vehicles that are stable, behaviour of availability and reset, validation
  of CSV, failure of the log that is explicit, bytes of the demo that are deterministic, and rejection by the benchmark
  of results that were corrupted on purpose.

The algorithms used as reference consume the original list of edges rather than the adjacency used in production or the
code of the search on the heap. The benchmark validates every route that is returned in every repetition and trial that
is measured, outside the section that is timed. Costs that are generated are multiples of a quarter that are exact in
binary, while costs in decimal that are bundled are compared with the tolerance on floats that is stated.

## Benchmark that was recorded

[Raw trials](examples/benchmark/trials.csv) and the [summary, settings and environment](examples/benchmark/report.json)
were recorded on 2026-09-29. The environment was Python 3.12.10 (MSC v.1943, 64-bit) on Windows 11 build 26100, an Intel Core i7-7700 running at
3.60 GHz and eight processors that are logical. `perf_counter` used QueryPerformanceCounter, whose resolution was
reported as 100 ns. This machine is shared and was not isolated for performance.

2026 is the seed. For each graph, every algorithm has nine trials that are measured, after one batch of warmup that is
excluded. A trial creates a dispatcher that is fresh and runs the same 100 queries of source and destination with a
seed three times. Across trials, the order of the algorithms alternates. The benchmark that is generated is a grid of
8x8, with 64 nodes and 112 edges that are undirected. All 10,800 routes returned that were measured were verified.

Timings include construction of the dispatcher, setup of coordinates and scale for A*, checks of consistency for a goal
on first use, bounds for goals that are cached on later queries, the search and counters for routing. They exclude
generation of inputs, of the graph and of the oracle, verification of correctness, I/O for CSV and JSON, and output to
the console. The workload mixes setup with queries that are repeated, so it does not measure the latency of a single
route that is purely cold or purely warm. It differs from the workflow of the demo for selecting an ambulance, which
can route from several vehicles for one request.

| Min–max (ms) | Q1–Q3 (ms) | Median batch (ms) | Algorithm | Graph |
| --- | --- | --- | --- | --- |
| 10.386–21.100 | 11.876–17.983 | 13.726 | Dijkstra | Bundled, 7 nodes |
| 8.735–21.666 | 12.153–15.901 | 14.052 | A* | Bundled, 7 nodes |
| 41.007–89.975 | 43.650–59.293 | 47.348 | Dijkstra | Generated, 64 nodes |
| 43.524–77.358 | 44.208–67.663 | 47.912 | A* | Generated, 64 nodes |

Quartiles are computed with the inclusive method of Python. The ranges overlap to a large degree. These observations
support no ranking of speed in general, no cutoff on the number of nodes, no claim about latency of emergency response
and no claim of statistical significance. Timing again will change the numbers, so keep the raw trials and the actual
environment when variants are compared. Generation of graphs and queries with a seed, and outcomes that are verified,
can be reproduced, but durations of wall-clock time cannot.

The earlier conclusion that “Dijkstra is 16% faster”, and the recommendations below 12 ms or about the real world, were
removed, because the implementation before had defects of correctness, no environment or raw trials that were recorded,
and an estimate of the number of bundled nodes that was wrong. Those numbers are not a baseline that is valid for the
search once corrected.

Limits in the CLI of the benchmark bound the work: 3 to 15 trials, 1 to 500 queries, 1 to 10 repetitions, sides of the
grid from 2 to 15, a seed that is an unsigned 32-bit value, and an extra cap on the budget of operations.
`expansions` counts nodes that are not the goal and are expanded across the batch, and `seconds` is the duration of the
whole batch. The function for compatibility, `run_performance_test`, instead returns totals of routing for dispatches
that are bundled, so do not mix that metric with the timings of batches from the CLI.

Both outputs that were recorded include values of SHA-256 for the four files of input, taken after the UTF-8 BOM is
removed and newlines are normalized to LF, so checkouts on Windows and Linux reconcile. They match the original inputs
in Git, which are unchanged. `Data/ambulance_call_log.csv` is a log that was generated by legacy code and is excluded
from the inputs and from new evidence.

## Layout and references

Validated fixtures are defined by `data_structures.py` and `data_loader.py`; selection by priority and of vehicles, and
logging, belong to `dispatcher.py`; the two wrappers for dispatchers choose the heuristic; and search belongs to
`routing.py`. `experiments.py` supplies fixtures with seeds that are bounded, the oracle that is independent, and
provenance; `demo.py` records dispatches that are verified; `performance_tester.py` records trials of timing that are
verified; and `tests/` checks the contracts of these.

Foundational work is cited here: the 1968 paper by [Hart, Nilsson and Raphael on the heuristic determination of minimum-cost paths](https://doi.org/10.1109/TSSC.1968.300136), and
the 1959 note by [Dijkstra on two problems in connexion with graphs](https://doi.org/10.1007/BF01386390).
The argument about the heuristic above specializes the principles of their search to the model of a static graph with
nonnegative costs in this implementation.
