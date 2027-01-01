# Rebuild modelled on the brain

**English** · [Deutsch](brain-rebuild.de.md) · [Español](brain-rebuild.es.md) · [Français](brain-rebuild.fr.md) · [Русский](brain-rebuild.ru.md) · [Back to README](../README.md)

## The whole brain as a model (since 18 December 2026)

*As of 20 December 2026. Current figures: [Brain network](../README.md#brain-network) and the map on the [website](https://lukas-kotsivos.github.io).*

**Plan.** Every part of the human brain becomes its own building block, with its model in the brain, its inputs and outputs and a source for each connection. Parts that exist on both sides of the brain exist once per hemisphere; the hemispheres exchange information only through the corpus callosum. A connection carries activity, inhibition or a modulating signal, and each connection has a delay. Before a block is built, a test is written that checks whether it does what its model does in the brain, using values measured in studies. The build follows the signal chain from the bottom up.

**Sections.**

| Section | State |
| --- | --- |
| Framework: all building blocks and connections in place | done |
| Wakefulness, body and neuromodulators | computing |
| Emotion | computing |
| Selection (basal ganglia) | computing |
| Memory and sleep | computing |
| Understanding language | computing |
| Seeing, with gaze control | computing |
| Thinking (frontal lobe) | computing |
| Hearing | computing; [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) |
| Speaking | computing |
| Understanding others | computing |
| Cerebellum, movement, body | computing |

**Reading through the eyes.** For a person, typed text is something seen, so it is for Anima too. Text passes the whole visual pathway: the light-sensitive cells of the retina, the optic nerve, the visual gate in the thalamus, the visual cortex with its layers for edges, colour and motion, the form pathway and finally the area in the left temporal lobe that recognises word forms. Only then does a word reach the vocabulary. A whole word cannot be read in one glance, because letters crowd each other in the visual field; Anima reads letter by letter with small jumps of the gaze. The windows that Anima reads come from [Second Sight](https://github.com/Lukas-Kotsivos/second-sight), which feeds their light into the retina like a retinal implant and their sound into the inner ear. [Telepathy](https://github.com/Lukas-Kotsivos/telepathy), a direct route for text into the vocabulary, is set up but switched off.

**Real conduction times.** Wherever human measurements exist, a connection carries the delay measured there: travel time along the fibre plus the switching time at the synapse, taken from stimulation recordings in patients. More than 1,200 connections now carry such delays. A fibre map of 1,065 people also showed 18 strong connections that were missing from the network; they have been added.

**Tests.** 1015 automated tests check the blocks built so far; on December 24, 2026, 1013 of them passed. The remaining two concern recognizing a person again. No block has yet run for hours together with the whole brain.

## First test bed (14 to 16 December 2026)

The following describes the first step of the rebuild, before the whole brain was modelled. A ready-made language model still phrased the replies at that time; since 27 December 2026 Anima's own speech centre does this and no language model is used any more.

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
| Hypothalamus | needs such as closeness, curiosity and rest as drives; reason to write on Anima's own initiative | built |
| Sleep | sleep pressure from unprocessed experiences and an inner clock; replay at night from which the small components learn | built |
| Autobiographical memory | self-image from experience; changes only at night and only after several pieces of evidence | built |
| Language memory | German and English dictionary from open word nets; everyday language as the main part, learned from conversations and reading | built |
| Reading and speaking (left) | meaning through anchors instead of word lists; the language model phrases from the thought packet and decides nothing | built |
| Auditory cortex | left: words through speech recognition; right: tone and voice print without a language model; unknown voices are recognised | built; hearing comes from the sister project [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing), connection open |
| Acting | all tools of the existing system; separate contexts for conversation, tasks and free time, and self-correction | built |
| Vision | camera with depth sensing and facial expression recognition | planned, once a camera is available |
| Body sense | state of the body as a sense of its own | reserved for a later robot body |

Each component can be switched off on its own or run in shadow mode, where it computes without having an effect. This allows every part to be compared with the previous behaviour.

**Test bed.** The rebuild is developed in a separate test bed next to the running system, which continues unchanged. The language model is a more strongly compressed version of Qwen 4 35B-A3B on the Strata inference engine (48 to 52 tokens/s). 230 automated tests check the components; a simulated run of 365 days stayed stable. The test bed has its own chat page and has been tried in real conversation since 14 December 2026. The switch-over happens only once it performs better there than the current system.

**Deliberately not adopted.** Spiking networks, which work with pulses like real nerve cells, were about 300 times slower on the processor in an experiment and not more accurate; they only become an option with dedicated hardware. A Hopfield memory was equally good but 6 to 15 times slower.
