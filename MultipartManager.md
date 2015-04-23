A multipart manager object can be created to simplify managing data sent from a client form using
>enc-type="multipart/form-data"

This encoding type is commonly used for file uploads, and the `MultipartManager` is designed to handle these without needing to read the entire data stream into memory first.

It does this by reading through the incoming data stream, parsing it as it goes, and raising events for each data item as it finds it. If the data item is an uploaded file, it raises a different event, passing a stream that the application can use to store the data.

To write all of the uploaded files to disk use code like
```C#
var manager = new MultipartManager(Session);
manager.FileUploaded += (object s, MultipartManager.FileUploadedEventArgs e) => {
    string fname = Path.Combine(uploadFolder, e.Info.Filename);
    using (var f = new FileStream(fname, FileMode.Create)) {
        e.Contents.CopyTo(f);
    }
};
manager.Process();
```
or create a class derived from `MultipartManager` and override `OnFileUploaded`.

It is not necessary to read to the end of the stream in the handler. Any data left when it returns will be flushed before the next item is processed.

Data sent that is not an uploaded file can be accessed through the `DataItems` property or by handling the `DataReceived` event.
