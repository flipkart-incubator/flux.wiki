{WIP} Development around Deployment Unit is still not complete. This page currently highlights the basic idea of how deployment and production usage of Flux would work.

### Deployment Unit
A Deployment unit consists of user code and configuration that is to be "deployed" to the Flux runtime running in Managed Mode so that user given tasks can be executed inside Flux JVMs.
The same user code would exist in user application as well. A workflow is said to be "invoked" when a `@Workflow` annotated method is invoked within the Client application. The Flux Client residing in user application intercepts all workflow invocations and transforms them into Flux's State Machine representations and submits them to the Flux Runtime for execution.

[[ flux_deployment_unit.png ]]

As shown, the Deployment unit is expected to contain User code, Dependencies (jars) and configuration so that it can be loaded within the Flux core runtime.