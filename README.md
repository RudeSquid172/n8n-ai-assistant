AI-Powered Personal Assistant – n8n

An AI-powered personal assistant built with n8n, OpenAI, Telegram, Gmail, Google Calendar and Google Sheets. The project demonstrates how AI agents can automate everyday administrative tasks through a conversational interface.

Project Overview

The assistant receives text and voice messages through Telegram and uses an AI agent to understand requests and delegate tasks to specialised agents.

It is designed to reduce repetitive administrative work while keeping important actions organised and traceable.

Architecture

The workflow is organised into the following components:

1. Input and Voice Processing – Receives Telegram messages and transcribes voice messages using OpenAI.
2. Main AI Agent – Understands user requests and coordinates the specialist agents.
3. Contact Management – Retrieves and updates contact information using Google Sheets.
4. Email Management – Retrieves emails, creates drafts, applies labels, and handles email replies and sending.
5. Calendar Management – Creates, retrieves, updates and deletes Google Calendar events.
6. Human Approval – Requires approval through Telegram before emails are sent or replies are submitted.
7. Activity Logging – Records relevant contact, email and calendar activities in Google Sheets.

Features

- Text and voice interaction through Telegram.
- AI-powered task understanding and delegation.
- Contact management with Google Sheets.
- Gmail integration for email organisation and drafting.
- Google Calendar event management.
- Human approval before email sending and replies.
- Activity logging for supported operations.

Technologies

- n8n – Workflow automation
- OpenAI – AI processing and voice transcription
- Telegram – User interaction
- Gmail – Email management
- Google Calendar – Scheduling
- Google Sheets – Contact storage and activity logging

Security and Limitations

The repository contains a sanitised workflow export intended for demonstration and learning.

- Credentials and personal identifiers have been removed from the public export.
- Users must configure their own credentials and service connections.
- Human approval is implemented for email sending and replies, not every workflow action.
- The workflow depends on the availability and correct configuration of external services.
- This is a portfolio project and has not been presented as a production-ready commercial system.

Future Improvements

- Improve error handling and recovery.
- Add more detailed execution monitoring.
- Expand activity reporting.
- Improve testing of individual agent tasks.
- Add more robust validation for AI-generated actions.

Setup

1. Import "AI_Assistant_public_sanitised.json" into your n8n instance.
2. Configure your own OpenAI, Telegram, Gmail, Google Calendar and Google Sheets credentials.
3. Replace any required document, calendar and chat identifiers with your own.
4. Review the workflow connections and permissions.
5. Test each feature with non-critical data before regular use.

Project Purpose

This project was developed to build practical experience in AI agents, workflow automation, API integrations, task delegation and human-in-the-loop processes.

## Workflow Screenshots

### 1. Complete Workflow Overview
![Workflow Overview](01-workflow-overview.png)

### 2. Main AI Agent
![Main AI Agent](02-main-ai-agent.png)

### 3. Email Management and Human Approval
![Email Management and Human Approval](03-email-human-approval.png)