# Workflow 3 -- Automated Reply Detection

## Purpose

The Reply Detection workflow monitors incoming Gmail messages and
attempts to associate replies with contacts in the Google Sheets
outreach tracker.

The main matching method is the Gmail Thread ID saved by the Email
Sender workflow.

## Applications Used

-   **n8n** -- monitors and processes incoming messages.
-   **Gmail** -- receives replies and provides message/thread
    information.
-   **Google Sheets** -- stores the reply status and reply date.

## High-Level Workflow

``` text
Gmail Trigger
    ↓
Identify Incoming Message
    ↓
Check / Extract Gmail Thread ID
    ↓
Google Sheets – Find Matching Thread ID
    ↓
If Match Found
    ↓
Google Sheets – Update Contact as REPLIED
```

If the workflow includes a fallback lookup by sender email, that result
should be treated cautiously. A known sender address alone does not
prove that a new email is a reply to the outreach.

## Step-by-Step Explanation

### 1. Monitor incoming Gmail messages

A Gmail Trigger starts the workflow when a new message arrives in the
connected mailbox.

### 2. Identify the incoming message

The workflow reads the available message information, including the
sender and Gmail thread identifier.

Messages sent by the connected account itself should not be treated as
incoming replies.

### 3. Match using Gmail Thread ID

The preferred approach is to compare the incoming message's `threadId`
with the `Gmail_Thread_ID` saved in the contact's Google Sheets row.

A matching thread provides a stronger link to the original outreach
conversation than matching only on the sender's email address.

### 4. Update the contact record

When a reply is confidently matched, the workflow is intended to update:

  Column              Intended value
  ------------------- -----------------------------
  `Outreach_Status`   `REPLIED`
  `Reply_Date`        Date the reply was detected

Other contact fields should remain unchanged.

### 5. Handle messages that cannot be matched

If no thread match is found, the workflow should avoid automatically
marking a contact as replied based only on a familiar sender address.

A new email thread may be unrelated. Such messages can be routed for
manual review or a separate verification step.

## Important Test Checks

1.  Send a test outreach email and confirm its Gmail thread ID is stored
    in the contact row.
2.  Reply to that exact email from a test recipient account.
3.  Confirm the Gmail Trigger receives the reply.
4.  Confirm the incoming thread ID matches the stored thread ID.
5.  Confirm the correct contact is marked `REPLIED`.
6.  Confirm the reply date is saved.
7.  Test an unrelated incoming email to ensure it is not incorrectly
    marked as a reply.

**Dependency:** Reliable thread-based matching depends on the Email
Sender workflow saving the correct Gmail thread ID in Google Sheets.
