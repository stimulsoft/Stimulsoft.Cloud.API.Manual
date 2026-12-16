# Share

Some elements of the navigator list, can have access from the outside, declared by the `ShareLevel` field: Private (not shared, only the users of its workspace see it), Team (shared with the users of its workspace), Registered (shared with all registered users) or Public (shared with everyone who has the link). The `ShareExpires` field sets the date when the access by the link ends. Manually these parameters can be set on the following form:


![](../../../../images/topics/Stimulsoft_Cloud.REST_API.Items.Share_1.png)


Software functionality is described using the command Items Share.


| **Name** | **Description** |
| --- | --- |
| [GET Info](GET_Info.md) | Getting information about access parameters of specified item in the cloud of the logged-in user |
| [PUT Edit](PUT_Edit.md) | Changing information about access parameters of specified item in the cloud of the logged-in user. |
| [DELETE Reset](DELETE_Reset.md) | Resetting access parameters of specified item in the cloud of the logged-in user to default. The `ShareLevel` field is set to Private (no access by the link), and the `ShareExpires` field (the date when the access by the link ends) is removed. |
