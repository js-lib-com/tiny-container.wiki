This manual is about using Tiny Container.

- [Overview](Container-Overview)
  - [Dependency Injection](Container-Overview#Dependency-Injection)
  - [Managed Instances](Container-Overview#Managed-Instances)
  - [Distributed MVC](Container-Overview#Distributed-MVC)
- [Web Services](Web-Services)
  - [HTTP-RMI](HTTP-RMI-Guide)
  - [REST](REST-Guide)
- [Embedded Container](Embedded-Container)
- [Injector Bindings](Injector-Bindings)

- [Services](Container-Services)
  - [Asychronous](Asynchronous-Service)
  - [Context Parameter](Context-Parameter-Service)
| [Eager Startup](Startup-Service) | Create application scoped instances eagerly, at container startup. |
| [Interceptor](Interceptor-Service) | Execute custom made interceptor logic before, after or around the business methods. |
| [Life Cycle](Life-Cycle-Service) | Managed instance scope and life cycle callbacks. |
| [MVC](MVC-Service) | Model View Controller framework for legacy applications. |
| [Performance Monitor](Performance-Monitor-Service) | Managed method meters that updates internal counters about execution time, invocation and exceptions count. |
| [Resource](Resource-Injection-Service) | JNDI resource injection on managed instance, both both resource adapters (aka connectors) and simple environment entries. |
| [REST](REST-Service) | REST access to business services based on JAX-RS annotations. |
| [Security](Security-Service) | Declarative, roles based, access authorization to application resources. |
| [Timer](Timer-Service) | Timer services, both declarative calendar based and fixed period or timeout values. |
| [Transaction](Transaction-Service) | Declarative transactions, both mutable and immutable. |
| [Web](Web-Service) | Java Servlet and HTTP-RMI remote access to business services. |

- [Annotations](Annotations)
- [Reflection](Managed-Class-Reflection)