# Getting Item

To get an existing item, you need its key. Pass it to the **GetByKey()** method (**GetByKeyAsync()**) of **connection.Items**; the method returns **null** if there is no such item:


**.NET API**

```csharp
...
public void GetReportTemplateItem()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var item = connection.Items.GetByKey("ReportTemplateItemKey");
    var reportTemplateItem = item as StiReportTemplateItem;
    if (reportTemplateItem != null)
    {
        var description = reportTemplateItem.Description;
    }
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task GetReportTemplateItemAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var item = await connection.Items.GetByKeyAsync("ReportTemplateItemKey");
    var reportTemplateItem = item as StiReportTemplateItem;
    if (reportTemplateItem != null)
    {
        var description = reportTemplateItem.Description;
    }
}
...
```
