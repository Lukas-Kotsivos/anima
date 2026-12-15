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
