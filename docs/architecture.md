# Architecture

## System Overview

```mermaid
graph TD
    subgraph Input
        TG[Telegram Bot]
        CRON[Scheduled Trigger]
    end

    subgraph Processing
        N8N[n8n Workflow Engine]
        AI_TEXT[AI Text Generation<br/>Claude / OpenAI]
        AI_IMG[AI Image Generation<br/>fal.ai / Replicate]
    end

    subgraph Storage
        DB[(Supabase DB)]
    end

    subgraph Output
        THREADS[Threads API]
        TELEGRAM[Telegram Channel]
        VK[VK API]
        IG[Instagram]
    end

    TG -->|Command / Prompt| N8N
    CRON -->|Scheduled Run| N8N
    N8N --> AI_TEXT
    N8N --> AI_IMG
    N8N --> DB
    AI_TEXT --> N8N
    AI_IMG --> N8N
    DB --> N8N
    N8N --> THREADS
    N8N --> TELEGRAM
    N8N --> VK
    N8N --> IG
```

## Workflow Details

### Neuro Photo Bot

Handles Telegram bot interactions for AI-powered photo generation:

1. User sends a command or prompt via Telegram
2. Webhook triggers the n8n workflow
3. User photos are collected for model training (Replicate LoRA)
4. Trained model generates personalized images
5. Results are delivered back to the user via Telegram

### Auto Posting Pipeline

Manages multi-platform content distribution:

1. Content is prepared (text + media) via Telegram interface
2. AI generates or enhances the post text
3. Media is processed and uploaded
4. Content is published to multiple platforms simultaneously:
   - Telegram channels
   - VK communities
   - Threads
   - Instagram

### Threads Bot

Automated Threads (Meta) content pipeline:

1. AI generates post content based on configured prompts
2. Content is reviewed via Telegram approval flow
3. Approved posts are published to Threads via API
4. Engagement metrics are tracked

## Security Notes

- All API keys and tokens must be configured as n8n credentials
- Webhook URLs should be kept private
- Bot tokens should never be committed to version control
