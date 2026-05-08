# Bug Triage AI Agent 🤖

> An event-driven AI agent that automatically classifies, prioritizes and creates tickets for GitHub issues using n8n + Groq AI

![n8n](https://img.shields.io/badge/n8n-Workflow-orange?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-Llama3-red?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-API-black?style=flat-square&logo=github)
![Jira](https://img.shields.io/badge/Jira-API-blue?style=flat-square&logo=jira)

---

## What it does

A new GitHub issue is created → the agent wakes up automatically → AI classifies the bug → GitHub gets updated → Jira ticket gets created. Zero manual work.

**Fully automated pipeline:**
1. Developer creates a GitHub issue
2. GitHub webhook triggers n8n workflow instantly
3. Groq AI (Llama 3.3 70B) analyzes the issue and classifies:
   - Severity: Critical / High / Medium / Low
   - Priority: P1 / P2 / P3
   - Category: UI / API / Performance / Security / Database
   - Assignee Team: Frontend / Backend / DevOps / QA
4. n8n adds the severity label to the GitHub issue
5. n8n posts an AI triage report as a comment on the GitHub issue
6. n8n creates a Jira ticket with priority already set

---

## Demo

**Input:** Developer creates GitHub issue:
```
Title: Button not working on mobile Safari
Description: The submit button on checkout page is completely 
unresponsive on iOS Safari 16. Works fine on Chrome and Firefox.
```

**AI Output (automatically):**
```
Severity  : high
Priority  : P2
Category  : UI
Team      : Frontend
Summary   : Button not functional on mobile Safari
Reason    : Impact on user experience on a specific browser
```

**Actions taken automatically:**
- ✅ GitHub label `high` added to issue
- ✅ AI triage comment posted on GitHub issue
- ✅ Jira ticket created with priority `High`

---

## Tech Stack

| Tool | Purpose |
|---|---|
| n8n (self-hosted) | Workflow automation — connects all tools |
| GitHub Webhooks | Triggers workflow when issue is created |
| Groq API (Llama 3.3 70B) | AI classification of bugs — free tier |
| GitHub REST API | Adds labels + posts comments |
| Jira REST API v3 | Creates tickets with priority |
| ngrok | Exposes localhost to receive GitHub webhooks |

---

## Workflow Architecture

```
GitHub Issue Created
        ↓
GitHub Webhook (POST)
        ↓
n8n Webhook Node receives payload
        ↓
HTTP Request → Groq API
  Prompt: issue title + description
  Output: JSON with severity, priority, category, team
        ↓
HTTP Request → GitHub API (PATCH)
  Action: Add severity label to issue
        ↓
HTTP Request → GitHub API (POST)
  Action: Post AI triage comment on issue
        ↓
HTTP Request → Jira API (POST)
  Action: Create Bug ticket with priority set
```

---

## n8n Workflow Nodes

| Node | Type | What it does |
|---|---|---|
| Webhook | Trigger | Receives GitHub issue event |
| HTTP Request | POST | Calls Groq API for AI classification |
| HTTP Request1 | PATCH | Adds label to GitHub issue |
| HTTP Request2 | POST | Posts triage comment on GitHub |
| HTTP Request3 | POST | Creates Jira ticket |

---

## How to Import and Run

### Prerequisites
- n8n installed (`npm install -g n8n`)
- ngrok installed
- Free accounts: Groq, GitHub, Jira (Atlassian)

### Step 1: Import workflow

```bash
n8n start
```

Go to `http://localhost:5678` → click `...` menu → **Import from file** → select `workflow.json`

### Step 2: Set up credentials in n8n

You need 3 credentials:
- **Header Auth (Groq):** `Bearer your_groq_api_key`
- **Header Auth (GitHub):** `Bearer ghp_your_github_classic_token`
- **Basic Auth (Jira):** Username = Jira email, Password = Jira API token

Update each HTTP Request node with the correct credential.

### Step 3: Start ngrok

```bash
ngrok http 5678
```

Copy the forwarding URL e.g. `https://abc123.ngrok-free.dev`

### Step 4: Set up GitHub webhook

Go to your repo → Settings → Webhooks → Add webhook:
- Payload URL: `https://abc123.ngrok-free.dev/webhook-test/bug-triage`
- Content type: `application/json`
- Events: Issues only

### Step 5: Activate workflow

In n8n → toggle **Activate** switch ON

### Step 6: Test

Create a new GitHub issue → watch the magic happen automatically!

---

## Get Free API Keys

| Service | Where to get |
|---|---|
| Groq API | console.groq.com → API Keys (free, no card) |
| GitHub Token | github.com/settings/tokens → Tokens (classic) → repo scope |
| Jira Token | id.atlassian.com/manage-profile/security/api-tokens |

---

## Important Notes

- ngrok URL changes every restart — update GitHub webhook URL each session
- Groq free tier: 1500 requests/day — more than enough
- GitHub token must be **classic** type with `repo` scope
- n8n stores workflows in `~/.n8n/` folder automatically

---

## What's Next

- [ ] Add webhook to auto-trigger without ngrok using Railway/Render deployment
- [ ] Dynamic AI content in GitHub comment (not hardcoded)
- [ ] Slack notification when high/critical bug is triaged
- [ ] Auto-assign Jira ticket based on team classification
- [ ] Dashboard showing triage statistics

---

## Connect

**Koushik** — Senior QA Engineer → AI Quality Engineer

- GitHub: [@Koushik2910](https://github.com/Koushik2910)
- Project 1: [AI Test Case Generator](https://github.com/Koushik2910/ai-test-generator)
- Project 2: [QA MCP Server](https://github.com/Koushik2910/qa-mcp-server)

---

*Built with n8n + Groq + GitHub API + Jira API · Import workflow.json to get started*
