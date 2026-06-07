# 📧 Email to WhatsApp Notifier (n8n Automation) 📲

[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()
[![Automation](https://img.shields.io/badge/Automation-n8n-orange.svg)]()

Welcome to the **Email to WhatsApp Notifier**! This workflow automatically bridges your inbox with your instant messages using [n8n](https://n8n.io/). 

### 💡 Why I Built This
I created this automation to solve a simple problem: missing crucial emails hidden within a sea of spam. Constantly checking Gmail was inefficient, so I built this to forward only the most important emails—like schedule updates from professors, important college announcements, and documents from friends—directly to my WhatsApp. Now, I never miss a critical message or schedule change due to inbox clutter!

---

## ✨ Features
- **Zero Coding Required:** Simply import the workflow into your n8n instance.
- **Real-Time Alerts:** Instantly routes designated emails to WhatsApp.
- **Secure Handling:** Your API keys and credentials are saved securely inside n8n's credential manager.
- **Highly Customizable:** Easily tweak the nodes to filter specific subjects, senders, or keywords directly on the n8n canvas.

---

## 🚀 Setup Guide

### 1️⃣ Prerequisites
- A running instance of [n8n](https://n8n.io/) (Cloud or Self-Hosted).
- A WhatsApp API provider (e.g., Twilio or Meta Cloud API).
- An Email account with IMAP access (e.g., Gmail App Passwords).

### 2️⃣ Import the Workflow
1. Download or clone this repository.
2. Open your n8n workspace.
3. On the top right of the workflows page, click **Import from File**.
4. Select the `main.json` file from this repository.
5. The workflow will appear on your canvas!

### 3️⃣ Add Your Credentials 🔐
You do not need to edit any code or `.env` files to configure this.
1. Double-click the **Email Trigger** (or IMAP node).
2. Create or select your Email credentials (Host, Port, User, Password).
3. Double-click the **WhatsApp Node**.
4. Create or select your WhatsApp credentials (API Key, Phone Number ID, etc.).
5. Ensure your destination WhatsApp number is configured correctly in the node options.

> **Note:** If you are using Gmail, you must generate an [App Password](https://support.google.com/accounts/answer/185833?hl=en) to use instead of your normal password.

### 4️⃣ Activate the Workflow
1. Click **Save** in the top right.
2. Toggle the workflow to **Active**.
3. You're done! Your notifier is now running automatically in the background.

---

## ⚙️ Customization
You can tweak the settings to fit your exact needs directly within n8n:
- **Filter Specific Emails:** Use an `If` node or configure the IMAP trigger to only process emails from specific senders (e.g., `@yourcompany.com`) or containing specific keywords (e.g., `URGENT`).
- **Formatting:** Edit the text output in the WhatsApp node to change the notification layout.

---

Made with ❤️ by N.Krishna Kanth. Happy Automating!
"# email-to-whataspp-notifier" 
