# Progress log

**English** · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Back to README](README.md)

This page lists what is being worked on right now, which problems came up during development and how they were solved. Entries are dated and, where possible, backed by measurements. Status labels: *solved*, *in progress*, *open*.

Last updated: 25 December 2026

## Currently in progress

| Topic | State |
| --- | --- |
| Rebuild as a model of the whole brain ([description](docs/brain-rebuild.md)) | 607 of 612 building blocks compute, all sections of the brain included; the whole brain reads and replies; 1,013 of 1,015 automated tests pass |
| Next steps | understanding speech, a voice of its own, the speech centre, faster seeing; see the [roadmap](docs/roadmap.md) |
| [Second Sight](https://github.com/Lukas-Kotsivos/second-sight) | computing: windows in the visual field, sound at the inner ear |
| [Telepathy](https://github.com/Lukas-Kotsivos/telepathy) | set up, switched off |
| Earlier system and first test bed | earlier entries below and in the [archive](docs/progress-archive.md) |

## Problems and solutions

| Date | Problem | Solution | Result | Status |
| --- | --- | --- | --- | --- |
| 25 Dec 2026 | Messages with “not” were often understood as the opposite: “I don’t think that is good” counted as joy | a negated word now counts as negated when the meaning is formed; 53 new example sentences | 37 instead of 15 of 46 unpractised sentences interpreted correctly; 9 of 10 messages in the whole brain | solved |
| 25 Dec 2026 | Hearing learned speech sounds much worse than a simple sound analysis with the same training | measured station by station: right behind the auditory nerve, a louder tone could be reported weaker than a quieter one; fixed | 89 instead of 72 of 100 parts of the sound image arrive at sound recognition; after learning anew, 63 instead of 52 of 100 sound moments are right | in progress |
| 20 Dec 2026 | Real conduction delays made 19 tests fail, because their time windows still assumed connections without delay | time windows adjusted so that the total times measured in humans still hold; in the frontal lobe, a plan now counts from the moment it arrives, not from when it was sent | all 549 tests pass; a cue now takes 134 ms to call up a memory | solved |
| 20 Dec 2026 | A whole word could not be read in a single glance | not a fault: letters crowd each other in the visual field, as in humans (Bouma 1970); Anima reads letter by letter with small jumps of the gaze | behaves like the model | solved |
| 20 Dec 2026 | Letters learned from clean templates were not recognised through the visual pathway, because a stroke arrives there as two edges | letters are now learned through Anima's own eye | 13 of 16 letters recognised | in progress |
| 20 Dec 2026 | 18 strong connections known from human fibre maps were missing from the network | added from a fibre map of 1,065 people (Rosen and Halgren 2021) |  | solved |
| 20 Dec 2026 | Since the real delays, two values of the visual cortex miss the plan: orientation tuning 30.3 instead of at most 30 degrees, colour blobs respond to a black-and-white grating with 0.43 instead of below 0.3 |  | the difference from colour (above 0.5) remains clear | open |
| 19 Dec 2026 | Strong feedback in the visual pathway drove the maps into saturation and destroyed the form pattern | feedback limited to at most 1.3 times, as measured in the visual cortex (McAdams and Maunsell 1999) | form patterns stable | solved |
| 19 Dec 2026 | Combined building blocks (one block for the whole amygdala, one for memory) duplicated nuclei that the brain does not have as a separate part | removed; connections now go to the individual nuclei, and memory is recalled through the hippocampal chain | closer to the brain | solved |
| 20 Dec 2026 | Real conduction delays made 19 tests fail, because their time windows still assumed connections without delay | time windows adjusted so that the total times measured in humans still hold; in the frontal lobe, a plan now counts from the moment it arrives, not from when it was sent | all 549 tests pass; a cue now takes 134 ms to call up a memory | solved |
| 20 Dec 2026 | A whole word could not be read in a single glance | not a fault: letters crowd each other in the visual field, as in humans (Bouma 1970); Anima reads letter by letter with small jumps of the gaze | behaves like the model | solved |
| 20 Dec 2026 | Letters learned from clean templates were not recognised through the visual pathway, because a stroke arrives there as two edges | letters are now learned through Anima's own eye | 13 of 16 letters recognised | in progress |
| 20 Dec 2026 | 18 strong connections known from human fibre maps were missing from the network | added from a fibre map of 1,065 people (Rosen and Halgren 2021) |  | solved |
| 20 Dec 2026 | Since the real delays, two values of the visual cortex miss the plan: orientation tuning 30.3 instead of at most 30 degrees, colour blobs respond to a black-and-white grating with 0.43 instead of below 0.3 |  | the difference from colour (above 0.5) remains clear | open |
| 19 Dec 2026 | Strong feedback in the visual pathway drove the maps into saturation and destroyed the form pattern | feedback limited to at most 1.3 times, as measured in the visual cortex (McAdams and Maunsell 1999) | form patterns stable | solved |
| 19 Dec 2026 | Combined building blocks (one block for the whole amygdala, one for memory) duplicated nuclei that the brain does not have as a separate part | removed; connections now go to the individual nuclei, and memory is recalled through the hippocampal chain | closer to the brain | solved |
| 16 Dec 2026 | The test bed could only write; in full operation with voice and hearing the first word came after 11 to 23 s | voice output piece by piece (Qwen3-TTS, C++ on the graphics card), filler words, start signal and own-voice detection from True Hearing; memory use is being reduced | voice about 9 times faster than real time, first sound 0.04 s; first word in full operation still too slow | in progress |
| 15 Dec 2026 | Test bed: first word only after 6 to 25 s, single messages up to 39 s, in a scripted conversation of 14 messages | Reading stops as soon as the user types; the tool list is no longer appended again on every interruption of free time; the fixed start of the context stays in the inference engine's memory; the user's message comes before the internal note; the fact index uses stored fingerprints; affection examples computed at start | mostly 2.0 to 3.3 s (runs 15 to 17); all brain components together 0.13 to 0.4 s; [figure and method](docs/measurements.md#measurements) | solved |
| 15 Dec 2026 | Test bed: single English words and occasional foreign scripts in German answers | English slips and foreign scripts can no longer be chosen in conversation; English stays allowed for work tasks | speed unchanged (about 50 tokens/s) | solved for conversation |
| 15 Dec 2026 | Test bed: rough tone after being called out of free time | Annoyance after an interruption depends on how deeply Anima was absorbed, rising over up to 10 minutes | friendly tone in the following runs | solved |
| 15 Dec 2026 | Test bed: weather values invented while the lookup was still running; "let me check" without starting a lookup | While a requested task is running, numbers or "done" lead to rephrasing; such a promise now creates the task itself; a task without result is retried up to three times, then Anima says so | in the last run Anima reported the real weather unprompted once the task was done | solved |
| 15 Dec 2026 | First message after start still takes about 8 to 10 s | | | open |
| 15 Dec 2026 | The check sometimes reports "no evidence" after a real result (unnecessary second attempt); messages from the work context still contain single English words | | | open |
| 14 Dec 2026 | First conversation test in the test bed: the smaller language model copied parts of the internal note word for word and invented details about the user from it; also single English words, dashes and a stock phrase after negative feedback | Note in a form that is never shown; rephrasing when an answer copies the note, repeats itself or slips into English; only the final answer is stored; claims are checked against the conversation history; invented details removed from memory | | solved; new test pending |
| 14 Dec 2026 | The test bed's language model accidentally ran on llama.cpp instead of Strata | switched to Strata; llama.cpp remains as fallback | 48 to 52 tokens/s | solved |
| 14 Dec 2026 | Answers in a typical AI tone instead of the way friends talk | Steering direction for a natural way of speaking from 40 measurement pairs (natural versus typical AI answer); the pairs never appear in the prompt | in the later layers 20 of 20 unseen pairs correct; medium strength shorter and more natural, high strengths drift off | solved |
| 14 Dec 2026 | Review of the test bed: many components not connected to each other, long-term value of decisions stayed at zero, planner oscillated | Components connected; long-term follow-up that learns how a behaviour worked out days later; planner bounded; overall state is saved | simulation over 365 days stable (planner drift 0.2 instead of 22.8), 74 MB memory | solved |
| 13 to 14 Dec 2026 | Analysis of the complete system: five separate emotion stores, an older reasoning path never called, cerebellum component predicted worse than a fixed guess | Rebuild modelled on the brain in the test bed, see [README](docs/brain-rebuild.md#rebuild-modelled-on-the-brain) | new cerebellum following Marr-Albus: mean error 0.17 instead of 0.27 on real data | in progress |
| 12 Dec 2026 | Confused and gloomy sentences after a new calibration of emotion strength | earlier calibration restored | test conversation clear, no word salad | solved |
| 12 Dec 2026 | Single English words in German answers. Analysis of the model: German words are on average 14 % quieter than English ones in the output layer; 81 % of the emotion steering acts in the late layers | Emotion steering limited in the late layers; small specialist model as English guard | English in 3 to 5 instead of 8 of 160 test answers; the guard detects 299 of 300 cases after about 5 words (previous rule 116 of 300), no false alarms in 306 real answers | solved |
| 12 Dec 2026 | Anima did not look things up when necessary and invented instead; the previous check missed 16 of 23 real cases | a small learned head decides before the first word whether a lookup is needed and starts it itself | saves 46 to 50 % of unnecessary lookups with at most 2 missed cases | solved; real conversation test pending |
| 12 Dec 2026 | After pauses Anima answered more slowly (sentence model 0.9 to 1.1 s instead of 0.3 to 0.6 s) | next free round starts immediately; the components are kept warm while idle; rest pauses remain | | solved; measurement pending |
| 9 Dec 2026 | With a strong emotion Anima did not respond to the question. Measurement: the mix of several affectionate emotions pointed 48 % against responding to the user | Components against responding, sentence flow and German removed from the emotion directions (protective axes) | less monologue, short questions answered directly, no empty answers | solved |
| 9 Dec 2026 | Test runs left traces in memory | every test run backs up all memory stores and restores them afterwards | | solved |

Earlier entries (2 to 8 December 2026): [archive](docs/progress-archive.md).

## Known limits of the current setup

- With the new inference engine, image input and small additional model weights are not available yet; the previous engine remains available as a switch for these.
- The error detection in chat that triggers self-correction is not yet calibrated on real conversations.
- In the test bed the contexts in the language model work one after another, not at the same time; a long task can make the conversation wait briefly.
- The meaning anchors for reading in the test bed have not yet been checked with the real sentence model.
