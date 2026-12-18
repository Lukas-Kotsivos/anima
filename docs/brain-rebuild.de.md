# Neuaufbau nach Gehirn-Vorbild

[English](brain-rebuild.md) · **Deutsch** · [Español](brain-rebuild.es.md) · [Français](brain-rebuild.fr.md) · [Русский](brain-rebuild.ru.md) · [Zurück zur README](../README.de.md)

**Ausgangslage.** Im Dezember 2026 wurde das bestehende System vollständig untersucht: welcher Baustein welchen aufruft und was in 18 Testgesprächen tatsächlich gewirkt hat. Viele Teile waren nacheinander gewachsen und griffen schlecht ineinander. Es gab fünf getrennte Speicher für Gefühle, ein älterer Denkweg wurde nicht mehr aufgerufen, und ein lernender Baustein nach dem Vorbild des Kleinhirns sagte schlechter voraus als eine feste neutrale Annahme (mittlerer Fehler 0,27 gegenüber 0,17).

**Grundgedanke.** Wissen, Denken und Sprache lassen sich in einem Sprachmodell nicht voneinander trennen. Statt das Modell zu zerlegen, wird seine Rolle begrenzt, ähnlich den Sprachzentren der linken Hirnhälfte: Es liest die Nachricht und formuliert die Antwort. Was gesagt werden soll, entscheiden Bausteine außerhalb des Modells; sie übergeben dem Sprachmodell eine kurze Notiz, das Gedankenpaket. Gelernt wird nur außerhalb des Sprachmodells: im Gedächtnis, in einer Faktenkartei mit Herkunft und Vertrauensstufe und in den kleinen Bausteinen. Die Bausteine laufen in einem dauernden Takt auf dem Prozessor, auch wenn niemand schreibt.

**Zwei Hälften und Balken.** Die linke Hälfte ist das Sprachmodell. Die rechte Hälfte enthält bewusst kein Sprachmodell: Sie erfasst Form statt Wörter, etwa Satzmelodie, Tempo und Tonfall, nimmt Smileys wie ein Gesicht wahr und meldet Neues. Beide Hälften verbindet ein schmaler Balken mit wenigen Leitungen, über die vor allem Überraschendes gesendet wird; ein Vertrauens-Tor lässt nur so viel durch, wie sich die rechte Seite bewährt hat. In einem Versuch mit einem kleinen Modellgehirn lösten beide Hälften zusammen 93 % der Aufgaben, ohne Verbindung 58 %; mehr Leitungen brachten keinen weiteren Gewinn. Eine leere rechte Hälfte lernte aus wenigen Rückmeldungen nichts, deshalb beginnt sie mit vortrainiertem Wissen.

**Bausteine.**

| Hirnteil | Aufgabe in Anima | Stand |
| --- | --- | --- |
| Thalamus | regelt, welche Sinne und inneren Meldungen durchkommen; Nachrichten des Nutzers haben Vorrang | gebaut |
| Arbeitsgedächtnis | wenige Plätze mit lernendem Tor; Versprechen und offene Fragen bleiben erhalten | gebaut |
| Stirnlappen | Ziele mit fester Rangfolge, Planung ohne Wörter, Ehrlichkeit als harte Sperre, Prüfung vor dem Senden | gebaut |
| Basalganglien | Los- und Halt-Wege, Lernen über ein Belohnungssignal, Gewöhnung | gebaut |
| Kleinhirn | Vorhersage nach dem Modell von Marr und Albus; im Versuch mit echten Daten mittlerer Fehler 0,17 statt bisher 0,27 | gebaut |
| Mandelkern und Gefühle | ein einziger Gefühlsspeicher mit Zeitstufen von akut bis Charakter; Botenstoffe wirken als Regler, nicht als Gefühle | gebaut |
| Hippocampus | Erlebnisse mit Gefühlsstempel, lernender Neuheitsmelder | gebaut |
| Hypothalamus | Bedürfnisse wie Nähe, Neugier und Ruhe als Antrieb; Anlass, unaufgefordert zu schreiben | gebaut |
| Schlaf | Schlafdruck aus unverarbeiteten Erlebnissen und innerer Uhr; nachts Wiederabspielen, aus dem die kleinen Bausteine lernen | gebaut |
| Lebensgedächtnis | Selbstbild aus Erlebtem; ändert sich nur nachts und erst nach mehreren Belegen | gebaut |
| Sprachgedächtnis | Wörterbuch Deutsch und Englisch aus offenen Wortnetzen; Umgangssprache als Hauptteil, gelernt aus Gesprächen und Gelesenem | gebaut |
| Lesen und Sprechen (links) | Bedeutung über Anker statt Wortlisten; das Sprachmodell formuliert aus dem Gedankenpaket und entscheidet nichts | gebaut |
| Hörrinde | links Wörter über eine Spracherkennung; rechts Tonfall und Stimmabdruck ohne Sprachmodell; fremde Stimmen werden erkannt | gebaut; das Hören kommt aus dem Schwesterprojekt [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing), Anschluss offen |
| Handeln | alle Werkzeuge des bestehenden Systems; getrennte Arbeitsplätze für Gespräch, Aufträge und freie Zeit sowie Selbstverbesserung | gebaut |
| Sehen | Kamera mit Tiefenmessung und Mimik-Erkennung | geplant, erst mit Kamera |
| Körpergefühl | Zustand des Körpers als eigener Sinn | vorgemerkt für einen späteren Roboterkörper |

Jeder Baustein lässt sich einzeln ausschalten oder nur mitrechnen lassen, ohne dass er wirkt. So kann jeder Teil mit dem bisherigen Verhalten verglichen werden.

**Testfeld.** Der Neuaufbau entsteht in einem eigenen Testfeld neben dem laufenden System, das unverändert weiterläuft. Als Sprachmodell dient eine stärker verkleinerte Fassung von Qwen 4 35B-A3B auf dem Rechenprogramm Strata (48 bis 52 Wortteile/s). 230 automatische Tests prüfen die Bausteine; eine simulierte Laufzeit von 365 Tagen blieb stabil. Das Testfeld hat eine eigene Chatseite und wird seit dem 14. Dezember 2026 im echten Gespräch erprobt. Umgezogen wird erst, wenn es dort besser abschneidet als das bisherige System.

**Bewusst nicht übernommen.** Netze aus Stromstößen wie bei echten Nervenzellen waren auf dem Prozessor im Versuch rund 300-mal langsamer und nicht genauer; sie kommen erst mit spezieller Hardware in Frage. Ein Hopfield-Gedächtnis war gleich gut, aber 6- bis 15-mal langsamer.
