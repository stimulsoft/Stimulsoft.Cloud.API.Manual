# Resource Item

Some item types (**StiFileItem**, **StiReportSnapshotItem**, **StiReportTemplateItem**) hold content. Upload it with the **UploadFromFile()**, **UploadFromArray()**, **UploadFromStream()** methods and download it with the **DownloadToFile()**, **DownloadToArray()**, **DownloadToStream()** methods; each of them has an asynchronous version. Save a new item before you upload its content. For example, a file is created in the cloud and filled with data like this:


**.NET API**

```csharp
...
public void CreateNewFile()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var content = File.ReadAllBytes(@"C:\testfile.xml");
    var newFile = connection.Items.Root.NewFile("TestFile.xml", StiFileType.Xml);
    newFile.Save();
    newFile.UploadFromArray(content);
}
...
```


An asynchronous method that creates a report template and uploads a report file to it:


**.NET API**

```csharp
...
public async Task CreateNewTemplateAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var newTemplate = connection.Items.Root.NewReportTemplate("Master-Detail");
    await newTemplate.SaveAsync();
    await newTemplate.UploadFromFileAsync(@"C:\master-detail.mrt");
}
...
```


Downloading an item from the server to a file on the local computer:


**.NET API**

```csharp
...
public void DownloadFile()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var fileItem = connection.Items.GetByKey("FileItemKey") as StiFileItem;
    if (fileItem != null)
    {
        var data = fileItem.DownloadToArray();
        File.WriteAllBytes(@"C:\newfile.xml", data);
    }
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task DownloadFileAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var report = await connection.Items.GetByKeyAsync("ReportTemplateItemKey") as StiReportTemplateItem;
    if (report != null)
    {
        await report.DownloadToFileAsync(@"C:\Master-Detail.mrt");
    }
}
...
```
