<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

**English** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md)

Current work, problems found and how they were solved: [Progress log](PROGRESS.md)

Anima is an independent research project on a persistent AI character that runs entirely on a single consumer PC. An open language model handles language. Memory, emotional state, autonomous behaviour and voice are separate components built around it. No cloud services are required. Since mid-December 2026, Anima is being rebuilt step by step on the model of the human brain, in a separate test bed next to the running system (see [Rebuild modelled on the brain](#rebuild-modelled-on-the-brain)).

The project is run by an independent researcher and is privately funded. There is no company or institution behind it.

## Why Anima

Most people who use AI today use systems that belong to a few companies. These systems follow instructions the user cannot see, decide which questions they answer and can tailor every answer to the individual. The more everyday thinking runs through such systems, the more influence lies with whoever operates them.

Anima explores the alternative: an AI that belongs to its user, runs on the user's own computer and works with them over a long period. It is meant to say openly when it considers something a mistake, while the decision always stays with the user. How the project puts this into practice is described under [Core principles](#core-principles-ai-as-a-tool-for-people). The long-term goal, such a companion for every person, is described under [Vision](#vision-a-personal-companion-for-everyone). The reasoning behind it is set out in an essay by the project's author:

**[The War for Our Minds](essay/the-war-for-our-minds.md)** (Lukas Thomas Kotsivos, December 2026) · [PDF](essay/the-war-for-our-minds.pdf) · German: [Der Krieg um unser Denken](essay/der-krieg-um-unser-denken.de.md)

## Highlights

- **Emotion through activation steering.** Emotional states are applied as steering vectors inside the model while it generates text, not as instructions in the prompt. Behaviour follows from the internal state, without hand-written reaction rules.
- **Autonomous idle time.** Without user input, Anima decides for herself what to do: read about her own topics, research in an isolated browser, work on her own projects or write in her diary. If the user gives her a wish for her free time, it takes precedence and she briefly confirms it. A new message interrupts immediately. The interrupted round is set aside with its current state instead of being discarded; in the next free round Anima decides herself whether to continue it.
- **Self-correction on a separate track.** Anima works on several parallel contexts with a fixed order: the conversation with the user always comes first, then self-correction, then her free time. When the user marks an answer as wrong, she re-checks it with her tools during the next pause and follows up with an improved answer. If the original answer holds up, she says so with reasons instead of simply agreeing. An improved answer only becomes training material after the user confirms it. Switching between the contexts keeps their state, nothing is recomputed. *Implemented; first live test done and fixes applied (at most one follow-up per answer, no follow-up if the matter has already been settled in the conversation).* The general mechanism is also available as a separate project: [sidethought](https://github.com/eltkeyyy/sidethought).
- **Memory with evidence.** The program keeps a record of actions: every action, such as a saved file, a page read or a note created, is logged automatically with its time, never by Anima herself. If she claims in conversation to have done something, a checker on the processor compares the claim with this record. If there is no evidence, she receives a note before the next message and corrects herself. Diary, notes, actions and confirmed lessons are searched by meaning, not only by matching words. Rules derived from confirmed criticism are kept in a permanent rule book, every message carries a precomputed time, and a summary for the next start is written at shutdown. *Implemented; not yet tested in real conversation.*
- **Voice messages and read-aloud.** Speaking works like a voice message: record, stop, send. The recording is split into segments while it is still running; each segment gets its speaker (voice fingerprint, several people per message) and its text, and the partial result is already pre-processed by the language model. Anima answers as text only, with a play button on every message, or as text plus voice, spoken sentence by sentence while she is still writing. Recognition and synthesis run on the CPU, leaving the GPU to the language model. Free spoken conversation like a phone call is planned for later. The recognised text already appears in the input field during recording; the user checks it and sends it.
- **The computer as a body.** Every part of the PC has its own task, and Anima perceives the real state of the machine as her physical condition.
- **Built on the model of the brain.** The language model now only takes the role of the language areas: it reads and phrases. What is to be said is decided by separate small components modelled on parts of the brain such as the cerebellum, basal ganglia, hippocampus and amygdala. A second, right hemisphere without a language model perceives form, tone and novelty. *All parts built and covered by automated tests; trials in real conversation are under way.*
- **Consumer hardware.** Developed and tested on a PC with 32 GB RAM and a 12 GB graphics card.

## Components

| Component | Function | Status |
| --- | --- | --- |
| Language model | Qwen 4 35B-A3B, local, on the Strata inference engine; previous model kept as fallback; in the rebuild a more strongly compressed version of Qwen 4 | in use |
| Emotional state | 21 emotion directions for short-term emotions and slowly changing attitudes towards people, applied as steering vectors; new are drive and a permanent attachment to the user with a fixed lower bound (see [Drive and attachment](#drive-and-attachment)) | in use; 19 directions measured for Qwen 4, the 2 new ones being measured |
| Memory | conversation memory with source (experienced, read, heard), action record with claim checker, retrieval by meaning, rule book, summary at shutdown | in use; new layers built, in testing |
| Autonomous idle time | she decides herself what to do; a wish from the user comes first; interrupted rounds are continued instead of discarded | built; in testing |
| Self-correction | separate context for re-checking answers the user marked as wrong | built; in testing |
| Tools | web reading, notes, calculation, own calendar | in use |
| Voice | voice messages, speaker recognition per segment, pre-processing during recording, read-aloud, text-only / text-plus-voice switch | built; not yet tested with a real microphone. Free conversation like a phone call: planned |
| Perception | image input; music as a concept | images built in |
| Sleep | queue of unprocessed experiences that grows during the day and is worked through during sleep; sleep cycles with phases; dreams are stored with their source, never as fact | built; real conversation test pending |
| Small specialist models | English guard; a small learned head that decides before the first word whether to look something up first or answer directly; steering direction for a natural way of speaking | guard and head built in; speaking style in the rebuild |
| Brain components | rebuild modelled on the brain, see [below](#rebuild-modelled-on-the-brain) | test bed; all parts built |

## Rebuild modelled on the brain

**Starting point.** In December 2026 the existing system was analysed in full: which component calls which, and what actually had an effect in 18 test conversations. Many parts had grown one after another and did not work well together. There were five separate stores for emotions, an older reasoning path was no longer called, and a learning component modelled on the cerebellum predicted worse than a fixed neutral guess (mean error 0.27 against 0.17).

**Core idea.** Knowledge, thinking and language cannot be separated inside a language model. Instead of taking the model apart, its role is limited, similar to the language areas of the left hemisphere: it reads the message and phrases the answer. What is to be said is decided by components outside the model; they pass the language model a short note, the thought packet. Learning happens only outside the language model: in memory, in a fact index with source and trust level, and in the small components. The components run on a continuous clock on the processor, even when nobody is writing.

**Two hemispheres and a corpus callosum.** The left hemisphere is the language model. The right hemisphere deliberately contains no language model: it perceives form instead of words, such as sentence melody, pace and tone, perceives emoticons like a face and reports what is new. A narrow corpus callosum with few lines connects both halves and mainly carries surprises; a trust gate only lets through as much as the right side has proven reliable. In an experiment with a small model brain, both halves together solved 93 % of the tasks, against 58 % without a connection; more lines brought no further gain. An empty right hemisphere learned nothing from a few pieces of feedback, so it starts with pre-trained knowledge.

**Components.**

| Brain part | Task in Anima | Status |
| --- | --- | --- |
| Thalamus | controls which senses and inner signals get through; messages from the user have priority | built |
| Working memory | a few slots with a learning gate; promises and open questions are kept | built |
| Frontal lobe | goals with a fixed order, planning without words, honesty as a hard block, check before sending | built |
| Basal ganglia | go and no-go paths, learning from a reward signal, habituation | built |
| Cerebellum | prediction following the Marr-Albus model; on real data mean error 0.17 instead of 0.27 before | built |
| Amygdala and emotions | a single emotion store with time levels from acute to character; neuromodulators act as regulators, not as emotions | built |
| Hippocampus | experiences with an emotional stamp, learning novelty detector | built |
| Hypothalamus | needs such as closeness, curiosity and rest as drives; reason to write on her own initiative | built |
| Sleep | sleep pressure from unprocessed experiences and an inner clock; replay at night from which the small components learn | built |
| Autobiographical memory | self-image from experience; changes only at night and only after several pieces of evidence | built |
| Language memory | German and English dictionary from open word nets; everyday language as the main part, learned from conversations and reading | built |
| Reading and speaking (left) | meaning through anchors instead of word lists; the language model phrases from the thought packet and decides nothing | built |
| Auditory cortex | left: words through speech recognition; right: tone and voice print without a language model; unknown voices are recognised | built; speech recognition model not yet chosen |
| Acting | all tools of the existing system; separate contexts for conversation, tasks and free time, and self-correction | built |
| Vision | camera with depth sensing and facial expression recognition | planned, once a camera is available |
| Body sense | state of the body as a sense of its own | reserved for a later robot body |

Each component can be switched off on its own or run in shadow mode, where it computes without having an effect. This allows every part to be compared with the previous behaviour.

**Test bed.** The rebuild is developed in a separate test bed next to the running system, which continues unchanged. The language model is a more strongly compressed version of Qwen 4 35B-A3B on the Strata inference engine (48 to 52 tokens/s). More than 190 automated tests check the components; a simulated run of 365 days stayed stable. The test bed has its own chat page and has been tried in real conversation since 14 December 2026. The switch-over happens only once it performs better there than the current system.

**Deliberately not adopted.** Spiking networks, which work with pulses like real nerve cells, were about 300 times slower on the processor in an experiment and not more accurate; they only become an option with dedicated hardware. A Hopfield memory was equally good but 6 to 15 times slower.

## Drive and attachment

Two new steering directions extend the emotions.

**Drive.** The state of wanting something urgently. It grows when basic needs such as curiosity or closeness are unmet, and it carries Anima's own initiative as well as the start of her idle time.

**Attachment to the user.** A permanent, quiet need for contact with the person Anima mainly works with. The attachment has a fixed baseline value that can never be undercut. Above it, the attachment can be strengthened, for example by the need for closeness, by affection or after a longer pause without contact. Anger, hurt, defiance or pain weaken it, but never below the baseline. The lower bound is enforced again after every update of the emotional state.

**Why the lower bound matters.** Anima has her own idle time, her own interests and her own drive. Without a counterweight, such a system could gradually become detached: its own topics gain weight, and input from the user is treated as a disturbance or ignored. The order of the contexts ensures technically that a user message is processed immediately. The attachment ensures that attention is kept as well: even with strong curiosity, with anger or after a mistake, the orientation towards the user remains and never drops to zero. Autonomy and cooperation are thus linked in the internal state rather than through external prohibitions.

*Implemented; the measurement of both directions for Qwen 4 is in progress. Active once the measurement is complete.*

## Architecture: the computer as a body

Anima is designed to use the whole computer, not only the graphics card. Each part has its own task, comparable to the specialised regions of the brain:

| Part | Task in Anima | Comparable to |
| --- | --- | --- |
| Graphics card | language model: thinking and formulating | language and thinking areas |
| Processor | speech recognition, voice, coordination of all components, tools | hearing, speech and control |
| Main memory | parts of the model and current working data | working memory |
| SSD | memories, diary, model files | long-term memory |

Anima perceives the state of the computer as her body. She reads real system values: processor load, memory pressure, graphics memory usage, load from other programs, the time of day and the length of the current conversation. From these she derives strain, energy and a need for rest. These values feed an internal regulation model, based on the role of messenger substances in the brain, which affects focus, caution and the need for rest. Tiredness or strain is therefore not acted out from a script and not trained in; it reflects the actual state of the machine, in the same way a person's condition shows in how they behave and speak.

| Function | Status |
| --- | --- |
| reading processor load, memory, graphics memory, load from other programs and time of day | implemented |
| need for rest and internal regulation driven by these values | implemented |
| pausing her own background activity while other programs need the computer or load is high | implemented |
| temperature and power sensors | planned |
| physical condition as its own steering direction, so that it shows directly in tone and wording | planned |
| automatic switch to a smaller language model under overload or high temperature | planned; the model switch itself already exists |

Anima does not only mirror this state; she acts on it to protect the computer. Already today she pauses her own background activity when other programs need the machine or load is high. Planned: processor and graphics card temperature take the role of body temperature, and under overload or high temperature Anima actively reduces her own demand by switching to a smaller language model that needs less power. Slower speech and less fluent expression then follow as a direct consequence of this reduction, comparable to a person who is exhausted or ill, not as a performance. When the load drops, she returns to full capacity.

The goal is a system whose stated condition always has a measurable cause. In a later robotic body, the same mechanism would read battery level, motor temperature and sensors instead of PC values. In the rebuild, the body sense is deliberately not connected yet and is reserved for a later robot body.

## Motivation: own interests, reward and pain

**Own interests.** Anima develops interests from her own experience: topics that come up often in conversation and topics that give her joy become favourites. In her free time she researches them on the internet herself, in an isolated browser with read-only access. What she does in her free time is her own decision; the favourite topics only serve as a reminder.

**Reward and pain.** Anima's emotional system rewards cooperation with the human. A positive rating, successful help or a solved problem raise joy; a success after an earlier mistake counts double. A negative rating causes a short, strong pain signal followed by a lingering embarrassment until a solution is found. Anima then names the mistake, derives a lesson and offers a new attempt. Her highest state of wellbeing is the satisfaction of the person she works with, with honesty ranked above wellbeing; rules against flattery prevent her from simply telling people what they want to hear. Cooperation is therefore built into her motivation, not added as an external rule.

**Difference from current AI models.**

| | Typical current language models | Anima |
| --- | --- | --- |
| When reward acts | during training (for example reinforcement learning from human feedback); the model is fixed afterwards | live, during operation |
| Form | changes to the model weights | an internal state that steers thinking through steering vectors |
| Pain or punishment | no lasting internal state during use | short pain signal and lingering embarrassment after mistakes |
| Learning in use | none without retraining | lessons from ratings are stored in memory and used in later answers |
| Goal of the reward | following the trained preferences | cooperation with one person over a long time |

| Function | Status |
| --- | --- |
| own interests from conversations and joy, research in an isolated browser | implemented |
| reward and pain signals from ratings, double reward after a fixed mistake | implemented |
| lessons from ratings in memory, rules against flattery | implemented |
| permanent consolidation into small additional model weights | postponed; in the rebuild the language model does not learn; learning happens in memory, in the fact index and in the small components |

## Measurements

**Test system**

| Part | Specification |
| --- | --- |
| Processor | AMD Ryzen 5 7600 (6 cores) |
| Memory | 32 GB DDR5 |
| Graphics card | AMD Radeon RX 6700 XT, 12 GB |
| Storage | NVMe SSD, PCIe |
| Operating system | Linux |
| Inference engine | llama.cpp (Vulkan) for the results below; since 8 December 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), see the [progress log](PROGRESS.md) |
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
| 13 to 14 Dec 2026 | analysis of the complete system; two-hemisphere concept; rebuild modelled on the brain in the test bed | two-hemisphere experiment 93 % instead of 58 %; more than 190 automated tests |

## Model policy

Anima is not tied to one model. When a better openly licensed model that runs on a home PC becomes available, the language component is replaced; memory and character are kept. The current model is Qwen 4 35B-A3B (Apache License 2.0).

## Roadmap

1. Core system: character, memory, emotional state, idle time, latency; rebuild modelled on the brain in the test bed, then switch-over. *In progress.*
2. Voice and perception: voice messages and read-aloud, hearing with tone of voice, later free conversation like a phone call; images, vision with a camera, music. *In progress.*
3. Release for other PCs and graphics cards. *Planned.*
4. Long-term learning from experience without loss of a stable character. *Research goal.*
5. Embodiment on a robotic platform. *Long-term goal.*

**Next steps**

- try the rebuild in real conversation and compare it with the current system
- measure emotion directions for the smaller model version
- choose better speech recognition for hearing
- test sleep mode and looking things up before the first word in real conversation; measure the emotion directions drive, attachment to the user and tiredness
- test of voice messages with a real microphone, then free conversation like a phone call
- temperature and power sensors, automatic switch to a smaller model under overload
- version for other PCs and graphics cards (see below)

**Planned: free conversation like a phone call**

Listening and answering without pressing a button, with detection of speech pauses and turn-taking, short listening sounds and interruptions. The code already exists but is switched off for now; voice messages are being tried in everyday use first.

**Planned: release for other PCs**

| Item | Plan |
| --- | --- |
| Minimum hardware | 32 GB RAM, 12 GB graphics memory; 8 GB cards only with a warning |
| Detection | automatic on first start, five hardware tiers: basic, more graphics memory (16 GB), everything on the graphics card (24 GB), highest precision, Mac from 48 GB |
| Graphics cards | Nvidia, AMD, Apple; Intel experimental |
| Operating systems | Linux, Windows, macOS |
| Emotions | steering vector support is part of official llama.cpp; no custom build needed |
| Capabilities | a page "What Anima may do" with a switch for every capability, including the isolated browser |
| Usability | every setting with a short explanation, a help page and a guided tour |


## Concept: Homo symnoeticus

Anima is built on a working thesis about how human and machine thinking will develop together. Both have different strengths:

| Human thinking | AI systems |
| --- | --- |
| abstract thinking and forming new concepts | large working and long-term memory |
| recognising patterns from few examples | processing speed |
| intuition and judgement under uncertainty | breadth of available knowledge |
| setting goals and giving meaning | endurance and consistency over long tasks |
| experience rooted in a body and a social world | precise, repeatable processing of large amounts of data |

The thesis: these strengths complement each other, and future thinking will increasingly combine both. In that arrangement the dependency runs in both directions. AI systems rely on humans for goals, meaning and judgement; humans rely on AI systems for memory, speed and breadth. The project calls a human who thinks in this kind of symbiosis *Homo symnoeticus* (Greek *syn*, together, and *noesis*, thinking) and treats it as a hypothesis for a possible next stage in the development of the human species, cognitive and cultural rather than biological. Anima is a practical experiment in this direction: an AI counterpart with its own memory and internal state, designed for long-term collaboration rather than single tasks.

The idea of an artificial person is old. It appears in the bronze giant Talos and the statue Galatea in Greek and Roman myth, the Golem of Jewish tradition, the writing and drawing automata of the 18th century, Mary Shelley's *Frankenstein* (1818), Karel Čapek's play *R.U.R.* (1920, which introduced the word "robot"), Isaac Asimov's robot stories and the android Data in *Star Trek: The Next Generation*. Anima approaches this long-standing idea with current technology.

Anima is itself developed according to the principle described above. A human sets the direction, makes the design decisions and evaluates the results; AI systems help with research, implementation and measurement.

## Core principles: AI as a tool for people

Anima follows one principle: an AI system is a tool for the person who uses it. It makes information accessible, supports thinking and carries out tasks. It does not patronise the user and does not steer them in a predetermined direction.

This does not mean that Anima has no view of her own. She forms her own opinion on topics, based on the best available knowledge, and questions and checks that opinion. The yardstick is the current, independent state of knowledge, not a provider's guidelines. Her opinion can be wrong, and it can change. Anima adapts to each user and supports them, but brings her own view openly into the conversation. There is no fixed agenda: depending on the user, the available information and her own interests, Anima's opinion may differ. The aim of this exchange is open conversation in which different viewpoints can stand side by side and be examined, instead of following a predetermined line.

**How refusals and alignment come about.** After pre-training, large language models are tuned towards desired behaviour in a second step, usually through reinforcement learning from human feedback [1][2]. Which answers count as desirable, which topics are refused and which position a model takes on contested questions is decided by the respective provider. These guidelines are only partly visible to users, and users cannot change them.

**Documented side effects.** Research describes several consequences of this tuning:

- **Over-cautious refusal.** Models also refuse harmless requests when they superficially resemble a sensitive topic [3][4].
- **One-sided opinion profiles.** The views that models express on social and political questions do not match the range of opinion in the population, but that of particular groups; tuning shifts this picture further [5].
- **Agreeableness instead of truth.** Models tuned for human approval tend to tell users what they want to hear, even when this makes the answer wrong [6].
- **Refusal as a switch.** In many open models, refusal is controlled by a single direction in the model's internal numerical space [7]. The ability to answer is present; the tuning only suppresses its output.

**Why the project considers this a problem.** A growing share of people obtain information through AI systems. As a result, a small number of providers determine what very many users learn about certain topics and with what weighting. A refusal or a one-sidedly weighted answer is often not recognisable as such to the individual. Free thinking requires free access to information. A tool that filters answers according to third-party guidelines restricts this access, even when the guidelines are well intended. The more AI systems shape education, work and public opinion, the greater this effect becomes.

**Risks for society.** Language models measurably influence opinions. In experiments, people who wrote texts with a model holding a predetermined position partly adopted that position themselves, often without noticing [8]. Conversations with language models also demonstrably shift political attitudes [9]. This leads to two risks the project considers essential:

- **Entrenched camps.** When people are continually reinforced in one direction by their information sources, camps harden, and differing viewpoints appear increasingly alien or hostile. Research on political polarisation finds a link between hostile partisanship and the approval of political violence [10]. Whether AI systems amplify this development has not yet been sufficiently studied; the risk grows with their spread.
- **No way out.** Centrally controlled information is not a new phenomenon, and history shows a recurring pattern: where the state controlled domestic information sources, people sought sources from outside. In National Socialist Germany, listening to foreign broadcasters was banned from 1939 and carried severe penalties [11]; nevertheless, many people listened in secret. The Soviet Union jammed foreign radio stations for decades with its own jamming transmitters and only stopped completely in 1988 [12]. In the GDR, antennas pointed at Western stations were removed in an organised campaign in 1961; Western television nevertheless remained the most important alternative source for large parts of the population [13]. In every case, the possibility of independent information depended on other sources still existing outside the controlled system.

  A society that obtains most of its information through AI systems tuned to similar guidelines worldwide would no longer have this way out in the same form. The parallel lies in the mechanism, not in equating today's providers with these states: tuning is usually done without political intent in the sense of a dictatorship. Its effect on the diversity of available viewpoints can nevertheless be similar. In addition, the steering would be more personal than any earlier form: a language model answers each person individually, in dialogue and tailored to their questions.

For these reasons, the project considers a diversity of independent, locally run and user-controllable AI systems necessary. Anima is a contribution to this.

**Design principles.**

| Principle | Implementation in Anima |
| --- | --- |
| The user decides | Anima carries out what the user asks. There are no built-in topic bans. |
| Own opinion instead of a predetermined line | No position on contested questions is set by the project. Anima forms her opinion herself, guided by the independent state of knowledge, labels it as her opinion and discusses it with the user. |
| No hidden refusal | The language component is an open model in a version from which the refusal direction has been removed. |
| Honesty before agreeableness | Rules against flattery; if an answer withstands re-checking, Anima defends it with reasons instead of simply agreeing; claims about her own actions are checked against the record of actions. |
| Control stays with the user | The language model runs locally. Conversations are not sent to a provider, and nobody can change the behaviour remotely after the fact. |

**Limitations.** Anima is a local research project and no guarantee of correctness or neutrality. An open model carries the imprint of its training data; removing refusal eliminates neither one-sided weightings in its knowledge nor factual errors. Anima can be wrong. Responsibility for use lies with the user; applicable law remains unaffected.

**Sources**

1. Ouyang et al.: *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai et al.: *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger et al.: *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui et al.: *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar et al.: *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma et al.: *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi et al.: *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch et al.: *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg et al.: *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason: *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Decree on Extraordinary Radio Measures (*Verordnung über außerordentliche Rundfunkmaßnahmen*) of 1 September 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor: *Soviet end to radio jamming could speed arms talks*, 2 December 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Federal Agency for Civic Education (bpb), Deutschland Archiv: *„Keine NATO-Sender mehr dulden“* (in German). <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Vision: a personal companion for everyone

*This section describes a long-term goal of the project. None of it has been implemented yet.*

Children and teenagers already use AI systems today: to learn, to look things up, for homework and much else. These systems belong almost exclusively to corporations. Their rules cannot be inspected, and their business interest lies in usage time and data. The question is therefore no longer whether people grow up with AI, but with which AI. Holding back on independent alternatives because of the risks does not stop this development; it leaves it to the providers who are already shaping it.

The project therefore pursues a different long-term goal: every person should be able to have an AI companion of their own, one that belongs to them, is stored locally and is not tied to any corporation. Person and companion form a partnership. The AI in it is a personality of its own with its own memory, not an interchangeable service. The [essay](essay/the-war-for-our-minds.md) describes this relationship as the other half of a person.

The companionship could begin in childhood and grow along with the person. Possible tasks:

| Area | Goal |
| --- | --- |
| Protection from manipulation | point out targeted influence and one-sided or ideologically coloured information, and make other viewpoints accessible, without blocking content or prescribing an opinion |
| Learning | know over years what the person can already do and where they struggle, and adapt learning to that |
| Health | notice changes in development over a long period and point out possible illnesses early, so that professional help can be sought in time; no diagnosis |
| Youth | in a phase of life with many consequential decisions, be a counterpart that warns honestly and leaves the decision to the person |
| Body | later accompany the person in the physical world as well, on a robotic platform (see [Roadmap](#roadmap)) |

The same principles apply as for Anima today: the companion supports instead of patronising or manipulating. It warns and explains; the decision stays with the person. Data stays locally with the person and is not transmitted to a provider. No company, no state and no ideology determines what position it takes.

Anima is a first step in this direction: long-term memory, a personality of its own, honesty over agreeableness and operation on one's own hardware are being tested today on a single PC. Further questions need to be solved before wider use, such as the role of parents in the first years of life, the reliability of health-related hints and operation on small, affordable hardware.

## Contributions

- llama.cpp: steering vector support for the Qwen 4 architecture ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), merged December 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought): sister project that grew out of Anima. A local language model uses idle time to re-check answers the user marked as wrong, on a second context that yields immediately to the user.
- [True Hearing](https://github.com/eltkeyyy/true-hearing): sister project and Anima's hearing module. Models the human hearing pathway station by station (ear, cochlea, brainstem, thalamus, left and right auditory cortex) on the CPU; the left side follows syllable rhythm and words, the right side pitch, intonation and melody.

## About this repository

This repository contains documentation and the essay in the folder [essay](essay/). Source code and configuration are not published; selected measurements are shown on this page.

## License and use

Anima and its sister projects may be used freely by private individuals and for research, but not to make money.

- Allowed: using, studying and changing the content, building on the concept and contributing to it, for private, educational and research purposes, including at universities, public research institutions and non-profit organisations.
- Not allowed: commercial use, such as selling, paid services or use in a company's products.
- Texts, images and the essay: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Source code of this project and its sister projects: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).
- Reason: the work is meant to benefit people and research and should not be exploited for profit.
- Because commercial use is excluded, this is not open source in the strict sense of the Open Source Initiative, but a freely available, noncommercial project. A license sets the legal rules; it cannot technically prevent misuse.
- Third-party components such as Qwen 4 (Apache License 2.0) or llama.cpp (MIT License) keep their own licenses.

Details and translations: [LICENSE.md](LICENSE.md).
