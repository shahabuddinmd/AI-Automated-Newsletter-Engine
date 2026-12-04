# 📩 AI-Automated Newsletter & Job Alert Engine (n8n)

An intelligent, full-lifecycle email automation and newsletter engine built with **n8n**, **Google Gemini AI**, **SerpApi**, **Gmail**, and **Google Sheets**. It handles subscriber verification, automated curation of personalized job alerts, weekly re-engagement campaigns, and instant Telegram admin notifications.

## ✨ Key Features
- **Real-Time Email Validation:** Verifies new subscriber emails via MX-record API checks before adding them to the mailing list.
- **AI-Curated Daily Digests:** Uses Google Gemini and SerpApi to search live listings based on each subscriber's preferences and formats clean HTML emails.
- **Automated Lifecycle Management:** Handles signups, duplicate checks, unsubscribes, and weekly re-engagement reminders for non-subscribed users.
- **Admin Telemetry:** Sends instant status reports to an admin Telegram channel after daily and weekly dispatches complete.

## ⚙️ Workflow Architecture
1. **Webhook Triggers:** Captures subscription, unsubscription, and user signup events from any frontend form.
2. **Validation & Deduplication:** Checks existing Google Sheets records and validates email deliverability.
3. **AI Research & Formatting Agent:** Queries live search results via SerpApi and generates styled HTML newsletter digests.
4. **Scheduled Dispatch Loops:** Iterates through subscriber segments to send personalized emails via Gmail.

## 🛠️ Tech Stack
- **Automation Engine:** n8n
- **LLM & Content Generation:** Google Gemini API
- **Search & Discovery:** SerpApi (Google Search)
- **Email & Notifications:** Gmail API & Telegram Bot API
- **Database:** Google Sheets API

## 🚀 Quick Setup
1. Import `automated-newsletter-engine.json` into your **n8n** instance.
2. Create a Google Sheet with tabs: `all`, `subscriber`, `unsubscriber`, and `sign in record`.
3. Connect your **Google Gemini**, **SerpApi**, **Gmail**, **Google Sheets**, and **Telegram** credentials.
4. Configure your email validation API key and activate the triggers.

---

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)

