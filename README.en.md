# rotoscope-llm

**A study record: how LLMs work, from the basics to today's frontier models.**
This is not a library or a framework. There is nothing to install; each finished stage adds one essay plus the code and proofs it relies on. The essays are written in Korean.

[한국어](README.md)

## What this covers

One goal: **to explain, A to Z, how today's frontier models work — starting from the mathematical definitions.** Attention, modern architectures, inference engines, agent harnesses, evaluation, retrieval, pretraining, fine-tuning, reinforcement learning and interpretability, in one unbroken line. Every idea is checked by writing a small implementation or by working it out by hand.

## The A to Z map

Nine areas, in order. Each stage produces one public essay. Math notes come before each stage.

| Area | Stages | What is learned | Essay | Status |
| --- | --- | --- | --- | --- |
| 1 Basics — math | M | softmax, KL, SVD, quantization error — from definition to proof | Not using X without a proof | Not started |
| 2 Basics — attention | S1 | What attention computes; why long contexts are slow | Attention on paper | Not started |
| 3 Basics — one GPT | S2a | Why every line of a transformer block exists; what samplers change | Writing GPT-2 and matching HF | Not started |
| 4 Basics — Llama parts | S2b | Tokenizer, chat template, RoPE, GQA, KV cache in real model files | Reading tokenizers and chat templates as token ids | Not started |
| 5 Current architectures | S3 | MoE, hybrid layers, 4-bit originals — model cards as arithmetic | Reading a model card in four steps | Not started |
| 6 Running — GPU, engine, local | S4a · S4b · S4c | Where speed comes from; what an engine does; what fits on my machine | Why my Mac gets the tok/s it gets · A small engine · Choosing a quantization on a 16GB Mac | Not started |
| 7 Using — harness, eval, retrieval | S5a · S5b · S5c · C1 | How agents call tools; whether a score gap is real; why RAG still errs | A 200-line coding agent · Paired bootstrap · BM25 vs dense vs RRF · The life of one token | Not started |
| 8 Making — training | S6 · S7a · S7b · C2 | What pretraining, SFT, DPO, RLVR and reasoning models optimize | Scaling laws with small models · Deriving and running DPO · Small GRPO and its variants · Debugging a model I trained | Not started |
| 9 Looking inside — interpretability | S8a · S8b | Representations, circuits, directions; where knowledge lives; when to trust results | The math, measurement and defense of direction removal · SAE, ROME and unlearning on a small model | Not started |

## How each essay is built

Purpose → Procedure → Observation (actual output) → Conclusion → Limitations ([template](essays/_template.md)). **Results that were not actually run are never written.**

## Proof ledger

Every mathematical fact the essays rely on is listed in the [proof ledger](proofs/ledger.md) as *proved here*, *cited* or *not yet*. Current counts: 0 · 0 · 0.

## Reading order

Pick an area on the map, read its essay from the [essay index](essays/README.md), run the [code](code/README.md), and check the [ledger](proofs/ledger.md) for the math.

## How I studied

- **The curriculum and study notes were written by an AI tutor (Claude).** They are not published here.
- **The learner ran everything and wrote every essay in this repository.** The tutor only reviews and asks questions.
- **Rigor:** unproved facts stay marked as *cited* or *not yet*; unrun results are not written; a stage counts as done only after passing hidden-input grading.

## Deliberately not published

Book text (short attributed quotes only); modified model weights; ready-to-run ablation script bundles (refusal-removal essays cover method, measurement and defense only); personal paths, device details and secrets.

## Environment

Mostly a single 16GB Apple-silicon Mac with roughly 1B-parameter models; rented cloud GPUs only for long training runs. Python environments are pinned per stage with uv.

## License

Code under `code/`: [MIT](LICENSE). Everything else (essays, proofs, figures, tables): [CC BY-NC-SA 4.0](LICENSE-CONTENT.md).
