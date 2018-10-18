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

1. The Client N cluster as seen in the diagram above are hosted on the client/customer side and accessed via an ELB by the orchestration layer.

  a. Each of the execution cluster’s elb needs to be stored or updated to our backend, via api call from updated 
  flux client provided to the customers as part of phase 1 rollout.

  b. Flux client will also host the REST api layer on execution node to accept the Akka messages and forward them 
  to respective routers running on the client/customer cluster. 

  c. Client will have to link a new backend port (e.g. 8990 for their main service and 8999 for flux client) on 
  their ELB to the Flux client execution provided REST layer or a namespace (e.g. /app for their main app and 
  /flux-client for flux) on their existing backend port itself and provide this configuration information to the 
  flux client module.

  Pros: Scalability, Isolation and Multi-Tenancy issues will be handled since the execution load is completely 
  moving into client hosted environment.

  Cons: Existing customers would need to provision their clusters with capacity to handle the extra load of task 
  execution for their state machines.  
  
  2. The Shared Cluster as seen in the diagram is architecturally a new set of boxes hosted behind a new flux 
  owned ELB and separated from the orchestration/runtime cluster.

  Pros: Existing customers can continue to function as is and orchestrator and executor can be scaled independent 
  of each other. Scalability woes will be alleviated partially.

  Cons: Partial scalability, Isolation and Multi-Tenancy issues will continue to exist until Phase.

### How to on-board/use Flux Isolation of Orchestration/Execution cluster ?