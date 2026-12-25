# Roadmap

**English** · [Deutsch](roadmap.de.md) · [Español](roadmap.es.md) · [Français](roadmap.fr.md) · [Русский](roadmap.ru.md) · [Back to README](../README.md)

*As of 25 December 2026. Counts as in the map on the [website](https://lukas-kotsivos.github.io), which always shows the current state. Anima is not finished.*

Anima is being rebuilt as a computational model of the whole brain (see [Rebuild modelled on the brain](brain-rebuild.md)).

## The main stages

1. **Framework.** 612 building blocks and their connections set up after the brain's model. This now also includes smell, taste, balance and the spinal cord. *In place.*
2. **Zone by zone.** 607 blocks already compute, 5 are only set up so far. *In progress.*
3. **Thinking.** Sequences in memory, ripples during sleep, an inner voice and noticing when the mind wanders. Some values are still set rather than measured. *Computing.*
4. **Connecting.** All 3,477 connections were checked one by one: disturb the signal and see whether the receiver changes. 2,489 are proven to have an effect, 84 arrive but are not used yet, 33 are silent, and for 871 the test could not show an effect yet. Measured on the evening of December 24; that afternoon, 294 were still unused. *In progress.*
5. **Whole-system test.** On December 24, 2026, all blocks ran together for the first time. This was not possible on the previous hardware; a private supporter has provided a dedicated AI computer for it. The first large test with four messages has been passed; most recently, Anima read 23 messages in turn with a book. *Started.*
6. **Training.** Single parts already practise on their own: letters, faces, speech sounds. The whole brain learns as one once all parts stand and have been tested together. *Still to come.*
7. **Camera.** The visual pathway already computes. Anima first practises depth vision on image pairs; a real camera as the eye comes after that. *Still to come.*

**Long-term goal:** embodiment on a robotic platform (see [Vision](principles.md)).

There are no fixed dates. Some stages run side by side.

## What has been measured

- **22 of 23** messages read correctly, on the morning of December 25
- **3.1 s** from sending to the reply on average, down from 80 to 95 s on the morning of December 24
- **About 2 s** of computing per second of brain time, 1.6 to 2.3 depending on the run; real time would be 1 s
- **about 91%** of new pictures correctly told apart as face or object

## What does not work yet

- **Understanding spoken sentences.** Since 25 December, Anima has understood single spoken questions well enough for a fitting reply: the German “Wie geht es dir?” (How are you?) came through as “wie geht ihr”, and the reply was “I’m fine, thanks.” This is not reliable. With an unfamiliar voice, about half of the words are still misunderstood. The test used synthetic voices from sound files, no microphone.
- **Speaking clearly.** Of six spoken sentences, one was clearly intelligible.
- **Forming sentences without the language model.** In use, the language model still writes every reply.
- **Recognizing the same person.** In a different photo, the same person is not yet reliably recognized.
- **Replying fittingly in every run.** Most replies fit. In a test with the whole brain, Anima understood “nicht” (not) and “kein” (no) correctly in 9 of 10 messages. “I am not looking forward to it” was misunderstood, as joy.

## Two speech systems side by side

Anima has two ways to form a sentence: a speech centre modelled on the brain and a local language model. This lets Anima learn while the replies stay good.

- **Anima’s speech centre.** Modelled on the brain. It is meant to learn from every conversation and to be faster than the language model at what has been learned.
- **Local language model.** A ready-made AI on the same computer. It replies well from the start and is also the example the speech centre learns from.

**Who replies is meant to depend on what has been learned**:

- **Not yet learned.** The language model replies. The speech centre silently tries the same sentence and learns from the comparison.
- **Learned and coherent.** The speech centre replies on its own. With every topic learned it takes over more, and the language model less and less.

In use, every reply comes from the language model. In its second test in the whole brain, the speech centre answered eight of eight practised messages fittingly without the model. The first sentence came after 3.2 seconds on average, with the language model after 3.0.

## Learning to speak in four stages

The order follows a child: first hearing, then babbling, then words, then sentences. Each stage provides what the next one needs.

1. **Hearing** (*in progress*). Anima practises speech sounds on sentences from five synthetic voices and 108 real readers, about 25 hours in total. For an unfamiliar synthetic voice, 63 of 100 sound moments are now right, up from 52 that morning. What helped most was fixing a fault right behind the auditory nerve. In the whole brain, the reply to a spoken question came after 3 to 3.6 seconds.
   - Why: Babies tune in to the sounds of their language between six and twelve months of age. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Next test: Unfamiliar voices that were not part of the practice, with sentences that were not either. Goal: a spoken “How are you?” gets the start of a reply after one to two seconds.
2. **A voice** (*next*). Anima babbles, listens to the result and moves closer to a model voice.
   - Why: Hearing babies form clear syllables within the first ten months, deaf babies do not. Hearing one’s own voice is part of learning to speak. ([Oller, Eilers 1988, Child Development](https://digitalcommons.memphis.edu/facpubs/15707))
   - Next test: An independent speech recognizer writes down what it understands. The intelligible sentences are counted.
3. **Words** (*planned*). First Anima repeats words that were heard, then chooses fitting words independently.
   - Why: Children compare their sounds with what they have heard until the two match. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Next test: Repeated words have to be intelligible, chosen words have to fit the situation.
4. **Sentences** (*in progress*). Anima’s speech centre now builds sentences word by word, first in writing. In test runs it mostly answers practised questions fittingly. It has been tested in the whole brain three times and is not in use yet. When someone objects, it checks the sentence first: it kept two correct sentences and stopped using one that had been taught wrong on purpose. The language model serves as the example, as parents do for a child.
   - Why: Sentences need words, and words need sounds. As long as Anima’s voice is unintelligible, it is not used as a model.
   - Next test: A race: the speech centre and the language model get the same question again and again, as a message, spoken, and about a book passage. What counts is how often the speech centre produces a sentence, whether it makes sense and fits the topic, and how fast it arrives. Different wording is allowed. Slightly changed questions show whether Anima understands or only memorizes.

### Five kinds of feedback for the speech centre to learn from

All five are connected and being tried out in test runs, each at the place where brain research describes it. Whether speech errors are noticed mainly in the temporal lobe or in the cingulate cortex is debated, so Anima gets both.

1. **Posterior temporal area, close to the auditory cortex.** Compares the intended with the heard sentence and reports the difference to the speech centre. ([Hickok, Houde, Rong 2011, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC3057382), [Roelofs 2020, Journal of Cognition](https://pmc.ncbi.nlm.nih.gov/articles/PMC7473215))
2. **Anterior cingulate cortex.** Notices when two replies contradict each other. ([Nozari, Dell, Schwartz 2011, Cognitive Psychology](https://pmc.ncbi.nlm.nih.gov/articles/PMC3135428); presumed location)
3. **Dopamine from the midbrain.** Strengthens connections that led to a successful sentence. ([Gadagkar et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC5464363); measured in singing zebra finches)
4. **Cerebellum.** Predicts the next word and helps with the timing of speech. ([Lesage, Hansen, Miall 2017, Journal of Neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC5490062), [Ackermann, Mathiak, Riecker 2007, Cerebellum](https://dx.doi.org/10.1080/14734220701266742))
5. **Sleep.** Consolidates newly learned words. ([Friedrich et al. 2015, Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC4316748); measured in children aged 9 to 16 months)

## Replying faster, seeing better

Everything that concerns vision has to work for the whole visible world, not only for text.

1. **Thinking while still reading** (*in use*). Deciding and phrasing begin while Anima is still reading. They used to come one after the other and took about three seconds. With 23 messages on the morning of 25 December, the reply began 3.1 seconds after sending on average.
   - Why: People already plan their answer while the question is still being asked. ([Bögels, Magyari, Levinson 2015, Scientific Reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC4525376/))
   - Next test: The same messages before and after, on the same computer.
2. **Showing the reply piece by piece** (*in use*). The first finished sentence appears at once, without waiting for the rest.
   - Why: In conversation, what matters is when a reply begins, not when it ends.
   - Next test: Measured separately: time to the first word and to the whole reply.
3. **Reading along while someone types** (*in use*). Anima sees the message while it is being written, including what gets deleted. The reply only comes after sending, and reading along can be switched off.
   - Why: Reading is the longest part of the wait. By reading along, it is almost done when the message is sent.
   - Next test: Time from sending to the first sentence in long conversations. Over 18 messages in a row the pace stayed the same.
4. **Recognizing what kind of text it is** (*in use*). Anima replies to a message, but only reads a book and remembers what it says. In the test no book sentence got a reply, and questions about the story were mostly answered correctly. So far Anima is told that a book is there; the text alone does not reveal it yet.
   - Why: People read the same text differently depending on whether they take it for a story or a news report. ([Zwaan 1994, J. Exp. Psychology: LMC](https://genreacrossborders.uwaterloo.ca/biblio/effect-genre-expectations-text-comprehension))
   - Next test: The question “What did you just read?” in the middle of a book. So far Anima still names the last message.
5. **Sharp centre and prediction** (*experiment*). The eye becomes coarser towards the edge. What looks blurred there is completed by expectation from the sentence. Anima already recognizes words from the corner of the eye. The sharp centre is not built in yet; measured, it saves 10 to 20 percent of the computing time for seeing.
   - Why: People pick up the next word beside the point of gaze and skip about a third of all words, especially predictable ones. ([Rayner et al. 2011, J. Exp. Psychology: HPP](https://pmc.ncbi.nlm.nih.gov/articles/PMC3543826))
   - Next test: Four versions compared: as today, sharp centre only, prediction only, both. Tested with text, faces, objects, everyday scenes and motion.
6. **Fast gaze reflex** (*planned*). Something new at the edge attracts the gaze at once. Today this takes up to a second, and the gaze sometimes goes the wrong way.
   - Why: A short route through the midbrain triggers fast gaze jumps. Monkeys lacking the superior colliculus there no longer make express saccades. ([Schiller Lab, MIT](https://web.mit.edu/bcs/schillerlab/research/B-EyeMovements/B3-6.html))
   - Next test: A face appears beside the point of gaze. The goal is about 0.2 seconds and the right direction.
7. **A second eye and depth vision** (*planned*). So far Anima has one eye. A second one will be added and practise with slightly shifted image pairs.
   - Why: The brain gains depth from the difference between the two images. The first cells for this are in the visual cortex. ([Cumming, DeAngelis 2001, Annual Review of Neuroscience](https://www.cns.nyu.edu/csh/csh04/Articles/Cumming_DeAngelis_2001.pdf))
   - Next test: Image pairs with known distances: which object is closer?

## Only an experiment: faster brain time

Reading, thinking and deciding could run up to four times as fast as in humans. That would be a deliberate departure from the model. It is tested separately from the running version. In the first experiment the reply came only 17 percent sooner, and Anima misread words. It will not be adopted like this.
