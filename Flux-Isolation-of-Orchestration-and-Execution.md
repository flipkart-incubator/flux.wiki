[IN PROGRESS]

This section covers Need, Architecture and Usage Details of isolation of orchestration and execution in Flux.

### Why isolation of Orchestration and Execution ?
In current Managed Flux Runtime cluster, both orchestration of workflows and execution of tasks occurs in the same
Java Virtual Machine (JVM). Pertaining to this, all the client workflow jars are loaded in each and every application node with different class loaders to ensure isolation. 

1. This introduces resource scalability issues along with a vertical scale limit with on-boarding of more users to Flux, causing running out of resources on a single application node to load all client jars. The shared resource utilisation of a single Akka actor system for all the client jars may cause starvation for users with fewer number of tasks. 

2. Managed runtime Flux cluster always holds a risk of the complete JVM getting affected due to any unexpected behaviour introduced by one of the tasks of any user viz. System.exit() in any tasks will cause exiting current running java program followed with a termination of running JVM which will affect all other users using the same JVM for their tasks execution.

All these problems can be solved if we isolate execution of client tasks code to a separate JVM with only orchestration occurring in Flux Runtime.

### Architecture:
Isolation is a separation of orchestration/Flux Runtime logic and task execution from same JVM to client's JVM for execution. Client should be able to host a standalone Flux Execution cluster or embed it with their main service, with it's endpoint ELB registered in Flux Orchestration Runtime Engine, block diagram below shows an overview of 
Flux environment. 
![](https://github.com/flipkart-incubator/flux/blob/master/docs/IsolationEnv.png)

1. The Client N cluster as seen in the diagram above are hosted on the client/customer side and accessed via an ELB by the orchestration layer. Each of the execution cluster’s ELB needs to be registered to Flux backend, via api call(details of API will be covered in next section). Flux client will also host the REST api layer on execution node to accept the Akka messages and forward them to respective routers running on the client/customer cluster. Client will have to link a new backend port (e.g. 8990 for their main service and 9997 for flux execution cluster) on their ELB to the Flux client execution provided REST layer or a namespace (e.g. /app for their main app and /flux-client for flux) on their existing backend port itself and provide this configuration information to the flux orchestration runtime module via API. With this, Scalability, Isolation and Multi-Tenancy issues will be handled since the execution load is completely moving into client hosted environment.
 
2. The Shared Cluster as seen in the diagram is architecturally a new set of boxes hosted behind a new flux 
owned ELB and separated from the orchestration/runtime cluster. Existing customers can continue to function as is and orchestrator and executor can be scaled independent of each other. Scalability woes will be alleviated partially.

### How to on-board/use Flux Isolation of Orchestration/Execution cluster ?
1. As shown in block diagram above, execution of tasks will occur in a new cluster with an ELB as it's endpoint.
Users can choose to use a shared Execution Cluster for light weight tasks and can alternatively choose to setup and own their own Execution cluster with it's ELB registered with Flux Orchestration Runtime.
2. If user chooses to use shared Execution Cluster, no action required from their end, we have already migrated
to isolation of orchestration and execution (shared cluster).
3. If user chooses to have their own Execution Cluster (which is meant to be a purpose of isolating tasks execution as discussed in earlier sections), Flux Execution cluster can be setup with Flux-Execution debian being 
deployed to all the machines in the cluster (Flux Team can do it) along with their Deployment Unit(DU) deployed, loaded and register the Execution Cluster's ELB with
Flux Runtime via a POST api:
```
Create(POST): http://<Flux_Runtime_Elb>/api/client-elb/create?clientId=<Unique_user_specific_Id>&clientElbUrl=<Client_Execution_Elb>
```
Other operations like update, delete and read can be performed on this Client-Elb resource via:
```
Read(GET): http://<Flux_Runtime_Elb>/api/client-elb/findById?clientId=<Unique_user_specific_Id>

Update(POST): http://<Flux_Runtime_Elb>/api/client-elb/update?clientId=<Unique_user_specific_Id>&clientElbUrl=<Client_Execution_Elb>

Delete(POST): http://<Flux_Runtime_Elb>/api/client-elb/delete?clientId=<Unique_user_specific_Id> 

```
Now, with this cluster settings, requests coming in to Flux Runtime will submit events for tasks execution to their respective Execution cluster's Elb endpoint.