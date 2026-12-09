# Build an agentic datasheet Q&A assistant with Dify

An AI assistant that answers engineering questions about electronic component datasheets: LDOs, DC-DC converters, op amps, ADCs, MOSFETs, interface chips and more. It is built on [Dify](https://dify.ai) with retrieval-augmented generation (RAG). Every answer is taken from the datasheet text and cites the page it came from.

This repository is my **development log**: dated notes from building, testing and tuning the system. It is written for anyone building a RAG chatbot over technical documents. The code, corpus, prompts and keys are not published here.

Send a message to jiandongzhang@gmail.com to request trial version link.

---

## What the assistant can do

- **Spec lookup with sources.** Ask "What is the output noise of the TPS7A47?" and get the value with its min / typ / max, the test conditions and the datasheet page.
- **Part comparison.** Compare two or more parts side by side ("INA219 vs INA226?", "Which has lower dropout, LM2937 or LM7805?").
- **Library-wide queries.** List, count, rank or filter a whole category ("List all LDOs with their input voltage", "Which op amp has the lowest noise?").
- **Redrawn datasheet curves.** Typical-performance plots (PSRR, efficiency, dropout, noise…) are extracted from the PDF's vector paths and redrawn on request. You can then download the data as CSV, keep or hide curves, zoom into an x-range, or overlay the same curve from another part.
- **Simple design calculations** for power ICs, such as junction temperature or feedback resistors, using only values printed in the datasheet.
- **Honest "not found".** If the library does not cover a part or a value, the assistant says so instead of guessing.

## How it works

```mermaid
flowchart LR
    A[Datasheet PDFs] --> B[Corpus processing]
    B -->|fine-processed| C[(Dify knowledge base)]
    B -->|auto-processed| C
    Q[User question] --> D[Chatflow: rewrite follow-ups, route the question]
    D --> E[Retrieval + rerank]
    C --> E
    E --> F[Answer model]
    F --> G[Plot / catalog service: redraw curves, check numbers]
    G --> H[Answer with sources]
```

- **Two-layer corpus.**
  - Most-used parts are **fine-processed**: tables are rewritten into self-contained spec sentences, units are checked, figures are digitized, and the results are reviewed by AI plus human spot checks.
  - Less common parts go through an **automatic pipeline** based on Docling. It is answer-only: no curves and no calculations. These answers carry a "not human-reviewed" note.
- **Knowledge base.** Parent-child chunking with hybrid retrieval and a reranker. Retrieval is filtered by the exact datasheet file when the question names a part.
- **Chatflow.** Follow-up questions are rewritten to stand alone. Each question is routed to one of four paths: single-part lookup, multi-part comparison, calculation, or a catalog query that a backend answers directly.
- **Backend service.** A small Python service handles curve redrawing, CSV export, plot editing, the parts catalog and a number check that compares values in the answer against the corpus.
- **Evaluation.** Fixed regression question sets, blind comparisons against general-purpose chat assistants, and a sealed acceptance set written from the PDFs by a person.

## Development log

| Date | Notes | Topics |
|---|---|---|
| Nov 13, 2026 | [Dify chunking and retrieval](2026-11-13-dify-chunking-and-retrieval.md) | How a knowledge base turns a PDF into answers, rerank, parent-child chunking, five configurations compared |
| Nov 14, 2026 | [Grading, retrieval and prompt tuning](2026-11-14-grading-retrieval-prompt-tuning.md) | Grading method, prompt evolution, retrieval tuning, reasoning-effort and model experiments |
| Nov 15, 2026 | [Freezing the config and delivery prep](2026-11-15-freeze-and-delivery-prep.md) | Final configuration, chatflow notes, web app and embed, document-update drills |
| Nov 26, 2026 | [Dev log](<Dev Log — Nov 26, 2026.md>) | Acceptance testing, auto-processed datasheets, page images, parts catalog |
| Nov 28, 2026 | [Learning notes](notes-2026-11-28.md) | Chart extraction and review, reliable plot editing, comparison with other AI assistants, embedding models |

## Lessons learned so far

- **Change one thing at a time.** Several retrieval experiments were inconclusive until settings were varied one by one.
- **The corpus matters more than the prompt.** Rewriting datasheet tables into complete spec sentences (part, parameter, min / typ / max, unit, conditions, page) fixed more wrong answers than any prompt change.
- **Check content, not just counts.** A cleanup step once passed a character-count check while shuffling the order of text fragments. Comparisons now use the full text.
- **Keep every list in sync.** The parts list in the app, the knowledge base and the backend catalog must change together. A stale list made the assistant call real parts "not in the library".
- **Accuracy before speed.** Streaming the answer would feel faster, but it would show text before the numbers are checked, so it is not used.

## Tech stack

Dify (chatflow and knowledge base) · OpenAI GPT-6 models · reranking model · Python backend on Google Cloud Run · Docling and PyMuPDF for PDF processing · matplotlib for redrawn plots

## Disclaimer

Datasheets and their contents belong to their manufacturers. This is an independent project, not affiliated with any semiconductor vendor. Always confirm critical values against the manufacturer's original datasheet.
