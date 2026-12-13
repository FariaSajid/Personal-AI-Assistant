# 🤖 Aria – Personal AI Assistant for University Students

> A WhatsApp-based AI assistant that knows your timetable, personal details, and sends you automatic reminders built with n8n, Google Gemini, and Google Sheets.

---

## 📌 Why This Project?

University life is chaotic. Between lectures, assignments, exams, and bus schedules, it's easy to forget things. I wanted a **personal assistant** that:

- Knows **my timetable** (course, time, room, instructor)
- Knows **my personal details** (roll number, bus timing, etc.)
- Works on **WhatsApp** (where I already am)
- Sends **automatic reminders** so I don't have to ask
- Is **completely free** and runs on my own machine

Existing solutions like Google Calendar or reminder apps require manual entry. I wanted something that **feels like Jarvis** just ask, or get notified automatically.

So I built **Aria** my own WhatsApp AI assistant.

---

## 🎯 What It Does

| Feature | Description |
|---|---|
| 📅 **Timetable Query** | Ask "What class do I have now?" or "What's my schedule for Tuesday?" |
| 👤 **Personal Info** | Knows my name, roll number, department, bus timing, emergency contact |
| ➕ **Add Events** | Tell it "Add assignment due on March 30th" it saves to Google Sheets |
| 🔔 **Daily Reminders** | Automatically sends my schedule for the day every morning at 7 AM |
| 🧠 **Memory** | Remembers conversation context (thanks to n8n's Simple Memory) |
| 💬 **WhatsApp Native** | Works from my phone no new app to install |

---

## 🛠️ How I Made It

### Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation (self-hosted, free) |
| **Google Gemini API** | AI model (free tier available) |
| **WhatsApp Business API** | Messaging (via Meta or WhatsApp Cloud API) |
| **Google Sheets** | Database for timetable & profile |

---

## 📂 Repository Contents

```
Personal-AI-Assistant/
│
├── AI Assistant Automation.mp4        # Demo video of the assistant in action
├── Personal AI Assistant Automation.json  # Exported n8n workflow (importable)
└── README.md                          # Project documentation
```

> **Note:** This repository contains the **n8n workflow export** (`.json`) and a **demo video** (`.mp4`) not source code. The actual "code" is the visual workflow built in n8n.

---

## 🚀 Getting Started

Since this project is built on **n8n**, you'll need a running n8n instance to import and use the workflow.

### Prerequisites

- **n8n** (self-hosted via npm, Docker, or n8n Cloud)
- **Google Gemini API key** (free tier available at Google AI Studio)
- **WhatsApp Business API access** (via Meta / WhatsApp Cloud API)
- A **Google Sheets** document set up as your database (timetable & profile)

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/FariaSajid/Personal-AI-Assistant.git
   ```

2. **Start your n8n instance** (if not already running):
   ```bash
   npx n8n
   ```
   Or use Docker:
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n
   ```

3. **Import the workflow:**
   - Open n8n at `http://localhost:5678`
   - Go to **Workflows → Import from File**
   - Select `Personal AI Assistant Automation.json`

4. **Configure credentials** inside n8n:
   - Google Gemini API key
   - WhatsApp Business API credentials
   - Google Sheets OAuth connection

5. **Set up your Google Sheet** with the expected columns for timetable and personal profile data (matching the workflow's node configuration).

6. **Activate the workflow** and start chatting with your assistant on WhatsApp.

### Watch the Demo

Play `AI Assistant Automation.mp4` in the repo to see the assistant handling queries and sending reminders.

---

## 💡 Example Interactions

- *"What class do I have now?"* → Returns the current course, room, and instructor.
- *"What's my schedule for Tuesday?"* → Lists all Tuesday classes.
- *"Add assignment due on March 30th"* → Saves the event to Google Sheets.
- Every morning at 7 AM → Automatically sends the day's schedule.

---

## 🔮 Possible Future Improvements

- Add **voice message support** (speech-to-text via Gemini or Whisper).
- Support **multiple users** with per-user profiles and timetables.
- Add **exam countdowns** and grade tracking.
- Integrate **Google Calendar** for two-way sync.
- Add a **web dashboard** to view and edit timetable/profile data.
- Implement **natural-language date parsing** for more flexible event entry.

---

## 👩‍💻 Author

**Faria Sajid**
- GitHub: [@FariaSajid](https://github.com/FariaSajid)

---

## ⭐ Show Your Support

If you found this project interesting or useful, please consider giving it a ⭐ on GitHub!

---

*Built to make university life a little less chaotic one WhatsApp message at a time.* 🤖💬
```

This README is built from the repository's existing content, preserving the "Why This Project" narrative, feature table, and tech stack. The repo listing shows only three files the n8n workflow JSON, a demo video, and the README so I added a **Repository Contents** section clarifying that this isn't traditional source code, plus a **Getting Started** section explaining how to import and configure the n8n workflow, which the original README didn't cover. The "Example Interactions" and "Future Improvements" sections are inferred from the described features adjust as needed.
