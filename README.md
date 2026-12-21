# DocAI Bot

> An intelligent document handling bot inside Microsoft Teams. Users upload project files; the bot classifies them, routes them to the right project folder, updates eShare and checklist metadata, and answers project questions with links to the source documents.

**Stack:** React · React Hook Form · Zod · Tailwind CSS · Teams JS SDK (SSO token) · Axios interceptors · Azure Blob Storage (SAS URLs) · FastAPI · Python

**My part:** React frontend: upload, review forms, validation, auth and session handling, integrated with the FastAPI backend and Azure.

![Review dialog](img/review.jpg)

An interactive version of this case study, with diagrams and annotated screens, is in [`index.html`](index.html). Download the repo and open the file in a browser.

---

## Contents

- [Problem](#problem)
- [End-to-end journey](#end-to-end-journey)
- [Upload](#upload)
- [Review: four tabs that unlock in order](#review-four-tabs-that-unlock-in-order)
- [Duplicate Check](#duplicate-check)
- [eShare metadata](#eshare-metadata)
- [Checklist](#checklist)
- [Session handling](#session-handling)
- [Project Q&A and shortcuts](#project-qa-and-shortcuts)
- [Architecture](#architecture)
- [How the frontend pieces fit, in code](#how-the-frontend-pieces-fit-in-code)
- [Engineering decisions](#engineering-decisions)
- [In 30 seconds](#in-30-seconds)

---

## Problem

Site plans, sales orders, specifications and transport plans arrive all the time. Each one has to land in the right project, phase and folder, with a consistent name, and the project's metadata has to be kept in step.

- Manual sorting into project, phase and folder
- Duplicate files and inconsistent file names
- Customer IDs, SAP project numbers and order values typed into several systems
- Unsafe files slipping into project folders

**Solution:** a bot in the tool people already use. The user drops in files; the backend classifies them and pre-fills everything it can; the user only fixes what the bot was unsure about and confirms.

---

## End-to-end journey

1. **Start**: the user says hi or types `#Upload`; the bot replies with a *Start uploading* card.
2. **Select files**: up to 6 files, removable before upload.
3. **Upload**: session, SAS URLs, direct upload to Azure with progress and retry.
4. **Processing**: the backend classifies and checks the files; the bot posts *View details*.
5. **Review**: Document Review, then Duplicate Check, eShare and Checklist.
6. **Stored**: files saved to project folders; metadata updated.
7. **Ask**: project questions answered with source document links.

![Welcome card](img/welcome.jpg)

---

## Upload

| Empty state | Files selected |
|---|---|
| ![Upload dialog, empty](img/upload-empty.jpg) | ![Upload dialog with progress](img/upload-progress.jpg) |

### Selection rules
- Drag and drop or browse; both feed the same selected-files list.
- **Maximum 6 files.** Selecting more shows *"You can select maximum of 6 files."*
- **Upload is disabled** until at least one file is selected; the button shows the count, such as *Upload (6)*.
- Any file can be **unselected** with its delete icon.

### Upload outcomes
- **Progress:** each file shows how much is uploaded and how much remains.
- **Success:** *"File uploaded successfully"* appears and the popup closes.
- **Failure:** a **Retry** button re-sends the upload call, up to **3 retries**.
- **Still failing:** an error explains the issue and asks the user to try again after some time.

### Upload sequence

```mermaid
sequenceDiagram
    participant App as React app
    participant API as FastAPI
    participant Blob as Azure Blob Storage
    App->>API: create session
    API-->>App: sessionId
    App->>API: file list: names, sizes (sessionId)
    API-->>App: one SAS URL per file
    App->>Blob: PUT file to its SAS URL (no Bearer token)
    Blob-->>App: upload progress events → progress bar %
    Blob-->>App: 201 Created → "File uploaded successfully", popup closes
    opt on failure
        App->>Blob: user clicks Retry → PUT again (max 3 retries)
        Note over App,Blob: after 3 failed retries: "please try again after some time"
    end
    Note over API: backend processes the files, bot posts "view details"
```

Two calls to FastAPI prepare the session and the SAS URLs; the file bytes go straight from the browser to Azure, so the backend never carries the upload traffic.

### Processing

![Processing messages](img/processed.jpg)

After the upload the bot says it will update the user when processing is complete. The FastAPI/Python backend classifies each file, checks it for security threats, detects duplicates and pre-fills project details. When it finishes, the bot posts *"The selected files are processed. Click here to view details"*, which opens the review dialog for that session.

---

## Review: four tabs that unlock in order

Only Document Review is open at first. Saving it successfully locks it and unlocks the other three, so nobody resolves duplicates or edits metadata for files whose project isn't settled yet.

| Tab | At first | After Document Review is confirmed |
|---|---|---|
| Document Review | Enabled | Disabled |
| Duplicate Check | Disabled | Enabled |
| eShare | Disabled | Enabled |
| Checklist | Disabled | Enabled |

### Document Review: three sections

![Document Review](img/review.jpg)

- **Files cannot be processed:** files with problems, such as *"Security threat found, try uploading another file."* These are not filed.
- **Please help me here:** the bot couldn't match everything; the user fills in the missing details.
- **Need your confirmation here:** the bot pre-filled every field; the user checks that the details are right.

### Each file row is a small dynamic form

| Column | Type | Behaviour |
|---|---|---|
| Project attribute | Dropdown | Customer ID, customer number, project number (SAP), customer order number, or eShare search |
| Attribute value | Dynamic | Its label and options follow the chosen attribute: choose Customer ID and the column becomes Customer ID; choose project number and it becomes Project No (SAP). Options are fetched from the API. |
| Project title | Read-only | Filled from the matched project |
| Select phase | Static dropdown | Values such as SAL or EXM |
| Select folder | Static dropdown | Values such as Kundenanfrage, Interne_Doku or Baustellenunterlagen |

**eShare search** is the extra attribute option: it searches the client's eShare portal, and the result supplies the customer order number, customer and project title used to match the file to its project.

### Validation

![Validation error](img/review-validation.jpg)

A wrong value turns its field red with *"Incorrect Input"*, and the footer names the field: *"Please provide correct Input for – Customer Id"*. While any field is invalid, **Confirm changes** stays disabled. Once it is valid and the save succeeds, Document Review locks and the next three tabs open.

---

## Duplicate Check

![Duplicate Check](img/duplicate-check.jpg)

Two lists: files whose names already exist in the project, and unique files. For each duplicate the user picks one action:

- **Replace** the existing file, using the updated name
- **Save as new version** next to it
- **Cancel** and keep what is there

Every file gets a standard name: date, project code, document type and version, such as `20260603_KG0811_Planen_v1.0.dwg`.

---

## eShare metadata

![eShare tab](img/eshare.jpg)

For each eShare ID the tab shows the project title and the fields extracted from the files: customer PO number, customer name, SAP project number, location or asset reference, customer order number.

The user checks that processing didn't create **duplicate fields or duplicate details** in the database. Any duplicate column, or a whole duplicate entry, is removed with its × before confirming.

---

## Checklist

The project checklist works like eShare: remove duplicate columns and correct any value. When a value from the documents differs from the one already stored, the field is flagged so the user decides which is right.

| Conflicts flagged | Conflicts resolved |
|---|---|
| ![Checklist with mismatches](img/checklist-mismatch.jpg) | ![Checklist valid](img/checklist-valid.jpg) |

*"Different Name found"* and *"Different Value found"* flag conflicting duplicates, and Confirm changes stays disabled until they are removed.

![Files stored](img/stored.jpg)

After **Confirm changes** the bot posts that the valid files are stored in their project folders and the selected eShare and checklist metadata is updated.

---

## Session handling

Chat history keeps every old card, so a user can scroll back and click *Start uploading* or *View details* again. Each click checks the state of its session first.

| User clicks | Session already reviewed | Result |
|---|---|---|
| Start uploading on an old card | Yes | *"This session is already viewed. Please create new session."* A **New session** button creates a fresh session. |
| View details on an old message | Yes | Popup: *"This form is already viewed."* |
| Either button | No | Continues the session where it left off |

This keeps each session's data from being submitted twice and stops edits to a batch that is already filed.

---

## Project Q&A and shortcuts

| Project question | `#Upload` command |
|---|---|
| ![Q&A answer](img/qa-answer.jpg) | ![Upload command](img/upload-command.jpg) |

Users can ask about any project, such as *"What is the project value for ABC Hospital AC project?"*. The bot replies with the answer and a **Documents** chip whose links (Document Files, Contract Files) show where the answer came from. The `#Upload` command starts a new upload without scrolling back to the welcome card.

---

## Architecture

The React app runs inside Teams. Calls to FastAPI carry the user's Teams SSO token, added by one Axios interceptor; file bytes go straight to Azure using SAS URLs issued by the backend.

```mermaid
flowchart LR
    subgraph TEAMS["Microsoft Teams"]
        CHAT["Bot chat: cards and messages"]
        subgraph APP["React app (dialogs)"]
            UI["UI components · Tailwind CSS"]
            FORMS["Forms · React Hook Form + Zod"]
            SDK["Teams JS SDK → SSO token"]
            APICLIENT["API client<br/>Axios + auth interceptor"]
            UPLOAD["Upload client<br/>SAS PUT · progress · retry"]
        end
    end
    subgraph API["FastAPI (Python)"]
        SESS["Sessions and SAS URLs"]
        PIPE["Processing pipeline<br/>classify · security scan · duplicates · rename"]
        SAVE["Save review: folders · eShare · checklist"]
        QA["Project Q&A with source links"]
        STATE["Session state: already viewed?"]
    end
    BLOB[("Azure Blob Storage")]
    ESHARE["eShare portal"]

    CHAT -- "opens dialog" --> APP
    SDK -- token --> APICLIENT
    APICLIENT -- "HTTPS + Bearer token" --> API
    API -- "bot messages" --> CHAT
    UPLOAD -- "PUT file with SAS URL" --> BLOB
    API -- "SAS · read files" --> BLOB
    API -- "search · update" --> ESHARE
```

---

## How the frontend pieces fit, in code

*Simplified sketches of the approach, written for this write-up; names and details differ from the production code.*

### Auth token on every API call

```js
import axios from "axios";
import { authentication } from "@microsoft/teams-js";

export const api = axios.create({ baseURL: API_BASE_URL });

// Runs before every request: one place adds the Teams SSO token
api.interceptors.request.use(async (config) => {
  const token = await authentication.getAuthToken();
  config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### Session, SAS URLs and direct upload

```js
const MAX_RETRIES = 3;

export async function startUpload(files) {
  const { data: { sessionId } } = await api.post("/sessions");
  const { data: { uploads } } = await api.post(`/sessions/${sessionId}/files`, {
    files: files.map((f) => ({ name: f.name, size: f.size })),
  });
  return { sessionId, uploads }; // [{ fileName, sasUrl }]
}

// Plain axios, not `api`: the SAS URL already carries the permission
export function putToAzure(file, sasUrl, onProgress) {
  return axios.put(sasUrl, file, {
    headers: { "x-ms-blob-type": "BlockBlob", "Content-Type": file.type },
    onUploadProgress: (e) => onProgress(Math.round((e.loaded * 100) / e.total)),
  });
}

// Retry button: at most 3 retries per file, then a final error
export function canRetry(retries) {
  return retries < MAX_RETRIES;
}
```

### Review form: dynamic rows, dependent fields, Zod rules

```jsx
const fileSchema = z.array(z.instanceof(File))
  .min(1)
  .max(6, "You can select maximum of 6 files.");

const rowSchema = z.object({
  attribute: z.enum(["customerId", "customerNumber", "projectNumber",
                     "customerOrderNumber", "eShareSearch"]),
  attributeValue: z.string().min(1, "Incorrect Input"),
  phase: z.string().min(1),
  folder: z.string().min(1),
});
const reviewSchema = z.object({ files: z.array(rowSchema) });

const { control, handleSubmit, formState: { isValid } } = useForm({
  resolver: zodResolver(reviewSchema),
  mode: "onChange",
  defaultValues: { files: prefilledRows }, // bot's pre-filled details
});
const { fields } = useFieldArray({ control, name: "files" }); // one row per file

// Inside a row: the second column follows the chosen attribute
const attribute = useWatch({ control, name: `files.${index}.attribute` });
useEffect(() => {
  fetchAttributeOptions(attribute).then(setOptions);
}, [attribute]);

<button disabled={!isValid}>Confirm changes</button>
```

---

## Engineering decisions

| Decision | Reason |
|---|---|
| Direct upload to Azure with SAS URLs | Files skip the API server, so uploads are faster and the backend stays light; short-lived SAS URLs keep storage keys out of the browser. |
| One backend session per upload | Ties a batch of files to its processing, review and final save, and lets the app detect sessions already reviewed. |
| Axios interceptor for the token | The Teams SSO token is added in one place instead of in every call; the Azure upload uses a separate client without it. |
| Per-file progress and a 3-retry limit | Users see exactly which file is slow or failed, and a bounded retry avoids endless loops before showing a clear error. |
| React Hook Form with `useFieldArray` | Many rows of fields with few re-renders, and pre-filled values loaded straight into the form. |
| Zod schemas | One declared set of rules drives field errors, the footer message and the disabled Confirm button. |
| Dependent fields via `useWatch` | The value column and its options follow the chosen project attribute, fetched only when needed. |
| Tabs unlock in order | Duplicates and metadata are only resolved once each file's project, phase and folder are confirmed. |
| Session state checks on old buttons | Stops duplicate submissions from chat history and offers a clean new session instead. |
| Tailwind CSS | Fast, consistent styling that matches the Teams look without a separate design system. |

---

## In 30 seconds

> I built the React frontend of DocAI Bot, a Microsoft Teams bot that classifies project documents and files them in the right folders. An upload first creates a backend session, gets a SAS URL per file and uploads straight to Azure Blob Storage, with per-file progress and up to three retries. After the FastAPI backend processes the files, users review them in four tabs that unlock in order: Document Review, Duplicate Check, eShare and Checklist. The forms use React Hook Form and Zod, with dynamic rows and fields that change with the chosen project attribute. A Teams SSO token is added to every API call by an Axios interceptor, and session checks stop old chat buttons from resubmitting a finished batch.

*Screens show sample data. Backend internals, such as the classification and Q&A models, are described at the level visible from the frontend.*
