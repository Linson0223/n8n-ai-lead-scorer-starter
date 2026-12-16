# n8n AI Lead Scorer (Free Starter Workflow)

A minimal, production-safe n8n workflow that receives an inbound form submission via Webhook, scores the lead (`1–10` + `HIGH/MEDIUM/LOW/SPAM`) using an LLM in JSON mode, and returns structured JSON.

Works with **OpenAI (`gpt-4o-mini`)** or the **free Google Gemini API (`gemini-4-hydrogen` / `gemini-3.5-flash-lite`)**.

---

## Quick Setup (3 Minutes)

1. Open n8n -> **Create Workflow** -> `...` -> **Import from File** -> select `starter-ai-lead-scorer.json`.
2. Open **`AI - Score Lead`**:
   - **OpenAI:** Connect your OpenAI credential.
   - **Free Gemini:**
     - URL: `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`
     - Authentication: `Generic Credential Type` -> `Header Auth` -> `Authorization: Bearer YOUR_GEMINI_KEY`
     - In JSON, replace `'gpt-4o-mini'` with `'gemini-4-hydrogen'` (or `'gemini-3.5-flash-lite'`).
3. Click **Execute** and test:
   ```bash
   curl -X POST http://localhost:5678/webhook-test/lead-starter \
     -H "Content-Type: application/json" \
     -d '{"name":"Alex","email":"alex@acme.io","message":"We need AI automation for our 12-person SaaS team, budget $5k."}'
   ```

---

## Want the Full Production Packs?

This free starter only scores the lead and returns JSON. If you want the complete, ready-to-deploy business systems with Google Sheets CRM logging, Slack alerts, auto-replies, FAQ support triage, receipt vision parsing, and daily/weekly digests:

| Pack | What's Included | Link |
|---|---|---|
| **AI Lead & Support Pack** | Lead Qualifier + Auto-Reply, Support Triage + FAQ Bot, Daily 9 AM Digest + Test Portal | [Get Pack ($29 launch)](https://linsonyang.gumroad.com/l/n8n-ai-lead-support) |
| **AI Invoice & Expense Pack** | Receipt Image/Text Vision Parser, Email Invoice Extractor, Weekly Spend Digest + Test Portal | [Get Pack ($29 launch)](https://linsonyang.gumroad.com/l/n8n-ai-invoice-expense) |
| **Complete 6-Workflow Bundle** | **Both packs (all 6 workflows) together** | [Get Bundle ($49)](https://linsonyang.gumroad.com/l/n8n-ai-business-bundle) |

---

## License

MIT License for `starter-ai-lead-scorer.json` — free to use and modify.
