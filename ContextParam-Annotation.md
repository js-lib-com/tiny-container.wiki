Annotation `js.tiny.container.contextparam.ContextParam` is used to inject context parameters into static and instance fields. Context parameters are configured on runtime environment and loaded at container start. Parameter value is converted from string to field type; any Java type is supported as long there is a [converter](#Type-Conversion) registered.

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
Context parameter value is always string that is converted to field type using converter provided by [j(s) Commons](https://github.com/js-lib-com/commons) library. There are a bunch of built-in converters provided including ISO 8601 date, file, URL, collections, maps, etc., but new converters can be created.

```java
public class LocalDateConverter implements Converter {
	public <T> T asObject(String string, Class<T> valueType) throws ConverterException {
		return (T) LocalDate.parse(string);
	}
}
```

Newly created converter class should be registered.

```java
ConverterRegistry.getInstance().registerConverter(LocalDate.class, LocalDateConverter.class);
```

```java
public class Service {
	@ContextParam(name = "creation.date", converter = LocalDateConverter.class)
	private static LocalDate creationDate;
}
```
---

- [Annotations](Annotations)
