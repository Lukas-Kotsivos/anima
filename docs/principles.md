# Concept, principles and vision

**English** · [Deutsch](principles.de.md) · [Español](principles.es.md) · [Français](principles.fr.md) · [Русский](principles.ru.md) · [Back to README](../README.md)

## Concept: Homo symnoeticus

Anima is built on a working thesis about how human and machine thinking will develop together. Both have different strengths:

| Human thinking | AI systems |
| --- | --- |
| abstract thinking and forming new concepts | large working and long-term memory |
| recognising patterns from few examples | processing speed |
| intuition and judgement under uncertainty | breadth of available knowledge |
| setting goals and giving meaning | endurance and consistency over long tasks |
| experience rooted in a body and a social world | precise, repeatable processing of large amounts of data |

The thesis: these strengths complement each other, and future thinking will increasingly combine both. In that arrangement the dependency runs in both directions. AI systems rely on humans for goals, meaning and judgement; humans rely on AI systems for memory, speed and breadth. The project calls a human who thinks in this kind of symbiosis *Homo symnoeticus* (Greek *syn*, together, and *noesis*, thinking) and treats it as a hypothesis for a possible next stage in the development of the human species, cognitive and cultural rather than biological. Anima is a practical experiment in this direction: an AI counterpart with a personal memory and internal state, designed for long-term collaboration rather than single tasks.

The idea of an artificial person is old. It appears in the bronze giant Talos and the statue Galatea in Greek and Roman myth, the Golem of Jewish tradition, the writing and drawing automata of the 18th century, Mary Shelley's *Frankenstein* (1818), Karel Čapek's play *R.U.R.* (1920, which introduced the word "robot"), Isaac Asimov's robot stories and the android Data in *Star Trek: The Next Generation*. Anima approaches this long-standing idea with current technology.

Anima, too, is developed according to the principle described above. A human sets the direction, makes the design decisions and evaluates the results; AI systems help with research, implementation and measurement.

## Core principles: AI as a tool for people

Anima follows one principle: an AI system is a tool for the person who uses it. It makes information accessible, supports thinking and carries out tasks. It does not patronise the user and does not steer them in a predetermined direction.

This does not mean that Anima has no views. Anima forms an independent opinion on topics, based on the best available knowledge, and questions and checks that opinion. The yardstick is the current, independent state of knowledge, not a provider's guidelines. Such an opinion can be wrong, and it can change. Anima adapts to each user and supports them, but brings an independent view openly into the conversation. There is no fixed agenda: depending on the user, the available information and Anima's own interests, the opinion may differ. The aim of this exchange is open conversation in which different viewpoints can stand side by side and be examined, instead of following a predetermined line.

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
| Own opinion instead of a predetermined line | No position on contested questions is set by the project. Anima forms an opinion autonomously, guided by the independent state of knowledge, labels it as Anima's own opinion and discusses it with the user. |
| No hidden refusal | The language component is an open model in a version from which the refusal direction has been removed. |
| Honesty before agreeableness | Rules against flattery; if an answer withstands re-checking, Anima defends it with reasons instead of simply agreeing; claims about Anima's own actions are checked against the record of actions. |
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

The project therefore pursues a different long-term goal: every person should be able to have an AI companion of their own, one that belongs to them, is stored locally and is not tied to any corporation. Person and companion form a partnership. The AI in it is a personality of its own with its own memory, not an interchangeable service. The [essay](../essay/the-war-for-our-minds.md) describes this relationship as the other half of a person.

The companionship could begin in childhood and grow along with the person. Possible tasks:

| Area | Goal |
| --- | --- |
| Protection from manipulation | point out targeted influence and one-sided or ideologically coloured information, and make other viewpoints accessible, without blocking content or prescribing an opinion |
| Learning | know over years what the person can already do and where they struggle, and adapt learning to that |
| Health | notice changes in development over a long period and point out possible illnesses early, so that professional help can be sought in time; no diagnosis |
| Youth | in a phase of life with many consequential decisions, be a counterpart that warns honestly and leaves the decision to the person |
| Body | later accompany the person in the physical world as well, on a robotic platform (see [Roadmap](roadmap.md#roadmap)) |

The same principles apply as for Anima today: the companion supports instead of patronising or manipulating. It warns and explains; the decision stays with the person. Data stays locally with the person and is not transmitted to a provider. No company, no state and no ideology determines what position it takes.

Anima is a first step in this direction: long-term memory, a distinct personality, honesty over agreeableness and operation on one's own hardware are being tested today on a single PC. Further questions need to be solved before wider use, such as the role of parents in the first years of life, the reliability of health-related hints and operation on small, affordable hardware.
