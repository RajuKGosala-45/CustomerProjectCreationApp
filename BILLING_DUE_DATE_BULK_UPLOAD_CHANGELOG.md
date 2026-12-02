# Billing Due Date Bulk Upload - Change Summary

This document summarizes the code modified or added for the Billing Due Date bulk-upload feature in the current working tree. The line numbers below refer to the current files and may shift as the code changes. Work Package and Demand bulk-upload changes are outside the scope of this document.

## End-to-end functionality

1. An Excel file can be uploaded and previewed on the Billing Due Dates screen. Valid rows are staged in the edit session; invalid rows appear in the preview with errors and can be skipped.
2. When saved, staged rows are sent to `POST /api/billing-plans/batch`.
3. The backend validates the contract, work package, currency, dates, usage, and amount against current SAP billing data, then submits the rows to SAP OData `$batch` in chunks of 50.
4. Each row's outcome is displayed in the table as `success`, `failed`, `unknown`, or `notAttempted`. If the outcome is `unknown`, verify it in SAP before retrying.
5. Uploads are limited to 2,000 rows. For Fixed Price and Periodic Service rows, the total of existing and uploaded plan amounts must not exceed the contract amount.

## Modified frontend files

| File / code lines | Changes |
|---|---|
| [ProjectWorkspace.tsx](./Frontend/src/pages/ProjectWorkspace.tsx#L1802-L1986) | Bulk-upload row types and validation helpers; Excel sheet/header parsing; Contract Line ID, linked Work Package, currency, contract type, due date, item usage, amount, and periodic service-date checks; 2,000-row cap and existing-plus-new amount check. Adds the upload modal, preview/error list, template download, and valid-row staging into the edit session. Required spreadsheet headers are `Contract Line ID` and `Billing Due Date`; supported columns also include `Contract Type`, `Work Package ID`, `Work Package Name`, `Item Usage`, `Note`, `Amount`, `Currency`, `Service Start`, and `Service End`. |
| [ProjectWorkspace.tsx](./Frontend/src/pages/ProjectWorkspace.tsx#L1994-L2033) | Tracks staged due-date rows by contract and adds uploaded drafts to the corresponding billing table. |
| [ProjectWorkspace.tsx](./Frontend/src/pages/ProjectWorkspace.tsx#L2067-L2158) | The save handler sends new rows through the batch API, applies per-row outcomes, retains unsuccessful rows for follow-up, and reports partial or complete success. Existing due-date edits continue to use the existing update endpoint. |
| [ProjectWorkspace.tsx](./Frontend/src/pages/ProjectWorkspace.tsx#L2190-L2255) | Displays processing status and errors on billing rows and builds the request payload with contract and plan fields. |
| [projectService.ts](./Frontend/src/services/projectService.ts#L290-L292) | Adds the typed batch response shape and supported result statuses. |
| [projectService.ts](./Frontend/src/services/projectService.ts#L395-L400) | Adds the frontend API client method for `POST /api/billing-plans/batch`. |
| [ProjectWorkspace.css](./Frontend/src/pages/ProjectWorkspace.css#L1028) | Adds a failed-status color for billing due-date result rows. |
| [Billing_Due_Dates_Upload_Template.xlsx](./Frontend/public/templates/Billing_Due_Dates_Upload_Template.xlsx) | Adds a sample Excel workbook that users can download for the upload. |

## Modified backend files

| File / code lines | Changes |
|---|---|
| [projectRoutes.js](./Backend/src/routes/projectRoutes.js#L174-L176) | Routes `POST /api/billing-plans/batch` to the new controller handler. |
| [projectController.js](./Backend/src/controllers/projectController.js#L528-L543) | Parses the request, checks for a project ID and non-empty plan rows, enforces the 2,000-row limit, returns row results, and maps validation and SAP errors to HTTP responses. |
| [projectService.js](./Backend/src/services/projectService.js#L857-L990) | Shares billing-plan payload construction with the single-create flow and validates each row against current project billing data. Checks contract type, linked work package, currency, date, allowed usage, amount, periodic service dates, and amount totals. Converts valid rows to SAP payloads, submits them in chunks of 50, and returns row-level outcomes. |
| [sapProjectIntegration.js](./Backend/src/integrations/sapProjectIntegration.js#L1523-L1605) | Builds and sends the SAP OData multipart `$batch` request with a CSRF token; parses each SAP HTTP response as success/failed/unknown; preserves SAP error reasons and marks timeout outcomes as unknown. |

## Related API/screen documentation

[API_AND_SCREEN_LOGIC.md](./API_AND_SCREEN_LOGIC.md#L35) adds the batch endpoint to the API list. [The billing batch description](./API_AND_SCREEN_LOGIC.md#L58) documents validation, chunking, and per-row outcomes; [the screen-flow description](./API_AND_SCREEN_LOGIC.md#L127) documents Excel validation, staging, and save behavior.

## Files checked but not listed as functional changes

`Frontend/src/App.tsx` only has trailing blank lines in the current diff; no Billing Due Date behavior was changed there.
