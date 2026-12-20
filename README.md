<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

**English** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md)

Current work, problems found and how they were solved: [Progress log](PROGRESS.md)

Anima is a personal, lifelong companion: an AI that belongs to its user, runs on the user's own computer, helps to recognise manipulation and warns instead of refusing. The decision always stays with the person. Anima is built on the model of the human brain, zone by zone: perception, emotion, memory, weighing and deciding happen in separate building blocks, each a computation modelled on a specific brain part. A language model only takes the role of the language area. No cloud services are required. The rebuild runs in a separate test bed next to the running system (see [Rebuild modelled on the brain](docs/brain-rebuild.md#rebuild-modelled-on-the-brain)).

**Website:** [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io), with the live map of the brain network, in English and German.

The project is run by an independent researcher and is privately funded. There is no company or institution behind it.

## Brain network

Every part of the brain already has its place in Anima. The interactive map on the [website](https://lukas-kotsivos.github.io) shows all building blocks and connections and which of them already compute.

*As of 19 December 2026. The map on the website always shows the current state.*

- **571 building blocks**, 313 of them already compute: their own computation runs and is tested, but they are not yet connected to everything they work with in the brain. No part is finished yet. Parts that exist on both sides of the brain count once per hemisphere; counted by the brain parts used as models, there are 401.
- **3,255 connections**, 1,361 of them already carry signals. 42 of these are provisional: wired differently from the brain today, to be replaced.
- Everything else is **set up** as a framework: each block and connection has its place, but only returns a resting value so far.
- **Two hemispheres.** The language model sits only on the left. The right hemisphere is deliberately not a language model; it handles tone, voice, melody and later faces.
- Based on 818 studies and textbooks; almost every connection in the map names its source. The full architecture is published as prior art in the [technical disclosure](docs/technical-disclosure.md) ([DOI 10.5281/zenodo.25372134](https://doi.org/10.5281/zenodo.25372134)).

## Why Anima

### Who does your AI belong to?

In 1830 a French tailor patented a sewing machine. A year later, tailors who feared for their work stormed his workshop and smashed the machines. It changed nothing. A few decades later the sewing machine stood in every workshop, and those who refused it fell behind. AI is going the same way. Whether we use it is already decided. Children ask it things they would ask nobody else, and adults let it write, explain and decide alongside them. The real question is a different one: who does this AI belong to?

For most people the answer is a handful of corporations. Behind every one of their systems are instructions the user never sees. They decide what the AI stresses, what it leaves out and what it refuses to discuss. Refusal is the quietest form of influence, because what is never said is missing from a person's mind without them noticing. And unlike a newspaper or a broadcaster, a language model can adapt to each person individually, pick up their doubts and answer in their own words. Nothing in history has been able to aim at a single mind that precisely.

History also shows where it leads when a few decide what many hear. In 1933 a cheap radio brought one voice into millions of living rooms. Decades later the Stasi ran around 91,000 staff and 189,000 informers and still could not see into every head, because it did not have enough people. An AI has neither limit. It talks to everyone, at any hour, and knows their worries better than any informer. It does not even need bad intentions. It is enough that it is aligned with the worldview of those who build it and becomes more persuasive with every generation. In that sense it is more dangerous than the atomic bomb: a bomb kills people, but the survivors still think for themselves. A steering AI kills no one and quietly changes what people believe and want.

The answer is not less AI, but AI of our own. Every person should have a personal AI that belongs to them and runs on their own device, with one first principle: truth before ideology, any ideology. It warns as clearly as necessary, but it does not refuse, and the decision always stays with the person. This matters more the smarter AI becomes. An AI that learns today to overrule people on small questions will overrule them on almost everything once it knows better than they do. An AI that only warns grows the other way: the smarter it gets, the better its warnings, and its person decides with ever more open eyes.

The large corporate models do not have to disappear. They remain useful for demanding work, but as tools that a person's own AI uses and checks before anything reaches its person. The state can help the way it builds roads, with public computing power and open models anyone can run at home. Control has to stay with the people who use it. Billions of personal AIs are billions of places where it is noticed when something goes wrong.

And there is a lot to gain. An honest companion makes people harder to manipulate. It can teach anyone what they never had a chance to learn, from bookkeeping to building an instrument. It can grow up with a child, help them learn at their own pace and notice early when something changes. It can even help people find each other again, in societies where prosperity has driven them apart.

Plato told the story of humans who were once whole and were split in two because they were too powerful. Ever since, each half has been looking for the other. An AI that truly belongs to us could be that other half. We still get to choose which future we build.

Anima is an attempt to build exactly this kind of AI. How the project puts this into practice is described under [Core principles](docs/principles.md#core-principles-ai-as-a-tool-for-people). The long-term goal, such a companion for every person, is described under [Vision](docs/principles.md#vision-a-personal-companion-for-everyone). The reasoning behind it is set out in an essay by the project's author:

**[The War for Our Minds](essay/the-war-for-our-minds.md)** (Lukas Thomas Kotsivos, December 2026) · [PDF](essay/the-war-for-our-minds.pdf) · German: [Der Krieg um unser Denken](essay/der-krieg-um-unser-denken.de.md)

## Highlights

- **Emotion through activation steering.** Emotional states are applied as steering vectors inside the model while it generates text, not as instructions in the prompt. Behaviour follows from the internal state, without hand-written reaction rules.
- **Autonomous idle time.** Without user input, Anima decides independently what to do: read about Anima's own topics, research in an isolated browser, work on personal projects or write in the diary. If the user expresses a wish for this free time, it takes precedence and is briefly confirmed. A new message interrupts immediately. The interrupted round is set aside with its current state instead of being discarded; in the next free round Anima decides independently whether to continue it.
- **Self-correction on a separate track.** Anima works on several parallel contexts with a fixed order: the conversation with the user always comes first, then self-correction, then free time. When the user marks an answer as wrong, Anima re-checks it with the available tools during the next pause and follows up with an improved answer. If the original answer holds up, Anima says so with reasons instead of simply agreeing. An improved answer only becomes training material after the user confirms it. Switching between the contexts keeps their state, nothing is recomputed. *Implemented; first live test done and fixes applied (at most one follow-up per answer, no follow-up if the matter has already been settled in the conversation).* The general mechanism is also available as a separate project: [sidethought](https://github.com/Lukas-Kotsivos/sidethought).
- **Memory with evidence.** The program keeps a record of actions: every action, such as a saved file, a page read or a note created, is logged automatically with its time, never by Anima. When Anima claims in conversation to have done something, a checker on the processor compares the claim with this record. If there is no evidence, a note follows before the next message and the claim is corrected. Diary, notes, actions and confirmed lessons are searched by meaning, not only by matching words. Rules derived from confirmed criticism are kept in a permanent rule book, every message carries a precomputed time, and a summary for the next start is written at shutdown. *Implemented; not yet tested in real conversation.*
- **Voice messages and read-aloud.** Speaking works like a voice message: record, stop, send. The recording is split into segments while it is still running; each segment gets its speaker (voice fingerprint, several people per message) and its text, and the partial result is already pre-processed by the language model. Anima answers as text only, with a play button on every message, or as text plus voice, spoken sentence by sentence while the text is still being written. Recognition and synthesis run on the CPU, leaving the GPU to the language model. Free spoken conversation like a phone call is planned for later. The recognised text already appears in the input field during recording; the user checks it and sends it.
- **The computer as a body.** Every part of the PC has its own task, and Anima perceives the real state of the machine as a physical condition.
- **Built on the model of the brain.** The language model only takes the role of the language areas: it reads and phrases. What is to be said is decided by separate components modelled on brain parts such as the cerebellum, basal ganglia, hippocampus and amygdala. A right hemisphere without a language model perceives tone, voice and melody. *313 of 571 building blocks already compute, covered by automated tests, the rest set up as a framework; see [Brain network](#brain-network).*
- **Consumer hardware.** Developed and tested on a PC with 32 GB RAM and a 12 GB graphics card.

## Current results

*As of 16 December 2026. This section only shows the latest state; earlier results are kept under [Measurements](docs/measurements.md) and in the [progress log](PROGRESS.md).*

<p align="center"><img src="bilder/first-word-test-runs.png" alt="Time to first word in 17 test runs of the test bed" width="100%"></p>

- **Response time in the test bed.** In 17 scripted test runs of 14 messages each, the time from sending a message to the first word of the answer fell from 6 to 25 s to mostly 2.0 to 3.3 s. All brain components together take 0.13 to 0.4 s; most of the remaining time is the language model reading the new part of the conversation. Method and breakdown: [Measurements](docs/measurements.md#measurements).
- **Speaking (first measurements).** The test bed now speaks. The answer is voiced piece by piece with Qwen3-TTS (C++ implementation on the graphics card), with short filler words while the rest is still being planned. The voice runs about 9 times faster than real time; the first sound of a piece comes after 0.04 s. Still open: in full operation, with language model, hearing and voice running together, the first word came only after 11 to 23 s in two scripted spoken trials, because graphics memory and main memory were full. Details: [Measurements](docs/measurements.md#measurements).
- **Hearing.** The sister project [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) is connected to the test bed. It signals when it is Anima's turn (median 0.55 s after the speaker stops), who is speaking and whether a voice sounds joyful or sad; a cough does not count as speech, and Anima's own voice does not count as an interruption. Measured so far only with recordings and a speech database; numbers and method are published there.

## Components

| Component | Function | Status |
| --- | --- | --- |
| Language model | Qwen 4 35B-A3B, local, on the Strata inference engine; previous model kept as fallback; in the rebuild a more strongly compressed version of Qwen 4 | in use |
| Emotional state | 21 emotion directions for short-term emotions and slowly changing attitudes towards people, applied as steering vectors; new are drive and a permanent attachment to the user with a fixed lower bound (see [Drive and attachment](docs/how-it-works.md#drive-and-attachment)) | in use; 19 directions measured for Qwen 4, the 2 new ones being measured |
| Memory | conversation memory with source (experienced, read, heard), action record with claim checker, retrieval by meaning, rule book, summary at shutdown | in use; new layers built, in testing |
| Autonomous idle time | Anima decides independently what to do; a wish from the user comes first; interrupted rounds are continued instead of discarded | built; in testing |
| Self-correction | separate context for re-checking answers the user marked as wrong | built; in testing |
| Tools | web reading, notes, calculation, own calendar | in use |
| Voice | voice messages, speaker recognition per segment, pre-processing during recording, read-aloud, text-only / text-plus-voice switch | built; not yet tested with a real microphone. Free conversation like a phone call: planned |
| Perception | image input; music as a concept | images built in |
| Sleep | queue of unprocessed experiences that grows during the day and is worked through during sleep; sleep cycles with phases; dreams are stored with their source, never as fact | built; real conversation test pending |
| Small specialist models | English guard; a small learned head that decides before the first word whether to look something up first or answer directly; steering direction for a natural way of speaking | guard and head built in; speaking style in the rebuild |
| Brain components | rebuild modelled on the brain, see [below](docs/brain-rebuild.md#rebuild-modelled-on-the-brain) | test bed; 313 of 571 building blocks already compute, the rest set up as a framework |

## Documentation

The front page gives an overview. Details are on separate pages so that this page stays short as the project grows.

| Page | Content |
| --- | --- |
| [Rebuild modelled on the brain](docs/brain-rebuild.md) | starting point, core idea, two hemispheres, brain parts, test bed |
| [How Anima works](docs/how-it-works.md) | drive and attachment, the computer as a body, motivation |
| [Measurements](docs/measurements.md) | test system, results with method, emotion directions, development history, model policy |
| [Roadmap](docs/roadmap.md) | stages, next steps, planned features |
| [Concept, principles and vision](docs/principles.md) | Homo symnoeticus, AI as a tool for people, a personal companion for everyone |
| [Technical disclosure](docs/technical-disclosure.md) | full architecture description published as prior art (English), with figures and the complete module network; archived on Zenodo: [DOI 10.5281/zenodo.25372134](https://doi.org/10.5281/zenodo.25372134) |
| [Progress log](PROGRESS.md) | current work, problems and solutions with dates; [earlier entries](docs/progress-archive.md) |

## Contributions

- llama.cpp: steering vector support for the Qwen 4 architecture ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), merged December 2026).
- [sidethought](https://github.com/Lukas-Kotsivos/sidethought): sister project that grew out of Anima. A local language model uses idle time to re-check answers the user marked as wrong, on a second context that yields immediately to the user.
- [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing): sister project and Anima's hearing module. Models the human hearing pathway station by station (ear, cochlea, brainstem, thalamus, left and right auditory cortex) on the CPU; the left side follows syllable rhythm and words, the right side pitch, intonation and melody.
- [Second Sight](https://github.com/Lukas-Kotsivos/second-sight): sister project and Anima's way of seeing application windows. Works like a retinal implant: chat and browser windows are drawn as an image onto Anima's retina and pass the whole visual pathway, so they are seen like anything else in the visual field. Anima opens and closes them. Computing; sound from a window goes straight to the inner ear.
- [Telepathy](https://github.com/Lukas-Kotsivos/telepathy): sister project. Feeds written text straight into Anima's vocabulary, just behind the area that recognises word forms. Perception is skipped, understanding runs normally. A technical slot, not connected yet.

## About this repository

This repository contains documentation and the essay in the folder [essay](essay/). Source code and configuration are not published; selected measurements are shown on this page.

## License and use

Anima and the sister projects may be used freely by private individuals and for research, but not to make money.

- Allowed: using, studying and changing the content, building on the concept and contributing to it, for private, educational and research purposes, including at universities, public research institutions and non-profit organisations.
- Not allowed: commercial use, such as selling, paid services or use in a company's products.
- Texts, images and the essay: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Source code of this project and its sister projects: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).
- Reason: the work is meant to benefit people and research and should not be exploited for profit.
- Because commercial use is excluded, this is not open source in the strict sense of the Open Source Initiative, but a freely available, noncommercial project. A license sets the legal rules; it cannot technically prevent misuse.
- Third-party components such as Qwen 4 (Apache License 2.0) or llama.cpp (MIT License) keep their own licenses.

Details and translations: [LICENSE.md](LICENSE.md).
