# Creating and Saving Items

The position of an item in the tree is set by its folder. To create an item, take the folder (the root folder is **connection.Items.Root**), call the method that creates an item of the needed type, set the properties of the new item and save it with the **Save()** method (**SaveAsync()**). The following example creates a folder in the root folder and adds a report template to it:


**.NET API**

```csharp
...
public void CreateNewReportTemplateItem()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var folderItem = connection.Items.Root.NewFolder("Reports");
    folderItem.Save();

    var reportTemplateItem = folderItem.NewReportTemplate("Sales");
    reportTemplateItem.Description = "Monthly sales";
    reportTemplateItem.Save();
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task CreateNewReportTemplateItemAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var folderItem = connection.Items.Root.NewFolder("Reports");
    await folderItem.SaveAsync();

    var reportTemplateItem = folderItem.NewReportTemplate("Sales");
    reportTemplateItem.Description = "Monthly sales";
    await reportTemplateItem.SaveAsync();
}
...
```


The new report template is empty; its report is uploaded after the item is saved, see Resource Item.
