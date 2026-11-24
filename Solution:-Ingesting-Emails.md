# Solution Design: Ingesting Emails

## Problem

As CS, I want to look up a customer timeline of interaction.

But, our customer emails an replies are not stored against an account or school, so Admin cannot show them.

## Proposal

### Proposal 1: SES Queue

Use the built SES integration. We need a global Front auto-bcc rule that bcc's all our replies to SES.

<img width="658" height="912" alt="image" src="https://github.com/user-attachments/assets/8407a736-e77b-474f-896b-88a39d9bb328" />

**Pros:**
- Gives us a path off of Front

**Cons:**
- More infra to maintain
- No backfill support
- No 'thread' entity makes AI classification is difficult
- Workflow service consumes a job slot
- Front 'Auto-BCC' rule needed to capture CS replies (feels clunky?)

### Proposal 2: Front API

<img width="649" height="692" alt="image" src="https://github.com/user-attachments/assets/e606568e-261d-49a6-963e-162b1846e695" />

**Pros:**
- CS replies included in endpoint
- Front conversation is a 'thread' entity to classify reasons through AI
- Front API client and credentials already configured (we pull invoices from Front API today)

**Cons:**
- Tied to Front

## Decision

> tbd