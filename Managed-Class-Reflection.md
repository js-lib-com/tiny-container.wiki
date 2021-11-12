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

Using reflection on Tiny Container follows the same pattern as on Java: obtain managed class from which get the managed method by name and call `invoke` on an instance. For brevity, exceptions, arguments and returned value are not included in code snippet.

## Method Names
Managed classes does not allow for method overloaded because Tiny Container should be able to interoperate with code written in programming languages without overloading, e.g. JavaScript. This simplifies managed method retrieval using reflection since it is sufficient to know only the method name - not the full signature.

## Working Example
The best way to learn how to use reflection is an working example. Here is a real world, but simplified example of how reflection is used, in this particular case on HTTP-RMI servlet. 

On HTTP request we have information about business method to invoke: service class name, method name and invocation arguments, serialized by order.

First we get service and method names from HTTP request and load service Java class. With Java class we obtains managed class from container and from managed class we get by name the managed method.

From managed method we get the formal parameter types, as defined by method signature, and use them to deserialize method invocation arguments from HTTP request. Once arguments loaded, obtain service instance from container and invoke the managed method.

Method invocation returned value is serialized back to client via HTTP response.

```Java
public class HttpRmiServlet {
	private ITinyContainer container;
	private ArgumentsReaderFactory argumentsReaderFactory;
	private ValueWriterFactory valueWriterFactory;

	public void service(HttpServletRequest request, HttpServletResponse response) {
		String serviceName = getInterfaceName(request);
		String methodName = getMethodName(request);

		Class<?> serviceClass = Classes.forName(serviceName);
		IManagedClass<?> managedClass = container.getManagedClass(serviceClass);
		IManagedMethod managedMethod = managedClass.getManagedMethod(methodName);

		Type[] parameters = managedMethod.getParameterTypes();
		ArgumentsReader argumentsReader = argumentsReaderFactory.getArgumentsReader(request, parameters);
		Object[] arguments = argumentsReader.read(request, formalParameters);

		Object instance = container.getInstance(managedClass);
		Object value = managedMethod.invoke(instance, arguments);

		ContentType contentType = valueWriterFactory.getContentTypeForValue(value);
		httpResponse.setStatus(HttpServletResponse.SC_OK);
		httpResponse.setContentType(contentType.getValue());

		ValueWriter valueWriter = valueWriterFactory.getValueWriter(contentType);
		valueWriter.write(response, value);
	}
}
```

Now, is probably clear that this kind of processing is not possible without reflection. This is in fact the main reason for using managed classes and methods abstractions on Tiny Container.