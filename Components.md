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

## HttpRequestHandler ##
A request handler is an object that a session creates and calls to handle urls that include two specific named items in their urls. By default, these are `c`, for class, and `m` for method, although these names can be overridden in a derived `HttpSession` class. Request handlers are normally in the same assembly and namespace as the `HttpSession` class, for convenience, but these can also be overridden in a derived session class. Note that all of the request handler classes for a session class must be in the same assembly and namespace (although a sub-namespace could be specified in the `c` item).

All request handlers must be derived from the abstract `HttpRequestHandler` class. Although it is an abstract class, nothing in it has to be overridden.

A session will cache all of the request handlers it creates, and when another request is received for the same handler it will be retrieved from the cache. This allows a handler class to store data that will be available across requests (within the same session).

The methods called by the session should be declared as `public void ()`. Any parameters required will be sent by the client either as other query items in the request url, or in posted data.

For example, if a session with the class name `MyApp.HttpSession` receives the request url
`http://myhost/?c=Employee&m=Display&Employee=HO12345`
it will create (or pull from its cache) a `MyApp.Employee` object, and attempt to call a method declared as
`public void Display()`
Within this method, the code could obtain the required Employee number by using
```C#
string empNo = QueryItems["Employee"];
```
then construct a page to be displayed (perhaps from an `HttpPage` template) and set it up as the response by, for example, calling the page's `Send()` method.

If a request with an url like
`http://myhost/?c=Employee&m=Update&Age=20`
is subsequently received the same object will be retrieved, along with the employee data from the previous call, and its `Update()` method called. The QueryItems collection can be interrogated to find out which items are to be updated. Alternatively, if the data items (other than `c` and `m`) have been sent in posted data, perhaps as an Ajax request, the handler can obtain them by calling `GetPostedItems()`.

## HttpPage ##
The base HttpPage class implements a very simple xhtml template system. It loads an XDocument, either an existing one, or from a file, and allows values to be inserted in named elements. For all element types except *input*, `ReplaceValue` sets the value of any matching elements, but for *input* elements it sets the *value* attribute of the element.

By default, it searches for elements matching a given *id* attribute, but this can be overridden by changing the `DefaultTagName` property, or adding the `tagname` parameter to calls to `ReplaceValue`, `ReplaceElement` or `ReplaceAttribute`.

There is deliberately no data handling more advanced than this built into the class. Partly this is because the dll is designed to be used in appliance applications that don't necessarily have any kind of database associated with them, and partly because any data handling that an application requires can be defined in the application itself, or in another dll, by creating classes derived from `HttpPage`.

## MultipartManager ##
A `MultipartManager` object can be created by a session or request handler to manage a posted data stream containing data from a form with encoding type *multipart/form-data*. This is commonly used for uploading files, although other data can also be sent from the form.

The multipart manager parses the data stream and raises an event for each data item. For non-file items it raises a `DataReceived` event (as well as storing the item in its `DataItems` collection) and for files it raises a `FileUploaded` event (alternatively, a derived class could override the `OnDataReceived` and/or `OnFileUploaded` methods).

Within the `FileUploaded` event the file data is made available as a read-only, non-seekable, stream that contains just the contents of the file, which allows the event handler to ignore or save the data as required (for example, by copying it directly to a FileStream object). 