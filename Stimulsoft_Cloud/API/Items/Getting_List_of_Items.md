# Getting List of Items

To get the items of a folder, use the **FetchChilds()** method (**FetchChildsAsync()**) of the folder, for example of the root folder **connection.Items.Root**. The **FetchAll()** method (**FetchAllAsync()**) of **connection.Items** returns all items that the current user can access:


**.NET API**

```csharp
...
public void ProcessItems()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var items = connection.Items.Root.FetchChilds();

    //find the folder with the name "Folder1"
    var folder1 = items.FirstOrDefault(a => a.Name == "Folder1");
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task ProcessItemsAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var items = await connection.Items.Root.FetchChildsAsync();

    //is there any folder
    var isFolder = items.Any(a => a.IsFolder);
}
...
```
