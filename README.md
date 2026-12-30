# Local-First AI Research

Technical reports and measurements on running speech recognition, long-term memory, context trimming, and model routing completely on a single local computer without cloud APIs.

**Author:** [Bar Mandalevy](https://orcid.org/0009-0005-1557-5338) · [Full Research Hub & PDFs](https://vortechpro.com/research/) · [VortechAI (Private Alpha)](https://ai.vortechpro.com) · [VortechPro](https://vortechpro.com/)

---

## Published Reports

### 1. Barakeet: Local Speech Recognition That Says Which Words to Doubt
A small 6-hypothesis beam search on top of NVIDIA Parakeet TDT 0.6B v2 that marks uncertain words and lists alternatives (~25 ms), plus a benchmark warning on the default ONNX Runtime + Core ML split on Apple Silicon (0.23 s vs. 0.07 s).
* **Read & PDF:** [https://vortechpro.com/research/parakeet/](https://vortechpro.com/research/parakeet/)
* **DOI:** [10.5281/zenodo.25676168](https://doi.org/10.5281/zenodo.25676168)

### 2. MemBARBER: Adaptive Trimming of Conversation Memory in the Background, With No Wait Between Turns
Shortens a long conversation only while the user or the assistant is speaking, on one graphics chip shared by the language model and the voice. The trim stops when the user pauses, continues in the next turn, and swaps in a finished copy, so the next answer does not wait for it.
* **Read & PDF:** [https://vortechpro.com/research/membarber/](https://vortechpro.com/research/membarber/)
* **DOI:** [10.5281/zenodo.25733349](https://doi.org/10.5281/zenodo.25733349)

### 3. RouterFunnel: Deciding Which Tool a Spoken Line Needs in the Pause Before the Answer
A small router on the processor (~25 ms) decides in the pause of the speaker whether a line is only talk; the 35B chat model is asked only when the small one is not sure. On 364 lines of real use, both together chose right in 98.1%, the big model alone in 95.9%. A third small decision picks the source by meaning: an offline encyclopedia for facts that cannot change, the web for facts that can.
* **Read & PDF:** [https://vortechpro.com/research/routerfunnel/](https://vortechpro.com/research/routerfunnel/)
* **DOI:** [10.5281/zenodo.25797128](https://doi.org/10.5281/zenodo.25797128)

---

## In Progress
* **MemBAR** — Self-updating long-term memory with proactive recall and overnight deduplication.
