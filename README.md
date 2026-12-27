# Local-First AI Research

Technical reports and measurements on running speech recognition, long-term memory, context trimming, and model routing completely on a single local computer without cloud APIs.

**Author:** [Bar Mandalevy](https://orcid.org/0009-0005-1557-5338) · [Full Research Hub & PDFs](https://vortechpro.com/research/) · [VortechAI (Private Alpha)](https://ai.vortechpro.com) · [VortechPro](https://vortechpro.com/)

---

## Published Reports

### 1. Barakeet: Local Speech Recognition That Says Which Words to Doubt
A small 6-hypothesis beam search on top of NVIDIA Parakeet TDT 0.6B v2 that marks uncertain words and lists alternatives (~25 ms), plus a benchmark warning on the default ONNX Runtime + Core ML split on Apple Silicon (0.23 s vs. 0.07 s).
* **Read & PDF:** [https://vortechpro.com/research/parakeet/barakeet.pdf](https://vortechpro.com/research/parakeet/barakeet.pdf)
* **DOI:** [10.5281/zenodo.25676168](https://doi.org/10.5281/zenodo.25676168)

---

## In Progress
* **MemBARBER** — Concurrent context-window trimming while the user or assistant is speaking.
* **RouterFunnel** — Tiered routing from small, fast models up to a 35B local model.
* **MemBAR** — Self-updating long-term memory with proactive recall and overnight deduplication.
