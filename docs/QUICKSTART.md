# ⚡ Quick Start Guide

Get your Moonlit Studios LinkedIn automation running in 15 minutes.

---

## 🎯 Prerequisites Checklist

- [ ] OpenAI API key
- [ ] LinkedIn Developer app created
- [ ] Google Cloud project with Sheets API
- [ ] Gmail account (for SMTP)
- [ ] n8n installed (Docker or local)

---

## 🚀 5-Minute Setup

### 1. Clone & Configure (2 min)

```bash
# Copy environment file
cp .env.example .env

# Edit .env with your keys
nano .env  # or use your favorite editor
```

**Minimum required:**
- `OPENAI_API_KEY`
- `APPROVAL_TO_EMAIL`
- `N8N_PUBLIC_URL` (use ngrok for testing)

### 2. Start n8n (1 min)

```bash
docker run -it --rm \
  -p 5678:5678 \
  --env-file .env \
  n8nio/n8n
```

Open: http://localhost:5678

### 3. Import Workflow (1 min)

1. Click **Workflows** → **Import from File**
2. Select: `workflow/moonlit_n8n_workflow.json`
3. Workflow imported! ✅

### 4. Add Credentials (5 min)

For each node that needs credentials:

1. Click the node
2. Click **"Credential to connect with"**
3. Create new credential
4. Fill in values from `.env`

**Nodes needing credentials:**
- ✅ Generate 3 LinkedIn Posts → OpenAI
- ✅ Send Approval Email → SMTP
- ✅ Post to LinkedIn → LinkedIn OAuth2
- ✅ Log to Google Sheets → Google Sheets OAuth2

### 5. Test Run (1 min)

1. Click **Execute Workflow** (top right)
2. Watch it run
3. Check your email for approval request
4. Click **Approve** to test full flow

---

## 🔧 Common Issues

**"Webhook not found"**
→ Make sure webhook node is executed at least once

**"LinkedIn auth failed"**
→ Re-authorize OAuth2 connection

**"Email not sending"**
→ Use Gmail App Password, not regular password

**"Google Sheets error"**
→ Share sheet with service account email

---

## 📚 Next Steps

- Read full setup guide: `docs/setup.md`
- Customize OpenAI prompts in workflow
- Adjust schedule in Cron node
- Set up production hosting

---

**Ready to automate? Let's go! 🌙**

