#### Client configuration

`com.flipkart.flux.client.config.FluxClientConfiguration` is part of flux client module, and used by the user to connect to Flux.

It has the following params
```
String fluxRuntimeUrl = "http://localhost:9998";
long socketTimeout = 1000;
long connectionTimeout = 1000;
```
As you see `fluxRuntimeUrl` points to `localhost` by default. To override the value, provide an implementation using Guice.
```
@Provides
@Singleton
FluxClientConfiguration providesFluxConfiguration(Configuration configuration) {
    return new FluxClientConfiguration(fluxRuntimeUrl, socketTimeout, connectionTimeout);
}
```
(or)  

You can override the value of `fluxRuntimeUrl` by providing system property `flux.runtimeUrl` as well.
```
-Dflux.runtimeUrl=http://fluxUrl:port
```
If both of the above mentioned, then system property takes the precedence.