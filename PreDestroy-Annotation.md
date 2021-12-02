`javax.annotation.PreDestroy` annotation is used to declare a clean up method on managed instances with scope. These pre-destroy hooks are actually executed only for scoped instances that are still active when container is shutdown. For managed instances without scope, that are destroyed by garbage collector, pre-destroy hook is not executed, even if declared.

Pre-destroy methods are used to flush internal state on persistent external memory and release external resources when container is shutdown. Since they prevent data loss and resources leak, pre-destroy methods should treated with respect, even if they are executed only on container graceful shutdown.

```java
public class Service implements IService {
	@PreDestroy
	private void preDestroy() {
		// executed on container graceful shutdown for
		// internal state flush and external resources release
	}
}
```

To declared a pre-destroy hook one should use `@PreDestroy` annotation on implementation class. Interface annotation is supported but it does not make too much sense to expose a pre-destroy hook.

## Warning
`javax.annotation.PreDestroy` annotation is processed only for managed instances with scope that are still active on container graceful shutdown.

