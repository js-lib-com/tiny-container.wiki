This article describe HTTP-RMI usage from client point of view. Here are covered only Java and JavaScript languages, but based on principles described here and on [HTTP-RMI Protocol](HTTP-RMI-Protocol) description porting to other languages should be reasonable easy.

## HTTP-RMI Java Client
Here is described a HTTP-RMI client running in a web application powered by j(s)-lib Server library. This is the most likely to be used scenario when client is written in Java language.

First we need to acquire a remote service instance. For this we need to know the URL of the context where service is deployed and uses global factory, as in snippet below. The returned instance is in fact a Java Proxy that implements remote service interface and delegates `js.net.client.HttpRmiTransactionHandler` as invocation handler.

```java
URL implementationURL = "http://services.bbnet.ro";
WeatherService service = Factory.getInstance(implementationURL, WeatherService.class);
```

Once we have service instance we simply invoke the method using language means. The actual remote invocation can occur synchronously, when caller thread is blocked till invocation completion.

```java
Weather weather = service.getCurrentWeather(47.1569, 27.5903);
```

The second option is to execute it asynchronously when we provide a callback and return immediately. After remote invocation completion callback `handle` method is executed.

```java
service.getCurrentWeather(47.1569, 27.5903, new Callback(Weather) {
	void handle(Weather weather) {
	}
});
```

No matter which variant caller may choose, when service method is called, `js.net.client.HttpRmiTransactionHandler#invoke(Object, java.lang.reflect.Method, Object[])` is executed. It takes care to create `js.net.client.HttpRmiTransaction` instance and delegates it for actual HTTP-RMI transaction execution. Note that `js.net.client.HttpRmiTransaction` is always synchronous. If `js.lang.Callback` was supplied to service method invocation, `js.net.client.HttpRmiTransactionHandler` uses `js.lang.AsyncTask` to wrap synchronous `js.net.client.HttpRmiTransaction` execution.

## Remote Service Client
Lets say on context <em>http://services.bbnet.ro</em> we have deployed `js.bbnet.services.WeatherService` service, which has its implementation, of course, on the same context.

```java
 package js.bbnet.service;
 
 @Remote
 public interface WeatherService {
     Weather getCurrentWeather(double latitude, double longitude);
 }
 
 public class WeatherServiceImpl interface WeatherService {
     public Weather getCurrentWeather(double latitude, double longitude) {
         // service implementation
     }
 }
```

On client side, in order to create the Java Proxy instance of the remote service we need the service interface. There are two means to invoke the service method, asynchronously or not, and we need to provide user code from client with both methods. Is obvious that the overload with `callback` parameter is executed asynchronously. Note that the `callback` parameter, if present, should be the last.

```java
package js.bbnet.service;

public interface WeatherService {
	Weather getCurrentWeather(double latitude, double longitude);

	void getCurrentWeather(double latitude, double longitude, Callback<Weather> callback);
}
```

Now, the logic from client can create its own service interface, as above - but be aware to respect the original package even if not part of client code base package root. Anyway, it is a good practice for service implementor to provide the interface, transport objects and service specific exceptions, if any declared by remote method signature. In order to avoid conflict with its own local interface service implementation uses a service provider package. By convention service provider package is a sub-package of service interface package, with the name `client`. Please note the package name from below
sample code.

```java
 package js.bbnet.service.client;
 
 public interface WeatherService {
     Weather getCurrentWeather(double latitude, double longitude);
     
     void getCurrentWeather(double latitude, double longitude, Callback<Weather> callback);
 }
 . . .
 public class Weather {
 }
```

Above service interface and transport object class is archived and distributed by service manufacturer. Client code needs only to include the JAR in its class path. This solution is not only convenient but it solves parameters oder limitation - HTTP-RMI protocol transport method parameters ordered by position and is client code responsibility to ensure order and types correctness.

## Synchronous Mode 
Usually, HTTP-RMI transactions are executed asynchronous in a separated execution thread; actually current implementation uses `js.lang.AsyncTask`. If remote method does return value caller should provide a callback to get it.

```java
service.getCurrentWeather(47.1569, 27.5903, new Callback(Weather) {
	void handle(Weather weather) {
		// handle remote method returned value
	}
});
```

This asynchronous usage pattern may not be desirable if caller should invoke a number of remote methods in sequence like in snippet below.

```java
DirtyFiles dirtyFiles = buildManager.getDirtyFiles(productionDir);
buildManager.synchronize(productionDir, dirtyFiles);
```

For such cases HTTP-RMI supports synchronous mode, auto-magically enabled when remote method does return value and callback is not supplied on remote invocation. There is no way to enable synchronous mode for a void remote method; workaround is to change remote method signature to return a boolean always true. Caller should be aware that synchronous mode blocks caller execution thread till remote method execution completes.

## Exception Handling
HTTP-RMI is inherently complex and bad things can happen on caller machine, networking or remote machine. Local failing conditions are somewhat under caller control and is free to handle local generated exception as may consider. Networking problems rise `java.io.IOException`. Server side exception are propagated to client using `com.jslib.rmi.RemoteExceptionContext` data class. 

```
class RemoteExceptionContext {
	String exceptionClass;
	String exceptionMessage;
	String causeClass;
	String causeMessage;
}
```

Processing rule is simple: if exception class is in remote service interface signature, this client implementation will propagate it to the caller. Otherwise throws unchecked `com.jslib.rmi.RmiException`.

```java
try {
	service.method();
} catch (ServiceException exception) {
	// handle service checked exception
}
```

For asynchronous calls things are a little more complicated. Due to asynchronous execution in a separated thread is not possible to simple catch remote invocation exception. Anyway, if one found himself in a desperate need to catch remote exceptions for a particular method only there is an work around: call remote method synchronously and wraps into `js.lang.AsyncTask`.

```java
AsyncTask<Object> task = new AsyncTask<Object>() {
	protected Object execute() throws Throwable {
		try {
			service.method();
		} catch (ServiceException exception) {
			// handle service checked exception
		}
	}
};
task.start();
```

Above solution may be of help only when a specific exception handling for a particular remote method is desired. For application global asynchronous exception handling one can use `js.lang.AsyncExceptionListener`.

## Business Exception Handling
Business exceptions are constrains imposed by business logic that cannot be enforced on client. Under normal conditions data is validated by client logic and reach the server side normalized. Anyway, there may be complex business constrains between data items, data that is persisted on server. In order to avoid server communication delays and adding complexity to client data validation logic, this library uses `js.rmi.BusinessException` to signal a
constrain is not fulfilled. Client side logic will display an alert based on business exception error code.

Business exception instance is sent back to client code with HTTP status code 400 - HttpServletResponse.SC_BAD_REQUEST and JSON serialization. For sample code see above `Exception Handling` replacing `ServiceException` with `BusinessException`.

## Java HttpURLConnection Client
For Java applications that does not benefit from j(s)-lib Server library one can write an HTTP-RMI client using raw HTTP connection class supplied by JRE. A simplified sample code is listed below. Note that implementation should take care of parameters proper types and order and that parameters list are always an array, even if with a single item. Also it should handle returned value, including exceptions.

```java
URL request = new URL("http://services.bbnet.ro/js/bbnet/services/WeatherService/getCurrentWeather.rmi");
HttpURLConnection connection = (HttpURLConnection) request.openConnection();
connection.setRequestProperty("Content-Type", "application/json;charset=UTF-8");

JSON.stringify(connection.getOutputStream(), new Object[] { 47.1569, 27.5903 });

switch (connection.getResponseCode()) {
case 200:
	Weather weather = JSON.parse(connection.getInputStream(), Weather.class);
	break;
case 400:
	BusinessException businessException = JSON.parse(connection.getErrorStream(), BusinessException.class);
	// alert user based on error code carried by this business exception
	break;
case 401:
	// handle authorization
	break;
case 404:
	// handle resource not found
	break;
case 500:
	RemoteException remoteException = JSON.parse(connection.getErrorStream(), RemoteException.class);
	throw Classes.newInstance(remoteException.getCause(), remoteException.getMessage());
	break;
default:
}
```

There is an implementation issue related to HttpURLConnection response handling. First we need to retrieve HTTP response status code using connection.getResponseCode(). At this point HttpURLConnection perform the actual HTTP transaction: send request, wait for response and parse headers and prepare body for access via a stream. Now, if status code is 200 HTTP response body is accessed via connection.getInputStream(); for all other codes uses instead connection.getErrorStream(). Trying to use connection.getInputStream() when status code is not 200 will rise IOException.

## HTTP-RMI JavaScript Client
This HTTP-RMI client uses j(s)-lib Client library. . . .

```javascript
 js.bbnet.services.WeatherService = {
     _REMOTE_CONTEXT_URL: "http://services.bbnet.ro/",
     
     getCurrentWeather: function(latitude, longitude) {
         var __callback__ = arguments[2];
         var __scope__ = arguments[3];
         
         var rmi = new js.net.RMI(this._REMOTE_CONTEXT_URL);
         rmi.setMethod("js.bbnet.services.WeatherService", "getCurrentWeather");
         rmi.setParameters(latitude, longitude);
         rmi.exec(__callback__, __scope__);
     }
 };
```

```javascript
 js.bbnet.services.WeatherService.getCurrentWeather(47.1569, 27.5903, function(weather) {
     weatherView.setObject(weather);
 }, this);
```

## JavaScript W3C XHLHttpRequest Client
Consuming remote services via HTTP-RMI using W3C XMLHttpRequest is standard: create XHR instance, register event listener, open, set request headers and send. When used as HTTP-RMI client there are couple issues to note:
- HTTP method is always POST
- URL to open is fully qualified, that is, contains remote application context
- Remote method actual arguments are encoded into request body using specified content type

Note that this solution is subject to same origin constrain and is usable with servers configured with CORS or from Smart TVs application based on JavaScript where cross domain requests are allowed.

```javascript
 var xhr = new XMLHttpRequest();
 xhr.onreadystatechange = function() {
     if(xhr.readyState == 4) {
         var weather = JSON.parse(xhr.responseText);
         weatherView.setObject(weather);
     }
 };
 xhr.open("POST", "http://services.bbnet.ro/js/bbnet/services/WeatherService/getCurrentWeather.rmi", true);
 xhr.setRequestHeader("Content-Type", "application/json; charset=UTF-8");
 xhr.send(JSON.stringify([ 47.1569, 27.5903 ]));
```

---
