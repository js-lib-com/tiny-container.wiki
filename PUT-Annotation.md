Annotation `jakarta.ws.rs.PUT` is used by [REST Service](REST-Service) to indicate that the annotated method responds to HTTP PUT requests. It can be used only on methods.

```java
public class Service {
	@PUT
	public void process() { }
}
```

`@PUT` annotation is a particular case of the [HttpMethod Annotation](HttpMethod-Annotation). It is a member of an annotations family to define HTTP method used to access the resource. If no HTTP method is indicated container defaults to `GET`.

## References
- [REST Service](REST-Service)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [DELETE Annotation](DELETE-Annotation)
- [GET Annotation](GET-Annotation)
- [POST Annotation](POST-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
