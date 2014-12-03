# Components #
## HttpServer ##
This class implements the server. An application would normally create only one instance of an `HttpServer` object. The server object listens for requests from clients on one port, and creates and manages `HttpSession` objects to process the requests.

The library also contains another server class derived from `HttpServer`, `HttpAppServer`. This allows multiple web apps to be implemented, either within one server application or across several on the same host, and multiple ports to be provided. Each app would normally process requests using a different session class derived from `HttpSession`.

The `HttpServer` and `HttpAppServer` classes are fully capable, and it is not necessary to derive another class from one of them to run a server, although the option is there.

## HttpSession ##
A session is created when a client first connects to the server. By default, `HttpSession` objects are persistent, one session object is created for each client that connects, and all of that client's requests are managed by the same session object. This can be overridden by setting the server's `TrackSessions` property to false before starting the server. (If `TrackSessions` is false, individual sessions can still be tracked by calling `HttpSession.CreateSessionID` when the session is created).

Persistence is implemented by storing a SessionID (actually a guid) in the session object, and including this in the response headers as a cookie called "BabSession".

When a request is received from the client the session object's `Respond()` method is called by the server. The response to the client is set up during this call, and normally sent by the server afterwards (it can be sent during the call if, for example, a file is being streamed for download). The base Respond method checks whether the url specifies a call to a method of a request handler, and calls that if it does. If not, it treats the url as a file and tries to send it. This accounts for all of the most common actions an app requires in a response, so it is not usually necessary to override this method.

This means that a complete webserver can be created simply by creating an `HttpServer` object, and starting it. For example,

```C#
static void Main(string[] args) {
	using (var ws = new HttpServer()) {
		ws.Start();
		Console.ReadLine();
	}
}
```

is all that is required to create a server that will serve up documents and files on port 80, running at the command line until `Return` is pressed.

In order to respond to posts, ajax calls etc. an application will commonly create its own derived version of `HttpSession`, although this will sometimes be empty, and used simply to identify the assembly and namespace for its request handlers.
