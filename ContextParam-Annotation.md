Annotation `js.tiny.container.contextparam.ContextParam` is used to inject context parameters into static and instance fields. Context parameters are configured on runtime environment and loaded at container start. Parameter value is converted from string to field type; any Java type is supported as long there is a [type converter](#Type-Conversion) registered.

`@ContextParam` annotation has two attributes: mandatory `name` and optional `mandatory` with default to false.


By default context parameter is not mandatory. If parameter is missing from runtime context, field is left to its compile time value, either default / null value or that explicitly initialized by code. Anyway, if `mandatory` attribute is configured to true, container should throw runtime exception if context parameter is missing.

```java
public class Service {
	@ContextParam(name = "service.name", mandatory = true)
	private static String name;

	@ContextParam(name = "service.port")
	private int port;
}
```

Tiny Container takes care to convert context parameter string value into injected field type.

```xml
<Context reloadable="true">
	<Parameter name="service.name" value="Business Service" />
	<Parameter name="service.port" value="1964" />
</Context>
```

This annotation is not standard and should be avoided if business code portability is desired.

## Type Conversion
Context parameter value is always string and is converted to target field type using converter provided by [j(s) Commons](https://github.com/js-lib-com/commons) library. Here are built-in converters: Boolean, Character, Byte, Short, Integer, Long, Float, Double, Enum, Date both java.util and java.sql, Time, Timestamp, Class, File, URL, Locale, TimeZone and Charset. Boxed types apply also to related primitives.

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

---

- [Annotations](Annotations)

Last updated 1/10/2022.
