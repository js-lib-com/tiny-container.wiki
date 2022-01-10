Tiny Container is highly modular, its architecture resembling micro-kernel pattern. It has a minimal core from couple classes and container service modules loaded at runtime with standard Java service loader.

| Container Service | Description |
|-------------------|-------------|
| [Asychronous](Asynchronous-Service) | Declarative asynchronous mode for long running logic, executed in separated thread. |
| [Context Parameter](Context-Parameter-Service) | Class and instance fields initialization from runtime context parameters. |
| [Eager Start Up](Start-Up-Service) | Create application scoped instances at container start up. |
| [Interceptor](Interceptor-Service) | Execute custom made interceptor logic before, after or around the business methods. |
| [Life Cycle](Life-Cycle-Service) | Managed instance scope and life cycle callbacks. |
| [MVC](MVC-Service) | Model View Controller framework for legacy applications. |
| [Performance Monitor](Performance-Monitor-Service) | Managed method meters that updates internal counters about execution time, invocation and exceptions count. |
| [Resource](Resource-Injection-Service) | JNDI resource injection on managed instance, both both resource adapters (aka connectors) and simple environment entries. |
| [REST](REST-Module) | REST access to business services based on JAX-RS annotations. |
| [Security](Security-Module) | Declarative, roles based, access authorization to application resources. |
| [Timer](Timer-Module) | Timer services, both declarative calendar based and fixed period or timeout values. |
| [Transaction](Transaction-Module) | Declarative transactions, both mutable and immutable. |
| [Web](Web-Module) | Java Servlet and HTTP-RMI remote access to business services. |


