# Arbeitsstand

[English](PROGRESS.md) · **Deutsch** · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Zurück zur README](README.de.md)

Diese Seite zeigt, woran gerade gearbeitet wird, auf welche Probleme die Entwicklung gestoßen ist und wie sie gelöst wurden. Einträge sind datiert und, wo möglich, mit Messwerten belegt. Status: *gelöst*, *in Arbeit*, *offen*.

Stand: 16. Dezember 2026

## Gerade in Arbeit

| Thema | Stand |
| --- | --- |
| Neuaufbau nach Gehirn-Vorbild im Testfeld ([Beschreibung](docs/brain-rebuild.de.md#neuaufbau-nach-gehirn-vorbild)) | alle Bausteine gebaut, 230 automatische Tests; 17 vorgegebene Probeläufe am 15.12. (erstes Wort meist 2,0 bis 3,3 s); Erprobung im echten Gespräch läuft |
| Gefühlsrichtungen für die kleinere Modellfassung im Testfeld | ausstehend |
| Hören und Sprechen | im Testfeld angeschlossen: Startsignal, wer spricht, Tonfall ([True Hearing](https://github.com/Lukas-Kotsivos/true-hearing)); Stimme etwa 9-mal schneller als Echtzeit; erstes Wort im Gesamtbetrieb noch 11 bis 23 s |
| Messung der neuen Gefühlsrichtungen im bestehenden System (Drang, Bindung an den Nutzer, Müdigkeit) | vorbereitet |
| Schlafmodus und Nachsehen vor dem ersten Wort: Test im echten Gespräch | gebaut, noch nicht getestet |
| Sprachnachrichten mit echtem Mikrofon | ausstehend |
| Träumen im Neuaufbau: Traumschlaf mit Platz für Sehen ([Plan](docs/roadmap.de.md)) | erforscht und geplant, nicht gebaut |

## Probleme und Lösungen

| Datum | Problem | Lösung | Ergebnis | Status |
| --- | --- | --- | --- | --- |
| 16.12.2026 | Das Testfeld konnte nur schreiben; im Gesamtbetrieb mit Stimme und Hören kam das erste Wort nach 11 bis 23 s | Stimme Stück für Stück (Qwen3-TTS, C++ auf der Grafikkarte), Füllwörter, Startsignal und Erkennen der eigenen Stimme aus True Hearing; Speicherbedarf wird gesenkt | Stimme etwa 9-mal schneller als Echtzeit, erster Ton 0,04 s; erstes Wort im Gesamtbetrieb noch zu langsam | in Arbeit |
| 15.12.2026 | Testfeld: erstes Wort erst nach 6 bis 25 s, einzelne Nachrichten bis 39 s, in einem vorgegebenen Gespräch mit 14 Nachrichten | Lesen bricht ab, sobald der Nutzer tippt; die Werkzeugliste wird nicht mehr bei jeder Unterbrechung der freien Zeit erneut angehängt; der feste Anfang bleibt im Speicher des Rechenprogramms; die Nachricht des Nutzers steht vor der internen Notiz; die Faktenkartei nutzt gespeicherte Fingerabdrücke; Zuwendungs-Beispiele werden beim Start gerechnet | meist 2,0 bis 3,3 s (Lauf 15 bis 17); alle Gehirn-Bausteine zusammen 0,13 bis 0,4 s; [Grafik und Messweise](docs/measurements.de.md#messwerte) | gelöst |
| 15.12.2026 | Testfeld: einzelne englische Wörter und gelegentlich fremde Schriften in deutschen Antworten | Englische Ausrutscher und fremde Schriften können im Gespräch nicht mehr gewählt werden; bei Arbeitsaufträgen bleibt Englisch erlaubt | Tempo unverändert (etwa 50 Wortteile/s) | gelöst im Gespräch |
| 15.12.2026 | Testfeld: grober Ton, nachdem Anima aus der freien Zeit geholt wurde | Genervtsein nach einer Unterbrechung hängt davon ab, wie tief Anima drin war, ansteigend über bis zu 10 Minuten | freundlicher Ton in den folgenden Läufen | gelöst |
| 15.12.2026 | Testfeld: Wetterwerte erfunden, während die Suche noch lief; „lass mich gucken“ ohne gestartete Suche | Solange ein Auftrag läuft, führen Zahlen oder „hab’s“ zu einer neuen Formulierung; so eine Zusage legt den Auftrag jetzt selbst an; ein Auftrag ohne Ergebnis wird bis zu dreimal versucht, danach sagt Anima es ehrlich | im letzten Lauf meldete Anima das echte Wetter von selbst, sobald der Auftrag fertig war | gelöst |
| 15.12.2026 | Erste Nachricht nach dem Start braucht noch etwa 8 bis 10 s | | | offen |
| 15.12.2026 | Die Prüfung meldet nach einem echten Ergebnis manchmal „unbelegt“ (unnötiger zweiter Versuch); Meldungen vom Arbeitstisch enthalten noch einzelne englische Wörter | | | offen |
| 14.12.2026 | Erster Gesprächstest im Testfeld: Das kleinere Sprachmodell übernahm Teile der internen Notiz wörtlich und erfand daraus Angaben über den Nutzer; dazu einzelne englische Wörter, Gedankenstriche und eine Standardfloskel nach einer negativen Bewertung | Notiz in einer Form, die nie sichtbar wird; neue Formulierung, wenn eine Antwort die Notiz übernimmt, sich wiederholt oder ins Englische rutscht; gespeichert wird nur die endgültige Antwort; Behauptungen werden gegen den Verlauf geprüft; erfundene Angaben aus dem Gedächtnis entfernt | | gelöst; erneuter Test ausstehend |
| 14.12.2026 | Das Sprachmodell des Testfelds lief versehentlich auf llama.cpp statt auf Strata | auf Strata umgestellt; llama.cpp bleibt als Rückfall | 48 bis 52 Wortteile/s | gelöst |
| 14.12.2026 | Antworten im typischen KI-Ton statt wie unter Freunden | Steuerrichtung für eine natürliche Redeweise aus 40 Messpaaren (natürliche gegen typische KI-Antwort); die Paare stehen nie im Eingabetext | in den späteren Schichten 20 von 20 ungesehenen Paaren richtig; mittlere Stärke kürzer und natürlicher, hohe Stärken schweifen ab | gelöst |
| 14.12.2026 | Prüfung des Testfelds: viele Bausteine nicht miteinander verbunden, Langzeitwert der Entscheidungen blieb null, Planer schaukelte sich auf | Bausteine verbunden; Langzeit-Nachtrag, der lernt, wie ein Verhalten Tage später gewirkt hat; Planer begrenzt; Gesamtzustand wird gespeichert | Simulation über 365 Tage stabil (Abdrift des Planers 0,2 statt 22,8), 74 MB Speicher | gelöst |
| 13. bis 14.12.2026 | Analyse des Gesamtsystems: fünf getrennte Gefühlsspeicher, ein älterer Denkweg ohne Aufruf, Kleinhirn-Baustein sagte schlechter voraus als eine feste Annahme | Neuaufbau nach Gehirn-Vorbild im Testfeld, siehe [README](docs/brain-rebuild.de.md#neuaufbau-nach-gehirn-vorbild) | Kleinhirn neu nach Marr und Albus: mittlerer Fehler 0,17 statt 0,27 auf echten Daten | in Arbeit |
| 12.12.2026 | Wirre und düstere Sätze nach einer neuen Eichung der Gefühlsstärke | frühere Eichung zurück | Probegespräch klar, kein Wortsalat | gelöst |
| 12.12.2026 | Einzelne englische Wörter in deutschen Antworten. Untersuchung des Modells: Deutsche Wörter sind in der Ausgabeschicht im Mittel 14 % leiser als englische; die Gefühlsrichtungen wirken zu 81 % in den späten Schichten | Gefühlslenkung in den späten Schichten begrenzt; kleines Spezialmodell als Englisch-Wächter | Englisch in 3 bis 5 statt 8 von 160 Testantworten; der Wächter erkennt 299 von 300 Fällen nach etwa 5 Wörtern (bisherige Regel 116 von 300), keine Fehlalarme in 306 echten Antworten | gelöst |
| 12.12.2026 | Anima sah nicht nach, wenn es nötig gewesen wäre, und erfand stattdessen; die bisherige Prüfung verpasste 16 von 23 echten Fällen | kleiner Lernkopf entscheidet vor dem ersten Wort, ob nachgesehen werden muss, und startet das Nachsehen selbst | spart 46 bis 50 % unnötiges Nachsehen bei höchstens 2 verpassten Fällen | gelöst; Test im echten Gespräch ausstehend |
| 12.12.2026 | Nach Pausen antwortete Anima langsamer (Satzmodell 0,9 bis 1,1 s statt 0,3 bis 0,6 s) | nächste freie Runde beginnt sofort; die Bausteine werden im Leerlauf warm gehalten; Ruhepausen bleiben | | gelöst; Messung ausstehend |
| 09.12.2026 | Bei starkem Gefühl ging Anima nicht auf die Frage ein. Messung: Die Mischung mehrerer zugewandter Gefühle zeigte zu 48 % gegen das Eingehen auf den Nutzer | Anteile gegen Eingehen, Satzfluss und Deutsch aus den Gefühlsrichtungen herausgerechnet (Schutzachsen) | weniger Monolog, kurze Fragen direkt beantwortet, keine leeren Antworten | gelöst |
| 09.12.2026 | Testläufe hinterließen Spuren im Gedächtnis | jeder Testlauf sichert alle Gedächtnisorte und spielt sie danach zurück | | gelöst |

Ältere Einträge (2. bis 8. Dezember 2026): [Archiv](docs/progress-archive.de.md).

## Bekannte Grenzen des aktuellen Aufbaus

- Mit dem neuen Rechenprogramm sind Bildeingabe und kleine Zusatzgewichte noch nicht verfügbar; dafür bleibt das bisherige Rechenprogramm per Umschalter erhalten.
- Die Fehlererkennung im Chat, die die Selbstverbesserung auslöst, ist noch nicht an echten Gesprächen geeicht.
- Im Testfeld arbeiten die Arbeitsplätze im Sprachmodell nacheinander, nicht gleichzeitig; eine lange Aufgabe kann das Gespräch kurz warten lassen.
- Die Bedeutungs-Anker des Lesens im Testfeld sind mit dem echten Satzmodell noch nicht nachgeprüft.
