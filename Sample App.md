A small windows forms sample app, **WebSampleApp**, is provided that demonstrates the main features of the web server.

It starts by creating a `FormServer` form to represent the server. In its constructor, this creates a starts a web server, an [HttpAppServer](Running Multiple Apps) that manages 2 applications on port 80.
- exercise - displays a windows form for each session that connects, and sends a page to the browser that allows 2 way communication between the page and the session form.
- uploader - sends a page that allows one or more files to be uploaded to the server machine.

The server form shows the first lines of messages that are sent to a log file it creates in
*%appdata%\Babbacombe Computers Ltd\WebSampleApp\WebSampleApp.log*    
This log includes any exceptions that are raised in the server or the sample app.

## exercise web app
The exercise app is accessed by using an url like **http://*host*/exercise**

This sends the default *index.html* file in the *Exercise* subfolder and, if the session has just been created, also creates a windows form to display data about the session.

The windows form contains a list box that shows the urls received by the session. If the same url is sent more than once a number is added to show how many times it has been received. This is implemented by overriding the session's `Respond()` method and sending the url to the list box before running the base method.

The windows form has 3 boxes that allow text to be entered. The page contains a setInterval timer that sends an Ajax request to the web app once a second, a GET request with the url **http://*host*/exercise/?c=Updates&m=Get**.

This is automatically interpreted by the session's base `Respond()` method as a request handler call, so it creates a `Babbacombe.WebSampleApp.Exercise.Updates` instance (or retrieves it from its cache if it has already created one) and calls the `Get()` method within it. This method takes the 3 strings from the session form, puts them into an Xml structure, and sends it back to the Ajax call so they can be displayed on the page.

If the page is closed and re-opened, or another instance opened in the same browser, the page is displayed with any values inserted at the server end already present. This is managed within the session's overridden `OnFileRequested()` method, which tells the session object to send an `XDocument` it creates as an object derived from `HttpPage` with the values already placed in it.  

The web page has a form at the bottom containing several items that can be filled in and posted to the server, this time using the url **http://*host*/exercise/?c=Updates&m=Posted**. This re-uses the same request handler, but this time calls the `Posted()` method to send the data to the windows form.

The `Close` button at the bottom of the page sends a Close message, using a similar mechanism, which tells the Session object to close and dispose of itself.

## uploader web app
This is accessed via **http://*host*/uploader**, which sends the default *index.html* file in the *Uploader* subfolder. This contains a form that allows multiple files to be selected for upload. When posted, to **http://*host*/uploader?c=Uploader&m=Upload**, the uploader session automatically creates an `Uploader` instance and calls its `Upload()` method. This creates a `MultipartManager` to parse the posted data and write the uploaded files to a *Desktop/Uploaded* folder. When the uploads are complete it instructs the browser to navigate to the top page again, i.e. **http://*host*/uploader**.

The form on the uploader page also contains a data item, just to demonstrate how events can be called to retrieve the value entered in it (the manager's `DataItems` property could also be used for that). 