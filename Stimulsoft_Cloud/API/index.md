# .NET API

The examples use Stimulsoft.Connect.API 2026.4.5. Supply credentials at runtime, replace the sample keys with your own test item or user keys and await methods that return Task. Log out in a finally block when the session ends.

The **Stimulsoft Cloud** platform provides a full-featured backend solution for your .NET application. The API gives quick access to the main functions of the system and automates the actions of Stimulsoft Cloud users in your application. Every method has a synchronous version and an asynchronous one with the **Async** suffix.


The API is the **Stimulsoft.Connect.API** NuGet package. Its classes are in the **Stimulsoft.Server.Connect** namespace (the connection and the methods for users and items) and the **Stimulsoft.Server.Objects** namespace (users, roles, items); the **StiFileType** enumeration is in **Stimulsoft.Base**. The examples of this section use these namespaces:


**.NET API**

```csharp
using Stimulsoft.Base;
using Stimulsoft.Server.Connect;
using Stimulsoft.Server.Objects;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
```


The work starts with a connection to Stimulsoft Cloud and a login:


**.NET API**

```csharp
var connection = new StiCloudConnection();
connection.Accounts.Users.Login("UserName@example.com", "Password");
```


The API is shared with Stimulsoft Server, and Stimulsoft Cloud does not support all of it:


* running a report template (**Run()**) and exporting a report snapshot (**Export()**) are not available: the server refuses them with the **AccessDenied** notice. Run and export reports in the report viewer of Stimulsoft Cloud or with the REST API and a key of the REST API, see [API Keys](../REST_API/API_Keys/index.md);

* the tree of items holds folders, report templates, report snapshots and files; the data source, calendar, contact list and scheduler items are not supported;

* the number of items, the size of uploaded files and the number of users are limited by your Stimulsoft Cloud plan.


When the server refuses a command, the method throws **StiServerException**; its **Notice** property tells the reason.
