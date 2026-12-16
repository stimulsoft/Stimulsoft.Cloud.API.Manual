# POST Create

### Description:

Creating a new key of the REST API for the logged-in user.


### Url Structure:

`https://cloud.stimulsoft.com/1/apikeys`


### Method:

`POST`


### Parameters:

A custom header `x-sti-SessionKey` contains the session key of the current user. In POST-data must specify the JSON-object describing the new key: Name is the name of the key, up to 100 characters; Scopes is the list of the scopes separated by commas, or * for all of them; `ExpiresDays` is the number of days the key works, from 1 to 365, 30 by default. To create a key without an expiration date, set `NoExpiration` to `true` instead of `ExpiresDays`.


**POST-data in the JSON-object**

```json
...
{
    'Name': 'Export',
    'Scopes': 'files:write,reporttemplates:write',
    'ExpiresDays': 90
}
...
```

### CURL example:

```bash
curl -X POST -H "x-sti-SessionKey: 1716cdf3dd2b480580824798a03f030d" -d "{ 'Name': 'Export', 'Scopes': 'files:write,reporttemplates:write', 'ExpiresDays': 90 }" https://cloud.stimulsoft.com/1/apikeys
```


### Returns:

The JSON object containing the field `ResultSecret` with the key itself and the field `ResultApiKey` with its description: Key is the identifier of the key for the `DELETE` request, Hint is the last characters of the key, Scopes, Created and Expires. The key is shown only in this answer, and the server keeps only its hash: save the key right away. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "ApiKeyCreate",
    "ResultApiKey": {
        "UserKey": "50a4f98ec1804a6498829b05554c5608",
        "Name": "Export",
        "Hint": "jn6A",
        "Scopes": "files:write,reporttemplates:write",
        "Created": "\/Date(1796981400000)\/",
        "Expires": "\/Date(1804757400000)\/",
        "Key": "910bbeed85b8d7f1293418d233cbb9a8"
    },
    "ResultSecret": "sti_gVIDMamdGaV2UNBFzxfgV9uc-qx9_zvLMxeNo4Yjn6A",
    "ResultSuccess": true
}
...
```
