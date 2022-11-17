Context Parameter service initializes class and instance, non final fields from runtime context. Context parameters configuration depends on specific runtime but the point is, they allow application customization on the site. Here is an example of Tomcat context parameters.

```xml
<Context reloadable="true">
	<Parameter name="service.name" value="Business Service" />
	<Parameter name="service.port" value="1964" />
</Context>
```

Annotation [`@ContextParam`](ContextParam-Annotation) is used to inject context parameters into static and instance fields. Context parameters are configured on runtime environment and loaded at container start. Parameter value is converted from string to field type; any Java type is supported as long there is a type converter registered.

```java
public class Service {
	@ContextParam(name = "service.name", mandatory = true)
	private static String name;

	@ContextParam(name = "service.port")
	private int port;
}
```

`@ContextParam` annotation has a mandatory `name` attribute and two optional attributes: `mandatory` with default to false and `parser` with default to null class.

By default runtime context parameter is not mandatory. If parameter is missing from runtime context, field is left to its compile time value, either default / null value or that explicitly initialized by code. Anyway, if `mandatory` attribute is configured to true, container throws `js.tiny.container.contextparam.NoContextParamException` if context parameter is missing.

## Good Practice
Context parameters injection is performed after instance creation and constructor execution. Therefore we cannot use injected fields into constructor. To  overcome this limitation uses [@PostConstruct](PostConstruct-Annotation) to complete instance initialization - container guarantees that post-construct handler is executed after context parameters injection.

```java
public class Service {
	@ContextParam(name = "service.name")
	private String name;

	public Service() {
		// name field is null
	}

	@PostConstruct
	private void postConstruct() {
		// name field is properly initialized
	}
}
```

On the other hand it is desirable to keep state immutable, when possible. Unfortunately context parameter injection does not support final fields.

Recommended solution is to keep all context parameters in a single managed instance and to inject it into service contructor.

```java
public class CT {
	@ContextParam(name = "service.name")
	private String name;

	@ContextParam(name = "service.port")
	private int port;

	// getters
}
```

This way service instance has only immutable state and there is no need for post-construct handler.

```java
public class Service {
	private final String name;
	private final int port;

	@Inject
	public Service(CT ct) {
		this.name = ct.getName();
		this.port = ct.getPort();
	}
}
```

## Type Conversion
Context parameter value is always string and is converted to target field type using converter provided by [j(s) Commons](https://github.com/js-lib-com/commons) library. Here are built-in converters: Boolean, Character, Byte, Short, Integer, Long, Float, Double, Enum, Date both java.util and java.sql, Time, Timestamp, Class, File, URL, URI, Locale, TimeZone and Charset. Boxed types apply also to related primitives.

If new type is needed, custom converters can be created and registered. But we need to consider two aspects:
- Registered custom converter is global per application with impact on all components using deserialization, e.g. JSON,
- Type to convert should be a value type, that is, a class that wrap a single value susceptible to be represented as a single string - a sort of data atom.

```java
public class LocalDateConverter implements Converter {
	public <T> T asObject(String string, Class<T> valueType) throws ConverterException {
		return (T) LocalDate.parse(string);
	}
}
```

Canonical pattern to register converters is global application class. Because `Application` class has priority 0, its [@PostConstruct](PostConstruct-Annotation) life cycle callback is executed before all other managed instances creation.

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
	@Inject
	private ConverterRegistry converterRegistry;

	@PostConstruct
	private void postConstruct() {
		converterRegistry.registerConverter(LocalDate.class, LocalDateConverter.class);
	}
```

## Type Parser
There is also the option to create custom context parameter parser, used specifically for parameter injection with no global impact.

```java
public class LocalDateParser implements ContextParam.Parser {
	public Object parse(String value) {
		return LocalDate.parse(value);
	}
}
```

Once parser defined we can configure it using `parser` attribute when declare context parameter injection.

```java
public class Service {
	@ContextParam(name = "creation.date", parser = LocalDateParser.class)
	private LocalDate creationDate;
}
```
## Container Exceptions
Tiny Container throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start if use `@ContextParam` annotation on a final field. 

Also throws [No Context Param Exception](Container-Exceptions#NoContextParamException) if a mandatory parameter is not defined on runtime context.

## Warning
Context Parameter service is using not standard [ContextParam Annotation](ContextParam-Annotation) annotation and should be avoided if business code portability is desired. If this is the case use [Resource Injection Service](Resource-Injection-Service).

## Project Integration
Context Parameter service is provided by `tiny-context-param` module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-context-param</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## References
- [Container Services](Container-Services)
- [Resource Injection Service](Resource-Injection-Service)
- [ContextParam Annotation](ContextParam-Annotation)

---
Last updated 1/12/2022.
