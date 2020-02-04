The current API can handle multiple particular behaviors. **first_solution_strategy** parameter forces a particular behavior in order to find first solution. In the remainder, \'a\', \'b\' and \'c\' are heuristic names.
Currently, 8 heuristics are available with ORtools :
*   **path_cheapest_arc** : Connect start node to the node which produces the cheapest route segment, then extend the route by iterating on the last node added to the route.
*   **global_cheapest_arc** : Iteratively connect two nodes which produce the cheapest route segment.
*   **local_cheapest_insertion** : Insert nodes at their cheapest position.
*   **savings** : The savings value is the difference between the cost of two routes visiting one node each and one route visiting both nodes.
*   **parallel_cheapest_insertion** : Insert nodes at their cheapest position on any route; potentially several routes can be built in parallel.
*   **first_unbound : First unbound minimum value** : Select the first node with an unbound successor and connect it to the first available node (default).
*   **christofides** : Extends route until no nodes can be inserted on it.
*   **periodic** : Heuristic for problems with periodicity.

Currently, 3 behaviors are available with **first_solution_strategy** :
* **\'a,b,c\'** : Test these heuristics and provide to full resolution the one which provided the best solution. There should be at least 2 and at most 3 heuristics provided. periodic heuristic should not be used in this case since it is not applied
on the same category of problems.
* **\'self_selection\'** : Same as previous, but list is an internal selection of heuristics.
* **\'a\'** : Forces the solver to use this specific heuristic.

```json
  "configuration": {
    "preprocessing": {
      "first_solution_strategy": "savings,christofides,first_unbound"
    }
  }
```

```json
  "configuration": {
    "preprocessing": {
      "first_solution_strategy": "self_selection"
    }
  }
```

```json
  "configuration": {
    "preprocessing": {
      "first_solution_strategy": "periodic"
    },
    "schedule": {
      "range_indices": {
        "start": 0,
        "end": 10
      }
    }
  }
```