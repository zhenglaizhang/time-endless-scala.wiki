Welcome to the time-endless-scala wiki!


## Cluster Singleton

possible drawbacks
* single-point of bottleneck / performance bottleneck 
* Single-point of failure 
* you can not rely on the cluster singleton to be non-stop available, it will take a few seconds for singleton dying to be noticed and the singleton be migrated to another node
* in the case of a network partition appearing in a Cluster that is using Automatic Downing, here might be multiple singletons running in the system, yet the Clusters have no way of finding out about them

Notes
* `ClusterSingletonManager`
* The singleton actor is always running on the oldest member with specified role. 
* Don’t use Cluster Singleton together with Automatic Downing, since it allows the cluster to split up into two separate clusters, which in turn will result in multiple Singletons being started, one in each separate cluster!