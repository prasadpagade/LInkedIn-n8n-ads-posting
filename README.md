# 🌙 Moonlit Studios – LinkedIn Auto-Marketing System (n8n + AI + HITL)

This repository powers an automated, AI-driven LinkedIn marketing workflow for **Moonlit Studios**, built on top of **n8n + OpenAI + LinkedIn + Google Sheets**.

It transforms website content into soulful, holistic, high-conversion LinkedIn posts — with a **Human-In-The-Loop (HITL)** approval step before anything is published.

---

## 🚀 What this system does

Every 2 days, the workflow:

1. Pulls content from:
   - https://www.moonlstudios.com/
   - /about
   - /services
   - /work
   - /contact

2. Cleans & combines website content

3. Sends it to OpenAI to generate **3 LinkedIn post drafts**:
   - Holistic
   - Story-driven
   - Aligned with Moonlit's voice (healing + technology + creativity)

4. Emails drafts to the approver

5. Waits for approval via secure webhook

6. If approved → Posts to LinkedIn

7. Logs all outcomes to Google Sheets

No approval = no post.  
No stress = all magic.

---

## 🧠 Tech Stack

| Layer        | Tool |
|------|------|
| Orchestration | n8n |
| AI/LLM | OpenAI (Chat models) |
| Posting | LinkedIn API |
| Approval | Email + Webhook |
| Logging | Google Sheets |
| Hosting | Docker / Cloud / Local n8n |
| Auth | OAuth2 + API Keys |

---

## 📁 Repo Structure

```
moonlit-linkedin-automation/
│
├── README.md
├── .env.example
├── workflow/
│   └── moonlit_n8n_workflow.json   <-- n8n workflow file
│
├── docs/
│   ├── architecture.md              <-- System architecture diagrams
│   ├── workflow-diagram.md          <-- Workflow visualizations
│   ├── email-design.html            <-- Email approval UI mockup
│   ├── system-overview.md           <-- System overview infographic
│   ├── design-guide.md              <-- Design system & brand guide
│   ├── presentation.md              <-- Creative presentation slides
│   ├── setup.md                     <-- Detailed setup guide
│   └── QUICKSTART.md                <-- Quick start guide
│
└── images/
└── (future AI generated assets)
```

## 📊 Visual Documentation

This repository includes comprehensive visual documentation:

- **Architecture Diagrams** (`docs/architecture.md`) - System architecture with Mermaid diagrams
- **Workflow Visualizations** (`docs/workflow-diagram.md`) - Complete workflow flow charts
- **Email Design Mockup** (`docs/email-design.html`) - Interactive HTML preview of approval email
- **System Overview** (`docs/system-overview.md`) - ASCII art infographic of the entire system
- **Design Guide** (`docs/design-guide.md`) - Brand colors, typography, and design system
- **Presentation** (`docs/presentation.md`) - 15-slide creative presentation deck

View these files in your browser or markdown viewer for the best experience.

---

## ⚙️ Environment Setup

Rename `.env.example` → `.env` and populate with real values.

```bash
cp .env.example .env
```

Then update keys.

---

## 🛠 Setup Steps

### 1. Run n8n

**Docker:**

```bash
docker run -it --rm \
  -p 5678:5678 \
  --env-file .env \
  n8nio/n8n
```

Open in browser:

> [http://localhost:5678](http://localhost:5678)

---

### 2. Import Workflow

1. Go to **Workflows**
2. Click **Import from File**
3. Select:
   `workflow/moonlit_n8n_workflow.json`

---

### 3. Add Credentials in n8n

Create credentials in n8n for:

* ✅ OpenAI
* ✅ LinkedIn OAuth2
* ✅ Google Sheets OAuth2
* ✅ Email / SMTP

---

### 4. Setup Approvals

1. Click: **Wait for Approval (Webhook)**
2. Copy **Production URL**
3. Paste it into:
   * The **Send Approval Email** node
   * Replace both approve / reject links

---

### 5. Set Schedule

Confirm Cron expression inside **Every 2 Days** node is:

```
0 10 */2 * *
```

✅ Runs every 2 days at 10AM

---

## ✅ How to Test

Click: **Execute Workflow**

It should:

1. Scrape site
2. Generate posts
3. Email them to you
4. Wait for approval
5. When approved → publish + log

---

## ✨ Future Upgrades

* Image generation per post
* Instagram + Threads + Email version
* Auto A/B testing for post performance
* Admin dashboard
* Multi brand support

---

## Built with intention 🌙

This is not just marketing automation —
It's storytelling, technology, and healing in one intelligent loop.

