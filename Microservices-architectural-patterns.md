# The convergence

The microservices industry has converged into the following:

1. Service mesh
2. Event-driven microservices
3. Function as a service

# Service mesh

Service mesh alleviates the limitation of classic microservices by enabling centralized control of REST endpoint routing.

![service-mesh.png](images/service-mesh.png)

Service mesh eliminates traditional REST service discovery. REST routing is centrally administered at the "control pane" that in turn coordinates with each network proxy deployed side-by-side with the individual microservices application.

The microservices application can communicate using REST protocol and the requests are transported by a light weight network proxy that converts the HTTP requests into gRPC calls.

An example of service mesh is ISTIO (https://istio.io/)

# Event-driven microservices

Microservices can also use an event stream system as the inter-service communication channel.

![mercury.png](images/mercury.png)

In this case, we are using the event stream system (e.g. Kafka, Event Hubs, etc.) as the service mesh.

Similar to a service mesh, event-driven microservices use a presence monitor to coordinate the assignment and mapping of event stream topics to services. It also detects the "presence" of each service and inform the rest of the system about the connectivity status of each service.

The REST automation system is optional. If presence, it would convert HTTP requests and responses into events for delivery through the event stream system.

If the REST automation system is not deployed, the individual services should expose REST endpoints directly to the API gateway.

Event-driven microservices can use network proxy or an event stream connector library to interface with the event stream system.

A reference implementation of event-driven microservices is available in https://github.com/accenture/mercury

# Function as a service

"Function as a service" was pioneered by Amazon Web Services in 2014. It is now supported in Microsoft Azure, Google Cloud services and other operators.

![function-as-a-service.png](images/function-as-a-service.png)

Function as a service is achieved by instantaneously spinning up a transient application container when an event is triggered by an API gateway or other input source.

The deployment and removal of application VM or containers are invisible to the application. This provides a flexible way to scale application services.

Examples include AWS Lambda and Azure Functions.

# Our recommendation

The 3 architectural patterns can be used separately or together to address different business use cases.

For example, Mercury can be used with ISTIO where service mesh provides the REST routing and mercury handles the event routing. Any service can trigger an event to execute a "function as service".

![combined-use.png](images/combined-use.png)

# Beyond RPC

Event-driven microservices architecture goes beyond traditional request-response (RPC) design. It can support RPC and additional event patterns like:

1. drop-n-forget (async)
2. callback
3. pipeline
4. workflow
5. streaming
6. multicast
7. pub/sub

This would allow us to design sophisticated and high performance applications to address the most demanding use cases.
