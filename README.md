# 📧 AI Email Summarizer & Spam/Marketing Detector

An automated **AI-powered email management workflow** built with **n8n**, Gmail, and an LLM.

The workflow continuously monitors incoming Gmail messages, uses AI to understand and classify each email, automatically removes marketing/spam-like emails from the inbox, and generates concise summaries for emails considered personal or relevant.

The goal is simple: **reduce inbox clutter while making important emails faster to understand.**

---

## 🚀 Overview

Managing a busy inbox often means sorting through newsletters, promotional emails, automated campaigns, and other low-priority messages before reaching important emails.

This workflow automates that process.

Whenever a new email arrives in the Gmail inbox, the workflow:

1. Detects the incoming email.
2. Extracts useful information from it.
3. Sends the subject and email content to an AI model.
4. Asks the model to summarize and classify the email.
5. Routes the email based on its classification.
6. Removes marketing emails from the inbox.
7. Sends an AI-generated summary for personal/relevant emails.

---

## ⚙️ Workflow Architecture

```text
                    ┌─────────────────────┐
                    │    Gmail Inbox      │
                    │    New Email        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Gmail Trigger    │
                    │   Polls every min   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  JavaScript Code    │
                    │ Extract Email Data  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      AI Model       │
                    │ Summarize + Classify│
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Switch        │
                    │ CATEGORY Detection  │
                    └──────┬────────┬─────┘
                           │        │
                 MARKETING │        │ PERSONAL
                           │        │
                           ▼        ▼
               ┌───────────────┐  ┌──────────────────┐
               │ Remove INBOX  │  │ Send AI Summary  │
               │     Label     │  │    via Gmail     │
               └───────────────┘  └──────────────────┘
```

---

## ✨ Features

- 📩 Automatically monitors Gmail inbox
- ⏱️ Checks for incoming emails every minute
- 🤖 AI-powered email classification
- 📝 Automatic email summarization
- 🗑️ Automatically removes marketing emails from the inbox
- 🔀 Intelligent routing using an n8n Switch node
- 📬 Sends summaries of relevant emails
- 🔎 Extracts email subject, sender, body snippet, and unsubscribe information
- 🧹 Helps reduce inbox clutter automatically
- 🔐 Uses Gmail OAuth authentication
- ⚡ Fully automated once activated

---

# 🧠 How It Works

## 1. Gmail Trigger

The workflow begins with an **n8n Gmail Trigger**.

It monitors messages carrying the:

```text
INBOX
```

label and polls Gmail every minute.

```text
New Email
    ↓
n8n Workflow Triggered
```

Only emails currently entering the inbox are processed by the workflow.

---

## 2. Email Data Extraction

The incoming Gmail data is passed to a JavaScript Code node.

The node extracts and normalizes useful information:

```javascript
return {
    id: item.id,
    subject: item.subject || "No Subject",
    sender: item.from,
    body: item.snippet,
    unsubLink: unsub,
    isMarketing: unsub !== "None"
};
```

The resulting object contains:

| Field | Purpose |
|---|---|
| `id` | Gmail message ID |
| `subject` | Email subject |
| `sender` | Email sender |
| `body` | Email snippet/content |
| `unsubLink` | Detected unsubscribe URL |
| `isMarketing` | Indicates whether an unsubscribe header was found |

---

## 3. Marketing Signal Detection

Before the email reaches the AI model, the JavaScript node also searches the email headers for:

```text
List-Unsubscribe
```

or:

```text
list-unsubscribe
```

This header is commonly present in newsletters and bulk/marketing emails.

If an unsubscribe link exists, the workflow extracts and cleans the URL.

For example:

```text
<https://example.com/unsubscribe>
```

becomes:

```text
https://example.com/unsubscribe
```

This information is stored as:

```javascript
isMarketing: unsub !== "None"
```

> **Note:** In the current workflow, this value is extracted as metadata but the final routing decision is made from the AI model's `CATEGORY` output.

---

## 4. AI Email Analysis

The email subject and body snippet are sent to the configured AI model.

The model receives a prompt similar to:

```text
Summarize this email:

[SUBJECT] - [EMAIL BODY]

End your response with the word:

CATEGORY: PERSONAL

or

CATEGORY: MARKETING
```

The model therefore performs two tasks:

### Summarization

It creates a shorter version of the email so the user can understand its purpose without reading the entire message.

### Classification

The model classifies the email into one of two categories:

```text
CATEGORY: PERSONAL
```

or:

```text
CATEGORY: MARKETING
```

---

# 🔀 Intelligent Email Routing

After AI analysis, the response is passed into an n8n **Switch** node.

The Switch searches the AI response using regular expressions.

### Marketing Detection

```regex
/(marketing)/i
```

### Personal Detection

```regex
/(personal)/i
```

The workflow then follows one of two paths.

---

## 🗑️ Marketing Email Path

If the AI returns:

```text
CATEGORY: MARKETING
```

the workflow sends the message to the Gmail **Remove Label** node.

The following label is removed:

```text
INBOX
```

As a result, the message no longer appears in the primary inbox.

The email is **not permanently deleted**. Removing the `INBOX` label effectively archives it, meaning it can still be found through Gmail search or All Mail.

No summary notification is generated for these messages.

```text
Marketing Email
      ↓
Remove INBOX Label
      ↓
Archived / Removed From Inbox
      ↓
No Summary Notification
```

---

## 📬 Personal Email Path

If the AI returns:

```text
CATEGORY: PERSONAL
```

the workflow keeps the original message and sends an AI-generated summary through Gmail.

The generated email uses a subject similar to:

```text
AI Summary: [Original Email Subject]
```

and contains the AI-generated summary and classification.

```text
Personal Email
      ↓
Generate Summary
      ↓
Send AI Summary
      ↓
User Quickly Understands Email
```

---

# 🧩 n8n Nodes Used

The workflow currently contains six main nodes.

| Node | Type | Responsibility |
|---|---|---|
| Gmail Trigger | Gmail Trigger | Detect incoming inbox messages |
| Code in JavaScript | Code | Extract and normalize email information |
| Message a Model | AI/LLM | Summarize and classify the email |
| Switch | Logic | Route based on AI classification |
| Remove Label from Message | Gmail | Remove marketing emails from inbox |
| Send a Message | Gmail | Send summaries for personal emails |

---

# 🔄 Complete Workflow

```text
Incoming Gmail
      │
      ▼
Gmail Trigger
      │
      ▼
Extract Email Data
      │
      ├── Subject
      ├── Sender
      ├── Body/Snippet
      └── Unsubscribe Header
      │
      ▼
AI Model
      │
      ├── Generate Summary
      │
      └── Classify Email
              │
              ▼
            Switch
          /          \
         /            \
 MARKETING           PERSONAL
     │                   │
     ▼                   ▼
Remove INBOX         Send AI
   Label              Summary
     │                   │
     ▼                   ▼
  Archived          Notification
```

---

# 🛠️ Technologies Used

### n8n

Used as the workflow automation and orchestration platform.

It connects Gmail, JavaScript processing, AI analysis, conditional routing, and automated actions.

### Gmail API

Used to:

- Monitor incoming messages
- Access email metadata
- Remove the `INBOX` label
- Send AI-generated summary emails

Authentication is handled through **Gmail OAuth2**.

### AI / LLM

The configured language model analyzes email content and performs:

```text
Email → Summarization + Classification
```

### JavaScript

A custom n8n Code node performs email preprocessing and metadata extraction before AI analysis.

---

# 📋 Requirements

Before importing and running the workflow, you need:

- An n8n instance
- Gmail account
- Gmail OAuth2 credentials configured in n8n
- Access to a compatible AI/LLM provider
- AI credentials configured in n8n

---

# 🚀 Setup

## 1. Import the Workflow

Download or clone this repository and locate the workflow JSON file.

Open your n8n dashboard and import the workflow.

---

## 2. Configure Gmail Credentials

Create or select your Gmail OAuth2 credential inside n8n.

Connect it to:

```text
Gmail Trigger
Remove label from message
Send a message
```

The workflow requires permission to read and modify Gmail messages and send summary emails.

---

## 3. Configure the AI Model

Open:

```text
Message a model
```

and configure your AI provider credentials.

Make sure the selected model is capable of following the classification format:

```text
CATEGORY: PERSONAL
```

or:

```text
CATEGORY: MARKETING
```

---

## 4. Configure Summary Recipient

Open the:

```text
Send a message
```

node and replace the recipient address with the Gmail address where you want to receive AI summaries.

---

## 5. Activate the Workflow

Once credentials and recipient information are configured:

```text
Save → Activate Workflow
```

n8n will then automatically process incoming emails.

---

# 🧪 Example

Suppose the inbox receives:

```text
Subject: 50% OFF Weekend Sale!

Our biggest sale is here.
Shop today and save 50% on selected products.
Unsubscribe from promotional emails...
```

The AI may return:

```text
The sender is advertising a weekend sale offering
50% discounts on selected products.

CATEGORY: MARKETING
```

The Switch detects `MARKETING` and routes the message to:

```text
Remove INBOX Label
```

The message is therefore archived without generating a summary notification.

---

Another email might contain:

```text
Subject: Project Meeting Tomorrow

Hi,

Our project meeting has been moved to 11:00 AM tomorrow.
Please bring the updated documentation.
```

The AI may produce:

```text
The project meeting has been moved to 11:00 AM tomorrow.
You should bring the updated project documentation.

CATEGORY: PERSONAL
```

The workflow then sends an email such as:

```text
AI Summary: Project Meeting Tomorrow
```

containing the generated summary.

---

# 🔐 Privacy & Security

This workflow processes email content using an external AI service.

Users should understand the privacy policies and data-handling practices of their selected AI provider before using the workflow with sensitive email accounts.

The exported workflow should also **not contain reusable credentials, OAuth tokens, API keys, or other secrets** before being uploaded to a public repository.

Credentials should be configured separately inside n8n.

---

# ⚠️ Limitations

The current version has several limitations:

- AI classification is probabilistic and can occasionally misclassify emails.
- Classification currently has only two categories: `PERSONAL` and `MARKETING`.
- The AI primarily receives the email subject and Gmail snippet rather than necessarily receiving the entire email body.
- The detected `List-Unsubscribe` information is currently extracted but is not directly used by the Switch decision.
- Regex-based routing depends on the AI following the requested output format.
- Removing the `INBOX` label archives marketing emails rather than permanently deleting them.
- Important automated emails could potentially be incorrectly classified as marketing.

For this reason, the workflow is best treated as an **AI-assisted inbox filter**, rather than an infallible spam filter.

---

# 🔮 Future Improvements

Possible improvements include:

- Add `IMPORTANT`, `WORK`, `UNIVERSITY`, and `NEWSLETTER` categories
- Use structured JSON output instead of regex classification
- Add confidence scores for classifications
- Use the `List-Unsubscribe` signal directly during classification
- Retrieve and analyze the complete email body
- Add sender reputation checks
- Create dedicated Gmail labels automatically
- Send summaries to Telegram, Discord, or Slack
- Generate a daily digest instead of individual summary emails
- Store classification history in a database
- Add a human-review path for uncertain classifications
- Detect phishing or suspicious links
- Add attachments and calendar-event detection

---

# 💡 Project Purpose

This project demonstrates how **workflow automation and artificial intelligence** can be combined to solve a practical productivity problem.

It showcases experience with:

- Workflow automation
- n8n
- AI integration
- LLM prompting
- Gmail API integration
- OAuth2
- JavaScript
- Conditional routing
- Email processing
- Automated classification
- API-based application integration

---

# 📌 Summary

The **AI Email Summarizer & Spam/Marketing Detector** automatically processes incoming Gmail messages using n8n and AI.

Its core pipeline is:

```text
Email
  ↓
Extract Data
  ↓
AI Analysis
  ↓
Summarize + Classify
  ↓
Decision
  ├── MARKETING → Remove from Inbox
  └── PERSONAL  → Send AI Summary
```

The result is a cleaner inbox where low-priority marketing emails can be automatically archived while relevant messages are condensed into quick, readable AI summaries.
