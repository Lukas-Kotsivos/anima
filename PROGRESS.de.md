# Arbeitsstand

[English](PROGRESS.md) · **Deutsch** · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Zurück zur README](README.de.md)

Diese Seite zeigt, woran gerade gearbeitet wird, auf welche Probleme die Entwicklung gestoßen ist und wie sie gelöst wurden. Einträge sind datiert und, wo möglich, mit Messwerten belegt. Status: *gelöst*, *in Arbeit*, *offen*.

Stand: 15. Dezember 2026

## Gerade in Arbeit

| Thema | Stand |
| --- | --- |
| Neuaufbau nach Gehirn-Vorbild im Testfeld ([Beschreibung](README.de.md#neuaufbau-nach-gehirn-vorbild)) | alle Bausteine gebaut, mehr als 190 automatische Tests; Erprobung im echten Gespräch läuft |
| Gefühlsrichtungen für die kleinere Modellfassung im Testfeld | ausstehend |
| Spracherkennung für das Hören | Auswahl eines besseren Modells offen |
| Messung der neuen Gefühlsrichtungen im bestehenden System (Drang, Bindung an den Nutzer, Müdigkeit) | vorbereitet |
| Schlafmodus und Nachsehen vor dem ersten Wort: Test im echten Gespräch | gebaut, noch nicht getestet |
| Sprachnachrichten mit echtem Mikrofon | ausstehend |

## Probleme und Lösungen

| Datum | Problem | Lösung | Ergebnis | Status |
| --- | --- | --- | --- | --- |
| 14.12.2026 | Erster Gesprächstest im Testfeld: Das kleinere Sprachmodell übernahm Teile der internen Notiz wörtlich und erfand daraus Angaben über den Nutzer; dazu einzelne englische Wörter, Gedankenstriche und eine Standardfloskel nach einer negativen Bewertung | Notiz in einer Form, die nie sichtbar wird; neue Formulierung, wenn eine Antwort die Notiz übernimmt, sich wiederholt oder ins Englische rutscht; gespeichert wird nur die endgültige Antwort; Behauptungen werden gegen den Verlauf geprüft; erfundene Angaben aus dem Gedächtnis entfernt | | gelöst; erneuter Test ausstehend |
| 14.12.2026 | Das Sprachmodell des Testfelds lief versehentlich auf llama.cpp statt auf Strata | auf Strata umgestellt; llama.cpp bleibt als Rückfall | 48 bis 52 Wortteile/s | gelöst |
| 14.12.2026 | Antworten im typischen KI-Ton statt wie unter Freunden | Steuerrichtung für eine natürliche Redeweise aus 40 Messpaaren (natürliche gegen typische KI-Antwort); die Paare stehen nie im Eingabetext | in den späteren Schichten 20 von 20 ungesehenen Paaren richtig; mittlere Stärke kürzer und natürlicher, hohe Stärken schweifen ab | gelöst |
| 14.12.2026 | Prüfung des Testfelds: viele Bausteine nicht miteinander verbunden, Langzeitwert der Entscheidungen blieb null, Planer schaukelte sich auf | Bausteine verbunden; Langzeit-Nachtrag, der lernt, wie ein Verhalten Tage später gewirkt hat; Planer begrenzt; Gesamtzustand wird gespeichert | Simulation über 365 Tage stabil (Abdrift des Planers 0,2 statt 22,8), 74 MB Speicher | gelöst |
| 13. bis 14.12.2026 | Analyse des Gesamtsystems: fünf getrennte Gefühlsspeicher, ein älterer Denkweg ohne Aufruf, Kleinhirn-Baustein sagte schlechter voraus als eine feste Annahme | Neuaufbau nach Gehirn-Vorbild im Testfeld, siehe [README](README.de.md#neuaufbau-nach-gehirn-vorbild) | Kleinhirn neu nach Marr und Albus: mittlerer Fehler 0,17 statt 0,27 auf echten Daten | in Arbeit |
| 12.12.2026 | Wirre und düstere Sätze nach einer neuen Eichung der Gefühlsstärke | frühere Eichung zurück | Probegespräch klar, kein Wortsalat | gelöst |
| 12.12.2026 | Einzelne englische Wörter in deutschen Antworten. Untersuchung des Modells: Deutsche Wörter sind in der Ausgabeschicht im Mittel 14 % leiser als englische; die Gefühlsrichtungen wirken zu 81 % in den späten Schichten | Gefühlslenkung in den späten Schichten begrenzt; kleines Spezialmodell als Englisch-Wächter | Englisch in 3 bis 5 statt 8 von 160 Testantworten; der Wächter erkennt 299 von 300 Fällen nach etwa 5 Wörtern (bisherige Regel 116 von 300), keine Fehlalarme in 306 echten Antworten | gelöst |
| 12.12.2026 | Anima sah nicht nach, wenn sie es hätte tun müssen, und erfand stattdessen; die bisherige Prüfung verpasste 16 von 23 echten Fällen | kleiner Lernkopf entscheidet vor dem ersten Wort, ob nachgesehen werden muss, und startet das Nachsehen selbst | spart 46 bis 50 % unnötiges Nachsehen bei höchstens 2 verpassten Fällen | gelöst; Test im echten Gespräch ausstehend |
| 12.12.2026 | Nach Pausen antwortete Anima langsamer (Satzmodell 0,9 bis 1,1 s statt 0,3 bis 0,6 s) | nächste freie Runde beginnt sofort; die Bausteine werden im Leerlauf warm gehalten; Ruhepausen bleiben | | gelöst; Messung ausstehend |
| 09.12.2026 | Bei starkem Gefühl ging Anima nicht auf die Frage ein. Messung: Die Mischung mehrerer zugewandter Gefühle zeigte zu 48 % gegen das Eingehen auf den Nutzer | Anteile gegen Eingehen, Satzfluss und Deutsch aus den Gefühlsrichtungen herausgerechnet (Schutzachsen) | weniger Monolog, kurze Fragen direkt beantwortet, keine leeren Antworten | gelöst |
| 09.12.2026 | Testläufe hinterließen Spuren im Gedächtnis | jeder Testlauf sichert alle Gedächtnisorte und spielt sie danach zurück | | gelöst |
| 08.12.2026 | Fehlerhafte Werkzeugaufrufe (11 von 16 in einem Gesamttest), dadurch lange Wartezeit vor dem ersten Wort | Werkzeugbeschreibung in dem Format, auf das Qwen 4 trainiert ist | keine Fehlaufrufe im Folgetest | gelöst |
| 08.12.2026 | Schreibtempo durch das Rechenprogramm begrenzt | Wechsel von llama.cpp zum Rechenprogramm [Strata](https://github.com/Niko1221/Strata), selbst für diese Grafikkarte (AMD RX 6700 XT) gebaut und so erweitert, dass die Gefühlssteuerung je Anfrage gesetzt werden kann; Vorausraten mehrerer Wortteile eingeschaltet | 69 bis 70 Wortteile/s statt 38,1 (1,8-mal so schnell), gleiches Modell, gleiche Fragen; erstes Wort im echten Chatweg 0,2 bis 0,9 s | gelöst |
| 08.12.2026 | Pausen von 6 bis über 60 s vor einer Antwort. Gemessen mit dem Zähler des Treibers: Der Grafiktreiber hält die Karte an, während Linux Speicher umschichtet, den die Karte mitbenutzt | Modellteile werden direkt von der SSD gelesen, ohne den Datei-Zwischenspeicher des Systems umzuwälzen; feste Ablageplätze für zurückgestellte Gespräche | vorher mehrere Pausen von zusammen 24 bis 36 s je Testlauf, danach eine einzelne Pause von 6 s | gelöst |
| 08.12.2026 | Die Charakterrichtung enthielt auch Gefühlsanteile und zog die Stimmung in eine Richtung | Gefühlsanteile aus der Charakterrichtung herausgerechnet | 78 % des Stilanteils bleiben; Gefühle wirken nur noch über ihre eigenen Richtungen | gelöst |
| 08.12.2026 | Neue Datendatei fürs Vorausraten (veröffentlicht am 07.12.) geprüft | Mit dem verwendeten Modell gemessen; die bisherige Datei bleibt | Trefferquote 56 % mit der neuen gegen 65 bis 69 % mit der bisherigen | gelöst |
| 08.12.2026 | Wartezeit vor der Nebenarbeit: Nach einer Pause antwortete Anima langsamer als während der Arbeit | Keine Wartezeit mehr nach einer Antwort; die Nebenarbeit beginnt sofort und wird durch eine neue Nachricht unterbrochen. Die Nachricht wird schon beim Tippen eingelesen | Einlesen beim Absenden 0,1 s | gelöst |
| 08.12.2026 | Absturz der Hilfeausgabe des Rechenprogramms (leerer Wert im Hilfetext) | Tritt nur bei der Hilfeausgabe auf, nicht im Betrieb; dokumentiert | | offen, ohne Einfluss auf den Betrieb |
| 08.12.2026 | Absturz des Hauptprogramms beim Herunterfahren: Ein Arbeitsfaden rechnete noch, nachdem das Modell freigegeben war | Ursache gefunden | | offen |
| 07.12.2026 | Ein Update des Grafiktreibers (Mesa) legte den Vulkan-Weg lahm: Die Grafikkarte wurde nicht mehr gefunden, weil zuerst eine ältere Systembibliothek geladen wurde | Das Programm lädt die richtige Bibliothek jetzt vor allen anderen Teilen | Grafikkarte wird wieder gefunden, keine weiteren Ausfälle | gelöst |
| 07.12.2026 | Kein echter Schlaf: Das Ruhebedürfnis war eine Formel, keine Folge dessen, was am Tag passiert ist | Schlafmodus in drei Stufen gebaut: eine Warteschlange unverarbeiteter Erlebnisse, die am Tag wächst und im Schlaf wirklich abgearbeitet wird (einordnen, verdichten, abgleichen, starke Gefühle entschärfen, verblassen); Schlafzyklen mit Phasen; Träume werden mit Herkunft gespeichert, nie als Tatsache | an echten Daten geeicht: 21 Uhr 74 %, 23 Uhr 91 %, Mitternacht 100 % | gelöst; Test im echten Gespräch ausstehend |
| 07.12.2026 | Beim Bau des Schlafmodus zwei alte Fehler gefunden: Das Ruhebedürfnis zählte im Schnellweg seit 02.12. nicht mehr mit, die Tageslast hing seit 01.12. auf "schläft" | Beide behoben | Werte bewegen sich wieder | gelöst |
| 06.12.2026 | Das Gedächtnis kam beim Antworten nicht an: Gedächtniswerkzeug in 4 von 51 Antworten genutzt, Tätigkeiten aus der freien Zeit im Gespräch unbekannt, Datumsangaben gingen verloren ("gestern") | Tatenbuch, das das Programm selbst schreibt, Behauptungs-Prüfer, Uhrzeit an jeder Nachricht, Abruf nach Sinn, dauerhaftes Regelbuch, Zusammenfassung beim Ausschalten | 29 von 29 automatischen Tests | gelöst; Test im echten Gespräch ausstehend |
| 06.12.2026 | Erster Test der Selbstverbesserung: Anima antwortete sich selbst, drei Nachreichungen zu einer Antwort, interne Feldnamen sichtbar | Höchstens eine Nachreichung je Antwort; keine Nachreichung, wenn die Sache im Gespräch schon geklärt ist; Felder sauber abgeschnitten | keine Wiederholung in Folgetests | gelöst |
| 04.12.2026 | Erstes Wort im Gespräch nach 41 bis 45 s, Ausreißer bis 51 s. Antworten mit Gefühl wurden ohne Gefühl nachgelesen, der Erinnerungsabruf blockierte die Antwort | Gefühlszustand beim Nachlesen behalten, Abruf erst nach einer Ruhezeit, Gespräch beim Mitlesen an seinem Platz behalten | Median 1,1 s (06.12., 34 Antworten) | gelöst |
| 04.12.2026 | Starthänger: Ausschalten kurz vor einem Start ließ das Programm endlos warten | Start wartet, bis das Ausschalten fertig ist, und zeigt den aktuellen Schritt und den Grund eines Abbruchs | | gelöst |
| 04.12.2026 | Bei starkem Gefühl stand eine interne Denk-Markierung wörtlich in der Antwort | Markierung in der Ausgabe gesperrt | | gelöst |
| 04.12.2026 | Rückkehr aus der freien Zeit ins Gespräch dauerte 21 s | Getrennte Arbeitsbereiche für Gespräch und Nebenarbeit | 1,8 s | gelöst |
| 03.12.2026 | llama.cpp ignorierte Steuervektoren beim Aufbau von Qwen 4 | Unterstützung in llama.cpp ergänzt | am 05.12. als [Pull Request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) übernommen | gelöst |
| 03.12.2026 | Im Arbeitsspeicher festgehaltene Modellteile wurden durch Testläufe in den komprimierten Auslagerungsspeicher geschoben; das System hing | Festhalten nur noch in einem Speicherbereich, der vom Auslagern ausgenommen ist | keine weiteren Hänger dieser Art | gelöst |
| 02. bis 03.12.2026 | Das Modell passt nicht in den Grafikspeicher; Modellteile mussten von der SSD gelesen werden (6,5 bis 8,2 Wortteile/s) | Die meistgenutzten Modellteile bleiben im Arbeitsspeicher und werden schon beim Tippen vorgeladen | erstes Wort 0,6 s; 8,6 Wortteile/s; diese Teile decken 98 % der Experteneinsätze | gelöst, später durch Qwen 4 abgelöst |

## Bekannte Grenzen des aktuellen Aufbaus

- Mit dem neuen Rechenprogramm sind Bildeingabe und kleine Zusatzgewichte noch nicht verfügbar; dafür bleibt das bisherige Rechenprogramm per Umschalter erhalten.
- Die Fehlererkennung im Chat, die die Selbstverbesserung auslöst, ist noch nicht an echten Gesprächen geeicht.
- Im Testfeld arbeiten die Arbeitsplätze im Sprachmodell nacheinander, nicht gleichzeitig; eine lange Aufgabe kann das Gespräch kurz warten lassen.
- Die Bedeutungs-Anker des Lesens im Testfeld sind mit dem echten Satzmodell noch nicht nachgeprüft.
