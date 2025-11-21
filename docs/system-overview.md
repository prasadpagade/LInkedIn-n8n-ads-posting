# 📊 System Overview Infographic

## 🌙 Moonlit Studios LinkedIn Automation System

```
╔══════════════════════════════════════════════════════════════════════╗
║                  MOONLIT STUDIOS AUTOMATION SYSTEM                   ║
║              AI-Powered LinkedIn Marketing with HITL                  ║
╚══════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────┐
│                         SYSTEM COMPONENTS                            │
└─────────────────────────────────────────────────────────────────────┘

    🌐 Website              🤖 n8n              🧠 OpenAI
    ┌─────────┐            ┌─────────┐         ┌─────────┐
    │ Home    │            │ Workflow│         │ GPT-4   │
    │ About   │───────────>│ Engine  │────────>│ AI      │
    │ Services│            │         │         │         │
    │ Work    │            └─────────┘         └─────────┘
    │ Contact │                   │
    └─────────┘                   │
                                  │
                                  ▼
    📧 Email              🔗 Webhook         💼 LinkedIn
    ┌─────────┐          ┌─────────┐        ┌─────────┐
    │ SMTP    │<─────────│ Approval│────────>│ API     │
    │ Server  │          │ Handler │        │ Post    │
    └─────────┘          └─────────┘        └─────────┘
                                  │
                                  ▼
                          📊 Google Sheets
                          ┌─────────┐
                          │ Logging │
                          │ Archive │
                          └─────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         WORKFLOW TIMELINE                            │
└─────────────────────────────────────────────────────────────────────┘

Day 0 ────────────────────────────────────────────────────────────────>
       │
       ├─ 10:00 AM ──> ⏰ Cron Trigger
       │
       ├─ 10:00 AM ──> 📥 Fetch Website Content (5 URLs)
       │
       ├─ 10:01 AM ──> 🧹 Clean & Combine HTML
       │
       ├─ 10:02 AM ──> 🤖 Generate 3 Posts (OpenAI)
       │
       ├─ 10:03 AM ──> 📝 Parse & Store Posts
       │
       ├─ 10:04 AM ──> 📧 Send Approval Email
       │
       └─ 10:05 AM ──> ⏸️  Wait for Human Approval
                       │
                       ├─> ✅ Approved ──> 💼 Post to LinkedIn ──> 📊 Log
                       │
                       └─> ❌ Rejected ──> 📊 Log Only

┌─────────────────────────────────────────────────────────────────────┐
│                         KEY FEATURES                                 │
└─────────────────────────────────────────────────────────────────────┘

✅ AUTOMATED CONTENT GENERATION
   └─> AI creates 3 unique posts every 2 days
   └─> Holistic, soulful, brand-aligned voice
   └─> Includes CTAs and hashtags

✅ HUMAN-IN-THE-LOOP APPROVAL
   └─> Email notification with all drafts
   └─> One-click approve/reject
   └─> No posts without approval

✅ COMPREHENSIVE LOGGING
   └─> All actions logged to Google Sheets
   └─> Track approved vs rejected posts
   └─> Store LinkedIn post IDs

✅ SECURE & RELIABLE
   └─> OAuth2 authentication
   └─> Encrypted credentials
   └─> Error handling & retries

┌─────────────────────────────────────────────────────────────────────┐
│                         TECHNOLOGY STACK                             │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Orchestration│  │ AI/LLM       │  │ Integration  │  │ Storage      │
│              │  │              │  │              │  │              │
│   n8n        │  │  OpenAI      │  │  LinkedIn    │  │ Google Sheets│
│  Workflow    │  │  GPT-4       │  │  API         │  │  Logging     │
│  Engine      │  │              │  │              │  │              │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

┌──────────────┐  ┌──────────────┐
│ Communication│  │ Hosting      │
│              │  │              │
│  SMTP        │  │  Docker      │
│  Email       │  │  Cloud/Local │
│  Webhooks    │  │              │
└──────────────┘  └──────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         DATA FLOW                                    │
└─────────────────────────────────────────────────────────────────────┘

INPUT                    PROCESSING                  OUTPUT
─────                    ──────────                  ──────

Website                  Content                     LinkedIn
Content    ───────────>  Extraction  ───────────>   Post
                         │
                         ▼
                         AI                          Google
                         Generation  ───────────>     Sheets
                         │                          Log
                         ▼
                         Human
                         Approval
                         │
                         ├─> Approved ──> Post
                         └─> Rejected ──> Log Only

┌─────────────────────────────────────────────────────────────────────┐
│                         SECURITY LAYERS                              │
└─────────────────────────────────────────────────────────────────────┘

🔐 Authentication Methods:
   ├─> OpenAI: API Key (encrypted)
   ├─> LinkedIn: OAuth2 (token refresh)
   ├─> Google Sheets: Service Account / OAuth2
   └─> SMTP: App Password (not regular password)

🛡️ Security Features:
   ├─> Environment variables for secrets
   ├─> HTTPS for webhooks
   ├─> Basic auth for n8n UI
   └─> Credential rotation support

┌─────────────────────────────────────────────────────────────────────┐
│                         METRICS & MONITORING                         │
└─────────────────────────────────────────────────────────────────────┘

📈 Tracked Metrics:
   ├─> Posts generated per cycle
   ├─> Approval rate
   ├─> Rejection rate
   ├─> LinkedIn post IDs
   └─> Execution timestamps

📊 Google Sheets Columns:
   ├─> timestamp
   ├─> status (approved/rejected)
   ├─> post_content
   ├─> linkedin_post_id
   └─> generated_posts (all 3 drafts)

┌─────────────────────────────────────────────────────────────────────┐
│                         FUTURE ENHANCEMENTS                          │
└─────────────────────────────────────────────────────────────────────┘

🚀 Planned Features:
   ├─> Image generation per post
   ├─> Multi-platform posting (Instagram, Threads)
   ├─> A/B testing for post performance
   ├─> Admin dashboard
   ├─> Multi-brand support
   └─> Advanced analytics

═══════════════════════════════════════════════════════════════════════
                    Built with intention 🌙
═══════════════════════════════════════════════════════════════════════
```

