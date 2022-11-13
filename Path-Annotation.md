Identifies the URI path that a resource class or class method will serve requests for.

```java
@POST
@Path("hello/{name}/{age}")
@Produces("text/plain")
public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

## References
- [REST Service](REST-Service)
- [Annotations](Annotations)

---
