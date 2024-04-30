## Graphs

A graph can look like this.

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->E;
    B-->F;
    C-->D;
```

### Definitions

First, we need some definitions:

- Node: each piece of the graph
- Edge: connections between nodes ("link" is another word for this)
- Branch: any node that has child nodes
- Leaf: any *terminal* node, or a node without children

It's common to want to want to travel to each node. There are two ways to do this:

- depth-first
- breadth-first

## Depth-First

Short version: Walking "down" the graph, before going "wide".

A "depth-first" approach to walking the graph means we start at `A`, and move down to the lower parts before traversing "sideways". So, a first move through the graph could look like: `A -> B -> E`.

## Breadth-first

Short version: Walking "wide" on the graph, before moving down.

A "breadth-first" approach to walking the graph means we start `A`, and move across the width of the graph before traversing "down". So, a first move through the graph could look like: `A -> B -> C`


## References

- Tree (data structure): [https://en.wikipedia.org/wiki/Tree_(data_structure)](https://en.wikipedia.org/wiki/Tree_(data_structure))
  - Wikipedia
- Depth First Search or DFS for a Graph: [https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/](https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/)
  - geeksforgeeks.org
- Breadth First Search or BFS for a Graph: [https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/](https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/)
  - geeksforgeeks.org