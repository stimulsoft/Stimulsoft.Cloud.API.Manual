# Creating New User

To create a user, call the **New()** method of **connection.Accounts.Users** with the user name and the password, set the properties of the new **StiUser** object and save it with the **Save()** method (**SaveAsync()**). Without a role, the user gets the **User** role. The number of users in a workspace is limited by your Stimulsoft Cloud subscription:


**.NET API**

```csharp
...
public void CreateNewUser()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var newUser = connection.Accounts.Users.New("NewUserName@example.com", "UserPassword");
    newUser.FirstName = "John";
    newUser.LastName = "Smith";
    newUser.Save();
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task CreateNewUserAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var newUser = connection.Accounts.Users.New("NewUserName@example.com", "UserPassword");
    newUser.FirstName = "John";
    newUser.LastName = "Smith";
    await newUser.SaveAsync();
}
...
```


The **NewUser()**, **NewManager()** and **NewAdministrator()** methods create a user with the matching role. You can also create a user from a role with the **NewUser()** method of the **StiRole** object; save this user too:


**.NET API**

```csharp
...
public void NewUserFromRole()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var managerRole = connection.Accounts.Roles.ManagerRole;
    var newUser = managerRole.NewUser("NewUserName@example.com", "Password");
    newUser.Save();

    connection.Accounts.Users.Logout();
}
...
```
