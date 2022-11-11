Annotation `jakarta.ws.rs.HttpMethod` is used by [REST Service](REST-Service) to indicate that the annotated method responds to certain HTTP requests. It can be used only on class methods.

```java
public class Service {
	@HttpMethod("POST")
	public void process() { }
}
```

`@HttpMethod` annotation is a member of an annotations family to define HTTP method used to access the resource. If no HTTP method is indicated container defaults to `GET`.

## Warning
It is developer responsibility to ensure HTTP method is valid. Container uses this value as it is and invalid HTTP method will make resource not accessible on runtime, in which case container return `404 Not Found`.

## References
- [REST Service](REST-Service)
- [DELETE Annotation](DELETE-Annotation)
- [GET Annotation](GET-Annotation)
- [POST Annotation](POST-Annotation)
- [PUT Annotation](PUT-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
