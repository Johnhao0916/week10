# Acceptance Checklist

Gemini CLI should verify all items before finishing.

## Frontend Preservation

- Existing visual design is preserved.
- No markup changes were made except unavoidable script-only wiring.
- No CSS changes were made.
- No layout changes were made.
- No class names were changed.
- The hero canvas command-center visual still renders.
- The existing success screen wording is unchanged.

## Backend

- Local server starts successfully.
- Landing page is available on localhost.
- `POST /api/intake` accepts JSON.
- Backend validates required fields.
- Backend stores submissions in local JSON or SQLite.
- Backend does not use any external database or third-party form service.

## Browser Test

- Open the landing page in a browser.
- Fill all four form fields.
- Submit the form.
- Confirm the frontend shows the existing success screen.
- Confirm the submitted data appears in the local JSON file or SQLite database.

