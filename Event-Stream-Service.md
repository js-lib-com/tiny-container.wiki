W3C Server-Sent Events implementation. This is a proprietary implementation that uses long-running HTTP connections which each tied up a servlet thread, which is inefficient. Anyway, it still can be used for simple projects with up to one hundred concurrent clients and does not require asynchronous support from servlet container. For serious production use [REST SSE](REST-SSE-Service) which takes advantage of asynchronous mode.

## Back-end Service
Here is an echo service that can have one or multiple clients connected. When a client publish a message using REST request, it is pushed to all clients, including the sender.

Events stream manager is injected on service instance and takes care to push events to all connected clients.

```java
@ApplicationScoped
@Startup
@Remote
public class EchoService {
	@Inject
	private EventStreamManager eventStream;

	@POST
	@Path("publish/{message}")
	public void publish(@PathParam("message") String message) {
		eventStream.push(new ConsoleMessageEvent(message));
	}
}
```

Sent event has a single field, `text` used to convey event formatted text. This field is also known on client side. Sent event class should implement `com.jslib.lang.Event` to be accepted by events stream manager.

```java
public class ConsoleMessageEvent implements Event {
	private String text;

	public ConsoleMessageEvent(String text, Object... args) {
		this.text = String.format(text, args);
	}
}
```

As one can note, server logic has two not standard dependencies: `com.jslib.container.sse.EventStreamManager` and `com.jslib.lang.Event`. They both are resolved by including `tiny-event-stream` module into project, see [project integration](#Project-Integration).

## JavaScript Client
A Javascript client opens event source and displays to console the event message. After JSON deserialization we have an object with the fields sent from server, see above `ConsoleMessageEvent`. Event source is connected to server on `server.event` resource that is mapped by web deployment descriptor.

```javascript
document.addEventListener("DOMContentLoaded", () => {
	const ServerEvents = new EventSource("server.event");
	ServerEvents.addEventListener("ConsoleMessageEvent", event => console.log(JSON.parse(event.data).text));
});
```

## Java Client
There is an event stream client provided by [j(s) Net Client](https://github.com/js-lib-com/net-client/wiki) library that facilitates consuming an event stream. Just create and connect the client, register the events of interest and block processing event in an anonymous function.

Event stream from server remains opened till Ctrl-C in this this client or till is closed by a separated API provided by server application.

```java
public class Main {
	public static void main(String... args) throws IOException {
		URL eventStreamURL = new URL("http://localhost:8080/echo/server.event");
		try (EventStreamClient client = new EventStreamClient(eventStreamURL)) {
			client.addMapping(ConsoleMessageEvent.class);
			client.await(event -> System.out.println(event));
		}
	}
}
```

## Project Integration
Event Stream service is provided by `tiny-event-stream` module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-event-stream</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## Deployment Descriptor
Declare the event stream event and map it to an URL path. In example we use the fix `server.event` request path, that should be used by clients to open the events stream.

```xml
<web-app>
	<listener>
		<listener-class>com.jslib.container.servlet.TinyContainer</listener-class>
	</listener>

	<servlet>
		<servlet-name>event-stream</servlet-name>
		<servlet-class>com.jslib.container.sse.EventStreamServlet</servlet-class>
	</servlet>

	<servlet-mapping>
		<servlet-name>event-stream</servlet-name>
		<url-pattern>/server.event</url-pattern>
	</servlet-mapping>
</web-app>
```

## References
- [Container Services](Container-Services)
- [REST SSE Service](REST-SSE-Service)
- [Server-Sent Events Protocol](Server-Sent-Events-Protocol)

---
Last updated 1/9/2022.
