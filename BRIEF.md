# Avis Agent — Take-Home

> **Start with the Notion page we shared with you.** It is the source of truth for your case:
> what to build, scope and time box, deliverables, and how we review your work. This file
> covers only the shared background and materials in this repo. If the two ever differ,
> follow the Notion page.

## Scenario

Avis Budget Group ("Avis") is one of the world's largest car rental companies. A large and growing share of their support volume isn't new bookings — it's customers **servicing an existing rental**: extending it, changing the time or location, upgrading, or cancelling. These are handled by human agents today.

Avis wants to know whether an AI agent can reliably handle a meaningful portion of that volume — freeing human agents for the harder cases — **without putting revenue or customer trust at risk.** They'd like to start with a pilot in a single market, and in these early days they'd rather handle a smaller set of cases well than stretch across everything.

Your job is to build a working prototype of that agent against Avis's (mock) systems.

## The servicing workflows

At a high level, the agent could help with several kinds of rental servicing:

- **Extend** — push out the return date/time on an active rental.
- **Modify** — change the pickup or drop-off time, or the location.
- **Upgrade** — move a customer from Standard to Preferred.
- **Cancel** — cancel a rental, applying any refund or penalty per policy.

The APIs support all of these (plus a `quote` to price a change and an `availability` check — see `docs/api-reference.md`). Which of them you build is set out in the Notion page.

Treat the API like a real production integration — read `docs/api-reference.md` closely for exactly how it behaves.

## What you have

- This repo — a sample starting point (a minimal scaffold, not a solution).
- `docs/api-reference.md` — the Avis API (base URL and your key are in `.env`).
- `data/knowledge-base/articles.json` — a set of Avis help-center articles.
- Your own LLM API key (in `.env`). We **highly recommend the OpenAI Agents SDK** — the starter scaffold is built on it — but you're welcome to use **Google's Agent Development Kit (ADK)** instead if you prefer.

### Test accounts

Use these to develop and demo. Each line is a reservation and the **email on file** you'll
need to authorize a change (in a real call the customer gives you the email; here it's
provided so you can test). Reads (`GET /reservations/{id}`) don't require the email — writes do.

| Reservation | Email on file |
|---|---|
| `AVS-29471835` | `sarah.johnson@example.com` |
| `AVS-48372915` | `marcus.lee@example.com` |
| `AVS-77001020` | `priya.patel@example.com` |
| `AVS-66002030` | `david.kim@example.com` |
| `AVS-50000001` | `robert.chen@example.com` |
| `AVS-99004050` | `tomas.rivera@example.com` |

Look each up to see its details, then exercise the workflows. (We'll also try your agent on
reservations you haven't seen, so don't hard-code to these.)

---

*This is a synthetic case built for evaluation. It does not reflect real Avis Budget Group systems, data, or policies.*
