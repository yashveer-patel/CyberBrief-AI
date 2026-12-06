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












## Getting Started

### Prerequisites

To use CyberBrief AI, you will need:

- n8n installed and running.
- Ollama installed and running.
- The Llama 3.2 3B model downloaded (`llama3.2:3b`).
- A Gmail account if you want email delivery.
- The required n8n integrations and nodes.

### Installation

1. Download the CyberBrief AI workflow JSON from this repository.
2. Open your n8n instance.
3. Import the downloaded JSON workflow.
4. Configure your own Ollama connection and credentials.
5. Connect your own Gmail account through n8n's credential manager.
6. Replace the placeholder recipient email with your intended email address.
7. Review the workflow configuration and schedule.

**Important:** The published workflow is inactive by default. Configure and test it before activating scheduled execution.

### Testing

Before activating the automation:

- Run the workflow manually.
- Verify that RSS articles are collected.
- Check the AI-generated analysis for accuracy.
- Confirm that the final briefing is delivered to the correct email.
- Verify that the schedule is configured correctly.

## Security, Privacy, and Responsible Use

Before running this workflow, users should understand the following:

- Never upload personal credentials, passwords, API keys, or OAuth tokens to GitHub.
- Use n8n's credential manager to connect personal accounts.
- Keep your n8n instance and connected services protected.
- Avoid exposing your n8n instance directly to the public internet without appropriate security controls.
- Review which services receive your data. Your privacy depends on your own hosting, model, and email configuration.
- Treat RSS article content as untrusted input. Articles may contain misleading information or instructions intended to manipulate AI systems.
- Do not allow AI-generated content to execute commands or perform security-sensitive actions automatically.

## AI Limitations and Disclaimer

CyberBrief AI is an educational cybersecurity automation prototype, not a professional threat intelligence or incident response platform.

AI-generated reports may contain inaccurate summaries, missing information, or incorrect severity classifications.

Users should:

- Verify important findings against original sources.
- Independently assess vulnerabilities and security incidents.
- Avoid making security decisions based exclusively on AI-generated reports.
- Test and monitor their own workflow before relying on scheduled execution.

This project is provided as-is, without guarantees of accuracy, availability, or security. Users are responsible for their own installation, configuration, credentials, data, and security practices.
