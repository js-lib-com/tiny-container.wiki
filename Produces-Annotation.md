Defines the media type(s) that the methods of a resource class can produce. If not specified then a container will assume that any type can be produced.

The `javax.ws.rs.Produces` annotation is used by [REST Service](REST-Service) to specify which media types a resource can produce. `@Produces` annotation has a comma separated lists of media type, for example `{"image/jpeg", " image/png"}` but is not uncommon to have a single value - `application/json`, in which case brackets are optional.

`@Produces` annotation can be applied to class level, in which case all the methods produce the specified media types, by default. 

```java
@Produces({"image/jpeg", "image/gif ", " image/png"})
public class Service {
	public void process() { }
}
```

If `@Produces` is applied at the method level, it overrides any `@Produces` annotations applied at the class level.

```java
@Consumes({"image/jpeg", "image/gif ", " image/png"})
public class Service {
	@Consumes("application/json")
	public void process() { }
}
```

If `@Produces` annotation is not specified at all, container assumes that any media type can be produced.

## Warning
It is developer responsibility to ensure that `@Consumes` annotation value is a valid media type. If value is invalid there is no exception and container ignores annotation all together.

## References
- [REST Service](REST-Service)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
