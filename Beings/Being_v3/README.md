# Being_v3 (current being: v9)

Being_v3 is the third generation of the Being, and the line that is still in training. It was rebuilt in October 2026 around a smaller, modern model, a much larger library, and a staged training recipe. Nine numbered runs later, the current being is **v9**, finished on December 14, 2026.

Like every being in this repository, it was trained from scratch on one desktop GPU. No pretrained weights, no cloud.

---

## Why a smaller model

Being_v2 was a 409M-parameter model trained on a library of about 100M tokens. It took over a week per run on an 8 GB card, and it read the same books 15 to 22 times. The extra size mostly bought memorisation: verbatim fragments and stuck phrases.

So the v3 line went the other way: right-sized models (about 110M and 220M parameters), far more unique text, and each book read only a few times. A ~305M experiment in November (Being_v4) scored below a 100M v3 model, which confirmed the direction.

---

## v9 at a glance

| | |
|---|---|
| Parameters | 221.39M |
| Shape | 20 layers, 14 heads, 896-dim model, 3,584-dim feed-forward |
| Context | 2,048 tokens |
| Tokenizer | 16,000-entry byte-level BPE, trained on the corpus |
| Blocks | RoPE positions, QK-norm, ReLU² feed-forward, document masking |
| Optimiser | Muon on the block matrices, AdamW on embeddings and norms |
| Schedule | Warmup-stable-decay (WSD) |
| Library | 7,208 files, about 873M tokens (see [`Current_Corpus.md`](Current_Corpus.md)) |
| Tokens trained | 2.12B over four stages |
| Hardware | NVIDIA RTX 5070 Ti 16 GB, Linux Mint, about 34-37k tokens/s |
| Training time | about 17 hours in total |

---

## The recipe

v9 was trained in four stages, each resuming from the previous stage's final checkpoint.

1. **Basic Learning** (617 steps, 0.9 h). Simple English Wikipedia and TinyStories only, so the being learns plain sentences and simple facts first.
2. **The whole library** (to step 12,439, 11.4 h). Every category at a stable learning rate.
3. **Decay** (to step 14,239, 2.0 h). Learning rate decays while Philosophy is weighted up, and the being's own dialogue files are oversampled. Loss is taken on the being's replies only, never on the user's lines.
4. **Second decay** (to step 16,739, 2.5 h). The same mix again, with a fresh length curriculum (64 to 2,048 tokens).

The being's dialogue (the `Being` category: 37 files, about 248k tokens) is hand-written. It covers identity, memory, admitting what it doesn't know, using its library, and conversations between beings.

---

## How it's evaluated

Three tools run against every checkpoint:

- **Behaviour probe:** 51 situations, each with a good and a known-bad reply. The score is how often the being prefers the good one.
- **Knowledge probes:** 120 multiple-choice questions in four tiers, from words up to specific facts.
- **The evaluator** (new in December 2026): a second, larger local model (qwen3:8b through Ollama) interviews the being across six sections (small talk, memory, identity, following the thread, edge cases, free conversation), grades each from 1 to 5 with quoted evidence, and runs ten hard checks scored by code. Each evaluation is run three times and averaged.

---

## Results

| Being | Size | Behaviour | Evaluator | Hard checks |
|---|---|---|---|---|
| v7 (Dec 6) | 114M | 44/51 | (not run) | (not run) |
| v8 (Dec 8) | 214M | 42/51 | (not run) | (not run) |
| **v9 final (Dec 14)** | **221M** | **43/51** | **3.37 / 5** | **21/30** |

v9's best section is identity (4.0/5): it describes itself consistently as a small language model trained on a library of books, and doesn't claim to be human. It reliably recalls facts it was taught in the same conversation, declines things it can't do, and doesn't loop in free conversation.

Its weak spots are edge cases and memory. It fails 2 + 2 in all three runs, sometimes echoes nonsense back, and sometimes mixes the user's taught name into its own identity.

Full reports are in [`Evaluations/`](Evaluations), and a set of 39 fixed chat tests from stage 3 is in [`ChatTests/`](ChatTests).

---

## What's next

The main finding from v9 is that the v3 line has never had a dialogue-only fine-tuning stage. Zero was fine-tuned on about 24,000 dialogues. The v3 beings mix a few thousand dialogue examples into a library of books, so conversation is a tiny share of what they read.

The plan from here:

1. Clean the dialogue data and keep the being's maker and the person chatting as separate roles.
2. Harden the evaluator (reworded questions, five runs instead of three).
3. Grow the dialogue to 4,000-6,000 examples.
4. A supervised fine-tuning stage on v9, then a preference (DPO) stage.
5. Then grow the library further for v10.
