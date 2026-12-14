# n8n-ai-customer-support-automation
# AI-Powered Customer Support Automation

An intelligent customer support automation built with **n8n and Google Gemini**. The workflow analyzes incoming customer messages, classifies requests, detects sentiment, generates personalized responses, logs support interactions in Google Sheets, and sends automated replies through Gmail.

## 🚀 Project Overview

This project demonstrates how AI can automate repetitive customer support tasks while maintaining professional and empathetic communication.

## ⚙️ Workflow Architecture

```text
Webhook
   ↓
Edit Fields
   ↓
AI Agent (Google Gemini)
   ↓
Format AI Support Response
   ↓
Google Sheets (Append Row)
   ↓
Gmail (Send Reply)
```
## 📸 Workflow Screenshot

![Workflow Overview](Screenshots/workflow-overview.png)

## ✨ Key Features

- **Automated message processing:** Receives customer messages through a webhook.
- **AI classification:** Categorizes messages as Complaint, Inquiry, or Order Related.
- **Sentiment analysis:** Identifies Positive, Neutral, or Negative sentiment.
- **AI-generated responses:** Creates personalized and professional customer replies.
- **Google Sheets integration:** Stores customer messages, classifications, sentiment, and responses.
- **Gmail integration:** Automatically sends AI-generated replies to customers.
- **Responsible AI behavior:** Avoids inventing company policies, order details, refunds, or replacements.

## 🛠️ Technologies Used

- n8n
- Google Gemini API
- Google Sheets API
- Gmail API
- Webhooks
- JavaScript Expressions
- JSON

## 🧪 Test Scenarios

| Scenario | Customer Message | Expected Category |
|---|---|---|
| Damaged Product | Received a damaged wireless mouse and requested a replacement. | Complaint |
| Payment Inquiry | Asked about available payment methods for purchasing a laptop. | Inquiry |
| Shipping Update | Asked about a missing shipping update for an existing order. | Order Related |

All three scenarios were tested successfully. Each generated an AI response, created a Google Sheets log entry, and triggered a Gmail reply.

## 📥 Installation & Setup

1. Download the workflow JSON file from this repository.
2. Open your n8n instance.
3. Import the workflow JSON.
4. Configure your Google Gemini API credential.
5. Connect your Google Sheets account and select your spreadsheet.
6. Connect your Gmail account.
7. Verify the node configurations and test the workflow.

**Note:** Credentials are not included in the exported workflow. You must configure your own credentials and select your own Google spreadsheet after importing.

## 🔐 Security

- API credentials are not included in the shared workflow file.
- Private spreadsheet identifiers and account-specific references have been removed.
- Use your own credentials when importing the workflow.

## 👩‍💻 Author

**Aysha Akter Mahin**

Automation Engineering Portfolio

[GitHub Profile](https://github.com/Ayshaakhtar)

---

*This project was developed as part of a practical Automation Engineering learning journey.*
