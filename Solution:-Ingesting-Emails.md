# Solution Design: Ingesting Emails

## Problem

As CS, I want to look up a customer timeline of interaction.

But, our customer emails an replies are not stored against an account or school, so Admin cannot show them.

## Proposal

### Proposal 1: SES Queue

Use the built SES integration. We need a global Front auto-bcc rule that bcc's all our replies to SES.

<img width="649" height="922" alt="image" src="https://github.com/user-attachments/assets/18fb0659-0bb9-4033-925c-c6997d75eb68" />

**Pros:**
- Less tied to Front

**Cons:**
- More infra to maintain
- No backfill support
- No 'thread' entity makes AI classification is difficult
- Front 'Auto-BCC' rule needed to capture CS replies (feels clunky?)

### Proposal 2: Front API

<img width="648" height="740" alt="image" src="https://github.com/user-attachments/assets/052e25f0-77ae-47cd-b2d2-8c5b1e65110f" />

**Pros:**
- CS replies included in endpoint
- Front conversation is a 'thread' entity to classify reasons through AI
- Front API client and credentials already configured (we pull invoices from Front API today)

**Cons:**
- More tied to Front

## Decision

> tbd