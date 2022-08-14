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

## Project Integration
Server application has a compile time dependency on [@Remote](Remote-Annotation) annotation that is provided by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API), included in every Tiny Container application.

On runtime depends on `http-rmi` module that should be included.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-http-rmi</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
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
Client application has a compile time dependency on [@EJB](EJB-Annotation) annotation that is provided by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API), included in every Tiny Container application.

On runtime depends on `ejb` module that should be included.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-ejb</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```
