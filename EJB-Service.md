Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. Remote managed class should be declared as [@Remote](Remote-Annotation).

## Server Application
On remote application implement a service with an interface declared as remote.

```java
@Remote
@PermitAll
public interface IHumanResources {
	Employee getEmployee(int employeeID);
}
```

```java
@Stateless
public class HumanResources implements IHumanResources {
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
	private IHumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```