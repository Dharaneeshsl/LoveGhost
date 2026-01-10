# Grandma Daily AI Messages Workflow

A fully automated n8n workflow that generates **unique, heartwarming daily messages** for your grandma using **OpenAI** and sends them via **email**.  
This project combines AI, automation, and personal care — making grandma feel loved every single day! ❤️

---

## Features

- ✅ Automatically generates a **new, unique message** daily using OpenAI GPT.
- ✅ Sends the message via **email** (Gmail, Outlook, or any SMTP server).
- ✅ HTML formatting for a **beautiful, readable email**.
- ✅ Send emails daily as cron job of 24 hrs.
- ✅ Fully customizable messages, sender email, and schedule.

---
## Workflow Execution

<img width="1362" height="601" alt="image" src="https://github.com/user-attachments/assets/abf26f3c-920d-46b9-b444-8f765a8621e5" />


## Workflow Overview

The workflow consists of three main nodes:

1. **Trigger Node**
   -**Cron Node** → schedules automatic daily execution.

2. **OpenAI Node**
   - Uses the `Chat Completion` API (`gpt-3.5-turbo` or `gpt-4`) to generate a **unique, loving message**.
   - Prompt example:
     ```
     Write a short, heartwarming, and completely unique message for my grandma.
     Make it emotional, loving, and sweet, 1-2 sentences max.
     ```

3. **Email Node**
   - Sends the AI-generated message to grandma via email.
   - Supports **HTML formatting** to make the email visually appealing.


## Setup Instructions

1. **Install n8n**
   ```bash
   npm install -g n8n
