# Running Report

> **Information**
>
> Running reports from the .NET API is not available in Stimulsoft Cloud: the server refuses the **Run()** and **RunAsync()** methods with the **AccessDenied** notice, and they throw **StiServerException**. The same applies to the export of report snapshots. Run and export reports in the report viewer of Stimulsoft Cloud or with the REST API and a key of the REST API, see [API Keys](../../REST_API/API_Keys/index.md).


A report template in the tree of items is a **StiReportTemplateItem** item. It describes the report without data. Reports are designed in the designer, and the **Run()** method (**RunAsync()**) of **StiReportTemplateItem** builds them. Its parameter is the item where the rendered report is saved; create and save this item before the run:


* **StiReportSnapshotItem** - the rendered report itself;

* **StiFileItem** - a document of the file type of the item, which is the second parameter of **NewFile()**: **Pdf**, **Xps**, **PowerPoint**, **Html**, **Text**, **RichText**, **Word**, **OpenDocumentWriter**, **Excel**, **OpenDocumentCalc**, **Data**, **Csv**, **Dbf**, **Dif**, **Sylk**, **Xml**, **Json** or **Image** of the **StiFileType** enumeration.


The following example creates a report template, uploads a report file to it and runs the report; the result is saved to a report snapshot:


**.NET API**

```csharp
...
public void RunReportToSnapshot()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var reportTemplateItem = connection.Items.Root.NewReportTemplate("report-template");
    reportTemplateItem.Save();
    reportTemplateItem.UploadFromFile(@"C:\report.mrt");

    var reportSnapshotItem = connection.Items.Root.NewReportSnapshot("report-snapshot");
    reportSnapshotItem.Save();

    reportTemplateItem.Run(reportSnapshotItem);
}
...
```


An asynchronous method that runs the report and saves the result to a PDF file:


**.NET API**

```csharp
...
public async Task RunReportToPdfFileAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var reportTemplateItem = connection.Items.Root.NewReportTemplate("report-template");
    await reportTemplateItem.SaveAsync();
    await reportTemplateItem.UploadFromFileAsync(@"C:\report.mrt");

    var pdfReportItem = connection.Items.Root.NewFile("report.pdf", StiFileType.Pdf);
    await pdfReportItem.SaveAsync();

    await reportTemplateItem.RunAsync(pdfReportItem);
}
...
```
