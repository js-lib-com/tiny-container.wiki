Annotation `javax.ws.rs.Path` is used by [REST Service](REST-Service) to declare URL path for resource methods. `@Path` annotation works closely with [PathParam](PathParam-Annotations) annotation to declare URL path templates - paths that contain variables.

`@Path` annotation can be declared on service classes and / or resource methods. If both are declared they are concatenated. Only `@Path` annotation from resource methods can have variables and only if `@PathParam` are present. For the other types of parameters annotations path variables are not supported.

```java
@Path("/service")
public class Service {
	@Path("/hello/{name}/{age}")
	public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	}
}
```

To invoke above resource method use an URL like this: `http://server.com/rest/service/hello/Iulian%20Rotaru/58`.

## References
- [REST Service](REST-Service)
- [PathParam Annotation](PathParam-Annotation)
- [Annotations](Annotations)

---
