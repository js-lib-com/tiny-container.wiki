This article is a guideline for writing custom container services.

On business logic, container [services](Container-Services) are declared using standard Jakarta EE [annotations](Annotations) and these services are demned to be standard. This is because business logic depending only on [j(s) EE API](https://github.com/js-lib-com/api/tree/master/jee-api) are portable on any Jakarta EE container. 

Anyway, there are couple optional services provided by Tiny Container and custom services are supported. In fact is a good practice to add a custom container service when there is functionality common to multiple business modules.

## Case Study
Lets consider a hypothetical automata for a central heating. There are two devices deployed into local network: a temperature sensor and an actuator. For both we have interfaces and we want a Java dynamic proxy that knows devices communication protocol. 

```java
public interface ISensor {
	double read();
}
```

```java
public interface IActuator {
	void turnON();

	vod turnOFF();
}
```

Here is our central heating automata with devices injected using an annotation provided by the container custom service we will create. An this is all on business code.

```java
@ApplicationScoped
public class CentralHeatingAutomata {
	@Device(host = "192.168.0.10")
	private ISensor temperatureSensor;

	@Device(host = "192.168.0.11")
	private IActuator centralHeating;

	@Schedule(second = "*/10")
	private void regulatoryLoop() {
		double temperature = temperatureSensor.read();
		if(temperature < 22.25) {
			centralHeating.turnON();
		}
		if(temperature > 22.75) {
			centralHeating.turnOFF();
		}
	}
}
```

The rest of this article will focus on container service creation and deployment.

## Service Annotation
First step in creating a container service is to decide annotations that should be used by business logic in order to actually use that container service. Ideally should use Jakarta EE annotations in which case custom container service should observe annotation specific behavior, as implemented by standard containers.

Anyway, custom annotations are acceptable. In our case it is `@Device` annotation and expected behavior is to create and inject a Java dynamic proxy using annotated interface.

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Device {
	String host();
}
```

## Implementation

```java
public class DevicesService implements IInstancePostConstructProcessor {
	@Override
	public Priority getPriority() {
		return Priority.INJECT;
	}

	@Override
	public <T> void onInstancePostConstruct(T instance) {
		final Class<?> implementationClass = instance.getClass();
		for (Field field : implementationClass.getDeclaredFields()) {
			Device annotation = field.getAnnotation(Device.class);
			if (annotation != null) {
				Object proxy = DeviceProxy.create(field.getType(), annotation.host());
				field.set(instance, proxy);
			}
		}
	}
}
```

```java
public class DeviceProxy implements InvocationHandler {
	public static Object create(Class<?> deviceInterface, String host) {
		final Class<?>[] interfaces = new Class[] { deviceInterface };
		final InvocationHandler handler = new DeviceProxy(host);
		return Proxy.newProxyInstance(DeviceProxy.class.getClassLoader(), interfaces, handler);
	}

	private final String host;

	public DeviceProxy(String host) {
		this.host = host;
	}

	@Override
	public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
		// here we know device host and remote action and parameters inferred from 'method' argument
		// perform device remote invocation using a client that knows the device protocol
	}
}
```

## Project Integration
