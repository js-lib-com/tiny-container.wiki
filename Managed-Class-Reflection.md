In order to benefit from container provided services, class instances should be created via injection, usually using annotation. One can see injection as an enhanced Java `new` operator. Also, the same as with Java, there is the option to create instances `reflectively` using Tiny Container SPIs. This may be the only option to invoke a method when its name is known only at runtime, e.g. get method name from a configuration file, from user interface or from remote.

Using reflection on Tiny Container follows the same pattern as on Java: obtain managed class from which get the managed method by name and call `invoke` on an instance. For brevity, arguments and returned value are not included in code snippet.
 
```java
import js.tiny.container.spi.IContainer;
import js.tiny.container.spi.IManagedClass;
import js.tiny.container.spi.IManagedMethod;

public class AppService {
	@Inject
	private IContainer container;
	
	public void process() {
		IManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
		IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
		managedMethod.invoke(container.getInstance(managedClass));
	}
}
```

## Working Example
Here is a real world, but simplified example of how reflection is used, in this particular case on HTTP-RMI servlet. 

On HTTP request we have information about business method to invoke: service class name, method name and invocation arguments, serialized by order.

```Java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import js.tiny.container.http.encoder.ArgumentsReader;
import js.tiny.container.http.encoder.ArgumentsReaderFactory;
import js.tiny.container.http.encoder.ValueWriter;
import js.tiny.container.http.encoder.ValueWriterFactory;

import js.tiny.container.servlet.ITinyContainer;
import js.tiny.container.spi.IManagedClass;
import js.tiny.container.spi.IManagedMethod;

public class HttpRmiServlet {
	private transient ITinyContainer container;
	private final ArgumentsReaderFactory argumentsReaderFactory;
	private final ValueWriterFactory valueWriterFactory;

	public void service(HttpServletRequest httpRequest, HttpServletResponse httpResponse) throws IOException, ServletException {
		String serviceName = getInterfaceName(httpRequest);
		Class<?> serviceClass = Classes.forOptionalName(serviceName);

		IManagedClass<?> managedClass = container.getManagedClass(serviceClass);
		IManagedMethod managedMethod = managedClass.getManagedMethod(methodName);

		final Type[] formalParameters = managedMethod.getParameterTypes();
		ArgumentsReader argumentsReader = argumentsReaderFactory.getArgumentsReader(httpRequest, formalParameters);
		Object[] arguments = argumentsReader.read(httpRequest, formalParameters);

		Object instance = container.getInstance(managedClass);
		Object value = managedMethod.invoke(instance, arguments);

		ValueWriter valueWriter = valueWriterFactory.getValueWriter(contentType);
		valueWriter.write(httpResponse, value);
	}
}
```
