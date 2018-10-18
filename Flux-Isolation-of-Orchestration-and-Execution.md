[IN PROGRESS]

This section covers Need, Architecture and Usage Details of isolation of orchestration and execution in Flux.

### Why isolation of Orchestration and Execution ?
In current Managed Flux Runtime cluster, both orchestration of workflows and execution of tasks occurs in the same
Java Virtual Machine (JVM). Pertaining to this, all the client workflow jars are loaded in each and every application node with different class loaders to ensure isolation. However, this introduces resource scalability issues along with a vertical scale limit with on-boarding of more users to Flux, causing running out of resources on a single application node to load all client jars. The shared resource utilisation of a single Akka actor system for all the client jars may cause starvation for users with fewer number of tasks. Managed runtime Flux cluster always holds a risk of the complete JVM getting affected due to any unexpected behaviour introduced by one of the tasks of any user viz. System.exit() in any tasks will cause exiting current running java program followed with a termination of running JVM which will affect all other users using the same JVM for their tasks execution.

All these problems can be solved if we isolate execution of client tasks code to a separate JVM with only orchestration occurring in Flux Runtime.

### Architecture:
Isolation is separation of orchestration/Flux Runtime logic and task execution from same JVM to client's JVM for execution. Client should be able to host a standalone Flux Execution cluster or embed it with their main service, with it's endpoint ELB registered in Flux Orchestration Runtime Engine, block diagram below shows an overview of 
Flux environment.
![](https://github.com/flipkart-incubator/flux/blob/master/docs/IsolationEnv.png)

### How to on-board/use Flux Isolation of Orchestration/Execution cluster ?