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