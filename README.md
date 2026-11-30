*This project has been created as part of the 42 curriculum by edsole-a.*

<div align="center">

<pre>
███████╗██╗     ██╗   ██╗        ██╗███╗   ██╗
██╔════╝██║     ╚██╗ ██╔╝        ██║████╗  ██║
█████╗  ██║      ╚████╔╝ █████╗  ██║██╔██╗ ██║
██╔══╝  ██║       ╚██╔╝  ╚════╝  ██║██║╚██╗██║
██║     ███████╗   ██║           ██║██║ ╚████║
╚═╝     ╚══════╝   ╚═╝           ╚═╝╚═╝  ╚═══╝
</pre>

**Multi-drone routing through capacity-constrained zone networks**

```text
          \  |  /                          \  |  /
          ────( o )────  ·  ·  ·  ·  ·  ·  ────( o )────
          /  |  \    start ─▶ ─▶ ─▶ goal   /  |  \
```

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![mypy](https://img.shields.io/badge/types-mypy%20checked-2A6DB2)
![flake8](https://img.shields.io/badge/style-flake8-4B8BBE)
![OOP](https://img.shields.io/badge/design-fully%20OOP-8A2BE2)
![No graph libs](https://img.shields.io/badge/graph%20libs-none-success)
![42](https://img.shields.io/badge/school-42-000000)
![Challenger](https://img.shields.io/badge/challenger-43%20turns-gold)



</div>

---

## Table of contents

1. [Description](#description)
2. [Instructions](#instructions)
3. [Map format](#map-format)
4. [Output format](#output-format)
5. [Example input and expected output](#example-input-and-expected-output)
6. [Algorithm explanation](#algorithm-explanation)
7. [Architecture](#architecture)
8. [Visual representation](#visual-representation)
9. [Error handling](#error-handling)
10. [Performance results](#performance-results)
11. [Project structure](#project-structure)
12. [Resources](#resources)

---

## Description

**Fly-in** routes a fleet of drones from a start zone to an end zone through a
network of connected zones, in as few simulation turns as possible.

The difficulty is that the network pushes back:

- zones have **types** (`normal`, `priority`, `restricted`, `blocked`) that change
  movement cost or forbid entry,
- zones have a **capacity** (`max_drones`), and connections have a
  **link capacity** (`max_link_capacity`),
- a drone heading into a `restricted` zone spends **two turns** in flight and
  **cannot wait on the connection**.

The program parses a map file, plans a conflict-free schedule, validates it
against every rule with an independent simulator, and prints one line per turn.

```mermaid
flowchart LR
    A[/"map file"/] --> B["MapParser"]
    B -->|"Network"| C["SpaceTimeScheduler"]
    C -->|"plan: list of turns"| D["Simulation (validator)"]
    D -->|"TurnResult per turn"| E["Renderer"]
    E --> F[/"stdout: one line per turn"/]
    B -. "ParseError" .-> X["main: Error message, exit 1"]
    D -. "SimulationError" .-> X
    C -. "NoPathError" .-> X
```

### Highlights

- **Planner and validator are separate.** The scheduler proposes a plan. The
  simulation judges it, and nothing is printed unless every turn is legal.
- **Space-time A\*.** Waiting is a first-class move, so strategic waiting and
  deadlock avoidance are part of the search.
- **Provable quality.** A lower bound on the number of turns is computed for
  every map. When the result matches it, the schedule is optimal.
- **Strict input handling.** Every malformed map gives a clear message with the
  line number and the cause. There are no tracebacks.
- **Type safe and object oriented.** Fully typed, `flake8` and `mypy` clean, and
  no graph libraries.

---

## Instructions

### Requirements

- Python **3.10 or later**
- [Poetry](https://python-poetry.org/) (installed automatically by `make install`
  if missing)
- A terminal with ANSI color support for the colored output

### Install and run

```bash
make install                              	 # install dependencies
make run MAP=maps/easy/01_linear_path.txt 	 # run on a map
make visual MAP=maps/own/own_maze.txt     	 # per-turn visual mode
make debug MAP=maps/easy/02_simple_fork.txt  # run under pdb
make bench								  	 # run all maps
make lint                                 	 # flake8 + mypy
make lint-strict                          	 # flake8 + mypy --strict (optional)
make clean                                	 # remove caches
```

Without `make`:

```bash
python3 fly_in.py [OPTIONS] <map_file>
```

### Options

| Flag | Effect |
|---|---|
| *(none)* | Prints one line per turn, in the graded format. Colors are used only when stdout is a terminal. |
| `--visual` | Prints a map legend, then for every turn the turn line followed by the zones that hold drones and the drones in flight. Always colored. |
| `--no-color` | Disables all ANSI colors. The `NO_COLOR` environment variable has the same effect. |
| `--capacity-info` | After each turn line, prints zone occupancy (`Y/Z drones`) and connection usage (`Y/Z capacity used`). |
| `--stats` | Prints the secondary metrics (turns, drones moved per turn, average turns per drone, total path cost) to **stderr**. |

Flags can be combined and placed in any position. Normal output goes to
**stdout**. Errors and statistics go to **stderr**, so a pipe or a checker only
sees the turn lines.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Runtime error (bad map, no path, invalid plan, unexpected error) |
| `2` | Usage error (missing or extra arguments, unknown flag) |

---

## Map format

```text
nb_drones: 5

start_hub: hub 0 0 [color=green]
end_hub: goal 10 10 [color=yellow]
hub: roof1 3 4 [zone=restricted color=red]
hub: roof2 6 2 [zone=normal color=blue]
hub: corridorA 4 3 [zone=priority color=green max_drones=2]
hub: tunnelB 7 4 [zone=normal color=red]
hub: obstacleX 5 5 [zone=blocked color=gray]
connection: hub-roof1
connection: hub-corridorA
connection: roof1-roof2
connection: roof2-goal
connection: corridorA-tunnelB [max_link_capacity=2]
connection: tunnelB-goal
```

- `nb_drones: <positive integer>` must be the **first** meaningful line.
- Exactly one `start_hub:` and one `end_hub:`. Any number of `hub:` lines.
- `<name> <x> <y>`: unique name (no dashes, no spaces) and integer coordinates
  (negative values are allowed).
- `connection: <zone1>-<zone2>` links two **previously defined** zones. It is
  bidirectional, and `a-b` and `b-a` count as duplicates.
- Metadata goes in one `[...]` block, as `key=value` pairs in any order.
- `#` starts a comment, which can be a whole line or the end of a line.

### Zone metadata

| Key | Values | Default | Meaning |
|---|---|---|---|
| `zone` | `normal`, `blocked`, `restricted`, `priority` | `normal` | Movement rules, see below |
| `color` | any single word | none | Used by the renderer |
| `max_drones` | positive integer | `1` | Drones allowed in the zone at once (ignored on start and end) |

### Connection metadata

| Key | Values | Default | Meaning |
|---|---|---|---|
| `max_link_capacity` | positive integer | `1` | Drones allowed to traverse the connection in the same turn |

### Zone types

| Type | Entry cost | Behavior |
|---|---|---|
| `normal` | 1 turn | Standard zone |
| `priority` | 1 turn | Same cost as normal, **preferred** when routes tie on turns |
| `restricted` | 2 turns | The drone is in flight for one turn and **must** land on the next |
| `blocked` | n/a | Cannot be entered. Connections to it are kept but never used |

### Movement and capacity rules

- A zone holds at most `max_drones` drones at the end of a turn. The **start**
  and **end** zones are unlimited.
- A drone leaving a zone frees its place **in the same turn**.
- A connection carries at most `max_link_capacity` drones per turn, and drones
  crossing in opposite directions both count.
- A restricted crossing occupies the connection for **both** turns. The
  destination must have room at the moment of arrival.

---

## Output format

One line per simulation turn. Each line lists the drones that moved, separated
by spaces:

| Token | Meaning |
|---|---|
| `D<id>-<zone>` | The drone arrived in `<zone>` this turn |
| `D<id>-<zoneA>-<zoneB>` | The drone is in flight on the connection toward a restricted zone |

Drones that do not move are omitted. Delivered drones are no longer listed. The
simulation ends, and output stops, when every drone has reached the end zone.

---

## Example input and expected output

### Plain mode

`example.txt`:

```text
nb_drones: 2
start_hub: start 0 0 [color=green]
hub: waypoint 1 0 [color=blue]
end_hub: goal 2 0 [color=yellow]
connection: start-waypoint
connection: waypoint-goal
```

```console
$ ./fly_in.py example.txt
D1-waypoint
D1-goal D2-waypoint
D2-goal
```

Three turns is the proven optimum here: the second drone can only enter
`waypoint` on the turn the first one leaves it.

### Restricted zone

`restricted.txt`:

```text
nb_drones: 3
start_hub: s 0 0
end_hub: e 9 9
hub: r 1 1 [zone=restricted color=red]
connection: s-r
connection: r-e
```

```console
$ ./fly_in.py restricted.txt
D1-s-r
D1-r
D1-e D2-s-r
D2-r
D2-e D3-s-r
D3-r
D3-e
```

`D1-s-r` means the drone is on the connection `s-r` (turn 1 of 2). `D1-r`
is its arrival. The connection can only start a new crossing every two turns
because the link capacity is 1.

### Capacity information (`--capacity-info`)

```console
$ ./fly_in.py --capacity-info example.txt
D1-waypoint
  Zone start: 1/unlimited drones
  Zone waypoint: 1/1 drones
  Connection start-waypoint: 1/1 capacity used
D1-goal D2-waypoint
  Zone waypoint: 1/1 drones
  Zone goal: 1/unlimited drones
  Connection waypoint-goal: 1/1 capacity used
  Connection start-waypoint: 1/1 capacity used
D2-goal
  Zone goal: 2/unlimited drones
  Connection waypoint-goal: 1/1 capacity used
```

### Visual mode (`--visual`)

```console
$ ./fly_in.py --visual example.txt
Map
  start     normal, start
  waypoint  normal
  goal      normal, end

Turn 1
  D1-waypoint
    start    [1]: D2
    waypoint [1/1]: D1

Turn 2
  D1-goal D2-waypoint
    waypoint [1/1]: D2
    goal     [1]: D1
...
```

<!-- Add a screenshot of the colored output here, for example:
![visual mode](docs/visual.png) -->

---

## Algorithm explanation

### 1. Overview

The problem is a **multi-agent pathfinding** problem with capacities. Planning
every drone at once is expensive, so the scheduler uses **prioritized
planning**: drones are planned one after another, and each finished route is
recorded in a **reservation table** that the following drones must respect.

### 2. Single-drone shortest path (`Pathfinder`)

Dijkstra with a binary heap (`heapq`, a generic priority queue and not a graph
library). The cost of a path is a tuple `(turns, non-priority zones entered)`.
Tuples compare left to right, so **turns always decide first**, and priority
zones only break ties between equally fast routes.

The pathfinder ignores all other drones. The scheduler uses it for three things:

- the **baseline cost**, which gives the time horizon,
- the **distance to the end** from every zone (the same search run backwards,
  charging the entry cost of the zone being entered), used as an A\* heuristic,
- detecting unreachable maps, which raises `NoPathError`.

### 3. Space-time search (`SpaceTimeScheduler`)

A drone's position is a pair **(zone, turn)**. The map becomes a larger graph
with one copy of every zone per turn:

```mermaid
flowchart LR
    A["(a, t)"] -- "wait" --> B["(a, t+1)"]
    A -- "move, cost 1" --> C["(b, t+1)"]
    A -- "move, cost 2 (restricted)" --> D["(r, t+2)"]
```

- **Waiting** is a normal edge, so waiting is part of the search itself.
- Other drones appear as **blocked edges**: a full zone at a given turn, or a
  full link at a given turn.
- Each drone gets its **earliest-arrival** route with A\*. The heuristic is the
  congestion-free distance, which never overestimates.
- A move departs at turn `t + 1`. A restricted move arrives at `t + 2`, holds the
  link on **both** turns, and needs its destination free **at arrival only**.

| | Normal / priority (cost 1) | Restricted (cost 2) |
|---|---|---|
| Departure turn | `t + 1` | `t + 1` |
| Arrival turn | `t + 1` | `t + 2` |
| Link reserved at | `t + 1` | `t + 1` and `t + 2` |
| Destination must be free at | `t + 1` | `t + 2` |
| Token on departure turn | `D1-zone` | `D1-zoneA-zoneB` |

### 4. Reservation table

Two sparse dictionaries: zone occupancy per `(zone, turn)` and link usage per
`(connection, turn)`. Zone occupancy follows the same rule as the simulation:
the count is the occupancy **after** the turn, and a zone is reserved from the
arrival turn **up to, but not including, the turn the drone leaves**. That is
what allows a drone to enter a zone on the very turn another one leaves it.

### 5. Tie-breaking and restarts

Prioritized planning is greedy, so the order of equally fast choices matters.
The scheduler runs several **modes** and keeps the shortest plan:

- 3 fixed modes (priority zones first, fewest waits first, most waits first),
- up to 40 restarts with a deterministic pseudo-random weight per zone
  (`zlib.crc32`, which is stable across runs, unlike `hash`).

A time budget stops new restarts after a few seconds. The best valid plan found
so far is always kept.

### 6. Lower bound and early exit

Drones can leave the start at a rate of at most the total capacity of the links
leaving it, and arrive at a rate of at most the total capacity of the links
entering the end. With `rate` the smaller of the two:

```
turns >= ceil(drones / rate) + shortest_cost - 1
```

If a plan reaches this bound, it is **provably optimal** and the search stops.
On the challenger map the start and the end each have a single capacity-1 link,
so the bound is `25 + 19 - 1 = 43`, which is exactly the number of turns found.

### 7. The simulator (validation)

`Simulation` replays the plan **turn by turn and validates the whole turn before
changing anything**:

1. per-move checks (drone exists, is idle, connection fits, destination is not
   blocked, no drone moves twice),
2. zone capacity, computed as occupancy **after** the turn (stay + arrive - leave),
3. link capacity, counting new departures and drones finishing a crossing, so a
   swap across a capacity-1 link is rejected,
4. only then are the drones updated and the output line built.

A rejected turn leaves the simulation untouched, and an empty turn with nothing
in flight raises a deadlock error. Any scheduler bug therefore shows up as a
`SimulationError`, and no invalid plan can ever reach the output.

### 8. Why the time horizon is enough

Drone `k + 1` can wait at the unlimited start zone until all earlier drones are
delivered, then follow the shortest path through an empty table. So the
horizon `drones x shortest_cost` always contains a valid schedule.

### 9. Complexity

| Part | Cost |
|---|---|
| Parser | O(lines) |
| Dijkstra | O((V + E) log V) |
| One drone, space-time A\* | about O(V * H * degree * log(V * H)), with `H <= drones * cost` |
| Whole scheduler | the above times drones times the number of modes (early exit on the lower bound) |
| Reservation table memory | one entry per occupied zone-turn and link-turn |
| Simulation | O(drones + moves) per turn |

Paths are **not recalculated per turn**. The baseline path and the distance map
are computed once per run and reused by every search.

### 10. Design decisions

- **Priority zones** break ties on turn count. They never make a slower route
  win.
- **Connection names** in the output follow the order written in the map file.
- **Self-loop connections** are rejected by the parser.
- **`max_drones` on start and end** is ignored, as the subject specifies.
- **Costs** are 1 or 2 only (the subject defines nothing else).

### 11. Limitations

- Prioritized planning is **not guaranteed globally optimal**. The restarts
  reduce the gap and the lower bound tells you when there is none.
- The lower bound ignores zone capacities, so it can be loose on maps with inner
  bottlenecks.
- A cost other than 1 or 2 would need changes in the drone transit state, the
  simulator accounting, and the scheduler's link reservation.

---

## Architecture

```mermaid
classDiagram
    class Zone {
        +str name
        +int x
        +int y
        +ZoneType zone_type
        +str color
        +int max_drones
        +ZoneRole role
        +entry_cost() int
        +is_passable() bool
        +capacity() int
    }
    class Connection {
        +Zone zone_1
        +Zone zone_2
        +int max_link_capacity
        +other(zone) Zone
        +name() str
    }
    class Network {
        +int nb_drones
        +add_zone(zone)
        +add_connection(connection)
        +get_zone(name) Zone
        +neighbors(zone) list
        +start() Zone
        +end() Zone
    }
    class MapParser {
        +parse(path) Network
    }
    class Pathfinder {
        +find_path(start, end) Path
        +distances_to(end) dict
    }
    class ReservationTable {
        +zone_free(zone, turn) bool
        +link_free(link, turn) bool
        +reserve_zone(zone, turn)
        +reserve_link(link, turn)
    }
    class SpaceTimeScheduler {
        +plan(simulation) list
    }
    class Simulation {
        +step(moves) TurnResult
        +run(plan) list
        +finished() bool
    }
    class Drone {
        +int id
        +idle() bool
        +in_transit() bool
        +delivered() bool
    }
    class Move {
        +Drone drone
        +Zone destination
        +Connection connection
        +cost() int
    }
    class Renderer {
        +line(result) str
        +frame(result) str
        +legend() str
        +capacity_lines(result) list
    }
    Network o-- Zone
    Network o-- Connection
    Connection --> Zone
    MapParser ..> Network : builds
    Pathfinder --> Network
    SpaceTimeScheduler --> Pathfinder
    SpaceTimeScheduler --> ReservationTable
    SpaceTimeScheduler ..> Move : produces
    Simulation --> Network
    Simulation o-- Drone
    Simulation ..> Move : validates
    Move --> Drone
    Renderer --> Network
    Renderer ..> Simulation : reads TurnResult
```

### Drone lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle: spawned at the start zone
    Idle --> Idle: normal or priority move (1 turn)
    Idle --> InTransit: restricted move departs
    InTransit --> Idle: forced arrival next turn
    Idle --> Delivered: lands in the end zone
    InTransit --> Delivered: arrives in the end zone
    Delivered --> [*]
```

### One run, end to end

```mermaid
sequenceDiagram
    participant M as main
    participant P as MapParser
    participant S as SpaceTimeScheduler
    participant V as Simulation
    participant R as Renderer
    M->>P: parse(path)
    P-->>M: Network
    M->>S: plan(simulation)
    S-->>M: plan (list of turns of Moves)
    M->>V: run(plan)
    loop every turn
        V->>V: validate the whole turn
        V->>V: apply moves
        V-->>M: TurnResult
    end
    M->>R: print lines or frames
```

### Error hierarchy

```mermaid
classDiagram
    Exception <|-- FlyInError
    FlyInError <|-- ParseError
    FlyInError <|-- NetworkError
    FlyInError <|-- NoPathError
    FlyInError <|-- SimulationError
```

`main` catches `FlyInError` once, prints `Error: <message>` to stderr, and exits
with code 1. A last-resort handler makes sure a bug can never produce a raw
traceback.

---

## Visual representation

The program gives visual feedback in the terminal, in two modes.

**Colored lines (default, on a terminal).** Every token is painted with the
color of the zone it points to. In-flight tokens use the color of the restricted
zone being crossed.

**`--visual`.** For every turn it shows:

- a **legend** of all zones (colored name, type, capacity, start and end roles),
- the exact turn line,
- every zone that currently holds drones, with its **load/capacity** (`2/3`),
- the drones **in flight** on restricted connections.

How the colors work:

- Any single-word color from the map file is accepted. Common names have a fixed
  ANSI color, and an unknown name gets a **stable** color derived from the name.
- Start and end zones are drawn in **bold**.
- Colors switch off automatically when output is redirected, and with
  `--no-color` or `NO_COLOR`.

Why it helps: a reader can see which zones are crowded, where a drone is
waiting, and how restricted crossings span two turns. The `--capacity-info`
flag adds the exact numbers the validator checked.

---

## Error handling

Every failure ends with a single `Error:` line on stderr, a non-zero exit code,
and no traceback.

| Case | Message |
|---|---|
| Missing or misplaced `nb_drones` | `Error: line 1: nb_drones must be the first line` |
| Empty file | `Error: file contains no nb_drones` |
| Invalid zone type | `Error: line 4: invalid zone type 'fast', expected one of: normal, blocked, restricted, priority` |
| Non-positive capacity | `Error: line 4: max_drones must be a positive integer, got '0'` |
| Unclosed metadata | `Error: line 4: unclosed '[' in metadata` |
| Duplicate zone | `Error: line 5: duplicate zone name: 'a'` |
| Duplicate connection (`a-b`, `b-a`) | `Error: line 5: duplicate connection 'b-a'` |
| Unknown zone in a connection | `Error: line 6: unknown zone name: 'z'` |
| Missing start or end | `Error: network has no start zone` |
| Disconnected or blocked map | `Error: no path from 's' to 'e'` |

---

## Performance results

All official maps are solved **at or under their reference target**. Every
run is also validated by the simulator.

| Map | Drones | Target | Result | |
|---|---|---|---|---|
| Linear path | 2 | ≤ 6 | **4** | ✅ |
| Simple fork | 4 | ≤ 8 | **4** | ✅ |
| Basic capacity | 4 | ≤ 6 | **4** | ✅ |
| Dead end trap | 5 | ≤ 12 | **8** | ✅ |
| Circular loop | 6 | ≤ 15 | **15** | ✅ |
| Priority puzzle | 5 | ≤ 12 | **7** | ✅ |
| Maze nightmare | 8 | ≤ 30 | **13** | ✅ |
| Capacity hell | 12 | ≤ 35 | **16** | ✅ |
| Ultimate challenge | 15 | ≤ 45 | **26** | ✅ |
| **The Impossible Dream** (challenger) | 25 | record 45 | **43** | 🏆 |

On the challenger map the start and the end each have a single capacity-1
connection, so no schedule can finish before turn 43. The result matches that
lower bound exactly.

Every map solves in under two seconds, including the Poetry start-up.

---

## Project structure

```text
.
├── fly_in.py               # entry point (Cli class)
├── errors.py               # exception hierarchy
├── zone.py                 # ZoneType, ZoneRole, Zone, Connection
├── network.py              # the graph
├── map_parser.py           # text file to Network, with validation
├── drone.py                # drone state
├── move.py                 # one planned move
├── path.py                 # an ordered route and its cost
├── pathfinder.py           # Dijkstra and distance map
├── reservation.py          # zone and link reservations per turn
├── space_time_scheduler.py # the planner
├── simulation.py           # rule enforcement and execution
├── renderer.py             # colors, visual mode, capacity info
├── maps/                   # official and custom maps
├── Makefile                # install, run, debug, clean, lint
├── pyproject.toml          # dependencies and mypy configuration
└── README.md
```

---

## Resources

### References

- Dijkstra's shortest path algorithm: https://learngraphtheory.org/articles/dijkstras-algorithm.html#core-idea
- David Silver, *Cooperative Pathfinding* (AIIDE 2005), the basis of
  planning in a space-time graph with a reservation table.
- Tetrotibo: https://tetrotibo.itch.io/flyinsarcade
- Python documentation: [`heapq`](https://docs.python.org/3/library/heapq.html),
  [`dataclasses`](https://docs.python.org/3/library/dataclasses.html),
  [`typing`](https://docs.python.org/3/library/typing.html),
  [`abc`](https://docs.python.org/3/library/abc.html).
- Additional heapq: https://www.geeksforgeeks.org/python/heap-queue-or-heapq-in-python/

- [flake8](https://flake8.pycqa.org/) and [mypy](https://mypy.readthedocs.io/)
  documentation.
- Mermaid diagrams: <https://mermaid.js.org/>

### How AI was used

- **Design discussion.** An AI assistant was used to discuss the
  architecture, the rules of the subject, and the space-time scheduling approach.
- **Code review.** It was used to review code
- **Tests.** It helped generate pytest cases and edge-case maps. The test suite
  is kept out of this repository.
- **Documentation.** It helped structure this README.

Everything submitted was read, tested, and can be explained by me. The
algorithm, the rules, and the design decisions above were verified against the
subject and against the validator.

---

<div align="center">

*Made at 42. Zero graph libraries, one very stubborn bottleneck.*

</div>