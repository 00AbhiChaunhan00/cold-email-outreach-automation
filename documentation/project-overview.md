# Automated Cold Email Outreach & Tracking System

## Project Overview

The **Automated Cold Email Outreach & Tracking System** is a
multi-workflow automation project built with **n8n, Google Sheets,
Gmail, and Google Drive**.

The goal is to make a repetitive outreach process more organized by
managing contacts in one spreadsheet, sending personalized emails with
supporting documents, and monitoring delivery failures and replies.

This repository documents three separate n8n workflows:

1.  **Email Sender** -- reads contact records, prepares personalized
    emails, attaches a resume and cover letter, and sends through Gmail.
2.  **Bounce / Failure Detection** -- monitors Gmail notifications,
    identifies relevant delivery failures, and records failure details
    against the contact.
3.  **Reply Detection** -- monitors incoming Gmail messages and uses the
    original Gmail thread ID to associate a reply with an outreach
    record.

## Problem Statement

Sending individual outreach emails manually can involve repetitive work:

-   Copying contact details into an email.
-   Personalizing the greeting and company name.
-   Attaching the correct resume and cover letter.
-   Keeping track of which contacts have been contacted.
-   Identifying failed deliveries.
-   Checking inbox conversations for replies.

This project uses workflow automation to reduce repetitive steps and
centralize outreach tracking.

## Technology Stack

  Technology      Role in the project
  --------------- ------------------------------------------------------
  n8n             Workflow orchestration and automation logic
  Google Sheets   Contact database and outreach status tracker
  Gmail           Sending emails and monitoring incoming messages
  Google Drive    Storing and retrieving resume and cover-letter files

## System Design

The system is split into three workflows so that sending, failure
monitoring, and reply tracking can be maintained and tested
independently.

### 1. Email Sender

The sender workflow reads contact records from the `Contacts` sheet,
processes contacts one at a time, creates a personalized email,
retrieves the required files from Google Drive, and sends the email
through Gmail.

The workflow is designed to record information such as:

-   Outreach status and workflow status.
-   Outreach date.
-   Gmail thread ID.
-   Gmail message ID.

### 2. Bounce / Failure Detection

The failure workflow monitors Gmail for delivery-failure notifications.
It filters relevant messages, extracts the recipient and diagnostic
information where available, and updates the matching contact record in
Google Sheets.

The workflow should distinguish permanent recipient failures from
temporary delivery problems. Not every automated Gmail notification is
proof that a recipient address is invalid.

### 3. Reply Detection

The reply workflow monitors incoming Gmail messages and attempts to
associate them with an existing outreach record. The preferred matching
key is the saved Gmail thread ID.

After a reply is confidently matched, the contact record can be updated
with a replied status and reply date. Messages that cannot be
confidently matched should be reviewed rather than automatically treated
as confirmed replies.

## Contact Tracking Data

The project uses a Google Sheets tab named `Contacts`. The master
contact tracker includes fields such as:

-   `ID`
-   `Name`
-   `Greeting_Name`
-   `Company`
-   `Title`
-   `Email`
-   `Source`
-   `Outreach_Status`
-   `Workflow_Status`
-   `Round`
-   `Last_Sent_Date`
-   `Gmail_Thread_ID`
-   `Gmail_Message_ID`
-   `Reply_Date`
-   `Failure_Reason`
-   `Failure_Date`

The exact status values should be kept consistent across all workflows.
Example values used in the project include `PENDING`, `INITIAL_SENT`,
`SENT`, `FAILED`, and `REPLIED`.

## Current Validation Status

The workflows and their intended logic are documented here. Before
describing the system as fully production-ready, test each workflow with
controlled test records.

In particular, verify that the Email Sender's Google Sheets **Update
Row** operation matches the intended contact using the correct `ID`, and
that Gmail returns the message and thread identifiers expected by the
update expressions.

Also test bounce parsing against real sample notifications and verify
reply matching with both same-thread replies and unmatched messages.

## Important Safety Notes

-   Use test contacts and a test mailbox while validating.
-   Follow Gmail sending limits and applicable anti-spam, privacy, and
    email-marketing rules.
-   Do not send unsolicited bulk email or use contact data without an
    appropriate lawful basis.
-   Do not commit OAuth credentials, access tokens, private contact
    lists, personal documents, or real recipient data to GitHub.
-   Use sanitized workflow exports and dummy sample data in this
    repository.

## Repository Contents

-   `workflows/` -- exported n8n workflow JSON files.
-   `documentation/` -- project and workflow documentation.
-   `screenshots/` -- sanitized workflow and test screenshots.
-   `demo/` -- project demonstration video link.
-   `sample-data/` -- dummy contact data for reference.

## Project Outcome

The project demonstrates practical workflow automation,
spreadsheet-based data management, email integration, conditional
processing, attachment handling, and basic operational tracking using
commonly used productivity tools.
