Flux offers the following distinct runtime modes:
* Combined Mode
* Orchestration Mode
* Execution Mode

### Combined Mode
The Combined or Managed mode is the simplest of deployments that combines both the Orchestration and Execution modules into one runtime. This mode is suitable during Development, Functional testing and for teams that have small number of deployment units. In this mode, a single runtime comes up and loads up all deployment units into it. This also means this mode can cause issues for deployments that have conflicting classpath dependencies or in cases where the dependency libraries are too many. In this mode, resource isolation is at Task level where each Task has an execution Thread pool. You can run Flux Initializer in combined mode like so (note there are no parameters i.e. combined mode is the default mode):

` java -cp<classpath> com.flipkart.flux.initializer.FluxInitializer `

The runtime view of the Combined mode with embedded Orchestration and Executon modules and interaction with Flux clients is as depicted here : 

![](https://github.com/flipkart-incubator/flux/blob/master/docs/Combined-runtime.png)