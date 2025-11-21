# 🔄 Workflow Visualization

## Complete Workflow Flow

```mermaid
flowchart TD
    Start([⏰ Every 2 Days at 10 AM]) --> Fetch1[📥 Fetch Homepage]
    Start --> Fetch2[📥 Fetch /about]
    Start --> Fetch3[📥 Fetch /services]
    Start --> Fetch4[📥 Fetch /work]
    Start --> Fetch5[📥 Fetch /contact]
    
    Fetch1 --> Clean[🧹 Clean & Combine Content]
    Fetch2 --> Clean
    Fetch3 --> Clean
    Fetch4 --> Clean
    Fetch5 --> Clean
    
    Clean --> AI[🤖 Generate 3 LinkedIn Posts<br/>OpenAI GPT-4]
    
    AI --> Parse[📝 Parse Posts<br/>Extract POST_1, POST_2, POST_3]
    
    Parse --> Store[💾 Store Posts<br/>Workflow Static Data]
    Parse --> Email[📧 Send Approval Email]
    
    Store --> Email
    
    Email --> Webhook[🔗 Wait for Approval<br/>Webhook Listener]
    
    Webhook --> Decision{👤 Approval Decision?}
    
    Decision -->|✅ Approved| Prepare[📋 Prepare LinkedIn Post<br/>Select First Post]
    Decision -->|❌ Rejected| LogReject[📊 Log to Sheets<br/>Status: Rejected]
    
    Prepare --> Post[💼 Post to LinkedIn<br/>via LinkedIn API]
    
    Post --> LogSuccess[📊 Log to Sheets<br/>Status: Approved<br/>+ Post ID]
    
    LogReject --> End([🏁 End])
    LogSuccess --> End
    
    style Start fill:#6B46C1,color:#fff
    style AI fill:#10B981,color:#fff
    style Decision fill:#F59E0B,color:#fff
    style Post fill:#3B82F6,color:#fff
    style End fill:#EF4444,color:#fff
```

## Node-by-Node Breakdown

```
┌─────────────────────────────────────────────────────────────────┐
│                    MOONLIT STUDIOS WORKFLOW                      │
└─────────────────────────────────────────────────────────────────┘

[1] ⏰ CRON TRIGGER
    └─> Expression: 0 10 */2 * *
    └─> Timezone: America/Denver
    └─> Frequency: Every 2 days at 10 AM

[2] 📥 PARALLEL URL FETCHING
    ├─> https://www.moonlstudios.com/
    ├─> https://www.moonlstudios.com/about
    ├─> https://www.moonlstudios.com/services
    ├─> https://www.moonlstudios.com/work
    └─> https://www.moonlstudios.com/contact

[3] 🧹 CONTENT CLEANING
    ├─> Remove <script> tags
    ├─> Remove <style> tags
    ├─> Strip HTML tags
    ├─> Normalize whitespace
    └─> Limit to 8000 chars

[4] 🤖 AI GENERATION
    ├─> Model: GPT-4
    ├─> Temperature: 0.8
    ├─> System Prompt: Moonlit voice guide
    ├─> User Prompt: Website content + instructions
    └─> Output: 3 formatted posts

[5] 📝 POST PARSING
    ├─> Extract POST_1
    ├─> Extract POST_2
    └─> Extract POST_3

[6] 💾 DATA STORAGE
    ├─> Store posts in workflow static data
    ├─> Generate execution ID
    └─> Create approval URLs

[7] 📧 EMAIL NOTIFICATION
    ├─> HTML email template
    ├─> Display all 3 posts
    ├─> Approve button (with execution ID)
    └─> Reject button (with execution ID)

[8] 🔗 WEBHOOK WAIT
    ├─> Path: /webhook/moonlit-approval
    ├─> Method: GET
    ├─> Query params: status, executionId
    └─> Timeout: Indefinite (until clicked)

[9] ✅ APPROVAL CHECK
    ├─> If status = "approved" → Continue
    └─> If status = "rejected" → Log & End

[10] 📋 POST PREPARATION
     ├─> Retrieve posts from storage
     ├─> Select first post
     └─> Format for LinkedIn API

[11] 💼 LINKEDIN POSTING
     ├─> OAuth2 authentication
     ├─> Create post via API
     └─> Get post ID

[12] 📊 LOGGING
     ├─> Approved: Log post content + LinkedIn ID
     └─> Rejected: Log rejection + generated posts
```

## Error Handling Flow

```mermaid
flowchart TD
    A[Node Execution] --> B{Success?}
    B -->|Yes| C[Continue to Next Node]
    B -->|No| D{Error Type?}
    
    D -->|Network Error| E[Retry 3x]
    D -->|API Error| F[Log Error]
    D -->|Auth Error| G[Refresh Token]
    
    E --> H{Retry Success?}
    H -->|Yes| C
    H -->|No| F
    
    G --> I{Token Valid?}
    I -->|Yes| C
    I -->|No| F
    
    F --> J[Send Alert Email]
    F --> K[Log to Sheets]
    F --> L[End Workflow]
    
    style A fill:#6B46C1,color:#fff
    style C fill:#10B981,color:#fff
    style F fill:#EF4444,color:#fff
```

