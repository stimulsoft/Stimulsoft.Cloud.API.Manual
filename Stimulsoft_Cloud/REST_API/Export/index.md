# Export

> **Information**
>
> In Stimulsoft Cloud, a report runs only with a key of the REST API: send the requests of this section with the `Authorization`: `Bearer` header of a key with the `files:write` and `reporttemplates:write` scopes instead of the `x-sti-SessionKey` header, see [API Keys](../API_Keys/index.md). With the session key of the login, the run of a report (PUT https://cloud.stimulsoft.com/1/reporttemplates/&lt;reporttemplatekey&gt;/run) gets `ResultSuccess` `false` and the `AccessDenied` notice in `ResultNotice`.

`ExportSet-object` contain information about settings for data exporting to more files formats. Each of these formats supports unique features, so different types of files there are different sets of settings.

Full description of the options can be found in the documentation here [https://docs.stimulsoft.com/Stimulsoft.Reports.Dashboards.Programming.Manual/Engine/Exports/](https://docs.stimulsoft.com/Stimulsoft.Reports.Dashboards.Programming.Manual/Engine/Exports/)


Any ExportSet-object contain fields '`Ident`' and '`PageRange`'.


`Ident` describes the format in which you want to export data. Values for this field listed in the table below. `ExportSet` Idents:


| **Identifier** | **Description** |
| --- | --- |
| [PDF](PDF.md) | PDF-file |
| [XPS](XPS.md) | XPS-file |
| [PowerPoint](Power_Point.md) | MS PowerPoint presentation file |
| [HTML](HTML.md) | HTML-file |
| [Text](Text.md) | Text file |
| [RichText](RichText.md) | RichText file format (RTF) |
| [Word](Word.md) | MS Word document file |
| [OpenDocumentWriter](OpenDocumentWriter.md) | OpenDocument-file for Writer |
| [Excel](Excel.md) | MS Excel document file |
| [OpenDocumentCalc](OpenDocumentCalc.md) | OpenDocument-file for Calc |
| [Data](Data.md) | One of multiple data format |
| [Image](Image.md) | One of multiple image format |

`PageRange` describes the pages of the report, which need to be processed. There are three possible values: All pages, Current page and selected pages or range of pages (see the table below). `ExportSet` `PageRange`:


| **All** | **Current Page** | **Selected Pages (e.g. 1, 3, 5-7)** |
| --- | --- | --- |
| `"PageRange": {},` | `"PageRange": {` `"RangeType": 2` `},` | `"PageRange": {` `"RangeType": 3,` `"PageRanges": "1,3,5-7"` `},` |
