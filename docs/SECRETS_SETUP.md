# Secrets & Credentials Setup (Deep Step-by-Step)

> Goal: Securely configure all tokens/IDs for MyRAG across **Bitwarden**, **n8n**, **Cursor devcontainer**, and **GitHub Secrets** without committing secrets.

---

## 0) Golden Rules
- **Never commit `.env`**. Use `.env.example` as a template.
- **Store real values in Bitwarden** (primary), paste into `.env` only on your machine/server.
- **n8n** should use its built-in Credentials manager (OAuth flows) where possible.
- **GitHub Secrets** only needed for CI actions that require them (optional).

---

## 1) Notion
1. Go to https://www.notion.so/my-integrations → **Create new integration**.
2. Copy **Internal Integration Token** → save in Bitwarden → place into `.env` as `NOTION_TOKEN`.
3. In Notion, open each database (Tasks, Projects, Domains, Knowledge, Events, Suggestions, Contacts):
   - Click **Share** → invite your integration.
   - Copy the **Database ID** from the URL (the 32-char GUID) → put into matching `NOTION_DB_*_ID` fields.
4. In **n8n**, create a **Notion** credential using `NOTION_TOKEN` (paste directly there).

---

## 2) Google (Drive, Calendar, Gmail)
### Option A — OAuth2 (Recommended for Gmail access)
1. Go to https://console.cloud.google.com/ → create/select a project.
2. **APIs & Services → OAuth consent screen**: set to *External* (or Internal for Workspace), add scopes later during auth.
3. **Credentials → Create Credentials → OAuth client ID**:
   - App type: *Web application*.
   - Authorized redirect URI: `http://localhost:5678/rest/oauth2-credential/callback` (n8n default).
4. Copy **Client ID** and **Client Secret** → store in Bitwarden → optional copy into `.env`.
5. In **n8n → Credentials**, create **Google** credentials (Drive/Calendar/Gmail) with OAuth2 and complete the browser auth.
6. Enable APIs: **Drive API**, **Calendar API**, **Gmail API** for your project.

### Option B — Service Account (good for Drive/Calendar server tasks; *not* Gmail)
1. **Credentials → Create Credentials → Service account**.
2. Create key (JSON). Base64-encode the JSON and store as `GOOGLE_SERVICE_ACCOUNT_KEY_JSON_BASE64` in `.env` (optional).
3. Share the target **Drive folders** and **Calendar** with the service account email.
4. In n8n, create **Google Service Account** credential and use for Drive/Calendar nodes.

### IDs you’ll need
- `GOOGLE_DRIVE_ID` (optional if using My Drive)
- `GOOGLE_DRIVE_VOICEINBOX_FOLDER_ID` (Flow audio inbox)
- `GOOGLE_DRIVE_MEETINGS_FOLDER_ID` (Meet/Zoom transcripts)
- `GOOGLE_CALENDAR_ID` (your primary calendar or a specific one)

---

## 3) Readwise
1. Log in → https://readwise.io/access_token and copy your **API token**.
2. Save in Bitwarden and `.env` as `READWISE_TOKEN`.
3. In n8n, create an **HTTP Request** credential or use Header `Authorization: Token <READWISE_TOKEN>` on the node.

---

## 4) LLM Providers (OpenAI, Anthropic)
1. Get **OPENAI_API_KEY** from https://platform.openai.com/.
2. (Optional) Get **ANTHROPIC_API_KEY** from https://console.anthropic.com/.
3. Store keys in Bitwarden and `.env`.
4. In n8n, create **OpenAI** / **Anthropic** credentials using these keys.

---

## 5) GitHub (PAT + Actions)
1. Create a **Personal Access Token** (classic) with `repo` scope: https://github.com/settings/tokens.
2. Save as `GITHUB_TOKEN` in Bitwarden and `.env`.
3. For the GitHub node in n8n, create a **GitHub API** credential with this PAT.
4. If you want GitHub Actions to push to a *private* repo from CI, no extra secrets are needed (it uses the Actions token).
   - If pushing to another repo, add a **Repository secret** named `PAT` and update your workflow to use it.

---

## 6) Bitwarden Hygiene
- Create a Bitwarden **Collection: MyRAG** and store all secrets there.
- Add a secure note describing where each secret is used.
- Set a **quarterly reminder** to rotate keys (OpenAI, GitHub PAT).

---

## 7) n8n Credentials Best Practices
- Prefer **n8n Credentials** UI for OAuth (Google) and tokens (Notion, OpenAI).
- Only fall back to env vars for local scripts or default values.
- Use **node expressions** to pull constants (e.g., `{{$env.NOTION_DB_TASKS_ID}}`) if you want env-driven IDs.

---

## 8) Cursor & Devcontainer
- Copy `.env.example` to `.env` at repo root and fill values locally.
- Devcontainer mounts `.env` into `/workspace/.env` for local scripts and tooling.
- n8n (if run inside the container) can read env via `process.env` where needed.

---

## 9) GitHub Secrets (Optional)
If any CI job needs secrets:
1. Go to **Repo → Settings → Secrets and variables → Actions → New repository secret**.
2. Add only what the job needs (e.g., `OPENAI_API_KEY` for a doc generator script).
3. Reference in workflow yaml as `${{ secrets.OPENAI_API_KEY }}`.

---

## 10) Test Checklist
- [ ] Notion integration token works; DB IDs shared and accessible.
- [ ] Google OAuth credential completes; Drive/Calendar nodes list files/calendars.
- [ ] Gmail trigger/queries return messages.
- [ ] Readwise API returns highlights.
- [ ] OpenAI node returns JSON results.
- [ ] GitHub node can create/update files in your repo.
- [ ] Whisper runs inside devcontainer (`whisper --help`).

---
