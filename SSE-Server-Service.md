

## Back-end Service

```java
import jakarta.inject.Inject;
import jakarta.inject.Singleton;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.Context;
import jakarta.ws.rs.sse.Sse;
import jakarta.ws.rs.sse.SseBroadcaster;
import jakarta.ws.rs.sse.SseEventSink;

@Singleton
@Path("events")
public class EventsService {
	private final Sse sse;
	private final SseBroadcaster broadcaster;

	@Inject
	public EventsService(@Context Sse sse) {
		System.out.println("EventService(Sse)");
		this.sse = sse;
		this.broadcaster = sse.newBroadcaster();
	}

	@POST
	@Path("publish/{message}")
	public void publishMessage(@PathParam("message") String message) {
		broadcaster.broadcast(sse.newEvent(message));
	}

	@GET
	@Path("subscribe")
	@Produces("text/event-stream")
	public void subscribe(@Context SseEventSink eventSink) {
		broadcaster.register(eventSink);
	}
}

```
