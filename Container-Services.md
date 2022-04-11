Tiny Container is highly modular, its architecture resembling micro-kernel pattern. It has a minimal core of couple classes -responsible for container life cycle and extension points handling, and container service modules loaded at runtime with standard Java service loader.

![](images/container-architecture.svg)

On business logic, container [services](Container-Services) are declared using standard Jakarta EE [annotations](Annotations). Anyway, there are couple proprietary services provided by Tiny Container and custom container services are supported. In fact is a good practice to add [custom container services](Custom-Service) when there is functionality common to multiple business modules.

Here are all services provided by Tiny Container, built-in and extension modules, standard and proprietary.

| Container Service | Description |
|-------------------|-------------|
| [Asynchronous](Asynchronous-Service) | Declarative asynchronous mode for long running logic, executed in separated thread. |
| [Context Parameter](Context-Parameter-Service) | Class and instance fields initialization from runtime context parameters. |
| [Eager Startup](Startup-Service) | Create application scoped instances eagerly, at container startup. |
| [EJB](EJB-Service) | Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. |
| [Event Stream](Event-Stream-Service) | W3C Server-Sent Events implementation. |
| [HTTP-RMI](HTTP-RMI-Service) | Remote access to business methods via HTTP-RMI protocol. |
| [Interceptor](Interceptor-Service) | Execute custom made interceptor logic before, after or around the business methods. |
| [Legacy MVC](Legacy-MVC-Service) | Model View Controller framework for legacy applications. |
| [Life Cycle](Life-Cycle-Service) | Managed instances scope and life cycle callbacks. |
| [Performance Monitor](Performance-Monitor-Service) | Managed method meters that updates internal counters about execution time, invocation and exceptions count. |
| [Resource](Resource-Injection-Service) | JNDI resource injection on managed instance, both both resource adapters (aka connectors) and simple environment entries. |
| [REST](REST-Service) | REST access to business services based on JAX-RS API. |
| [Security](Security-Service) | Declarative, roles based, access authorization to application resources. |
| [SSE Service](SSE-Service) | Implementation for JAX-RS SSE API, both server and client. |
| [Timer](Timer-Service) | Timer services, both declarative calendar based and fixed period or timeout values. |
| [Transaction](Transaction-Service) | Declarative transactions, both mutable and immutable. |
| [Servlet](Servlet-Service) | Java Servlet integration with Tiny Container services. |

---
Last updated 2/16/2022.
