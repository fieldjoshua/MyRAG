
# 📘 Personal RAG System – Full Build Document

## 1. Stack Summary
- **Truth Layer:** Obsidian vault (Daily, BrainDump, Meetings, Research, Emails, Clippings, Fact-Checked).
- **Hub:** Notion (Tasks, Projects, Domains, Knowledge, Contacts/CRM, Events, Suggestions).
- **Automation:** n8n (Docker self-host, with Whisper + ffmpeg installed).
- **Capture Sources:**
  - **Readwise Reader** (web/PDF/YT → Obsidian).
  - **Flow iOS → Google Drive → Whisper** (voice dumps).
  - **Google Meet/Zoom transcripts** (→ Drive).
  - **Gmail (flagged)** → tasks/digests.
- **Security:** Bitwarden for credentials.
- **Backup:** GitHub private repo + Obsidian Git.

---

## 2. Dependencies
- n8n server (Docker + HTTPS).
- API credentials: Notion integration, Google (Drive + Calendar + Gmail), Readwise token, GitHub PAT, OpenAI/Claude API keys.
- Whisper/whisper.cpp + ffmpeg installed on server.
- Obsidian plugins: Readwise Official, Obsidian Git.
- Meet/Zoom transcription enabled to Drive.

---

## 3. Obsidian Vault Structure
```
/Daily
/BrainDump
/Meetings
/Research
   /LLMs
/Emails
   /Digests
/Clippings
/Fact-Checked
```

---

## 4. Notion Schema
- **Domains** (life buckets).
- **Projects** (linked to Domains).
- **Tasks** (linked to Projects).
- **Knowledge** (curated notes/research, fact-checked).
- **Contacts/CRM**.
- **Events** (optional GCal mirror).
- **Suggestions** (approval inbox).

*(Policy: every Task → Project → Domain.)*

---

## 5. n8n Workflows

### Workflow A: Voice → Whisper → Obsidian → Suggestions
```json
... [JSON from Workflow A here] ...
```

### Workflow B: Meet/Zoom → Obsidian → Notion
```json
... [JSON from Workflow B here] ...
```

### Workflow C: Readwise → Obsidian → Notion
```json
... [JSON from Workflow C here] ...
```

### Workflow D: Gmail → Obsidian → Notion Tasks/Digest
```json
... [JSON from Workflow D here] ...
```

### Workflow E: Suggestions → Tasks/Calendar
```json
... [JSON from Workflow E here] ...
```

---

## 6. Step-by-Step Build Instructions
### Phase 0 — Provision
1. Deploy n8n, secure with HTTPS.
2. Configure Bitwarden for tokens.
3. Set up GitHub repo + Obsidian Git.

### Phase 1 — Obsidian
4. Create vault folders + install plugins.
5. Install Readwise plugin → auto-sync → `/Clippings`.
6. Enable Obsidian Git → auto-push.

### Phase 2 — Notion Hub
7. Build 7 DBs; link Tasks→Projects→Domains.
8. Hub dashboard: Today’s Tasks, Suggestions, Upcoming Events.

### Phase 3 — Clipper
9. Configure Readwise tags (`include_notion`, `task`, `factcheck`, `LLMResearch`).
10. Verify auto-export → Obsidian.

### Phase 4 — Voice Brain-Dump
11. In Flow (iOS), set auto-sync to Google Drive `/VoiceInbox`.
12. n8n Workflow A handles transcription + Suggestions.

### Phase 5 — Meetings
13. Enable Google Meet/Zoom transcripts → Drive.
14. n8n Workflow B summarizes + routes to Obsidian/Notion.

### Phase 6 — Suggestions Engine
15. Add `rules/auto-tags.json`.
16. n8n Workflow C/D classify new content → Suggestions.
17. n8n Workflow E promotes approved Suggestions → Tasks/Calendar.

### Phase 7 — Calendar Logic
18. Daily: scan Tasks with due dates → propose time-blocks in Suggestions.
19. Weekly: roll up Domains → suggest rebalance.

### Phase 8 — Backup
20. Obsidian Git auto-push to GitHub.
21. Nightly GitHub Action archives.
22. Monthly Notion export.

---
