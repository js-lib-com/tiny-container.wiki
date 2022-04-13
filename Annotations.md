Annotations are the only means for business code to declare container services. Depending on their type, annotations apply to classes and / or members: constructors, methods or fields. Also some annotations may have attributes and some may not, in which case they are nicknamed mark annotations.

There are annotations that can be applied to both classes and member; usually, if applied to class all members are considered annotated.

Where applicable, annotations support both Jakarta and Javax packages. Remember that Java EE is deprecated and is no longer provided from Java 9 on. Anyway, a project including Tiny Container dependency will benefit from [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API) that declares both packages.

Almost all annotations are provided by Jakarta EE. There are couple of extension annotations specific to Tiny Container but are optional. In fact, if code portability is desired, a project should use only Jakarta EE annotations. This way business code can migrate without changes to alternative containers.

| Annotation | Description |
|------------|-------------|
| [@ApplicationScoped](ApplicationScoped-Annotation) | Application scoped instances are bound to application life cycle; they are created on the fly then cached and reused as long the application is active. |
| [@Asynchronous](Asynchronous-Annotation) | Marker annotation to declare a business method as asynchronous. An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. |
| [@Consumes](Consumes-Annotation) | Defines the media types that the methods of a resource class an accept. If not specified, a container will assume that any media type is acceptable. |
| [@ContextParam](ContextParam-Annotation) | Mark fields to be initialized from runtime context parameter. Both static and instance fields can be initialized from context. |
| [@DELETE](DELETE-Annotation) | Indicates that the annotated method responds to HTTP DELETE requests. |
| [@DenyAll](DenyAll-Annotation) | Specifies that no security roles are allowed to invoke the specified method(s). |
| [@EJB](EJB-Annotation) | Inject remote managed class via Java dynamic proxy. |
| [@GET](GET-Annotation) | Indicates that the annotated method responds to HTTP GET requests. |
| [@HttpMethod](HttpMethod-Annotation) | Associates the name of a HTTP method with an annotation. A Java method annotated with a runtime annotation that is itself annotated with this annotation will be used to handle HTTP requests of the indicated HTTP method. |
| [@Inject](Inject-Annotation) | Identifies injectable constructors, methods, and fields. May apply to static as well as instance members. |
| [@Local](Local-Annotation) | Managed class visible on running context or inside virtual private cloud. |
| [@LocalBean](Local-Bean) | Managed class visible only on application. |
| [@ManagedBean](ManagedBean-Annotation) | Current implementation uses @ManagedBean annotation only to enable [managed proxy](Managed-Proxy). |
| [@Named](Named-Annotation) | Injection qualifier annotation for named instances. |
| [@Path](Path-Annotation) | Identifies the URI path that a resource class or class method will serve requests for. |
| [@PathParam](PathParam-Annotation) | Binds the value of a URI template parameter or a path segment containing the template parameter to a resource method parameter, resource class field, or resource class bean property. |
| [@PermitAll](PermitAll-Annotation) | Specifies that all security roles are allowed to invoke the specified method(s), i.e. that the specified method(s) are `unchecked`.  |
| [@POST](POST-Annotation) | Indicates that the annotated method responds to HTTP POST requests. |
| [@PostConstruct](PostConstruct-Annotation) | The @PostConstruct annotation is used on a method that needs to be executed after dependency injection is done to perform any initialization. |
| [@PreDestroy](PreDestroy-Annotation) | The @PreDestroy annotation is used on methods as a callback notification to signal that the instance is in the process of being removed by the container. |
| [@Priority](Priority-Annotation) | The @Priority annotation can be applied to classes or parameters to indicate in what order they should be used. |
| [@Produces](Produces-Annotation) |  Defines the media type(s) that the methods of a resource class can produce. If not specified then a container will assume that any type can be produced. |
| [@PUT](PUT-Annotation) | Indicates that the annotated method responds to HTTP PUT requests. |
| [@Remote](Remote-Annotation) | Managed class visible on remote clients hosted on different running context. |
| [@RequestScoped](RequestScoped-Annotation) | Scope annotation to mark instances with HTTP request scope. Once created, request instances are kept on Servlet HTTP request and reused till HTTP request processing end. |
| [@Resource](Resource-Annotation) | The Resource annotation marks a resource that is needed by the application.  |
| [@RolesAllowed](RolesAllowed-Annotation) | Specifies the list of roles permitted to access method(s) in an application. |
| [@Schedule](Schedule-Annotation) | Schedule a timer for automatic creation with a timeout schedule based on a cron-like time expression. |
| [@SessionScoped](SessionScoped-Annotation) | Scope annotation to mark instances with HTTP session scope. Session instances are kept on Servlet HTTP session and reused as long as HTTP session is active. |
| [@Singleton](Singleton-Annotation) | Mark annotation indicating to container injector to create only one instance for a particular binding. |
| [@Startup](Startup-Annotation) | Mark a singleton bean for eager initialization during the application startup sequence. |
| [@Stateful](Stateful-Annotation) | Current implementation uses @Stateful annotation only to enable [managed proxy](Managed-Proxy). |
| [@Stateless](Stateless-Annotation) | Current implementation uses @Stateless annotation only to enable [managed proxy](Managed-Proxy). |

---
Last updated 1/9/2022.
