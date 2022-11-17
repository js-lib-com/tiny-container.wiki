Resource Injection service initializes instance, non final fields from runtime environment; both resource adapters and simple environment entries are supported.

Environment configuration depends on specific runtime and allow application customization on the site. [@Resource](Resource-Annotation) annotation is used to inject environment values into instance fields.

## Resource Adapter
Resources are external services, like databases and messages queues, for which container is able to provide adapters that can be used by business logic to communicate with resource. 

A resource has a relative name, into component relative environment space, `java:comp/env`. In sample code, database connector name is `jdbc/database` and JNDI lookup is performed on `java:comp/env/jdbc/database`.

```java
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
The same holds true also for simple environment entries injection. See [good practice](Context-Parameter-Service#good-practice) alternative; although discussion is for [context parameter](Context-Parameter-Service) service it is applicable also to resource injection.

## Non Standard Alternative
Resource Injection service observes EJB specification and does not inject simple environment entries into static fields. Also supported Java types are limited to primitive types and related boxing classes. 

If business code portability is not an issue there is a non standard alternative, see [Context Parameter](Context-Parameter-Service) service.

## Project Integration
Resource Injection service is provided by `tiny-resource` module and need to be included into project runtime dependencies. Compile dependencies are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API) library that is included by container core.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-resource</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## References
- [Container Services](Container-Services)
- [Context Parameter Service](Context-Parameter-Service)
- [Resource Annotation](Resource-Annotation)

---
Last updated 1/9/2022.
