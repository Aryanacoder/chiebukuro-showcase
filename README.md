# CHIEBUKURO: a company brain that runs inside the company

CHIEBUKURO (知恵袋, "bag of wisdom") is an AI workspace I designed and built for a Japanese industrial manufacturer. Staff ask questions in Japanese or English. It answers from the company's own manuals, drawings, reports and e-mails, and shows the exact pages it used. Everything, including every AI model, runs on one computer in the office. No question or document leaves the building.

It is **under active development**, in use by a first group of staff and planned to grow to the whole company. This page explains what it does, how each version grew out of its requirements, and what scaling it takes. The code and data belong to a private project and are not here; all pictures are generic.

![The whole system](docs/system-architecture.png)

## What it does

| | |
|---|---|
| **Ask** | Cited answers with the original page one click away. Voice input, reading aloud, photos of nameplates, uploaded files |
| **Work together** | Forum, team channels and direct messages, with the AI available in each |
| **Learn** | Administrators build new knowledge from sorted folders, test it, publish it, and can go back. Staff corrections join after approval |
| **Sort** | A separate tool sorts tens of thousands of old files by product and document type, with a second model checking a sample |
| **Protect** | An anonymizer hides names and contact details in documents before they are shared |
| **Go offline** | A signed copy of the knowledge, with customer names hidden, runs on a small computer without internet |
| **Operate** | Administrators switch models on and off, watch memory, and diagnose faults from the browser |

## How it got here

Five versions in 14 months. Each was built for a requirement and met a limit, and that limit shaped the next one.

| Version | Requirement | What I built | Limit it met | What I changed next |
|---|---|---|---|---|
| **Streamlit** prototype, Oct 2025 | Ask questions about company documents on an office PC | Document search with small local models (1.7B–4B), and a large cloud model for comparison | The PC ran only very small models; the cloud meant sending text outside | Local models only |
| **Chainlit** app, Jan 2026 | Show the page beside the answer; Japanese and English; voice | Page images, translation with a glossary, voice, a 1.5B model in 4 bits | So small a model needed many hand-written rules, which did not carry over to new documents | General search instead of rules, with proper Japanese word splitting |
| **Windows product**, May 2026 | Install it at a customer's, without cloud | Own interface (FastAPI + React), delivered with a finished index | Reading scans needs far more power than a customer's PC has | Reading (heavy, rare) and answering (light, constant) became two systems |
| **Offline appliance**, mid 2026 | Work with no internet at all | A GPU machine reads the documents once; a small computer answers from a signed, read-only bundle | The device's memory decides the model: 1.5B with 8 GB, 14B in 4 bits with 24 GB | One shared system for the whole company |
| **On-premises brain**, Nov 2026 | Accounts, forum, team chat, staff corrections, administration | The present system on one NVIDIA DGX Spark | Eight models share one memory, and the archive is many times larger than the pilot | Scaling, below |

## Why the models are small, and how it scales

The size of the models follows from the hardware. Two limits apply:

- **Memory: does it fit?** The DGX Spark has about 122 GB, shared by processor and GPU. Answers, search, re-ranking, scans, voice, speech, photos and file sorting together use about 114 GB. So answers come from a 14B model, photos from a 2B model, and modes switch the sorting model off when it is not needed.
- **Computing power: is it fast enough?** To write each token, the whole model is read from memory. I tried a 27B model: it fitted, but wrote only 8 tokens a second, 12.8 with speculative decoding.

| Stage | Hardware | What it allows |
|---|---|---|
| Now | One DGX Spark | About ten users. Sorting, reading scans and answering take turns |
| Next | Two | Sorting, scans, voice and photos move to the second. That frees about 67 GB for a larger answer model or more answers at once |
| Whole company | A GPU server, chosen after a load test | A larger model and many answers at once |

Every model is a separate service with its own address, so it can move to another machine without a change in the program. The answer model is a setting.

## How an answer is made

![From question to answer](docs/answer-flow.png)

## How documents become knowledge

![How documents become knowledge](docs/knowledge-pipeline.png)

## Decisions I would defend

**Three searches instead of one.** Meaning finds paraphrases and works across languages, word search finds exact terms, and a separate search finds part numbers, which embedding models blur together. A reranker then reads the best passages again.

**"Not found" is a valid answer.** If the best passage scores below a measured limit, the model gets no sources and must say that nothing was found.

**Reuse answers, but strictly.** Two questions about neighbouring model numbers looked 92% alike to the embedding model and have different answers. So a stored answer is reused only if every code and number matches too.

**Labels from AI are hints, not filters.** A strict filter would hide every document with a wrong label, so labels only raise a score.

**Publishing is one switch.** New knowledge is built beside the live version. If it is worse, one switch brings the old version back.

## What I am working on

- **Search at full size.** The archive is about 86 times larger than the pilot and full of near-copies, so finding the one right page is clearly harder. Search has to be tuned for that size.
- **More users at once.** The number of simultaneous answers is limited by memory and computing power. A load test comes before any new hardware.
- **Checking answers with experts.** Automatic questions test the search, not the truth of an answer.

## Built with

Python, FastAPI, PostgreSQL, Qdrant, React, TypeScript, vLLM, Docker, Caddy. Open-weight models: Qwen (answers, vision, speech), BGE-M3 and BGE reranker (search), PaddleOCR-VL (scans).

## Related public work

- [text-anonymizer](https://github.com/Aryanacoder/text-anonymizer): the masking engine, open to everyone

---

© 2026. Text and diagrams may be read and linked, not reused without permission. The company is not named here on purpose.
