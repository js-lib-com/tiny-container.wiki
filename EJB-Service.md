Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. Remote managed class should be declared as [@Remote](Remote-Annotation).

## Server Application
On remote application implement a service with an interface declared as remote.

```java
@Remote
@PermitAll
public interface IHumanResourcesRemote {
	Employee getEmployee(int employeeID);
}
```

Implementation is private to server application and exposes remotely only services declared by remote interface.

```java
@Stateless
public class HumanResources implements IHumanResourcesRemote {
	public Employee getEmployee(int employeeID) {
		...
		return employee;
	}
}
```

## Client Application
On local application - acting as a client for remote application, inject remote interface.

```java
public class CustomerService {
	@EJB
	private IHumanResourcesRemote humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```

## Project Integration
On server application there is nothing to do since [@Remote](Remote-Annotation) annotation is provided by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API) that is included in every Tiny Container application.

Event Stream service is provided by `tiny-event-stream` module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-event-stream</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```
