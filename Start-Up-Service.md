Create application scoped instances at container start up.

By default, all managed instances are created lazily, on the fly.

## Application
Application global state

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
	// global state
}
```