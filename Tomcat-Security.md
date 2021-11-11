
```xml
<Realm className="org.apache.catalina.realm.JNDIRealm"
  connectionURL="ldap://sndc01.eonsn.ro/DC=eonsn,DC=ro"
  connectionName="CN=ammsbind,OU=Service Accounts,OU=CS,OU=MT,DC=eonsn,DC=ro"
  connectionPassword="Start123$"
  userSearch="(&amp;(userPrincipalName={0}@eonsn.ro)(objectClass=user))"
  userSubtree="true"
  referrals="follow"
  allRolesMode="authOnly"
/>
```

```
	<security-constraint>
		<web-resource-collection>
			<web-resource-name>all resources</web-resource-name>
			<url-pattern>*.htm</url-pattern>
			<url-pattern>*.js</url-pattern>
		</web-resource-collection>
		<auth-constraint>
			<role-name>*</role-name>
		</auth-constraint>
	</security-constraint>

	<security-role>
		<description>All roles</description>
		<role-name>*</role-name>
	</security-role>
	
	<login-config>
		<auth-method>BASIC</auth-method>
		<realm-name>Business Service</realm-name>
	</login-config>

```