# Components #
## HttpServer ##
This class implements the server. An application would normally create only one instance of an `HttpServer` object. The server object listens for requests from clients on one port, and creates and manages `HttpSession` objects to process the requests.

The library also contains another server class derived from `HttpServer`, `HttpAppServer`. This allows multiple web apps to be implemented, either within one server application or across several on the same host, and multiple ports to be provided. Each app would normally process requests using a different session class derived from `HttpSession`.

The `HttpServer` and `HttpAppServer` classes are fully capable, and it is not necessary to derive another class from one of them to run a server, although the option is there.

## HttpSession ##
