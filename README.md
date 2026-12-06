# CyberBrief-AI
Made an AI-powered cybersecurity intelligence automation using n8n, Ollama software, and RSS feeds.

An automated cybersecurity intelligence system that collects security news, analyzes articles using a locally hosted AI model, and generates daily cybersecurity briefings.

## Project Overview

CyberBrief AI was developed to automate the collection and analysis of cybersecurity news. It uses an n8n workflow to retrieve articles from RSS feeds, process them using a locally hosted large language model, and deliver a consolidated intelligence briefing through Gmail.

The goal is to demonstrate how AI and workflow automation can support cybersecurity awareness and threat intelligence monitoring.

## Technologies Used

- **n8n:** Workflow automation and orchestration
- **Ollama:** Local AI model hosting
- **Llama 3.2 (3B):** AI-powered article analysis and summarization
- **RSS Feeds:** Cybersecurity news collection
- **Gmail API:** Automated briefing delivery
- **Docker Desktop:** Local environment for running services

## How It Works

1. **News Collection:** RSS feeds provide cybersecurity news articles.
2. **Article Processing:** n8n collects and limits the incoming articles.
3. **AI Analysis:** Each article is analyzed using a locally hosted Llama model.
4. **Aggregation:** Individual article analyses are combined.
5. **Briefing Generation:** The AI generates a structured cybersecurity intelligence report.
6. **Email Delivery:** Gmail automatically delivers the finished briefing.

## Workflow Architecture

```text
RSS Feeds
    |
    v
Schedule Trigger
    |
    v
RSS News Collection
    |
    v
Article Limit
    |
    v
Individual AI Analysis
    |
    v
Merge and Aggregate
    |
    v
Final AI Briefing
    |
    v
Gmail Delivery
```

## Current Features

- Automated cybersecurity news collection
- AI-powered article analysis
- Local language model processing
- Consolidated intelligence reporting
- Automated email delivery
- Scheduled workflow execution

## Current Limitations

- The briefing may not include every collected article.
- AI-generated severity classifications require human verification.
- Source availability and accuracy depend on the original RSS records.
- The system does not independently verify incidents against external threat intelligence databases.

## Future Improvements

- Improve coverage of all collected articles.
- Add duplicate article detection.
- Improve threat severity classification.
- Add CVE and vulnerability intelligence.
- Develop a cybersecurity threat monitoring dashboard.
- Implement automated error notifications.

## Project Status

**Version:** 1.0 — Initial Automated Release

**Status:** Operational prototype

This project is a personal cybersecurity and automation learning project. AI-generated intelligence should be independently verified before being used for security decisions.
