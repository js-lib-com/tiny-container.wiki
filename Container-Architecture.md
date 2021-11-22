Tiny Container architecture is inspired by micro-kernel pattern having a minimalistic core and container services extensions. Core is responsible for container life cycle and extension points handling. All container services - including built-in, are loaded using Java services loader facility.

![](images/container-architecture.png)

## Modules List

| Module | Description |
|--------|-------------|
| [SPI](SPI-Module) | SPI - Service Provider Interface module for internal interfaces implemented by all container core, built-in and extension services and external service adapters. |
| [CDI](CDI-Module) | CDI - Container Dependencies Injection is the container adapter for external dependency injection. |
| [Core](Container-Core) | Tiny Container micro kernel. |
| [Web](Web-Module) | Java Servlet and HTTP-RMI remote access to business services. |
| [REST](REST-Module) | REST access to business services based on JAX-RS annotations. |
| [MVC](MVC-Module) | Model View Controller framework for legacy applications. |
| [Lifecycle](Life-Cycle-Module) | Managed instance lifecycle based on `@PostConstruct` and `@PreDestroy` annotations. |
| [Resource](Resource-Module) | JNDI resource injection on managed instance, both both resource adapters (aka connectors) and simple environment entries. |
| [Interceptor](Interceptor-Module) | Execute custom made interceptor logic before, after or around the business methods. |
| [Performance Monitor](Performance-Monitor-Module) | Managed method meters that updates internal counters about execution time, invocation and exceptions count. |
| [Context Parameter](Context-Parameter-Module) | Managed class and instance fields initialization from runtime environment. |
| [Security](Security-Module) | Declarative, roles based, access authorization to application resources. |
| [Asychronous](Asynchronous-Module) | Declarative asynchronous execution mode for long running logic, executed in separated thread. |
| [Timer](Timer-Module) | Timer services, both declarative calendar based and fixed period or timeout values. |
| [Transaction](Transaction-Module) | Declarative transactions, both mutable and immutable. |

## Third Party Libraries

| Library | Description |
|---------|-------------|
| [j(s) Commons](https://github.com/js-lib-com/commons) | Common Java functionality for `j(s)-lib` ecosystem. |
| [j(s) Java EE API](https://github.com/js-lib-com/api/tree/master/java-ee-api) | Simplified version of the Java EE API. |
| [j(s) Servlet API](https://github.com/js-lib-com/api/tree/master/servlet-api) | Simplified version of the Java Servlet API. |
| [j(s) DOM API](https://github.com/js-lib-com/api/tree/master/dom-api) | Simplified X(HT)ML DOM Interface. |
| [j(s) JSON API](https://github.com/js-lib-com/api/tree/master/json-api) | JSON Parser and Serializer. |
| [j(s) Template API](https://github.com/js-lib-com/api/tree/master/template-api) | Declarative Templates Engine. |
| [j(s) Transaction API](https://github.com/js-lib-com/api/tree/master/transaction-api) | Simple Local Transaction API. |
| [j(s) Injector](https://github.com/js-lib-com/injector) | Dependency injector based on Java `javax.inject` annotations. |
| [Commons FileUpload](https://commons.apache.org/proper/commons-fileupload/) | The Commons FileUpload package makes it easy to add robust, high-performance, file upload capability to your servlets and web applications. |
| [Commons IO](https://commons.apache.org/proper/commons-io/) | Apache Commons IO is a library of utilities to assist with developing IO functionality. |
