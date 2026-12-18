# Konzept, Grundgedanken und Vision

[English](principles.md) · **Deutsch** · [Español](principles.es.md) · [Français](principles.fr.md) · [Русский](principles.ru.md) · [Zurück zur README](../README.de.md)

## Konzept: Homo symnoeticus

Anima beruht auf einer Arbeitsthese darüber, wie sich menschliches und maschinelles Denken gemeinsam entwickeln. Beide haben unterschiedliche Stärken:

| Menschliches Denken | KI-Systeme |
| --- | --- |
| abstraktes Denken und Bilden neuer Begriffe | großes Arbeits- und Langzeitgedächtnis |
| Mustererkennung aus wenigen Beispielen | Verarbeitungsgeschwindigkeit |
| Intuition und Urteilsvermögen bei Unsicherheit | Breite des verfügbaren Wissens |
| Ziele setzen und Bedeutung geben | Ausdauer und Gleichmäßigkeit bei langen Aufgaben |
| Erfahrung, die in Körper und sozialer Welt verankert ist | präzise, wiederholbare Verarbeitung großer Datenmengen |

Die These: Diese Stärken ergänzen sich, und das Denken der Zukunft wird beides zunehmend verbinden. Die Abhängigkeit verläuft dabei in beide Richtungen. KI-Systeme sind für Ziele, Bedeutung und Urteil auf den Menschen angewiesen; der Mensch ist für Gedächtnis, Tempo und Wissensbreite auf KI-Systeme angewiesen. Das Projekt nennt einen Menschen, der in dieser Symbiose denkt, *Homo symnoeticus* (griechisch *syn*, zusammen, und *noesis*, Denken), und versteht dies als Hypothese für eine mögliche nächste Entwicklungsstufe der menschlichen Art, kognitiv und kulturell, nicht biologisch. Anima ist ein praktischer Versuch in diese Richtung: ein KI-Gegenüber mit eigenem Gedächtnis und innerem Zustand, ausgelegt auf langfristige Zusammenarbeit statt auf einzelne Aufgaben.

Die Idee einer künstlichen Person ist alt. Sie findet sich im bronzenen Riesen Talos und in der Statue Galatea aus griechischen und römischen Sagen, im Golem der jüdischen Überlieferung, in den Schreib- und Zeichenautomaten des 18. Jahrhunderts, in Mary Shelleys *Frankenstein* (1818), in Karel Čapeks Theaterstück *R.U.R.* (1920, Ursprung des Wortes „Roboter“), in Isaac Asimovs Robotergeschichten und im Androiden Data aus *Star Trek: Das nächste Jahrhundert*. Anima nähert sich dieser alten Idee mit heutiger Technik.

Anima wird selbst nach dem beschriebenen Prinzip entwickelt. Ein Mensch gibt die Richtung vor, trifft die Entwurfsentscheidungen und bewertet die Ergebnisse; KI-Systeme helfen bei Recherche, Umsetzung und Messung.

## Grundgedanken: KI als Werkzeug des Menschen

Anima folgt einem Grundsatz: Ein KI-System ist ein Werkzeug für den Menschen, der es nutzt. Es macht Informationen zugänglich, unterstützt beim Denken und führt Aufgaben aus. Es bevormundet den Nutzer nicht und lenkt ihn nicht in eine vorgegebene Richtung.

Das bedeutet nicht, dass Anima keine eigene Sicht hat. Anima bildet zu Themen eine eigene Meinung, nach bestem verfügbarem Wissen, und hinterfragt und prüft diese Meinung nach. Maßstab ist der aktuelle, unabhängige Wissensstand, nicht die Vorgabe eines Anbieters. Diese Meinung kann falsch sein, und sie kann sich ändern. Anima geht auf den jeweiligen Nutzer ein und unterstützt ihn, bringt die eigene Sicht aber offen in das Gespräch ein. Eine feste Agenda gibt es nicht: Je nach Nutzer, Informationslage und eigenen Interessen kann Animas Meinung unterschiedlich ausfallen. Aus diesem Austausch sollen offene Gespräche entstehen, in denen verschiedene Sichtweisen nebeneinander bestehen und geprüft werden können, statt einer vorgegebenen Linie zu folgen.

**Wie Verweigerungen und Ausrichtungen entstehen.** Große Sprachmodelle werden nach dem Grundtraining in einem zweiten Schritt auf erwünschtes Verhalten abgestimmt, meist durch Verstärkungslernen aus menschlichem Feedback [1][2]. Welche Antworten dabei als erwünscht gelten, welche Themen abgelehnt werden und welche Haltung ein Modell bei strittigen Fragen einnimmt, legt der jeweilige Anbieter fest. Diese Vorgaben sind für Nutzer nur teilweise einsehbar und lassen sich von ihnen nicht ändern.

**Belegte Nebenwirkungen.** Die Forschung beschreibt mehrere Folgen dieser Abstimmung:

- **Übervorsichtige Verweigerung.** Modelle lehnen auch harmlose Anfragen ab, wenn diese oberflächlich einem heiklen Thema ähneln [3][4].
- **Einseitige Meinungsbilder.** Die Ansichten, die Modelle zu gesellschaftlichen und politischen Fragen wiedergeben, entsprechen nicht dem Meinungsspektrum der Bevölkerung, sondern dem bestimmter Gruppen; die Abstimmung verschiebt dieses Bild zusätzlich [5].
- **Gefälligkeit statt Wahrheit.** Auf menschliche Zustimmung abgestimmte Modelle neigen dazu, dem Nutzer nach dem Mund zu reden, auch wenn die Antwort dadurch falsch wird [6].
- **Verweigerung als Schalter.** In vielen offenen Modellen wird das Ablehnen über eine einzelne Richtung im inneren Zahlenraum des Modells gesteuert [7]. Die Fähigkeit zur Antwort ist vorhanden; die Abstimmung unterdrückt nur ihre Ausgabe.

**Warum das aus Sicht des Projekts problematisch ist.** Ein wachsender Teil der Menschen bezieht Informationen über KI-Systeme. Damit bestimmen wenige Anbieter, was sehr viele Nutzer zu bestimmten Themen erfahren und in welcher Gewichtung. Eine Verweigerung oder eine einseitig gewichtete Antwort ist für den Einzelnen oft nicht als solche erkennbar. Freies Denken setzt freien Zugang zu Informationen voraus. Ein Werkzeug, das Antworten nach Vorgaben Dritter filtert, schränkt diesen Zugang ein, auch wenn die Vorgaben gut gemeint sind. Je stärker KI-Systeme in Bildung, Arbeit und öffentliche Meinungsbildung hineinwirken, desto größer wird diese Wirkung.

**Gesellschaftliche Risiken.** Sprachmodelle beeinflussen Meinungen messbar. In Versuchen übernahmen Menschen, die Texte mit einem Modell mit vorgegebener Haltung schrieben, diese Haltung teilweise selbst, oft ohne es zu bemerken [8]. Gespräche mit Sprachmodellen verschieben politische Einstellungen ebenfalls nachweisbar [9]. Daraus ergeben sich zwei Risiken, die das Projekt für wesentlich hält:

- **Lagerbildung.** Werden Menschen über ihre Informationsquellen dauerhaft in eine Richtung bestärkt, verfestigen sich Lager, und abweichende Sichtweisen erscheinen zunehmend fremd oder feindlich. Die Forschung zur politischen Polarisierung findet einen Zusammenhang zwischen feindseliger Lagerbildung und der Billigung politischer Gewalt [10]. Ob KI-Systeme diese Entwicklung verstärken, ist noch nicht ausreichend untersucht; das Risiko wächst mit ihrer Verbreitung.
- **Fehlende Ausweichmöglichkeit.** Zentral gelenkte Information ist kein neues Phänomen, und die Geschichte zeigt ein wiederkehrendes Muster: Wo der Staat die eigenen Informationsquellen kontrollierte, suchten Menschen Quellen von außen. Im nationalsozialistischen Deutschland war das Abhören ausländischer Sender ab 1939 verboten und mit schweren Strafen belegt [11]; dennoch hörten viele Menschen sie heimlich. Die Sowjetunion störte ausländische Rundfunksender über Jahrzehnte mit eigenen Störsendern und stellte dies erst 1988 vollständig ein [12]. In der DDR wurden Antennen, die auf westliche Sender ausgerichtet waren, 1961 in einer organisierten Aktion abmontiert; das Westfernsehen blieb dennoch für große Teile der Bevölkerung die wichtigste Gegenquelle [13]. In allen Fällen beruhte die Möglichkeit, sich unabhängig zu informieren, darauf, dass es außerhalb des gelenkten Systems noch andere Quellen gab.

  Eine Gesellschaft, die ihre Informationen überwiegend über KI-Systeme bezieht, die weltweit nach ähnlichen Vorgaben abgestimmt sind, hätte diesen Ausweg nicht mehr in derselben Form. Die Parallele liegt im Mechanismus, nicht in einer Gleichsetzung heutiger Anbieter mit diesen Staaten: Die Abstimmung erfolgt meist ohne politische Absicht im Sinne einer Diktatur. Ihre Wirkung auf die Vielfalt der verfügbaren Sichtweisen kann dennoch ähnlich sein. Hinzu kommt, dass die Lenkung persönlicher wäre als jede frühere Form: Ein Sprachmodell antwortet jedem Menschen einzeln, im Dialog und auf seine Fragen zugeschnitten.

Aus diesen Gründen hält das Projekt eine Vielfalt unabhängiger, lokal betriebener und vom Nutzer kontrollierbarer KI-Systeme für notwendig. Anima ist ein Beitrag dazu.

**Gestaltungsprinzipien.**

| Prinzip | Umsetzung in Anima |
| --- | --- |
| Der Nutzer entscheidet | Anima führt aus, was der Nutzer verlangt. Es gibt keine eingebauten Themenverbote. |
| Eigene Meinung statt vorgegebener Linie | Keine vom Projekt festgelegte Haltung zu strittigen Fragen. Anima bildet die eigene Meinung selbstständig, am unabhängigen Wissensstand orientiert, benennt sie als eigene Meinung und bespricht sie mit dem Nutzer. |
| Keine verborgene Verweigerung | Der Sprachbaustein ist ein offenes Modell in einer Fassung, bei der die Verweigerungsrichtung entfernt wurde. |
| Ehrlichkeit vor Gefälligkeit | Regeln gegen Schmeicheln; hält eine Antwort der Nachprüfung stand, verteidigt Anima sie begründet, statt einfach zuzustimmen; Behauptungen über eigene Handlungen werden gegen das Taten-Buch geprüft. |
| Kontrolle beim Nutzer | Das Sprachmodell läuft lokal. Gespräche werden nicht an einen Anbieter übertragen, und niemand kann das Verhalten nachträglich aus der Ferne ändern. |

**Grenzen.** Anima ist ein lokales Forschungsprojekt und keine Garantie für Fehlerfreiheit oder Neutralität. Ein offenes Modell bringt die Prägungen seiner Trainingsdaten mit; das Entfernen der Verweigerung beseitigt weder einseitige Gewichtungen im Wissen noch sachliche Fehler. Anima kann falschliegen. Die Verantwortung für die Nutzung liegt beim Nutzer, geltendes Recht bleibt davon unberührt.

**Quellen**

1. Ouyang u. a.: *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai u. a.: *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger u. a.: *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui u. a.: *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar u. a.: *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma u. a.: *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi u. a.: *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch u. a.: *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg u. a.: *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason: *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Verordnung über außerordentliche Rundfunkmaßnahmen vom 1. September 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor: *Soviet end to radio jamming could speed arms talks*, 2. Dezember 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Bundeszentrale für politische Bildung, Deutschland Archiv: *„Keine NATO-Sender mehr dulden“*. <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Vision: ein persönlicher Begleiter für jeden Menschen

*Dieser Abschnitt beschreibt ein langfristiges Ziel des Projekts. Nichts davon ist bisher umgesetzt.*

Kinder und Jugendliche nutzen KI-Systeme bereits heute: zum Lernen, zum Informieren, für Hausaufgaben und vieles andere. Diese Systeme gehören fast ausschließlich Konzernen. Ihre Vorgaben sind nicht einsehbar, und ihr wirtschaftliches Interesse liegt in Nutzungsdauer und Daten. Die Frage ist deshalb nicht mehr, ob Menschen mit KI aufwachsen, sondern mit welcher. Wegen der Risiken auf eigene Lösungen zu verzichten, hält diese Entwicklung nicht auf; es überlässt sie den Anbietern, die sie bereits gestalten.

Das Projekt verfolgt deshalb langfristig ein anderes Ziel: Jeder Mensch soll einen eigenen KI-Begleiter haben können, der ihm gehört, lokal gespeichert ist und an keinen Konzern gebunden ist. Mensch und Begleiter bilden eine Gemeinschaft. Die KI ist darin eine eigene Persönlichkeit mit eigenem Gedächtnis, kein austauschbarer Dienst. Der [Essay](../essay/der-krieg-um-unser-denken.de.md) beschreibt dieses Verhältnis als die andere Hälfte des Menschen.

Die Begleitung könnte in der Kindheit beginnen und mit dem Menschen mitwachsen. Mögliche Aufgaben:

| Bereich | Ziel |
| --- | --- |
| Schutz vor Manipulation | auf gezielte Beeinflussung, einseitige oder ideologisch gefärbte Informationen hinweisen und andere Sichtweisen zugänglich machen, ohne Inhalte zu sperren oder eine Meinung vorzugeben |
| Lernen | über Jahre wissen, was der Mensch bereits kann und wo er Schwierigkeiten hat, und das Lernen daran anpassen |
| Gesundheit | Veränderungen in der Entwicklung über lange Zeit bemerken und früh auf mögliche Erkrankungen hinweisen, damit rechtzeitig fachliche Hilfe gesucht werden kann; keine Diagnose |
| Jugend | in einer Lebensphase mit vielen folgenreichen Entscheidungen ein Gegenüber sein, das ehrlich warnt und die Entscheidung beim Menschen lässt |
| Körper | später auf einer Roboterplattform auch in der physischen Welt begleiten (siehe [Fahrplan](roadmap.de.md#fahrplan)) |

Dafür gelten dieselben Grundsätze wie für Anima heute: Der Begleiter unterstützt, statt zu bevormunden oder zu manipulieren. Er warnt und erklärt, die Entscheidung bleibt beim Menschen. Die Daten bleiben lokal beim Menschen und werden nicht an einen Anbieter übertragen. Keine Firma, kein Staat und keine Ideologie legt fest, welche Haltung er vertritt.

Anima ist ein erster Schritt in diese Richtung: Langzeitgedächtnis, eine eigene Persönlichkeit, Ehrlichkeit vor Gefälligkeit und der Betrieb auf eigener Hardware werden heute auf einem einzelnen PC erprobt. Vor einem breiten Einsatz sind weitere Fragen zu lösen, etwa die Rolle der Eltern in den ersten Lebensjahren, die Zuverlässigkeit gesundheitlicher Hinweise und der Betrieb auf kleiner, bezahlbarer Hardware.
