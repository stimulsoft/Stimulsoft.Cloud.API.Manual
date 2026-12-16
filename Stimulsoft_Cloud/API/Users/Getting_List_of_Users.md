# Getting List of Users

To find or process the users of the system, get the list of all **StiUser** objects that the current user can access with the **FetchAll()** method (**FetchAllAsync()**):


**.NET API**

```csharp
...
public void ProcessUsersInfo()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var users = connection.Accounts.Users.FetchAll();

    //find the user with the last name "Smith"
    var mrSmith = users.FirstOrDefault(a => a.LastName == "Smith");
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task ProcessUsersInfoAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var users = await connection.Accounts.Users.FetchAllAsync();

    //is there a user with the first name "John"
    var isJohnExists = users.Any(a => a.FirstName == "John");
}
...
```
