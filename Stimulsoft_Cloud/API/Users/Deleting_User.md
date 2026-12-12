# Deleting User

To delete a user, call the **Delete()** method (**DeleteAsync()**) of the **StiUser** object or one of the **DeleteByKey()**, **DeleteByName()** methods (**DeleteByKeyAsync()**, **DeleteByNameAsync()**) of **connection.Accounts.Users**:


**.NET API**

```csharp
...
public void DeleteUser()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var user = connection.Accounts.Users.GetByKey("UserKey");
    if (user != null)
    {
        user.Delete();
    }

    connection.Accounts.Users.Logout();
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task DeleteUserAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    await connection.Accounts.Users.DeleteByNameAsync("JohnSmith@example.com");

    await connection.Accounts.Users.LogoutAsync();
}
...
```


A deleted user is moved to the recycle bin and can be restored with the **RestoreByKey()** method (**RestoreByKeyAsync()**). To delete a user permanently, pass **false** as the second parameter of **DeleteByKey()** or **DeleteByName()**.
