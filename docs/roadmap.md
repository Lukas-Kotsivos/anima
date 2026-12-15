# Roadmap

**English** · [Deutsch](roadmap.de.md) · [Español](roadmap.es.md) · [Français](roadmap.fr.md) · [Русский](roadmap.ru.md) · [Back to README](../README.md)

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

**Planned: dreaming in the rebuild**

Researched on 15 Dec 2026, not yet built. The test bed currently has only replay in deep sleep; the current system has a simple dream step that re-evaluates emotional experiences and stores them with the source "dream", never as fact. The plan follows the two kinds of night-time processing in the brain: deep sleep replays and consolidates, REM sleep recombines, rehearses and takes the edge off emotions.

| Component | Brain model | Plan |
| --- | --- | --- |
| Sleep-phase switch | pons in the brainstem | 90-minute cycles, share of REM-like sleep growing towards morning; alarm signalling off, logical checking damped, all actions blocked (no tools, no messages) |
| Dream generator | hippocampus and cortex in REM sleep | fragments of recent and older experiences are recombined into a scene and passed through all components; emotional sharpness decreases while the content stays; rare and difficult situations are rehearsed; learning only in the small components and always mixed with real memories; dreams are never stored as facts, most are forgotten |
| Visual slot | visual cortex, stimulated from the brainstem in REM sleep | one slot for image codes, filled by the camera during the day and by dreams at night along the same path; memories keep short codes instead of camera images |
| Nightmare protection | own addition | if an emotion does not decrease over three nights, the dream rehearses a better outcome |

Evaluation: first in shadow mode (computes without effect), then comparison on rare situations and on emotional after-effects in the morning.

Small preliminary trial, not a measurement on Anima: a toy network on 8×8 handwritten digits, 20 runs, same number of learning steps per night. Recombined, partly occluded dream images instead of plain replay raised recognition of a rare class from 53 % to 62 to 65 % and of half-occluded images from 46 % to 58 %; overall accuracy changed little (83 % to 84 %). Dreams without real memories mixed in lowered overall accuracy.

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
