# T.R.A.C.E. Core
**Temporal Real-Time Analysis & Concurrent Engine**

## What Is This Project?
**T.R.A.C.E. Core** is a real-time chat and analytics platform that runs Artificial Intelligence (AI) on live conversations **without slowing down the chat**.

Normally, if you put a heavy AI model directly inside a chat server, the heavy math blocks the server and causes messages to lag. T.R.A.C.E. Core solves this by splitting the system into two separate lanes using **Apache Kafka**:
1. **The Fast Lane (Chat Delivery):** Delivers messages between users instantly (under 10 milliseconds) and saves the chat history.
2. **The Smart Lane (AI & Analytics):** Runs in the background to protect user privacy, analyze emotions, track conversation trends over time, and display live insights on a dashboard.

---

## How It Works (Step-by-Step)
1. **User sends a message** in the React web app.
2. **Node.js + Socket.io** delivers the message to everyone in the room immediately and saves it to **MongoDB**.
3. **Apache Kafka** forwards a copy of the message to the **Python AI Service** in the background.
4. **Privacy First (PII Masking):** Before the AI reads the text, `spaCy` automatically hides sensitive details like names, phone numbers, and emails (`<PERSON>`, `<PHONE>`, `<EMAIL>`).
5. **AI & Behavioral Analysis:** The engine scores the message's emotion (using VADER + DistilBERT), updates time-based behavioral trends, and maps out who is interacting with whom.
6. **Live Dashboard:** Results are saved to **InfluxDB** (for history graphs) and pushed right back to the live telemetry dashboard.

---

## What the Dashboard Metrics Mean

### 1. Conversation Health (Core Metrics)
* **Engagement Score (`0–100`):** Measures how invested and active people are in the chat, based on message tone, reply length, and how fast they respond.
* **Dominance Index (`-1.0 to 1.0`):** Shows who is controlling the conversation. A score near `0` means balanced back-and-forth; a high score means one person is doing most of the talking or sending rapid bursts of messages.
* **Ghosting Probability (`0%–100%`):** Predicts the likelihood that someone has abandoned the chat. It automatically climbs upward during long silences and drops back down as soon as someone replies.

### 2. Emotion & Tone
* **Sentiment Polarity (`-1.0 to 1.0`):** The overall emotional tone of a message, from very negative (`-1.0`) to very positive (`+1.0`), combining fast rule-based analysis (VADER) with deep context understanding (DistilBERT).
* **Sentiment Velocity:** Tracks *how fast* the mood is changing. It catches a conversation rapidly turning from calm to frustrated before it boils over.
* **Emotional Volatility:** Measures how unstable or heated the conversation is over the last 10 messages.

### 3. Group Chat Dynamics
* **Room Influencer & Influence Score (`0.0–1.0`):** Identifies which participant is steering the group's conversation and getting the most replies.
* **Isolation Alert & Isolation Score (`0.0–1.0`):** Flags a participant whose messages are being ignored or receiving very few replies in a group chat.

### 4. Privacy & Speed Proof
* **PII Redacted Count:** Live counter showing how many personal details (names, emails, phone numbers) were safely masked before reaching the AI.
* **Chat Latency (`ms`):** How fast messages reach the other user (typically `0–10 ms`).
* **AI Inference Latency (`ms`):** How long the AI took to process the message in the background—proving that heavy AI work never slows down the chat.

---

## How Businesses Can Use This in Real Time

* **Customer Support & Call Centers:** Managers get an instant alert if a customer's frustration is spiking (**Sentiment Velocity**) or if they are about to leave the chat (**Ghosting Probability**), allowing a supervisor to step in before the customer churns.
* **B2B Sales & Negotiations:** Helps sales reps see in real time if they are talking too much (**Dominance Index**) or if a potential client is losing interest (**Engagement Score**).
* **Remote Teams & Workplace Collaboration:** Identifies team members who are driving discussions (**Room Influencer**) and flags quiet or sidelined teammates who aren't getting responses (**Isolation Alert**).
* **Telehealth & Crisis Hotlines:** Assists counselors by tracking emotional shifts over a session and flagging sudden silences from at-risk individuals—while keeping patient names and contact details masked (**PII Redaction**).

---

## Tech Stack
* **Frontend:** React.js, WebSockets (Socket.io Client)
* **Transport Layer:** Node.js, Express.js, Socket.io
* **Event Broker:** Apache Kafka (Aiven Cloud)
* **Intelligence Layer:** Python, FastAPI, PyTorch, Hugging Face (DistilBERT), NLTK (VADER), spaCy (PII Masking), NetworkX (Graph Analytics)
* **Databases:** MongoDB Atlas (Chat History), InfluxDB Cloud (Time-Series Metrics)
