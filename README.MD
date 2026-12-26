# Lead-to-Revenue Engine

A personal project, tested with sample data.

## The problem
Businesses pay for leads, then lose them by replying late. I saw this in my work as a digital marketer, so I built a system that gets each lead to a salesperson quickly.

## How it works
Form > Clean > Save > Check duplicates > Look up company > Score > AI summary > Human approval > HubSpot contact and task

## Tools
- **n8n**: runs the steps
- **PostgreSQL**: keeps every lead safe
- **Companies House API**: checks the company
- **OpenAI**: writes a short summary
- **Gmail**: asks a person to approve
- **HubSpot**: creates the contact and task

## Main decisions
- Each lead is saved first, before any checks.
- Rules set the score, not AI, so every point can be explained.
- Nothing reaches HubSpot until a person approves it.

## What I tested
- A new lead continues, and a repeat lead stops.
- A trick message did not change the AI's summary.
- Approved leads reach HubSpot, and rejected leads do not.

## Privacy and AI safety
- The form asks only for details needed to reply.
- The customer's name, email and phone are not sent to the AI.
- The AI is told to use only the facts and never guess.

## Limits
- The score is a starting point, not proof that a lead is good.
- The company search can return a similar name, so a person checks it.
- It runs on my computer, not on a live server.