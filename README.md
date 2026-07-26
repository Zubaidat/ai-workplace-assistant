# AI Workplace Assistant

A Claude-powered assistant deployed across multiple surfaces — web app, chat, and project management tool — sharing one backend, designed to be more than a Q&A bot: a genuine day-to-day point of contact for employees.

## The Problem

HR queries came in through chat DMs and email, got seen hours later or the next day across time zones, and consumed a large share of People Ops' bandwidth on repetitive questions — pay dates, PTO policy, onboarding steps — that didn't need a human to answer every time.

## The Solution

An AI assistant synced to a live internal knowledge base, deployed everywhere employees already work, that answers confidently when it can and escalates cleanly when it can't.

**Proactive, not just reactive.** Sends reminders to relevant people on its own initiative, not only in response to questions. Personality is deliberate — the goal was something employees would actually want to talk to, not a form with extra steps.

**Closed-loop ticket resolution.** When it can't confidently answer, it creates a ticket and routes it to the right person automatically. Once resolved, it notifies the employee directly — closing the loop without anyone manually following up.

**Self-sustaining knowledge base.** Synced to a live knowledge source, so updates flow through automatically. When it encounters something it should have known but didn't, it flags the gap so the source can be updated — no engineering required to fix it.

**Policy-aware, not just summarized.** Can point to the specific source document behind an answer when a question calls for it, rather than only paraphrasing.

## Before → After

| Before | After |
|---|---|
| Employee sends HR query via chat or email | Employee asks in whichever tool they're already using |
| HR sees it hours later, or next day across time zones | Assistant responds in seconds with a policy-accurate answer |
| HR researches the correct policy and drafts a reply | Complex queries auto-escalate with full context attached |
| Repetitive queries consume People Ops bandwidth daily | People Ops only sees tickets that genuinely need judgment |

**Result:** over 80% reduction in routine People Ops query volume.

## Lesson in Practice

**A technically correct answer can still be the wrong answer.** A contractor once asked why they hadn't been paid. The assistant gave a technically correct answer about pay cycle timing instead of checking today's date against the actual cycle — the payment simply wasn't due yet, but the response didn't say that clearly. I traced the gap and added a permanent rule: always check the current date before answering anything time-sensitive. It's a good example of how reasoning that's "correct" in isolation can still miss the actual, timely answer a person needs.

## Stack

LLM via API · multi-surface deployment (web, chat, project management tool) · shared backend database · webhook-based integrations · scheduled sync jobs
