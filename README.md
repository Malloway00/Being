# Local Being

**AI built from scratch, on your own hardware, owned by whoever trains it.**

No pretrained weights. No inherited identity. No cloud. No company in the middle.

---

## The idea

A person should be able to build and own their own AI. On their own hardware, with their own corpus, trained from nothing. The model's character should come from what it has read, not from a system prompt written by a vendor. Its identity should be earned through training, not assigned at inference.

Most AI today is built by large companies and served to millions of users at once. A being made with this project is smaller, runs on its owner's own hardware, and is fully owned by them: its weights, its corpus and its conversations. What it's for is up to the person who makes it. It could be a personal companion, a tool, a character, something shared with others, or something else entirely.

---

## What this repository is

A **public research record**. Training logs, corpus lists, chat transcripts, evaluation reports and documentation from the development of specific beings. No runnable code, no installers. The engine is kept separate until it's ready for release.

If you want to see what small, from-scratch AI looks like in practice, how it's trained, and where it succeeds and fails, this is where the record lives.

---

## Where the project is now (December 2026)

| Being | When | Size | Notes |
|---|---|---|---|
| [Zero_v1](Beings/Zero_v1) | Spring 2026 | 217M | First being. Trained for under $10 CAD in electricity |
| [Zero_v2](Beings/Zero_v2) | Spring 2026 | 269M | Longer context (2,048 tokens) |
| [Being_v1](Beings/Being_v1) | May-June 2026 | 287M | 16k tokenizer, larger library |
| [Being_v3, v9](Beings/Being_v3) | December 2026 | 221M | **Current being.** ~873M-token library, 2.12B tokens trained in about 17 hours |

Every being here was trained from scratch on a single consumer GPU: an RTX 4060 (8 GB) until December 2026, an RTX 5070 Ti (16 GB) since. The full history is in [`CHANGELOG.md`](CHANGELOG.md).

---

## What the engine can do today

- **Train a being from nothing.** Presets run from about 20M parameters (trains in hours, small enough for modest hardware) to a few hundred million. Training is staged: simple text first, then the whole library, then a decay stage that focuses on the being's own dialogue.
- **Build it from any library.** Its tokenizer is trained on its own corpus. Books are sorted into categories that can be weighted up or down, so a being can be shaped around a single discipline or purpose.
- **Branch an existing being.** Training can resume from any saved checkpoint with new books or new dialogue, so one being can become the starting point for another.
- **Talk to it.** Chat with taught memory (`/teach`), notes the being can keep about the conversation, and a lookup into its own library.
- **Let beings talk to each other.** A chat room puts two beings in conversation, and stops them if they loop or echo.
- **Measure it.** A 51-situation behaviour probe, tiered knowledge probes, 39 fixed chat tests, and an evaluator: a second local model interviews the being and grades it with quoted evidence.
- **Run it all from a desktop app.** Train, chat, library, dialogue, evaluation, comparison and chat-room tabs.

---

## What's next

- A dialogue-only fine-tuning stage for the current being, then a preference (DPO) stage.
- A larger library and a new tokenizer for v10.
- Beings trained on more than text, such as audio and images. Still local, still owned.
- A public release of the engine.

---

## Why it matters

The usual options for personal AI are to run someone else's model through someone else's API, or to run large open-weight models that need hardware most people don't own.

A small being trained on a chosen library is limited, but it is limited in ways its owner chose. It knows what was in its corpus, it was shaped by the dialogue its owner wrote, and it runs on an ordinary desktop. Zero_v1 cost under $10 CAD in electricity to train, and the current being trains in under a day.

---

## Ownership model

When the engine is released publicly, the model will be Unity-style. The engine itself is closed-source, but everything a user creates with it (their beings, their corpus, their weights, their conversations) is theirs. No cloud storage, no telemetry, no account required. If you train a being on your machine, nobody else ever needs to see it.

This documentation repository is Apache 2.0 as of now. The engine itself, when released, will use a separate license appropriate to that distribution model.

---

## What this repository is not

- A runnable program. There is no code here yet.
- A benchmark project. Success is measured in conversation quality, not leaderboard scores.
- A commercial product. This is one person's research into a neglected corner of AI development.
