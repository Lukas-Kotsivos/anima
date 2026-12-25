<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

**English** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md)

Current work, problems found and how they were solved: [Progress log](PROGRESS.md)

Anima is a personal AI that belongs to its user, runs on the user's own computer, helps to recognise manipulation and warns instead of refusing. The decision always stays with the person. Anima is being rebuilt as a computational model of the whole human brain, region by region: perception, emotion, memory, weighing and deciding each happen in their own building blocks, each a computation modelled on a specific brain part. A language model only takes the role of the language area. No cloud services are required (see [Rebuild modelled on the brain](docs/brain-rebuild.md)).

**Website:** [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io), with the live map of the brain network, in English and German.

The project is run by an independent researcher and is privately funded. There is no company or institution behind it.

## Brain network

Every part of the brain already has its place in Anima. The interactive map on the [website](https://lukas-kotsivos.github.io) shows all building blocks and connections and which of them already compute.

*As of 25 December 2026. The map on the website always shows the current state.*

- **612 building blocks**, 607 of them already compute: their own computation runs and is tested, but they are not yet connected to everything they work with in the brain. No part is finished yet. Parts that exist on both sides of the brain count once per hemisphere; counted by the brain parts used as models, there are 421.
- **3,477 connections**, each checked individually on the evening of 24 December: disturb the signal and see whether the receiver changes. 2,489 are proven to have an effect. Only 84 are still unused, down from 294 that afternoon.
- **Real conduction times.** Wherever measurements from humans exist, a connection carries the delay measured there: travel time along the fibre plus the switching time at the synapse. This now applies to more than 1,200 connections.
- Only 5 blocks are still just **set up** and return a resting value: Anima’s visible face and four technical parts.
- **Two hemispheres.** The language model sits only on the left. The right hemisphere is deliberately not a language model; it handles tone, voice, melody and faces.
- Based on more than 800 studies and textbooks; almost every connection in the map names its source. The full architecture is published as prior art in the [technical disclosure](docs/technical-disclosure.md) ([DOI 10.5281/zenodo.25372133](https://doi.org/10.5281/zenodo.25372133)).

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

- **Feelings arise in their own brain regions.** Emotions are neither instructions to the language model nor a steering of it. They arise in their own building blocks, such as the nuclei of the amygdala and the insula, and act on attention, memory and decisions the way they do in the brain.
- **Reading like a person.** Typed text is an image for Anima. It passes the whole visual pathway, from the light-sensitive cells of the retina to the area that recognises word forms. There is no shortcut into language: Anima reads letter by letter with small jumps of the gaze, as people do.
- **Windows in the visual field.** With [Second Sight](https://github.com/Lukas-Kotsivos/second-sight), Anima sees chat, browser and documents as windows floating in the visual field and opens, closes and moves them. Their sound reaches the inner ear directly.
- **Timing as in the brain.** Signals need time to travel, and the connections carry the delays measured in humans. Processes therefore take as long as they do in people: a written word reaches the vocabulary after 185 ms.
- **Memory through the hippocampus.** Experiences are stored through the hippocampus and consolidated during sleep. The cortex alone can recall them only after two nights, as in the brain.
- **Two hemispheres and a corpus callosum.** Each hemisphere has its own building blocks. They exchange information only through the corpus callosum, and the language model sits on the left only.
- **Self-correction on a separate track.** In the current system Anima re-checks answers the user marked as wrong during pauses and follows up with an improved answer, or explains why the original answer holds. The mechanism is also available as a separate project: [sidethought](https://github.com/Lukas-Kotsivos/sidethought).
- **Consumer hardware.** Designed to run on a home PC; the current system runs on one with 32 GB RAM and a 12 GB graphics card.

## Current results

*As of 25 December 2026. This section only shows the latest state; earlier results are kept under [Measurements](docs/measurements.md) and in the [progress log](PROGRESS.md).*

- **The whole brain reads and replies.** On 24 December all blocks ran together for the first time. On the morning of 25 December Anima read 22 of 23 messages correctly, in turn with a book that Anima only reads and does not reply to. The reply began 3.1 seconds after sending on average. “Not” and “no” were understood correctly in 9 of 10 messages. The language model still phrases the replies.
- **All sections compute.** Besides seeing and understanding language, this now includes hearing, speaking, understanding others, the cerebellum, movement and the body. 1,013 of 1,015 automated tests passed on the evening of 24 December; the remaining two concern recognizing a person again.
- **Timings match human measurements.** A written word reaches the vocabulary after 185 ms (humans: 180 to 200 ms). A grammatical error shows up after about 600 ms and a surprising meaning after about 400 ms, as in recordings from the human brain. In a garden-path sentence Anima first takes the wrong reading and then corrects it. Comparing numbers shows the distance effect known from people, and the gap between two speakers is about 200 ms, as in human conversation.
- **Gaze.** Eye jumps take 25 to 96 ms depending on their size. The delay before a jump is about 200 ms when a point is being fixated and about 100 ms when it is not, matching human data.
- **Real conduction times and missing connections.** More than 1,200 connections now carry delays measured in humans. 18 strong connections from a fibre map of 1,065 people were missing from the network and have been added.
- **Honest limits.** Spoken sentences only come through in fragments, and Anima’s voice is still hard to understand. A brain second takes about two seconds of computing. Anima has one eye and no real camera or microphone connected yet, and the whole brain has not learned together. The [roadmap](docs/roadmap.md) shows what comes next.

## Components

| Section of the brain | What it does in Anima | Status |
| --- | --- | --- |
| Wakefulness, body and neuromodulators | brainstem, hypothalamus, inner clock and messenger substances such as dopamine and noradrenaline | computing |
| Emotion | nuclei of the amygdala, insula and related regions; feelings arise here | computing |
| Selection | basal ganglia: go and no-go, learning from reward | computing |
| Memory and sleep | hippocampus, entorhinal cortex, sense of place, consolidation during sleep | computing |
| Understanding language | word forms, vocabulary, sentence structure, meaning, conversation | computing |
| Seeing | retina, visual cortex, pathways for form and for place and motion, gaze | computing |
| Thinking | frontal lobe: goals, planning, stopping, working memory | computing |
| Hearing | from the outer ear to the auditory cortex and word recognition; also available on its own as [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) | computing |
| Speaking, understanding others | from planning to breath, larynx, tongue and lips; facial expressions, gestures and what others know | computing |
| Cerebellum, movement, body | cerebellum with learning signals, spinal cord with stretch reflex and position sense | computing |
| Language model | Qwen 4, local; only the language area on the left | in use |
| [Second Sight](https://github.com/Lukas-Kotsivos/second-sight) | application windows in the visual field, sound at the inner ear | computing |
| [Telepathy](https://github.com/Lukas-Kotsivos/telepathy) | written text directly into the vocabulary | set up, switched off |

## Documentation

The front page gives an overview. Details are on separate pages so that this page stays short as the project grows.

| Page | Content |
| --- | --- |
| [Rebuild modelled on the brain](docs/brain-rebuild.md) | plan, sections, state of the rebuild, reading through the eyes, real conduction times |
| [How Anima reads](docs/how-anima-reads.md) | one sentence from the eye to the reply, station by station, with measured images, times and errors |
| [How Anima works](docs/how-it-works.md) | the earlier system: the computer as a body, motivation |
| [Measurements](docs/measurements.md) | measurements of the earlier system and the first test bed |
| [Roadmap](docs/roadmap.md) | stages, next steps, planned features |
| [Concept, principles and vision](docs/principles.md) | Homo symnoeticus, AI as a tool for people, a personal companion for everyone |
| [Technical disclosure](docs/technical-disclosure.md) | full architecture description published as prior art (English), with figures and the complete module network; archived on Zenodo: [DOI 10.5281/zenodo.25372133](https://doi.org/10.5281/zenodo.25372133) |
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
