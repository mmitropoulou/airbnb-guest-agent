# Luxury Suites guest-messaging agent

An AI agent, built with n8n, that answers guest messages for a 4-suite short-term rental in Ioannina, Greece.

## Problem

Guests ask many of the same questions about check-in, Wi-Fi, parking, house rules and things to do. The host answers each one by hand, while some messages (prices, complaints, exceptions) really do need a person.

_TODO: add message volume, current response time and the cost of slow replies._

## Solution

An agent that:

- answers from the knowledge base only, in a natural, friendly tone
- defers to the host on prices, availability, refunds, complaints, emergencies and anything not covered
- never invents prices, availability or exceptions

## Architecture

```mermaid
flowchart LR
    chat[Chat trigger] --> read[Read Knowledge File]
    read --> extract[Extract from File]
    extract --> agent[AI Agent]
    gemini[Google Gemini Flash-Lite] -.->|model| agent
    memory[Simple Memory] -.->|memory| agent
    kb[(data/luxury-suites-knowledge.md)] -.->|read-only mount| read
```

The workflow is in [workflows/airbnb-guest-agent.json](workflows/airbnb-guest-agent.json) and uses `gemini-3.1-flash-lite`.

_TODO: add screenshots to `docs/` (workflow canvas, example chat, handoff reply)._

## How it works

1. A message in the n8n chat starts the workflow.
2. n8n reads the knowledge file and extracts its text.
3. The AI Agent gets the message, with the rules and the full knowledge base in its system prompt. Simple Memory adds recent messages from the same chat session.
4. Gemini replies in Greek or English, matching the guest, in a natural, conversational tone.
5. If the topic is in `[HANDOFF]` or not covered, the agent says it will check with the host. For now this is only a reply: nothing is sent to the host.

## Design decisions

- **Single source of truth:** knowledge is read from `data/` at runtime, not copied into the prompt. Edits apply from the next message.
- **No vector database:** the knowledge base is about 900 words, so it fits in the prompt. Retrieval would add complexity and could miss a relevant section.
- **Read-only mount:** n8n can read the knowledge base but cannot change it.
- **Handoff for prices and exceptions:** a wrong answer here could cost money or make a promise the host has not agreed to.

## Quick start

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

1. Create your `.env` file:

   ```bash
   cp .env.example .env
   ```

2. Set `N8N_ENCRYPTION_KEY` in `.env` to a long random string.

3. Start n8n:

   ```bash
   docker compose up -d
   ```

4. Open <http://localhost:5678> and create the owner account.

5. Create a workflow, then choose **Import from File** in its menu and select `workflows/airbnb-guest-agent.json`.

6. Open the Google Gemini Chat Model node and create a credential with your [Gemini API key](https://aistudio.google.com/apikey).

7. Save the workflow, open the chat and ask, for example, "What time is check-in?"

To stop n8n, run `docker compose down`. Your data stays in the `n8n_data` volume. Adding `-v` to that command deletes it.

## Knowledge base

[data/luxury-suites-knowledge.md](data/luxury-suites-knowledge.md) is the agent's only source of facts. It comes from the host's public website and Airbnb listing (read December 2026), with identifying details removed.

Each section has an ID. `[HANDOFF]` lists the topics that always go to the host, and the last section lists known gaps, such as nightly prices and minimum stay.

## Evals

_TODO: add test cases to `evals/` and describe how to run them._

Planned checks:

- **Accuracy:** the answer matches the knowledge base
- **Tone:** replies sound natural and show no section IDs
- **Handoff:** messages that need the host reach the host
- **No invention:** no made-up prices, availability or exceptions

## Results

| Metric | Measured locally |
| --- | --- |
| Time per answer | ~1.3 s |
| Tokens per message | ~1,800 |
| Eval scores | _TODO: add after the first run_ |
