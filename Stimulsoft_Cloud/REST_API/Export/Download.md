# Download

### Description:

To download the exported file, use the destination file key returned by `POST /1/files`. You can [get the Item key using the Access Key command](https://docs.stimulsoft.com/Stimulsoft.Server.Manual/Toolbar/) in your [Stimulsoft Cloud account](https://cloud.stimulsoft.com/).


![](../../../images/topics/Stimulsoft_Cloud.REST_API.Export.Download_1.png)


### Url Structure:

`https://cloud.stimulsoft.com/1/files/{ItemKey}`


### Method:

`GET`


### Parameters:

Send the API key in the `Authorization` header using the `Bearer` scheme.


### CURL example:

```bash
curl -X GET -H "Authorization: Bearer YOUR_API_KEY" https://cloud.stimulsoft.com/1/files/6ad634d0764849b9801600ad8f7fe56b
```


### Returns:

Check `ResultSuccess` on the response and on each entry in `ResultCommands`. `ItemGet` returns the file metadata in `ResultItem`. Decode the Base64 string in the `ItemResourceGet` entry (ResultResource) to obtain the file bytes.


**Sample JSON response**

```json
...
{
    "Ident": "CommandListRun",
    "ContinueAfterError": false,
    "ResultCommands": [
        {
            "Ident": "ItemGet",
            "AllowDeleted": false,
            "ResultItem": {
                "Ident": "FileItem",
                "FileType": "Pdf",
                "ShareLevel": "Private",
                "HasItems": false,
                "StateKey": "3",
                "WorkspaceKey": "8a87e146d96e4b2e9aa127b22d6d98df",
                "Name": "Test",
                "Description": "This is a TEST",
                "Created": "\/Date(1588776549597)\/",
                "Modified": "\/Date(1588776602287)\/",
                "Visible": true,
                "Deleted": false,
                "IsMoveable": true,
                "Key": "6ad634d0764849b9801600ad8f7fe56b"
            },
            "ResultLastVersionKey": "87ea176df38346209cb4561ad86a8840",
            "ResultSuccess": true
        },
        {
            "Ident": "ItemResourceGet",
            "ResultResource": "JVBERi0xLjcNCiXi48/TDQoxIDAgb2JqDD........................", //your pdf file content
            "ResultSuccess": true
        }
    ],
    "ResultSuccess": true
}
...
```
