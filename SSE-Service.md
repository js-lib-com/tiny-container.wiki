Implementation for JAX-RS SSE API, both server and client. This is the normative but a little verbose alternative for the proprietary [Event Stream](Event-Stream-Service) implementation.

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
WRONG: here is about tiny container sse not jersey implementation.

Declare Jersey servlet and its request mapping. Also declare business logic packages to scan for JAX-RS and CDI annotations - in our case demo package `com.jslib.demo`.

```xml
<web-app>
	<servlet>
		<servlet-name>jersey-servlet</servlet-name>
		<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
		<init-param>
			<param-name>jersey.config.server.provider.packages</param-name>
			<param-value>com.jslib.demo</param-value>
		</init-param>
		<load-on-startup>0</load-on-startup>
		<async-supported>true</async-supported>
	</servlet>

	<servlet-mapping>
		<servlet-name>jersey-servlet</servlet-name>
		<url-pattern>/*</url-pattern>
	</servlet-mapping>
</web-app>
```
It is critical to enable asynchronous support to Jersey servlet using `async-supported`, otherwise servlet start fails with exception.

```
jakarta.ws.rs.ProcessingException: Attempt to suspend a connection of an asynchronous request failed in the underlying container.
```
