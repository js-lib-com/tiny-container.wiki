Mark non final fields for initialization from runtime context parameter. Context parameters are configured on runtime environment and loaded at container start. Both static and instance fields can be initialized from context.

By default context parameter is not mandatory. If parameter is missing from runtime context, field is left to its compile time value, either default / null value or that explicitly initialized by code. Anyway, if `mandatory` attribute is configured to true, container should throw runtime exception if context parameter is missing.

```java
public class Service {
	@ContextParam(value = "service.name", mandatory = true)
	private static String name;

	@ContextParam("service.port")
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

---

- [Annotations](Annotations)
