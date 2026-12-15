<div align="center">
 
# 🐍 Python Programming Tutor on WhatsApp
 
### An AI tutor that lives in your WhatsApp. Message it a Python question, paste broken code, or ask for practice exercises, and it replies in seconds. Built with n8n and an AI agent.
 
![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?logo=n8n&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat%20Interface-25D366?logo=whatsapp&logoColor=white)
![Claude](https://img.shields.io/badge/Anthropic-Claude-D97757?logo=anthropic&logoColor=white)
![AI Agent](https://img.shields.io/badge/AI-Agent%20with%20Memory-6E40C9)
![Code](https://img.shields.io/badge/Code-No--Code%20Workflow-2E8B57)
 
<img src="screenshorts/workflow-overview.png" alt="n8n workflow: Wapio trigger, AI agent with Claude and memory, send WhatsApp message" width="760" />
 
</div>
 
---
 
## 📑 Table of Contents
 
- [✨ Features](#-features)
- [🧭 How It Works](#-how-it-works)
- [🧩 The Workflow Nodes](#-the-workflow-nodes)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [💬 Example Conversation](#-example-conversation)
- [🧠 How the Tutor Behaves](#-how-the-tutor-behaves)
- [⚙️ Customising the Workflow](#️-customising-the-workflow)
- [🔒 Security Before You Publish](#-security-before-you-publish)
- [🧯 Troubleshooting](#-troubleshooting)
- [📌 Known Limitations](#-known-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)
 
---
 
## ✨ Features
 
| | Feature | Description |
|---|---|---|
| 💬 | **Chat on WhatsApp** | Ask questions from the app you already use. No new app to install. |
| 🧑‍🏫 | **Patient Python teacher** | A detailed system prompt makes the AI explain things simply, with examples, for beginners up to advanced users. |
| 🐞 | **Debugging help** | Paste broken code and get the error explained, a corrected version and tips to avoid it. |
| 📝 | **Practice built in** | The tutor adds quick exercises and offers hints or to check your solution. |
| 🧠 | **Conversation memory** | Follow-up questions such as "explain that more simply" work, because recent messages are remembered. |
| 🔌 | **No server code** | The whole bot is an n8n workflow of five connected nodes. |
| ⚡ | **Fast to set up** | Import one JSON file, connect two accounts and publish. |
 
---
 
## 🧭 How It Works
 
```mermaid
flowchart LR
    U["📱 You<br/>(WhatsApp message)"] --> T["🔔 Wapio Trigger<br/>new message received"]
    T --> A["🤖 AI Agent<br/>Python tutor prompt"]
    M["🧠 Simple Memory<br/>recent messages"] <--> A
    L["✨ Anthropic Claude<br/>chat model"] <--> A
    A --> S["📤 Send text message<br/>(Wapio)"]
    S --> U
```
 
1. **You send a message** to the WhatsApp number connected to Wapio.
2. **Wapio Trigger** starts the workflow and passes the message text to the AI Agent.
3. **The AI Agent** combines your message, the tutor instructions and the recent conversation, and asks the Claude model for an answer.
4. **Send text message** delivers the answer back to the same person on WhatsApp.
 
<div align="center">
  <img src="screenshorts/test-execution.png" alt="A successful test run showing the agent's answer about Python dictionaries" width="64%" />
  &nbsp;
  <img src="screenshorts/WhatsApp%20Image.jpeg" alt="WhatsApp chat showing the Python Tutor AI response" width="30%" />

  <br />
  <em>A successful test run: "Describe python dict" produced a structured tutorial with a practice exercise.</em>
</div>
 
---
 
## 🧩 The Workflow Nodes
 
| Node | Type | What it does |
|---|---|---|
| **Wapio Trigger** | WhatsApp trigger (`messages.received`) | Starts the workflow whenever your connected WhatsApp number receives a message. |
| **AI Agent** | n8n AI Agent | Reads the message text, follows the tutor instructions and produces the reply. |
| **Anthropic Chat Model** | Language model | The Claude model that writes the answers (set in the node). |
| **Simple Memory** | Window buffer memory | Keeps the most recent messages so the tutor understands follow-ups. |
| **Send text message** | WhatsApp send action | Sends the answer back to the person who messaged you. |
 
---
 
## 🧰 Tech Stack
 
| Tool | Used for |
|---|---|
| **n8n** (Cloud or self-hosted) | Building and running the workflow |
| **Wapio** | Connecting a WhatsApp number to n8n (trigger and sender) |
| **Anthropic Claude** | The AI model behind the tutor |
| **n8n AI Agent + Simple Memory** | Prompting and conversation memory |
 
---
 
## 📂 Project Structure
 
```text
Whatsapp_Python_Tutor_n8n/
├── workflow/
│   └── Python_Programming_Tutor.json   # 📦 The n8n workflow (cleaned of personal IDs)
├── screenshots/
│   ├── workflow-overview.png           # 🖼️ The workflow canvas
│   └── test-execution.png              # 🖼️ A successful test run
├── .gitignore                          # 🚫 Keeps private files out of GitHub
├── LICENSE                             # 📄 MIT License
└── README.md
```
 
> 🔐 The workflow file in this repository has had your WhatsApp session, account IDs and credentials removed, so you must reconnect them after importing (Step 4).
 
---
 
## 🚀 Getting Started (Step by Step)
 
### ✅ Prerequisites
 
| You need | Notes |
|---|---|
| **An n8n account** | [n8n Cloud](https://n8n.io) (has a free trial) or your own self-hosted n8n. |
| **A Wapio account** | With a WhatsApp number connected as a session. Wapio provides the n8n WhatsApp nodes. |
| **A way to call Claude** | Either an Anthropic API key, or n8n's built-in AI credits if your plan includes them. |
| **A spare WhatsApp number (recommended)** | Use a number you don't mind dedicating to the bot rather than your personal one. |
 
---
 
### Step 1 · Get the project
 
```bash
git clone https://github.com/Sumonta-Kolley/Whatsapp_Python_Tutor_n8n.git
cd Whatsapp_Python_Tutor_n8n
```
 
Or download the ZIP and extract it.
 
---
 
### Step 2 · Install the Wapio node (self-hosted n8n only)
 
The workflow uses the community package `n8n-nodes-wapio`. On **n8n Cloud** you may be able to add it from the node panel. On **self-hosted n8n**, go to **Settings → Community Nodes → Install**, enter `n8n-nodes-wapio` and confirm. Check Wapio's own documentation if the steps differ.
 
---
 
### Step 3 · Connect your WhatsApp number in Wapio
 
1. Sign in to Wapio and create a **WhatsApp session** (it shows a QR code to scan with the phone, the same way as WhatsApp Web).
2. Wait until the session shows **connected**.
3. Open Wapio's **API Keys** page and **create an API key**. You'll paste it into n8n in the next step.
 
---
 
### Step 4 · Import the workflow into n8n
 
1. In n8n, open **Workflows** and choose **Import from file** (or use the `⋯` menu and pick **Import from File**).
2. Select `workflow/Python_Programming_Tutor.json`.
3. The five nodes appear on the canvas, some with warnings because credentials are missing. That's expected.
 
---
 
### Step 5 · Reconnect your accounts 🔑
 
Open each node and choose your own account:
 
| Node | What to select |
|---|---|
| **Wapio Trigger** | Create a **Wapio API credential** with your key, then pick your connected **session**. |
| **Send text message** | Use the same Wapio credential and the same session. |
| **Anthropic Chat Model** | Choose or create your **Anthropic credential** (API key), or use n8n's managed AI option if available. |
 
---
 
### Step 6 · Test it 🧪
 
1. Click **Execute workflow** (or **Test workflow**) in n8n so it waits for a message.
2. From **another phone**, send a WhatsApp message to your connected number, for example: `Describe python dict`.
3. Watch the nodes light up green, and check that the answer arrives on WhatsApp.
 
> 💡 Messages you send **from the connected number itself** won't be a good test. Use a different phone.
 
---
 
### Step 7 · Publish ✅
 
Click **Publish** (or switch the workflow to **Active**). The bot now answers messages automatically, even when you aren't looking at n8n.
 
---
 
## 💬 Example Conversation
 
| You send | The tutor replies with |
|---|---|
| *Describe python dict* | A structured lesson: what a dictionary is, a real-life comparison, key features, code examples with expected output, and a short practice exercise. |
| *What is the difference between a list and a tuple?* | A simple explanation with examples and when to use each. |
| *Why do I get `TypeError: 'int' object is not subscriptable`?* | The cause, corrected code and how to avoid it next time. |
| *Give me 3 beginner exercises on loops* | Three practice problems with an offer to check your answers. |
| *Explain that more simply* | A simpler version, using the remembered conversation. |
 
---
 
## 🧠 How the Tutor Behaves
 
The AI Agent node holds a detailed instruction ("system message") that sets the tutor's personality and format.
 
**For programming questions** it answers in this order:
1. Understanding the question
2. Explanation
3. Python code solution
4. Expected output
5. Step-by-step explanation
6. An alternative or optimised solution when useful
 
**For debugging** it will:
1. Identify the error
2. Explain why it happened
3. Show the corrected code
4. Explain how to prevent it
 
**Teaching rules:** be friendly and patient, assume the learner may be a beginner, avoid jargon, use real-world examples, **never invent code execution results**, and clearly separate tested results from expected ones.
 
---
 
## ⚙️ Customising the Workflow
 
| What to change | Where |
|---|---|
| **The tutor's personality and format** | **AI Agent** node → Options → System Message |
| **The AI model** | **Anthropic Chat Model** node → Model |
| **How many messages are remembered** | **Simple Memory** node → Context Window Length |
| **A different subject** | Rewrite the system message, for example into a SQL, Java or maths tutor |
| **Who gets replies** | Add a filter or **IF** node after the trigger (see Limitations below) |
 
### 🔧 Recommended tweaks
 
1. **Give each person their own memory.** Open **Simple Memory**, set the session ID to a custom value, and use the sender's number:
 
   ```text
   {{ $('Wapio Trigger').item.json.data.messages.key.cleanedSenderPn }}
   ```
 
   Otherwise different people may share one conversation history.
 
2. **Make answers look good in WhatsApp.** WhatsApp doesn't render Markdown headings (`#`) or `**bold**`. Add this to the system message:
 
   > Format replies for WhatsApp: use *single asterisks* for bold, short paragraphs, and put code inside triple backticks. Do not use # headings.
 
3. **Keep answers short enough.** Add to the system message: "Keep replies under about 3,000 characters and ask if the learner wants more."
 
---
 
## 🔒 Security Before You Publish
 
An n8n workflow export can contain personal details. The file in this repository has been cleaned, but if you export your own again, **remove these before uploading to GitHub**:
 
| Item | Why it matters |
|---|---|
| **Your WhatsApp number**, shown in the session name | It's your phone number. |
| **Wapio session ID** (`bps_sess_...`) | Identifies your connected session. |
| **Credential IDs and names** | Point to accounts in your n8n instance. |
| **`webhookId`, `instanceId`, workflow `id`** | Identify your n8n instance and webhook. |
 
Also remember:
- 🔑 API keys are **not** stored inside the exported file, but never paste them into a README, an issue or a screenshot.
- 🖼️ **Check screenshots** before sharing. Crop out the browser address bar, bookmarks and any phone numbers or workspace names.
- 🔁 If you accidentally published an API key, **delete it and create a new one**.
 
---
 
## 🧯 Troubleshooting
 
| Problem | Fix |
|---|---|
| No reply arrives on WhatsApp | Check that the workflow is **Published/Active**, the Wapio session shows **connected**, and look at the **Executions** tab for errors. |
| The trigger never fires | Send from a different phone. Confirm the trigger's session and event (`messages.received`) are set. |
| Wapio nodes are missing after import | Install the `n8n-nodes-wapio` community package (Step 2). |
| Red warnings on nodes after import | Reconnect credentials and select your session (Step 5). |
| "Credentials not found" or unauthorised | Re-create the Wapio API key or the Anthropic credential and select it again. |
| Model not found | Change the model in the **Anthropic Chat Model** node to one available to you. |
| Replies are slow (20 seconds or more) | Long answers take time. Shorten answers with the system message tweak above, or choose a faster model. |
| Replies are cut off or fail | WhatsApp has a message length limit. Ask for shorter replies. |
| Bot ignores images, files or voice notes | Only plain text is passed to the AI (see Limitations). |
| Everyone seems to share one conversation | Set a per-sender session ID in **Simple Memory** (see Recommended tweaks). |
| The workflow stopped working after some days | Free trials end. Check your n8n plan, Wapio plan and AI credits. |
 
---
 
## 📌 Known Limitations
 
- 📝 **Text only.** The trigger passes the plain message text. Images, PDFs, documents and voice notes aren't read, even though the system message mentions uploaded files. Without extra nodes, the tutor can only help with text you type or paste.
- 🔗 **Some message types may arrive empty.** Replies, links and forwarded messages can use a different field in WhatsApp data than the one the workflow reads.
- 🤝 **It answers everyone.** Anyone who messages the number gets a reply and uses your AI credits. There is no allow-list, rate limit or spam protection.
- 🧠 **Memory is short-term.** The memory node keeps only a recent window of messages, and may be shared between users unless you set a per-sender session ID.
- 🧱 **No error handling.** If the AI call fails, the user gets no reply.
- 📏 **Markdown in WhatsApp.** Headings and bold markers may appear as raw symbols unless you change the prompt.
- 💸 **Costs and limits.** Each reply uses AI tokens, and trials have execution limits. A test run in the screenshot used a few thousand tokens for one answer.
- ⚖️ **Third-party WhatsApp connection.** Wapio is an unofficial route to WhatsApp. Check Wapio's terms and WhatsApp's rules, and consider a dedicated number.
- 🤖 AI can make mistakes. For code, run it yourself and don't trust invented outputs.
- 🎓 This is a learning project, not a production support system.
 
---
 
## 🗺️ Ideas for Improvement
 
- [ ] Add a **filter** so only allowed numbers, or only text messages, trigger the bot
- [ ] Give each user separate memory using their phone number
- [ ] Add **error handling** that sends a friendly "please try again" message
- [ ] Read **PDFs and images** by adding nodes for WhatsApp media
- [ ] Split long answers into several WhatsApp messages
- [ ] Add a **daily practice question** on a schedule
- [ ] Store each learner's level and progress in a database or Google Sheet
- [ ] Add a **/quiz** command that runs a short multiple-choice quiz
- [ ] Switch to the official WhatsApp Business API for production use
 
---
 
## 📄 License
 
This project is licensed under the [MIT License](LICENSE).
 
---
 
<div align="center">
 
**Built for learning 🎓 · Powered by n8n ⚙️ and Claude 🤖 · Learn Python, one message at a time 🐍**
 
⭐ If this project helped you, consider giving it a star!
 
</div>
 
