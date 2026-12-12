# Signing Up

To register a new user in **Stimulsoft Cloud**, use the **SignUp()** method or its asynchronous version **SignUpAsync()**. Create the connection without a user name and a password: the constructor with them logs in at once, and the new user does not exist yet.


**.NET API**

```csharp
...
public void SignUp()
{
    var connection = new StiCloudConnection();
    var result = connection.Accounts.Users.SignUp("UserName@example.com", "Password");
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task SignUpAsync()
{
    var connection = new StiCloudConnection();
    var result = await connection.Accounts.Users.SignUpAsync("UserName@example.com", "Password");
}
...
```


Before it creates the user, the server checks that the user name is unique. The user name must be an email address, and the password must contain at least 6 characters. The password is stored on the server as a hash and is never sent to the client as plain text.


Another version of the method also takes the first name and the last name of the user:


**.NET API**

```csharp
...
var result = connection.Accounts.Users.SignUp("UserName@example.com", "Password", "FirstName", "LastName");
...
```


The method returns a **StiSignUpResult** object:


* **ActivationByEmail** - **true** if the new user must confirm the email address before the first login;

* **LoginPossible** - **true** if a user with this user name and password already exists: no user is created, and you can log in with the **Login()** method.
