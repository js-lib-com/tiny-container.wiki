Annotation `jakarta.ws.rs.core.Context` is used by [REST SSE](REST-SSE-Service) service to inject JAX-RS SSE context information into a class field or method parameter.

```java
public class EventService {
	@Context
	private Sse sse;
```

```java
public class EventService {
	@GET
	@Path("subscribe")
	@Produces("text/event-stream")
	public void subscribe(@Context SseEventSink eventSink) {
	}
}
```

## References
- [REST SSE Service](REST-SSE-Service)
- [Annotations](Annotations)

---
