Implementation for JAX-RS SSE API, both server and client. It extends [REST Service](REST-Service).

This is the normative, but a little verbose, alternative for the proprietary [Event Stream](Event-Stream-Service) implementation.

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

## Java Client

```java
import jakarta.ws.rs.client.Client;
import jakarta.ws.rs.client.ClientBuilder;
import jakarta.ws.rs.client.WebTarget;
import jakarta.ws.rs.sse.SseEventSource;

public class Main {
	public static void main(String... args) throws InterruptedException {
		Client client = ClientBuilder.newClient();
		WebTarget target = client.target("http://localhost:8080/jersey/events/subscribe");

		try (SseEventSource source = SseEventSource.target(target).build()) {
			source.register(
					// events consumer
					event -> System.out.println(event),
					// error
					error -> error.printStackTrace(),
					// done
					() -> System.out.println("Event stream closed."));

			source.open();
			Thread.sleep(3600000); // consume events for one hour
		}
	}
}
```

## Project Integration
SSE service is provided by `tiny-sse` module and need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-sse</artifactId>
	<version>1.3.2</version>
	<scope>runtime</scope>
</dependency>
```

## Deployment Descriptor
Declare the event stream event and map it to an URL path. In example we use the fix `server.event` request path, that should be used by clients to open the events stream.

```xml
<web-app>
	<servlet>
		<servlet-name>event-stream</servlet-name>
		<servlet-class>js.tiny.container.net.EventStreamServlet</servlet-class>
	</servlet>

	<servlet-mapping>
		<servlet-name>event-stream</servlet-name>
		<url-pattern>/server.event</url-pattern>
	</servlet-mapping>
</web-app>
```
