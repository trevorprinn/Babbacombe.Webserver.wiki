`HttpPage` is a utility class that can be used to construct pages to send in responses. An `HttpPage` object is an `XDocument`, and can be manipulated using XML Linq statements. It also contains a number of facilities to make it easy to insert values into the document.

There are 2 distinct ways that an `HttpPage` object can be created.
- By creating an `HttpPage` object, or a derivative, within a Request Handler  
- By the server creating an `HttpPage` derivative when an html page is requested

## Creating an HttpPage object directly <a name="Creating"><a/>

`HttpPage` has a single constructor
```C#
public HttpPage (XDocument data, HttpSession session)
```
This can be used directly, but there is a static method to create an `HttpPage` that is generally more useful
```C#
public static HttpPage Create(string templateFile, HttpSession session, Type pageType = null)
```
The `templateFile` parameter must be a full path to a file containing an XML document.
The `pageType` parameter tells the method which type of object to create. If null, a base `HttpPage` object is created, otherwise the type passed in must be derived from `HttpPage`.

`HttpRequestHandler` also contains a method that can construct an `HttpPage` object, and this would generally be the easiest way to create such an object within a request handler 
```C# 
protected HttpPage CreatePage(string templateName, Type pageType = null)
```
The `templateName` parameter in this case is a relative path from the request handler's `TemplateFolder`.

## Server created HttpPage objects <a name="ServerCreated"></a>

When the server receives a request for a file (defined as an url that does not contain handler and method parameters) it raises a `FileRequested` event on the Session object to allow the application to decide what is sent. If the application responds by setting up data in the event args, that is sent and the request ends.

If nothing is set up, the server then checks whether the file exists, and sends a 404 reply if it does not.

It next carries out several tests on the requested file, and if any fail the file is sent as the reply.
These tests are:

1. The file has a .html extension
2. It is a valid XML document
3. It contains an \<httppage> element directly below the root (i.e. at the same level as the \<html> element)

If the tests are passed the server examines the \<httppage> element. The element must have a *classname* attribute. This is the name of the class to create, and this must be a class derived from `HttpPage`.

If the class name does not contain a '.' character it is prefixed with the session's namespace. Then the server looks for the class in the session's assembly. If it is not found there, all of the loaded assemblies are checked.

Once the class has been identified, the \<httppage> element is removed from the document, an object of the required class is created, and its virtual `OnPreparePage` method is called. This allows the object to modify itself, taking data from the session object. (`OnPreparePage` is not called when an `HttpPage` is created in application code, although there is nothing to stop the application code calling it. There is no event associated with the method, as the application code doesn't have a reference to the page when the server creates it).

There is one other optional attribute that can be set in the \<httppage> element, *tagname*, which defines the default tag name for searches within the page (see below).

## Processing a page <a name="Processing"></a>

The purpose of the `HttpPage` class is to simplify the process of getting data into an html page before sending it in a response. As it is an `XDocument` it can be modified directly, if required.

For example, an `HttpPage` derivative might have a method that can read and include other files within it
```C#
public void IncludeFiles() {
	foreach (var incElt in this.Descendants.Where(e => e.Name == "include")) {
		var file = (string)incElt.Attribute("src");
		incElt.ReplaceWith(XElement.Load(file));
	}
}
``` 
would replace an element such as
```html
<include src="footer.xml"/>
```
with the contents of the file (assumed to be an XML element). 

`HttpPage` contains several methods that can be used to insert values and change/insert/delete attributes. These use the concept of a tagname, an attribute that is used to identify elements. By default the tagname is *id*, but it can easily be changed, for example to *name*, either within the `HttpPage` itself, by setting the `DefaultTagName` property or the `tagname` attribute within the \<httppage> element, or within individual Replace calls. The Replace methods are:
```C#
public void ReplaceValue(string tag, string text, string tagname = null)
```
which is used to insert a value into an element. For example:
```C#
ReplaceValue("Address", address, "name")
```
will search for all elements with the attribute `name="Address"` and put the value of address in as the element value. If the element's name is `input` the *value* attribute is set, otherwise the text is entered as the element value. If the `tagname` parameter is not set, the `DefaultTagName` is used.   

The other Replace methods work in a similar way.
```C#
public void ReplaceAttribute(string tag, string attribute, string text, string tagname = null)
```
searches for elements with an attribute matching `tagname` and `tag` as before, and setting (or deleting) an attribute within them.

```C#
public void ReplaceElement(string tag, XElement replacement, string tagname = null)
```
searches in the same way, but replaces any elements found with the `replacement` parameter.

## Using a model to populate a page <a name="Model"><a/>
Rather than plugging data items into a page individually, they can also be placed into an `HttpPage` by using a model. A model can be any non-value object that has readable properties.

The data is copied into the page by calling
```C#
public void ApplyModel(object model, string tagname = null)
```
This iterates through the properties of the model, for any that match element tags, attempts to copy the data into the page document.

The usual default is to use the `ToString()` method of the property, and apply that in the same way as `ReplaceValue`. However, if the property is an `XElement` it instead, by default, will call `ReplaceElement`.

The default action can be changed by adding a `PageModelItemType` attribute to the property. There are 5 types that can be set using this attribute

PageModelItemTypes|Description
--------|-----------
Value|The data is placed in the page using `ReplaceValue`
Attribute|The data is placed in the page using `ReplaceAttribute` - an extra parameter must be set to use this
Element|The data is placed in the page using `ReplaceElement`
Table|The data is placed in a table in the page - see below for more information
None|The property is ignored, and no data from it is placed in the page

The declaration of the attributes constructor is
```C#
public PageModelItemTypeAttribute(PageModelItemTypes itemType, string tag = null, string attribute = null)
```
The `itemType` must be set. The `tag` value defaults to the name of the property, but that can be overridden in the attribute so that an item on the page with a different name can be set. 

To set an attribute value to that of a property, the `attribute` parameter must also be set to the name of the attribute (the `tag` can be set to null, which means the name of the property will be used to identify the element).

As an example, this will cause the class of an element to be set depending on the value placed in it.
```html
<span id="Result"></span>
```
```C#
public int Result { get; set; }

[PageModelItemType(PageModelItemTypes.Attribute, "Result", "class")]
public string ResultClass { get { return Result >= 0 ? "positive" : "negative"; } }
```

## Using a model to populate a table <a name=Table></a>
Tables in an `HttpPage` can also be populated from the model. To do this the property containing the table data has to be marked as a table
```C#
[PageModelItemType(PageModelItemTypes.Table)]
public IEnumerable<DataRow> TableData { get { return ... } }
```
The property has to implement `IEnumerable`, so it could be an array or a generic `IEnumerable<>`, for example.

When the property is processed in the `ApplyModel()` call, the server searches for a \<table> element with the given name to fill in. Unlike the `Replace...` methods, this fills in only one table element.

The table element needs one or two extra attributes (these attributes are removed after processing)

Attribute|Value
---------|-----
rowheader|(optional) a comma delimited list of properties in the row that contain the row headers
rowdata|a comma delimited list of properties in the row that contain the row data

For each data row the server loops through the rowheader and rowdata names, looking for properties in the data row that match, copying the values into a new row appended to the table. If there is no match, or the property value cannot be converted, an empty cell is created.

There are two ways that the class of a \<th> or \<td> element can be set. By adding a `TableDataItemClass` attribute to the property within the data row, the class of all of the elements added in the column can be defaulted. This can be overridden for a specific cell by creating a property with the same name, but suffixed with "Class".

For example,  

```html
<table id="Results" rowheader="Name" rowdata="Mark,IsPass">
<tr><th>Student</th><th>Mark</th><th>Passed</th></tr>
</table>
```
```C#
class ResultsModel {
	...
	[PageModelItemType(PageModelItemTypes.Table)]
	public IEnumerable<DataRow> Results { get { return ... } }
	...
}

class DataRow { 

	public string Name { get; set; } 

	[TableDataItemClass("numeric")]
	public string Mark { get; set; }

	public string MarkClass {
		get {
			decimal mark;
			// If Mark is decimal use the default class (ie, numeric)
			return decimal.TryParse(Mark, out mark) ? null : "status";
		}
	}

	public string IsPass {
		get {
			decimal mark;
			if (!decimal.TryParse(Mark, out mark)) return "N";
			return mark >= 80 ? "Y" : "N";
		}
	} 
}   
```
would produce output like
```html
<table id="Results">
<tr><th>Student</th><th>Mark</th><th>Passed</th></tr>
<tr><th>Bradley Hardacre</th><td class="numeric">99.3</td><td>Y</td></tr>
<tr><th>Jack Fairchild</th><td class="status">Nay</td><td>N</td></tr>
</table>
```
