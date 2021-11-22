## Current Implementation Modules

| Module | Description |
|--------|-------------|
| [SPI](SPI-Module) | SPI - Service Provider Interface module for internal interfaces implemented by all container core, built-in and extension services and external service adapters. |
| [CDI](CDI-Module) | CDI - Container Dependencies Injection is the container adapter for external dependency injection. |
| [Core](Container-Core) | Tiny Container micro kernel. |
| [Web](Web-Module) | Java Servlet and HTTP-RMI remote access to business services. |
| [REST](REST-Module) | REST access to business services based on JAX-RS annotations. |
| [MVC](MVC-Module) | Model View Controller framework for legacy applications. |
| [Lifecycle](Lifecycle-Module) | Managed instance lifecycle based on `@PostConstruct` and `@PreDestroy` annotations. |
| [Resource](Resource-Module) | JNDI resource injection on managed instance, both both resource adapters (aka connectors) and simple environment entries. |
| [Interceptor](Interceptor-Module) | Execute custom made interceptor logic before, after or around the business methods. |
| [Performance Monitor](Performance-Monitor-Module) | Managed method meters that updates internal counters about execution time, invocation and exceptions count. |
| [Context Parameter](Context-Parameter-Module) | Managed class and instance fields initialization from runtime environment. |
| [Security](Security-Module) | Declarative, roles based, access authorization to application resources. |
| [Asychronous](Asynchronous-Module) | Declarative asynchronous execution mode for long running logic, executed in separated thread. |
| [Timer](Timer-Module) | Timer services, both declarative calendar based and fixed period or timeout values. |
| [Transaction](Transaction-Module) | Declarative transactions, both mutable and immutable. |

---

- [Home](Home)
- [Container Architecture](Container-Architecture)