{WIP} Development around Deployment Unit is still not complete. This page currently highlights the basic idea of how deployment and production usage of Flux would work.

### Deployment Unit
A Deployment unit consists of user code and configuration that is to be "deployed" to the Flux runtime running in Managed Mode so that user given tasks can be executed inside Flux JVMs. Each Deployment Unit is loaded using a separate class loader.
The same user code would exist in user application as well. A workflow is said to be "invoked" when a `@Workflow` annotated method is invoked within the Client application. The Flux Client residing in user application intercepts all workflow invocations and transforms them into Flux's State Machine representations and submits them to the Flux Runtime for execution.

[[ flux_deployment_unit.png ]]

As shown, the Deployment unit is expected to contain User code, Dependencies (jars) and configuration so that it can be loaded within the Flux core runtime.

#### Deployment Unit structure 
Currently Deployment units are located on local disk. The path to the Deployment units directory needs to be mentioned in flux configuration file located at `flux/runtime/src/main/resources/packaged/configuration.yml` with key `deploymentUnitsPath`. The default is /tmp/workflows 
```
#change this path as contents of /tmp is deleted on boot/periodically

deploymentUnitsPath: "/tmp/workflows/"
```
The structure of a deployment unit is as follows

```
deployment_unit_name
   |
   |-- main/
   |-- lib/
   |-- flux_config.yml
   |-- other configuration files which belong to client
```

`main` directory contains the client jar which contains workflow code. This directory is mandatory and in case of fat jar, keep the jar in this directory.  
`lib` directory contains the jars the client jar is dependant on. This directory is optional and can be empty.  
`flux_config.yml` file contains deployment unit specification configuration and is mandatory.  
