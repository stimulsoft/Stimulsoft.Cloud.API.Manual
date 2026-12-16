# GET List

### Description:

Getting a list of the keys of the REST API of the logged-in user.


### Url Structure:

`https://cloud.stimulsoft.com/1/apikeys`


### Method:

`GET`


### Parameters:

A custom header `x-sti-SessionKey` contains the session key of the current user.


### CURL example:

```bash
curl -X GET -H "x-sti-SessionKey: 1716cdf3dd2b480580824798a03f030d" https://cloud.stimulsoft.com/1/apikeys
```


### Returns:

The JSON object containing the field `ResultApiKeys` with the list of the keys: the identifier (Key), the name, the last characters of the key (Hint), the scopes, the time of creation, the time of expiration and the time of the last use (LastUsed). The keys themselves are not returned. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "ApiKeyFetchAll",
    "ResultApiKeys": [
        {
            "UserKey": "50a4f98ec1804a6498829b05554c5608",
            "Name": "Export",
            "Hint": "jn6A",
            "Scopes": "files:write,reporttemplates:write",
            "Created": "\/Date(1796981400000)\/",
            "Expires": "\/Date(1804757400000)\/",
            "LastUsed": "\/Date(1797067800000)\/",
            "Key": "910bbeed85b8d7f1293418d233cbb9a8"
        },
        {
            "UserKey": "50a4f98ec1804a6498829b05554c5608",
            "Name": "Reading",
            "Hint": "LiEA",
            "Scopes": "items:read",
            "Created": "\/Date(1796117400000)\/",
            "Key": "e21efd1e4e20e413a1cc4f749df60af0"
        }
    ],
    "ResultSuccess": true
}
...
```
