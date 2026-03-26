# AI Content Automation

AI-powered content generation and publishing pipelines built with n8n.

## Architecture

```mermaid
graph TD
    A[Telegram Command] --> B[n8n Webhook]
    B --> C{Content Type}
    C -->|Photo| D[AI Image Generation]
    C -->|Post| E[AI Text Generation]
    D --> F[Post to Social Media]
    E --> F
    F --> G[Telegram / Threads / Instagram]
```

## Workflows

### Neuro Photo Bot
`workflows/neuro-photo-bot.json`

Telegram bot for AI image generation. Send a prompt and get a generated image.
- Image generation via AI APIs (fal.ai, DALL-E)
- Telegram bot interface with inline commands
- Image post-processing and delivery

### Auto Posting Pipeline
`workflows/auto-posting.json`

Automated content creation and publishing to social media platforms.
- AI text generation with customizable prompts
- Scheduled posting
- Multi-platform distribution

### Threads Bot
`workflows/threads-bot.json`

Automated content creation and posting to Threads (Meta).
- AI-generated posts
- Automated scheduling
- Engagement optimization

## Tech Stack
- n8n (workflow automation)
- Claude API / OpenAI API
- fal.ai (AI image generation)
- Telegram Bot API
- Threads API
- Supabase

## How to Use

1. Import any `.json` file into your n8n instance
2. Configure credentials (API keys, webhook URLs)
3. Set up Telegram bot via @BotFather
4. Activate the workflow

## Author
**Roman Sukhov** — AI Engineer & Automation Specialist
- Telegram: [@sukhov_live](https://t.me/sukhov_live)
- YouTube: [@Sukhov_live](https://youtube.com/@Sukhov_live)
- Web: [24-ai.ru](https://24-ai.ru)
