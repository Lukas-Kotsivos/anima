# Progress log

**English** · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Back to README](README.md)

This page lists what is being worked on right now, which problems came up during development and how they were solved. Entries are dated and, where possible, backed by measurements. Status labels: *solved*, *in progress*, *open*.

Last updated: 15 December 2026

## Currently in progress

| Topic | State |
| --- | --- |
| Rebuild modelled on the brain in the test bed ([description](README.md#rebuild-modelled-on-the-brain)) | all components built, more than 190 automated tests; trials in real conversation under way |
| Emotion directions for the smaller model version in the test bed | pending |
| Speech recognition for hearing | choice of a better model open |
| Measurement of the new emotion directions in the existing system (drive, attachment to the user, tiredness) | prepared |
| Sleep mode and looking things up before the first word: real conversation test | built, not yet tested |
| Voice messages with a real microphone | pending |

## Problems and solutions

| Date | Problem | Solution | Result | Status |
| --- | --- | --- | --- | --- |
| 14 Dec 2026 | First conversation test in the test bed: the smaller language model copied parts of the internal note word for word and invented details about the user from it; also single English words, dashes and a stock phrase after negative feedback | Note in a form that is never shown; rephrasing when an answer copies the note, repeats itself or slips into English; only the final answer is stored; claims are checked against the conversation history; invented details removed from memory | | solved; new test pending |
| 14 Dec 2026 | The test bed's language model accidentally ran on llama.cpp instead of Strata | switched to Strata; llama.cpp remains as fallback | 48 to 52 tokens/s | solved |
| 14 Dec 2026 | Answers in a typical AI tone instead of the way friends talk | Steering direction for a natural way of speaking from 40 measurement pairs (natural versus typical AI answer); the pairs never appear in the prompt | in the later layers 20 of 20 unseen pairs correct; medium strength shorter and more natural, high strengths drift off | solved |
| 14 Dec 2026 | Review of the test bed: many components not connected to each other, long-term value of decisions stayed at zero, planner oscillated | Components connected; long-term follow-up that learns how a behaviour worked out days later; planner bounded; overall state is saved | simulation over 365 days stable (planner drift 0.2 instead of 22.8), 74 MB memory | solved |
| 13 to 14 Dec 2026 | Analysis of the complete system: five separate emotion stores, an older reasoning path never called, cerebellum component predicted worse than a fixed guess | Rebuild modelled on the brain in the test bed, see [README](README.md#rebuild-modelled-on-the-brain) | new cerebellum following Marr-Albus: mean error 0.17 instead of 0.27 on real data | in progress |
| 12 Dec 2026 | Confused and gloomy sentences after a new calibration of emotion strength | earlier calibration restored | test conversation clear, no word salad | solved |
| 12 Dec 2026 | Single English words in German answers. Analysis of the model: German words are on average 14 % quieter than English ones in the output layer; 81 % of the emotion steering acts in the late layers | Emotion steering limited in the late layers; small specialist model as English guard | English in 3 to 5 instead of 8 of 160 test answers; the guard detects 299 of 300 cases after about 5 words (previous rule 116 of 300), no false alarms in 306 real answers | solved |
| 12 Dec 2026 | Anima did not look things up when she should have and invented instead; the previous check missed 16 of 23 real cases | a small learned head decides before the first word whether a lookup is needed and starts it itself | saves 46 to 50 % of unnecessary lookups with at most 2 missed cases | solved; real conversation test pending |
| 12 Dec 2026 | After pauses Anima answered more slowly (sentence model 0.9 to 1.1 s instead of 0.3 to 0.6 s) | next free round starts immediately; the components are kept warm while idle; rest pauses remain | | solved; measurement pending |
| 9 Dec 2026 | With a strong emotion Anima did not respond to the question. Measurement: the mix of several affectionate emotions pointed 48 % against responding to the user | Components against responding, sentence flow and German removed from the emotion directions (protective axes) | less monologue, short questions answered directly, no empty answers | solved |
| 9 Dec 2026 | Test runs left traces in memory | every test run backs up all memory stores and restores them afterwards | | solved |
| 8 Dec 2026 | Faulty tool calls (11 of 16 in an overall test), causing long waits before the first word | Tool description in the format Qwen 4 was trained on | no faulty calls in the follow-up test | solved |
| 8 Dec 2026 | Generation speed limited by the inference engine | Switched from llama.cpp to the inference engine [Strata](https://github.com/Niko1221/Strata), built for this graphics card (AMD RX 6700 XT) and extended so that emotion steering can be set per request; multi-token prediction enabled | 69 to 70 tokens/s instead of 38.1 (1.8 times faster), same model and same questions; time to first token in the real chat path 0.2 to 0.9 s | solved |
| 8 Dec 2026 | Stalls of 6 to over 60 s before an answer. Measured with the driver's own counter: the graphics driver halts the card while Linux rearranges memory that the card shares | Model parts are read directly from the SSD without churning the system's file cache; fixed slots for parked conversations | before: several stalls totalling 24 to 36 s per test run; after: a single stall of 6 s | solved |
| 8 Dec 2026 | The character steering direction also contained emotion components, so the character pulled the mood in one direction | Emotion components computed out of the character direction | 78 % of the style component remains; emotions now act only through their own directions | solved |
| 8 Dec 2026 | A new data file for multi-token prediction, published 7 Dec, was tested | Measured with the model in use; the previous file is kept | acceptance 56 % with the new file against 65 to 69 % with the previous one | solved |
| 8 Dec 2026 | Waiting time before idle work: Anima answered more slowly after a pause than while she was busy | No waiting period after an answer; idle work starts immediately and is interrupted by a new message. The message is already read in while the user is typing | read-in at sending time 0.1 s | solved |
| 8 Dec 2026 | Crash of the inference engine's help output (null value in the help text) | Occurs only when showing the help text, not in operation; documented | | open, does not affect operation |
| 8 Dec 2026 | Crash of the main program when shutting down: a worker thread was still computing after the model had been released | Cause identified | | open |
| 7 Dec 2026 | A graphics driver update (Mesa) broke the Vulkan backend: the GPU was no longer found because an older system library was loaded first | The program now loads the correct library before all other components | GPU found again, no further failures | solved |
| 7 Dec 2026 | No real sleep: the need for rest was a formula, not a consequence of what happened during the day | Sleep mode built in three stages: a queue of unprocessed experiences that grows during the day and is actually worked through in sleep (sorting, condensing, comparing, defusing strong emotions, fading); sleep cycles with phases; dreams stored with their source, never as facts | calibrated on real data: 74 % at 9 pm, 91 % at 11 pm, 100 % at midnight | solved; real conversation test pending |
| 7 Dec 2026 | While building sleep mode, two old faults were found: the need for rest had stopped counting on the fast path since 2 Dec, and the daily load had been stuck on "asleep" since 1 Dec | Both fixed | values move again | solved |
| 6 Dec 2026 | Memory did not reach the answers: the memory tool was used in 4 of 51 answers, activities from idle time were not known in conversation, dates were lost ("yesterday") | Action record written by the program, claim checker, time on every message, retrieval by meaning, permanent rule book, summary at shutdown | 29 of 29 automated tests | solved; real conversation test pending |
| 6 Dec 2026 | First test of self-correction: Anima replied to herself, three follow-ups to one answer, internal field names visible | At most one follow-up per answer; no follow-up if the matter has already been settled in the conversation; fields cleanly cut off | no repetition in follow-up tests | solved |
| 4 Dec 2026 | First token in live chat took 41 to 45 s, with outliers up to 51 s. Answers with emotion were re-read without emotion, memory recall blocked the answer | Emotional state kept when re-reading, recall only after a quiet period, conversation kept in place while reading along | median 1.1 s (6 Dec, 34 answers) | solved |
| 4 Dec 2026 | Start hang: switching off shortly before a start left the program waiting forever | Start waits until shutdown is complete and shows the current step and the reason for an abort | | solved |
| 4 Dec 2026 | Under strong emotion an internal thinking marker appeared verbatim in the answer | Marker blocked in output | | solved |
| 4 Dec 2026 | Returning from idle time to the conversation took 21 s | Separate contexts for conversation and idle work | 1.8 s | solved |
| 3 Dec 2026 | llama.cpp ignored steering vectors for the Qwen 4 architecture | Support added to llama.cpp | merged upstream as [pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) on 5 Dec | solved |
| 3 Dec 2026 | Model parts pinned in main memory were pushed into compressed swap by test runs; the system stalled | Pinning only inside a memory area that is excluded from swapping | no further stalls of this kind | solved |
| 2 to 3 Dec 2026 | The model does not fit into graphics memory; model parts had to be read from the SSD (6.5 to 8.2 tokens/s) | The most used model parts are kept in main memory and loaded ahead while the user types | first token 0.6 s; 8.6 tokens/s; these parts cover 98 % of expert uses | solved, later superseded by Qwen 4 |

## Known limits of the current setup

- With the new inference engine, image input and small additional model weights are not available yet; the previous engine remains available as a switch for these.
- The error detection in chat that triggers self-correction is not yet calibrated on real conversations.
- In the test bed the contexts in the language model work one after another, not at the same time; a long task can make the conversation wait briefly.
- The meaning anchors for reading in the test bed have not yet been checked with the real sentence model.
