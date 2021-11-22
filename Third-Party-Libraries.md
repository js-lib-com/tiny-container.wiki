Libraries used by Tiny Container can be grouped into:
- utility classes providing common functionality,
- set of simplified APIs,
- injector based on Java Inject API,
- Apache files upload.

Except files upload from Apache all libraries are provided by [java(script) project](https://github.com/js-lib-com).

Because of modular nature of Tiny Container, the list of third party dependencies of an application depends on the actual used modules. Here is the complete libraries list of the current Tiny Container implementation:

| Library | Version | Description |
|---------|---------|-------------|
| [j(s) Commons](https://github.com/js-lib-com/commons) | 1.3.1-SNAPSHOT | Common Java functionality for `j(s)-lib` ecosystem. |
| [j(s) Java EE API](https://github.com/js-lib-com/api/tree/master/java-ee-api) | 1.0-SNAPSHOT | Simplified version of the Java EE API. |
| [j(s) Servlet API](https://github.com/js-lib-com/api/tree/master/servlet-api) | 1.0-SNAPSHOT | Simplified version of the Java Servlet API. |
| [j(s) DOM API](https://github.com/js-lib-com/api/tree/master/dom-api) | 1.2-SNAPSHOT | Simplified X(HT)ML DOM Interface. |
| [j(s) JSON API](https://github.com/js-lib-com/api/tree/master/json-api) | 2.1-SNAPSHOT | JSON Parser and Serializer. |
| [j(s) Template API](https://github.com/js-lib-com/api/tree/master/template-api) | 1.1 | Declarative Templates Engine. |
| [j(s) Transaction API](https://github.com/js-lib-com/api/tree/master/transaction-api) | 1.3-SNAPSHOT | Simple Local Transaction API. |
| [j(s) Injector](https://github.com/js-lib-com/injector) | 0.0.1-SNAPSHOT | Dependency injector based on Java `javax.inject` annotations. |
| [Commons FileUpload](https://commons.apache.org/proper/commons-fileupload/) | 1.3.3 | The Commons FileUpload package makes it easy to add robust, high-performance, file upload capability to your servlets and web applications. |
| [Commons IO](https://commons.apache.org/proper/commons-io/) | 2.2 | Apache Commons IO is a library of utilities to assist with developing IO functionality. |

---

- [Home](Home)
- [Container Architecture](Container-Architecture)
