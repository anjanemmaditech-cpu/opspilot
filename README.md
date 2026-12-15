# OpsPilot

AI request triage and integration hub that turns incoming customer requests into structured data, CRM tickets and approved replies.

## Problem
 Support teams read every email and chat message by hand, copy the details into their CRM, and write each reply from scratch. This is slow, error-prone, and urgent requests can sit unanswered for hours.

## What OpsPilot does
1. Receives a request from email, a web form or Slack
2. Uses an LLM to extract category, urgency, sentiment and key details as JSON
3. Drafts a reply using the company knowledge base, with sources
4. Creates a HubSpot ticket and asks a human to approve the reply in Slack
5. Logs every step, retries failures and alerts on errors

## Tech stack
Python, FastAPI, n8n, PostgreSQL + pgvector, LLM API, HubSpot, Slack, Gmail, Docker, GitHub Actions

## Project structure
- `api/`: FastAPI service and tests
- `workflows/`: n8n workflow exports
- `kb/`: knowledge base documents
- `evals/`: AI accuracy test sets
- `infra/`: Docker and deployment files
- `docs/`: design documents

## Status Day 1 of 42: repository set up. Next: Docker Compose with Postgres and n8n (Day 2).
