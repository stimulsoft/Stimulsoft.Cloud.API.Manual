# Sign Up

### Description:

Create a new user


### Url Structure:

`https://cloud.stimulsoft.com/1/signup`


### Method:

`POST`


### Parameters:

In POST-data must specify the JSON-object describing a new user:


**POST-data in the JSON-object**

```json
...
{
    'FirstName': 'John',
    'LastName': 'Doe',
    'UserName': 'j@d.com',
    'Password': '111111'
}
...
```

### CURL example:

```bash
curl -X POST -d "{ 'FirstName': 'John', 'LastName': 'Doe', 'UserName': 'j@d.com', 'Password': '111111' }" https://cloud.stimulsoft.com/1/signup
```


### Returns:

The JSON object containing the field `ResultUserKey` with the key of the new user. `ResultActivationByEmail` is `true` if the new user must confirm the email address before the first login. `ResultLoginPossible` is `true` if a user with this user name and password already exists: no user is created, and you can log in. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "UserSignUp",
    "ResultUserKey": "ddb025415b68494ca8a9aee27ad73bc1",
    "ResultActivationByEmail": true,
    "ResultSuccess": true
}
...
```
