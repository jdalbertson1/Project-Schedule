# NEORide EZData Schedule — Web App

A web replacement for `EZData_Schedule.xlsm`. Everything the workbook did, without macros, plus a few things it never did.

- **Dashboard** — overall completion (weighted — see below), items due in the next 14 days, in-progress / complete counts, phase summary, a project budget gauge, and a Key documents section. The near-term actions list also folds in anything past due and not complete — no separate overdue table; those rows just show their deadline in red text instead. Every row is editable right there with the same Edit/Delete buttons as the Schedule tab — title, dates, lead, status, % complete, notes — and a save updates the Schedule tab, the dashboard, and any future-dated meeting agenda's snapshot table all at once, since it's the same underlying task record.
- **Project budget gauge** — an arc gauge comparing invoiced-to-date to total budget, pulled from BigTime (summed from every task under the project — BigTime tracks budget at the task level, not as a single project-level number). Refreshes at most twice a month (the 8th and 25th), not on every page load, since this data doesn't move daily. Requires `BIGTIME_API_KEY` and `BIGTIME_FIRM_ID` — see the BigTime setup step below.
- **Key documents** — link files already sitting in Dropbox directly on the dashboard, grouped by phase. Click **+ Add document**, pick the file from the Dropbox Chooser popup (your normal Dropbox folder browser — no copy-pasting share links), choose which phase it belongs to, and it appears as a tile immediately with the filename as its title. Requires the Dropbox Chooser to be enabled for your app — see the Dropbox setup step below.
- **Schedule** — the full WBS table with the 48-month Gantt view, phase color coding, and inline editing of leaf rows. The WBS and Task/Subtask columns stay frozen while you scroll right through the Gantt view. Parent rows roll up automatically (min start, max deadline, **weighted** average % of leaf tasks). Marking a task Complete always sets it to 100%. Drag any row by its ⋮⋮ handle to reorder it or drop it onto another row to nest it underneath — hover the top/bottom edge of a row to drop as a sibling before/after it, or the middle to drop inside it as a child. Hovering the seam between two rows also reveals a **+** button to add a brand-new task right there — title, start date, and deadline are required (lead/notes optional); its WBS, level, and phase are derived entirely from where you drop it, exactly like a drag move. WBS numbers, sort order, and rollup percentages all recompute automatically; a formerly-leaf task you add something under becomes a parent row on the spot.
- **Weight** — each leaf task's weight is its duration in days (deadline − start date, inclusive), computed automatically — a 1-day task counts for 1 toward its parent's rollup, a 1000-day task counts for 1000, so long-running or recurring line items aren't diluted by lots of small finished tasks. Not editable directly; change the dates to change the weight.
- **Marking a task Complete always sets it to 100%**, no matter what the % field said before — enforced on the server so this holds however the change was made (inline edit, Add Task form, or AI fill).
- **Add task** — the Task Entry form. WBS numbers are generated and the line is inserted into the right block automatically, exactly like the old `SubmitTask` macro (including "new subtask" creation). Optionally, speak or type a plain-language description ("Josh needs to draft the security plan outline by next Friday, medium priority") and AI fills in the form fields for you to review before submitting — see the `ANTHROPIC_API_KEY` setup below.
- **Files** — a central place for meeting/discovery-session recordings, Word documents, and any other file, stored in an S3-compatible bucket (Cloudflare R2 recommended — see setup below). Upload a file of any type, optionally tag it with a phase and/or a set of meeting notes, and it gets a permanent link (`/r/<token>`) safe to copy and send to anyone — opening it always redirects to a freshly generated, short-lived download URL, so the link itself never goes stale. Uploads go straight from your browser to the bucket, so even multi-GB video doesn't pass through the app server.
- **Meetings** — create a dated agenda that auto-imports a snapshot of what's due in the next two weeks (as a table, same columns as the dashboard's near-term list) under an "EZData" section, plus a "NEORide Technology On-Call Projects" section for anything else. Add your own discussion items, then mark up the agenda live during the meeting — a "Meeting mode" toggle colors newly typed text red so notes are visually distinct from the pre-meeting agenda, no matter how the new text is created (continuing to type, pressing Enter for a new bullet, Tab-indenting a sub-bullet — all of it turns red while the mode is on). Bold/italic and a Word-style font color button (click the "A" to apply its current color to a highlight in one click, or the small arrow next to it to pick a different color from a palette or a full color wheel) are also available, along with new headers and Tab/Shift+Tab to indent/outdent bullets (nested bullets carry their indentation through to the Word/PDF export too). Search across every meeting's notes right from the meetings list — type a word or phrase and matching meetings show up instantly with the specific sentence/bullet it appeared in highlighted, Gmail-style, without opening each document. Title and date are editable any time. Every meeting has its own shareable URL (`/meetings/:id`) — open one and copy the address bar link to send it to a client or teammate; hitting Save returns you to the meetings list. Every meeting is saved and browsable from a history list. **Any meeting dated today or later has its "upcoming two weeks" table kept in sync automatically whenever the schedule changes** — past meetings are a frozen historical record and are never touched. Download any meeting as a real Word (.docx) or PDF document, or send it straight to a Dropbox folder.
- **Export** — CSV, or Excel (.xlsx) which mirrors the on-screen formatting (row shading, status/weight chips, frozen columns) and renders the Gantt chart as colored month cells, plus a phase-color legend sheet.
- **Schedule import** — the Schedule tab's **Download template** button is just the CSV export (no separate format to learn); edit it by hand or with another tool, then **Upload schedule** to replace the entire schedule in one shot. Columns are matched by name, not position. A confirmation dialog warns you before anything is replaced.
- **Connectors tab** — BigTime, Dropbox, and file storage are now configured from inside the app (Connectors tab) instead of Railway variables, encrypted in the database. Editing requires a separate connector admin password (`CONNECTOR_ADMIN_PASSWORD`) distinct from the site password, so not everyone who can open the site can change where your data goes — see the setup section below.
- **Manual budget tracking** — if you don't want to connect BigTime, the budget widget can track a manually-entered total against a running expense log instead. Pick one mode or the other when the widget first loads; switch later from a small link next to it.

Your full schedule data is included in `seed.json` and loads automatically the first time the app starts against an empty database.

---

## Connectors: setup and migration

As of this version, BigTime/Dropbox/storage credentials live encrypted in the database and are managed from the app's **Connectors** tab rather than Railway variables. This is the one piece built specifically to port cleanly into a future multi-tenant host, which will need per-project credentials set through a UI, not shared env vars.

1. **Generate an encryption key** and add it as a Railway variable: `CREDENTIAL_ENCRYPTION_KEY`, set to the output of `openssl rand -base64 32`. This is the only connector-related secret left in Railway — everything it protects lives in Postgres.
2. **Pick a connector admin password** and add it as `CONNECTOR_ADMIN_PASSWORD` — deliberately separate from `APP_PASSWORD`, so editing connectors needs a second password even though everyone who knows the site password can already view the dashboard. Until this variable is set, connector edits are refused outright (not silently open).
3. **Deploy the pending variables**, then run the one-time migration to carry over whatever's already in your Railway variables: `railway run node scripts/migrate-connectors-to-db.js`. It's safe to re-run — it skips any connector that already has a stored config, so it will never overwrite a change made through the Connectors tab afterward.
4. From then on, use the **Connectors** tab to view status and make changes. The old Railway variables (`BIGTIME_API_KEY`, `DROPBOX_APP_SECRET`, `S3_ACCESS_KEY_ID`, etc.) still work as a fallback for any field not yet set in the database, so this migrates gradually rather than as a risky flag-day cutover — you can safely leave the old variables in place indefinitely.

## Deploy to Railway (about 10 minutes)

### Option A — deploy from GitHub (recommended)

1. **Put this folder in a GitHub repo.**
   ```bash
   cd ezdata-schedule
   git init
   git add .
   git commit -m "EZData schedule web app"
   ```
   Create a repo on github.com (private is fine), then:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/ezdata-schedule.git
   git push -u origin main
   ```

2. **Create the Railway project.** At [railway.app](https://railway.app) → **New Project** → **Deploy from GitHub repo** → pick `ezdata-schedule`. Railway detects Node.js and runs `npm start` automatically.

3. **Add a Postgres database.** In the project canvas: **+ Create** → **Database** → **PostgreSQL**. Then open your app service → **Variables** → **Add Variable Reference** → select `DATABASE_URL` from the Postgres service. (If Railway offers to link it automatically, accept.)

4. **Redeploy** the app service (Deployments → ⋮ → Redeploy). On first boot it creates the `tasks` and `meetings` tables and seeds tasks from `seed.json` — you'll see `Seeded 55 tasks` in the deploy logs.

5. **Get your URL.** App service → **Settings** → **Networking** → **Generate Domain**. That's the link you share with the team.

6. **(Recommended) Add a password.** The URL is public by default. In the app service → **Variables** → add `APP_PASSWORD` = anything you like. The site will then prompt for it (leave the username blank). Share the password with Jenna, Katherine, etc.

7. **(Optional) Enable "Send to Dropbox".** Requires a Dropbox app with **Full Dropbox** access (not "App folder" — that scope can only reach its own sandboxed folder, not an existing shared one) if you want exports to land in a folder you already use:
   - Create an app at [dropbox.com/developers/apps](https://www.dropbox.com/developers/apps), scoped access → Full Dropbox, enable the `files.content.write` permission.
   - Authorize it and exchange the code for a refresh token (see Dropbox's OAuth2 docs — the short version: hit `/oauth2/authorize?client_id=...&token_access_type=offline&response_type=code`, then POST the returned code to `/oauth2/token` to get a `refresh_token`).
   - Add Railway variables: `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`, `DROPBOX_REFRESH_TOKEN`, and `DROPBOX_FOLDER` (the exact path of your destination folder, e.g. `/Team Meetings` — found from the folder's breadcrumb path in Dropbox, not its share link).
   - Any time you add/change Railway variables, you must **Deploy** the pending changes (or Redeploy) — the running server won't see them until it restarts.
   - Check `/api/dropbox/status` on your deployed app any time to see whether it's connected and which variables (if any) are missing.
   - **To also enable the dashboard's "+ Add document" Dropbox Chooser**, open the same app at [dropbox.com/developers/apps](https://www.dropbox.com/developers/apps) → **Permissions/Chooser** (or "Branded Apps" section) and turn on **Chooser/Saver/Embedder**, then add your deployed app's domain (e.g. `your-app.up.railway.app`) to its allowed domains list. The Chooser only ever uses the public `DROPBOX_APP_KEY` you already added above (never the secret or refresh token) — no extra variable needed. Without this step, the dashboard shows "Connect Dropbox" and the Add document button is disabled.

8. **(Optional) Enable AI fill on the Add Task tab.** Get an API key from [console.anthropic.com](https://console.anthropic.com), add it as a Railway variable named `ANTHROPIC_API_KEY`, then Deploy the pending change. The "Fill with AI" panel appears automatically once it's detected (check `/api/ai/status`). Voice input uses the browser's built-in speech recognition (Chrome/Edge) with a typed-text fallback everywhere else — either way, the AI only fills the form; you still review and submit it yourself.

9. **(Optional) Enable API access for other apps you've built.** See [External API access](#external-api-access) below — add an `API_KEY` Railway variable, then Deploy the pending change.

10. **(Optional) Enable the project budget gauge.** Requires a BigTime firm-level API key:
    - In BigTime, generate a firm-level API key (Firm Settings → API Access, or wherever your BigTime admin set up `BIGTIME_API_KEY` from). Find your Firm ID alongside it, or log in at [iq.bigtime.net/BigtimeData/api/v2/Help/Session](https://iq.bigtime.net/BigtimeData/api/v2/Help/Session) (click **LOGIN**) — the session response includes a `firm` field.
    - Add Railway variables: `BIGTIME_API_KEY` and `BIGTIME_FIRM_ID`.
    - Optionally set `BIGTIME_PROJECT_NAME` if the project's name in BigTime ever changes — it defaults to `NEORide EZData (ATTAIN Grant Project)`.
    - Deploy the pending changes. Check `/api/bigtime/status` any time to see whether it's connected.
    - Budget total and invoiced-to-date are both summed from BigTime's per-task budget data (`EstTotal` and `InvoicedToDate` across every task under the project) — verified against real figures ($798,000 budget / $11,175 invoiced) before shipping.

11. **(Optional) Enable file storage** (meeting recordings, Word documents, and any other file). Stored in an S3-compatible bucket — [Cloudflare R2](https://dash.cloudflare.com) is recommended (10GB free, then ~$0.015/GB-month, and **zero egress fees** even as files get opened by people outside your org — real AWS S3 charges for every GB downloaded):
    - In the Cloudflare dashboard, create an R2 bucket (**R2 Object Storage** → **Create bucket**). Keep it **private** — the app always hands out short-lived signed links, never a public bucket URL.
    - Create an API token scoped to that bucket (**Manage R2 API Tokens** → **Create API Token**, Object Read & Write, limited to the bucket). Note the **Access Key ID**, **Secret Access Key**, and your account's **S3 API endpoint** (`https://<account-id>.r2.cloudflarestorage.com`).
    - Add Railway variables: `S3_ENDPOINT` (that endpoint URL), `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET` (the bucket name). `S3_REGION` defaults to `auto`, which is what R2 expects.
    - Deploy the pending changes. Check `/api/storage/status` any time to see whether it's connected; the Files tab's upload form only appears once it is.
    - Files upload directly from the browser to the bucket (a presigned URL) — large video files never pass through the Railway server. Each file gets a permanent link at `/r/<token>` that's safe to share; visiting it always redirects to a freshly signed, short-lived bucket URL, so the link itself never expires even though the redirect target does. Like the rest of the app, that link still sits behind `APP_PASSWORD` if you've set one.
    - Attaching a file to a set of meeting notes is optional — many files won't have notes logged in this app at all.

### Option B — Railway CLI (no GitHub)

```bash
npm install -g @railway/cli
railway login
cd ezdata-schedule
railway init          # create a new project
railway add           # choose PostgreSQL
railway up            # deploy this folder
railway domain        # generate the public URL
```

Then link `DATABASE_URL` to the app service in the dashboard as in step 3 above if it isn't linked automatically.

---

## Run locally (no database needed)

```bash
npm install
npm start
# open http://localhost:3000
```

With no `DATABASE_URL` set, the app uses a local SQLite file (`data.db`) — handy for trying things before they touch the team's data.

## How it maps to the workbook

| Workbook | Web app |
|---|---|
| Dashboard sheet formulas | `GET /api/dashboard` |
| Schedule sheet + hidden helper columns (BG/BH/BI) + Gantt formulas | `GET /api/schedule` (rollups computed server-side, weighted by task weight) + Gantt rendered in the browser |
| Task Entry sheet + `SubmitTask` macro | Add task form → `POST /api/tasks` |
| Hidden Lists sheet | `GET /api/lists` (derived live from the data, so new leads appear automatically) |
| Editing cells directly | Edit button on any leaf row → `PATCH /api/tasks/:id` |
| — | `DELETE /api/tasks/:id`, `GET /api/export.csv`, `GET /api/export.xlsx` |
| — | Schedule import → `POST /api/schedule/import` |
| Dragging a row on the Schedule tab | `POST /api/tasks/:id/move` (renumbers WBS/sort/phase for the moved subtree and any shifted siblings) |
| The "+" between rows on the Schedule tab | `POST /api/tasks/insert` (creates the task, then runs it through the same renumbering engine as a move) |
| — | Meeting agendas/minutes → `GET/POST /api/meetings`, `GET/PATCH/DELETE /api/meetings/:id`, `.../export.docx`, `.../export.pdf`, `.../dropbox` |
| — | Search all meeting notes → `GET /api/meetings/search?q=...` |
| — | Key documents tiles → `GET/POST /api/documents`, `DELETE /api/documents/:id` |
| — | Project budget gauge → `GET /api/bigtime/status`, `GET /api/bigtime/budget` |
| — | Files (recordings, documents, etc.) → `GET /api/storage/status`, `GET/POST /api/recordings`, `PATCH/DELETE /api/recordings/:id`, `POST /api/recordings/upload-url`, `GET /r/:token` |
| — | Connectors → `GET /api/connectors`, `POST /api/connectors/unlock`, `PUT /api/connectors/:type` |
| — | Manual budget → `GET/PUT /api/budget/settings`, `GET /api/budget`, `GET/POST /api/expenses`, `PATCH/DELETE /api/expenses/:id` |

## External API access

Every feature in this app is already backed by a plain REST/JSON API under `/api/*` — the web UI is just one consumer of it. Any other application you've built (any language, any host) can call it directly over HTTP.

### Authentication

- **No `API_KEY` set** — `/api/*` is open (or gated by `APP_PASSWORD` Basic Auth, same as the web UI, if that's set).
- **`API_KEY` set** — send it as either header on any `/api/*` request:
  ```
  X-API-Key: your-key-here
  ```
  or
  ```
  Authorization: Bearer your-key-here
  ```
  This works whether or not `APP_PASSWORD` is also set — the key is always accepted as an alternative to the browser's Basic Auth prompt. If `APP_PASSWORD` is set and `API_KEY` is not, the API falls back to requiring Basic Auth (`curl -u ":yourpassword" ...`) same as a browser would.

Generate a strong key yourself, e.g. `openssl rand -hex 32`, and add it as an `API_KEY` Railway variable (remember to Deploy the pending change afterward — the running server won't see it until it restarts).

### CORS

`/api/*` responses include permissive CORS headers by default (`Access-Control-Allow-Origin: *`), so a browser-based app on a different domain can call this API directly with `fetch()`. This is safe to leave open because the API key travels in a custom header, not a cookie — an open origin doesn't hand out any ambient credential the way it would with cookie-based auth. To restrict it to specific origins instead, set `CORS_ORIGIN` to a comma-separated allowlist (e.g. `https://app1.example.com,https://app2.example.com`).

### Example

```bash
curl https://your-app.up.railway.app/api/schedule \
  -H "X-API-Key: your-key-here"

curl https://your-app.up.railway.app/api/tasks \
  -H "X-API-Key: your-key-here" \
  -H "Content-Type: application/json" \
  -d '{"topLevelWbs": "1", "title": "New task from another app", "startDate": "2026-08-01", "deadline": "2026-08-10"}'
```

See the endpoint table above for the full surface — every route the web UI itself uses (schedule, tasks, meetings, exports) is available the same way.

## Notes / known data quirks carried over from the workbook

- **Three rows were invisible to the old dashboard.** Rows for *Agency Interviews (2.1.4)*, *Draft SEMP*, and *Final SEMP* were inserted into the sheet without the hidden helper formulas, so Excel excluded them from every completion metric. The web app includes them, which is why overall completion reads differently here than in the old Excel file — the web number is the correct one.
- **Duplicate WBS "2.1.3".** *Draft SEMP* and *Final SEMP* both carry WBS 2.1.3 (also used by *Synthesize discovery findings*), even though they sit under 2.2 Systems Engineering Management Plan. The data was preserved exactly as-is; you can renumber them with the Edit button (e.g. retitle them or fold them under 2.2 by deleting and re-adding with "Existing subtask: 2.2").

## Backups

Railway Postgres supports backups from the database service's **Backups** tab. You can also hit **Export ▾ → CSV** or **→ Excel** in the app any time — Excel captures the full computed schedule with formatting; CSV is the lightest-weight option.
