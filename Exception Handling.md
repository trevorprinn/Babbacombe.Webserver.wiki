When running a server like this that processes on multiple threads it is imperative that all exceptions that occur within it are trapped. The server ensures this by catching all exceptions that occur when processing requests, including those in the application's code, and instead raising them as an event on the server.

It is recommended that this `Exception` event is handled (or the associated `OnException` method overridden) to at least log the exception in some way, for example
```C#
var server = new HttpServer();
server.Exception += (object s, HttpServer.ExceptionEventArgs e) => {
	System.Diagnostics.Trace.WriteLine(e.Ex.ToString());
});
```
The [Babbacombe.Logger](https://github.com/trevorprinn/Babbacombe.Logger) library can be used for simple logging and error reporting.

This trapping can be switched off so that after raising the event the exception is thrown as normal, by setting `HttpServer.TrapExceptions` to false, but it's hard to think of any good reason for doing this.

When an otherwise uncaught exception occurs during a request, the server will call `HttpSession.OnRespondException`. The default implementation of this constructs an "Internal Server Error" page and sends it to the client as the response, together with status code 500.

The server can be made to send other error status pages back as the response simply by creating an instance of `HttpErrorPage` and calling its `Send()` method.