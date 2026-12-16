# GET List

### Description:

Getting a list of users in a cloud of the logged-in user.


### Url Structure:

`https://cloud.stimulsoft.com/1/users`


### Method:

`GET`


### Parameters:

A custom header `x-sti-SessionKey` contains the session key of the current user. You may use header `x-sti-WorkspaceKey`, containing key workspace that you are requesting a list of users.


### CURL example:

```bash
curl -X GET -H "x-sti-SessionKey: 55397673d1604f3a9aabf57c4ebaf856" https://cloud.stimulsoft.com/1/users
```


### Returns:

The JSON object containing the field `ResultUsers`, which is a list of members of the current workspace. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "UserFetchAll",
    "ResultUsers": [
        {

            "FirstName": "John",
            "LastName": "Doe",
            "UserName": "j@d.com",
            "Created": "\/Date(1424679345637)\/",
            "Modified": "\/Date(1424679345637)\/",
            "LastLogin": "\/Date(1424698541377)\/",
            "Key": "ddb025415b68494ca8a9aee27ad73bc1"
        },
        {

            "FirstName": "John5",
            "LastName": "Doe5",
            "UserName": "j5@d5.com",
            "Created": "\/Date(1424699430000)\/",
            "Modified": "\/Date(1424699430367)\/",
            "Key": "e7c2b7d3160f418b9286fbb24e7b0dd9"
        }
    ],
    "ResultSuccess": true
}
...
```
