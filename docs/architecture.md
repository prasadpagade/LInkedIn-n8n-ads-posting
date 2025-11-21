# 🏗️ System Architecture

## High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "🌙 Moonlit Studios Website"
        A[Homepage] --> E[Content Aggregator]
        B[About Page] --> E
        C[Services Page] --> E
        D[Work Page] --> E
        F[Contact Page] --> E
    end
    
    subgraph "🤖 n8n Workflow Engine"
        E --> G[Content Cleaner]
        G --> H[OpenAI GPT-4]
        H --> I[Post Parser]
        I --> J[Email Sender]
        J --> K[Webhook Wait]
        K --> L{Approval?}
        L -->|Approved| M[LinkedIn API]
        L -->|Rejected| N[Log Rejection]
        M --> O[Log Success]
    end
    
    subgraph "📧 Approval System"
        J --> P[SMTP Server]
        P --> Q[Approver Email]
        Q -->|Click Link| K
    end
    
    subgraph "📊 Data Storage"
        O --> R[Google Sheets]
        N --> R
    end
    
    subgraph "🔗 External Services"
        H -.->|API Call| S[OpenAI Cloud]
        M -.->|OAuth2| T[LinkedIn API]
        R -.->|OAuth2| U[Google Sheets API]
    end
    
    style A fill:#6B46C1,color:#fff
    style B fill:#6B46C1,color:#fff
    style C fill:#6B46C1,color:#fff
    style D fill:#6B46C1,color:#fff
    style F fill:#6B46C1,color:#fff
    style H fill:#10B981,color:#fff
    style M fill:#3B82F6,color:#fff
    style R fill:#F59E0B,color:#fff
    style K fill:#EF4444,color:#fff
```

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant Cron as ⏰ Cron Trigger
    participant Fetch as 📥 URL Fetcher
    participant Clean as 🧹 Content Cleaner
    participant AI as 🤖 OpenAI
    participant Parse as 📝 Post Parser
    participant Store as 💾 Data Store
    participant Email as 📧 Email Sender
    participant Webhook as 🔗 Webhook
    participant Approver as 👤 Human Approver
    participant LinkedIn as 💼 LinkedIn API
    participant Sheets as 📊 Google Sheets
    
    Cron->>Fetch: Trigger every 2 days
    Fetch->>Fetch: Fetch 5 URLs in parallel
    Fetch->>Clean: Combined HTML content
    Clean->>Clean: Strip HTML, extract text
    Clean->>AI: Send cleaned content
    AI->>AI: Generate 3 posts
    AI->>Parse: Raw response
    Parse->>Parse: Extract POST_1, POST_2, POST_3
    Parse->>Store: Save posts with execution ID
    Parse->>Email: Posts + approval URLs
    Email->>Approver: Send approval email
    Email->>Webhook: Activate webhook listener
    Approver->>Webhook: Click approve/reject
    Webhook->>Store: Retrieve posts by execution ID
    
    alt Approved
        Webhook->>LinkedIn: Post first draft
        LinkedIn->>Sheets: Log success
    else Rejected
        Webhook->>Sheets: Log rejection
    end
```

## Component Interaction

```mermaid
graph LR
    subgraph "Input Layer"
        A[Website Content]
    end
    
    subgraph "Processing Layer"
        B[Content Extraction]
        C[AI Generation]
        D[Post Formatting]
    end
    
    subgraph "Approval Layer"
        E[Email Notification]
        F[Webhook Handler]
        G[Decision Logic]
    end
    
    subgraph "Output Layer"
        H[LinkedIn Post]
        I[Activity Log]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|Approve| H
    G -->|Reject| I
    H --> I
    
    style A fill:#6B46C1,color:#fff
    style C fill:#10B981,color:#fff
    style G fill:#F59E0B,color:#fff
    style H fill:#3B82F6,color:#fff
```

## Security & Authentication Flow

```mermaid
graph TD
    A[n8n Workflow] --> B{Authentication Required?}
    B -->|OpenAI| C[API Key]
    B -->|LinkedIn| D[OAuth2 Flow]
    B -->|Google Sheets| E[Service Account / OAuth2]
    B -->|SMTP| F[Username/Password]
    
    C --> G[Encrypted Storage]
    D --> H[Token Refresh]
    E --> I[Credential Rotation]
    F --> J[App Password]
    
    G --> K[Secure Execution]
    H --> K
    I --> K
    J --> K
    
    style A fill:#6B46C1,color:#fff
    style K fill:#10B981,color:#fff
```

