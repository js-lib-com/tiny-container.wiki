Annotation `jakarta.ws.rs.core.Context` is used by [REST SSE](REST-SSE-Service) service to inject JAX-RS SSE context information into a class field or method parameter.

There are two distinct uses cases for JAX-RS SSE `@Context` annotation. First is to inject SSE context into an event service field.

```java
public class EventService {
	@Context
	private Sse sse;
```

The second use case for `@Context` annotation is to inject SSE event sink into client subscribe.

```java
public class EventService {
	@GET
	@Path("subscribe")
	@Produces("text/event-stream")
	public void subscribe(@Context SseEventSink eventSink) {
	}
}
```

## Warning
Current container implementation does not supports method injection for `@Context` annotation.

## References
- [REST SSE Service](REST-SSE-Service)
- [Annotations](Annotations)

---
Last updated 1/9/2022.
