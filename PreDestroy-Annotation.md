Annotation `jakarta.annotation.PreDestroy` is used to declare a clean up method on managed instances with scope. These pre-destroy hooks are actually executed when program flow exits the scope, e.g. on HTTP session closed or container shutdown. For managed instances without scope, that are destroyed by garbage collector, pre-destroy hook is not executed, even if declared.

Pre-destroy methods are used to flush internal state on persistent external memory and release external resources when container is shutdown. Since they prevent data loss and resources leak, pre-destroy methods should treated with respect, even if they are executed only on container graceful shutdown.

To declared a pre-destroy hook one should use `@PreDestroy` annotation on implementation class. Interface annotation is supported but it does not make too much sense to expose a pre-destroy hook.

```java
public class Service implements IService {
	@PreDestroy
	private void preDestroy() {
		// executed on container graceful shutdown for
		// internal state flush and external resources release
	}
}
```

There is not order guaranteed on pre-destroy hooks execution. Clean up logic should not rely on a particular order for managed instances destruction. As a rule of thumb every managed instance should only care about its own state and resources.

## Warning
`@PreDestroy` annotation is processed only for managed instances with scope. For managed instances without scope pre-destroy hook is not executed, even if declared.

## References
- [PostConstruct Annotation](PostConstruct-Annotation)
- [RequestScoped Annotation](RequestScoped-Annotation)
- [SessionScoped Annotation](RequestScoped-Annotation)
- [ApplicationScoped Annotation](ApplicationScoped-Annotation)
- [Singleton Annotation](Singleton-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
