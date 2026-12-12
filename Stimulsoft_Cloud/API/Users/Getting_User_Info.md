# Getting User Info

To get information about a user, use the **GetByName()** or **GetByKey()** method (**GetByNameAsync()**, **GetByKeyAsync()**), which returns a **StiUser** object. This object contains full information about the user: the keys of the user role, workspace and root folder, the OAuth identifier and the type of authorization, the first name, the last name, the user name (email), the avatar image, the flags (enabled, activated) and the time when the user was created, last modified and last logged in. The **Current** property of **connection.Accounts.Users** returns the current user. Before calling these methods, log in as a user who has access to the information:


**.NET API**

```csharp
...
public void GetUserInfo()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var userJohn = connection.Accounts.Users.GetByName("John@example.com");
    var johnLastName = userJohn.LastName;
    var johnLogin = userJohn.LastLogin;

    var userScott = connection.Accounts.Users.GetByKey("ScottKey");
    var scottLastName = userScott.LastName;
    var scottLogin = userScott.LastLogin;

    var currentUser = connection.Accounts.Users.Current;
    var currentName = currentUser.UserName;
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task GetUserInfoAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var userJohn = await connection.Accounts.Users.GetByNameAsync("John@example.com");
    var johnLastName = userJohn.LastName;
    var johnLogin = userJohn.LastLogin;

    var userScott = await connection.Accounts.Users.GetByKeyAsync("ScottKey");
    var scottLastName = userScott.LastName;
    var scottLogin = userScott.LastLogin;

    var currentUser = connection.Accounts.Users.Current;
    var currentName = currentUser.UserName;
}
...
```
