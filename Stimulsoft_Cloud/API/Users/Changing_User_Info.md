# Changing User Info

To change the information about a user, get the **StiUser** object, change its properties and save it with the **Save()** method (**SaveAsync()**). A password is changed with the **ChangePassword()** method:


**.NET API**

```csharp
...
public void ChangeUserLastName()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var userJohn = connection.Accounts.Users.GetByName("John@example.com");
    userJohn.LastName = "Smith";
    userJohn.Save();
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task ChangeUserLastNameAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var userJohn = await connection.Accounts.Users.GetByNameAsync("John@example.com");
    userJohn.LastName = "Smith";
    await userJohn.SaveAsync();
}
...
```
