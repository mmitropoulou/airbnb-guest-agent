# Luxury Suites guest-messaging agent

An AI agent, built with n8n, that answers guest messages for a 4-suite short-term rental in Ioannina, Greece.

> **Status:** project setup. The agent workflow and evals are not built yet.

## Problem

Guests ask many of the same questions about check-in, Wi-Fi, parking, house rules and things to do. The host answers each one by hand, while some messages (prices, complaints, exceptions) really do need a person.

_TODO: add message volume, current response time and the cost of slow replies._

## Solution

An agent that:

- answers from the knowledge base only, and cites the section IDs it used, e.g. `[TERMS-CHECKIN]`
- hands off to the host for prices, availability, refunds, complaints, emergencies and anything not covered
- never invents prices, availability or exceptions

## Architecture

Planned design:

```mermaid
flowchart LR
    guest([Guest]) -->|message| agent

    subgraph n8n
        agent[AI agent] --> decision{Covered by the<br/>knowledge base?}
        decision -->|yes| answer[Answer with section IDs]
        decision -->|no, or needs the host| handoff[Hand off]
    end

    kb[(Knowledge base)] --> agent
    answer -->|reply| guest
    handoff -->|notify| host([Host])
```

_TODO: add the messaging channel and the LLM once chosen._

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

To stop n8n, run `docker compose down`. Your data stays in the `n8n_data` volume. Adding `-v` to that command deletes it.

## Knowledge base

[data/luxury-suites-knowledge.md](data/luxury-suites-knowledge.md) is the agent's only source of facts. It comes from the host's public website and Airbnb listing (read December 2026), with identifying details removed.

Each section has an ID for the agent to cite. `[HANDOFF]` lists the topics that always go to the host, and the last section lists known gaps, such as nightly prices and minimum stay.

## Evals

_TODO: add test cases to `evals/` and describe how to run them._

Planned checks:

- **Accuracy:** the answer matches the knowledge base
- **Citations:** the right section IDs are cited
- **Handoff:** messages that need the host reach the host
- **No invention:** no made-up prices, availability or exceptions

## Results

_TODO: add eval scores once the first run is complete._
