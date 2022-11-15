HTTP-RMI - Hyper Text Remote Invocation, is a remote method invocation protocol using HTTP as transport. 

HTTP-RMI has the same grammar as HTTP but with slightly different semantic:
- HTTP request method is not relevant,
- request start line uses HTTP request URI for qualified method name,
- request body always transport method invocation parameters, if any,
- HTTP message without `Content-Type` header is considered `application/octet-stream` whereas HTTP-RMI consider it `application/json`. 

From HTTP-RMI protocol perspective HTTP request method is not relevant but current server implementation uses `POST` if there is content to send and `GET` otherwise. This depart from REST concept that promote HTTP verbs to convey meaning about request.

```bnf
http-rmi-message = request | response

request = request-start-line CRLF
          *(request-header CRLF)
          CRLF
          [ request-body ]
         
request-start-line = HTTP-METHOD SP [ "/" context ] "/" class-name "/" method-name "." extension SP VERSION
context = < application context name >
class-name = < qualified class name using / instead of . >
method-name = < method name >
extension = "rmi"
          
request-header = [ content-type ]  
               | [ content=length ]
content-type = "application/json" | "application/octet-stream"
content-length = < content length >

request-body = < actual parameters list encoded accordingly content type header >

response = response-start-line CRLF
           *(response-header CRLF)
           CRLF
           [ response-body ]

response-start-line = VERSION SP status-code SP reason CRLF
status-code = 200 | 400 | 401 | 403 | 404 | 500
reason = < explanatory text - inherited from HTTP but not used in HTTP-RMI >

response-header = [ content-type ]
                | [ content-length ]
content-type = "application/json" | "application/octet-stream"
content-length = < content length >
                 
response-body = < return value encoded accordingly content type header >

VERSION = "HTTP/1.1"
HTTP-METHOD = < any HTTP method; not relevant for HTTP-RMI protocol >
SP = " "
CRLF = "\r\n"
```

Because of dynamically typed languages, HTTP does not transport parameter types and because compiled languages does not preserve parameter names into the binary, protocol is not able to transport parameter name. For these reasons HTTP-RMI transport parameters ordered by position. It is caller responsibility to ensure that parameters order and type are correct.

## HTTP-RMI Request
Below is a sample HTTP-RMI request, as serialized on the wire. The target method is `js.bbnet.hub.PushNotificationService#push` and it has a single argument, a notification instance. Class and method names are carried out by request URI whereas parameter is serialized JSON into request body. Please note that even if a single parameter it is encoded as an array, the actual parameters list. In this sample, application context is `app`.

```http
POST /app/js/bbnet/hub/PushNotificationService/push.rmi HTTP/1.1
Content-Type: application/json
Content-Length: 61

[{"id":1,"title":"Intelihouse","text":"Kitchen smoke sensor."}]
```

Message body contains remote method parameters list, ordered by position. It is caller responsibility to send parameters in the number and order required by remote method signature.

HTTP specifications does not mandate <code>Content-Type</code> header, server logic being required to consider it as `application/octet-stream`. HTTP-RMI server implementation departs a little and consider `application/json` as default, in the case content type is not supplied. This way, a simplified HTTP-RMI request may look like:

```http
POST /app/js/bbnet/hub/PushNotificationService/push.rmi HTTP/1.1
Content-Length: 61

[{"id":1,"title":"Intelihouse","text":"Kitchen smoke sensor."}]
```

## HTTP-RMI Response
HTTP-RMI response convey back to client information about overall method execution state and method return value, if any, encoded into response body. Current implementation recognizes next response status codes:
- 200 - method executed successfully, body may contain method returned value encoded accordingly response `Content-Type`,
- 400 - business constrain broken, body contains `js.rmi.BusinessException` instance encoded `application/json`,
- 401 - not authorized,
- 403 - server understood the request but actively refuses to process it; common cause may be Tomcat filtering by remote address,
- 404 - resource not found may occur if front end HTTP server is not configured correctly or trying to use incorrect protocol, e.g. attempt to access securely a public method,
- 500 - execution fail, body contains `js.rmi.RemoteException` instance encoded `application/json`.

Response `Content-Type` header should be set to reflect used encoding. As with request, current implementation uses `application/json` and `application/octet-stream`. If response content type is `application/json` HTTP-RMI does not use `Transfer-Encoding`, specifically does not support chunked transfer, so always include `Content-Length`.

## Valid Return Value
Method return value, in current implementation, can be sent using JSON or octet-stream encoding. Response status code is 200, successful execution. For streams `Content-Length` can miss in which case `Transfer-Encoding` is `chunked`.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 44

{"id":1,"firstName":"John","lastName":"Doe"}
```

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Length: 78

<stream of bytes>
```

## Invocation Exceptions
If method execution fails `js.tiny.container.net.HttpRmiServlet` creates an exception transport instance, see `js.rmi.RemoteException`, and initialize it with target exception class name and message. Then sent it back to client using JSON encoding and response status code 500, server internal error.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Content-Length: 70

{"cause":"js.db.PersistenceException","message":"Connection timeout."}
```

## Void Response
HTTP-RMI response for void methods has no `Content-Type` but `Content-Length` should be 0 and of course response body should be empty. HTTP specs does not strictly require `Content-Length` response header; if is missing client should read till server closes the connection. In order to help client implementation HTTP-RMI requires `Content-Length` response header even for void return values. Finally, response status code is 200 since it is a successful invocation.

```http
HTTP/1.1 200 OK
Content-Length: 0

```

## NULL Response
NULL return value is always send back using JSON encoding and 200 response status code because it is a valid execution.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 4

null
```

---
Last updated 1/16/2022.
