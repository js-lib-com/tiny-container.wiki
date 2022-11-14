Annotation `jakarta.ejb.Remote` is used by [Web Services](Web-Services) to declare a managed class remotely accessible via a remote access protocol. Tiny Container uses `@Remote` as a mark annotation and its value is ignored. 

`@Remote` annotation is accompanied by security related annotations cu actually grant access: [@DenyAll](DenyAll-Annotation), [@PermitAll](PermitAll-Annotation) and [@RolesAllowed](RolesAllowed-Annotation). By default all methods are publicly accessible if no security declared.

```java
@Remote
public class IService {
}
```

## Warning
If no security annotations are used, security service is not enabled and all methods of the remote managed class are publicly accessible.

## References
- [Web Services](Web-Services)
- [HTTP-RMI Service](HTTP-RMI-Service)
- [REST Service](REST-Service)
- [DenyAll Annotation](DenyAll-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)
- [RolesAllowed Annotation](RolesAllowed-Annotation)
- [Annotations](Annotations)

---
