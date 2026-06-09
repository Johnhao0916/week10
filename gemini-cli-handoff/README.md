# Gemini CLI Handoff Bundle

Project: Cognitive Forge 認知鑄造所 landing page + client intake form

## Read This First

Gemini CLI, before making any change:

1. Read the complete folder structure first.
2. Understand the existing frontend project before editing anything.
3. Preserve the finished visual frontend exactly as provided.

Suggested first commands:

```bash
find . -maxdepth 3 -type f -print
```

Then open and read:

```text
frontend/index.html
docs/api-contract.md
docs/acceptance-checklist.md
```

## Hard Scope

You are only allowed to do backend work.

Build a local backend so the landing page can run on localhost and receive submitted form data.

Storage must be local only:

- Use a local JSON file, or
- Use SQLite.

Do not use an external database, cloud database, SaaS form endpoint, Google Sheet, Airtable, Supabase, Firebase, or any other remote storage.

## Frontend Rules

The frontend is already designed and approved. Do not redesign it.

On the form component, only add what is necessary to submit data to the new API:

- `onSubmit` handler behavior
- local submit state
- `fetch`

Do not change:

- markup
- styles
- layout
- class names
- visual hierarchy
- copywriting, except only if an API error message is needed through JavaScript without changing markup
- canvas hero visual
- service cards
- navigation
- success screen wording

Preserve all existing frontend visuals.

If the current static HTML already has submit behavior, update only the existing submit script so it posts to the backend API. Keep the success screen exactly the same and show it only after the API returns success.

## Required Backend Behavior

Implement a local server that:

- Serves the landing page at `http://localhost:<port>/`
- Accepts form submissions at `POST /api/intake`
- Stores each submission locally in JSON or SQLite
- Returns JSON responses
- Does basic validation for required fields and email format

Required submitted fields:

- `company`
- `title`
- `pain`
- `email`

Recommended saved fields:

- `id`
- `company`
- `title`
- `pain`
- `email`
- `createdAt`
- `userAgent` if available

## Suggested Implementation

Use a small Node.js backend, for example:

- `server.js`
- `package.json`
- `data/submissions.json`

This is only a suggestion. You may use another simple local backend if it keeps the scope above.

Do not introduce a large framework unless absolutely necessary.

## Expected User Flow

1. User runs the project locally.
2. User opens the landing page in the browser.
3. User fills in:
   - 公司名稱
   - 您的職稱
   - 目前 AI 開發最大的「失控痛點」
   - 聯絡 Email
4. User clicks submit.
5. Frontend sends the data to `POST /api/intake`.
6. Backend stores the data locally.
7. Frontend shows the existing success screen:

```text
感謝您的信任，Cognitive Forge 已收到您的請求，我們將審慎評估您的系統決策機制，並於 48 小時內與您聯繫。
```

## Final Deliverable Expected From Gemini CLI

After implementation, provide:

- The command to run the local server
- The localhost URL
- The local file or SQLite path where submissions are stored
- Confirmation that frontend markup, styles, layout, and class names were not changed
- Confirmation that the browser form submit was tested

