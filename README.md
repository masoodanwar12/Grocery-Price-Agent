# 🛒 AI Grocery Price Comparison Agent — n8n Workflow

> **Ask about grocery prices in plain English. Get instant comparisons, cheapest options, shop locations and maps.**
> Powered by n8n + OpenAI + Google Sheets

---

## 💡 What It Does

| Feature | Description |
|--------|-------------|
| 💰 **Price Comparison** | Compares grocery prices across multiple shops |
| ✅ **Cheapest Finder** | Always shows the cheapest option automatically |
| 📍 **Shop Locations** | Returns address, phone, rating, and opening hours |
| 🗺️ **Map Links** | Google Maps + OpenStreetMap links for every shop |
| 🧾 **Budget Mode** | Optimizes shopping list within your budget |
| 🛒 **Shopping Lists** | Calculates total cost across multiple items |
| 📱 **Mobile Friendly** | Clean structured responses for any device |

---

## 🏗️ Architecture

```
Frontend / Chat UI
        │
        ▼
POST /webhook/grocery-agent
{ "chatInput": "cheapest rice?" }
        │
        ▼
AI Agent (GPT-4o-mini)
├── 📊 Google Sheet 1 → Price Data (AHMED SHOP)
│   └── Product | Shop | Price | Unit
└── 📍 Google Sheet 2 → Shop Locations
    └── Shop | Address | Phone | Rating | Maps | Hours
        │
        ▼
Respond to Webhook ✅
```

---

## 📁 Project Structure

```
grocery-price-agent/
├── README.md
├── workflow/
│   └── grocery-price-agent.json   ← Import this into n8n
└── .gitignore
```

---

## 🚀 Quick Start

### 1. Import Workflow into n8n

```
Open n8n → Workflows → Import from file
→ Select: workflow/grocery-price-agent.json
```

---

### 2. Connect Credentials

- ✅ **OpenAI API key** — for GPT-4o-mini
- ✅ **Google Sheets OAuth2** — to read price and location data

---

### 3. Set Up Google Sheets

Create a Google Sheet with **2 tabs:**

**Tab 1 — AHMED SHOP (Price Data)**

| Product | Shop | Price | Unit |
|---------|------|-------|------|
| Rice | Ahmed Shop | 280 | 1kg |
| Eggs | Ahmed Shop | 320 | dozen |

**Tab 2 — Shop Locations**

| Shop | Address | Area | City | Phone | Rating | Maps Link | Latitude | Longitude | Opening Hours | query_place_id |
|------|---------|------|------|-------|--------|-----------|----------|-----------|---------------|----------------|

---

### 4. Update Google Sheet ID

Replace in the workflow:
```
YOUR_GOOGLE_SHEET_ID → found in your Google Sheet URL
YOUR_SHEET_GID       → found in the sheet tab URL
```

---

### 5. Activate Webhook

Click **Publish** in n8n ✅

```
Webhook URL: https://YOUR_N8N/webhook/grocery-agent
```

---

## 📞 Webhook API

**Endpoint:** `POST /webhook/grocery-agent`

**Example Requests:**

```json
{ "chatInput": "What is the cheapest rice?" }
```
```json
{ "chatInput": "Compare egg prices across all shops" }
```
```json
{ "chatInput": "Where is Ahmed Shop located?" }
```
```json
{ "chatInput": "I have Rs 500 budget, what can I buy?" }
```

---

## 🤖 Agent Response Example

```
🥚 Eggs

- Ahmed Shop: Rs 320
- Fresh Mart: Rs 310
- City Store: Rs 295

✅ Cheapest: City Store — Rs 295

🏪 City Store
📍 Main Bazaar, Gulberg, Lahore
⭐ Rating: 4.2
📞 0300-1234567
🕐 8am - 10pm
🗺️ Google Maps: [link]
🌍 OpenStreetMap: [link]

🧾 Total: Rs 295
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| ⚙️ Workflow Automation | n8n |
| 🤖 AI Model | OpenAI GPT-4o-mini |
| 📊 Price Database | Google Sheets |
| 📍 Location Database | Google Sheets |
| 🗺️ Maps | Google Maps + OpenStreetMap |

---

## 🔐 Security Notes

```
✅ Google Sheet IDs replaced with placeholders
✅ Credential IDs removed
✅ No real API keys committed
```

---

## 📄 License

**MIT** — free to use and modify.
