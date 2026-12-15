# Measurements and model policy

**English** · [Deutsch](measurements.de.md) · [Español](measurements.es.md) · [Français](measurements.fr.md) · [Русский](measurements.ru.md) · [Back to README](../README.md)

## Measurements

**Test bed: time to first word (15 December 2026)**

<p align="center"><img src="../bilder/first-word-test-runs.png" alt="Time to first word in 17 test runs" width="100%"></p>

*Method.* 17 test runs of the same scripted conversation of 14 messages in the user's writing style, including a thumbs-down after message 6 and a request that starts a web lookup. Each run worked on a copy of the memory. Measured is the time from sending a message to the first visible word in the chat client. Shown are messages 2 to 14 (n = 11 per run, plus the message right after the thumbs-down); the first message after start (about 8 to 10 s) is not included. Changes were made between runs, so the runs are a sequence of development steps, not repetitions. Language model: the smaller Qwen 4 version of the test bed on Strata, test system as below.

*Where the time goes* (run 15, messages 2 to 14):

| Step | Time |
| --- | --- |
| interrupting free time when the user types | below 0.1 to 1 s |
| all brain components together (reading, emotions, memory, gate, planner) | 0.13 to 0.4 s, of which the sentence model 0.12 to 0.38 s and the brain logic 12 to 15 ms |
| language model reads the new part of the conversation (about 900 to 1,300 tokens) | 1.9 to 2.3 s |
| language model writes the answer | 1 to 3 s (48 to 52 tokens/s) |
| checks (English, note, premature claims) | 1 to 4 ms |
| second attempt, only when a check fires (3 to 5 of 14 messages) | 3 to 5 s more |

The main causes of the earlier delays were, in order: the tool list was appended again to the free-time context on every interruption; the inference engine had too little room to keep earlier conversation states; the fixed start of the context was read again for every answer; the fact index recomputed stored entries; examples for affection were computed only on first use. All five are fixed. Still open: the first message after start, and the remaining reading time, which could be shortened further by keeping a saved state after every answer.

**Test bed: speaking (16 December 2026, first measurements)**

*Method.* Voice: Qwen3-TTS in a C++ implementation (Vulkan) on the graphics card of the test system. Real-time factor = compute time divided by the length of the audio produced; first sound = time from the text of a piece to its first audio samples. Full operation: two scripted spoken conversations of about 3 minutes each (synthetic voices), with language model, hearing and voice running at the same time. First measurements, not yet repeated.

| Measure | Result |
| --- | --- |
| voice, small model (0.6B), real-time factor | 0.11 (about 9 times faster than real time) |
| voice, larger model (1.7B), real-time factor | 0.15 |
| first sound of a piece | 0.04 s |
| voice on the processor instead (4 cores), real-time factor | 0.77 |
| first word in full operation (2 trials) | 11 to 23 s, not yet acceptable |

Cause of the slow first word, as far as measured: with voice, language model and hearing running together, graphics memory and main memory were full and the system swapped; the language model then read the start of the conversation at about 120 instead of 400 tokens/s. This is being worked on.

**Test system**

| Part | Specification |
| --- | --- |
| Processor | AMD Ryzen 5 7600 (6 cores) |
| Memory | 32 GB DDR5 |
| Graphics card | AMD Radeon RX 6700 XT, 12 GB |
| Storage | NVMe SSD, PCIe |
| Operating system | Linux |
| Inference engine | llama.cpp (Vulkan) for the results below; since 8 December 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), see the [progress log](../PROGRESS.md) |
| Language model | Qwen 4 35B-A3B, 4-bit quantised |

**Results**

| Metric | Qwen 4 35B-A3B | Previous model |
| --- | --- | --- |
| Generation speed, test program (model only) | 36 to 44 tokens/s | |
| Generation speed, test program with Strata and multi-token speculative decoding | 69 to 70 tokens/s | |
| Generation speed, complete Anima system in live chat | median 28.9 tokens/s (28 answers, 13.8 to 31.1) | median 8.3 tokens/s (16 answers, 6.6 to 10.9) |
| Time to first token, model loaded (test program) | 0.1 s | |
| Time to first token, complete Anima system in live chat | median 1.1 s (34 answers, 0.2 to 2.4 s) | median 0.7 s (29 answers) |
| First reply after start | 1.5 to 1.7 s | |
| Model load time | 3 s | |
| Return from idle time to conversation | pending | 1.8 s, before optimisation 21 s |

**Method.** Generation speed is the number of tokens written per second during an answer, measured in normal conversation mode without extended reasoning. "Model loaded" means the model is already in memory (warm start); "first reply after start" is the first answer after loading (cold start). Test program figures come from a standalone program that only loads the language model; each configuration was measured in several runs and the table gives the observed range. Figures for the complete system come from the log Anima writes for every answer in real conversations (Qwen 4: conversations of 6 December 2026; previous model: final test of 3 December 2026). Generation speed only counts answers of at least 20 tokens; time to first token only counts answers without a tool call. In the complete system, emotional steering, memory and other components run alongside; the gap to the test program is being investigated further.

**Emotion directions (Qwen 4)**

Each emotion direction is measured from example pairs: the same user message, answered once in that emotion and once neutrally or in the opposite way. The messages are written in the user's real writing style, and none of the behaviour examples names the emotion. For validation, the direction is computed from one half of the pairs and tested on the other half.

| Source of examples | Directions | Pairs per direction | Agreement of halves | Hits on unseen examples |
| --- | --- | --- | --- | --- |
| sentences with emotion words | 3 | 50 | 0.93 to 0.94 | 100 % |
| conversational behaviour, against a neutral answer | 6 | 12 | 0.19 to 0.90 | 83 to 100 % |
| conversational behaviour, against all other emotions or the opposite | 10 | 16 | 0.46 to 0.84 | 89 to 100 % |

Agreement of halves is the cosine similarity of the two partial directions (1 means the same direction). A hit means that, for a pair not used in the computation, the direction correctly separates the emotional answer from the comparison answer. For each emotion, the strongest steering at which answers stay clear and coherent is also searched in 17 steps; this level counts as 100 %. The detector for whether the user is responding to Anima recognised 12 of 12 and 14 of 14 test sentences without false alarms.

**Development history**

```mermaid
xychart-beta
    title "Generation speed in real conversation (tokens per second, median)"
    x-axis ["03.12. previous model", "04.12. Qwen 4, first integration", "06.12. Qwen 4, complete system"]
    y-axis "tokens/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Date | Step | Measured |
| --- | --- | --- |
| 30 Nov 2026 | prototype: core, emotion values, memory, chat page, test set of 25 questions | about 17 of 25 answers good |
| 1 Dec 2026 | source per memory, mood over several days, own thinking during pauses | implemented |
| 2 Dec 2026 | larger mixture-of-experts model, model parts from SSD and main memory | 6.5 to 8.2 tokens/s |
| 3 Dec 2026 | speed rework: reading along while the user types, 16 GB of model parts pinned in main memory | first token 0.6 to 0.7 s; 8.6 tokens/s; 16 GB cover 98 % of expert uses |
| 3 Dec 2026 | emotions as steering vectors directly in the thinking process, intensity scale | detection of attention 12 of 12 |
| 4 Dec 2026 | Qwen 4 35B-A3B, steering vectors for Qwen 4 added to llama.cpp, separate contexts for conversation and idle time | 36 to 44 tokens/s; return from idle time 1.8 s instead of 21 s; 19 emotion directions measured |
| 4 Dec 2026 | first integration of Qwen 4 into the complete system, ten everyday situations (for example ignored enthusiasm, praise, long silence) | median 25.1 tokens/s in conversation; stalls of up to 51 s before the first token found and fixed |
| 5 Dec 2026 | contribution to llama.cpp merged | |
| 6 Dec 2026 | separate context for self-correction, voice messages and read-aloud, memory with evidence, drive and attachment to the user | median 28.9 tokens/s and time to first token median 1.1 s in conversation; memory tool used in 4 of 51 answers before the memory rebuild; voice messages 8 of 8, memory 29 of 29 automated tests |
| 7 Dec 2026 | sleep mode: queue of unprocessed experiences, sleep cycles, dreams with source | calibrated on real data |
| 8 Dec 2026 | Strata inference engine; first brain-inspired components in the existing system | 69 to 70 tokens/s (test program); first token 0.2 to 0.9 s |
| 9 Dec 2026 | protective axes: a strong emotion no longer drowns out a question | less monologue, no empty answers in the overall test |
| 12 Dec 2026 | analysis of the model; small specialist models: English guard and learned head for looking things up | English guard 299 of 300 after about 5 words, no false alarms in 306 real answers |
| 13 to 14 Dec 2026 | analysis of the complete system; two-hemisphere concept; rebuild modelled on the brain in the test bed | two-hemisphere experiment 93 % instead of 58 %; more than 190 automated tests (230 on 15 Dec) |
| 15 Dec 2026 | 17 scripted test runs of the test bed; response time, language and honesty with tasks | first word mostly 2.0 to 3.3 s instead of 6 to 25 s; 230 automated tests |
| 16 Dec 2026 | test bed speaks: voice output piece by piece, connected to the sister project True Hearing | voice about 9 times faster than real time, first sound 0.04 s; first word in full operation still 11 to 23 s |

## Model policy

Anima is not tied to one model. When a better openly licensed model that runs on a home PC becomes available, the language component is replaced; memory and character are kept. The current model is Qwen 4 35B-A3B (Apache License 2.0).
