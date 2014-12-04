A multipart manager object can be created to simplify managing data sent from a client form using
>enc-type="multipart/form-data

This encoding type is commonly used for file uploads, and the `MultipartManager` is designed to handle these without needing to read the entire data stream into memory first.

It does this by reading through the incoming data stream, parsing it as it goes, and raising events for each data item as it finds it. If the data item is an uploaded file, it raises a different event, passing a stream that the application can use to store the data. 