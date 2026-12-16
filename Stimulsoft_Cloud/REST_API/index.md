# REST API

Use `https://cloud.stimulsoft.com/1/` for version 1 of the Cloud REST API. For a user session, call `GET /1/login` and pass `ResultSessionKey` to the examples below. Call `DELETE /1/logout` with the same `x-sti-SessionKey` header when you finish. Never embed credentials or long-lived API keys in browser code.


`GET /1/users/current` can return `ResultSuccess` set to `true` without `ResultUser` for an anonymous request. Check both fields. In .NET 8 or later, pass a reusable `HttpClient` with `BaseAddress` set to `https://cloud.stimulsoft.com/1/` including the trailing slash.


**C#**

```csharp
...
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;
public static class CloudApi
{
    public static async Task<JsonElement> GetCurrentUserAsync(
    HttpClient client, string sessionKey)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(sessionKey);
        using var request = new HttpRequestMessage(HttpMethod.Get, "users/current");
        request.Headers.Add("x-sti-SessionKey", sessionKey);
        using var response = await client.SendAsync(request);
        response.EnsureSuccessStatusCode();
        using var json = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
        var result = json.RootElement;
        if (!result.GetProperty("ResultSuccess").GetBoolean() ||
        !result.TryGetProperty("ResultUser", out var user) ||
        user.ValueKind != JsonValueKind.Object)
        throw new InvalidOperationException("Cannot read the current user.");
        return user.Clone();
    }
}
...
```

In a browser, call `await` `getCurrentUser(sessionKey)` inside an `async` function.


**JavaScript**

```javascript
...
async function getCurrentUser(sessionKey) {
    if (!sessionKey?.trim()) throw new Error("Missing session key.");
    const response = await fetch("https://cloud.stimulsoft.com/1/users/current", {
        headers: { "x-sti-SessionKey": sessionKey },
        cache: "no-store"
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const result = await response.json();
    if (result.ResultSuccess !== true || !result.ResultUser) throw new Error("Cannot read the current user.");
    return result.ResultUser;
}
...
```


> **Information**
>
> Stimulsoft Cloud does not support all of the REST API. A report template is run (/1/reporttemplates/&lt;reporttemplatekey&gt;/run) only with a key of the REST API, see [API Keys](API_Keys/index.md); with the session key of the login, the run is refused with the `AccessDenied` notice. The tree of items holds folders, report templates, report snapshots and files. The number of items and the size of uploaded files are limited by your Stimulsoft Cloud plan.


| **EndPoint** | **HTTP Verb** | **Action** |
| --- | --- | --- |
| `/1/login` | `GET` | [Login registered user](Login.md) |
| `/1/logout` | `DELETE` | [User logout](Logout.md) |
| `/1/apikeys` | `GET` | [Getting a list of the keys of the REST API](API_Keys/GET_List.md) |
| `/1/apikeys` | `POST` | [Creating a key of the REST API](API_Keys/POST_Create.md) |
| `/1/apikeys/<KeyId>` | `DELETE` | [Deleting a key of the REST API](API_Keys/DELETE.md) |
| `/1/signup` | `POST` | [New user registration](SignUp.md) |
| `/1/users` | `GET` | [Getting a list of users](Users/Get_List.md) |
| `/1/users` | `POST` | [Creating a new user](Users/Post_Create.md) |
| `/1/users/<UserId>` | `GET` | [Getting information about the user &lt;UserId&gt;](Users/Get_Info.md) |
| `/1/users/<UserId>` | `PUT` | [Changing user information &lt;UserId&gt;](Users/Put_Edit.md) |
| `/1/users/<UserId>` | `DELETE` | [Removing a user &lt;UserId&gt;](Users/Delete.md) |
| `/1/users/current` | `GET` | [Getting information about the current user](Users/Get_Info.md) |
| `/1/users/current` | `PUT` | [Changing the current user information](Users/Put_Edit.md) |
| `/1/users/<UserId>/changepassword` | `PUT` | [Change user password](Users/Change_password.md) |
| `/1/users/current/changepassword` | `PUT` | [Changing the password of the current user](Users/Change_password.md) |
| `/1/users/<Email>/resetpassword` | `PUT` | [Initialize the password reset of the user with this email](Users/Reset_password.md) |
| `/1/resetpassword/secretcode` | `PUT` | [Confirm password reset by a secret code](Users/Reset_password.md) |
| `/1/items` | `GET` | [Getting a list of items](Items/Get_List.md) |
| `/1/items/<ItemId>` | `GET` | [Getting information about the element &lt;ItemId&gt;](Items/GET_Info.md) |
| `/1/items` | `POST` | [Create a new item](Items/POST_Create.md) |
| `/1/items/<ItemId>` | `PUT` | [Changing information about the element &lt;ItemId&gt;](Items/PUT_Edit.md) |
| `/1/items/<ItemId>` | `DELETE` | [Deleting an element &lt;ItemId&gt;](Items/DELETE.md) |
| `/1/items/<ItemId>/share` | `GET` | [Getting information about public access to the element &lt;ItemId&gt;](Items/Share/GET_Info.md) |
| `/1/items/<ItemId>/share` | `PUT` | [Changing data on public access to the element &lt;ItemId&gt;](Items/Share/PUT_Edit.md) |
| `/1/items/<ItemId>/share` | `DELETE` | [Removing an element &lt;ItemId&gt; from public access](Items/Share/DELETE_Reset.md) |
| `/1/reporttemplates` | `GET` | [Getting a list of report templates](Report_Template/GET_List.md) |
| `/1/reporttemplates/<ReportTemplateId>/` | `GET` | [Getting information about the report template &lt;ReportTemplateId&gt;](Report_Template/GET_Info.md) |
| `/1/reporttemplates` | `POST` | [Creating a new report template](Report_Template/POST_Create.md) |
| `/1/reporttemplates/<ReportTemplateId>/` | `DELETE` | [Removing a report template &lt;ReportTemplateId&gt;](Report_Template/DELETE.md) |
| `/1/reporttemplates/<ReportTemplateId>/duplicate` | `POST` | [Creating a new copy of the report template in a cloud of the logged-in user.](Report_Template/POST_Duplicate.md) |
