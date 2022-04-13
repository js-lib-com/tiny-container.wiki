Libraries used by Tiny Container can be grouped into:
- utility classes providing common functionality,
- set of simplified APIs,
- injector based on Java Inject API,
- Apache files upload.

Except files upload from Apache, all libraries are provided by [java(script) project](https://github.com/js-lib-com).

## Compile
Here is the complete libraries list of the current Tiny Container implementation:

| Library | Version | Description |
|---------|---------|-------------|
| [j(s) Commons](https://github.com/js-lib-com/commons) | 1.3.1 | Common Java functionality for `j(s)-lib` ecosystem. |
| [j(s) EE API](https://github.com/js-lib-com/api/tree/master/jee-api) | 1.0 | Reduced version of the Jakarta EE API, both Jakarta EE and legacy Java2 EE. |
| [j(s) Servlet API](https://github.com/js-lib-com/api/tree/master/servlet-api) | 1.0 | Simplified version of the Java Servlet API. |
| [j(s) DOM API](https://github.com/js-lib-com/api/tree/master/dom-api) | 1.2 | Simplified X(HT)ML DOM Interface. |
| [j(s) JSON API](https://github.com/js-lib-com/api/tree/master/json-api) | 2.1 | JSON Parser and Serializer. |
| [j(s) Template API](https://github.com/js-lib-com/api/tree/master/template-api) | 1.1 | Declarative Templates Engine. |
| [j(s) Transaction API](https://github.com/js-lib-com/api/tree/master/transaction-api) | 1.3 | Simple Local Transaction API. |
| [Commons FileUpload](https://commons.apache.org/proper/commons-fileupload/) | 1.3.3 | The Commons FileUpload package makes it easy to add robust, high-performance, file upload capability to your servlets and web applications. |
| [Commons IO](https://commons.apache.org/proper/commons-io/) | 2.2 | Apache Commons IO is a library of utilities to assist with developing IO functionality. |

## Runtime
Because of modular nature of Tiny Container, the list of runtime dependencies of an application depends on the actual used modules. 

| Library | Version | Description |
|---------|---------|-------------|
| [j(s) Injector](https://github.com/js-lib-com/injector) | 1.0.0 | Dependency injector based on `jakarta.inject` annotations. |
| [j(s) JSON](https://github.com/js-lib-com/json-impl) | 2.1.0 | Reference Implementation for j(s)-lib JSON API. |
| [j(s) DOM](https://github.com/js-lib-com/dom-impl) | 1.2.0 | Reference implementation for Simplified X(HT)ML DOM Interface. |
| [j(s) log4j](https://github.com/js-lib-com/log4j) | 1.3.0 | Provider implementation of j(s)-lib logger based on log4j-1.2.16. |
| [j(s) EclipseLink](https://github.com/js-lib-com/transaction.eclipselink) | 1.1.1 | EclipseLink implementation of j(s)-lib transaction API. |

## Project Integration

Dependency injector based on `jakarta.inject` annotations.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-injector</artifactId>
	<version>1.0.0</version>
	<scope>runtime</scope>
</dependency>
```

Reference Implementation for j(s)-lib JSON API.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-json</artifactId>
	<version>2.1.0</version>
	<scope>runtime</scope>
</dependency>
```

Reference implementation for Simplified X(HT)ML DOM Interface.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-dom</artifactId>
	<version>1.2.0</version>
	<scope>runtime</scope>
</dependency>
```

Provider implementation of j(s)-lib logger based on log4j-1.2.16.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-log4j</artifactId>
	<version>1.3.0</version>
	<scope>runtime</scope>
</dependency>
```

EclipseLink Implementation of j(s)-lib Transaction API.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-eclipselink</artifactId>
	<version>1.1.1</version>
	<scope>runtime</scope>
</dependency>
```

Client for services provided by Tiny Container via HTTP-RMI protocol and for W3C events stream.
```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-net-client</artifactId>
	<version>1.3.0</version>
	<scope>compile</scope>
</dependency>
```

---
Last updated 4/11/2022
