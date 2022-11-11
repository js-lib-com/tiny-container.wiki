Indicates that the annotAnnotation `javax.ws.rs.DELETE` is used by [REST Service](REST-Service) to indicate that the annotated method responds to HTTP DELETE requests. It can be used only on methods.

```java
public class Service {
	@DELETE
	public void process() { }
}
```

`@DELETE` annotation is a particular case of the [HttpMethod Annotation](HttpMethod-Annotation). It is a member of an annotations family to define HTTP method used to access the resource. If no HTTP method is indicated container defaults to `GET`.

## References
- [REST Service](REST-Service)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [GET Annotation](GET-Annotation)
- [POST Annotation](POST-Annotation)
- [PUT Annotation](PUT-Annotation)
- [Annotations](Annotations)

---
ated method responds to HTTP POST requests.