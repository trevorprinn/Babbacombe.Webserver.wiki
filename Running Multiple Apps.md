As well as a simple webserver running on one port within one application the server is also capable of running on multiple ports, and running more than one web application. It can even be used, on the same port, if desired, from two different C# programs by defining them as running separate web applications.

The base `HttpServer` opens one port, and does not define a web application, so
>http://myhost

could be used to open index.htm, for example,

>http://myhost/somefile.htm

would open another file, and

>http://myhost/somefolder/somefolder.htm

would open a file in a subfolder below `BaseFolder`.

----------

To use multiple ports or apps, an `HttpAppServer` can be created instead of an `HttpServer`.
 