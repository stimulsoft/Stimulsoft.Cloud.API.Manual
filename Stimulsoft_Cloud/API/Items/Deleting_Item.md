# Deleting Item

To delete an item, call its **Delete()** method (**DeleteAsync()**). By default, the item is moved to the recycle bin; pass **false** as the first parameter to delete it permanently. Pass **true** as the second parameter to skip the items that cannot be deleted:


**.NET API**

```csharp
...
public void DeleteItem()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var item = connection.Items.GetByKey("ItemKey");
    if (item != null)
    {
        //move the item to the recycle bin and skip the undeletable items
        item.Delete(true, true);
    }
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task DeleteItemAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var item = await connection.Items.GetByKeyAsync("ItemKey");
    if (item != null)
    {
        //delete the item permanently, without the recycle bin
        await item.DeleteAsync(false);
    }
}
...
```
