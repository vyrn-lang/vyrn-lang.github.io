# Graphs and linked data

Find the shortest path through a graph or a maze, put tasks in order, and store values that refer to each other.

## The shortest path

A `Graph` holds places and the links between them. A link leads both ways:

```vyrn
import { print } from "std/io"
import { Graph } from "std/graph"

fn main() -> Int64 {
    let mut roads: Graph<String> = Graph.new()
    roads.connect("Kyiv", "Lviv", 540.0)
    roads.connect("Kyiv", "Odesa", 475.0)
    roads.connect("Lviv", "Krakow", 330.0)
    roads.connect("Lviv", "Odesa", 795.0)
    if let Some(path) = roads.shortestPath("Odesa", "Krakow") {
        print("\{String.join(path.places, " > ")}, \{path.cost} km")
    }
    return 0
}
```

Built output:

```
Odesa > Lviv > Krakow, 1125.0 km
```

1. `Graph<String>` A place can be of any type that a map takes as a key.
2. `roads.connect("Kyiv", "Lviv"` Adds a link and its cost, and each place that is new.
3. `roads.shortestPath(` The path with the lowest sum of costs, or `None` if no links lead there.

The cost of a link is 1.0 if the call leaves it out. The shortest path is then the one with the fewest links.

`roads.distances("Odesa")` is a map with the cost to each place that can be reached.

`roads.connectedGroups()` and `roads.minimumSpanningTree()` answer questions about the whole graph.

## Search with a condition

`nearest` goes to the closest place that meets a condition.

`filterLinks` and `filterPlaces` give a smaller graph, and every search works on it:

```vyrn
import { print } from "std/io"
import { Set } from "std/collections/set"
import { Graph } from "std/graph"

fn main() -> Int64 {
    let mut roads: Graph<String> = Graph.new()
    roads.connect("Kyiv", "Lviv", 540.0)
    roads.connect("Kyiv", "Odesa", 475.0)
    roads.connect("Lviv", "Krakow", 330.0)
    roads.connect("Lviv", "Odesa", 795.0)
    let ports: Set<String> = ["Odesa", "Gdansk"]
    if let Some(path) = roads.nearest("Krakow", city -> ports.has(city)) {
        print(String.join(path.places, " > "))
    }
    let short = roads.filterLinks(road -> road.cost < 600.0)
    if let Some(path) = short.shortestPath("Odesa", "Krakow") {
        print(String.join(path.places, " > "))
    }
    let around = roads.filterPlaces(city -> city != "Lviv")
    print(String.join(around.breadthFirst("Odesa"), " > "))
    return 0
}
```

Built output:

```
Krakow > Lviv > Odesa
Odesa > Kyiv > Lviv > Krakow
Odesa > Kyiv
```

1. `roads.nearest(` The path to the closest city that has a port.
2. `roads.filterLinks(` A graph with the short roads only.
3. `roads.filterPlaces(` A graph without Lviv and its roads.

## What comes first

The links of a `DirectedGraph` lead one way. `acyclic` checks that no places lead to each other in a circle, and only such a graph has an order:

```vyrn
import { print } from "std/io"
import { DirectedGraph } from "std/graph"

fn main() -> Int64 {
    let mut tasks: DirectedGraph<String> = DirectedGraph.new()
    tasks.connect("plan", "walls", 2.0)
    tasks.connect("walls", "roof", 5.0)
    tasks.connect("plan", "garden", 2.0)
    tasks.connect("garden", "move in", 1.0)
    tasks.connect("roof", "move in", 3.0)
    match tasks.acyclic() {
        Ok(plan) => {
            print(String.join(plan.topologicalOrder(), ", "))
            if let Some(path) = plan.longestPath("plan", "move in") {
                print("\{path.cost} days: \{String.join(path.places, ", ")}")
            }
        },
        Err(circle) => print("no order: \{circle}"),
    }
    return 0
}
```

Built output:

```
plan, walls, garden, roof, move in
10.0 days: plan, walls, roof, move in
```

1. `tasks.connect("plan", "walls", 2.0)` Walls come after the plan, which takes 2 days.
2. `tasks.acyclic()` An `AcyclicGraph`, or one circle, such as `a -> b -> a`.
3. `plan.topologicalOrder()` Each place before the places it leads to.
4. `plan.longestPath(` The tasks that decide how long the whole work takes.

## A board or a maze

`findPath` takes a function in place of a graph. It calls the function for each place it comes to:

```vyrn
import { print } from "std/io"
import { Step, findPath } from "std/graph"

type Spot = { x: Int64, y: Int64 }

let board = [
    "..#....",
    "..#.##.",
    "....#..",
]

fn steps(at: Spot) -> Array<Step<Spot>> {
    let mut out: Array<Step<Spot>> = []
    for (x, y) in [(at.x + 1, at.y), (at.x - 1, at.y), (at.x, at.y + 1), (at.x, at.y - 1)] {
        if x >= 0 && x < 7 && y >= 0 && y < 3 && board[y][x] == '.' {
            out.push(Step { to: Spot { x: x, y: y }, cost: 1.0 })
        }
    }
    return out
}

fn main() -> Int64 {
    let goal = Spot { x: 6, y: 2 }
    let way = findPath(Spot { x: 0, y: 0 }, steps, at -> at == goal)
    if let Some(found) = way {
        print("\{found.cost} steps")
    }
    return 0
}
```

Built output:

```
12.0 steps
```

1. `type Spot` The record is the place.
2. `fn steps(` The free spots beside a spot, each with the cost to go there.
3. `at -> at == goal` The search ends at the first place where this holds.

A fourth argument guesses the cost that is left, here with `abs` of `std/math`. The search then looks in the direction of the goal first:

```vyrn
findPath(start, steps, at -> at == goal, at -> Float64(abs(goal.x - at.x) + abs(goal.y - at.y)))
```

The guess must not be above the true cost. Otherwise the path can be longer than the shortest one.

## Values that point at each other

A value has one owner, and two records cannot contain each other. A `Slots` owns all records of a structure, and the records refer to each other by handle:

```vyrn
import { print } from "std/io"
import { Slots, Handle } from "std/collections/slots"

type Job = { name: String, after: Option<Handle<Job>> }

fn main() -> Int64 {
    let mut jobs: Slots<Job> = Slots.new()
    let fetch = jobs.insert(Job { name: "fetch", after: None })
    let build = jobs.insert(Job { name: "build", after: Some(fetch) })

    if let Some(job) = jobs.get(build) {
        if let Some(before) = job.after {
            if let Some(first) = jobs.get(before) {
                print("\{job.name} waits for \{first.name}")
            }
        }
    }

    let _ = jobs.remove(fetch)
    print("fetch is there: \{jobs.alive(fetch)}")
    return 0
}
```

Built output:

```
build waits for fetch
fetch is there: false
```

1. `after: Option<Handle<Job>>` A handle takes the place of the record.
2. `let fetch = jobs.insert(` `insert` returns the handle.
3. `jobs.get(before)` `get` looks a handle up.
4. `jobs.alive(fetch)` The handle of a removed record stays invalid, even if a new record uses its slot.

[linkedlist](https://github.com/vyrn-lang/vyrn/blob/main/examples/linkedlist.vyrn) and [tree](https://github.com/vyrn-lang/vyrn/blob/main/examples/tree.vyrn) build a list and a tree this way.

---

From https://vyrn-lang.github.io/howto/graphs.html — generated by `site/export.vyrn` from the Vyrn repository.
