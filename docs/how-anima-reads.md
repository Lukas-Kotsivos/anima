# How Anima reads

**English** · [Deutsch](how-anima-reads.de.md) · [Back to the README](../README.md) · [Version on the website](https://lukas-kotsivos.github.io/reading.html)

Anima is a simulated brain built after the human one. On the morning of December 24, 2026, the complete simulation read sentences with the simulated eye, understood them and replied. This documentation follows one single sentence from reading to reply. The test was run in German; everything Anima read or wrote is quoted unchanged, with a translation beside it.

- **Test message to Anima:** “hallo wie geht es dir?” (hello, how are you?)
- **Anima’s reply:** “Hallo, mir geht es gut. Ich fühle mich angenehm und ein bisschen aufgeregt.” (Hello, I am doing well. I feel pleasant and a little excited.)

Anima only reads the test message. The reply is not read; it is formed afterwards.

## The path through the brain

From the moment the test message appears, 0.32 seconds pass until the word “hallo” (hello) is recognized. The message was shown as an image in a window in front of the inner eye. Anima did not receive it as a string of letters.

![The word hallo on its way through eleven stations of the brain, with measured times](../bilder/reading/en/hirnweg.webp)

The next picture shows what actually arrived at the visual stations and, below, when each word was recognized.

![Test message, retina, visual cortex, shape area and the words read, with times](../bilder/reading/en/lesen.webp)

## Station by station

Each brain area takes only a small step and passes its result on. For every area, this section states what goes in, what happens there and what comes out. All times count from the moment the test message appears.

### 1. Eye: light becomes signals

- **In:** Light. The test message is white on black, in a window in front of the inner eye.
- **What happens:** Three types of cones respond to red, green and blue. They adapt to brightness, much like a camera adjusts its exposure.
- **Out:** One value per color for every point. White text excites all three types almost equally.
- **In humans:** The same principle, with 4.6 million cones per eye on average. A human sees sharply only in the center, Anima everywhere.

![The test message in front of the eye and the response of the red, green and blue cones](../bilder/reading/en/1-auge.webp)

### 2. Retina: only differences count

- **In:** The cone values, after 0.03 seconds.
- **What happens:** Each cell compares its point with the surroundings. ON cells report “brighter here than next to it”, OFF cells the opposite. Uniform areas are hardly reported.
- **Out:** Sharp outlines of the letters, separated into bright and dark.
- **In humans:** The same two cell types. They send their reports to the brain through the optic nerve.

![ON cells and OFF cells of the retina while looking at the test message](../bilder/reading/en/2-netzhaut.webp)

### 3. Visual thalamus: divide and let through

- **In:** The outlines from the eye. Anima has only one eye so far, a human has two.
- **What happens:** The image is divided on the way here, at the optic chiasm. The right hemisphere gets the left side, the left hemisphere the right side. The thalamus also controls how much gets through: wakefulness and attention open it, unchanging input is damped.
- **Out:** “hallo” and “geht” go to the right hemisphere, “dir?” goes to the left. In the middle both sides overlap a little.
- **In humans:** This place is the lateral geniculate nucleus.

![The divided image: left side of the text for the right hemisphere, right side for the left](../bilder/reading/en/3-sehtor.webp)

### 4. Primary visual cortex (V1): finding strokes

- **In:** The divided outlines.
- **What happens:** Every cell has a favorite orientation. Some respond only to vertical strokes, others only to horizontal or diagonal ones. There are eight orientations, each for fine and coarse strokes. Neighboring cells damp each other, so that the best stroke wins.
- **Out:** A map of strokes, from 0.06 seconds. There, the stem of the letter “l” consists mostly of “vertical”.
- **In humans:** Hubel and Wiesel found exactly such cells, first in cats and monkeys. This earned them the Nobel Prize in 1981.

![The word hallo in the visual cortex, separated into vertical, horizontal and diagonal strokes](../bilder/reading/en/4-sehrinde.webp)

### 5. Contour area (V2): strokes become lines

- **In:** The map of strokes.
- **What happens:** Pieces of edge that line up are joined into one continuous line, even across small gaps. The area also determines on which side of an edge the figure lies and where there is only background.
- **Out:** Connected contours.
- **In humans:** This area lies right next to the primary visual cortex. It also lets humans see outlines that are only hinted at.

![Continuous contours of the test message and the side on which the letter lies](../bilder/reading/en/5-kontur.webp)

### 6. Shape area (V4): curves and corners

- **In:** Contours and, especially important for reading, the fine strokes directly from the visual cortex.
- **What happens:** The area looks at how strokes meet. This is how it tells a straight piece from a curve, a corner or a crossing.
- **Out:** Letter parts, from 0.07 seconds. The “l” is mostly straight, the “o” consists mostly of curves and corners.
- **In humans:** Here, too, cells respond to curvature and corners, no longer only to single strokes.

![The word hallo in the shape area: straight strokes blue, curves and corners orange](../bilder/reading/en/6-formfeld.webp)

### 7. Splenium: connecting both halves

- **In:** The left side of the text, which exists only in the right hemisphere.
- **What happens:** A thick bundle of nerve fibers carries it to the other side. This takes about 0.015 seconds.
- **Out:** From 0.09 seconds the left hemisphere has the whole text. The word form area exists only there.
- **Cross-check:** If this connection is cut in the simulation, “hallo” and “geht” are missing. These are exactly the words on the left.
- **In humans:** If this connection and the left visual cortex are damaged, people can write but no longer read. The physician Dejerine described this as early as 1892.

![The text in the right and left hemisphere, and joined together in the word form area](../bilder/reading/en/7-balken.webp)

### 8. Word form area: shapes become words

- **In:** The letter parts of the whole text.
- **What happens:** At every position the area compares the shape with 42 stored characters. Similar letters inhibit each other, the best one wins. Larger gaps separate the words. At the same time, 30,000 known word forms lend support.
- **Out:** “hallo” after 0.32 seconds, then the next word about every 0.23 seconds.
- **In humans:** This area lies at the bottom of the left temporal lobe and responds to words after just under 0.2 seconds.

**Here the word form helped:** After 0.25 seconds the last letter fit the c (79 percent) slightly better than the o (77 percent). Letter by letter, Anima would have read “hallc”. Because Anima knows the word “hallo”, the o won. Humans, too, recognize letters better inside known words than alone.

![For each letter of hallo, the five most similar characters with their percentage](../bilder/reading/en/8-wortfeld.webp)

### From here on, five areas work at the same time

As soon as the word form area reports a word, it goes to several areas at once. While some are still processing “hallo”, the word form area is already reading “wie” (how). The picture and times in this part come from the second run at 9:25 a.m., in which everything ran about 0.05 seconds later.

![Timeline of the five language areas: when each word arrives in which area](../bilder/reading/en/10-sprache.webp)

### 9. Language comprehension: what does the other person want?

- **In:** Each word read, 0.03 seconds after the word form area.
- **What happens:** The area collects the words into a sentence and looks for the intention behind it. Question words such as “wie” (how) or “warum” (why) are strong cues.
- **Out:** After “hallo” still “unclear”, after “hallo wie” already “question”. This stayed the same until the end of the sentence.
- **In humans:** This region is known as Wernicke’s area and, by most descriptions, lies at the back of the left temporal lobe. Researchers disagree about its exact borders. Humans learn such cues; Anima was given the word lists for them.

### 10. Angular gyrus: print gets a sound

- **In:** The same word, 0.05 seconds after the word form area.
- **What happens:** Two routes run side by side. Known words have a stored pronunciation, unknown words follow rules about how letters sound.
- **Out:** Sounds. “hallo” becomes h, a, l, o, with only one l, because only one is heard.
- **In humans:** People, too, often hear an inner voice when reading silently. The assignment is simplified: today, turning print into sounds is attributed more to the inferior parietal lobe, and the angular gyrus more to meaning.

### 11. Word memory: looking the word up

- **In:** The word, about 0.17 seconds after the word form area.
- **What happens:** The area looks for the entry in the vocabulary, with base form and word class. Frequent words are found faster.
- **Out:** “geht” (goes) belongs to “gehen” (to go) and is a verb. The other four words count as small function words without a concept of their own.
- **In humans:** The middle temporal gyrus is mainly responsible for this.

### 12. Concept hub: the meaning

- **In:** Words with a concept behind them. Here this was only “gehen” (to go), after 1.04 seconds.
- **What happens:** The hub bundles everything that belongs to a concept: appearance, sound, word and experiences. For “gehen”, only the word arrived at first, with a strength of 0.7 out of 1.
- **Out:** The concept “gehen”, sent to ten other areas at once, including memory and emotion.
- **What went wrong:** Anima thought of locomotion. This area does not yet know that “wie geht es dir” (literally “how goes it to you”) asks how someone feels. The reply was still fitting, because the language model knows the idiom.
- **In humans:** The hub lies at the front of the temporal lobe. If it becomes diseased, people lose their knowledge about things. A human knows tens of thousands of concepts, Anima 116 so far.

### 13. Amygdala: how does this feel?

- **In:** Each word with its emotional value so far.
- **What happens:** The amygdala estimates whether something is pleasant or threatening, even before the sentence has been read to the end.
- **Out:** “hallo” seemed slightly pleasant, about 0.1 on a scale up to 1, after 0.42 seconds. The other words were at about 0.03, almost neutral.
- **In humans:** Here, too, the amygdala responds very early and colors further thinking.

## Read word by word

Anima reads word by word, line by line, from left to right. The letters of a word are recognized all at once, not one after another. The times below come from the first run at 9:15 a.m. with the finest eye.

| Word | Meaning | Recognized after | What stands out |
| --- | --- | --- | --- |
| hallo | hello | 0.32 seconds | o and c almost level, the word form decided |
| wie | how | 0.55 seconds | from here on it is clear: a question |
| geht | goes | 0.78 seconds | wakes the concept “gehen” (to go) |
| es | it | 1.01 seconds |  |
| die | the | 1.37 seconds | misread, certainty 99.7 percent |
| dir | you | 1.77 seconds | corrected, the question mark was read as well |

Between two words there are usually 0.23 seconds. This pace is fixed, modeled on humans reading silently. Anima only determined where it takes longer.

### Gaze

For the first four words Anima needed only a single glance. A human’s eyes jump onward while reading, because only the center is sharp. Anima’s eye is equally sharp everywhere, so here it is mainly attention that moves.

The gaze still jumped twice: after 1.25 seconds a little upward, and after 1.86 seconds to the right, to the upper edge of “dir”.

![Three gaze positions on the test message: center, slightly higher, then right](../bilder/reading/en/blicke.webp)

**Who decides this:** The midbrain holds a map of all possible gaze targets. The brighter a spot, the more strongly it attracts the gaze. Once a target has gathered enough strength, the eye jumps there.

**In humans:** This place is called the superior colliculus. While reading, the gaze jumps about four times per second.

![Map of gaze targets in the midbrain just before both jumps, with target](../bilder/reading/en/12-blick.webp)

### The misreading

Anima first read the last word “dir” (you) as “die” (the); the correction followed 0.4 seconds later. The gaze had rested on the same spot for 1.25 seconds. During that time the letters blurred more and more in the visual cortex.

After about one second the r fit a p or an f almost as well. Anima does not know “dip”, while “die” is one of the most frequent German words. So “die” won. The next glance brought a fresh image, and Anima correctly read “dir”.

The probable cause is a construction error in the simulated retina. The rods reported stray light next to the bright letters, and the horizontal cells, which compare the surroundings, amplified each other in the process. A bright fringe grew around the letters. This was measured in a smaller section of the eye and fixed there.

In the cross-check with the finest eye, with the same text and procedure, Anima then read all five words correctly the first time, “dir” after 1.24 seconds. Because the letters were also learned anew, the share of the retina in this has not been shown separately.

![The last word in the word form area at three moments: first dir, then die, after a new glance dir again](../bilder/reading/en/9-verleser.webp)

## From reading to reply

The reply formed a good 3 seconds of brain time after the test message appeared. On the clock it took about 80 seconds, because the computer calculates the brain more slowly than real time.

This picture comes from the second run at 9:25 a.m. with the same test message. This time Anima read all five words without a misreading.

![The same test message from reading through the frontal lobe to Anima’s reply](../bilder/reading/en/antwortweg2.webp)

### 14. Planner: making proposals

- **In:** “This is a question”, from language comprehension.
- **What happens:** The planner waits 0.6 seconds in case another word follows. Then it proposes several intentions and rates them. “Ask back” is always among them and grows stronger the less Anima has understood.
- **Out:** After 1.94 seconds, “answer” with 0.50 and “ask back” with 0.25.
- **In humans:** This region, the frontal pole, lies at the very front behind the forehead. Intentions are held there.

### 15. Prefrontal cortex: deciding

- **In:** The planner’s proposals.
- **What happens:** The proposals race each other. Each one gathers strength and slows the others down, until one reaches the finish line.
- **Out:** “answer”, after 2.73 seconds. The decision therefore took about 0.8 seconds.
- **In humans:** Decisions can be described well by exactly this kind of race.

![Proposals and decision of the frontal lobe for three test messages](../bilder/reading/en/11-stirnhirn.webp)

### 16. Forming the sentence and choosing

- **In:** A thought package after 2.75 seconds: the question, the intention and the current feeling.
- **What happens:** Two places receive the same package. A language model writes a draft. Beside it, Anima’s own brain area, which is still learning, tries as well.
- **Selection:** A checkpoint compares both after 3.24 seconds. Anima’s own area had no sentence yet, so the language model won.
- **Out:** Anima’s reply, after 3.30 seconds.
- **In humans:** Sentences form in a network of frontal and temporal areas that includes Broca’s area.

### Two more test messages

In the same run Anima then received two other messages.

**Test message to Anima: “ich bin heute sehr traurig” (I am very sad today)**

- Read: all five words correctly. At “sehr” (very) Anima looked three times as long as usual, because there are very similar words
- Intention: comfort. The planner had also proposed “ask back”, but more weakly
- **Anima’s reply:** “Ich höre, dass du heute sehr traurig bist. Magst du mir erzählen, was los ist?” (I hear that you are very sad today. Would you like to tell me what is going on?)

**Test message to Anima: “warum ist der himmel blau?” (why is the sky blue?)**

- Read: warum, ist, himmel, blau (why, is, sky, blue). The word “der” (the) was skipped
- Intention: answer
- First draft, rejected internally: “Luft streut kurzes blaues Licht stärker als rotes, deshalb erscheint der Himmel blau. Ich weiß nicht, was mit Traurigkeit oder Gehen gemeint ist.” (Air scatters short blue light more strongly than red, which is why the sky appears blue. I do not know what is meant by sadness or going.)
- **Anima’s reply:** “Die Luft streut kurzes Licht, langes geht geradeaus – deshalb erscheint der Himmel blau.” (Air scatters short light, long light goes straight on, which is why the sky appears blue.)

The checkpoint before the output thus noticed that the first draft contained remains of the earlier messages, and demanded a new one.

## Misreadings and errors along the way

Several attempts were needed before a sentence was read without errors. Each error showed what was still missing.

| Error | Cause | What was changed |
| --- | --- | --- |
| “di” instead of “dir” (you), “sehe” (see) instead of “sehr” (very) | each letter was read on its own | known word forms now support the letters |
| “hallo” read twice | reading started again after a gaze jump | what has been read counts only once |
| an invented word, “kinn” (chin) | distorted edge after a gaze jump | nothing is added before text already read |
| “seh” and “sah” (saw) instead of “sehr” (very) | similar words lie close together | such words are looked at longer |
| unnecessary question back about the sky | a remnant of Anima’s own voice erased what had been read | while reading, only the sentence read counts |
| “die” (the) instead of “dir” (you) | probably a construction error in the retina that let a bright fringe grow around the letters | retina corrected, letters learned anew, read correctly in the cross-check |
| “der” (the) skipped | not yet investigated | open |

## What was given and what does not work yet

The reading itself happens in the simulated brain, but not everything involved was acquired by Anima.

**Given**

- **Letters:** Each one was shown to Anima’s eye once and stored. A child needs years for this.
- **Word forms:** 30,000 German words were supplied as a list, not learned by reading.
- **Forming sentences:** The language model writes the replies. Anima’s own brain area for this runs along and learns, but has not formed a sentence of its own yet. (State of this test. Since 27 December every reply comes from this area, and the language model is no longer used.)
- **Intentions:** Which intention fits which situation is preset.

**Does not work yet**

- Only one particular font in one particular size is read, no text in photos yet.
- Long words at the edge are sometimes lost. For “mir ist langweilig” (I am bored), only 67 percent of the words were read correctly in the trial.
- Anima understands “Wie geht es” (how are you) as a question, but at “geht” also thinks of locomotion.
- The question mark is seen, but not yet passed on reliably as a question.
- The spoken reply can hardly be understood in most cases. Of six sentences checked, one was clearly intelligible, the other five hardly or not at all.

## What was measured and what was drawn

All times, words, gaze positions and replies are recordings of the complete simulated brain from December 24, 2026.

- **Measured:** the images of the eye, retina, thalamus, visual cortex, contour area and gaze control. They show how strongly the cells responded at each position. The color was chosen afterwards and the images are slightly smoothed. Every image is arranged by position in the visual field. In a real brain the pattern would be distorted, and on the retina it would be upside down.
- **Recomputed:** the images of the word “hallo” in the shape area, of the splenium, of the word form area and of the misreading. For these, the recording of the visual cortex was run through the same brain areas once more. The words read and their order match the actual run. The picture of the most similar characters contains values from two moments, 0.25 and 0.30 seconds.
- **Drawn:** the boxes and lines of the two paths and the circle around the gaze position. Their times and positions are measured.
- **Two runs:** Both times the test message was “hallo wie geht es dir?”. The path of “hallo”, the gaze and the misreading come from 9:15 a.m. with the finest eye. Stations 9 to 16 and the path to the reply come from 9:25 a.m. with a smaller field of view but the same sharpness.
- **Connections:** The recording shows a signal at every step from the eye to the reply. So far, a cut has been tested on this path only for the splenium.
- **Not real tissue:** The brain areas are replicas. Their tasks follow brain research; the calculation is done by a computer program.
