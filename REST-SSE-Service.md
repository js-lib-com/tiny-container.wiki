REST SSE service provides implementation for JAX-RS SSE API, both server and client. This is the normative alternative for the proprietary [Event Stream](Event-Stream-Service) implementation. REST SSE service is part of the [REST Service](REST-Service) module.

Tiny Container implementation for Server-Sent Events (SSE) is highly efficient and requires container servlet with asynchronous mode. When client opens an event stream, serving servlet is released immediately and client socket is kept opened using servlet asynchronous context. Client event stream, abstracted by SseEventSink interface, is registered to a broadcaster that have a processing loop running in an worker thread. Note that there is a single worker thread for all event streams registered to broadcaster.

## Back-end Service
Client obtain an event stream using a REST request to `subscribe` resource. Event sink interface is responsible for client interaction and is created by container, but is business logic responsibility to register it to the broadcaster. SSE broadcaster life cycle is also controlled by business logic: is created on post-construct and closed on pre-destroy. It is critical to close broadcaster.
 
Tiny Container SSE implementation supports only `application/json` media type. Anyway, when send outbound events the default media type is `MediaType#TEXT_PLAIN_TYPE` so, for portable code, builder should explicitly set it to `MediaType.APPLICATION_JSON_TYPE`.

```java
@ApplicationScoped
@Remote
public class EventService {
	private static final AtomicInteger eventID = new AtomicInteger();

	@Context
	private Sse sse;

	private SseBroadcaster broadcaster;

	@PostConstruct
	private void postConstruct() {
		broadcaster = sse.newBroadcaster();
		broadcaster.onClose(this::onEventSinkClose);
		broadcaster.onError(this::onEventSinkError);
	}

	@PreDestroy
	private void preDestroy() {
		broadcaster.close();
	}

	private void onEventSinkClose(SseEventSink eventSink) {
		...
	}

	private void onEventSinkError(SseEventSink eventSink, Throwable throwable) {
		...
	}

	@GET
	@Path("subscribe")
	@Produces("text/event-stream")
	public void subscribe(@Context SseEventSink eventSink) {
		broadcaster.register(eventSink);
	}

	@POST
	@Path("publish/{message}")
	public void publishMessage(@PathParam("message") String message) {
		OutboundSseEvent event = sse.newEventBuilder()
			.id(Integer.toString(eventID.getAndIncrement()))
			.name(ConsoleMessageEvent.class.getSimpleName())
			.mediaType(MediaType.APPLICATION_JSON_TYPE)
			.data(new ConsoleMessageEvent(message))
			.build();
		broadcaster.broadcast(event);
	}
}
```

Sent event has a single field, `text` used to convey event formatted text. This field is also known on client side.

```java
public class ConsoleMessageEvent {
	private String text;

	public ConsoleMessageEvent(String text, Object... args) {
		this.text = String.format(text, args);
	}
}
```

For completeness here is how event looks on wire: 
```
event:ConsoleMessageEvent\r\n
id:123\r\n
data:{"text":"message..."}\r\n
\r\n
```

## JavaScript Client
A Javascript client that opens the event source and displays the event messages to console. After JSON deserialization we have an object with the fields sent from server, see above `ConsoleMessageEvent`. Event source is connected to server on `/rest/subscribe` resource that is mapped by web deployment descriptor.

```javascript
document.addEventListener("DOMContentLoaded", () => {
	const events = new EventSource("/rest/subscribe");
	events.addEventListener("ConsoleMessageEvent", event => console.log(JSON.parse(event.data).text));
});
```

When register event listener we need to know event name set by server, in out case `ConsoleMessageEvent` - see `name` setter on outbound event builder from server code. If server does not send an explicit event name JavaScript client should use generic `message` event name.

```javascript
events.addEventListener("message", event => console.log(JSON.parse(event.data).text));
```

## Java Client
Not very clear on `jakarta.ws.rs.sse.InboundSseEvent#readData(Class)` class documentation but it seems there is a media type discovery heuristic or maybe 
JSON is the default media type. If wants to be sure one can use `#readData(Class, MediaType)` overload.

```java
public class Main {
	public static void main(String... args) throws InterruptedException {
		Client client = ClientBuilder.newClient();
		WebTarget target = client.target("http://localhost:8080/rest/subscribe");

		try (SseEventSource source = SseEventSource.target(target).build()) {
			source.register(
				// events consumer
				event -> System.out.println(event.readData(ConsoleMessageEvent.class)),
				// error handling
				error -> error.printStackTrace(),
				// events stream closed
				() -> System.out.println("Event stream closed.")
			);
			
			source.open();
			Thread.sleep(3600000); // consume events for one hour
		}
	}
}
```

## Project Integration
For server side, SSE service is provided by `tiny-rest` module and need to be included into project runtime dependencies. Compile dependencies are provided by standard Jakarta EE API.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-rest</artifactId>
	<version>1.3.2</version>
	<scope>runtime</scope>
</dependency>
```

JAX-RS SSE client is implemented by [Eclipse Jersey](https://eclipse-ee4j.github.io/jersey/) reference implementation. For client side need to include next dependencies.

```xml
<dependency>
	<groupId>org.glassfish.jersey.core</groupId>
	<artifactId>jersey-client</artifactId>
	<version>3.0.4</version>
</dependency>
<dependency>
	<groupId>org.glassfish.jersey.inject</groupId>
	<artifactId>jersey-hk2</artifactId>
	<version>3.0.4</version>
</dependency>
<dependency>
	<groupId>org.glassfish.jersey.media</groupId>
	<artifactId>jersey-media-sse</artifactId>
	<version>3.0.4</version>
</dependency>
<dependency>
	<groupId>org.glassfish.jersey.media</groupId>
	<artifactId>jersey-media-json-jackson</artifactId>
	<version>3.0.3</version>
</dependency>
```

## Deployment Descriptor
Deployment descriptor for REST SSE Service is identical with [REST Service](REST-Service#Deployment-Descriptor) only need to enable asynchronous mode. In our example we use `/rest/subscribe` request path to open the events stream that is resolved by configured URL pattern.

```xml
<web-app>
	<listener>
		<listener-class>com.jslib.container.servlet.TinyContainer</listener-class>
	</listener>

	<servlet>
		<servlet-name>rest-sse</servlet-name>
		<servlet-class>com.jslib.container.rest.RestServlet</servlet-class>
		<async-supported>true</async-supported>
	</servlet>

	<servlet-mapping>
		<servlet-name>rest-sse</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>
```

Please note that if there are any filters mapped to your asynchronous request then each of them also needs `<async-supported>true</async-supported>`.

## Known Limitations
1. Constructor `@Context` injection is not supported. So next piece of code will end in exception since `sse` argument is not injected and remains null.

```java
public class EventsService {
	private final SseBroadcaster broadcaster;
	private final OutboundSseEvent.Builder builder;

	public EventService(@Context Sse sse) {
		this.broadcaster = sse.newBroadcaster();
		this.builder = sse.newEventBuilder();
	}
}
```

2. Outbound event builder supports only `application/json` media type; current REST SSE service implementation throws `UnsupportedOperationException` if attempt to use another media type. Although Tiny Container always uses JSON event data serialization, for portable code is recommended to explicitly invoke `mediaType(MediaType.APPLICATION_JSON_TYPE)`.

```java
OutboundSseEvent event = sse.newEventBuilder()
	.mediaType(MediaType.APPLICATION_JSON_TYPE)
	.data(new ConsoleMessageEvent(message))
	.build();
```

3. Outbound event builder does not support typed data setters: `OutboundSseEvent.Builder#data(Class type, Object data)` and `OutboundSseEvent.Builder#data(GenericType type, Object data)`. Attempt to use any of them will rise `UnsupportedOperationException`.

## References
- [Container Services](Container-Services)
- [REST Service](REST-Service)
- [ApplicationScoped Annotation](ApplicationScoped-Annotation)
- [Remote Annotation](Remote-Annotation)
- [Path Annotation](Path-Annotation)
- [Context Annotation](Context-Annotation)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [Produces Annotation](Produces-Annotation)
- [PostConstruct Annotation](PostConstruct-Annotation)
- [PreDestroy Annotation](PreDestroy-Annotation)

---
Last updated 1/9/2022.
