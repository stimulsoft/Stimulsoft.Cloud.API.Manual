# DELETE

### Description:

Deleting a key of the REST API of the logged-in user. The deleted key stops working at once.


### Url Structure:

`https://cloud.stimulsoft.com/1/apikeys/apikeykey`


### Method:

`DELETE`


### Parameters:

A custom header `x-sti-SessionKey` contains the session key of the current user. The apikeykey parameter in the URI is the identifier of the key, the Key field of the description of the key, not the key itself.


### CURL example:

```bash
curl -X DELETE -H "x-sti-SessionKey: 1716cdf3dd2b480580824798a03f030d" https://cloud.stimulsoft.com/1/apikeys/910bbeed85b8d7f1293418d233cbb9a8
```


### Returns:

The JSON object containing the field `ResultSuccess` which indicates that the command is executed successfully.


**Sample JSON response**

```json
...
{
    "Ident": "ApiKeyDelete",
    "ResultSuccess": true
}
...
```
