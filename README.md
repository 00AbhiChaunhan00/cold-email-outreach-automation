
<div align="center">

# 🚀 Automated Cold Email Outreach & Tracking System

### An End-to-End Email Outreach Automation Project Using n8n

Automate personalized email outreach, manage attachments, detect delivery failures, and track incoming replies — all through interconnected workflows.

<br/>

![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gmail](https://img.shields.io/badge/Email-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Google Drive](https://img.shields.io/badge/Storage-Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)

<br/>

[📖 Documentation](documentation/project-overview.md) ·
[⚙️ Workflows](workflows/) ·
[🎥 Demo Video](demo/demo-video-link.md)

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [System Architecture](#-system-architecture)
- [Workflow Breakdown](#-workflow-breakdown)
- [Technology Stack](#-technology-stack)
- [Google Sheets Structure](#-google-sheets-structure)
- [Project Screenshots](#-project-screenshots)
- [Demo Video](#-demo-video)
- [Repository Structure](#-repository-structure)
- [Setup and Configuration](#-setup-and-configuration)
- [Key Learnings](#-key-learnings)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Project Overview

The **Automated Cold Email Outreach & Tracking System** is an end-to-end workflow automation project developed using **n8n, Gmail, Google Sheets, and Google Drive**.

The project is designed to simplify repetitive email outreach activities by automating three major processes:

1. **Automated Email Sending** – Sends personalized emails with resume and cover letter attachments.
2. **Bounce Detection** – Identifies relevant email delivery failures and records failure information.
3. **Reply Detection** – Monitors incoming replies and matches them with original outreach conversations using Gmail Thread IDs.

The system uses Google Sheets as a centralized contact management and tracking platform.

## 🎯 Problem Statement

Manual email outreach involves several repetitive activities:

- Preparing individual emails for different contacts.
- Personalizing recipient names and company details.
- Attaching resumes and cover letters.
- Tracking sent emails manually.
- Identifying invalid or failed email deliveries.
- Checking inboxes for incoming replies.

Managing these activities manually becomes time-consuming and difficult to track.

**Solution:** Build an automated system using n8n that handles these processes through three separate workflows.

## 🎯 Project Objectives

- Automate personalized email outreach.
- Retrieve and attach documents from Google Drive.
- Maintain centralized contact records in Google Sheets.
- Detect relevant delivery-failure notifications.
- Track incoming replies using Gmail Thread IDs.
- Maintain outreach status and communication history.
- Reduce repetitive manual operations.

---

## 🏗️ System Architecture

The project consists of three independent automation workflows that work together.

```mermaid
flowchart TD
    A["Google Sheets<br/>Contact Database"] --> B["Workflow 1<br/>Email Sender"]

    C["Google Drive<br/>Resume + Cover Letter"] --> B

    B --> D["Gmail<br/>Send Personalized Emails"]
    D --> E["Google Sheets<br/>Save Outreach Details"]

    F["Gmail Trigger<br/>Delivery Notifications"] --> G["Workflow 2<br/>Bounce Detection"]
    G --> H["Google Sheets<br/>Update Failure Status"]

    I["Gmail Trigger<br/>Incoming Replies"] --> J["Workflow 3<br/>Reply Detection"]
    J --> K["Match Gmail Thread ID"]
    K --> L["Google Sheets<br/>Update Reply Status"]
```

---

## ⚙️ Workflow Breakdown

### 1️⃣ Automated Email Sender

**Purpose:** Automate personalized email outreach with document attachments.

**Workflow Process:**

```text
Manual Trigger
      ↓
Google Sheets - Get Row(s)
      ↓
Edit Fields / Filter
      ↓
Limit
      ↓
Loop Over Items
      ↓
Google Drive - Download Resume
      +
Google Drive - Download Cover Letter
      ↓
Merge
      ↓
Gmail - Send Email
      ↓
Google Sheets - Update Row
      ↓
Wait
      ↓
Next Contact
```

**Key Features:**

- Fetches contact details from Google Sheets.
- Personalizes email greetings using recipient names.
- Dynamically inserts company names.
- Downloads resume and cover letter from Google Drive.
- Uses Merge to combine both binary attachments.
- Sends emails through Gmail.
- Includes a professional HTML email signature.
- Designed to save outreach status, date, Gmail Thread ID, and Message ID.

**Important Implementation Detail:**

The two downloaded attachments use separate binary properties:

| Attachment | Binary Property |
|---|---|
| Resume | `resumeFile` |
| Cover Letter | `coverLetterFile` |

This prevents binary property name conflicts when combining the files.

📂 [View Email Sender Documentation](documentation/workflow-1-email-sender.md)

---

### 2️⃣ Email Bounce & Failure Detection

**Purpose:** Identify relevant email delivery failures and update contact records.

**Workflow Process:**

```text
Gmail Trigger
      ↓
Filter - Relevant Failure Notification
      ↓
Edit Fields - Extract Recipient / Reason
      ↓
Filter - Valid Recipient
      ↓
Google Sheets - Find Contact
      ↓
Google Sheets - Update Row
```

**Key Features:**

- Monitors incoming Gmail notifications.
- Filters relevant delivery-failure messages.
- Extracts recipient email and available failure details.
- Matches the recipient with Google Sheets.
- Updates failure status and reason.
- Records the failure date.

**Tracking Fields:**

| Column | Purpose |
|---|---|
| `Outreach_Status` | FAILED |
| `Failure_Reason` | Delivery failure details |
| `Failure_Date` | Failure detection date |

**Note:** Bounce formats vary. The workflow should be tested against actual notification formats. Temporary failures and sender-account restrictions should not automatically be classified as invalid recipient addresses.

📂 [View Bounce Detection Documentation](documentation/workflow-2-bounce-detection.md)

---

### 3️⃣ Automated Reply Detection

**Purpose:** Detect incoming email replies and associate them with existing outreach records.

**Workflow Process:**

```text
Gmail Trigger
      ↓
Identify Incoming Message
      ↓
Extract Gmail Thread ID
      ↓
Google Sheets - Find Matching Thread
      ↓
Update Contact as REPLIED
```

**Key Features:**

- Monitors incoming Gmail messages.
- Extracts Gmail Thread ID.
- Matches incoming replies with previously sent conversations.
- Updates the matching contact record.
- Records the reply date.

**Matching Logic:**

The preferred matching key is the `Gmail_Thread_ID` saved by the Email Sender workflow.

Matching by sender email alone is not sufficient to confirm that a new email is a reply to the original outreach.

📂 [View Reply Detection Documentation](documentation/workflow-3-reply-detection.md)

---

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Contact management and status tracking |
| Gmail | Sending emails and monitoring replies |
| Google Drive | Resume and cover letter storage |
| JavaScript Expressions | Dynamic values and data mapping |
| HTML | Personalized email body and signature |

---

## 📊 Google Sheets Structure

The project uses a Google Sheets tab named `Contacts`.

The master tracker contains the following columns:

| Column | Description |
|---|---|
| `ID` | Unique contact identifier |
| `Name` | Contact name |
| `Greeting_Name` | Personalized greeting |
| `Company` | Company name |
| `Title` | Job title |
| `Email` | Contact email |
| `Source` | Contact source |
| `Outreach_Status` | Overall outreach status |
| `Workflow_Status` | Processing status |
| `Round` | Outreach round |
| `Last_Sent_Date` | Last sent date |
| `Gmail_Thread_ID` | Gmail conversation ID |
| `Gmail_Message_ID` | Gmail message ID |
| `Reply_Date` | Reply detection date |
| `Failure_Reason` | Delivery failure reason |
| `Failure_Date` | Failure date |

### Example Status Values

| Status | Meaning |
|---|---|
| `PENDING` | Contact waiting for outreach |
| `INITIAL_SENT` | Initial outreach sent |
| `SENT` | Workflow sending status |
| `FAILED` | Relevant delivery failure detected |
| `REPLIED` | Matching reply detected |

---

## 🖼️ Project Screenshots

Screenshots from the actual implementation will be added here.

<div align="center">

| Email Sender Workflow | Bounce Detection Workflow |
|---|---|
| ![Email Sender](screenshots/02-email-sender-workflow.png) | ![Bounce Detection](screenshots/03-bounce-detection-workflow.png) |

| Reply Detection Workflow | Google Sheets Tracking |
|---|---|
| ![Reply Detection](screenshots/04-reply-detection-workflow.png) | ![Google Sheets](screenshots/05-google-sheets-tracking.png) |

</div>

---

## 🎥 Project Demonstration

Watch the complete project demonstration to understand the workflow architecture, implementation, and execution.

**Demo Video:** [Add your YouTube video link here](demo/demo-video-link.md)

---

## 📁 Repository Structure

```text
cold-email-outreach-automation/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── workflows/
│   ├── 01-email-sender.json
│   ├── 02-bounce-detection.json
│   └── 03-reply-detection.json
│
├── documentation/
│   ├── project-overview.md
│   ├── workflow-1-email-sender.md
│   ├── workflow-2-bounce-detection.md
│   ├── workflow-3-reply-detection.md
│   └── setup-and-configuration.md
│
├── screenshots/
│   ├── 01-project-overview.png
│   ├── 02-email-sender-workflow.png
│   ├── 03-bounce-detection-workflow.png
│   ├── 04-reply-detection-workflow.png
│   ├── 05-google-sheets-tracking.png
│   ├── 06-email-output.png
│   └── 07-attachments-preview.png
│
├── demo/
│   └── demo-video-link.md
│
└── sample-data/
    └── sample-contacts.csv
```

---

## 🚀 Setup and Configuration

### Prerequisites

- n8n instance (local or cloud).
- Google account.
- Gmail access.
- Google Sheets access.
- Google Drive access.

### Installation Steps

**Step 1:** Clone this repository.

```bash
git clone https://github.com/YOUR-USERNAME/cold-email-outreach-automation.git
```

**Step 2:** Open your n8n instance.

**Step 3:** Import the required JSON workflow files from the `workflows/` folder.

**Step 4:** Configure your Google credentials for Gmail, Google Sheets, and Google Drive.

**Step 5:** Select your own Google Sheet, `Contacts` tab, and Drive attachment files.

**Step 6:** Verify all node mappings and expressions.

**Step 7:** Test each workflow individually using controlled test records.

📘 [Read Complete Setup Instructions](documentation/setup-and-configuration.md)

**Important:** Exported workflow JSON files do not include usable Google OAuth credentials. Configure your own credentials after importing.

---

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Designing multi-workflow automation systems.
- Integrating Google Workspace applications with n8n.
- Managing structured contact data.
- Processing records using Loop Over Items.
- Handling multiple binary attachments using Merge.
- Creating dynamic and personalized email content.
- Working with Gmail message and thread identifiers.
- Implementing conditional filtering and data matching.
- Designing error-handling and reply-tracking processes.

---

## 🔮 Future Improvements

- Add automatic follow-up scheduling.
- Build an outreach analytics dashboard in Power BI.
- Add duplicate-contact prevention.
- Improve bounce classification for additional notification formats.
- Add detailed execution logs and retry handling.
- Add configurable daily sending limits and suppression lists.

---

## 👨‍💻 Author

<div align="center">

### Abhishek Singh Chauhan

**Data Analyst | BI & Reporting | Workflow Automation**

B.Tech Computer Science & Engineering

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0A66C2?style=for-the-badge)](https://abhishek-da-portfolio.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/00abhichauhan00/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/00AbhiChaunhan00)

</div>

---

<div align="center">

**Built with n8n, Google Workspace, and a focus on practical automation.**

⭐ If you find this project useful, consider giving the repository a star!

</div>
