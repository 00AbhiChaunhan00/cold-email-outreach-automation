# Workflow 1 -- Automated Email Sender

## Purpose

The Email Sender workflow automates personalized outreach emails using
contact information stored in Google Sheets. It also retrieves the
user's resume and cover letter from Google Drive and attaches both files
to the outgoing email.

## Applications Used

-   **n8n** -- controls the workflow.
-   **Google Sheets** -- provides contact details and stores outreach
    results.
-   **Google Drive** -- stores the resume and cover letter.
-   **Gmail** -- sends the personalized email.

## High-Level Workflow

``` text
Manual Trigger
    ↓
Google Sheets – Get Row(s)
    ↓
Edit Fields / Prepare Data
    ↓
Filter / Limit
    ↓
Loop Over Items
    ├── Google Drive – Download Resume
    └── Google Drive – Download Cover Letter
             ↓
           Merge
             ↓
         Gmail – Send
             ↓
 Google Sheets – Update Row
             ↓
            Wait
             ↓
      Next Loop Item
```

The exact node names may differ slightly depending on the saved workflow
version.

## Step-by-Step Explanation

### 1. Start the workflow

A Manual Trigger is used to start a controlled run. This is useful while
testing because the operator can decide when to process the contact
list.

### 2. Read contacts from Google Sheets

The Google Sheets node reads records from the `Contacts` tab. Each
record contains details such as the contact's name, greeting name,
company, email address, and ID.

### 3. Prepare and filter the records

Edit Fields and Filter nodes prepare the data and select records that
are eligible for sending. A Limit node can restrict the number of
records processed during a test run.

Only use records that meet the workflow's sending conditions.

### 4. Process contacts one at a time

The Loop Over Items node processes contacts individually. This makes it
easier to personalize each message and control the sending sequence.

### 5. Download the attachments

Two Google Drive download operations retrieve the files:

-   Resume download output is stored in the binary property
    `resumeFile`.
-   Cover letter download output is stored in the binary property
    `coverLetterFile`.

Using different binary property names prevents one downloaded file from
overwriting the other.

### 6. Merge the downloaded files

The Merge node combines the two download outputs by position. The
resulting item should contain both binary properties:

-   `resumeFile`
-   `coverLetterFile`

Check the Merge output before connecting it to Gmail.

### 7. Send a personalized Gmail message

The Gmail Send node uses contact-specific values, including the greeting
name and company name, in the email body.

The email includes the resume and cover letter as attachments. The HTML
email body can also include a professional signature with clickable
portfolio, LinkedIn, GitHub, email, and phone links.

The signature is part of the email body; it is not a separate
attachment.

### 8. Update the contact record

After sending, the Google Sheets Update Row node is intended to update
the existing contact row by matching its unique `ID`.

Fields to record include:

  Column               Intended value
  -------------------- --------------------------------------------
  `ID`                 ID of the current contact
  `Outreach_Status`    `INITIAL_SENT`
  `Workflow_Status`    `SENT`
  `Round`              Current outreach round
  `Last_Sent_Date`     Current date in `DD-MM-YYYY` format
  `Gmail_Thread_ID`    Gmail thread identifier returned by Gmail
  `Gmail_Message_ID`   Gmail message identifier returned by Gmail

Do not map unrelated contact columns to empty values, because this could
overwrite existing contact information.

### 9. Wait and continue

A Wait node is used before the loop continues to the next contact. This
helps control the pace of sending.

## Important Test Checks

Before marking this workflow as complete, verify:

1.  The correct contacts are read from the `Contacts` sheet.
2.  Only eligible contacts are processed.
3.  The greeting name and company are personalized correctly.
4.  Both attachments are present in the Gmail message.
5.  The Gmail message is delivered to the intended test recipient.
6.  The Update Row node matches the correct row using the contact `ID`.
7.  The status, date, Gmail thread ID, and message ID are saved
    correctly.
8.  The loop does not send duplicate emails during testing.

**Project validation note:** The Google Sheets status update must be
tested carefully. If the ID expression resolves to `0`, blank, or a
value that does not match the sheet's ID column, the intended row will
not be updated. Confirm the current item's ID and the spreadsheet's ID
before treating the update as successful.

## Safe Testing

Use one test contact and a mailbox you control. Confirm the email
content and attachments before testing multiple records. Keep the
sending limit conservative and comply with Gmail policies and applicable
anti-spam rules.
