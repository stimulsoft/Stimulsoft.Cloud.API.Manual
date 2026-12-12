# Changing User Password

Passwords are stored in the system as hashes, and the **StiUser** object does not return them. To change a password, use the **ChangePassword()** method (**ChangePasswordAsync()**) with the current password and the new one:


**.NET API**

```csharp
...
public void ChangeUserPassword()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var userJohn = connection.Accounts.Users.GetByName("John@example.com");
    userJohn.ChangePassword("JohnPassword", "NewPassword");
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task ChangeUserPasswordAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var userJohn = await connection.Accounts.Users.GetByNameAsync("John@example.com");
    await userJohn.ChangePasswordAsync("JohnPassword", "NewPassword");
}
...
```
