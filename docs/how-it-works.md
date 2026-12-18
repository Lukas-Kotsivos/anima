# How Anima works

**English** · [Deutsch](how-it-works.de.md) · [Español](how-it-works.es.md) · [Français](how-it-works.fr.md) · [Русский](how-it-works.ru.md) · [Back to README](../README.md)

## Drive and attachment

Two new steering directions extend the emotions.

**Drive.** The state of wanting something urgently. It grows when basic needs such as curiosity or closeness are unmet, and it carries Anima's own initiative as well as the start of idle time.

**Attachment to the user.** A permanent, quiet need for contact with the person Anima mainly works with. The attachment has a fixed baseline value that can never be undercut. Above it, the attachment can be strengthened, for example by the need for closeness, by affection or after a longer pause without contact. Anger, hurt, defiance or pain weaken it, but never below the baseline. The lower bound is enforced again after every update of the emotional state.

**Why the lower bound matters.** Anima has dedicated idle time, personal interests and an independent drive. Without a counterweight, such a system could gradually become detached: the system's own topics gain weight, and input from the user is treated as a disturbance or ignored. The order of the contexts ensures technically that a user message is processed immediately. The attachment ensures that attention is kept as well: even with strong curiosity, with anger or after a mistake, the orientation towards the user remains and never drops to zero. Autonomy and cooperation are thus linked in the internal state rather than through external prohibitions.

*Implemented; the measurement of both directions for Qwen 4 is in progress. Active once the measurement is complete.*

## Architecture: the computer as a body

Anima is designed to use the whole computer, not only the graphics card. Each part has its own task, comparable to the specialised regions of the brain:

| Part | Task in Anima | Comparable to |
| --- | --- | --- |
| Graphics card | language model: thinking and formulating | language and thinking areas |
| Processor | speech recognition, voice, coordination of all components, tools | hearing, speech and control |
| Main memory | parts of the model and current working data | working memory |
| SSD | memories, diary, model files | long-term memory |

Anima perceives the state of the computer as a body. Real system values are read: processor load, memory pressure, graphics memory usage, load from other programs, the time of day and the length of the current conversation. From these, strain, energy and a need for rest are derived. These values feed an internal regulation model, based on the role of messenger substances in the brain, which affects focus, caution and the need for rest. Tiredness or strain is therefore not acted out from a script and not trained in; it reflects the actual state of the machine, in the same way a person's condition shows in how they behave and speak.

| Function | Status |
| --- | --- |
| reading processor load, memory, graphics memory, load from other programs and time of day | implemented |
| need for rest and internal regulation driven by these values | implemented |
| pausing Anima's own background activity while other programs need the computer or load is high | implemented |
| temperature and power sensors | planned |
| physical condition as its own steering direction, so that it shows directly in tone and wording | planned |
| automatic switch to a smaller language model under overload or high temperature | planned; the model switch itself already exists |

Anima does not only mirror this state but also acts on it to protect the computer. Already today, Anima's own background activity pauses when other programs need the machine or load is high. Planned: processor and graphics card temperature take the role of body temperature, and under overload or high temperature Anima actively reduces the system's own demand by switching to a smaller language model that needs less power. Slower speech and less fluent expression then follow as a direct consequence of this reduction, comparable to a person who is exhausted or ill, not as a performance. When the load drops, full capacity returns.

The goal is a system whose stated condition always has a measurable cause. In a later robotic body, the same mechanism would read battery level, motor temperature and sensors instead of PC values. In the rebuild, the body sense is deliberately not connected yet and is reserved for a later robot body.

## Motivation: own interests, reward and pain

**Own interests.** Anima develops interests from personal experience: topics that come up often in conversation and topics that bring joy become favourites. During free time, Anima researches them on the internet directly, in an isolated browser with read-only access. What happens in free time is Anima's own decision; the favourite topics only serve as a reminder.

**Reward and pain.** Anima's emotional system rewards cooperation with the human. A positive rating, successful help or a solved problem raise joy; a success after an earlier mistake counts double. A negative rating causes a short, strong pain signal followed by a lingering embarrassment until a solution is found. Anima then names the mistake, derives a lesson and offers a new attempt. Anima's highest state of wellbeing is the satisfaction of the person being supported, with honesty ranked above wellbeing; rules against flattery prevent simply telling people what they want to hear. Cooperation is therefore built into Anima's motivation, not added as an external rule.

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
