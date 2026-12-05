# Workflow 2 -- Email Bounce / Failure Detection

## Purpose

The Bounce / Failure Detection workflow monitors Gmail for
delivery-failure notifications and records relevant failures in the
Google Sheets contact tracker.

Its purpose is to help identify contacts whose email delivery failed and
preserve the available failure details for follow-up or data cleanup.

## Applications Used

-   **n8n** -- monitors and processes incoming notifications.
-   **Gmail** -- receives delivery-failure messages.
-   **Google Sheets** -- stores the contact's failure status and
    details.

## High-Level Workflow

``` text
Gmail Trigger
    ↓
Filter – Relevant Failure Notification
    ↓
Edit Fields – Extract Recipient / Reason
    ↓
Filter – Recipient Available
    ↓
Google Sheets – Find Matching Contact
    ↓
Google Sheets – Update Row
```

The actual Gmail payload structure can vary, so the extraction logic
must be validated against the notifications received by the connected
mailbox.

## Step-by-Step Explanation

### 1. Monitor Gmail

A Gmail Trigger watches for new incoming messages. These may include
automated delivery-status notifications.

### 2. Identify relevant failure messages

A filtering step checks whether the incoming message appears to be a
delivery failure notification.

Do not assume every automated message or every message containing the
word "failed" is a recipient bounce. Inspect the sender, subject,
message structure, and diagnostic text.

### 3. Extract recipient and failure information

An Edit Fields step prepares the values needed for matching and
tracking, such as:

-   Recipient email address.
-   Failure reason or diagnostic message.
-   Failure date.

The extraction rules depend on the actual Gmail message format. Some
bounce notifications use structured delivery-status content; others may
have a different format.

### 4. Check that a recipient was extracted

A Filter step prevents the workflow from updating a contact when no
usable recipient email address was found.

### 5. Find the contact in Google Sheets

The workflow searches the `Contacts` tab for a row whose `Email` matches
the extracted recipient address.

### 6. Update the contact

For a confirmed matching failure, the workflow is intended to update:

  Column              Intended value
  ------------------- -------------------------------
  `Outreach_Status`   `FAILED`
  `Failure_Reason`    Extracted diagnostic reason
  `Failure_Date`      Date the failure was detected

Other contact details should remain unchanged.

## Permanent vs Temporary Failures

The workflow should distinguish permanent recipient failures from
temporary delivery problems.

Examples that may indicate a permanent recipient issue include an
unknown user or a non-existent recipient mailbox. Temporary server
errors, temporary service unavailability, or a full mailbox should not
automatically be treated as a permanently invalid address.

A sender-account restriction or blocked-sender condition is also
different from an invalid recipient address. Record or investigate it
separately rather than incorrectly marking the recipient as invalid.

## Important Test Checks

1.  Test with a genuine delivery-failure notification received by the
    connected Gmail account.
2.  Confirm that the recipient email is extracted correctly.
3.  Confirm that the matching contact is found in Google Sheets.
4.  Confirm that the failure reason and date are recorded.
5.  Test a normal email to ensure it is not classified as a bounce.
6.  Test a temporary failure example, if available, to ensure it is not
    incorrectly marked as a permanent failure.

**Limitation:** Bounce formats are not universal. A simple check such as
a particular MIME type may identify some reports but will not reliably
detect every possible delivery failure. The workflow should be described
as handling the tested notification formats, not as detecting every
bounce in every mail system.
