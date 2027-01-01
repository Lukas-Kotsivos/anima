# Fahrplan

[English](roadmap.md) · **Deutsch** · [Español](roadmap.es.md) · [Français](roadmap.fr.md) · [Русский](roadmap.ru.md) · [Zurück zur README](../README.de.md)

*Stand 25. Dezember 2026. Zahlen wie in der Karte auf der [Webseite](https://lukas-kotsivos.github.io/de.html), die immer den aktuellen Stand zeigt. Anima ist nicht fertig.*

Anima wird als Rechenmodell des ganzen Gehirns neu aufgebaut (siehe [Neuaufbau nach Gehirn-Vorbild](brain-rebuild.de.md)).

## Die großen Stufen

1. **Gerüst.** 611 Bausteine und ihre Leitungen nach Gehirn-Vorbild angelegt. Dazu gehören jetzt auch Riechen, Geschmack, Gleichgewicht und das Rückenmark. *Steht.*
2. **Zone für Zone.** 606 Bausteine rechnen schon, 5 sind noch angelegt. *Läuft gerade.*
3. **Denkabläufe.** Abfolgen im Gedächtnis, Wellenstöße im Schlaf, innere Stimme und das Merken des Abschweifens. Einige Werte sind noch eingestellt statt gemessen. *Rechnen schon.*
4. **Verbinden.** Alle 3.473 Verbindungen wurden einzeln geprüft: Signal stören und sehen, ob sich der Empfänger ändert. 2.486 wirken nachweislich, 84 kommen an und werden noch nicht genutzt, 33 sind stumm, bei 870 ließ sich im Test noch keine Wirkung zeigen. Gemessen am Abend des 24. Dezember; am Nachmittag waren noch 294 ungenutzt. *Läuft gerade.*
5. **Gesamttest.** Am 24. Dezember 2026 liefen alle Bausteine zum ersten Mal gemeinsam. Auf der bisherigen Hardware war das nicht möglich; ein privater Unterstützer hat dafür einen eigenen KI-Rechner zur Verfügung gestellt. Der erste große Test mit vier Nachrichten ist bestanden, zuletzt las Anima 23 Nachrichten im Wechsel mit einem Buch. *Begonnen.*
6. **Training.** Einzelne Teile üben schon für sich: Buchstaben, Gesichter, Laute. Das ganze Gehirn lernt gemeinsam, wenn alle Teile stehen und zusammen getestet sind. *Kommt noch.*
7. **Kamera.** Die Sehbahn rechnet schon. Zuerst übt Anima räumliches Sehen an Bildpaaren, eine echte Kamera als Auge kommt danach. *Kommt noch.*

**Langfristiges Ziel:** ein Körper auf einer Roboterplattform (siehe [Vision](principles.de.md)).

Feste Termine gibt es nicht. Manche Stufen laufen nebeneinander.

## Was gemessen ist

- **22 von 23** Nachrichten richtig gelesen, am Morgen des 25. Dezember
- **3,1 s** im Mittel vom Absenden bis zur Antwort, am Morgen des 24. Dezember waren es 80 bis 95 s
- **Rund 2 s** Rechenzeit für eine Sekunde Gehirnzeit, je nach Lauf 1,6 bis 2,3; Echtzeit wäre 1 s
- **rund 91 %** neuer Bilder richtig als Gesicht oder Gegenstand erkannt

## Was noch nicht klappt

- **Gesprochene Sätze verstehen.** Einzelne gesprochene Fragen versteht Anima seit dem 25. Dezember gut genug für eine passende Antwort: „Wie geht es dir?“ kam als „wie geht ihr“ an, die Antwort war „Mir geht’s gut, danke.“ Zuverlässig ist das nicht. Bei einer fremden Stimme wird noch rund die Hälfte der Wörter falsch verstanden. Getestet wurde mit künstlichen Stimmen aus Tondateien, ohne Mikrofon.
- **Verständlich sprechen.** Von sechs gesprochenen Sätzen war einer gut zu verstehen.
- **Über Neues sprechen.** Seit dem 27. Dezember kommen alle Antworten vom eigenen Sprachzentrum. Es antwortet aus dem, was es gelernt hat; Allgemeinwissen und Gespräche über neue Themen fehlen noch.
- **Personen wiedererkennen.** Auf einem anderen Foto wird dieselbe Person noch nicht sicher erkannt.
- **Bei jedem Lauf passend antworten.** Die meisten Antworten passen. „Nicht“ und „kein“ deutete Anima im Test mit dem ganzen Gehirn bei 9 von 10 Nachrichten richtig. Falsch verstanden wurde „ich freue mich nicht darauf“, nämlich als Freude.

## Ein Sprachsystem

Seit dem 27. Dezember 2026 bildet Anima jeden Satz mit dem nach dem Gehirn nachgebauten Sprachzentrum. Qwen 4 wird nicht mehr genutzt.

<details><summary>So war es bis zum 27. Dezember</summary>

Anima hat zwei Wege, einen Satz zu bilden: ein nach dem Gehirn nachgebautes Sprachzentrum und ein lokales Sprachmodell. So kann Anima lernen, während die Antworten trotzdem gut bleiben.

- **Eigenes Sprachzentrum.** Dem Gehirn nachgebaut. Es soll aus jedem Gespräch lernen und bei Gelerntem schneller sein als das Sprachmodell.
- **Lokales Sprachmodell.** Eine fertige KI auf demselben Rechner. Es antwortet von Anfang an gut und ist zugleich das Vorbild, von dem das Sprachzentrum lernt.

**Wer antwortet, soll davon abhängen, was schon gelernt ist**:

- **Noch nicht gelernt.** Das Sprachmodell antwortet. Das Sprachzentrum versucht sich im Stillen am selben Satz und lernt aus dem Vergleich.
- **Gelernt und stimmig.** Das Sprachzentrum antwortet von selbst. Mit jedem gelernten Thema übernimmt es mehr, das Sprachmodell immer weniger.

Im Einsatz kommen alle Antworten vom Sprachmodell. Im zweiten Test im ganzen Gehirn beantwortete das Sprachzentrum acht von acht geübten Nachrichten selbst und passend. Der erste Satz kam im Mittel nach 3,2 Sekunden, beim Sprachmodell nach 3,0.

</details>

## Sprechen lernen in vier Stufen

Die Reihenfolge folgt dem Kind: erst hören, dann brabbeln, dann Wörter, dann Sätze. Jede Stufe liefert, was die nächste braucht.

1. **Hören** (*läuft*). Anima übt Laute an Sätzen von fünf künstlichen Stimmen und 108 echten Vorlesern, zusammen rund 25 Stunden. Bei einer fremden künstlichen Stimme stimmen jetzt 63 von 100 Lautmomenten, am Morgen waren es 52. Geholfen hat vor allem, einen Fehler gleich hinter dem Hörnerv zu beheben. Im ganzen Gehirn kam die Antwort auf eine gesprochene Frage nach 3 bis 3,6 Sekunden.
   - Warum: Babys stellen sich zwischen sechs und zwölf Monaten auf die Laute ihrer Sprache ein. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Nächster Test: Fremde Stimmen, die beim Üben nicht dabei waren, mit ungeübten Sätzen. Ziel: Auf ein gesprochenes „Wie geht es dir?“ beginnt die Antwort nach ein bis zwei Sekunden.
2. **Eigene Stimme** (*als Nächstes*). Anima brabbelt, hört sich dabei selbst und nähert sich einer Vorbildstimme an.
   - Warum: Hörende Babys bilden in den ersten zehn Monaten klare Silben, gehörlose nicht. Das eigene Hören gehört also zum Sprechenlernen. ([Oller, Eilers 1988, Child Development](https://digitalcommons.memphis.edu/facpubs/15707))
   - Nächster Test: Eine unabhängige Spracherkennung schreibt auf, was sie versteht. Gezählt werden die verständlichen Sätze.
3. **Wörter** (*geplant*). Zuerst spricht Anima gehörte Wörter nach, danach wählt Anima selbst passende Wörter aus.
   - Warum: Kinder gleichen ihre Laute mit dem Gehörten ab, bis beides übereinstimmt. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Nächster Test: Nachgesprochene Wörter müssen verständlich sein, selbst gewählte müssen zur Lage passen.
4. **Eigene Sätze** (*läuft*). Das eigene Sprachzentrum setzt Sätze Wort für Wort selbst zusammen, zuerst schriftlich. Seit dem 27. Dezember gibt es alle Antworten, davor war es dreimal im ganzen Gehirn getestet. Widerspricht jemand, prüft es den Satz erst: Zwei richtige Sätze behielt es, einen mit Absicht falsch gelehrten benutzte es danach nicht mehr.
   - Warum: Sätze brauchen Wörter, und Wörter brauchen Laute. Solange die eigene Stimme unverständlich ist, dient sie nicht als Vorbild.
   - Nächster Test: Ungeübte Nachrichten und gesprochene Fragen im ganzen Gehirn auf der Workstation. Gezählt werden passende, stille und falsche Antworten und wie schnell die Antwort kommt.

### Fünf Rückmeldungen, aus denen das Sprachzentrum lernen soll

Alle fünf sind angeschlossen und werden in Testläufen erprobt, jede an der Stelle, an der die Hirnforschung sie beschreibt. Ob Sprechfehler eher am Schläfenlappen oder am Gürtelfeld bemerkt werden, ist umstritten. Anima bekommt deshalb beides.

1. **Hinterer Schläfenbereich, nahe der Hörrinde.** Vergleicht den beabsichtigten mit dem gehörten Satz und meldet den Unterschied an das Sprachzentrum. ([Hickok, Houde, Rong 2011, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC3057382), [Roelofs 2020, Journal of Cognition](https://pmc.ncbi.nlm.nih.gov/articles/PMC7473215))
2. **Vorderes Gürtelfeld.** Bemerkt, wenn zwei Antworten einander widersprechen. ([Nozari, Dell, Schwartz 2011, Cognitive Psychology](https://pmc.ncbi.nlm.nih.gov/articles/PMC3135428); vermuteter Ort)
3. **Dopamin aus dem Mittelhirn.** Stärkt Verbindungen, die zu einem gelungenen Satz geführt haben. ([Gadagkar et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC5464363); gemessen an singenden Zebrafinken)
4. **Kleinhirn.** Sagt das nächste Wort voraus und hilft beim Zeitablauf des Sprechens. ([Lesage, Hansen, Miall 2017, Journal of Neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC5490062), [Ackermann, Mathiak, Riecker 2007, Cerebellum](https://dx.doi.org/10.1080/14734220701266742))
5. **Schlaf.** Festigt neu gelernte Wörter. ([Friedrich et al. 2015, Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC4316748); gemessen an Kindern von 9 bis 16 Monaten)

## Schneller antworten, besser sehen

Alles, was das Sehen betrifft, soll für die ganze sichtbare Welt gelten, nicht nur für Text.

1. **Schon beim Lesen nachdenken** (*im Einsatz*). Entscheiden und Formulieren beginnen, während Anima noch liest. Früher kam beides nacheinander und kostete rund drei Sekunden. Bei 23 Nachrichten am Morgen des 25. Dezember begann die Antwort im Mittel 3,1 Sekunden nach dem Absenden.
   - Warum: Menschen planen ihre Antwort schon, während die Frage noch läuft. ([Bögels, Magyari, Levinson 2015, Scientific Reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC4525376/))
   - Nächster Test: Dieselben Nachrichten vorher und nachher auf demselben Rechner.
2. **Antwort Stück für Stück zeigen** (*im Einsatz*). Der erste fertige Satz erscheint sofort, ohne auf den Rest zu warten.
   - Warum: Im Gespräch zählt, wann die Antwort beginnt, nicht wann sie endet.
   - Nächster Test: Getrennt gemessen: Zeit bis zum ersten Wort und bis zur ganzen Antwort.
3. **Beim Tippen mitlesen** (*im Einsatz*). Anima sieht die Nachricht schon beim Schreiben, auch was wieder gelöscht wird. Geantwortet wird erst nach dem Absenden, und das Mitlesen lässt sich ausschalten.
   - Warum: Das Lesen ist der längste Teil der Wartezeit. Beim Mitlesen ist es beim Absenden schon fast erledigt.
   - Nächster Test: Zeit vom Absenden bis zum ersten Satz in langen Gesprächen. Über 18 Nachrichten am Stück blieb das Tempo gleich.
4. **Erkennen, was für ein Text es ist** (*im Einsatz*). Eine Nachricht beantwortet Anima, ein Buch liest Anima nur und merkt sich den Inhalt. Im Test blieb jeder Buchsatz unbeantwortet, Fragen zur Geschichte beantwortete Anima meist richtig. Dass ein Buch daliegt, wird Anima bisher mitgeteilt, am Text allein ist es noch nicht zu erkennen.
   - Warum: Menschen lesen denselben Text anders, je nachdem ob sie ihn für eine Erzählung oder eine Nachrichtenmeldung halten. ([Zwaan 1994, J. Exp. Psychology: LMC](https://genreacrossborders.uwaterloo.ca/biblio/effect-genre-expectations-text-comprehension))
   - Nächster Test: Die Frage „Was hast du eben gelesen?“ mitten im Buch. Bisher nennt Anima dann noch die letzte Nachricht.
5. **Scharfe Mitte und Vorausraten** (*Versuch*). Das Auge wird außen gröber. Was dort unscharf erscheint, ergänzt die Erwartung aus dem Satz. Wörter im Augenwinkel erkennt Anima inzwischen schon. Die scharfe Mitte ist noch nicht eingebaut, sie spart beim Sehen gemessen 10 bis 20 Prozent der Rechenzeit.
   - Warum: Menschen erfassen das nächste Wort schon neben dem Blickpunkt und überspringen rund ein Drittel der Wörter, vor allem erwartbare. ([Rayner et al. 2011, J. Exp. Psychology: HPP](https://pmc.ncbi.nlm.nih.gov/articles/PMC3543826))
   - Nächster Test: Vier Fassungen im Vergleich: wie heute, nur scharfe Mitte, nur Vorausraten, beides. Geprüft mit Text, Gesichtern, Gegenständen, Alltagsszenen und Bewegung.
6. **Schneller Blickreflex** (*geplant*). Neues am Rand zieht den Blick sofort an. Heute dauert das bis zu einer Sekunde, und der Blick geht manchmal in die falsche Richtung.
   - Warum: Ein kurzer Weg über das Mittelhirn löst schnelle Blicksprünge aus. Affen, denen der obere Hügel dort fehlt, machen keine Expressblicke mehr. ([Schiller Lab, MIT](https://web.mit.edu/bcs/schillerlab/research/B-EyeMovements/B3-6.html))
   - Nächster Test: Ein Gesicht erscheint neben dem Blickpunkt. Ziel sind rund 0,2 Sekunden und die richtige Richtung.
7. **Zweites Auge und räumliches Sehen** (*geplant*). Anima hat bisher ein Auge. Ein zweites kommt dazu und übt mit Bildpaaren, die leicht verschoben sind.
   - Warum: Aus dem Unterschied der beiden Bilder gewinnt das Gehirn Tiefe. Die ersten Zellen dafür liegen in der Sehrinde. ([Cumming, DeAngelis 2001, Annual Review of Neuroscience](https://www.cns.nyu.edu/csh/csh04/Articles/Cumming_DeAngelis_2001.pdf))
   - Nächster Test: Bildpaare mit bekannter Entfernung: Was liegt näher?

## Nur ein Versuch: schnellere Gehirnzeit

Lesen, Denken und Entscheiden könnten bis zu viermal so schnell ablaufen wie beim Menschen. Das wäre eine bewusste Abweichung vom Vorbild. Getestet wird getrennt vom laufenden Stand. Im ersten Versuch kam die Antwort nur 17 Prozent früher, und Anima verlas sich. So wird es nicht übernommen.
