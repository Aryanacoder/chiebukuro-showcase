# CHIEBUKURO: a company brain that runs inside the company

CHIEBUKURO (知恵袋, "bag of wisdom") is an AI workspace I designed and built for a Japanese industrial manufacturer. Staff ask questions in Japanese or English. It answers from the company's own manuals, drawings, reports and e-mails, and shows the exact pages it used. Everything, including every AI model, runs on one computer in the office. No question or document leaves the building.

This page explains what it does and how it came about. The code and data belong to a private project and are not here; all pictures are generic.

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

| When | Version | What it brought | What the next step changed |
|---|---|---|---|
| Oct 2025 | **Streamlit** prototype | Questions over company documents, with cloud and local models | Local models only |
| Jan 2026 | **Chainlit** app | Page images beside answers, Japanese/English, voice | Rules tuned to single questions were dropped for a general search. Word search got proper Japanese word splitting |
| May 2026 | **Windows product** (FastAPI + React) | Its own interface, delivered with a ready-made index | Reading documents (heavy, rare) and answering (light, constant) became two separate systems |
| Mid 2026 | **Offline appliance** on a small computer | Works without internet from a signed, read-only knowledge bundle | One central system for the whole company |
| Nov 2026 | **On-premises brain** on an NVIDIA DGX Spark | Accounts, forum, team chat, corrections by staff, versions of knowledge | In use and growing |

## How an answer is made

![From question to answer](docs/answer-flow.png)

## How documents become knowledge

![How documents become knowledge](docs/knowledge-pipeline.png)

## Decisions I would defend

**Three searches instead of one.** Meaning finds paraphrases and works across languages, word search finds exact terms, and a separate search finds part numbers, which embedding models blur together. A reranker then reads the best passages again. In the pilot (120 automatically written questions), the right page was in the first eight results for 88% of questions, against 76% with meaning alone and 60% with words alone.

**"Not found" is a valid answer.** If the best passage scores below a measured limit, the model gets no sources and must say that nothing was found.

**Reuse answers, but strictly.** Two questions about neighbouring model numbers looked 92% alike to the embedding model and have different answers. So a stored answer is reused only if every code and number matches too.

**Labels from AI are hints, not filters.** The sorter's product labels were right about two times in three. A strict filter would have hidden correct documents, so labels only raise a score.

**Publishing is one switch.** New knowledge is built beside the live version. If it is worse, one switch brings the old version back.

## What is still hard

- **Scale.** The pilot result did not carry over to the full archive, about 86 times larger and full of near-copies. Finding the exact page there is clearly harder, and it is the next thing to improve.
- **Measuring correctness.** Automatic questions test the search, not the truth of an answer. That needs experts' time.
- **One machine.** Eight models share one memory. I built modes that free memory for the job of the moment, but that is a compromise.

## Built with

Python, FastAPI, PostgreSQL, Qdrant, React, TypeScript, vLLM, Docker, Caddy. Open-weight models: Qwen (answers, vision, speech), BGE-M3 and BGE reranker (search), PaddleOCR-VL (scans).

## Related public work

- [text-anonymizer](https://github.com/Aryanacoder/text-anonymizer): the masking engine, open to everyone

---

© 2026. Text and diagrams may be read and linked, not reused without permission. The company is not named here on purpose.
