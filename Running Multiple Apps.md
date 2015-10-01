As well as a simple webserver running on one port within one application the server is also capable of running on multiple ports, and running more than one web application. It can even be used, on the same port, if desired, from two different C# programs by defining them as running separate web applications.

The base `HttpServer` opens one port, and does not define a web application, so
>http://myhost

could be used to open index.htm, for example,

>http://myhost/somefile.htm

would open another file, and

>http://myhost/somefolder/somefolder.htm

would open a file in a subfolder below `BaseFolder`.

-------

To use multiple ports or apps, an `HttpAppServer` can be created instead of an `HttpServer`.

With multiple web apps, urls like
>http://myhost/app1/afile.htm
>http://myhost/app2/afile.htm

can be serviced by different session classes within the same `HttpAppServer` class (serving up 2 different files if required), or the same session class, or two different ones, can be used to service two different ports.
>http://myhost/myapp/afile.htm
>http://myhost:8080/myapp/afile.htm

The servers processing
>http://myhost/app1/afile.htm
>http://myhost/app2/afile.htm

could even be running in 2 separate C# applications in entirely separate processes.

## Setting up an app server <a name="SettingUp"></a>
`HttpAppServer` is derived from `HttpServer`, so much of it is the same. The differences are mainly in how it is initialised.

Rather than just specifying a port and a session type to create to process requests, an `HttpAppServer` needs to be given a list of application definitions, `HttpApplicationDef` objects, in its constructor.

The items in the `HttpApplicationDef` are:
- `AppName` - the name of the web app (to appear in the url). Defaults to null, which handles urls that have no application.
- `SessionType` - the type of session to create for this web app. Defaults to the base `HttpSession`.
- `Port` - the port number to listen on for this web app.
- `Basefolder` - the base folder for the web app's files. Defaults to the `BaseFolder` of the `HttpAppServer`.

This code will create an `HttpAppServer` that runs several different applications.
```C#
HttpAppServer server = new HttpAppServer(new HttpApplicationDef[] {
		new HttpApplicationDef("app1", typeof(App1.HttpSession), 80, "App1Files"),
		new HttpApplicationDef("app2", typeof(App2.HttpSession), 80, "App2Files"),
		new HttpApplicationDef("app2a", typeof(App2.HttpSession), 80, "App2aFiles"),
		new HttpApplicationDef("app1", typeof(App18080.HttpSession), 8080, "App1Files"),
	});
```

Each of the application's session types is defined in its own namespace. This make it easy to create request handlers specific to each application.

app1 will listen on port 80 and port 8080, serving up the same files, but with different Session types (this might be used for user acceptance testing, for example). app2 and app2a will both listen on port 80, and use the same session type, but serve up different files (if two brandings are required from the same server, for example).