# Algorithm:

* We first choose the stop with Max number of trips to start.
* That stop is chosen as the stop to start the distribution.
* We reduce the stops set into few by selecting the only the stops in which there are multiple routes.
* We now create a directed graph out of selected stops.
* Weights of the edges are calculated based on the time is taken to reach them at chosen time instant and availability of buses on that day.
* Edmond Chun-Li algorithm is applied to get the minimum cost set of edges to reach the target set of nodes from the starting node.
* We then calculate the time taken in the whole process to terminate.
* Number of copies replicated at route changing stops are also taken into account as a performance measuring parameter.

