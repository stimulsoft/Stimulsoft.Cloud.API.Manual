# Open Document Writer

> **Information**
>
> In Stimulsoft Cloud, this export works only with a key of the REST API, see [API Keys](../API_Keys/index.md) and [Export](index.md). Replace `YOUR_API_KEY` with a REST API key that has `files:write` and `reporttemplates:write` scopes. Replace the sample template key in the URL and use the key returned by `POST /1/files` in `x-sti-DestinationItemKey`.

There are two stages in the export of a report template:

* A file item is created for a future report;

* Export a report template to the destination file item.

### Create Destination File Item


### Url Structure:

`https://cloud.stimulsoft.com/1/files`


### Method:

`POST`


### Parameters:

Send the API key in the `Authorization` header using the `Bearer` scheme. Send a JSON object describing the new file item.


**POST-data in the JSON-object**

```json
...
{
    'Ident': 'FileItem',
    'Name': 'ODW',
    'Description': 'This is a sample export to Open Document Writer',
    'FileType': 'OpenDocumentWriter'
}
...
```

### CURL example:

```bash
curl -X POST -H "Authorization: Bearer YOUR_API_KEY" -H "Content-Type: application/json" -d '{"Ident": "FileItem", "Name": "ODW", "Description": "This is a sample export to Open Document Writer", "FileType": "OpenDocumentWriter"}' https://cloud.stimulsoft.com/1/files
```


### Returns:

Read the destination file key from `ResultItems[0].Key`. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "CommandListRun",
    "ContinueAfterError": false,
    "ResultCommands": [
        {
            "Ident": "ItemSave",
            "AllowSignalsReturn": false,
            "SaveEmptyResources": false,
            "ResultItems": [
                {
                    "Ident": "FileItem",
                    "FileType": "OpenDocumentWriter",
                    "ShareLevel": "Private",
                    "HasItems": false,
                    "StateKey": "1",
                    "WorkspaceKey": "8a87e146d96e4b2e9aa127b22d6d98df",
                    "Name": "ODW",
                    "Description": "This is a sample export to Open Document Writer",
                    "Created": "\/Date(1588776549595)\/",
                    "Modified": "\/Date(1588776549595)\/",
                    "Visible": true,
                    "Deleted": false,
                    "IsMoveable": true,
                    "Key": "6ad634d0764849b9801600ad8f7fe56b"
                }
            ],
            "ResultSuccess": true
        },
        {
            "Ident": "ItemResourceSave",
            "Type": "Insert",
            "ResultVersionKey": "236b612ef1ea4de6842e1cc4fd299e0e",
            "ResultSuccess": true
        }
    ],
    "ResultSuccess": true
}
...
```

### Export report template to Destination File Item


### Url Structure:

`https://cloud.stimulsoft.com/1/reporttemplates/{ReportTemplateKey}/run`


### Method:

`PUT`


### Parameters:

Send the API key in the `Authorization` header using the `Bearer` scheme. A custom header `x-sti-DestinationItemKey` contains the unique key of the container element. When creating the container element, it is indicated as the value of the `Key` parameter in response.  In PUT-data must specify the JSON-object, which describing the new file item:


**PUT-data in the JSON-object**

```json
...
{
    'FileItemName': 'ODW',
    'ExportSet': {
        'Ident': 'OpenDocumentWriter',
        'PageRange': {},
        'ImageQuality': '0.75',
        'ImageResolution': '200',
        'RemoveEmptySpaceAtBottom': 'false'
        ...
    }
}
...
```

### CURL example:

```bash
curl -X PUT -H "Authorization: Bearer YOUR_API_KEY" -H "x-sti-DestinationItemKey: 6ad634d0764849b9801600ad8f7fe56b" -H "Content-Type: application/json" -d '{"FileItemName": "OpenDocumentWriter", "ExportSet": {"Ident": "OpenDocumentWriter", "PageRange": {}, "ImageQuality": "0.75", "ImageResolution": "200", "RemoveEmptySpaceAtBottom": "false"}}' https://cloud.stimulsoft.com/1/reporttemplates/a8dde8679ecb43cbbba190786a2b44f3/run
```


### Returns:

The JSON object contains the field "`ResultTaskKey`," which holds the key of the export task running in the background. The success of the command execution is checked by the content of the field `ResultSuccess`.


**Sample JSON response**

```json
...
{
    "Ident": "ReportRun",
    "AllowNotifications": false,
    "AllowSignals": false,
    "FileType": "ReportSnapshot",
    "ItemVisibility": true,
    "NotificationVisibility": false,
    "ResultTaskKey": "aff29fe55fb54c4d82951dddc7e6d6ef",
    "ResultSuccess": true
}
...
```
