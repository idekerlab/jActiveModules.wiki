The following are known issues with the current release of jActiveModules.

#### Search may not include all nodes within specified depth

To score an anchor node as the possible root of a cluster, jActiveModules collects a set of all nodes reachable from the anchor node via SearchDepth hops. To avoid cycles, jActiveModules keeps a list of nodes already visited. The set it creates depends, then, on the order in which the nodes are collected. This may have the effect of leaving some nodes out of the set that could otherwise have been included. For example, if we traverse from A to B first, the set will contain {A, B, C} and not D because C was already visited once. If we traverse from A to C first, the set will contain {A, C, D, B}.
 
The actual set of nodes considered is node-order dependent within the Cytoscape data model, and cannot be influenced by the user. In this way, cluster identification may be suboptimal.

![](https://raw.githubusercontent.com/idekerlab/jActiveModules/master/doc/images/Issue1.png)