# Models and Data Source

The `NetworkApi` interface provides the structure for backend API calls (i.e. GET vs. POST and request bodies). The actual OkHttp/Retrofit client is provided by Dagger code generation, which is specified in `NetworkModule`.

The `RouteRepository` singleton is the origin of network calls to the backend. `RouteRepository` uses interfaces with `NetworkApi`. 

