# Pehla Kadam Support Inbox Automation

First-pass WhatsApp support inbox automation built for the **BEEP Gen AI Tools & Automation** hiring task (*"Automate a support inbox"*). It classifies **200 incoming student support messages** (Hinglish and English) into **8 exact intents** and drafts policy-compliant replies for **10 selected messages** covering all 8 intents.

---

## Live Output
* **Google Sheet Output:** [BEEP Gen AI Task - Pehla Kadam Inbox](https://docs.google.com/spreadsheets/d/1PJfPZnvO4lLB672AXXKgRXffoLUOHBQgtSJ74Dq4LGA/edit?usp=sharing)

---

## Repository Contents
* **`automate_inbox.ipynb`** — Notebook running batched intent classification and policy-guided reply drafting using `gemini-3.1-flash-lite`.
* **`support_messages_200.csv`** — Input dataset of 200 student messages (`message_id`, `received_at`, `message`).
* **`reply_policy.txt`** — Official 8 intents and customer reply rules.
* **`pehla_kadam_output.csv`** — Generated output (`message_id`, `intent`, `draft_reply`).
* **`.gitignore`** — Keeps `.env`, notebook checkpoints, and cache files out of Git.

---

## Intent Distribution (200 Messages)

| Intent | Message Count |
| :--- | :---: |
| **`price_question`** | 34 |
| **`stop_messages`** | 33 |
| **`refund_request`** | 26 |
| **`login_issue`** | 25 |
| **`certificate_not_received`** | 24 |
| **`job_guarantee_question`** | 23 |
| **`payment_failed`** | 19 |
| **`course_access`** | 16 |
| **Total** | **200** |

---

## Setup & How to Run

1. **Install dependencies:**
   `pip install google-genai pydantic python-dotenv`
2. **Create a `.env` file in the root folder** (excluded from Git via `.gitignore`):
   `GEMINI_API_KEY=your_google_ai_studio_api_key`
3. **Run the workflow:**
   Open **`automate_inbox.ipynb`** in VS Code or Jupyter and run all cells to generate **`pehla_kadam_output.csv`**.

---

## Cost per 1,000 Messages

* **Prototype Run Cost:** **`₹0`** on the Google AI Studio free tier (`gemini-3.1-flash-lite`, 15 RPM limit; 200 messages batched at 20 per call = 10 classification calls + 10 reply calls).
* **Production Paid Estimate** (based on `gemini-3.1-flash-lite` pricing of **$0.25 / 1M input tokens** and **$1.50 / 1M output tokens**, at **~₹85/USD**):
  * **Dataset Averages:** **~10.72 tokens** per incoming student message and **~50.95 tokens** per drafted reply.
  * **Batched Intent Tagging (20 messages/call):** ~27.34 input tokens + 12.0 output tokens per message = **`$0.0248` (`~₹2.11`)** per 1,000 messages.
  * **Policy Reply Drafting:** ~362.72 input tokens + ~50.95 output tokens per reply = **`$0.0084` (`~₹0.71`)** for 50 replies (5% reply rate) or **`$0.1671` (`~₹14.20`)** for 1,000 replies (100% auto-draft rate).
  * **Total Cost per 1,000 Messages:** **`$0.0332` (`~₹2.82`)** at a 5% reply rate, or **`$0.1919` (`~₹16.31`)** at a 100% reply rate.

---

## What Broke, What Was Thrown Away & Honest Limits

* **Keyword rules failed on overlapping phrasing:** Early rule-based filters misclassified *"after certificate will companies call me"* as `certificate_not_received` instead of `job_guarantee_question`, and *"paisa kat gaya"* cases as `course_access` instead of `payment_failed`. Threw away keyword heuristics in favor of structured Pydantic LLM classification with explicit disambiguation rules.
* **Sequential single-message calls hit rate limits:** Sending 200 individual requests risked `429` throttling under the 15 RPM free-tier limit. Threw away 1-by-1 tagging and batched **20 messages per request** with `4.2s` pacing.
* **Local Python binary conflict:** A `pandas` C-extension import error on Python 3.13 interrupted an initial test; switched to Python's built-in `csv` module for zero-dependency reliability.
* **Honest Limitations:** Runs offline on a static CSV without live WhatsApp webhook integration, order database access, course watch-progress checks, or payment gateway lookups. Additionally, `reply_policy.txt` does not define technical troubleshooting steps for `login_issue` or `course_access`, and no confidence-threshold human escalation queue is implemented yet.
