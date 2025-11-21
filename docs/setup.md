# 🛠 Moonlit Studios LinkedIn Automation - Setup Guide

This guide walks you through setting up the complete LinkedIn auto-marketing system from scratch.

---

## 📋 Prerequisites

Before you begin, ensure you have:

- ✅ Docker installed (or n8n running locally)
- ✅ OpenAI API key
- ✅ LinkedIn Developer Account
- ✅ Google Cloud Project with Sheets API enabled
- ✅ Email account with SMTP access
- ✅ Domain/URL for webhook callbacks (or use ngrok for testing)

---

## 🔧 Step 1: Environment Configuration

### 1.1 Create `.env` file

Copy the `.env.example` file and fill in your actual values:

```bash
cp .env.example .env
```

### 1.2 Required Environment Variables

**OpenAI:**
- Get your API key from: https://platform.openai.com/api-keys
- Add to: `OPENAI_API_KEY=sk-...`

**LinkedIn:**
1. Go to https://www.linkedin.com/developers/apps
2. Create a new app
3. Add redirect URI: `https://yourdomain.com/linkedin/callback`
4. Get Client ID and Secret
5. Request `w_member_social` permission (for posting)

**Google Sheets:**
1. Go to https://console.cloud.google.com/
2. Create a new project or select existing
3. Enable Google Sheets API
4. Create a Service Account
5. Download JSON credentials
6. Share your Google Sheet with the service account email
7. Get Sheet ID from the URL: `https://docs.google.com/spreadsheets/d/{SHEET_ID}/edit`

**Email/SMTP:**
- For Gmail: Use App Password (not regular password)
- Enable 2FA, then generate App Password at: https://myaccount.google.com/apppasswords

**n8n Public URL:**
- For production: Your domain where n8n is hosted
- For testing: Use ngrok: `ngrok http 5678`

---

## 🐳 Step 2: Run n8n

### Option A: Docker (Recommended)

```bash
docker run -it --rm \
  -p 5678:5678 \
  --env-file .env \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

### Option B: Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    env_file:
      - .env
    volumes:
      - ~/.n8n:/home/node/.n8n
```

Then run:
```bash
docker-compose up -d
```

### Option C: Local Installation

```bash
npm install n8n -g
n8n start
```

---

## 📥 Step 3: Import Workflow

1. Open n8n in your browser: http://localhost:5678
2. Click **"Workflows"** in the left sidebar
3. Click **"Import from File"** button
4. Select: `workflow/moonlit_n8n_workflow.json`
5. The workflow will appear in your list

---

## 🔐 Step 4: Configure Credentials in n8n

### 4.1 OpenAI Credentials

1. In the workflow, click on **"Generate 3 LinkedIn Posts"** node
2. Click **"Credential to connect with"** → **"Create New Credential"**
3. Select **"OpenAI"**
4. Enter your API Key: `{{ $env.OPENAI_API_KEY }}`
5. Save

### 4.2 LinkedIn OAuth2 Credentials

1. Click on **"Post to LinkedIn"** node
2. Create new **"LinkedIn OAuth2 API"** credential
3. Fill in:
   - **Client ID**: `{{ $env.LINKEDIN_CLIENT_ID }}`
   - **Client Secret**: `{{ $env.LINKEDIN_CLIENT_SECRET }}`
   - **Redirect URI**: `{{ $env.LINKEDIN_REDIRECT_URI }}`
4. Click **"Connect my account"** and authorize
5. Save

### 4.3 Google Sheets Credentials

1. Click on **"Log to Google Sheets"** nodes
2. Create new **"Google Sheets OAuth2 API"** credential
3. Upload your service account JSON file
4. Or use OAuth2 flow and authorize
5. Save

### 4.4 SMTP Credentials

1. Click on **"Send Approval Email"** node
2. Create new **"SMTP"** credential
3. Fill in:
   - **Host**: `{{ $env.SMTP_HOST }}`
   - **Port**: `{{ $env.SMTP_PORT }}`
   - **User**: `{{ $env.SMTP_USER }}`
   - **Password**: `{{ $env.SMTP_PASS }}`
4. Enable TLS/SSL if required
5. Save

---

## 🔗 Step 5: Configure Webhook URLs

### 5.1 Get Webhook URL

1. In the workflow, click on **"Wait for Approval (Webhook)"** node
2. Click **"Execute Node"** to activate it
3. Copy the **"Production URL"** (e.g., `https://your-n8n-url.com/webhook/moonlit-approval`)

### 5.2 Update Email Node

The email node should automatically use the execution ID, but verify:

1. Click **"Send Approval Email"** node
2. Check that the approval/reject URLs include the execution ID parameter
3. The URLs should look like:
   - `https://your-n8n-url.com/webhook/moonlit-approval?status=approved&executionId=xxx`
   - `https://your-n8n-url.com/webhook/moonlit-approval?status=rejected&executionId=xxx`

---

## 📊 Step 6: Setup Google Sheets Logging

### 6.1 Create Google Sheet

1. Create a new Google Sheet
2. Name the first sheet: **"Post Log"**
3. Add headers in Row 1:
   - `timestamp`
   - `status`
   - `post_content`
   - `linkedin_post_id`
   - `generated_posts`

### 6.2 Share with Service Account

1. Click **"Share"** button
2. Add the service account email (from your JSON credentials)
3. Give **"Editor"** permissions
4. Copy the Sheet ID from the URL
5. Add to `.env`: `POST_LOG_SHEET_ID=your_sheet_id_here`

### 6.3 Update Workflow

1. Click on **"Log to Google Sheets (Approved)"** node
2. Select your Google Sheet from the dropdown
3. Select **"Post Log"** sheet
4. Repeat for **"Log to Google Sheets (Rejected)"** node

---

## ⏰ Step 7: Configure Schedule

The workflow is set to run every 2 days at 10 AM (timezone: America/Denver).

To change the schedule:

1. Click **"Every 2 Days at 10AM"** node
2. Modify the Cron expression:
   - Current: `0 10 */2 * *` (every 2 days at 10 AM)
   - Daily at 9 AM: `0 9 * * *`
   - Weekly on Monday: `0 10 * * 1`
3. Adjust timezone if needed

---

## ✅ Step 8: Test the Workflow

### 8.1 Manual Test

1. Click **"Execute Workflow"** button (top right)
2. Watch the execution flow:
   - ✅ All 5 URLs should fetch successfully
   - ✅ Content should be cleaned and combined
   - ✅ OpenAI should generate 3 posts
   - ✅ Posts should be parsed
   - ✅ Email should be sent
   - ⏸️ Workflow should wait at webhook

### 8.2 Test Approval

1. Check your email for the approval request
2. Click **"✅ Approve & Post"** button
3. Workflow should continue:
   - ✅ Post should be prepared
   - ✅ Post should be published to LinkedIn
   - ✅ Entry should be logged to Google Sheets

### 8.3 Test Rejection

1. Run workflow again
2. Click **"❌ Reject"** button
3. Workflow should:
   - ✅ Log rejection to Google Sheets
   - ❌ Not post to LinkedIn

---

## 🐛 Troubleshooting

### Issue: Webhook not receiving requests

**Solution:**
- Ensure `N8N_PUBLIC_URL` is set correctly
- For local testing, use ngrok: `ngrok http 5678`
- Update `N8N_PUBLIC_URL` with ngrok URL

### Issue: LinkedIn posting fails

**Solution:**
- Verify OAuth2 token is valid
- Check that app has `w_member_social` permission
- Ensure LinkedIn account is connected

### Issue: OpenAI rate limits

**Solution:**
- Check your OpenAI usage limits
- Consider upgrading plan
- Add retry logic or delay between requests

### Issue: Google Sheets not updating

**Solution:**
- Verify service account has access to sheet
- Check Sheet ID is correct
- Ensure sheet name matches exactly: "Post Log"

### Issue: Email not sending

**Solution:**
- Verify SMTP credentials
- For Gmail, use App Password (not regular password)
- Check firewall/network restrictions

---

## 🚀 Production Deployment

### Recommended Setup

1. **Host n8n on a server** (DigitalOcean, AWS, etc.)
2. **Use a domain** for webhook URLs
3. **Set up SSL/HTTPS** (Let's Encrypt)
4. **Use environment variables** (never commit `.env`)
5. **Set up monitoring** (n8n has built-in execution logs)
6. **Backup workflow** regularly

### Security Best Practices

- ✅ Use strong passwords for n8n basic auth
- ✅ Enable HTTPS
- ✅ Restrict webhook access (add authentication)
- ✅ Rotate API keys regularly
- ✅ Monitor execution logs
- ✅ Use secrets management (AWS Secrets Manager, etc.)

---

## 📈 Next Steps

Once everything is working:

1. ✅ Monitor first few posts
2. ✅ Adjust OpenAI prompts if needed
3. ✅ Fine-tune post generation
4. ✅ Set up alerts for failures
5. ✅ Consider adding image generation
6. ✅ Expand to other platforms (Instagram, Threads)

---

## 🆘 Support

If you encounter issues:

1. Check n8n execution logs
2. Verify all credentials are correct
3. Test each node individually
4. Review error messages in workflow execution

---

**Built with intention 🌙**

