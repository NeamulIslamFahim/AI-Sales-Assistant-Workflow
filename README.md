# 🤖 AI Sales Assistant Workflow (n8n)

An intelligent, automated **AI Sales Assistant** built with **n8n** and powered by **Groq**. This workflow handles customer conversations across chat interfaces and webhooks, batches rapid-fire messages, detects customer intent, manages conversation memory, tracks token usage, and automatically logs structured sales, booking, inquiry, and cancellation data directly into Google Sheets.

---

## ✨ Key Features

* **Multi-Channel Triggers:** Supports both n8n's built-in **Chat Interface** (for testing/embedding) and a **Webhook (`POST`)** trigger for external integrations (WhatsApp, Messenger, Telegram, custom web widgets).
* **Burst Message Batching:** Includes a custom code node (`Batch Burst Messages (Wait Window)`) to combine consecutive rapid messages from a user into a single prompt, preventing duplicate AI calls and improving context comprehension.
* **Ultra-Fast AI Agent:** Uses **Groq Chat Model** paired with **Simple Memory** to maintain conversational context and act as a responsive sales representative.
* **Token Usage Tracking:** Automatically calculates and monitors LLM token consumption (`Track Token Usage`) for cost and performance auditing.
* **Structured Output Parsing:** Cleans and structures raw AI responses (`Parse & Clean AI Response`) into reliable JSON payloads for downstream routing.
* **Smart Intent Routing & Gates:**
  * **Route by Intent:** Categorizes interactions into **Bookings**, **Orders**, **Inquiries**, or **Cancellations**.
  * **Confirmation Gate (`Confirmed?`):** Distinguishes between *Confirmed Orders* and *Pending Orders* before logging.
* **Automated CRM / Google Sheets Logging:** Appends clean, standardized rows to Google Sheets (`Save to Google Sheet`) regardless of the intent branch taken.
* **Formatted Webhook Responses:** Structures the final reply (`Format Final Response`) and delivers it back to the user (`Send Response`).

---

## 🏗️ Workflow Architecture

```text
[Chat Interface] ──┐
                   ├──► [Batch Burst Messages] ──► [AI Sales Assistant] ──► [Track Token Usage]
[Webhook (POST)] ──┘                                 │              │
                                              (Groq Model)   (Simple Memory)
                                                                            │
┌───────────────────────────────────────────────────────────────────────────┘
▼
[Parse & Clean AI Response] ──► [Route by Intent]
                                   ├── 0 (Booking) ──────► [Prepare Booking Data] ─────────┐
                                   ├── 1 (Order) ────────► [Confirmed? (Gate)]             │
                                   │                         ├── True  ──► [Confirmed Order] ┼──► [Save to Google Sheet]
                                   │                         └── False ──► [Pending Order]   │              │
                                   ├── 2 (Inquiry) ──────► [Prepare Inquiry Data] ─────────┤              ▼
                                   └── 3 (Cancellation) ─► [Prepare Cancellation Data] ────┘    [Format Final Response]
                                                                                                          │
                                                                                                          ▼
                                                                                                   [Send Response]
```

---

## 🛠️ Prerequisites

Before importing and running this workflow, ensure you have:

1. **n8n Instance:** Self-hosted or n8n Cloud (v1.x+ recommended with LangChain/AI nodes enabled).
2. **Groq API Key:** Get a free or paid API key from the [Groq Console](https://console.groq.com/).
3. **Google Cloud / Sheets Credentials:** OAuth2 or Service Account credentials configured in n8n with access to Google Sheets.

---

## 🚀 Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/NeamulIslamFahim/AI-Sales-Assistant-Workflow.git
cd AI-Sales-Assistant-Workflow
```

### 2. Import into n8n
1. Open your n8n dashboard and create a **New Workflow**.
2. Click the **Menu (`...`)** in the top-right corner and select **Import from File**.
3. Select the workflow `.json` file from this repository.

### 3. Configure Credentials
* **Groq Chat Model:** Open the `Groq Chat Model` sub-node, click **Create New Credential**, and paste your Groq API Key.
* **Google Sheets:** Open the `Save to Google Sheet` node, connect your Google account, and select your target **Spreadsheet** and **Sheet Name**.

### 4. Prepare Your Google Sheet
Create a Google Sheet with column headers matching the mapped fields in your `Prepare * Data` nodes (for example):
| Timestamp | Session ID | Customer Name | Contact | Intent | Product / Service | Quantity / Details | Status | Tokens Used |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

### 5. Activate the Workflow
Toggle the workflow status to **Active** in the top-right corner of n8n.

---

## 📡 Webhook Usage

To connect an external frontend or messaging platform, send a `POST` request to the **Production URL** found in the `Receive Chat Message` webhook node:

```bash
curl -X POST https://your-n8n-domain.com/webhook/your-webhook-path \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "user_12345",
    "chatInput": "Hi, I would like to order 2 wireless headphones."
  }'
```

---

## 📂 Repository Structure

```text
AI-Sales-Assistant-Workflow/
├── workflow.json        # Exported n8n workflow configuration
├── nu8n.png             # Workflow architecture diagram
└── README.md            # Project documentation
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork this repository and submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👤 Author

**Neamul Islam Fahim**
* GitHub: [@NeamulIslamFahim](https://github.com/NeamulIslamFahim)
