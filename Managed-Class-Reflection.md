In order to benefit from container provided services, class instances should be created via injection, usually using annotation. One can see injection as an enhanced Java `new` operator. Also, the same as with Java, there is the option to create instances `reflectively` using Tiny Container SPIs. This may be the only option to invoke a method when its name is known only at runtime, e.g. get method name from a configuration file, from user interface or from remote.
 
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

Using reflection on Tiny Container follows the same pattern as on Java: obtain managed class from which get the managed method by name and call `invoke` on an instance. For brevity, arguments and returned value are not included in code snippet.

## Working Example
The best way to learn how to use reflection is an working example. Here is a real world, but simplified example of how reflection is used, in this particular case on HTTP-RMI servlet. 

On HTTP request we have information about business method to invoke: service class name, method name and invocation arguments, serialized by order.

First we get service and method names from HTTP request and load service Java class. With Java class we obtains managed class from container and from managed class we get by name the managed method.

From managed method we get the formal parameter types, as defined by method signature, and use them to deserialize method invocation arguments from HTTP request. Once arguments loaded, obtain service instance from container and invoke the managed method.

Method invocation returned value is serialized back to client via HTTP response.

```Java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import js.tiny.container.http.ContentType;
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
		String methodName = getMethodName(httpRequest);

		Class<?> serviceClass = Classes.forOptionalName(serviceName);
		IManagedClass<?> managedClass = container.getManagedClass(serviceClass);
		IManagedMethod managedMethod = managedClass.getManagedMethod(methodName);

		Type[] formalParameters = managedMethod.getParameterTypes();
		ArgumentsReader argumentsReader = argumentsReaderFactory.getArgumentsReader(httpRequest, formalParameters);
		Object[] arguments = argumentsReader.read(httpRequest, formalParameters);

		Object instance = container.getInstance(managedClass);
		Object value = managedMethod.invoke(instance, arguments);

		ContentType contentType = valueWriterFactory.getContentTypeForValue(value);
		httpResponse.setStatus(HttpServletResponse.SC_OK);
		httpResponse.setContentType(contentType.getValue());

		ValueWriter valueWriter = valueWriterFactory.getValueWriter(contentType);
		valueWriter.write(httpResponse, value);
	}
}
```

Now, is probably clear that this kind of processing is not possible without reflection. This is in fact the rationales behind using managed classes and methods abstractions on Tiny Container.