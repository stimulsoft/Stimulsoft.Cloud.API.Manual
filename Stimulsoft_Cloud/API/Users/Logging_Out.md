# Logging Out

When the work is done, log out with the **Logout()** method (**LogoutAsync()**):


**.NET API**

```csharp
...
public void Logout()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    //Enter your code

    connection.Accounts.Users.Logout();
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task LogoutAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    //Enter your code

    await connection.Accounts.Users.LogoutAsync();
}
...
```
