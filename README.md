# 🗳️ ElectSmart India
### Your Election Education Companion

A single-page, interactive web application that educates Indian citizens about the election process — from local body elections to Lok Sabha — in a simple, non-partisan, and accessible way.

---

## ✨ Features

### 🗓 Interactive Election Timeline
- Visual, clickable timeline for **3 election types**:
  - Parliamentary Elections (Lok Sabha)
  - Legislative Assembly Elections (Vidhan Sabha)
  - Local Body Elections (Panchayat / Municipality)
- Each phase expands to show:
  - What happens in that phase
  - Responsible body (ECI / SEC / Returning Officer)
  - Key laws and constitutional articles
  - Typical duration
  - Real India examples (e.g., 2024 Lok Sabha data)

### 📋 Step-by-Step Voter Guide
- 6-step guided walkthrough for first-time and returning voters
- Covers: eligibility → registration → ID required → finding polling booth → inside the booth → post-voting
- Dropdown to switch between election types
- **Key Fact** callout boxes and ECI rule references on every step

### 💬 FAQ Chatbot (Gemini-powered)
- Conversational assistant powered by Google Gemini API
- Strictly non-partisan — never discusses specific parties or candidates
- Covers: ECI, EVM/VVPAT, MCC, nominations, RPA 1951, Constitutional Articles
- Maintains last 10 turns of conversation history
- Suggested questions to get started

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- A free Google Gemini API key from [aistudio.google.com](https://aistudio.google.com/apikey)

### Installation

```bash
# Clone the repository
git clone https://github.com/username/electsmart-india.git

# Navigate to folder
cd electsmart-india

# Open in browser
open index.html
# or just double-click index.html
```

No build tools. No npm. No dependencies. Just open and run.

---

## 🔑 Setting Up the Chatbot

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Click **"Create API key in new project"**
3. Copy the generated key
4. Open ElectSmart → go to **FAQ Chat** tab
5. Paste the key in the API key field → click **Connect**

> ⚠️ Your API key is never stored or sent anywhere other than Google's Gemini API directly from your browser.

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | Inline CSS (no framework) |
| Logic | Vanilla JavaScript |
| AI Chatbot | Google Gemini API (`gemini-1.5-flash`) |
| Fonts | Google Fonts (Playfair Display, DM Sans) |
| Hosting | Any static host (GitHub Pages, Netlify, Vercel) |

---

## 🎨 Design

- **Color Palette**: Indian tricolor — Saffron `#FF9933`, White `#FFFFFF`, Green `#138808`, Navy `#000080`
- **Typography**: Playfair Display (headings) + DM Sans (body)
- **Layout**: Mobile-responsive using CSS Flexbox/Grid
- **Tone**: Government-information, non-partisan, citizen-friendly

---

## 📚 Content Sources

All election process information is grounded in:
- [Election Commission of India](https://eci.gov.in) official guidelines
- Representation of the People Act, 1951
- Constitution of India (Articles 324–329, 83, 85, 170, 174, 243K, 243ZA)
- 2024 Lok Sabha General Election official data (ECI)
- State Election Commission guidelines

---

## 🗂️ Project Structure

```
electsmart-india/
│
└── index.html        # Entire app — HTML + CSS + JS in one file
└── README.md         # This file
```

---

## 🌐 Live Demo

**[https://exquisite-queijadas-eafacd.netlify.app/](https://exquisite-queijadas-eafacd.netlify.app/)**

Hosted on Netlify.

---

## ⚖️ Disclaimer

ElectSmart India is an **educational tool only**. It is:
- Strictly non-partisan — no party, candidate, or ideology is promoted
- Not affiliated with the Election Commission of India or any government body
- Not a substitute for official ECI communications

Always verify election information at [eci.gov.in](https://eci.gov.in) or [voters.eci.gov.in](https://voters.eci.gov.in).

---

*Built with ❤️ for Indian democracy*
