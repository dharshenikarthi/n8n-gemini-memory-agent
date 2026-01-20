# n8n-gemini-memory-agent
 
This repository contains an n8n workflow that implements an AI chat agent with conversational memory using the Google Gemini Chat Model and Simple Memory.
The workflow demonstrates how an AI agent can store user-provided information and accurately recall it later in the conversation.

## Requirements

1.n8n (cloud or self-hosted)

2.Google Gemini API access

3.n8n credentials configured for:

4.Google Gemini Chat Model

5.Simple Memory

## Setup Instructions

1.Import the workflow into n8n

2.Configure Google Gemini API credentials

3.Connect Simple Memory to the AI Agent

4.Activate the workflow

5.Start chatting using the chat interface

## Workflow Components
When Chat Message Received:
```
Entry trigger for user messages

Initiates the AI workflow
```
AI Agent:
```
Core logic handler

Connects the language model and memory

Generates context-aware responses
```
Google Gemini Chat Model:
```
Processes natural language input

Generates intelligent responses
```
Simple Memory:
```
Stores conversation context

Enables recall of previously shared details
```
## Screenshot
<img width="1917" height="1199" alt="image" src="https://github.com/user-attachments/assets/9408becc-f49f-4c73-9cf1-fdd418ede87c" />

<img width="1919" height="1198" alt="image" src="https://github.com/user-attachments/assets/41feb96f-6580-4ff7-8a4c-f9a07632b41e" />

## Result: 
The AI agent successfully remembers user-provided information and accurately recalls it during the conversation.
