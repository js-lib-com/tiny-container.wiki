Annotation `jakarta.ws.rs.GET` is used by [REST Service](REST-Service) to indicate that the annotated method responds to HTTP GET requests. It can be used only on methods.

```java
public class Service {
	@GET
	public void process() { }
}
```

`@GET` annotation is a particular case of the [HttpMethod Annotation](HttpMethod-Annotation). It is a member of an annotations family to define HTTP method used to access the resource. If no HTTP method is defined container uses this annotation by default.

## References
- [REST Service](REST-Service)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [DELETE Annotation](DELETE-Annotation)
- [POST Annotation](POST-Annotation)
- [PUT Annotation](PUT-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
