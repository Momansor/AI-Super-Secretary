# AI Super Secretary 🤖

An AI-powered multi-agent personal assistant built with **n8n** and **OpenRouter**.

AI Super Secretary is designed to handle everyday tasks through a central Orchestrator Agent that understands user requests and delegates them to specialized AI agents.

## ✨ Key Features

- **Orchestrator Agent:** Understands user requests and routes tasks to the appropriate agent.
- **Gmail Agent:** Supports email operations such as sending, retrieving, marking as read, and deleting messages.
- **Google Calendar Agent:** Supports creating, retrieving, updating, and deleting calendar events.
- **Social Media Agent:** Handles connected social media operations.
- **Web Search Agent:** Provides access to web research tools.
- **WhatsApp Interface:** Receives user messages and sends responses through WhatsApp.
- **AI Memory:** Maintains conversational context using session-based memory.

## 🏗️ Architecture

The system follows a multi-agent architecture:

1. User sends a message through WhatsApp.
2. The Orchestrator Agent analyzes the request.
3. The request is delegated to the relevant specialized agent.
4. The selected agent executes the appropriate connected tools.
5. The result is returned to the user through WhatsApp.

## 🛠️ Tech Stack

- n8n
- OpenRouter
- AI Agents
- LangChain nodes
- WhatsApp Business Cloud API
- Gmail API
- Google Calendar API
- JavaScript expressions
- API Integrations

## ⚙️ Setup

1. Install or access an n8n instance.
2. Download the workflow JSON from this repository.
3. Import the workflow into n8n.
4. Configure your own API credentials and connected accounts.
5. Review the WhatsApp Trigger and messaging settings.
6. Activate and test the workflow.

**Note:** Required credentials and account permissions must be configured by each user. Never share API keys or personal credentials.

## 👨‍💻 Author

**Mohamed Mosleh Mohamed Mansor**

AI Automation Engineer | n8n Developer

- GitHub: https://github.com/Momansor

---

*This project is part of my practical work in AI automation, multi-agent systems, and workflow engineering.*
