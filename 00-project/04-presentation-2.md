---
project_outline: "[[00-project/01-project-outline]]"
---

# PROJECT TITLE
Locally Running, Privacy-Oriented Speech Recognition and Structured Logging System

Author: Huseyin Samet Alakus  
Neptun: XQVC11  
Supervisor: Tamás STORCZ  
Project ID: 2026-ST-05

---

# Specification summary

* **Core Objective:** Design and validate an offline speech-to-structured-log pipeline enforcing strict data privacy.
* **Architectural Principle:** Privacy-by-design with zero persistent retention of intermediate audio or verbatim speech transcripts.
* **Key Deliverable:** Comprehensive technical specification (`02-specification.md`) detailing functional requirements, hardware limits, and evaluation methodologies.

---

# Main user journeys and requirements

```mermaid
flowchart LR
    A[Audio Input] -->|RAM| B[whisper.cpp]
    B -->|Text| C[Constrained SLM]
    C -->|Draft| D[Operator Review]
    D -->|Save| E[(SQLite)]
    D -->|Purge| F[Zero-Trace Wipe]
    F -.-> B
    F -.-> A
```

* **Operator Journey:** Ingest to RAM, review extracted draft, approve to SQLite.
* **Core Constraints:** 100% offline inference, JSON schema lock, zero-trace RAM wipe.

---

# Initial technical proposal
* **Local Speech Recognition:** `whisper.cpp` (Metal-accelerated on Apple Silicon) / `faster-whisper` for low-latency offline transcription.
* **Structured Extraction:** Local Small Language Models (e.g., Qwen2.5 / Llama-3.2 via `llama.cpp`) constrained by grammar/JSON schema.
* **Application Stack:** Python runtime with FastAPI backend for memory coordination and a lightweight local review web interface.
* **Storage & Privacy:** Persistent storage restricted strictly to approved SQLite/JSON records; memory zeroing applied to audio buffers.

---

# Semester-2 implementation plan
<!--@set-scale 100%-->
| Timeline | Focus | Key Deliverables |
| --- | --- | --- |
| **W1–4** | Local ASR | Volatile RAM buffer, WebRTC VAD, `whisper.cpp` |
| **W5–8** | Extraction & UI | JSON-constrained SLM, operator review workspace |
| **W9–11** | Verification | WER, RTF, RSS benchmarks & zero-trace validation |
| **W12–14** | Defense | Final documentation, telemetry report & defense |

---

# Open risks and next steps
* **Open Risks:**
  * **Accuracy vs. Latency:** Trade-off between tiny and small quantized models on technical vocabulary.
  * **Memory Sanitization:** Ensuring complete memory sanitization across managed language runtimes (Python GC vs. OS swap).
* **Next Steps:**
  * Begin repository code scaffolding for the volatile audio ingestion buffer.
  * Set up local synthetic conversation test suites for offline validation.
