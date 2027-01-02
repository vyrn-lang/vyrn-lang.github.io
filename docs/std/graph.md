# std/graph

Graphs: places with links between them, the order they depend on each other, and the shortest
path from one to another.

## Cost

`type`, at line 11.

```vyrn
type Cost = Float64 where value >= 0.0
```

What a link costs to take: a distance, a time, a price. It is 0 or more, and a cost below 0
stops the program.

## DirectedGraph

`type`, at line 20.

```vyrn
type DirectedGraph<K: Hashable> = { places: Map<K, Int64>, out: Array<Array<Out>> }
```

Places with links that each lead one way: tasks that wait for others, pages that link to pages.
A place is of any type a `Map` takes as a key.

A place has the number of its turn in `places`, and `out` holds the links of each number.

## AcyclicGraph

`type`, at line 26.

```vyrn
type AcyclicGraph<K: Hashable> = { graph: DirectedGraph<K>, order: Array<Int64> }
```

A `DirectedGraph` with no circle, as its `acyclic` makes it: tasks in an order that works.
Nothing can be added to it, so it stays without one.

`order` holds each number before those it leads to.

## Graph

`type`, at line 44.

```vyrn
type Graph<K: Hashable> = { both: DirectedGraph<K> }
```

Places with links that lead both ways: roads, cables, friends. A place is of any type a `Map`
takes as a key.

```vyrn
import { Graph, Path } from "std/graph"

fn trip() -> Option<Path<String>> {
    let mut roads: Graph<String> = Graph.new()
    roads.connect("Kyiv", "Lviv", 540.0)
    roads.connect("Kyiv", "Odesa", 475.0)
    roads.connect("Lviv", "Krakow", 330.0)
    return roads.shortestPath("Odesa", "Krakow")  // Odesa, Kyiv, Lviv, Krakow: 1345.0
}
```

`both` holds each link twice, once for each way.

## Link

`type`, at line 47.

```vyrn
type Link<K> = { export from: K, export to: K, export cost: Float64 }
```

A link of a graph with its two ends. In a `Graph` either end can be `from`.

## Path

`type`, at line 51.

```vyrn
type Path<K> = { export places: Array<K>, export cost: Float64 }
```

A path from one place to another: every place on it, both ends with it, and the sum of the
costs.

## Cycle

`type`, at line 54.

```vyrn
type Cycle<K> = { export places: Array<K> }
```

Places that lead to each other in a circle, each to the next and the last to the first.

## Step

`type`, at line 68.

```vyrn
type Step<K> = { export to: K, export cost: Cost }
```

A step from one place to the next, as `findPath` asks for them.

## DirectedGraph.new

`fn`, at line 126.

```vyrn
fn new() -> DirectedGraph<K>
```

A graph with no places.

## DirectedGraph.add

`fn`, at line 132.

```vyrn
fn add(modify self, k: K)
```

Adds the place `k` if the graph has none like it. `connect` adds both its ends, so only a
place with no links needs this.

## DirectedGraph.connect

`fn`, at line 137.

```vyrn
fn connect(modify self, from: K, to: K, cost: Cost = 1.0)
```

Adds a link that leads from `from` to `to`.

## DirectedGraph.neighbors

`fn`, at line 144.

```vyrn
fn neighbors(self, k: K) -> Array<K>
```

The places that one link leads to from `k`, in the order the links were added.

## DirectedGraph.links

`fn`, at line 150.

```vyrn
fn links(self) -> Array<Link<K>>
```

Every link, grouped by the place it leads from.

## DirectedGraph.breadthFirst

`fn`, at line 162.

```vyrn
fn breadthFirst(self, from: K) -> Array<K>
```

Every place that can be reached from `from`: itself, then the places one link away, then
those two links away. It is empty if the graph has no such place.

## DirectedGraph.depthFirst

`fn`, at line 170.

```vyrn
fn depthFirst(self, from: K) -> Array<K>
```

Every place that can be reached from `from`, where each link is followed to its end before
the next one is tried. It is empty if the graph has no such place.

## DirectedGraph.acyclic

`fn`, at line 200.

```vyrn
fn acyclic(consume self) -> Result<AcyclicGraph<K>, Cycle<K>>
```

The same graph as a type that has an order, or one circle if places lead to each other in
one.

```vyrn
import { Cycle, DirectedGraph } from "std/graph"

fn steps() -> Result<Array<String>, Cycle<String>> {
    let mut before: DirectedGraph<String> = DirectedGraph.new()
    before.connect("mix", "bake")
    before.connect("heat the oven", "bake")
    before.connect("bake", "eat")
    return Ok(before.acyclic()?.topologicalOrder())  // mix, heat the oven, bake, eat
}
```

## DirectedGraph.stronglyConnectedGroups

`fn`, at line 233.

```vyrn
fn stronglyConnectedGroups(self) -> Array<Array<K>>
```

The places in groups: two places are in one group if each can be reached from the other. A
group comes before the groups it leads to. This is Tarjan's algorithm.

## DirectedGraph.shortestPath

`fn`, at line 243.

```vyrn
fn shortestPath(
        self,
        from: K,
        to: K,
        guess: fn(K) -> Float64 = _ -> 0.0
    ) -> Option<Path<K>>
```

The path from `from` to `to` with the lowest sum of costs, or `None` if no links lead there.
This is Dijkstra's algorithm, and A* with a `guess`.

`guess` says what the rest of the way from a place may cost, as the straight distance does
on a map. A good guess makes the search look at fewer places. A guess above the true cost
can give a path that is not the shortest.

## DirectedGraph.nearest

`fn`, at line 255.

```vyrn
fn nearest(self, from: K, found: fn(K) -> Bool) -> Option<Path<K>>
```

The shortest path from `from` to the closest place where `found` holds, which can be `from`
itself, or `None` if it holds for no place that links lead to.

## DirectedGraph.filterLinks

`fn`, at line 260.

```vyrn
fn filterLinks(self, keep: fn(Link<K>) -> Bool) -> DirectedGraph<K>
```

The graph with only the links where `keep` holds. Every place stays.

## DirectedGraph.filterPlaces

`fn`, at line 265.

```vyrn
fn filterPlaces(self, keep: fn(K) -> Bool) -> DirectedGraph<K>
```

The graph with only the places where `keep` holds, and the links between them.

## DirectedGraph.distances

`fn`, at line 270.

```vyrn
fn distances(self, from: K) -> Map<K, Float64>
```

What the shortest path from `from` costs to every place it leads to.

## AcyclicGraph.topologicalOrder

`fn`, at line 289.

```vyrn
fn topologicalOrder(self) -> Array<K>
```

Every place, each before the places it leads to.

## AcyclicGraph.longestPath

`fn`, at line 295.

```vyrn
fn longestPath(self, from: K, to: K) -> Option<Path<K>>
```

The path from `from` to `to` with the highest sum of costs, or `None` if no links lead
there. If a cost is the time a task takes, this is how long the whole work takes at least.

## AcyclicGraph.directed

`fn`, at line 320.

```vyrn
fn directed(consume self) -> DirectedGraph<K>
```

Gives the graph back as one that can be searched in every way and added to.

## Graph.new

`fn`, at line 327.

```vyrn
fn new() -> Graph<K>
```

A graph with no places.

## Graph.add

`fn`, at line 333.

```vyrn
fn add(modify self, k: K)
```

Adds the place `k` if the graph has none like it. `connect` adds both its ends, so only a
place with no links needs this.

## Graph.connect

`fn`, at line 338.

```vyrn
fn connect(modify self, a: K, b: K, cost: Cost = 1.0)
```

Adds a link between `a` and `b`.

## Graph.neighbors

`fn`, at line 346.

```vyrn
fn neighbors(self, k: K) -> Array<K>
```

The places that have a link with `k`, in the order the links were added.

## Graph.links

`fn`, at line 351.

```vyrn
fn links(self) -> Array<Link<K>>
```

Every link once, from the end that was added to the graph first.

## Graph.breadthFirst

`fn`, at line 365.

```vyrn
fn breadthFirst(self, from: K) -> Array<K>
```

Every place that can be reached from `from`: itself, then the places one link away, then
those two links away. It is empty if the graph has no such place.

## Graph.depthFirst

`fn`, at line 371.

```vyrn
fn depthFirst(self, from: K) -> Array<K>
```

Every place that can be reached from `from`, where each link is followed to its end before
the next one is tried. It is empty if the graph has no such place.

## Graph.connectedGroups

`fn`, at line 376.

```vyrn
fn connectedGroups(self) -> Array<Array<K>>
```

The places in groups: two places are in one group if links lead from one to the other.

## Graph.minimumSpanningTree

`fn`, at line 390.

```vyrn
fn minimumSpanningTree(self) -> Graph<K>
```

The links with the lowest sum of costs that still connect all places, as a graph: the
shortest cable that reaches every house. Each connected group gets a tree of its own. This
is Prim's algorithm.

## Graph.shortestPath

`fn`, at line 425.

```vyrn
fn shortestPath(
        self,
        from: K,
        to: K,
        guess: fn(K) -> Float64 = _ -> 0.0
    ) -> Option<Path<K>>
```

The path from `from` to `to` with the lowest sum of costs, or `None` if no links lead there.
This is Dijkstra's algorithm, and A* with a `guess`.

`guess` says what the rest of the way from a place may cost, as the straight distance does
on a map. A good guess makes the search look at fewer places. A guess above the true cost
can give a path that is not the shortest.

## Graph.nearest

`fn`, at line 445.

```vyrn
fn nearest(self, from: K, found: fn(K) -> Bool) -> Option<Path<K>>
```

The shortest path from `from` to the closest place where `found` holds, which can be `from`
itself, or `None` if it holds for no place that links lead to.

```vyrn
import { Set } from "std/collections/set"
import { Graph, Path } from "std/graph"

fn toTheSea(roads: Graph<String>, ports: Set<String>) -> Option<Path<String>> {
    return roads.filterLinks(l -> l.cost < 600.0).nearest("Kyiv", k -> ports.has(k))
}
```

## Graph.filterLinks

`fn`, at line 451.

```vyrn
fn filterLinks(self, keep: fn(Link<K>) -> Bool) -> Graph<K>
```

The graph with only the links where `keep` holds. Every place stays. `keep` gets a link as
`links` lists it, so which end is `from` has no meaning.

## Graph.filterPlaces

`fn`, at line 465.

```vyrn
fn filterPlaces(self, keep: fn(K) -> Bool) -> Graph<K>
```

The graph with only the places where `keep` holds, and the links between them.

## Graph.distances

`fn`, at line 470.

```vyrn
fn distances(self, from: K) -> Map<K, Float64>
```

What the shortest path from `from` costs to every place it leads to.

## findPath

`fn`, at line 733.

```vyrn
fn findPath<K: Hashable>(
    from: K,
    steps: fn(K) -> Array<Step<K>>,
    done: fn(K) -> Bool,
    guess: fn(K) -> Float64 = _ -> 0.0,
) -> Option<Path<K>>
```

The shortest path from `from` to the nearest place where `done` holds, in a graph that is not
stored: `steps` gives the steps from a place when the search comes to it. `None` if no step
leads on. `guess` says what the rest may cost, as in `Graph.shortestPath`.

```vyrn
import { Path, Step, findPath } from "std/graph"

fn knightMoves(at: (Int64, Int64)) -> Array<Step<(Int64, Int64)>> {
    let mut out: Array<Step<(Int64, Int64)>> = []
    for (x, y) in [(1, 2), (2, 1), (2, -1), (1, -2), (-1, -2), (-2, -1), (-2, 1), (-1, 2)] {
        let (nx, ny) = (at.0 + x, at.1 + y)
        if nx >= 0 && nx < 8 && ny >= 0 && ny < 8 {
            out.push(Step { to: (nx, ny), cost: 1.0 })
        }
    }
    return out
}

fn corner() -> Option<Path<(Int64, Int64)>> {
    return findPath((0, 0), knightMoves, at -> at == (7, 7))
}
```

The search holds every place it came to, so a graph without end needs a `done` it meets.

---

From https://vyrn-lang.github.io/docs/std/graph.html — generated by `site/export.vyrn` from the Vyrn repository.
