## A Basic server ##
To create a web server, the minimum an application needs to do is to create an `HttpServer` object and call its start method.

For example,

```C#
static void Main(string[] args) {
	using (var ws = new HttpServer()) {
		ws.Start();
		Console.ReadLine();
	}
}
```

is all that is required to create a server that will serve up documents and files on port 80, running at the command line until `Return` is pressed.

## Server setup ##
Before starting the server there are a number of properties that might need to be set up in addition.

### Port
This is not a property, but can be passed in as a parameter to the `HttpServer` constructor. For example,
```C#
var ws = new HttpServer(8080);
```
would start the server on port 8080, rather than the default of 80.

If there is a requirement to listen on more than one port, there are two options. One is to create a derived `HttpServer` class and use the constructor
```C#
protected HttpServer(IEnumerable<string> prefixes)
```
This allows several prefixes, including several ports, to be used to initialise the server. See the [HttpListener documentation](http://msdn.microsoft.com/en-us/library/system.net.httplistener%28v=vs.110%29.aspx) for more details.

Alternatively, an [HttpAppServer]() could be created, allowing the option of different session classes to be used for each port. 

### Base Folder <a name="ServerBaseFolder"></a>
By default, the root folder of the files served up is the folder containing the entry assembly. Setting the `BaseFolder` property allows a different root folder to be set.
 
### Tracking Sessions
By default, the server will create a BabSession cookie (stored in `HttpSession.SessionID`) for each client that connects to it, and use this to track the client so that all requests from it are processed by the same session object. Setting `TrackSessions` to false will cause it to create a new session for each request, discarding each one immediately.

### Session Expiry
There are two properties controlling the expiry of session objects.
`SessionsExpiryTime` defines how long a persistent session will be kept around since its last use before it is disposed of. The default is 1 hour.
`SessionsExpiryInterval` defines how often sessions are checked to see which have expired. The default is 5 minutes.

Expired sessions are disposed of. If a further request is received from a client with a session id that has expired, a new session is created for it. (Some extra handling may be added for this case in a later release).

### Default filenames
If no file (and no request handler) is specified in an url the server looks through a list of filenames for a default file to serve up. This list is initially

1. index.htm
1. Index.htm
1. index.html
1. Index.html

but can be modified. (The different cases are specified for when the server is run on linux).

### Exception Trapping
The server runs almost all of its code, including the code it calls in the application assembly, in background threads. If any errors in these threads are not trapped, the server could well terminate, even if a top level error trap is set up to catch them.

By default, the server will catch all exceptions that occur in any of its threads and raise them as `Exception` events on the `HttpServer` object, which should always allow the server to keep running (unless there is a condition like out of memory or a stack overflow).

This facility can be turned off, allowing exceptions to be caught in the normal way, by setting the `TrapExceptions` property to false. It's hard to think of any reason why anyone would ever want to do this.

When an otherwise untrapped exception does occur while processing a request the server will send a response with status 500 (Internal Server Error) and send an error page to the client. If the server's `RespondWithExceptionDetails` property is set to true (the defaults is false) details of the exception will be included in the page. This may be useful for debugging, but should normally be switched off in a release version of the application (because the application should log all of its exceptions itself).

### Session Type
By default, the server will create a base `HttpSession` object to manage requests from each client. A server that needs to do anything more than simply serve up files will need to derive its own session class from `HttpSession`, and pass it to the server through the `SessionType` property before `Start` is called on the server.

It is perfectly reasonable to create a derived session class that has nothing in it. If all it need to do above the base implementation is to create request handlers then declaring it in the same namespace and assembly as the handlers, and passing its type to the server, will automatically cause the handlers to be called. For example,
```C#
namespace MyApp {
	class HttpSession : Babbacombe.Webserver.HttpSession { }

	class MyHandler : RequestHandler {
		public void MyMethod() {
			...
		}
		...
	}   
	...
		myServer.SessionType = typeof(HttpSession);
	...
}
```
will cause the server to create and call into `MyApp.MyHandler` objects when required.

## Session Classes
A session object contains a `Context` property (an [HttpListenerContext](http://msdn.microsoft.com/en-us/library/system.net.httplistenercontext%28v=vs.110%29.aspx) object), which in turn contains the Request and Response objects. The base class implements a number of properties and methods to make access to parts of the Request and Response easier, as well as others to manage request handlers.

### Request Handler properties
There are 4 properties that manage the creation and calling of request handlers:
- HandlerAssembly - the assembly that contains the `HttpRequestHandler` class(es), which defaults to the session class's assembly.
- HandlerNamespace - the namespace of the request handler(s), which defaults to the session class's namespace.
- ClassParameter - the query string parameter that will contain the class name of the request handler, defaults to "c"
- MethodParameter - the query string parameter that will contain the method name to call in the request handler, defaults to "m"

These properties are read-only, and must be overridden to be changed.

### Session Create
All session objects are created using reflection through a paramaterless constructor. As a result, not all properties may be set up during construction (e.g. the Context). If a class derived from `HttpSession` needs to set itself up when it is created it should override `OnCreated` (or add a handler for the `Created` event), which is called after the object has been fully initialised.

### BaseFolder
The session has a `BaseFolder` property, which works in the same way as the server's [BaseFolder](#ServerBaseFolder) property.

### Requests
The full [Request object](http://msdn.microsoft.com/en-us/library/system.net.httplistenercontext.request%28v=vs.110%29.aspx) is available from `HttpSession.Context.Request` during the Respond method (which includes calls to request handlers).  