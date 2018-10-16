[IN PROGRESS]

This section covers need, architecture and usage details of isolation of orchestration and execution cluster.

### Why isolation of Orchestration and Execution ?
In current Managed Flux Runtime cluster, both orchestration of workflows and execution of tasks occurs in the same
Java Virtual Machine (JVM). Pertaining to this, all the client workflow jars are loaded in each and every application node with different class loaders to ensure isolation. However, this introduces resource scalability issues along with a vertical scale limit with on-boarding of more users to Flux, causing running out of resources on a single application node to load all client jars. The shared resource utilisation of a single Akka actor system for all the client jars may cause of starvation for users with fewer number of tasks.
### Architecture :
### How to on-board/use Flux Isolation of Orchestration/Execution cluster ?

![](https://github.com/flipkart-incubator/flux/blob/master/docs/IsolationEnv.png)