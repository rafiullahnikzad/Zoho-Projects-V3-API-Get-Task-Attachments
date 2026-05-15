# Zoho Projects V3 API: Get Task Attachments

A Zoho Deluge snippet that fetches all file attachments from a specific task in Zoho Projects using the **V3 API** — including attachment metadata, WorkDrive IDs, download URLs, and permanent URLs.

> ⚠️ **V3 API difference:** The response key is `"attachment"` (singular), not `"attachments"`. This trips up many developers migrating from V2.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Connection & Required Scopes](#connection--required-scopes)
- [API Endpoint](#api-endpoint)
- [Code](#code)
- [Response Fields](#response-fields)
- [How It Works](#how-it-works)
- [Configuration Reference](#configuration-reference)
- [Extending the Pattern](#extending-the-pattern)
- [Common Errors](#common-errors)
- [Related](#related)

---

## Overview

This snippet calls the Zoho Projects V3 REST API to list all attachments on a given task. For each attachment it logs:

- File name, type, and size
- Uploader name
- WorkDrive file ID (useful for WorkDrive API calls)
- Download URL, preview URL, and permanent URL

Use this as a building block for pipelines that download task files and send them elsewhere — e.g. uploading to Zoho Desk tickets, Sign documents, or WorkDrive folders.

---

## Prerequisites

| Requirement | Details |
|---|---|
| Zoho Projects portal | Must have API access enabled |
| Portal ID | Numeric ID of your Projects portal |
| Project ID | Numeric ID of the target project |
| Task ID | Numeric ID of the target task |
| Zoho Creator app | Script runs inside a Creator function or workflow action |
| Zoho connection | OAuth connection to Zoho Projects (see below) |

---

## Connection & Required Scopes

Create an OAuth connection in your Zoho Creator app under **Settings → Connections → Zoho OAuth**.

**Connection name used in this script:** `zohoprojects`

### Required OAuth Scopes

| Scope | Purpose |
|---|---|
| `ZohoProjects.portals.READ` | Read portal details |
| `ZohoProjects.projects.READ` | Read project details |
| `ZohoProjects.tasks.READ` | Read task details and metadata |
| `ZohoProjects.attachments.READ` | **List and read task attachments** — this is the critical scope |

### Optional Scopes (if extending to download/send files)

| Scope | Purpose |
|---|---|
| `ZohoProjects.attachments.CREATE` | Upload new attachments to tasks |
| `WorkDrive.files.READ` | Download the file from WorkDrive using `third_party_file_id` |

### How to Add Scopes in Zoho Creator

1. Go to **Settings → Connections**
2. Click **New Connection → Zoho OAuth**
3. Set **Service Name** to `Zoho Projects`
4. Add the scopes listed above
5. Authorise the connection
6. Use the connection name (`zohoprojects`) in your `invokeurl` blocks

> **Note:** If you already have a `zohoprojects` connection with only project/task scopes, you must edit it and add `ZohoProjects.attachments.READ` — otherwise the API returns an empty response or a `401 Unauthorised` error.

---

## API Endpoint

```
GET https://projectsapi.zoho.com/api/v3/portal/{portal_id}/projects/{project_id}/tasks/{task_id}/attachments
```

| Segment | Description |
|---|---|
| `portal_id` | Numeric ID of your Projects portal |
| `project_id` | Numeric ID of the project |
| `task_id` | Numeric ID of the task |

---

## Code

```deluge
// ============================================================
// GET TASK ATTACHMENTS — Zoho Projects V3 API
// Endpoint: /api/v3/portal/{portal_id}/projects/{project_id}
//           /tasks/{task_id}/attachments
// Connection scope required: ZohoProjects.attachments.READ
// ============================================================

portal_id  = "YOUR_PORTAL_ID";
project_id = "YOUR_PROJECT_ID";
task_id    = "YOUR_TASK_ID";

api_url = "https://projectsapi.zoho.com/api/v3/portal/"
        + portal_id + "/projects/"
        + project_id + "/tasks/"
        + task_id + "/attachments";

response = invokeurl
[
    url: api_url
    type: GET
    connection: "zohoprojects"
];

// NOTE: V3 API returns key "attachment" (singular), not "attachments"
attachments = response.get("attachment");

if(attachments != null && attachments.size() > 0)
{
    info "✅ Total files found: " + attachments.size();
    info "==========================================";

    for each att in attachments
    {
        att_id           = att.get("attachment_id");
        att_name         = att.get("name");
        att_type         = att.get("type");
        att_size         = att.get("size");
        att_created_by   = att.get("associated_by_name");
        att_workdrive_id = att.get("third_party_file_id");
        att_download_url = att.get("download_url");
        att_preview_url  = att.get("preview_url");
        att_permanent    = att.get("permanent_url");

        info "File Name     : " + att_name;
        info "Attachment ID : " + att_id;
        info "Type          : " + att_type;
        info "Size (bytes)  : " + att_size;
        info "Uploaded By   : " + att_created_by;
        info "WorkDrive ID  : " + att_workdrive_id;
        info "Download URL  : " + att_download_url;
        info "Permanent URL : " + att_permanent;
        info "------------------------------------------";
    }
}
else
{
    info "No attachments found.";
}

return "";
```

---

## Response Fields

Each object in the `attachment` list contains the following fields:

| Field | Key | Description |
|---|---|---|
| Attachment ID | `attachment_id` | Unique ID of this attachment in Zoho Projects |
| File Name | `name` | Original filename with extension |
| Type | `type` | File type/category (e.g. `file`, `url`) |
| Size | `size` | File size in bytes |
| Uploaded By | `associated_by_name` | Display name of the user who attached the file |
| WorkDrive File ID | `third_party_file_id` | WorkDrive resource ID — use this with the WorkDrive API to download or manage the file |
| Download URL | `download_url` | Direct download URL (authenticated) |
| Preview URL | `preview_url` | In-browser preview URL |
| Permanent URL | `permanent_url` | Stable long-lived URL for the file |

> **WorkDrive ID tip:** `third_party_file_id` is the key field if you need to fetch the actual file binary via the WorkDrive API (`/workdrive/v1/files/{id}/content`). It is more reliable than `download_url` for programmatic downloads.

---

## How It Works

1. **Build the URL** — concatenate the portal, project, and task IDs into the V3 API endpoint.
2. **Call the API** — `GET` request authenticated via the `zohoprojects` OAuth connection.
3. **Read the response** — extract the `"attachment"` key (singular — this differs from V2 which used `"attachments"`).
4. **Loop and log** — iterate through each attachment object and log all useful metadata fields.

The script returns an empty string on completion; in a real workflow you would replace the `info` statements with logic to process each attachment (download, forward, store, etc.).

---

## Configuration Reference

| Placeholder | Replace With |
|---|---|
| `YOUR_PORTAL_ID` | Your Zoho Projects portal numeric ID |
| `YOUR_PROJECT_ID` | The numeric project ID |
| `YOUR_TASK_ID` | The numeric task ID |
| `zohoprojects` | Your Zoho OAuth connection name |

### Finding Your IDs

**Portal ID:**
- Open Zoho Projects → Settings → Developer Space → Portal ID, or
- Call `GET https://projectsapi.zoho.com/api/v3/portals/` — the `id` field in the first portal object is your portal ID.

**Project ID and Task ID:**
- Open the project in Zoho Projects
- The URL contains both: `https://projects.zoho.com/portal/YOUR_PORTAL/project/PROJECT_ID/tasks/TASK_ID/`
- Or call `GET /api/v3/portal/{portal_id}/projects/` to list projects

---

## Extending the Pattern

### Download a File and Upload to Zoho Desk

Once you have the `download_url` or `permanent_url`, pipe the file to a Desk ticket attachment:

```deluge
for each att in attachments
{
    fileResp = invokeurl
    [
        url: att.get("download_url")
        type: GET
        connection: "zohoprojects"
    ];

    fileResp.setParamName("file");

    invokeurl
    [
        url: "https://desk.zoho.com/api/v1/tickets/YOUR_TICKET_ID/attachments"
        type: POST
        parameters: {"file": fileResp}
        connection: "zohodesk"
        content-type: "multipart/form-data"
    ];

    info "Uploaded to Desk: " + att.get("name");
}
```

### Download via WorkDrive API

If `download_url` is expired or restricted, use the WorkDrive file ID instead:

```deluge
workdrive_id = att.get("third_party_file_id");

fileResp = invokeurl
[
    url: "https://workdrive.zoho.com/workdrive/v1/files/" + workdrive_id + "/content"
    type: GET
    connection: "zohoworkdrive"
];
```

> Requires `WorkDrive.files.READ` scope on a separate `zohoworkdrive` connection.

### Filter by File Type

```deluge
for each att in attachments
{
    if(att.get("name").contains(".pdf"))
    {
        info "PDF found: " + att.get("name");
        // process PDF only
    }
}
```

### Store Attachment Metadata in Creator

```deluge
for each att in attachments
{
    input = Map();
    input.put("Attachment_Name", att.get("name"));
    input.put("Attachment_ID", att.get("attachment_id"));
    input.put("WorkDrive_ID", att.get("third_party_file_id"));
    input.put("Download_URL", att.get("download_url"));

    zoho.creator.addRow("your-portal", "your-app", "Task_Attachments", input);
}
```

---

## Common Errors

| Error | Likely Cause | Fix |
|---|---|---|
| `401 Unauthorised` | Missing `ZohoProjects.attachments.READ` scope | Edit the connection and add the scope |
| `attachment` key returns `null` | Task has no attachments, or wrong task ID | Verify the task ID and check the task manually in Projects UI |
| Empty response `{}` | Wrong portal or project ID | Double-check IDs via the portals list API |
| `download_url` returns 403 | URL has expired or requires re-authentication | Use `permanent_url` or fetch via WorkDrive API with `third_party_file_id` |
| V2 script returns nothing on V3 | Using `response.get("attachments")` instead of `response.get("attachment")` | Change the key to `"attachment"` (singular) |

---

## Related

- [Zoho Creator → Zoho Desk: File Upload via Deluge](../README_file_upload.md) — how to take a downloaded file and upload it to a Desk ticket
- [Full Onboarding Wizard Ticket Creator](../README.md) — end-to-end system using this pattern to transfer attachments from Creator to Desk
- [Zoho Projects V3 API Reference](https://www.zoho.com/projects/help/rest-api/task-attachments-api.html)
- [Zoho WorkDrive API — File Content](https://workdrive.zoho.com/apidocs/v1/)

---

*Built with Zoho Deluge | Zoho Projects V3 API | Zoho WorkDrive API*
