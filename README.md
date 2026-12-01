# Darb Fares and Refunds Assistant – SDAIA Academy

A bilingual (Arabic / English) customer service assistant for **Darb Transit** riders. It answers questions about fares, fare caps, concessions and refunds, checks trip status, decides refund eligibility **in Python**, and prepares complaint tickets after explicit confirmation.

**Case:** A — Fares and Refunds · **Course:** Developing Generative AI Solutions (AE-203), SDAIA Academy · **Author:** Afnan Aljohani

![Workflow](docs/images/workflow.png)

## Project Overview

Riders ask Darb about fares and refunds in free Arabic or English. The assistant answers from the official policies with citations, extracts the complaint into a structured form, decides refund eligibility with rules written in Python, and calls the official Darb services through tools. The model explains; the code decides.

## Features

- **RAG over official policies:** P01–P05, P12 and P13 (Arabic and English) are loaded section by section, embedded and stored in ChromaDB. Answers cite section IDs such as `[P03.1]`. The superseded P31 is never loaded or cited.
- **Structured output:** a Pydantic `Complaint` schema extracts `intent`, `category`, `route`, `date`, `refund_requested`, `ticket_requested`, `announced_24h` and `next_trip_minutes`. The schema has no eligibility field.
- **Refund rules in Python:** `check_refund_eligibility()` applies P03 (metro ≥ 15 min, bus ≥ 25 min, claim within 14 days, no refund if announced ≥ 24 h ahead) and P04 (cancelled trip and next departure > 30 min later). Missing data returns `None` (undecided) and the assistant asks for it. `refund_eligible` is added to the final structured result.
- **Function calling with the official backend:** `get_trip_status` wraps `darb.TripStatus().get()` and `create_ticket` wraps `darb.Tickets().create()` as LangChain tools. No new backend is built.
- **Agent:** a LangChain `create_agent` agent chooses between `search_policies` and `process_trip_request`. Ticket creation stays behind explicit confirmation (`confirm_ticket=True`) and is never triggered by the model.
- **Safety:** personal data is masked with `darb.mask_pii`, prompt-injection text is blocked with `darb.instruction_like`, and the API key is read from Colab Secrets.

## System Workflow

```
Rider question
   └─► safe_question()  — mask PII, block injection
         └─► extract_complaint()  — Pydantic structured output
               ├─ policy    ─► rag_answer()  — ChromaDB retrieval + cited answer (or abstain)
               ├─ status    ─► get_trip_status()  — official Darb service
               ├─ refund    ─► get_trip_status() ─► check_refund_eligibility()  (Python only)
               └─ complaint ─► … ─► create_ticket()  only after explicit confirmation
         └─► grounded answer with citations, in the rider's language
```

![Architecture](docs/images/architecture.png)

## Technologies Used

| Part | Tool |
|---|---|
| Notebook | Python, Google Colab |
| LLM | Groq — `openai/gpt-oss-20b` via `langchain-groq` |
| RAG | LangChain, ChromaDB, Hugging Face `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` |
| Structured output | Pydantic + `with_structured_output(method="function_calling")` |
| Tools / agent | LangChain `@tool`, `bind_tools`, `create_agent` |
| Official data | `labs/darb.py`, `labs/data/` from [SDAIAAcademy/ae-203](https://github.com/SDAIAAcademy/ae-203) |
| UI (optional) | Gradio |

## Setup and Run

1. Open `notebook/Darb_Fares_Refunds_Capstone.ipynb` in Google Colab.
2. Add your Groq key in **Colab Secrets** (key icon) with the name `GROQ_API_KEY` and enable notebook access. The key is never written in the notebook.
3. Run all cells in order. The notebook clones the official `ae-203` repository and imports `darb`.
4. The last section launches the Gradio chat interface (optional).

## Evaluation

- **Refund rules:** 15 manually labelled refund decisions (P03/P04, synthetic date 2026-11-15) checked against `check_refund_eligibility()`.
- **Golden dataset:** 13 cases with reference answers, expected behaviour and required citations — policy questions, abstention, prompt injection, missing information, trip status, refund decisions, tool failures (unknown route, date outside the service range) and PII masking.
- **Checks:** LLM-as-a-judge for meaning, Python checks for required citation IDs, no P31 citation and no leaked phone number.
- **Two runs:** retrieval `k=2` vs `k=4`. Results are saved to `evaluation_k2.csv`, `evaluation_k4.csv`, `evaluation_comparison.csv` and `runs.jsonl`.

| Metric | Run 1 (k=2) | Run 2 (k=4) |
|---|---|---|
| Python refund rule accuracy | _fill from notebook_ | _fill from notebook_ |
| Answer correctness | | |
| Behaviour accuracy | | |
| Required citation match | | |
| Overall pass rate | | |
| Evaluation errors | | |

**Change between runs:** retrieval depth `k` increased from 2 to 4 so that refund answers can retrieve all of P03.1–P03.3.

**Failed cases:** _list each failed case from the notebook and where the fault is (model, retrieval, rule or label)._

**Cost per 1,000 requests:** _fill from `cost_estimate.csv` (measured token use × Groq prices, with the date checked)._

## Repository Structure

```
darb-fares-refunds-assistant/
├── notebook/Darb_Fares_Refunds_Capstone.ipynb   the completed AE-203 notebook (Case A)
├── docs/images/                                   workflow and architecture diagrams
├── docs/slides/                                   presentation (PowerPoint and PDF)
├── README.md
└── LICENSE
```

The official Darb files (`labs/darb.py`, `labs/data/`) are cloned by the notebook from https://github.com/SDAIAAcademy/ae-203, keeping the original folder structure. Evaluation outputs (`evaluation_*.csv`, `refund_results.csv`, `runs.jsonl`, `cost_estimate.csv`) are written next to the notebook when it runs; add them to the repository after your run.

## Limitations

- The trip feed has route-day totals only, so eligibility is preliminary: it cannot see an individual trip, the exact announcement time or the gap to the next departure unless the rider states them.
- Each question is handled independently (no conversation memory); a ticket request must be repeated in full when confirming.
- The LLM judge is approximate and can vary between runs.
- Demo tickets are created in memory only.

## Future Improvements

- Add conversation memory and human-in-the-loop approval for ticket creation.
- Hybrid search (BM25 + embeddings) and a larger evaluation set (40+ cases).
- A FastAPI service with offline `pytest` tests, as in the official capstone starter.
- Per-request logging of tokens, latency and tool errors.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://sdaiaacademy.github.io/ae-203/).

SDAIA Academy on GitHub: https://github.com/SDAIAAcademy
