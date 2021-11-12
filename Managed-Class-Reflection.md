In order to benefit from container provided services, class instances should be created via injection, usually using annotation. One can see injection as an enhanced Java `new` operator. Also, the same as with Java, there is the option to create instances `reflectively` using Tiny Container SPIs. This may be the only option to invoke a method when its name is known only at runtime, e.g. get method name from a configuration file, from user interface or from remote.

Using reflection on Tiny Container follows the same pattern as on Java: obtain managed class from which get the managed method by name and invoke the method on an instance. For brevity arguments are not included in code snippet.
 
```java
import js.tiny.container.spi.IContainer;
import js.tiny.container.spi.IManagedClass;
import js.tiny.container.spi.IManagedMethod;

public class AppService {
	@Inject
	private IContainer container;
	
	public void process() {
		IManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
		// invoke a method at runtime when we know its name
		IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
		managedMethod.invoke(container.getInstance(managedClass));
	}
}
```
