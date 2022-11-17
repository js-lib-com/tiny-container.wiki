Annotation `js.tiny.container.contextparam.ContextParam` is used to inject context parameters into static and instance fields. Context parameters are configured on runtime environment and loaded at container start. Parameter value is converted from string to field type; any Java type is supported as long there is a [type converter](Context-Parameter-Service#Type-Conversion) registered.

`@ContextParam` annotation has a mandatory `name` attribute and two optional attributes: `mandatory` with default to false and `parser` with default to null class.

By default runtime context parameter is not mandatory. If parameter is missing from runtime context, field is left to its compile time value, either default / null value or that explicitly initialized by code. Anyway, if `mandatory` attribute is configured to true, container throws `js.tiny.container.contextparam.NoContextParamException` if context parameter is missing.

```java
public class Service {
	@ContextParam(name = "service.name", mandatory = true)
	private static String name;

	@ContextParam(name = "service.port")
	private int port;
}
```

Tiny Container takes care to convert context parameter string value into injected field type. See [type converter](Context-Parameter-Service#Type-Conversion) for supported types and custom converters.

```xml
<Context reloadable="true">
	<Parameter name="service.name" value="Business Service" />
	<Parameter name="service.port" value="1964" />
</Context>
```

There is also the option to create custom parser and to configure it using `parser` attribute. See [type parser](Context-Parameter-Service#Type-Parser) for custom parser usage.

```java
public class Service {
	@ContextParam(name = "creation.date", parser = LocalDateParser.class)
	private LocalDate creationDate;
}
```

## Instance Initialization
When a managed class uses context parameters injection, its constructor cannot complete instance state initialization. This is because field injection occurs `after` instance construction.

The workaround is to finalize instance initialization on [@PostConstruct](PostConstruct-Annotation) life cycle callback.
 
```java
@ApplicationScoped
public class Service {
	@ContextParam(name = "service.name")
	private String name;

	public Service() {
		// name is null
	}

	@PostConstruct
	private void postConstruct() {
		// name is initialized and can be used
	}
}
```

See [good practice](Context-Parameter-Service#good-practice) alternative.

## Exceptions
Tiny Container throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start if use `@ContextParam` annotation on a final field. 

Also throws [No Context Param Exception](Container-Exceptions#NoContextParamException) if a mandatory parameter is not defined on runtime context.

## Warning
This annotation is not standard and should be avoided if business code portability is desired.

## References
- [Context Parameter Service](Context-Parameter-Service)
- [Annotations](Annotations)

---
Last updated 1/10/2022.
