# API Keys

A key of the REST API lets an application call the REST API of **Stimulsoft Cloud** on behalf of a user without the password and without the login. The key opens only the groups of commands chosen when it is created, and it expires after the chosen number of days. In Stimulsoft Cloud, running a report template and exporting a report snapshot work only with a key.


A key starts with sti_. Send it in the `Authorization` header with the `Bearer` scheme instead of the `x-sti-SessionKey` header; a request with a key must not have the `x-sti-SessionKey` header:


```bash
curl -X GET -H "Authorization: Bearer sti_gVIDMamdGaV2UNBFzxfgV9uc-qx9_zvLMxeNo4Yjn6A" https://cloud.stimulsoft.com/1/items
```


### Scopes

A key opens the groups of commands of its scopes. A scope is a group and a level: read opens the `GET` requests of the group, write opens all the requests of the group and includes read. The * scope opens all the groups.


| **Scopes** | **Requests** |
| --- | --- |
| `items:read, items:write` | The items of the tree: `/1/items` and the access by a link (/1/items/&lt;itemkey&gt;/share). |
| `reporttemplates:read, reporttemplates:write` | The report templates: `/1/reporttemplates`, the run of a report (/run) and the copy of a report template (/duplicate). |
| `reportsnapshots:read, reportsnapshots:write` | The report snapshots: `/1/reportsnapshots` and the export of a report snapshot (/export). |
| `files:read, files:write` | The files: `/1/files`, the creation, the download and the deletion of a file. |
| `users:read, users:write` | The users: `/1/users`, except the change and the reset of a password. |
| `db:read, db:write` | The databases of Stimulsoft Cloud: `/1/db`. |

Any key can get the status of a task (GET /1/task/&lt;taskkey&gt;) and the current user (GET /1/users/current). A key never opens the other commands: the login and the logout, the sign up, the change and the reset of a password, the keys themselves and all the commands out of the groups above.


For example, the export of a report (see [Export](../Export/index.md)) needs a key with the `files:write` and `reporttemplates:write` scopes: the file for the result is created, the report template is run, and the file is downloaded.


### Limits

A key works while it is not expired, its user can log in, and the workspace of the user has an active subscription of Stimulsoft Cloud. Otherwise, and when the key has no scope for the request, the answer has `ResultSuccess` `false` and the reason in `ResultNotice`.


The keys are created, listed and deleted with the session key of the login, not with another key:


| **Name** | **Description** |
| --- | --- |
| [GET List](GET_List.md) | Getting a list of the keys of the logged-in user. |
| [POST Create](POST_Create.md) | Creating a new key for the logged-in user. |
| [DELETE](DELETE.md) | Deleting a key of the logged-in user. |
