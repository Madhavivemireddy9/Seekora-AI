# Seekora AI

An AI-powered conversational assistant built with n8n, Google Gemini, and Tavily, combining conversational memory and real-time web search to deliver context-aware responses.

## Project Overview

Seekora AI demonstrates the integration of large language models, external APIs, and workflow automation to build a functional AI agent.

The application runs in a self-hosted n8n environment using Docker, with Caddy and Cloudflare Tunnel supporting remote access.

## Key Features

- AI-powered conversational assistance
- Real-time web search using Tavily
- Context-aware conversations
- Intelligent search query generation
- Automated tool selection
- Date-aware information retrieval
- HTTP Basic Authentication
- Self-hosted deployment

## Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | AI agent and workflow orchestration |
| Google Gemini | Large language model |
| Tavily API | Real-time web search |
| Simple Memory | Conversational context |
| Docker | Containerized deployment |
| Caddy | Reverse proxy |
| Cloudflare Tunnel | Remote access |
| Git and GitHub | Version control |

## System Architecture

![Seekora AI Workflow Architecture](./screenshots/workflow-architecture.png)

## How It Works

1. The user submits a question through the chat interface.
2. The n8n AI Agent processes the request.
3. Google Gemini interprets the user query.
4. Tavily retrieves external information when required.
5. Simple Memory maintains conversational context.
6. The AI Agent generates and returns a response.

## Repository Structure

```
Seekora-AI/
├── workflows/
│   └── seekora-workflow.json
├── screenshots/
│   └── workflow-architecture.png
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Docker
- n8n
- Google Gemini API key
- Tavily API key
- Tavily community node for n8n

### Installation and Setup

1. Set up a local or self-hosted n8n instance.
2. Install the Tavily community node.
3. Import the workflow JSON from the workflows folder.
4. Configure Google Gemini and Tavily credentials.
5. Configure HTTP Basic Authentication.
6. Review the workflow configuration.
7. Activate the workflow and test the chat interface.

## Security

The exported workflow has been sanitized to remove stored credential references and private instance metadata.

Users must configure their own credentials before activating the workflow. API keys, passwords, and private deployment configurations should never be committed to the repository.

## Skills Demonstrated

- AI Agent Development
- Large Language Model Integration
- Prompt Engineering
- Workflow Automation
- REST API Integration
- Docker Containerization
- Self-Hosted Infrastructure
- Reverse Proxy Configuration
- Git Version Control

## Future Enhancements

- Retrieval-Augmented Generation (RAG)
- Persistent conversational memory
- Document processing and analysis
- Multi-model integration
- Custom chat interface
- Error handling and monitoring
- Automated testing and evaluation

## Author

**Madhavi Vemireddy**

Developed as a hands-on project exploring AI agents, intelligent automation, and large language model integration.