# Local-First AI Research

Technical reports and measurements on speech recognition, long-term memory, context trimming, and model routing for a voice assistant that runs completely on a single local computer, without cloud APIs.

**Author:** [Bar Mandalevy](https://orcid.org/0009-0005-1557-5338) · [Full Research Hub & PDFs](https://vortechpro.com/research/) · [VortechAI (Private Alpha)](https://ai.vortechpro.com) · [VortechPro](https://vortechpro.com/)

---

## Published Reports

### 1. MemBAR: Data Engineering for AI Memory — State-Aware Recall in Long-Term Conversational Systems
**[Read](https://vortechpro.com/research/membar/)** · **[PDF](https://vortechpro.com/research/membar/membar.pdf)** · **[DOI: 10.5281/zenodo.25801814](https://doi.org/10.5281/zenodo.25801814)** · All answers: [LongMemEval](https://vortechpro.com/research/membar/membar-longmemeval.pdf), [LoCoMo](https://vortechpro.com/research/membar/membar-locomo.pdf)

*I didn't start with a formula. I started with a question: if my dog dies, will my AI ask me if we're going for a walk?*

A complete long-term memory for a personal AI assistant. It writes short notes in the pauses of a talk, checks and merges them at night, knows what has changed and what is over, and brings up a memory by itself only when it fits. The paper is an 80-page build guide with every setting and every prompt.

| Public test | Right answers |
|---|---|
| LongMemEval (500 questions) | **96.2%** |
| LoCoMo (1,540 questions) | **91.6%** |

[![MemBAR on LongMemEval, compared with selected systems](https://vortechpro.com/research/membar/og.jpg?v=3)](https://vortechpro.com/research/membar/)

Language model in these two tests: Qwen 4 35B-A3B, hosted. The assistant itself runs locally every day. How the tests were run, and their limits, are in the paper.

### 2. RouterFunnel: Deciding Which Tool a Spoken Line Needs in the Pause Before the Answer
**[Read](https://vortechpro.com/research/routerfunnel/)** · **[PDF](https://vortechpro.com/research/routerfunnel/routerfunnel.pdf)** · **[DOI: 10.5281/zenodo.25797128](https://doi.org/10.5281/zenodo.25797128)**

A small router on the processor (~25 ms) decides in the pause of the speaker whether a line is only talk; the 35B chat model is asked only when the small one is not sure. On 364 lines of real use, both together chose right in 98.1%, the big model alone in 95.9%. A third small decision picks the source by meaning: an offline encyclopedia for facts that cannot change, the web for facts that can.

### 3. MemBARBER: Adaptive Trimming of Conversation Memory in the Background, With No Wait Between Turns
**[Read](https://vortechpro.com/research/membarber/)** · **[PDF](https://vortechpro.com/research/membarber/membarber.pdf)** · **[DOI: 10.5281/zenodo.25733349](https://doi.org/10.5281/zenodo.25733349)**

Shortens a long conversation only while the user or the assistant is speaking, on one graphics chip shared by the language model and the voice. The trim stops when the user pauses, continues in the next turn, and swaps in a finished copy, so the next answer does not wait for it.

### 4. Barakeet: Local Speech Recognition That Says Which Words to Doubt
**[Read](https://vortechpro.com/research/parakeet/)** · **[PDF](https://vortechpro.com/research/parakeet/barakeet.pdf)** · **[DOI: 10.5281/zenodo.25676168](https://doi.org/10.5281/zenodo.25676168)**

A small 6-hypothesis beam search on top of NVIDIA Parakeet TDT 0.6B v2 that marks uncertain words and lists alternatives (~25 ms), plus a benchmark warning on the default ONNX Runtime + Core ML split on Apple Silicon (0.23 s vs. 0.07 s).
