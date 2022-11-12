Defines the media type(s) that the methods of a resource class can produce. If not specified then a container will assume that any type can be produced.

The `javax.ws.rs.Consumes` annotation is used by [REST Service](REST-Service) to specify which media types a resource can accept, or consume. `@Consumes` annotation has a comma separated lists of media type, for example `{"image/jpeg", " image/png"}` but is not uncommon to have a single value - `application/json`, in which case brackets are optional.

`@Consumes` annotation can be applied to class level, in which case all the methods accept the specified media types by default. 

```java
@Consumes({"image/jpeg", "image/gif ", " image/png"})
public class Service {
	public void process() { }
}
```

If `@Consumes` is applied at the method level, it overrides any `@Consumes` annotations applied at the class level.

```java
@Consumes({"image/jpeg", "image/gif ", " image/png"})
public class Service {
	@Consumes("application/json")
	public void process() { }
}
```

If `@Consumes` annotation is not specified at all, container assumes that any media type is acceptable.

## Warning
It is developer responsibility to ensure that `@Consumes` annotation value is a valid media type. If value is invalid there is no exception and container ignores annotation all together.

## References
- [REST Service](REST-Service)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
