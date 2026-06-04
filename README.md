# dify-faq-active-learning

A Dify chatbot workflow that implements an **Active Learning pipeline** for FAQ quality improvement.

The bot answers questions, scores its own confidence, and routes low-confidence responses to a human review queue — where a reviewer decides whether to promote the answer into the knowledge base.

---

## The core idea

Most FAQ bots are static: someone writes Q&A pairs, the bot retrieves them, done. Quality only improves when someone manually notices a bad answer.

This workflow closes the loop automatically:

```
User question
    │
    ▼
Classify question type (LLM)
    │
    ▼
Retrieve from knowledge base
    │
    ▼
Generate answer + self-score confidence (0–100)
    │
    ├── Score ≥ threshold ──► Answer user ──► Log to "high-score" sheet
    │
    └── Score < threshold ──► Answer user ──► Log to "low-score" sheet
                                                      │
                                              Human reviewer opens sheet
                                                      │
                                     ┌────────────────┴────────────────┐
                                     │                                 │
                               Promote to KB                    Discard
                               (knowledge improves)
```

The human only touches the **low-confidence cases** — not everything. This is the key efficiency gain.

---

## Why this is Active Learning

In ML terms:

| Step | Description |
|---|---|
| **Inference** | LLM answers the question |
| **Uncertainty estimation** | LLM self-scores confidence |
| **Selective annotation** | Only low-confidence outputs go to human review |
| **Knowledge update** | Approved answers are added to the knowledge base |

The self-scoring is approximate (LLM confidence ≠ true accuracy), but it's a practical proxy that reduced unnecessary human review volume in production.

---

## What's in the YAML

`workflow.yml` is a Dify Advanced Chat workflow exported as YAML. It can be imported directly into any Dify instance.

### Key nodes

| Node | Role |
|---|---|
| **Classifier** | LLM classifies the question into one of 5 business categories |
| **Knowledge retrieval** | Searches the FAQ knowledge base per category |
| **Answer + scoring** | LLM generates a response and outputs a `confidence_score` (0–100) |
| **Score router** | Conditional branch — high vs. low confidence path |
| **Google Sheets logger (×4)** | Logs timestamp, question, answer, score, category to separate sheets |

### Dependencies (Dify marketplace plugins)

- `langgenius/gemini` — LLM node (Gemini)
- `omluc/google_sheets` — Google Sheets write node

---

## How to use

### Import into Dify

1. Open your Dify workspace
2. **Studio → Create app → Import from YAML**
3. Upload `workflow.yml`
4. Connect your Gemini API key and Google Sheets plugin credentials

### Configure Google Sheets

The workflow writes to 4 sheets (high-score, low-score, per category). Set the `spreadsheet_id` and `sheet_name` parameters in each Sheets node after import.

### Threshold tuning

The confidence score threshold is set as a condition in the score router node. Adjust it based on your accuracy requirements (default: 70).

---

## Production results (reference)

| Metric | Value |
|---|---|
| Daily processed questions | ~370 |
| High-score (auto-answered) | ~240 / day |
| Low-score (human review queue) | ~130 / day |
| Time to fix a broken answer path | 6 hours (YAML re-import) |

The Active Learning loop surfaced a critical design flaw: auto-promoting high-score answers caused the knowledge base to grow to 2,500+ entries, degrading retrieval quality. The fix was separating auto-collection into a staging sheet — humans promote, not the bot.

---

## License

MIT
