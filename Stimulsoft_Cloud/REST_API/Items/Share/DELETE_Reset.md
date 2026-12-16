# DELETE Reset

### Description:

Resetting access parameters of specified item in the cloud of the logged-in user to default. The `ShareLevel` field is set to Private (no access by the link), and the `ShareExpires` field (the date when the access by the link ends) is removed.


### Url Structure:

`https://cloud.stimulsoft.com/1/items/itemkey/share`


### Method:

`DELETE`


### Parameters:

A custom header `x-sti-SessionKey` contains the session key of the current user. The itemkey parameter in the URI is the key of item and indicates the item whose data of the parameters of public access you want to set to default.


### CURL example:

```bash
curl -X DELETE -H "x-sti-SessionKey: a690257860fe456aae4c852d41c12378" https://cloud.stimulsoft.com/1/items/d6f94af9dbb945499349f2a36a3741dd/share
```


### Returns:

The JSON object containing the field `ResultSuccess` which indicates that the command is executed successfully.


**Sample JSON response**

```json
...
{
    "Ident": "ItemSetShareInfo",
    "ResultSuccess": true
}
...
```
