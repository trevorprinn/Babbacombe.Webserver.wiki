## A Basic server <a name="Basic"></a>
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

### Port <a name="Port"></a>
This is not a property, but can be passed in as a parameter to the `HttpServer` constructor. For example,
```C#
var ws = new HttpServer(8080);
```
would start the server on port 8080, rather than the default of 80.

If there is a requirement to listen on more than one port, there are two options. One is to create a class derived from `HttpServer` and use the constructor
```C#
protected HttpServer(IEnumerable<string> prefixes)
```
This allows several prefixes, including several ports, to be used to initialise the server. See the [HttpListener documentation](http://msdn.microsoft.com/en-us/library/system.net.httplistener%28v=vs.110%29.aspx) for more details.

Alternatively, an [HttpAppServer](Running Multiple Apps) could be created, allowing the option of different session classes to be used for each port. 

### Base Folder <a name="ServerBaseFolder"></a>
By default, the root folder of the files served up is the folder containing the entry assembly. Setting the `BaseFolder` property allows a different root folder to be set.
 
### Tracking Sessions <a name="TrackingSessions"></a>
By default, the server will create a BabSession cookie (stored in `HttpSession.SessionID`) for each client that connects to it, and use this to track the client so that all requests from it are processed by the same session object. Setting `TrackSessions` to false will cause it to create a new session for each request, discarding each one immediately.

### Session Expiry <a name="SessionExpiry"></a>
There are two properties controlling the expiry of session objects.
`SessionsExpiryTime` defines how long a persistent session will be kept around since its last use before it is disposed of. The default is 1 hour.
`SessionsExpiryInterval` defines how often sessions are checked to see which have expired. The default is 5 minutes.

Expired sessions are disposed of. If a further request is received from a client with a session id that has expired, a new session is created for it. (Some extra handling may be added for this case in a later release).

### Default filenames <a name="DefaultFilenames"></a>
If no file (and no request handler) is specified in an url the server looks through a list of filenames for a default file to serve up. This list is initially

1. index.htm
1. Index.htm
1. index.html
1. Index.html

but can be modified by modifying the list in `DefaultFilenames`. (The different cases are specified for when the server is run on linux).

### Exception Trapping <a name="ExceptionTrapping"></a>
The server runs almost all of its code, including the code it calls in the application assembly, in background threads. If any errors in these threads are not trapped, the server could well terminate, even if a top level error trap is set up to catch them.

By default, the server will catch all exceptions that occur in any of its threads and raise them as `Exception` events on the `HttpServer` object, which should always allow the server to keep running (unless there is a condition like out of memory or a stack overflow).

This facility can be turned off, allowing exceptions to be caught in the normal way, by setting the `TrapExceptions` property to false. It's hard to think of any reason why anyone would ever want to do this.

When an otherwise untrapped exception does occur while processing a request the server will send a response with status 500 (Internal Server Error) and send an error page to the client. If the server's `RespondWithExceptionDetails` property is set to true (the default is false) details of the exception will be included in the page. This may be useful for debugging, but should normally be switched off in a release version of the application (because the application should log all of its exceptions itself).

### Session Type <a name="SessionType"></a>
By default, the server will create a base `HttpSession` object to manage requests from each client. A server that needs to do anything more than simply serve up files will need to derive its own session class from `HttpSession`, and pass it to the server through the `SessionType` property before `Start` is called on the server.

It is perfectly reasonable to create a derived session class that has nothing in it. If all it needs to do above the base implementation is to create request handlers then declaring it in the same namespace and assembly as the handlers, and passing its type to the server, will automatically cause the handlers to be called. For example,
```C#
namespace MyApp {
	class HttpSession : Babbacombe.Webserver.HttpSession { }

	class MyHandler : HttpRequestHandler {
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

## Session Classes <a name="SessionClasses"></a>
A session object contains a `Context` property (an [HttpListenerContext](http://msdn.microsoft.com/en-us/library/system.net.httplistenercontext%28v=vs.110%29.aspx) object), which in turn contains the Request and Response objects. The base class implements a number of properties and methods to make access to parts of the Request and Response easier, as well as others to manage request handlers.

### Request Handler properties <a name="RequestHandlerProperties"></a>
There are 4 properties that manage the creation and calling of request handlers:
- HandlerAssembly - the assembly that contains the `HttpRequestHandler` class(es), which defaults to the session class's assembly.
- HandlerNamespace - the namespace of the request handler(s), which defaults to the session class's namespace.
- ClassParameter - the query string parameter that will contain the class name of the request handler, defaults to "c"
- MethodParameter - the query string parameter that will contain the method name to call in the request handler, defaults to "m"

These properties are read-only, and must be overridden to be changed.

### Session Create <a name="SessionCreate"></a>
All session objects are created using reflection through a parameterless constructor. As a result, not all properties may be set up during construction (e.g. the Context). If a class derived from `HttpSession` needs to set itself up when it is created it should override `OnCreated` (or add a handler for the `Created` event), which is called after the object has been fully initialised.

### BaseFolder <a name="SessionBaseFolder"></a>
The session has a `BaseFolder` property, which works in the same way as the server's [BaseFolder](#ServerBaseFolder) property. It defaults to the server's `BaseFolder` but can be modified.

### Respond <a name="Respond"></a>
The core of the session class is the `Respond()` method. This is called when a request is received, and the `Context` property has been set. When it returns, the response is sent to the client (unless it has already been sent during the Respond call).

The base implementation carries out 2 main functions:
- If the query string in the request url contains class and method parameters it creates or retrieves the request handler and calls the method.
- Otherwise, it attempts to serve up the requested file to the client. If the file requested in the url has an .html extension, is a valid XML document, and contains an *httpage* element within the root element, the server will attempt to create a user-defined `HttpPage` object, and allow the session to modify it before sending it. See [[HttpPage]].

The intention is that the base `Respond()` method would always be called in an override, and it would only be overridden to add functions such as logging of request urls or response statuses.

### Requests <a name="Requests"></a>
The full [Request object](http://msdn.microsoft.com/en-us/library/system.net.httplistenercontext.request%28v=vs.110%29.aspx) is available from `HttpSession.Context.Request` during the Respond method (which includes calls to request handlers), but the session has properties and methods to make access easier to some parts of it.

The `QueryItems` property contains the data from the query string in the request url. Note that, unlike the query string parser in .net, items without a value appear as names with a null value in the `QueryItems` collection, rather than as values with no name. Query Items can be enumerated, or read as named array items, e.g.
```C#
string postcode = QueryItems["Postcode"];
```

### Serving files <a name="ServingFiles"></a>
Before attempting to send a file the session will call its `OnFileRequested` method (and it's associated `FileRequested` event), allowing the session to change the default behaviour. If `OnFileRequested` is overridden, it should first call the base method to set up the `FileRequestedEventArgs` object. Only the `Filename` property is set initially, The properties of event args are:

|Property|Description
|----------|---
|`Filename`|The full path of the requested filename. The file may or may not exist. If it is null, none of the default files have been found. This value can be changed during the call to change the file that is served.
|`Contents`|If set, this is sent as the response instead of sending the file.
|`Document`|If set, this is sent as the response instead of sending the file.
|`Stream`|If set, the stream is read and sent as the response instead of sending the file.
|`LeaveStream`|If `Stream` is set, setting this to true will cause the session to not dispose of the stream after sending the data. The default is false.

The `Document` property allows the session to load an xhtml template and fill it in with data (possibly by creating an `HttpPage` document).

If none of these are set (i.e. the default handling) the server will check whether an `HttpPage` has been requested and, if so, construct it and allow it to be modified before automatically sending it. Otherwise, the file will simply be sent (or a 404 status if it is not found).

An `HttpPage` is requested if:

1. The requested file has an .html extension
1. And, the file is a valid XML document (assumed to be of DOCTYPE html)
1. And, the document contains an *httppage* element as a child of the root element (i.e. at the same level as the *html* element).

See [[HttpPage]] for details on how this can be used.

### Responses <a name="Responses"></a>
The session object contains several methods to simplify sending a response, as well as those available using `OnFileRequested`.

If its `Response` property is set, then the string in it will be sent as the response after the `Respond()` call completes. This can be set in several other ways, such as calling `SetXmlResponse()` to set it to an xml value, or calling the `Send()` method of an `HttpPage` object.

### Redirecting <a name="Redirect"></a>
The response sent back to a request can be a redirection, telling the client to request another page. For example, after processing a "Logout" request, the server might want the browser to re-request the front page of the application. This can be done by calling the session's `Redirect()` method, and passing it the required url. The session's `TopUrl` property is handy for constructing this. 

### Closing <a name="Close"></a>
The session object has a `Close()` method. If this is called, the session will be disposed of after the response is sent. This can be used to close a session immediately, rather than waiting for it to expire, if the client signals that it is no longer required (most likely by making an Ajax call when the client is closed).

## Request Handlers <a name="RequestHandlers"></a>
Request Handlers are classes derived from `HttpRequestHandler` that allow a client to run methods within the application. Normally a request handler would be created the first time it is required, cached within the session so that it can be re-used for subsequent requests, and methods within it called automatically by the base `HttpSession.Respond()` method when a suitable url is requested by the client.

Request Handlers are similar to MVC's Controller classes.

Request Handlers would normally be defined within the same assembly and namespace as the `HttpSession` class that calls them. Sometimes this would be the only reason why `HttpSession` is overridden.

A request handler method is called if the url's query string contains the class and method parameters. For example
*http://myhost?c=MyHandler&m=MyMethod*
would cause an instance of `MyHandler` to be created and its `MyMethod` method called. The response should either be sent or set up to be sent during the method call.

Further parameters can be sent by the client, either in the url, in which case they can be accessed from the `QueryItems` property of the session or request handler, or in posted data, which can be obtained from the `PostedItems` property of the session of the request handler.

If other data has been posted by the client, such as an xml document, this can be read by using the `GetPostStream()` method. If it is known that the data is text and small enough to be read into memory it can be obtained more easily by calling `ReadPostStream()`, which returns it as a string. If the data has been sent from a form using

>enc-type="multipart/form-data

a [[MultipartManager]] object should be created to read, parse and process it.

### Request Handler Method Parameters <a href="MethodParameters"></a>
If a request handler method has parameters the server will attempt to copy either `QueryItems` or `PostedItems` into them. `PostedItems` is used if the query is a POST and the content type is "application/x-www-form-urlencoded", otherwise `QueryItems` is used.
 
If a parameter name is the same as a name in the items list, the server attempts to copy the item into the parameter. If a parameter is an object, the server attempts to copy the items into properties of the object that have the same name as the item. If the string in the item cannot be copied over into a parameter or property with the same name, the attempt is either not made or any exceptions that do occur are ignored. 

This mechanism is similar to the default handling of parameters in MVC using the `ModelBinder` class, but is not currently quite as sophisticated, as it does not copy items that have '.' characters in their names into properties further down the object hierarchy. It is also not possible to override it and use your own binder classes.  