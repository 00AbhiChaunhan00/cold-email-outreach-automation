# Setup and Configuration

This guide explains the high-level steps required to import and
configure the n8n workflows in your own environment.

## Requirements

-   A running n8n instance.
-   A Google account with Gmail, Google Sheets, and Google Drive access.
-   Permission to create the required Google OAuth connections in n8n.
-   A Google Sheets contact tracker with a tab named `Contacts`.
-   Resume and cover-letter files stored in Google Drive for the Email
    Sender workflow.

The original project was developed in a local Windows environment. If
n8n is running locally, the computer and n8n process must remain running
for scheduled or trigger-based workflows to operate.

## 1. Prepare Google Sheets

Create or prepare a spreadsheet with a tab named:

`Contacts`

The project uses these columns:

  Column               Description
  -------------------- --------------------------------------
  `ID`                 Unique contact identifier
  `Name`               Contact's name
  `Greeting_Name`      Name used in the email greeting
  `Company`            Contact's company
  `Title`              Contact's job title
  `Email`              Contact's email address
  `Source`             Where the contact was found
  `Outreach_Status`    Outreach state
  `Workflow_Status`    Workflow processing state
  `Round`              Outreach round
  `Last_Sent_Date`     Date of the last sent email
  `Gmail_Thread_ID`    Gmail conversation/thread identifier
  `Gmail_Message_ID`   Gmail message identifier
  `Reply_Date`         Date a reply was detected
  `Failure_Reason`     Delivery-failure details
  `Failure_Date`       Date a failure was detected

Use unique, non-empty IDs. Make sure the ID values in n8n match the ID
values in the sheet.

## 2. Prepare Google Drive

Upload the resume and cover letter to Google Drive.

In the Email Sender workflow, configure the two Google Drive download
nodes to point to the correct files.

The intended binary output property names are:

-   Resume: `resumeFile`
-   Cover letter: `coverLetterFile`

The Merge node should combine both downloads so that both binary
properties are available to the Gmail Send node.

Do not upload personal resume or cover-letter files to this public
repository.

## 3. Connect Google Accounts in n8n

For each Google Sheets, Google Drive, and Gmail node:

1.  Open the node in n8n.
2.  Select or create the appropriate Google OAuth credential.
3.  Complete Google's authorization process.
4.  Select the correct spreadsheet, sheet tab, Drive files, and Gmail
    account.
5.  Test the node with a controlled record.

Credential setup screens can differ depending on the n8n version and
whether OAuth is configured through n8n Cloud or a self-hosted instance.
Follow the instructions for your own environment.

## 4. Import the Workflows

For each exported workflow JSON file:

1.  Open n8n.
2.  Use the workflow import option.
3.  Import the JSON file from the repository's `workflows/` folder.
4.  Review every node for missing credentials or resource selections.
5.  Reconnect credentials and select your own Google resources.
6.  Save the workflow.

Do not expect exported workflows to contain working credentials.
Credentials should be configured in the destination n8n instance.

## 5. Configure and Test the Email Sender

Before sending to real contacts:

1.  Use one test contact whose mailbox you control.
2.  Verify the contact's `ID`, greeting name, company, and email.
3.  Verify the Google Drive download nodes retrieve the correct files.
4.  Verify the Merge output contains both `resumeFile` and
    `coverLetterFile`.
5.  Verify the Gmail message body and signature.
6.  Send a test email.
7.  Inspect the Gmail output for the message ID and thread ID.
8.  Verify the Google Sheets Update Row node matches the correct `ID`
    and updates the intended row.

The sender should not be considered fully validated until the correct
row is updated and duplicate sending has been ruled out.

## 6. Configure and Test Bounce Detection

1.  Connect the Gmail Trigger to the mailbox receiving delivery
    notifications.
2.  Inspect an actual delivery-failure notification.
3.  Configure extraction rules for the recipient and diagnostic details
    based on that message format.
4.  Confirm normal messages are filtered out.
5.  Confirm a matching contact is updated correctly.
6.  Ensure temporary failures and sender-account restrictions are not
    incorrectly classified as permanently invalid recipient addresses.

Bounce parsing is format-dependent and should be tested with the
notification types expected in your mailbox.

## 7. Configure and Test Reply Detection

1.  Connect the Gmail Trigger to the mailbox receiving replies.
2.  Confirm the sender workflow saves the correct Gmail thread ID.
3.  Reply to a test outreach email from another mailbox.
4.  Confirm the incoming message contains the expected thread ID.
5.  Verify the workflow finds the correct contact.
6.  Verify the `REPLIED` status and reply date are saved.
7.  Test an unrelated email to ensure it is not marked as a reply.

## 8. Privacy and Security

Before publishing workflow JSON or screenshots:

-   Remove OAuth tokens, API keys, and credentials.
-   Remove private spreadsheet and Drive identifiers where appropriate.
-   Replace real contact names, email addresses, and phone numbers with
    dummy data.
-   Hide personal information in Gmail and Google Sheets screenshots.
-   Do not publish private resume or cover-letter files.
-   Do not commit `.env` files or credential exports.

## 9. Responsible Use

Use this project for appropriate, permission-based outreach. Follow
Gmail's sending limits, applicable anti-spam and privacy laws, and the
policies of the services you connect. Start with small test batches and
include a suitable way for recipients to opt out where required.

## Troubleshooting Notes

### Google Sheets row is not updating

-   Confirm the matching column is `ID`.
-   Confirm the current item's ID is populated.
-   Confirm the value matches the spreadsheet ID exactly.
-   Inspect the Update Row node's input and output.
-   Avoid mapping unrelated columns to empty values.

### Attachments are missing

-   Confirm both Drive download nodes succeeded.
-   Confirm their binary output names are different.
-   Confirm the Merge node output contains both binary properties.
-   Confirm the Gmail Send node references both binary properties.

### Reply is not matched

-   Confirm the original Gmail thread ID was saved.
-   Compare the stored ID with the incoming message's thread ID.
-   Check that the Gmail Trigger is monitoring the correct mailbox.

### Bounce is not detected

-   Inspect the actual Gmail notification payload.
-   Check whether the recipient address is present in the message body
    or structured delivery-status content.
-   Update the extraction logic for the observed format and test it
    again.
