# Logging In

To log in, call the **Login()** method (**LoginAsync()**) with the user name and the password:


**.NET API**

```csharp
...
public void LogIn()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task LogInAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");
}
...
```


The constructor of **StiCloudConnection** with a user name and a password logs in at once, so this line does the same as the examples above:


**.NET API**

```csharp
...
var connection = new StiCloudConnection("UserName@example.com", "Password");
...
```


The **Login()** method returns a **StiLoginResult** object with the key of the session (**SessionKey**), the key of the user (**UserKey**) and the key of the workspace (**WorkspaceKey**).
