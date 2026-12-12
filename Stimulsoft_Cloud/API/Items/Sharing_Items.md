# Sharing Items

Report templates, report snapshots and files can be shared: a shared item opens by a link outside the client application. To share an item, call the **SetShare()** method (**SetShareAsync()**) of a **StiReportTemplateItem**, **StiReportSnapshotItem** or **StiFileItem** object with the access level, a value of the **StiShareLevel** enumeration:


* **Private** - the item is not shared, only the users of its workspace see it;

* **Team** - the item is shared with the users of its workspace;

* **Registered** - the item is shared with all registered users;

* **Public** - the item is shared with everyone who has the link.


The second parameter is the date when the access by the link ends; without it, the link does not expire. The **GetShare()** method (**GetShareAsync()**) returns a **StiShareSettings** object with the access level (**Level**), the end date (**Expiries**) and the link (**Url**):


**.NET API**

```csharp
...
public void ShareReport()
{
    var connection = new StiCloudConnection();
    connection.Accounts.Users.Login("UserName@example.com", "Password");

    var report = connection.Items.GetByKey("ReportTemplateItemKey") as StiReportTemplateItem;
    report.SetShare(StiShareLevel.Public, DateTime.Now.AddDays(30));

    var shareUrl = report.GetShare().Url;
}
...
```


Asynchronous method:


**.NET API**

```csharp
...
public async Task ShareReportAsync()
{
    var connection = new StiCloudConnection();
    await connection.Accounts.Users.LoginAsync("UserName@example.com", "Password");

    var report = await connection.Items.GetByKeyAsync("ReportTemplateItemKey") as StiReportTemplateItem;
    await report.SetShareAsync(StiShareLevel.Public);

    var settings = await report.GetShareAsync();
    var shareUrl = settings.Url;
}
...
```


The **RefreshShareUrl()** method (**RefreshShareUrlAsync()**) creates a new link and returns it; the previous link stops working. To stop sharing an item, set the **Private** level.


The link can be placed on a web page, for example in an iframe; replace **SHARE_URL** with the link from the **Url** property:


**HTML**

```html
<html>
<head>
    <title>Sharing example</title>
</head>
<body>
    <p style="font-size: 40px;">The example of shared report.</p>
    <iframe src="SHARE_URL"></iframe>
</body>
</html>
```
