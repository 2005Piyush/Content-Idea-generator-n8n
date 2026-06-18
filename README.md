# Content Idea Generator — 100% Free APIs v4

An n8n workflow that generates viral content ideas using free APIs and AI-powered content strategies. This workflow runs daily, fetches trending topics from multiple sources, and generates content ideas across different niches.

## 🎯 Features

- **Daily Automated Workflow** - Runs every 24 hours via cron trigger
- **Multi-Source Trend Aggregation**
  - Dev.to trending articles
  - Hacker News top stories
  - Google News RSS feeds
  - Curated weekly seed topics
- **Multiple AI Fallbacks** - Uses Groq's free models with graceful degradation
  - Primary: Llama 3.3 70B (llama-3.3-70b-versatile)
  - Fallback 1: Gemma2 9B
  - Fallback 2: Llama 3.1 8B
  - Emergency: Hardcoded content templates
- **5 Content Niches**: SaaS, AI Tools, Personal Finance, Health Tech, No-Code
- **Notion Integration** - Automatically saves all 10 ideas to a Notion database
- **Email Approval Workflow** - Sends formatted email with top 3 ideas for approval
- **Error Handling** - Comprehensive error triggers with detailed email alerts

## 📋 Requirements

### API Keys Needed
1. **Groq API Key** - Get free from [console.groq.com](https://console.groq.com)
2. **Notion API Key** - Get from [notion.so/integrations](https://www.notion.com/integrations)
3. **SMTP Credentials** - Gmail App Password or your email provider

### Free External APIs (No Keys)
- Dev.to API
- Hacker News Firebase API
- Google News RSS

## 🚀 Setup Instructions

1. Import `workflow.json` into n8n
2. Configure API keys in **Set Config** node
3. Update email addresses
4. Test and activate

## 📊 Workflow Architecture

Daily Trigger → Set Config → Split by Niche → Fetch Trends → Parse & Merge → Validate → Primary AI (with 3 fallbacks) → Score & Rank → Generate Outline → Save to Notion → Top 3 Ideas → Format & Send Email → Log Success

## 🔧 Customization

Add new niches by editing **Split by Niche** node:
```javascript
const niches = ['SaaS', 'AI Tools', 'YourNiche'];
```

## 📈 Output

Each workflow generates 10 content ideas with title, hook, outline, platform, format, trending topic, and composite score. Top 3 ideas are sent via formatted HTML email.

## 📝 Notes

- 100% free APIs - no paid services required
- All 10 ideas saved to Notion automatically
- Error handling ensures workflow completes gracefully
- Suitable for 24/7 execution

---
**Version:** 4.0 | **Status:** Production Ready ✅