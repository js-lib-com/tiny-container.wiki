
```xml
<Context reloadable="true">

	<Resource 
		name="jdbc/db"
		type="com.mchange.v2.c3p0.ComboPooledDataSource"
		factory="org.apache.naming.factory.BeanFactory"

		driverClass="net.sourceforge.jtds.jdbc.Driver"
		jdbcUrl="jdbc:mysql://localhost:3306/schema" 

		auth="Container" 
		user="db-user" 
		password="db-password" />
		
	<Environment name="google.apikey" type="java.lang.String" value="api-keys" />
	<Environment name="proxy.host" type="java.lang.String" value="10.138.98.4" />
	<Environment name="proxy.port" type="java.lang.String" value="3128" />
		
</Context>
```
