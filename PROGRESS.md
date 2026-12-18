# Progress log

**English** · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Back to README](README.md)

This page lists what is being worked on right now, which problems came up during development and how they were solved. Entries are dated and, where possible, backed by measurements. Status labels: *solved*, *in progress*, *open*.

Last updated: 16 December 2026

## Currently in progress

| Topic | State |
| --- | --- |
| Rebuild modelled on the brain in the test bed ([description](docs/brain-rebuild.md#rebuild-modelled-on-the-brain)) | all components built, 230 automated tests; 17 scripted test runs on 15 Dec (first word mostly 2.0 to 3.3 s); trials in real conversation under way |
| Emotion directions for the smaller model version in the test bed | pending |
| Hearing and speaking | connected in the test bed: start signal, who is speaking, tone of voice ([True Hearing](https://github.com/Lukas-Kotsivos/true-hearing)); voice about 9 times faster than real time; first word in full operation still 11 to 23 s |
| Measurement of the new emotion directions in the existing system (drive, attachment to the user, tiredness) | prepared |
| Sleep mode and looking things up before the first word: real conversation test | built, not yet tested |
| Voice messages with a real microphone | pending |
| Dreaming in the rebuild: REM-like phase with a slot for vision ([plan](docs/roadmap.md)) | researched and planned, not built |

## Problems and solutions

| Date | Problem | Solution | Result | Status |
| --- | --- | --- | --- | --- |
| 16 Dec 2026 | The test bed could only write; in full operation with voice and hearing the first word came after 11 to 23 s | voice output piece by piece (Qwen3-TTS, C++ on the graphics card), filler words, start signal and own-voice detection from True Hearing; memory use is being reduced | voice about 9 times faster than real time, first sound 0.04 s; first word in full operation still too slow | in progress |
| 15 Dec 2026 | Test bed: first word only after 6 to 25 s, single messages up to 39 s, in a scripted conversation of 14 messages | Reading stops as soon as the user types; the tool list is no longer appended again on every interruption of free time; the fixed start of the context stays in the inference engine's memory; the user's message comes before the internal note; the fact index uses stored fingerprints; affection examples computed at start | mostly 2.0 to 3.3 s (runs 15 to 17); all brain components together 0.13 to 0.4 s; [figure and method](docs/measurements.md#measurements) | solved |
| 15 Dec 2026 | Test bed: single English words and occasional foreign scripts in German answers | English slips and foreign scripts can no longer be chosen in conversation; English stays allowed for work tasks | speed unchanged (about 50 tokens/s) | solved for conversation |
| 15 Dec 2026 | Test bed: rough tone after being called out of free time | Annoyance after an interruption depends on how deeply she was absorbed, rising over up to 10 minutes | friendly tone in the following runs | solved |
| 15 Dec 2026 | Test bed: weather values invented while the lookup was still running; "let me check" without starting a lookup | While a requested task is running, numbers or "done" lead to rephrasing; such a promise now creates the task itself; a task without result is retried up to three times, then she says so | in the last run she reported the real weather on her own once the task was done | solved |
| 15 Dec 2026 | First message after start still takes about 8 to 10 s | | | open |
| 15 Dec 2026 | The check sometimes reports "no evidence" after a real result (unnecessary second attempt); messages from the work context still contain single English words | | | open |
| 14 Dec 2026 | First conversation test in the test bed: the smaller language model copied parts of the internal note word for word and invented details about the user from it; also single English words, dashes and a stock phrase after negative feedback | Note in a form that is never shown; rephrasing when an answer copies the note, repeats itself or slips into English; only the final answer is stored; claims are checked against the conversation history; invented details removed from memory | | solved; new test pending |
| 14 Dec 2026 | The test bed's language model accidentally ran on llama.cpp instead of Strata | switched to Strata; llama.cpp remains as fallback | 48 to 52 tokens/s | solved |
| 14 Dec 2026 | Answers in a typical AI tone instead of the way friends talk | Steering direction for a natural way of speaking from 40 measurement pairs (natural versus typical AI answer); the pairs never appear in the prompt | in the later layers 20 of 20 unseen pairs correct; medium strength shorter and more natural, high strengths drift off | solved |
| 14 Dec 2026 | Review of the test bed: many components not connected to each other, long-term value of decisions stayed at zero, planner oscillated | Components connected; long-term follow-up that learns how a behaviour worked out days later; planner bounded; overall state is saved | simulation over 365 days stable (planner drift 0.2 instead of 22.8), 74 MB memory | solved |
| 13 to 14 Dec 2026 | Analysis of the complete system: five separate emotion stores, an older reasoning path never called, cerebellum component predicted worse than a fixed guess | Rebuild modelled on the brain in the test bed, see [README](docs/brain-rebuild.md#rebuild-modelled-on-the-brain) | new cerebellum following Marr-Albus: mean error 0.17 instead of 0.27 on real data | in progress |
| 12 Dec 2026 | Confused and gloomy sentences after a new calibration of emotion strength | earlier calibration restored | test conversation clear, no word salad | solved |
| 12 Dec 2026 | Single English words in German answers. Analysis of the model: German words are on average 14 % quieter than English ones in the output layer; 81 % of the emotion steering acts in the late layers | Emotion steering limited in the late layers; small specialist model as English guard | English in 3 to 5 instead of 8 of 160 test answers; the guard detects 299 of 300 cases after about 5 words (previous rule 116 of 300), no false alarms in 306 real answers | solved |
| 12 Dec 2026 | Anima did not look things up when she should have and invented instead; the previous check missed 16 of 23 real cases | a small learned head decides before the first word whether a lookup is needed and starts it itself | saves 46 to 50 % of unnecessary lookups with at most 2 missed cases | solved; real conversation test pending |
| 12 Dec 2026 | After pauses Anima answered more slowly (sentence model 0.9 to 1.1 s instead of 0.3 to 0.6 s) | next free round starts immediately; the components are kept warm while idle; rest pauses remain | | solved; measurement pending |
| 9 Dec 2026 | With a strong emotion Anima did not respond to the question. Measurement: the mix of several affectionate emotions pointed 48 % against responding to the user | Components against responding, sentence flow and German removed from the emotion directions (protective axes) | less monologue, short questions answered directly, no empty answers | solved |
| 9 Dec 2026 | Test runs left traces in memory | every test run backs up all memory stores and restores them afterwards | | solved |

Earlier entries (2 to 8 December 2026): [archive](docs/progress-archive.md).

## Known limits of the current setup

- With the new inference engine, image input and small additional model weights are not available yet; the previous engine remains available as a switch for these.
- The error detection in chat that triggers self-correction is not yet calibrated on real conversations.
- In the test bed the contexts in the language model work one after another, not at the same time; a long task can make the conversation wait briefly.
- The meaning anchors for reading in the test bed have not yet been checked with the real sentence model.
