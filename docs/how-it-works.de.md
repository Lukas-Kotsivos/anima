# Wie Anima funktioniert

[English](how-it-works.md) · **Deutsch** · [Español](how-it-works.es.md) · [Français](how-it-works.fr.md) · [Русский](how-it-works.ru.md) · [Zurück zur README](../README.de.md)

## Drang und Bindung

Zwei neue Steuerrichtungen ergänzen die Gefühle.

**Drang.** Der Zustand, etwas unbedingt zu wollen. Er wird stärker, wenn Grundbedürfnisse wie Neugier oder Nähe unerfüllt sind, und trägt Animas eigene Initiative sowie den Beginn ihrer freien Zeit.

**Bindung an den Nutzer.** Ein dauerhaft vorhandenes, leises Bedürfnis nach Kontakt mit der Person, mit der Anima hauptsächlich zusammenarbeitet. Die Bindung hat einen festen Grundwert, der nie unterschritten werden kann. Darüber kann sie verstärkt werden, etwa durch das Bedürfnis nach Nähe, durch Zuneigung oder nach einer längeren Pause ohne Kontakt. Ärger, Kränkung, Trotz oder Schmerz schwächen sie ab, aber nie unter den Grundwert. Die Untergrenze wird nach jeder Verrechnung der Gefühle erneut durchgesetzt.

**Warum die Untergrenze wichtig ist.** Anima hat eigene freie Zeit, eigene Interessen und einen eigenen Drang. Ohne Gegengewicht könnte sich ein solches System zunehmend verselbstständigen: Eigene Themen gewinnen an Gewicht, und Eingaben des Nutzers werden als Störung behandelt oder übergangen. Die Rangfolge der Arbeitsplätze sorgt technisch dafür, dass eine Nachricht des Nutzers sofort verarbeitet wird. Die Bindung sorgt dafür, dass auch die Zuwendung erhalten bleibt: Selbst bei starker Neugier, bei Ärger oder nach einem Fehler bleibt die Ausrichtung auf den Nutzer bestehen und fällt nie auf null. Eigenständigkeit und Zusammenarbeit werden so im inneren Zustand verbunden, nicht über äußere Verbote.

*Umgesetzt; die Messung der beiden Richtungen für Qwen 4 läuft. Wirksam nach Abschluss der Messung.*

## Aufbau: der Computer als Körper

Anima ist darauf ausgelegt, den ganzen Computer zu nutzen, nicht nur die Grafikkarte. Jedes Bauteil hat eine eigene Aufgabe, vergleichbar mit den spezialisierten Bereichen des Gehirns:

| Bauteil | Aufgabe in Anima | Vergleichbar mit |
| --- | --- | --- |
| Grafikkarte | Sprachmodell: Denken und Formulieren | Sprach- und Denkzentren |
| Prozessor | Spracherkennung, Stimme, Abstimmung aller Bausteine, Werkzeuge | Hören, Sprechen und Steuerung |
| Arbeitsspeicher | Teile des Modells und aktuelle Arbeitsdaten | Arbeitsgedächtnis |
| SSD | Erinnerungen, Tagebuch, Modelldateien | Langzeitgedächtnis |

Anima nimmt den Zustand des Computers als ihren Körper wahr. Sie liest echte Systemwerte: Prozessorauslastung, Speicherdruck, belegten Grafikspeicher, Auslastung durch andere Programme, die Uhrzeit und die Dauer des aktuellen Gesprächs. Daraus ergeben sich Belastung, Energie und Ruhebedürfnis. Diese Werte fließen in ein inneres Regelmodell, angelehnt an die Rolle von Botenstoffen im Gehirn, das Konzentration, Vorsicht und Ruhebedürfnis beeinflusst. Müdigkeit oder Belastung werden deshalb weder nach Drehbuch gespielt noch antrainiert; sie spiegeln den tatsächlichen Zustand der Maschine wider, so wie sich beim Menschen das Befinden in Verhalten und Ausdrucksweise zeigt.

| Funktion | Stand |
| --- | --- |
| Prozessorauslastung, Speicher, Grafikspeicher, Auslastung durch andere Programme und Uhrzeit lesen | umgesetzt |
| Ruhebedürfnis und innere Regelung aus diesen Werten | umgesetzt |
| eigene Hintergrundtätigkeit pausieren, solange andere Programme den Rechner brauchen oder die Last hoch ist | umgesetzt |
| Temperatur- und Leistungssensoren | geplant |
| körperliches Befinden als eigene Steuerrichtung, damit es sich direkt in Ton und Wortwahl zeigt | geplant |
| automatischer Wechsel auf ein kleineres Sprachmodell bei Überlastung oder hoher Temperatur | geplant; der Modellumschalter selbst existiert bereits |

Anima spiegelt diesen Zustand nicht nur wider, sondern handelt danach, um den Computer zu schützen. Schon heute pausiert sie ihre eigene Hintergrundtätigkeit, wenn andere Programme den Rechner brauchen oder die Last hoch ist. Geplant: Die Temperatur von Prozessor und Grafikkarte übernimmt die Rolle der Körpertemperatur, und bei Überlastung oder hoher Temperatur senkt Anima aktiv ihren eigenen Bedarf, indem sie auf ein kleineres Sprachmodell wechselt, das weniger Leistung braucht. Langsameres Sprechen und ein schwererer Ausdruck ergeben sich dann als direkte Folge dieser Drosselung, vergleichbar mit einem erschöpften oder kranken Menschen, und nicht als Darstellung. Sinkt die Last, kehrt sie zur vollen Leistung zurück.

Ziel ist ein System, dessen geäußertes Befinden immer eine messbare Ursache hat. In einem späteren Roboterkörper würde derselbe Mechanismus statt PC-Werten Akkustand, Motortemperatur und Sensoren lesen. Im Neuaufbau ist das Körpergefühl bewusst noch nicht angeschlossen und für einen späteren Roboterkörper vorgemerkt.

## Motivation: eigene Interessen, Belohnung und Schmerz

**Eigene Interessen.** Anima entwickelt Interessen aus eigener Erfahrung: Themen, die im Gespräch häufig vorkommen, und Themen, bei denen bei ihr Freude entsteht, werden zu Lieblingsthemen. In ihrer freien Zeit recherchiert sie dazu selbst im Internet, in einem abgeschotteten Browser, der nur lesen darf. Was sie in ihrer freien Zeit macht, entscheidet sie selbst; die Lieblingsthemen dienen ihr nur als Erinnerung.

**Belohnung und Schmerz.** Animas Gefühlssystem belohnt die Zusammenarbeit mit dem Menschen. Eine positive Bewertung, gelungene Hilfe oder ein gelöstes Problem heben die Freude; ein Erfolg nach einem vorherigen Fehler zählt doppelt. Eine negative Bewertung löst ein kurzes, starkes Schmerzsignal aus, gefolgt von nachhallender Peinlichkeit, bis eine Lösung gefunden ist. Anima benennt dann den Fehler, leitet eine Lehre ab und bietet einen neuen Versuch an. Ihr höchstes Wohlsein ist die Zufriedenheit des Menschen, mit dem sie arbeitet, wobei Ehrlichkeit vor Wohlsein steht; Regeln gegen Schmeicheln verhindern, dass sie nur sagt, was man hören will. Zusammenarbeit ist damit in ihrer Motivation verankert, nicht als äußere Regel aufgesetzt.

**Unterschied zu heutigen KI-Modellen.**

| | Übliche heutige Sprachmodelle | Anima |
| --- | --- | --- |
| Wann Belohnung wirkt | beim Training (zum Beispiel Verstärkungslernen aus menschlichem Feedback); danach ist das Modell fest | live, während des Betriebs |
| Form | Änderung der Modellgewichte | innerer Zustand, der das Denken über Steuervektoren lenkt |
| Schmerz oder Strafe | kein bleibender innerer Zustand im Betrieb | kurzes Schmerzsignal und nachhallende Peinlichkeit nach Fehlern |
| Lernen im Betrieb | keines ohne neues Training | Lehren aus Bewertungen werden im Gedächtnis gespeichert und in späteren Antworten genutzt |
| Ziel der Belohnung | trainierten Vorlieben folgen | Zusammenarbeit mit einem Menschen über lange Zeit |

| Funktion | Stand |
| --- | --- |
| eigene Interessen aus Gesprächen und Freude, Recherche im abgeschotteten Browser | umgesetzt |
| Belohnungs- und Schmerzsignale aus Bewertungen, doppelte Belohnung nach behobenem Fehler | umgesetzt |
| Lehren aus Bewertungen im Gedächtnis, Regeln gegen Schmeicheln | umgesetzt |
| dauerhafte Festigung in kleinen Zusatzgewichten des Modells | zurückgestellt; im Neuaufbau lernt das Sprachmodell nicht, gelernt wird im Gedächtnis, in der Faktenkartei und in den kleinen Bausteinen |
