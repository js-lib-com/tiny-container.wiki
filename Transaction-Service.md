Transaction service provides declarative transaction boundaries, both mutable and immutable, on managed methods. It does support only local transactions, i.e. transactions performed on a single data source. For distributed transactions one may need to use an application server, like [Wildfly](https://www.wildfly.org/), or [Spring](https://spring.io/) platform.

To add transactional support to a  managed class one should annotate the interface or implementation class with [@Transactional](Transactional-Annotation) annotation. A managed class annotated with `@Transactional` annotation is named a transactional managed class. A transactional managed class can use only a single persistence unit, with the name declared as `schema` element of the `@Transactional` annotation.

Usually `@Transactional` annotation is applied to entire class, in which case all public methods become transactional. There may be cases where business logic is mixed with transactional methods, in which case `@Transactional` annotation can be applied to individual methods; `@Transactional` annotation on protected or private method is silently ignored.

```java
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

`@Transactional` annotation has an optional `schema` element; a schema simply groups together a number of resource objects. This allows to limit the scope of resource objects accessible from a transaction boundaries. Depending on implementation, transactional schema can have alternative names, e.g. JPA name it persistence unit.

Here is an implementation of above transactional interface, using [JPA](#jpa) entity manager for actual persistence workload.

```java
public class CustomerDao implements ICustomerDao {
	private final EntityManager em;

	@Inject
	public CustomerDao(EntityManager em) {
		this.em = em;
	}

	...
}
```

## Immutable Transaction
`@Transactional` annotation may be accompanied by [@Mutable](Mutable-Annotation) and [@Immutable](Immutable-Annotation) annotations to control which method are actually mutable. An immutable transaction is more lightweight, therefore this mutable control is a sort of optimization.

Note that transactional managed classes are by default mutable. One can use `@Immutable` annotation to reverse this behavior and `@Mutable` annotation to select only desired methods.

```java
@Transactional(schema = "customer")
@Immutable
public interface ICustomerDao {
	@Mutable
	public void create(Customer customer) {
	}
}
```

## JPA
JPA - Jakarta Persistence API is the normative specification for persistence services into both standard and enterprise editions; Tiny Container transaction service is in fact a thin wrapper for JPA services.

JPA requires that persistence unit to be declared into `MTA-INF/persistence.xml` file. Note that persistence unit name matches above transactional schema - that is, both are `customer`. Also, transaction type is always `RESOURCE_LOCAL`. 

```xml
<persistence 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_2.xsd" 
	version="2.2" 
	xmlns="http://java.sun.com/xml/ns/persistence">
	<persistence-unit name="customer" transaction-type="RESOURCE_LOCAL">
		<non-jta-data-source>java:comp/env/jdbc/customer</non-jta-data-source>
		<shared-cache-mode>NONE</shared-cache-mode>

		<class>com.jslib.demo.CustomerData</class>
	</persistence-unit>
</persistence>
```

Non-JTA data source is the JDNI name and should be declared as resource on runtime context. Here a Tomcat example; note that resource name `jdbc/customer` matches persistence unit data source name, relative to `java:comp/env/`.

```xml
<Context>
	<Resource 
		name="jdbc/customer"
		type="com.mchange.v2.c3p0.ComboPooledDataSource"
		factory="org.apache.naming.factory.BeanFactory"

		driverClass="net.sourceforge.jtds.jdbc.Driver"
		jdbcUrl="jdbc:jtds:sqlserver://database.host:1439/customer"

		auth="Container" 
		user="user" 
		password="secret" />
</Context>
```

There are currently two major JPA implementations: [Hibernate](https://hibernate.org/) and [EclispeLink](https://www.eclipse.org/eclipselink/). It seems that EclipseLink is the JPA reference implementation.

To integrate EclipseLink into application we need to declare injection binding for entity manager implementation.  Here is an example for application descriptor - `WEB-INF/app.xml` file.

```xml
<app>
	<binding bind="jakarta.persistence.EntityManager" to="com.jslib.transaction.eclipselink.EntityManagerImpl" />
	...
</app>
```

## Multiple Databases
While is true that Tiny Container transaction service does not support distributed transactions, application can still use multiple databases, more accurately multiple data sources.

For that developer need to declare multiple persistence unit sections on `META-INF/persistence.xml` file, of course with unique names. Then need to create a transactional managed class for every persistence unit - a transactional managed class still deals only with a single persistence unit.

## Implicit Proxy
Because `@Transactional` annotation is [implicit proxy](Transactional-Annotation#implicit-proxy), container knows to create a Java dynamic proxy when instantiate transactional managed class. The proxy handler takes care to execute managed method within transaction boundaries.

This render [@ManagedBean](ManagedBean-Annotation) superfluous and as a consequence it can be omitted.

## Project Integration
Transaction service is provided by `tiny-transaction` module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-transaction</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

If persistence provider is EclipseLink need also to include next runtime dependency:

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-eclipselink</artifactId>
	<version>1.1.2</version>
	<scope>provided</scope>
</dependency>
```

## References
- [Container Services](Container-Services)
- [Transactional Annotation](Transactional-Annotation)
- [Immutable Annotation](Immutable-Annotation)
- [Mutable Annotation](Mutable-Annotation)
- [Annotations](Annotations)

---
Last updated 1/14/2022.
