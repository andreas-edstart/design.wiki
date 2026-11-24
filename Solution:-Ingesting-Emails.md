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
- No 'thread' entity makes AI classification repeat
- Front 'Auto-BCC' rule needed to capture CS replies (feels clunky?)

### Proposal 2: Front API

<img width="643" height="609" alt="image" src="https://github.com/user-attachments/assets/12c74f84-690a-4b7c-85b6-235b99a20ad0" />

Note: We are tied to Front today for invoice processing; 25% of single invoices take this flow

<img width="637" height="242" alt="image" src="https://github.com/user-attachments/assets/069fba68-17ee-4894-8985-836fe367d171" />

**Pros:**
- CS replies included in endpoint
- Front conversation is a 'thread' entity to classify reasons through AI
- Front API client and credentials already configured (we pull invoices from Front API today)

**Cons:**
- More tied to Front

## Decision

> tbd