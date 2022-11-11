Annotation `jakarta.ws.rs.POST` is used by [REST Service](REST-Service) to indicate that the annotated method responds to HTTP POST requests. It can be used only on methods.

```java
public class Service {
	@POST
	public void process() { }
}
```

`@POST` annotation is a particular case of the [HttpMethod Annotation](HttpMethod-Annotation). It is a member of an annotations family to define HTTP method used to access the resource. If no HTTP method is indicated container defaults to `GET`.

## References
- [REST Service](REST-Service)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [DELETE Annotation](DELETE-Annotation)
- [GET Annotation](GET-Annotation)
- [PUT Annotation](PUT-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
