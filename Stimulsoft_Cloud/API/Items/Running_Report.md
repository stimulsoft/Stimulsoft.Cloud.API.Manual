# Running Report

> **Information**
>
> Running reports from the .NET API is not available in Stimulsoft Cloud: the server refuses the `Run()` and `RunAsync()` methods with the `AccessDenied` notice, and they throw `StiServerException`. The same applies to the export of report snapshots. Run and export reports in the report viewer of Stimulsoft Cloud or with the REST API and a key of the REST API, see [API Keys](../../REST_API/API_Keys/index.md).

To export a report template from your application, use the Cloud REST API. Keep the API key on the server and grant it the `files:write` and `reporttemplates:write` scopes.


1. Create a destination file with `POST /1/files`. Read its key from `ResultItems[0].Key`.


2. Send `PUT /1/reporttemplates/{reportTemplateKey}/run` with the destination key in `x-sti-DestinationItemKey`. Read `ResultTaskKey` from the response.


3. Check `GET /1/task/{taskKey}`. When the task completes successfully, download the destination file.


[Export a report to PDF](../../REST_API/Export/PDF.md)


[Track task status](../../REST_API/Export/Track_Task_Status.md)


[Download the file](../../REST_API/Export/Download.md)
