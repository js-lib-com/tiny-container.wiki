Annotation `jakarta.annotation.Resource` is used to inject resources into instances fields; static fields injection is not supported. Deprecated `javax.annotation.Resource` annotation is also supported.

Remember that a resource is a service external to container for which there is an adapter. Adapter API is the only mean to access resource services. Also term `resource` refers to simple environment entries, as defined by EJB specification. `@Resource` annotation injects both resource adapters and simple environment entries.

`@Resource` annotation has two means to retrieve objects from JNDI: `lookup` and `name`. Not very sure but `lookup` seems to be used for global environment `java:global/env` and is not supported by current implementation.

Attribute `name` identifies objects from component relative environment, `java:comp/env`. If `@Resource` annotation has no attribute infer the name from class canonical name followed by field name, separated by slash ('/') - `${canonical-class-name}/${field-name}`.

## Resource Adapter
Resources are external services, like databases and messages queues, for which container is able to provide adapters that can be used by business logic to communicate with resource. 

A resource has a relative name, into component relative environment space, `java:comp/env`. In sample code, database connector name is `jdbc/database` and JNDI lookup is performed on `java:comp/env/jdbc/database`.

```java
import jakarta.annotation.Resource;
import javax.sql.DataSource;

public class Service {
	@Resource(name = "jdbc/database")
	private DataSource dataSource;
}
```

Resource adapter should be configured with connection properties, specific to runtime implementation. As an example, here is a database connector configuration in Tomcat context.

```xml
<Context reloadable="true">
	<Resource 
		name="jdbc/database"
		type="com.mchange.v2.c3p0.ComboPooledDataSource"
		factory="org.apache.naming.factory.BeanFactory"

		driverClass="net.sourceforge.jtds.jdbc.Driver"
		jdbcUrl="jdbc:jtds:sqlserver://database.host:1439/schema"

		auth="Container" 
		user="user" 
		password="secret" />
</Context>
```

## Simple Environment Entry
A simple environment entry is a runtime context parameter used to customize business logic. The environment entry values may be one of the following Java types: String, Character, Integer, Boolean, Double, Byte, Short, Long, and Float.

Resource name is relative to component environment. For example, if resource name is `service.name` a JNDI lookup is performed on `java:comp/env/service.name`.

```java
import jakarta.annotation.Resource;

public class Service {
	@Resource(name = "service.name")
	private String name;
}
```

Simple environment entries declaration depends on runtime implementation. As an example here is Tomcat context.

```xml
<Context reloadable="true">
	<Environment name="service.name" type="java.lang.String" value="Service Name" />
</Context>
```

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

---

- [Resource Module](Resource-Module)
- [Annotations](Annotations)
- [@PostConstruct](PostConstruct-Annotation)
- [@ContextParam](ContextParam-Annotation)

Last updated 1/9/2022.
