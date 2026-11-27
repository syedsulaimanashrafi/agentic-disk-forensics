# Agentic Automation of Disk Image Forensics

**MSc Thesis · Cybersecurity Engineering · Politecnico di Torino**<br>
Supervisor: Prof. Andrea Atzeni

> 🚧 **Status:** thesis in progress. Source code will be published here after the thesis is submitted.
> This page describes the system and the evaluation design.

A **local, multi-agent RAG pipeline** that answers an investigator's questions about a Windows disk image, citing the evidence behind each answer. All inference runs locally on **Ollama**, so case data never leaves the analysis machine.

---

## Why

Disk forensics produces hundreds of thousands of artefacts, and turning them into answers is slow, manual work. LLMs can help, but in forensics an answer without traceable evidence is worthless, and a hallucinated one is dangerous. This project asks:

*Can a fully local agentic pipeline answer forensic questions with answers that are **grounded, cited, and verifiable**, and where exactly does it fail when it doesn't?*

## Architecture

```mermaid
flowchart LR
    A[Windows disk image] --> B[Autopsy importer<br/>+ 33 native parsers]
    B --> C[(Provenance-tracked<br/>evidence store<br/>~138k rows)]
    Q[Investigator question] --> D
    C --> D[RAG layer<br/>artefact routing · BM25<br/>coverage-first quotas]
    D --> E[Cited evidence packet]
    E --> F[LangGraph agents<br/>investigator · evidence · timeline<br/>IOC · narrative · report]
    F --> G{Verifier agents}
    G -- unsupported citation --> F
    G -- supported --> H[Cited answer / report]
```

| Layer | What it does |
|---|---|
| **Ingestion** | 33 native parsers (22 Registry, 11 artefact) plus an Autopsy importer, writing to a provenance-tracked evidence store. Every row traces back to its source artefact. |
| **Retrieval (RAG)** | Deterministic artefact routing, BM25 ranking, and coverage-first quotas under a fixed token budget build a cited evidence packet for each question. |
| **Agents** | A LangGraph multi-agent graph (investigator, evidence, timeline, IOC, narrative, report) reasons over the packet. |
| **Verification** | Verifier agents reject claims whose citations aren't supported by the evidence. |
| **Models** | Fully local inference on Ollama, comparing **Gemma 4** and **Llama 3.1**. |

## Evaluation

The evaluation was designed to measure *where* the pipeline loses information, not just whether the final answer is right:

- **Pre-registered** evaluation protocol
- **20 stage-separated metrics** covering ingestion, retrieval, reasoning and verification
- **Ablations** and **first-loss attribution** (the first stage where correct evidence is lost)
- **Held-out answer keys** and **blind human labelling** on 3 Windows disk images
- **Parser validation** against independent tools: 161/161 LNK records match LECmd and liblnk
- **Reproducibility:** replays reproduced 27/27 evidence packets

## Security & data handling

- No case data, disk images or extracted artefacts are, or will be, committed to this repository.
- Local-only inference keeps evidence off third-party APIs.
- Evidence provenance and citation verification reduce the risk of an LLM fabricating findings.

## Tech

`Python` · `LangGraph` · `LangChain` · `Ollama` · `Gemma 4` · `Llama 3.1` · `BM25` · `Autopsy` · Windows Registry / LNK forensics

---

*Author: [Syed Sulaiman Ashrafi](https://github.com/syedsulaimanashrafi)*
