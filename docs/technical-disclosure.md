# Technical disclosure: a brain-modelled modular architecture for an artificial companion ("Anima")

**Version 1.1, published 20 December 2026.** Replaces version 1.0 of 18 December 2026; everything disclosed in version 1.0 remains disclosed.
**Author:** Lukas-Kotsivos (owner of github.com/Lukas-Kotsivos)
**Licence:** CC BY-NC-SA 4.0 (this text and its figures). Program code in related repositories: PolyForm Noncommercial 1.0.0.
**Archived versions:** Zenodo, all versions under DOI [10.5281/zenodo.25372133](https://doi.org/10.5281/zenodo.25372133); version 1.0 (18 December 2026): DOI [10.5281/zenodo.25372134](https://doi.org/10.5281/zenodo.25372134). Version 1.1 (20 December 2026): DOI [10.5281/zenodo.25460783](https://doi.org/10.5281/zenodo.25460783).
**Related public repositories:** https://github.com/Lukas-Kotsivos/anima (documentation, public since 5 December 2026), https://github.com/Lukas-Kotsivos/true-hearing (auditory pathway, code, public since 15 December 2026), https://github.com/Lukas-Kotsivos/second-sight and https://github.com/Lukas-Kotsivos/telepathy (descriptions of the two add-ons in section 11).

**Purpose of this document.** This is a technical disclosure. It describes the architecture in enough detail that a person skilled in software engineering and computational neuroscience can build it, and it is published deliberately so that the described methods, systems and their variants are part of the public state of the art from the date above. It makes no claims of patent rights.

Status is stated honestly throughout: "built" means code exists and has automated tests; "planned" means a blueprint exists. The disclosure covers the architecture as designed, whether or not every part is already built.

**Changes in version 1.1.** New: link delays taken from human measurements (section 7); vision and reading through the modelled visual pathway (section 10, Fig. 5); the retinal window add-on "Second Sight" and the switched-off direct text slot "Telepathy" (section 11); planned extensions of memory, sleep and inner speech (section 14). Updated: emotion formation (section 12), counts, hemisphere assignment, distribution figures and status (sections 1, 4, 5, 16, 18). In the network, 18 links found in a human tract atlas were added, two collective modules (amygdala as a whole, speech pathway as a whole) were removed in favour of their sub-modules, the separate store of named emotions was removed (section 12), three brainstem modules for heart rate were added, and the eye became uniformly sharp with a zoom (section 10.1).

---

## Contents

1. Summary
2. Problem and general idea
3. Modules: one program per brain part
4. Network description file as single source
5. Two hemispheres, midline and commissures
6. Common link format
7. Conduction delays from human measurements
8. The language model as the speech area only
9. Auditory pathway in six stages
10. Vision and reading through the visual pathway
11. Add-ons: Second Sight and Telepathy
12. Emotion formation
13. Thinking loop and action selection
14. Further processes across modules
15. Build and verification procedure
16. Distribution over several computers
17. Variants and alternatives
18. Current status
19. Annex and references

---

## 1. Summary

An artificial companion is built as a network of many small, separate programs ("modules"). Each module computes the function of one identifiable part of the human brain (for example the inferior colliculus, the basolateral amygdala, the mediodorsal thalamus) and is connected only to the modules that its biological model is connected to. The network currently comprises 403 brain-part models, which, with paired parts instantiated once per hemisphere, give **572 running modules and 3,268 named links** (2,116 links before hemisphere doubling). Three technical add-ons that are not brain parts (zoom, section 10.1; Second Sight and Telepathy, section 11) add 3 modules and 14 links.

Key elements disclosed:

- **one module per brain part**, each file starting with a machine- and human-readable connection header ("RECEIVES FROM / SENDS TO"), each module having a test that compares its behaviour with a value from the neuroscientific literature, plus a counter-test;
- **a single text file describing the whole network** (zones, areas, modules, links with timing and justification, multi-step processes), from which code skeletons, an interactive 3D map, build plans and tests are generated;
- **two hemispheres with a midline**, where each paired brain part is programmed once and started twice with a parameter `side`, and where, as the target design, the two hemispheres exchange data only through modules that model the commissures (corpus callosum sections and the anterior, hippocampal, posterior and habenular commissures);
- **a common link format** with clocks, value types, biological conduction delays carried by the link, and empty "slots" with resting values for not-yet-built partners;
- **a language model restricted to the role of the speech area**: it phrases the output, while what is said is decided outside the model and handed over as a short "thought packet";
- **an auditory pathway in six stages** from ear to auditory cortex, computed chunk by chunk for live listening, with top-down feedback;
- **emotion formation** from amygdala, hypothalamus/brainstem, hormones, insula and a prefrontal regulator, with felt emotion arising in the insula, a word for a feeling only when the feeling is named, with learned emotion words, and with the result acting on the language model as a direction rather than as written rules;
- **link delays from human measurements**: fibre conduction time plus synaptic switching time, taken from a human tract atlas and from intracranial stimulation recordings, carried on about 1,200 links;
- **reading through the visual pathway**: displayed or typed text is an image that passes retina, visual thalamus, visual cortex, form pathway and the visual word form area before any word reaches the vocabulary, letter by letter with saccades;
- **a retinal window add-on** that draws application windows, anchored in world coordinates, onto the modelled photoreceptors and feeds their sound into the modelled inner ear, and **a direct text slot** that is switched off and tags the origin of every word it would deliver;
- **a thinking loop** of prefrontal cortex, striatum, internal globus pallidus and mediodorsal thalamus with release, brake and emergency brake and dopamine-based learning;
- **distribution** of the same module network over one, two or three computers without changing any module.

## 2. Problem and general idea

Current conversational AI systems are a single large model that perceives, knows, decides, feels (if at all) and speaks in one pass. Behaviour is shaped by text instructions. This makes behaviour hard to inspect, hard to change in one place, and unlike a human in timing (for example, emotional reactions that come before understanding, or listening while planning a reply).

The general idea is to copy the **functional organisation of the human brain** onto a computer: what each brain part does, what it is connected to, how fast signals travel and in what order things happen. The brain is not copied cell by cell. Each brain part is replaced by a computation step that reproduces its measurable input-output behaviour ("computation step modelled on ..."). There are two deliberate deviations from the human model: language production, for which a pretrained language model is used (section 8), and the eye, which is equally sharp everywhere and gets sharpness on one point from a zoom (section 10.1). Heard words are to be recognised by a word recognition module of its own (set up, not yet computing from real sound; section 9); written text is recognised through the modelled visual pathway (section 10).

## 3. Modules: one program per brain part

**3.1 Granularity.** One module corresponds to one nucleus, area or functional subdivision as found in neuroanatomy textbooks (for example: cochlear nucleus split into bushy, stellate, octopus and fusiform cell populations; amygdala split into lateral, basal, central and other nuclei; basal ganglia split into striatum, GPe, GPi, STN, SNc; auditory cortex split into core, belt and parabelt per hemisphere). Zones are grouped as: senses and outputs, technology (non-brain helpers), language model, brainstem, cerebellum, diencephalon, limbic system, basal ganglia with reward system and basal forebrain, corpus callosum and commissures, insula, temporal lobe, parietal lobe, occipital lobe, frontal lobe, and cortex-wide networks (including rhythms used as a shared clock).

**3.2 One file per module, connection header first.** Every module file begins with a comment block listing all incoming links ("RECEIVES FROM") and all outgoing links ("SENDS TO") by their link names, followed by the biological model and a short description of the computation. The header is generated from the network description file (section 4) and regenerated when the network changes; it never overwrites the computation of a module that is already built.

**3.3 Interface of a module.** A module has: a parameter `side` (left, right, or none for midline parts), a reference to the shared clock, an input slot per incoming link (each with a defined resting value), and a step function that produces one value per outgoing link per tick of that link's clock. Modules never call each other directly; they only read and write links.

**3.4 Test per module against the biological model.** Each module has a test written before its computation step: a stimulus, a measurement, a target value taken from the literature with source, a tolerance, and a counter-test. The counter-test shows that the module does **not** do something its model does not do, or that the expected effect at the target disappears when the module is switched off. Examples: the outer/middle ear filter raises the band around 3 kHz and damps very loud sounds after about 60 ms (stapedius reflex); the auditory nerve shows strong phase locking up to about 1 kHz and only envelope above (a model simplification); the lateral lemniscus suppresses an echo arriving 2 to 20 ms after the first onset; the auditory thalamus passes new sounds fully and repeated ones weaker; the working memory holds a small fixed number of items; the secondary visual cortex produces an illusory edge for a Kanizsa triangle; saccade duration grows with amplitude from about 25 to 96 ms. Chain tests span several modules, for example "a bang reaches the amygdala before the sentence content does".

**3.5 Status levels per module and per link.** Modules carry a status (keyword in the network file in brackets): exists in the brain but nothing on our side yet (`planung`), blueprint exists (`geplant`), free slot for later (`steckplatz`), set up, skeleton outputs resting values (`angelegt`), in construction (`imbau`), built but untested (`ungetestet`), tested and being improved (`verbessern`), finished (`fertig`), exception (`ausnahme`, the language model), technology, not a brain part (`technik`). Links carry: missing (`fehlt`), planned (`geplant`), slot (`steckplatz`), set up (`angelegt`), in construction (`imbau`), working (`wirkt`), detour (`umweg`: wired differently from the brain for now; will be replaced).

**3.6 Shadow mode and envelope modules.** Every module can be switched off or run in shadow mode, in which it computes but has no effect, so its output can be compared with the previous behaviour. Older coarse modules (for example "amygdala as a whole" next to its nuclei) are kept as envelopes that only combine the outputs of their sub-modules until all sub-modules exist, so nothing is computed twice; then the envelope is removed (the amygdala envelope was removed in version 1.1).

## 4. Network description file as single source

The whole brain network is described in one plain text file (published in English as `brain-network-modules.txt` in the annex, 406 module descriptions (403 brain-part models and 3 add-ons) and 2,128 link entries before hemisphere doubling). The keywords are German; their meaning: `ort` = position, `macht` = what the zone does, `vorbild` = biological model, `tut` = what the module does, `zeit` = timing, `warum` = justification, `kette` = chain. Syntax:

```
ZONE id | Name | Colour | ort: x y z | Position in the head | macht: what the zone does
  BEREICH id | Name | ort: x y z
    BAUSTEIN id | Name | Status
      vorbild: real brain part
      tut: what the module does
    -> target | what the link carries | Status | zeit: conduction or reaction time | warum: justification with literature source
ABLAUF Title | Description | kette: a>b, b>c, ...
```

`ZONE` is a large brain zone, `BEREICH` a part of it, `BAUSTEIN` a module, `->` a link, `ABLAUF` a multi-step process expressed as an ordered chain of links. Coordinates place each element at its anatomical position in the head.

Worked example (from the annex):

```
    BAUSTEIN thal | Gate and habituation | verbessern
      vorbild: Auditory thalamus, ventral part of the medial geniculate body (MGv), main route to the primary auditory cortex
      tut: Lets through what is new and dampens what stays the same.
    -> links | Auditory signal | imbau | warum: In the brain everything heard reaches the auditory cortex via the auditory thalamus. ...
    -> rtn | Copy of the auditory signal to the reticular shell | angelegt | warum: Every thalamic relay cell gives off a collateral to the reticular shell ... (Pinault 2004).
```

The header generated from it into the module file of the left instance reads, in structure:

```
# ===== CONNECTIONS (generated from the network file, do not edit) =====
# Module: Gate and habituation (thal), side: left
# RECEIVES FROM:
#   <- Inferior colliculus (colli): auditory signal  [working]
#   <- Reticular shell (rtn__l): inhibition  [set up, empty]
# SENDS TO:
#   -> Left auditory core (links): auditory signal  [in construction]
#   -> Reticular shell (rtn__l): copy of the auditory signal  [set up, empty]
# ===== END CONNECTIONS =====
```


From this one file the following are generated automatically: (a) an interactive 3D map of all modules and links with filters by build status and by hemisphere; (b) module file skeletons with connection headers; (c) the build plan with a test per module and the build order; (d) consistency checks, for example modules without input, cross-hemisphere links that bypass the commissures, or links that bypass the thalamus. A version without private content is published; translations are kept in step.

## 5. Two hemispheres, midline and commissures

See Fig. 1.

![Fig. 1](disclosure/fig1-hemispheres.png)

**5.1 Assignment.** Each brain-part model is assigned to one of: paired (exists in both hemispheres; 169 models), left only (43, mainly reading, language comprehension and speech planning, including the language model as the exception), right only (32, mainly tone of voice, voice identity, prosody, faces, the thoughts of others, music, spatial functions and stopping), midline (159: brainstem, senses and outputs, parts of diencephalon and cerebellum, the commissures and technology). Paired models run twice. Total: 2 × 169 + 43 + 32 + 159 = 572 running modules; the three add-ons run once each on the midline. The assignment follows the anatomy: parts that exist as a pair of left and right structures are paired; cortical areas with a clearly lateralised function in most right-handed adults are left-only or right-only; unpaired structures on the midline are midline.

**Doubling rule for links.** A link between two paired models is duplicated per side (`a__l>b__l`, `a__r>b__r`). A link from a paired model to a left-only or right-only model connects only the instance on the same side. A link between a paired and a midline model connects both instances. A link between the two sides is only allowed through a commissure module.

**5.2 Code once, run twice.** A paired brain part has exactly one implementation and is started twice with `side=left` and `side=right`. Where the biological model differs between hemispheres (for example the left auditory cortex resolves time more finely, the right one pitch), this is a setting of the instance, not a second implementation. Link names of paired instances get the suffix `__l` or `__r` (for example `colli>thal__l` from the single midline colliculus model to the left thalamus instance; `thal__l>links` from there to the left auditory core, id `links`).

**5.3 Only via commissures.** In the target design, instances of the left and right hemisphere never exchange data directly. (In the current network file 25 links still connect left-only and right-only modules directly; they are flagged and are to be re-routed through commissure modules.) Every cross-hemisphere link goes through a commissure module: corpus callosum in sections (after Hofer and Frahm 2006: rostrum and genu for the frontal lobe, body for speech planning and movement, posterior body for body sense and space, isthmus for hearing and the inferior parietal lobule, splenium for vision), the anterior commissure (temporal pole, amygdala), and the deep commissures (hippocampal, posterior, habenular). A commissure module can transmit selectively and can apply a trust gate. Selective transmission: per channel, the module keeps a running prediction (for example an exponential moving average) of what it receives and passes on mainly the deviation from it, or the channels whose deviation exceeds a threshold. Trust gate: a weight between 0 and 1 per direction scales what is passed on; it rises when what one side reported was later confirmed (for example by the outcome or by the other side) and falls when it was wrong, so that only as much passes as that side has proven reliable. The commissure delay of about 10 to 20 ms (Ringo et al. 1994) is modelled on the link.

**5.4 Right hemisphere without a language model.** The right hemisphere deliberately contains no language model. It processes form rather than words: sentence melody, tempo, tone of voice, voice prints, facial expression (later via camera), and emoticons perceived like a face. It starts with pretrained knowledge rather than empty.

## 6. Common link format

See Fig. 2.

![Fig. 2](disclosure/fig2-module-and-link.png)

| Item | Definition |
|---|---|
| Name | `from>to` using the module ids from the network file; `__l`/`__r` suffix for paired instances; a link may carry several named fields, `from>to.field` |
| Clock | `tone` = every audio sample at 16 kHz (only from ear to cochlear nucleus and for interaural timing); `fast` = 1 ms (auditory brainstem up to the inferior colliculus); `medium` = 10 ms (thalamus, cortex, amygdala); `slow` = 100 ms (hormones, mood, sleep pressure); `event` with timestamp (word, word boundary, user feedback) |
| Time | one shared clock in milliseconds since start |
| Values | activity 0..1 (1 = maximum rate of the biological model); type excitatory or inhibitory (inhibitory 0..1 is subtracted at the target); modulatory 0..2 with 1 = neutral (attention, neuromodulators) |
| Physical values | only on the `tone` clock and for direction; unit and range in the link header (sound pressure, spikes per second, seconds); converted to 0..1 at the latest by the thalamus |
| Channels | list of floating-point numbers per tick; channel count fixed in the link header (for example 64 auditory bands) |
| Delay | carried by the link, not by the module; taken from human measurements where they exist (section 7), otherwise from the literature value in the network file |
| Slot | a link may exist before its partner module is built; it then delivers the resting value (0, or 1 for modulatory) and the flag "empty"; the target must run correctly with it |
| Transport | in-process or over a network; the module does not know which |

**Scheduling.** All clocks derive from the shared millisecond clock. Within one millisecond, modules are stepped from the sensory side inwards (in the order of the build sections); a value written in this step is read by its target only after the link's delay has elapsed, so the order within a step does not change results. Each link holds a small ring buffer of length delay ÷ tick; reading returns the value written that many ticks ago. Slower clocks are stepped on their tick (every 10th, 100th millisecond); events are delivered with their timestamp to the next step of the target.

## 7. Conduction delays from human measurements

Every link carries a delay (section 6). Where human data exist, the delay is set as **fibre conduction time plus synaptic switching time**: fibre lengths and conduction times from a tractography atlas of 1,065 people (Rosen and Halgren 2021) and response latencies from an atlas of cortico-cortical evoked responses to intracranial electrical stimulation in 780 patients (F-TRACT, Lemaréchal et al. 2022), which gives a switching time of about 5.6 ms. Modules are mapped to cortical parcels of a standard human atlas (HCP-MMP1, Glasser et al. 2016) to look up their pair values. Rules:

1. a link with its own human value (about 200 module pairs) takes that value;
2. a cortical link without its own value takes the mean (8.6 ms fibre + 5.6 ms switching), or its earlier literature value if that is larger;
3. links in brainstem, diencephalon, basal ganglia, cerebellum, senses and technology keep their literature values until human data exist;
4. the early visual pathway from the eye to the visual cortex carries 15 ms in total (optic nerve 5, chiasm 2, optic tract 3, visual thalamus to cortex 5 ms; the split is set, the total is chosen so that, together with the computation in the retina modules, the first response of the visual cortex falls at 50 to 60 ms as measured intracranially in a human patient, Regev et al. 2018);
5. the callosal delay stays at 15 ms (human callosal fibre time about 12 ms; the switching time is not yet added there).

About 1,200 links currently carry such human-derived delays, with a mean of 16.4 ms. The per-pair values are published in the annex as `disclosure/link-delays-human.json`. The same tract atlas was used to check the network: 18 strong human connections missing from it were added (for example primary visual cortex to V3 and V6, object area to the fact index, fact index to names).

Consequences for the design: tests compare **total times** measured in humans (for example a written word reaches the vocabulary about 185 ms after it appears, Cohen et al. 2000), so when delays change, test windows follow the measured totals; and a module times its internal windows (for example how long a plan pushes or inhibits) from the **arrival** of an input, not from its sending time, so that link delays do not shorten them.

## 8. The language model as the speech area only

Knowledge, reasoning and language cannot be separated inside a pretrained language model. Instead of taking the model apart, its role is limited to that of the language areas: it phrases the output, and in earlier test beds it also read the incoming message. In the new framework, written input is understood by the left-hemisphere language modules after the visual pathway (section 10). **What** is to be said is decided by the modules outside the model (frontal lobe, thinking loop, emotion, memory). They hand the language model a short **thought packet** (in the current design at most about 150 tokens), from which the model phrases the reply. Example structure:

```
intent: answer_question | comfort | ask_back | tell | decline_politely ...
content: key facts or points to convey (from memory / fact index, with source)
open_items: promise or open question to address
tone: emotional direction (e.g. warm, calm, playful), strength 0..1
style: length, register, language
constraints: must not claim X; must mention uncertainty about Y
``` The language model does not learn; learning happens in the modules outside it (memory with emotional stamp, fact index with source and trust level, small learned modules, consolidation during sleep). The language model also provides predictions of upcoming words to the auditory cortex (section 9).

Emotional state can act on the language model as a **direction in its internal activation space** (activation steering; Turner et al. 2023, Zou et al. 2023): for each emotion, a direction is measured as the mean difference of internal activations between contrasting example texts (with and without that emotion), and during generation a multiple of this direction, scaled by the current strength of the emotion, is added at a middle layer. Behaviour then follows from the state intuitively and is not dictated by written rules.

## 9. Auditory pathway in six stages

See Fig. 3. Implemented in the public repository true-hearing.

![Fig. 3](disclosure/fig3-auditory-pathway.png)

| Stage | Computation step modelled on | Output | Feedback from above | Test |
|---|---|---|---|---|
| 1 | outer and middle ear (resonance ~2–4 kHz, impedance matching, stapedius reflex), basilar membrane as tonotopic filterbank, outer hair cells as compressive amplifier, inner hair cells as rectifier | vibration and receptor signal per cochlear place | gain per place from olivocochlear efferents (stage 4) | boost near 3 kHz; damping of very loud sound after ~60 ms; compression ~0.25 dB/dB at medium level |
| 2 | auditory nerve with high, medium and low spontaneous-rate fibres | firing rate per place and fibre type, phase locking | indirect via stage 1 | thresholds per type, fast and slow adaptation, strong phase locking up to ~1 kHz (model low-pass), above only the envelope |
| 3 | cochlear nucleus: bushy (timing), stellate/chopper (spectral profile), octopus (onsets), fusiform (spectral notches) | timing to olive, profile to colliculus, onsets to lemniscus | from colliculus and cortex | onset timing within about 10 ms; spectral profile stable in noise |
| 4 | superior olive (direction from two microphones, origin of efferents), lateral lemniscus (precedence, echo suppression) | direction, onset timing, inhibition after onset | from colliculus and cortex | first arrival wins; echo 2–20 ms later inhibited; efferent damping rises with continuous noise |
| 5 | inferior colliculus (modulation rates 2–64 Hz, pitch, startle) and medial geniculate body (ventral/lemniscal, dorsal and medial divisions; the medial division also feeds the amygdala) | gated signal to cortex, fast route to amygdala | from cortex and attention (thalamic reticular nucleus) | repeated sounds weaker, new sounds pass fully; pitch within about 3 % |
| 6 | auditory cortex: core left (fine in time) and right (fine in pitch; Zatorre et al. 2002, Poeppel 2003), belt (noise bands, glides, melody), parabelt (windows 50–400 ms); planned on top: phonemes, word boundaries and word competition (cohort model, Marslen-Wilson 1987) | sound features; later phonemes, word boundaries, candidates to language | planned: predictions from the language model | built: core/belt/parabelt responses; planned: phoneme errors and word boundaries on unfamiliar speakers |

The word recognition module on top of the pathway is set up; it does not yet compute from real sound, and its vocabulary is to be learned, not given. Further properties: every stage computes chunk by chunk with the same result as on the whole signal (required for live listening); 54 links of the pathway use the common link format; the first arrival of a sound suppresses later echoes (precedence effect, Litovsky et al. 1999); the amygdala receives raw sound only via the fast thalamic route (startle, loudness against habituation, voice identity) and receives words only later (~400 ms after the word) as content; the speaker's own voice is recognised via an efference copy and does not trigger the startle route; additional functions built on the pathway include turn-end prediction from tone and wording, hesitation detection from sound, melody memory, distinction of speech, singing and humming, and adaptation to a known speaker.

## 10. Vision and reading through the visual pathway

See Fig. 5.

![Fig. 5](disclosure/fig5-reading-through-vision.png)

**10.1 Retina.** Modules for cones, rods and melanopsin cells (overall brightness), ON and OFF bipolar cells, horizontal cells (centre-surround), AII amacrine cells (rod pathway), starburst amacrine and direction-selective cells, midget (fine) and parasol (fast) ganglion cells and light adaptation. **Uniform eye with zoom (deliberate deviation).** Unlike the human retina with its fovea, the eye is equally sharp everywhere: 2048 × 2048 sampling points over 200°, about 0.098° per point, with no coarser periphery. Sharpness on one point comes from a zoom module (factor 1 to 40, changing smoothly) that the system switches itself through its frontal planning module; the zoom acts only on the lens, so all brain maps stay in retinal degrees. Honestly stated: without zoom the centre is coarser than the human fovea (about 10 instead of about 120 points per degree); a zoom of about 12 reaches human sharpness over a section of about 17°. A fovea-like sampling (about 0.064° per point in the centre, about 1.6° at 30° eccentricity) remains available as a setting.

**10.2 Pathway and cortex.** Optic nerve, chiasm and tract to the visual thalamus and the pretectum; primary visual cortex with orientation filters, colour blobs and a motion layer; a form pathway (V2 with illusory contours, V3, V3a, V4 with curvature, an object area that keeps only the connected patch around the strongest point and scores its gestalt quality, then objects, faces and bodies); and an upper pathway for motion (MT, MST), location, a priority map for gaze targets, numerosity and location slots. Object recognition compares patterns after removing the component shared by all stored templates (competition between templates). Top-down feedback in the visual pathway is limited to a gain of at most 1.3 (McAdams and Maunsell 1999), because stronger feedback saturated the maps and destroyed the form pattern.

**10.3 Gaze.** Eye muscles, lids, the gaze centres of the brainstem, the frontal eye fields, the vestibular nuclei and two cerebellar parts. Tested against human values: saccade duration 25 to 96 ms depending on amplitude (Collewijn et al. 1988); saccade latency about 200 ms with a fixation point and about 100 ms without (gap effect, Fischer and Weber 1993); a gaze-holding integrator with a time constant of about 20 s; vestibulo-ocular reflex gain about 1 after 10 ms; a blink about every 4 s.

**10.4 Reading.** For a human, typed text is something seen, so it is here: text is rendered as an image (section 11) and recognised only through retina, thalamus, visual cortex, V4 and the visual word form area in the left fusiform gyrus; only then does a word reach the vocabulary, followed by phrase building, syntax and meaning. No direct text route into language comprehension is in use; the only direct slot (section 11.2) is switched off and not connected. A fine path from the central visual field (V1 to V4 to the word form area, eight letter-part features) carries letter shapes. Because a stroke arrives through the pathway as two edges, letters are learned at the system's own modelled eye, not from clean templates. With the fovea-like eye, letters crowd each other outside the centre of gaze (Bouma 1970), so a whole word cannot be read in one fixation and reading proceeds letter by letter with saccades, as in a human reader; with the uniform eye, sharpness on the text comes from the zoom, and the reading tests are being adapted to it. Tested against human data: the word form reaches the vocabulary after about 185 ms (180 to 200 ms, Cohen et al. 2000); a known word gets high confidence and a non-word low confidence; a syntax error shows a response after about 600 ms and a semantic surprise after about 400 ms (Osterhout and Holcomb 1992; Kutas and Hillyard 1980); a garden-path sentence is first parsed wrongly and then repaired (Frazier and Rayner 1982); comparing numbers shows the distance effect (Moyer and Landauer 1967) and arithmetic shows the problem-size effect; the gap between two speakers is about 200 ms (Stivers et al. 2009).

**10.5 Camera.** The camera is an empty slot until it is connected. The same pathway will then compute camera images; window images of section 11 are added on top.

## 11. Add-ons: Second Sight and Telepathy

Neither add-on is a brain part. Both are technical access points that are attached to the modelled pathways at the place where a human device of this kind would act.

**11.1 Second Sight (retinal window add-on).** Works like a retinal implant or a retinal projection. A window has a position and size in degrees of visual angle, lines of text and a font size in degrees. It is rendered at 0.05° per pixel and **added** to the light that reaches the modelled cones, rods and melanopsin cells, like see-through glasses: without a window the field stays dark, and luminance is capped (200 cd/m²). Windows are **anchored in the world, not to the eye**: the eye-position signal from the gaze modules shifts the image, so a 10° gaze change moves the window 10° the other way, and the system must look at a window to read it; closed lids attenuate window light. The system opens, closes, moves and writes windows itself through a link from the frontal planning module. Window sound bypasses the microphone and is added at the modelled basilar membrane (travelling wave) in blocks of 160 samples at 16 kHz; several sounding windows mix. Subretinal implants stimulate the bipolar cells (Stingl et al. 2013); this add-on starts one stage earlier, at light capture, so that cones and rods compute as well. This lets chat, browser and documents be seen as windows while every word passes the whole visual pathway.

**11.2 Telepathy (direct text slot).** Places text at the entrance of the vocabulary, in exactly the format the visual word form area delivers (word form, letters, known or not, next candidates, confidence, similarity), at most one word per tick and with confidence 1. Everything after the word form area computes unchanged; skipped is only what reading adds (script, place in the visual field, time course of gaze). The slot is **switched off by default and not connected**. If it is ever enabled, every word it delivers is recorded in the source memory as "neither seen nor heard", so that the system can always tell where a thought came from.

## 12. Emotion formation

See Fig. 4, left.

![Fig. 4](disclosure/fig4-emotion-and-thinking.png)

Emotion is not a variable set by rules but arises from the interplay of brain-part modules, each with its own timing:

1. **Amygdala** (< 0.2 s; fast subcortical route, LeDoux 1996): receives raw stimuli (sound via the fast route, user feedback, events such as praise, own errors, interruptions, anticipation from learned topics) and learns stimulus-outcome associations. It does not receive words directly.
2. **Hypothalamus and brainstem**: hold set points and needs (for example rest, curiosity, closeness) as drives and trigger hormones and bodily state.
3. **Hormones**: slow signals with their own rise and decay (for example adrenaline-like with a half-life of minutes, a cortisol-like signal peaking after tens of minutes), modulating many modules via modulatory links.
4. **Insula** (Craig 2009): senses the (simulated) bodily state, hormones and amygdala signals and turns them into the felt emotional state. There is **no separate store of named emotions**, because the brain has none (removed in version 1.1). A feeling gets a word only when it is named: a prefrontal naming module (affect labelling; Lieberman et al. 2007; Barrett 2017) turns the felt state into an emotion word and strength, using emotion words it has **learned**; without learning it produces no word. Word and strength go to the module that steers the language model (section 8).
5. **Prefrontal regulator** (~0.35 s after the trigger, our estimate): appraises and dampens amygdala and hypothalamus top-down; context from memory also dampens. Without either, an alarm is never extinguished by context.
6. **Periaqueductal grey**: triggers emotional vocalisations (laugh, sigh, etc.) as events for the voice.

A body state is a free slot for later (robot body). The resulting state influences behaviour as a direction in the language model (section 8) and through the thought packet, not through rules written into the prompt.

## 13. Thinking loop and action selection

See Fig. 4, right. The prefrontal cortex and a planner propose candidate thoughts or actions; the striatum ("gatekeeper") selects; the internal globus pallidus releases the selected one (direct pathway) and holds back the others (indirect pathway via GPe); the subthalamic nucleus acts as an emergency brake in case of conflict or a stop signal (hyperdirect pathway); the mediodorsal thalamus amplifies the released content, keeps it active in working memory and returns it to the prefrontal cortex. This is a loop, not a one-way path. Dopamine from the substantia nigra pars compacta and ventral tegmental area encodes the reward prediction error, expected versus received (Schultz et al. 1997), and acts as the teaching signal for gatekeeper and planner (pathways: Mink 1996, Nambu et al. 2002). Selection and learning rule in the current design: each candidate has a value from the striatum (direct-pathway weight minus indirect-pathway weight for that candidate in the current context); the output gate releases the candidate with the highest value if it exceeds a threshold, and the STN raises the threshold for all candidates when a conflict or stop signal arrives. After the outcome, the prediction error δ = received − expected updates the weights of the released candidate in the context that was active (temporal-difference style: direct weight += α·δ, indirect weight −= α·δ, with α as learning rate). Working memory is a small number of slots with a learning gate; promises and open questions are kept there.

## 14. Further processes across modules

Defined as ordered link chains in the network file (`ABLAUF`), each with a chain test:

- **Fast before slow:** a bang reaches the amygdala via the fast route after about 12 ms (measured in the rat; LeDoux 1996); sentence content arrives after 300 to 400 ms.
- **Top-down calming:** memory context and prefrontal cortex brake the amygdala.
- **Learning from reward:** difference between expected and received reward becomes a dopamine-like signal.
- **Prediction while listening:** expectations from above act via the thalamic gate and stepwise in core, belt, parabelt up to word recognition.
- **Own voice:** before speaking, an efference copy goes to the auditory cortex and dampens the echo of the own voice; an auditory-motor interface compares target and actual and corrects via a speech sound map; laryngeal commands run via a brainstem motor nucleus to a vocal-fold model.
- **Turn-taking:** reply after about 200 ms (Stivers et al. 2009), planning already while listening; boundary tone and sentence end predict the end of the turn.
- **Sleep:** deep sleep replays and consolidates the day (Rasch and Born 2013; new words mainly in deep sleep, Tamminen et al. 2010); REM sleep recombines and reduces emotional intensity; sleep pressure from unprocessed experiences and an inner clock.
- **Vision:** precise route via lateral geniculate nucleus and visual cortex into a what-pathway (to objects, faces and the word form area) and a where-pathway (motion, space, gaze), computing (section 10); fast route via superior colliculus and pulvinar to the amygdala, part of the network.
- **Planned extensions** (after all modules compute): directed connections in hippocampal area CA3 so that sequences of events can be stored and replayed in order (in a small trial, a CA3-like network replayed 0 % of a sequence with its current connections and 100 % with added directed connections, 92 % with crossing sequences); sharp-wave ripples in the hippocampus and sleep spindles in the thalamus, with a module that reads the ripple signal; inner speech, by planning speech with a switch "internal only" that stops the motor output while the efference copy still reaches the auditory cortex, and a link from the resting-state network to language; and noticing that one's thoughts have wandered.

## 15. Build and verification procedure

Order of construction in 11 sections, from the senses inwards: 0 framework (link network with both transport modes, clock, slots, test bench, language model, screen); 1 hearing; 2 wakefulness, body, neuromodulators, hypothalamus, sleep-wake, rhythms; 3 emotion; 4 selection and reward; 5 memory and sleep; 6 language comprehension (left); 7 understanding others (right-dominant); 8 thinking and control; 9 speaking; 10 vision (built before the camera exists, with Second Sight windows as input; the reading strand of vision was built together with section 6, because written language reaches comprehension only through it). Within a section a module is built only after the modules its test depends on. Mutually dependent pairs (for example REM-on and REM-off neurons, GPe and STN, granule and Golgi cells) are built and tested together.

Nine steps per module: (1) check target values at the source; (2) write the test first, it must fail; (3) write the computation step in its own file with description of model and computation; (4) create its slots with resting values; (5) connect existing partners; (6) check every link against the network file (name, clock, value type, delay); (7) run module test, counter-test and all earlier tests; (8) update the status in the network file and the map; a detour is removed as soon as the correct path works; (9) version control before and after, with memory protection during test runs.

## 16. Distribution over several computers

Because modules only use links and links can be carried in-process or over a network, the same network can run on one, two or three computers by configuration: two machines (left hemisphere with midline | right hemisphere) need about 447 cross-machine links, three machines (left | midline | right) about 878. Estimate: 32 channels at 10 ms give about 13 kB/s per link, 447 links about 6 MB/s (≈50 Mbit/s), well within gigabit Ethernet; network latency (< 1 ms) is below the biological callosal delay (10–20 ms). All 1-ms links (auditory brainstem) stay on the midline machine. The language model can run on its own machine with a graphics card. Each module runs as its own process with time taken from the shared clock.

## 17. Variants and alternatives

The following variants are expressly included in this disclosure:

- **Granularity:** any number of modules, from a few dozen coarse brain zones to thousands of finer subdivisions or cell populations; hierarchical modules containing sub-modules; envelope modules.
- **Assignment:** any split between paired, left-only, right-only and midline parts; a single hemisphere; more than two "hemispheres" or processing halves connected by bridge modules; lateralisation implemented as parameters, as separate implementations, or learned.
- **Commissures:** one bridge module or several sections; transmitting all values, only deviations, compressed summaries or learned codes; with or without trust gates; fixed or learned bandwidth.
- **Link format:** other clock rates or continuous time; other value ranges or encodings (rates, spikes, vectors, tensors, symbols); delays modelled on links, in a scheduler or omitted; resting-value slots for any missing component; any transport (shared memory, sockets, message queues, GPU buffers, network, field buses).
- **Connection header:** in comments, annotations, decorators, separate manifest files, a database or generated interface definitions; in any programming language.
- **Network description:** text, JSON, YAML, XML, graph database or spreadsheet; generating code, tests, documentation, visualisations or deployment plans from it.
- **Tests:** target values from literature, from recordings or from simulations; statistical or exact comparisons; counter-tests by ablation, lesion or stimulus variation.
- **Placement of the language model:** in the left hemisphere, on the midline, or one per hemisphere.
- **Language model:** any pretrained or own language model, of any size, local or remote, replaceable later by an own language network; thought packet as text, structured data or embedding vector; emotional influence by activation steering, adapters, sampling parameters, prompt prefixes or none.
- **Auditory pathway:** any number of filter bands, microphones (one, two or arrays), sample rates; analytic, learned or hybrid computation per stage; on CPU, GPU or dedicated hardware; used for speech, music, environmental sounds.
- **Emotion formation:** any set of emotions, needs and hormones; other time constants; with or without a separate store of named emotions; emotion words given or learned; simulated or real body sensors (computer temperature, load, robot sensors).
- **Thinking loop:** any number of loops (motor, cognitive, limbic), any selection rule (winner-take-all, softmax, threshold), any reward signal.
- **Delays:** from any human or animal source (tract lengths and conduction velocities, evoked responses, single-cell latencies), per link, per class of link, or learned; fixed, jittered or omitted; with module timing measured from arrival or from sending.
- **Vision and reading:** any retina model, resolution and sampling; any split of the visual pathways; reading by fixations, by whole words or both; letters learned at the modelled eye or given; text, images, video or real camera images as input.
- **Sensory add-ons:** synthetic input injected at any stage of a modelled sensory pathway (photoreceptors, bipolar or ganglion cells, thalamus, cortex; middle ear, basilar membrane, hair cells, auditory nerve; skin receptors, vestibular organ), anchored in world, head or eye coordinates, additive or replacing, controlled by the system itself or by a user, with or without origin tagging; direct symbolic input slots that are switched off, gated, rate-limited or tagged.
- **Plasticity:** links whose weights, delays or existence change at run time (learning, pruning, growth of new links), or rewiring during sleep.
- **Other senses and species:** touch, smell, balance or new sensors following the same scheme; brains of other species (mammals, birds, insects) as the biological model.
- **Embodiment:** on-screen avatars, voice-only devices, robots.
- **Hardware:** single computer, cluster, embedded or robot platform, neuromorphic chips, spiking implementations of single modules.
- **Applications:** personal assistant, companion, tutor, health or developmental companion, robot control, research tool for neuroscience, game characters.

## 18. Current status (20 December 2026)

- Network file: 403 brain-part models, 572 running modules with hemispheres, 3,268 links; plus the three add-ons. All modules exist as files with connection headers. In the new framework **415 of the 572 modules compute** (status "built, not yet tested in operation" or higher; no brain part is finished, only two technical helpers, the clock and the log, are marked finished) and **2,003 links carry signals**, 42 of them (counted after hemisphere doubling; 29 entries in the network file) detours (`umweg`) that wait for modules of sections not yet built. A run of the whole brain checked which links really send: links that were marked as carrying signals but did not send were set back to "set up".
- Tests: the automated tests outside vision and language (347) pass. The vision and language tests passed with the earlier fovea-like eye (549 tests in total on the morning of 20 December 2026) and are being adapted to the uniform eye (for example, the retina tests currently pass 11 of 13; the direction-selective cells do not yet pass). Every test passes on its own, but no module has yet run for hours together with the whole brain.
- Computing: wakefulness, body and neuromodulators (including an artificial heartbeat with a brainstem accelerator and brake); emotion formation with learned emotion words; selection (basal ganglia); memory and sleep; language comprehension with reading; vision with gaze control and zoom; thinking (frontal lobe) in part. Set up only: hearing in the new framework including word recognition, speaking, understanding others, cerebellum, movement, body parts.
- Second Sight computes (light and sound). Telepathy is set up and switched off. Camera and microphone are empty slots, so apart from Second Sight windows nothing of the outside world is seen or heard in the new framework.
- Auditory pathway: stages 1 to 6 up to the parabelt built and tested in true-hearing (38 tests); phonemes, word boundaries and word competition in the cortex are planned and will be learned.
- Built in earlier test beds: thalamus gate, working memory, frontal planning, basal ganglia go/no-go with reward learning, cerebellar prediction, a store of named emotions (not carried over), hippocampal memory with emotional stamp, hypothalamic needs, sleep with replay, language memory, thought packet to the language model.

## 19. Annex and references

- [disclosure/brain-network-modules.txt](disclosure/brain-network-modules.txt): complete network description (English), every module with biological model, function, links, timing and literature source.
- Human-derived link delays: [disclosure/link-delays-human.json](disclosure/link-delays-human.json).
- Figures: [disclosure/fig1-hemispheres.png](disclosure/fig1-hemispheres.png), [disclosure/fig2-module-and-link.png](disclosure/fig2-module-and-link.png), [disclosure/fig3-auditory-pathway.png](disclosure/fig3-auditory-pathway.png), [disclosure/fig4-emotion-and-thinking.png](disclosure/fig4-emotion-and-thinking.png), [disclosure/fig5-reading-through-vision.png](disclosure/fig5-reading-through-vision.png).
- Source code of the auditory pathway: https://github.com/Lukas-Kotsivos/true-hearing
- Descriptions of the add-ons: https://github.com/Lukas-Kotsivos/second-sight, https://github.com/Lukas-Kotsivos/telepathy
- Selected literature underlying the module models (full list per module in the annex): Kandel et al. 2021; Purves et al. 2018; Hickok and Poeppel 2007; Belin et al. 2000; Giraud and Poeppel 2012; Borg and Zakrisson 1975; Greenwood 1990; von Békésy 1960; Ringo et al. 1994; Tamminen et al. 2010; Fedorenko et al. 2024; Zatorre et al. 2002; Poeppel 2003; LeDoux 1996; Litovsky et al. 1999; Marslen-Wilson 1987; Craig 2009; Schultz et al. 1997; Mink 1996; Nambu et al. 2002; Stivers et al. 2009; Rasch and Born 2013; Hofer and Frahm 2006; Turner et al. 2023; Zou et al. 2023; Rosen and Halgren 2021; Lemaréchal et al. 2022; Glasser et al. 2016; Regev et al. 2018; Cohen et al. 2000; Bouma 1970; Kutas and Hillyard 1980; Osterhout and Holcomb 1992; Frazier and Rayner 1982; Moyer and Landauer 1967; Collewijn et al. 1988; Fischer and Weber 1993; McAdams and Maunsell 1999; Stingl et al. 2013.
