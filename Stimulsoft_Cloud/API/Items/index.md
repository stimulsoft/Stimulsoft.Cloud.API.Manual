# Items

The basis of the **Stimulsoft Cloud** functionality is operations on items. An item is an object that you see in the tree of items of the client application. All items inherit the abstract **StiItem** class; the class of an item depends on what it does:


* **StiFolderItem** - a folder, it builds the tree of items;

* **StiReportTemplateItem** - a report template; its **ContentType** property tells if it is a report, a dashboard or a form;

* **StiReportSnapshotItem** - a rendered report;

* **StiFileItem** - a file, for example a report exported to PDF; its type is a value of **StiFileType**.


An item is created by a method of the folder that holds it, such as **NewFolder()**, **NewReportTemplate()** or **NewFile()**; the root folder is **connection.Items.Root**.


The API is shared with Stimulsoft Server, so it also has the data source, calendar, contact list and scheduler items and the methods that create them. Stimulsoft Cloud does not support these items.
