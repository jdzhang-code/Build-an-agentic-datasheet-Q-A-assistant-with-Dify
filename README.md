# Build a RAG Chatbot with Dify — Datasheet Q&A Assistant

An AI assistant that answers engineering questions about electronic component datasheets: LDOs, DC-DC converters, op amps, ADCs, MOSFETs, interface chips and more. It is built on [Dify](https://dify.ai/) and a small Python backend. Every answer is taken from the datasheet text and cites the page it came from.

This repository is my **development log**: dated notes from building, testing and tuning the system. It is written for anyone building a RAG chatbot over technical documents. The code, corpus, prompts and keys are not published here.

Send a message to jiandongzhang@gmail.com to request trial version link.

**Status (December 2026):**
- The library holds about 590 fine-processed and about 1,000 auto-processed datasheets, all downloaded from manufacturers' websites.
- A release was frozen on Dec 7, and go-live is planned for Dec 12.

---

## What the assistant can do

- **Spec lookup with sources.** Ask "What is the output noise of the TPS7A47?" and get:
  - the value with its min / typ / max;
  - the test conditions;
  - the datasheet page.
- **Part comparison and selection.**
  - Compare two or more parts side by side ("INA219 vs INA226?", "Which has lower dropout, LM2937 or LM7805?").
  - Pick parts for a requirement: the answer gives the conclusion first, then a short table of candidates.
- **Library-wide queries.** List, count, rank or filter a whole category ("List all LDOs with their input voltage", "Which op amp has the lowest noise?").
- **Redrawn datasheet curves.** More than 6,000 typical-performance charts (PSRR, efficiency, dropout, noise…) are digitized from the PDFs. On request, the assistant can:
  - redraw a chart;
  - read a value at any point on a curve;
  - export the data as CSV;
  - keep or hide curves, or zoom into an x-range;
  - overlay the same curve from another part.
- **Original page images.** When you ask for a block diagram, pinout, application circuit or package drawing, the assistant shows the original datasheet page. Charts that cannot be redrawn are shown the same way.
- **Design calculations** use values printed in the datasheet together with standard relations. Examples: feedback dividers, gain settings, junction temperature, conversion and power budgets. Each answer shows the formula, the inputs and the substitution.
- **In testing:** finding alternative parts within the library, and checking a whole bill of materials (BOM) in one request.
- **Honest "not found".** If the library does not cover a part or a value, the assistant says so instead of guessing.
- **Language.** Questions can be asked in English or Chinese, and the answer follows the question's language.

## How it works

```mermaid
flowchart LR
    A[Datasheet PDFs] --> B[Corpus processing]
    B -->|fine-processed| S[(Backend datasheet store)]
    B -->|auto-processed| S
    Q[User question] --> D[Chatflow: rewrite follow-ups, recognize parts, route]
    D -->|one part| W[Whole processed datasheet]
    D -->|several parts| C[Each datasheet trimmed to the question]
    D -->|catalog / calculation| K[Backend answers directly]
    D -->|no part named| R[Knowledge-base retrieval + rerank]
    S --> W
    S --> C
    W --> F[Answer model]
    C --> F
    R --> F
    F --> G[Backend checks and additions: numbers, plots, readings, page images]
    K --> G
    G --> H[Answer with sources]
```

- **Two-layer corpus.**
  - **Fine-processed.** The most-used parts are fine-processed:
    - tables are rewritten into self-contained spec sentences (part, parameter, min / typ / max, unit, conditions, page);
    - units are checked;
    - figures are digitized;
    - the results are reviewed by AI, with human spot checks.
  - **Auto-processed.** Other parts go through an automatic pipeline based on Docling, followed by rule-based cleanup (unit sanity checks, empty values, layout noise).
    - These parts get no redrawn curves; the original page image is shown instead.
    - Their answers carry a "not human-reviewed" note.
- **Whole datasheet instead of chunks.** Once the part is recognized, the model reads that part's whole processed datasheet, served by the backend. This replaced chunk retrieval for named parts because it was more accurate at about the same speed.
  - **Comparisons** read each part's datasheet trimmed to the question.
  - **Knowledge-base retrieval** (hybrid search with a reranker) is still used for questions that name no part, and as a fallback.
- **Chatflow.**
  - Follow-up questions are rewritten to stand alone.
  - Part names are recognized, including order codes, family names and aliases.
  - Each question is routed to a single-part, comparison, calculation, catalog or plot path.
- **Backend service.** A Python service on Google Cloud Run:
  - stores and serves the processed datasheets;
  - redraws curves, interpolates readings, exports CSV and edits plots;
  - runs the parts catalog and the alternative-part search;
  - serves original page images from cloud storage;
  - runs a number check that compares values in the answer against the corpus.
- **Streaming with checks.** Answers stream as they are written on routes where the backend does not rewrite the text. On those routes the backend only *appends* at the end: plots, readings, notices and any correction. Plot and curve-reading routes are not streamed.
- **Evaluation.**
  - Fixed regression question sets.
  - New question sets drafted from the corpus by AI and reviewed by a person (2,200 questions were run on Dec 8 alone).
  - Holdout sets that are run once and only graded.
  - Blind comparisons against general-purpose chat assistants.
  - A sealed acceptance set written from the PDFs by a person.

## Development log

| Date | Notes | Topics |
|---|---|---|
| Nov 13, 2026 | [Dify chunking and retrieval](2026-11-13-dify-chunking-and-retrieval.md) | How a knowledge base turns a PDF into answers, rerank, parent-child chunking, five configurations compared |
| Nov 14, 2026 | [Grading, retrieval and prompt tuning](2026-11-14-grading-retrieval-prompt-tuning.md) | Grading method, prompt evolution, retrieval tuning, reasoning-effort and model experiments |
| Nov 15, 2026 | [Freezing the config and delivery prep](2026-11-15-freeze-and-delivery-prep.md) | Final configuration, chatflow notes, web app and embed, document-update drills |
| Nov 26, 2026 | [Dev log](<Dev Log — Nov 26, 2026.md>) | Acceptance testing, auto-processed datasheets, page images, parts catalog |
| Nov 28, 2026 | [Learning notes](notes-2026-11-28.md) | Chart extraction and review, reliable plot editing, comparison with other AI assistants, embedding models |
| Dec 1–2, 2026 | [Learning notes](notes-2026-12-01-02.md) | Whole datasheet instead of retrieval, corpus cleanup, robust plot requests, chart recovery and review |
| Dec 3–8, 2026 | [Development notes](notes-2026-12-03-08.md) | Backend-served library, release freeze, speed work, model experiments, 2,200-question testing, corpus cleanup |
| Dec 6–8, 2026 | [Inference tuning notes](inference-tuning-2026-12-06-08.md) | Self-hosting open-weight models on rented GPUs: prefill vs decode, prefix caching, speculative decoding, a quality gate |

## Lessons learned so far

- **Change one thing at a time.** Several retrieval experiments were inconclusive until settings were varied one by one.
- **The corpus matters more than the prompt.**
  - Rewriting datasheet tables into complete spec sentences fixed more wrong answers than any prompt change.
  - This matters even more now that the model reads whole datasheets.
- **Check content, not just counts.** A cleanup step once passed a character-count check while shuffling the order of text fragments. Comparisons now use the full text.
- **Keep every list in sync.** The parts list in the app, the backend store and the catalog must change together. A stale list made the assistant call real parts "not in the library".
- **Know which version you are testing.** Twice, a large test run turned out to use the previous app package. Confirm the loaded version before every big run.
- **Set every model option explicitly.** A plugin default silently turned on hidden reasoning for one model, which added about 8 s to every answer.
- **Speed without skipping checks.** Streaming is only used where the backend appends at the end and never changes text the user has already seen.
- **Question writers are good corpus auditors.** The problems they noticed while writing test questions became cleanup rules for the whole corpus.

## Tech stack

Dify (chatflow and knowledge base) · OpenAI GPT-6 models · reranking model · Python backend on Google Cloud Run with Cloud Storage · Docling and PyMuPDF for PDF processing · matplotlib for redrawn plots · vLLM for self-hosting experiments

## Disclaimer

Datasheets and their contents belong to their manufacturers. This is an independent project, not affiliated with any semiconductor vendor. Always confirm critical values against the manufacturer's original datasheet.
