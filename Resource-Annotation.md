Annotation `jakarta.annotation.Resource` is used to inject resources into instances fields; static fields injection is not supported.  

`@Resource` annotation can be used to inject both resource adapters and simple environment entries.

```java
package com.jslib;

public class Service {
	@Resource(name = "jdbc/database")
	private DataSource dataSource;

	@Resource
	private String host;
}
```

Remember that a resource is a service external to container for which there is an adapter. Adapter API is the only mean to access resource services. Also term `resource` refers to simple environment entries, as defined by EJB specification.

`@Resource` annotation has two means to retrieve objects from JNDI: `lookup` and `name`. Not very sure but `lookup` seems to be used for global environment `java:global/env` and is not supported by current implementation.

Attribute `name` identifies objects from component relative environment, `java:comp/env`. If `@Resource` annotation has no attribute infer the name from class canonical name followed by field name, separated by slash ('/') - `${canonical-class-name}/${field-name}`. In above example, inferred JNDI name for `host` field is `java:comp/env/com.jslib.Service/host`.

## Instance Initialization
When a managed class uses resource field injection, its constructor cannot complete instance state initialization. This is because resource field injection occurs `after` instance construction.

The workaround is to finalize instance initialization on [@PostConstruct](PostConstruct-Annotation) life cycle callback.
 
```java
@ApplicationScoped
public class Service {
	@Resource(name = "jdbc/database")
	private DataSource dataSource;

	public Service() {
		// dataSource is null
	}

	@PostConstruct
	private void postConstruct() {
		// dataSource is initialized and can be used
	}
}
```
The same holds true also for simple environment entries injection.

## Non Standard Alternative
Tiny Container observes EJB specification and does not inject simple environment entries into static fields. Also supported Java types are limited to primitive types and related boxing classes. If code portability can be sacrificed there is a non standard alternative, see [@ContextParam](ContextParam-Annotation).

## References
- [Resource Injection Service](Resource-Injection-Service)
- [Annotations](Annotations)
- [PostConstruct Annotation](PostConstruct-Annotation)
- [ContextParam Annotation](ContextParam-Annotation)

---
Last updated 1/9/2022.
