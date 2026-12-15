# Messwerte und Modellwahl

[English](measurements.md) · **Deutsch** · [Español](measurements.es.md) · [Français](measurements.fr.md) · [Русский](measurements.ru.md) · [Zurück zur README](../README.de.md)

## Messwerte

**Testfeld: Zeit bis zum ersten Wort (15. Dezember 2026)**

<p align="center"><img src="../bilder/first-word-test-runs.de.png" alt="Zeit bis zum ersten Wort in 17 Probeläufen" width="100%"></p>

*Messweise.* 17 Probeläufe mit demselben vorgegebenen Gespräch aus 14 Nachrichten im Schreibstil des Nutzers, darunter ein Daumen runter nach Nachricht 6 und eine Bitte, die eine Internetsuche startet. Jeder Lauf arbeitete auf einer Kopie des Gedächtnisses. Gemessen ist die Zeit vom Senden einer Nachricht bis zum ersten sichtbaren Wort im Chatfenster. Gezeigt sind Nachricht 2 bis 14 (n = 11 je Lauf, dazu die Nachricht direkt nach Daumen runter); die erste Nachricht nach dem Start (etwa 8 bis 10 s) ist nicht enthalten. Zwischen den Läufen wurde geändert; die Läufe sind also eine Folge von Entwicklungsschritten, keine Wiederholungen. Sprachmodell: die kleinere Qwen-4-Fassung des Testfelds auf Strata, Testsystem wie unten.

*Wohin die Zeit geht* (Lauf 15, Nachricht 2 bis 14):

| Schritt | Zeit |
| --- | --- |
| freie Zeit unterbrechen, wenn der Nutzer tippt | unter 0,1 bis 1 s |
| alle Gehirn-Bausteine zusammen (Lesen, Gefühle, Gedächtnis, Torwächter, Planer) | 0,13 bis 0,4 s, davon Satzmodell 0,12 bis 0,38 s und Gehirnlogik 12 bis 15 ms |
| Sprachmodell liest den neuen Gesprächsteil (etwa 900 bis 1.300 Wortteile) | 1,9 bis 2,3 s |
| Sprachmodell schreibt die Antwort | 1 bis 3 s (48 bis 52 Wortteile/s) |
| Prüfungen (Englisch, Notiz, Vorgriff) | 1 bis 4 ms |
| zweiter Versuch, nur wenn eine Prüfung anschlägt (3 bis 5 von 14 Nachrichten) | 3 bis 5 s zusätzlich |

Die Hauptursachen der früheren Wartezeiten waren der Reihe nach: Die Werkzeugliste wurde bei jeder Unterbrechung erneut an den Zettel der freien Zeit gehängt; das Rechenprogramm hatte zu wenig Platz, um frühere Gesprächsstände zu behalten; der feste Anfang wurde bei jeder Antwort neu gelesen; die Faktenkartei rechnete gespeicherte Einträge neu; Beispiele für Zuwendung wurden erst beim ersten Gebrauch gerechnet. Alle fünf sind behoben. Offen bleiben die erste Nachricht nach dem Start und die übrige Lesezeit, die sich mit einem gesicherten Stand nach jeder Antwort weiter kürzen ließe.

**Testfeld: Sprechen (16. Dezember 2026, erste Messungen)**

*Messweise.* Stimme: Qwen3-TTS in einer C++-Umsetzung (Vulkan) auf der Grafikkarte des Testsystems. Echtzeitfaktor = Rechenzeit geteilt durch die Länge des erzeugten Tons; erster Ton = Zeit vom Text eines Stücks bis zu seinen ersten Tonwerten. Gesamtbetrieb: zwei vorgegebene gesprochene Gespräche von je etwa 3 Minuten (künstlich erzeugte Stimmen), bei denen Sprachmodell, Hören und Stimme gleichzeitig liefen. Erste Messungen, noch nicht wiederholt.

| Messgröße | Ergebnis |
| --- | --- |
| Stimme, kleines Modell (0,6B), Echtzeitfaktor | 0,11 (etwa 9-mal schneller als Echtzeit) |
| Stimme, größeres Modell (1,7B), Echtzeitfaktor | 0,15 |
| erster Ton eines Stücks | 0,04 s |
| Stimme stattdessen auf dem Prozessor (4 Kerne), Echtzeitfaktor | 0,77 |
| erstes Wort im Gesamtbetrieb (2 Proben) | 11 bis 23 s, noch nicht brauchbar |

Ursache des langsamen ersten Worts, soweit gemessen: Mit Stimme, Sprachmodell und Hören zusammen waren Grafikspeicher und Arbeitsspeicher voll, und das System lagerte aus; das Sprachmodell las den Gesprächsanfang dann mit etwa 120 statt 400 Wortteilen pro Sekunde. Daran wird gearbeitet.

**Testsystem**

| Teil | Ausstattung |
| --- | --- |
| Prozessor | AMD Ryzen 5 7600 (6 Kerne) |
| Arbeitsspeicher | 32 GB DDR5 |
| Grafikkarte | AMD Radeon RX 6700 XT, 12 GB |
| Speicher | NVMe-SSD, PCIe |
| Betriebssystem | Linux |
| Rechenprogramm | llama.cpp (Vulkan) für die Ergebnisse unten; seit 8. Dezember 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), siehe [Arbeitsstand](../PROGRESS.de.md) |
| Sprachmodell | Qwen 4 35B-A3B, auf 4 Bit verkleinert |

**Ergebnisse**

| Messgröße | Qwen 4 35B-A3B | Bisheriges Modell |
| --- | --- | --- |
| Schreibtempo, Testprogramm (nur Modell) | 36 bis 44 Wortteile/s | |
| Schreibtempo, Testprogramm mit Strata und Vorausraten mehrerer Wortteile | 69 bis 70 Wortteile/s | |
| Schreibtempo, gesamtes Anima-System im Gespräch | Median 28,9 Wortteile/s (28 Antworten, 13,8 bis 31,1) | Median 8,3 Wortteile/s (16 Antworten, 6,6 bis 10,9) |
| Erstes Wort, Modell geladen (Testprogramm) | 0,1 s | |
| Erstes Wort, gesamtes Anima-System im Gespräch | Median 1,1 s (34 Antworten, 0,2 bis 2,4 s) | Median 0,7 s (29 Antworten) |
| Erste Antwort nach dem Start | 1,5 bis 1,7 s | |
| Ladezeit des Modells | 3 s | |
| Rückkehr aus der freien Zeit ins Gespräch | ausstehend | 1,8 s, vor der Optimierung 21 s |

**Messweise.** Das Schreibtempo ist die Zahl der Wortteile (Tokens), die pro Sekunde während einer Antwort geschrieben werden, gemessen im normalen Gesprächsmodus ohne ausführliches Nachdenken. „Modell geladen“ heißt, das Modell liegt bereits im Speicher (Warmstart); „erste Antwort nach dem Start“ ist die erste Antwort nach dem Laden (Kaltstart). Die Werte des Testprogramms stammen aus einem eigenständigen Programm, das nur das Sprachmodell lädt; jede Einstellung wurde in mehreren Durchläufen gemessen, angegeben ist die beobachtete Spanne. Die Werte des Gesamtsystems stammen aus dem Protokoll, das Anima zu jeder Antwort im echten Gespräch schreibt (Qwen 4: Gespräche vom 6. Dezember 2026; bisheriges Modell: Abschlusstest vom 3. Dezember 2026). Beim Schreibtempo zählen nur Antworten ab 20 Wortteilen, beim ersten Wort nur Antworten ohne Werkzeugaufruf. Im Gesamtsystem laufen Gefühlslenkung, Gedächtnis und weitere Bausteine mit; der Abstand zum Testprogramm wird weiter untersucht.

**Gefühlsrichtungen (Qwen 4)**

Jede Gefühlsrichtung wird aus Beispielpaaren gemessen: dieselbe Nachricht des Nutzers, einmal in diesem Gefühl beantwortet, einmal neutral oder gegenteilig. Die Nachrichten sind im echten Schreibstil des Nutzers formuliert, und in den Verhaltensbeispielen nennt keines das Gefühl beim Namen. Zur Prüfung wird die Richtung aus der einen Hälfte der Paare berechnet und an der anderen Hälfte getestet.

| Quelle der Beispiele | Richtungen | Paare je Richtung | Übereinstimmung der Hälften | Treffer auf ungesehenen Beispielen |
| --- | --- | --- | --- | --- |
| Sätze mit Gefühlswörtern | 3 | 50 | 0,93 bis 0,94 | 100 % |
| Verhalten im Gespräch, gegen eine neutrale Antwort | 6 | 12 | 0,19 bis 0,90 | 83 bis 100 % |
| Verhalten im Gespräch, gegen alle anderen Gefühle oder das Gegenteil | 10 | 16 | 0,46 bis 0,84 | 89 bis 100 % |

Übereinstimmung der Hälften ist die Kosinus-Ähnlichkeit der beiden Teilrichtungen (1 bedeutet gleiche Richtung). Treffer heißt, dass die Richtung bei einem nicht zur Berechnung genutzten Paar die Antwort im Gefühl richtig von der Vergleichsantwort unterscheidet. Für jedes Gefühl wird außerdem in 17 Stufen die stärkste Lenkung gesucht, bei der die Antworten noch klar und zusammenhängend bleiben; diese Stufe gilt als 100 %. Die Erkennung, ob der Nutzer auf Anima eingeht, erkannte 12 von 12 und 14 von 14 Testsätzen ohne Fehlalarm.

**Entwicklungsverlauf**

```mermaid
xychart-beta
    title "Schreibtempo im echten Gespräch (Wortteile pro Sekunde, Median)"
    x-axis ["03.12. bisheriges Modell", "04.12. Qwen 4, erster Einbau", "06.12. Qwen 4, Gesamtsystem"]
    y-axis "Wortteile/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Datum | Schritt | Gemessen |
| --- | --- | --- |
| 30.11.2026 | Prototyp: Kern, Gefühlswerte, Gedächtnis, Chatseite, Prüfset mit 25 Fragen | etwa 17 von 25 Antworten gut |
| 01.12.2026 | Herkunft je Erinnerung, Stimmung über mehrere Tage, eigenes Denken in Pausen | umgesetzt |
| 02.12.2026 | größeres Modell mit Expertenmischung, Modellteile aus SSD und Arbeitsspeicher | 6,5 bis 8,2 Wortteile/s |
| 03.12.2026 | Tempo-Umbau: Mitlesen beim Tippen, 16 GB Modellteile fest im Arbeitsspeicher | erstes Wort 0,6 bis 0,7 s; 8,6 Wortteile/s; 16 GB decken 98 % der Experteneinsätze |
| 03.12.2026 | Gefühle als Steuervektoren direkt im Denken, Intensitätsskala | Erkennung von Zuwendung 12 von 12 |
| 04.12.2026 | Qwen 4 35B-A3B, Steuervektoren für Qwen 4 in llama.cpp ergänzt, getrennte Arbeitsplätze für Gespräch und freie Zeit | 36 bis 44 Wortteile/s; Rückkehr aus der freien Zeit 1,8 s statt 21 s; 19 Gefühlsrichtungen gemessen |
| 04.12.2026 | erster Einbau von Qwen 4 in das Gesamtsystem, zehn Alltagssituationen (zum Beispiel übergangene Begeisterung, Lob, lange Stille) | Median 25,1 Wortteile/s im Gespräch; Hänger bis 51 s vor dem ersten Wort gefunden und behoben |
| 05.12.2026 | Beitrag zu llama.cpp übernommen | |
| 06.12.2026 | eigener Arbeitsplatz für Selbstverbesserung, Sprachnachrichten und Vorlesen, Gedächtnis mit Belegen, Drang und Bindung an den Nutzer | Median 28,9 Wortteile/s und erstes Wort Median 1,1 s im Gespräch; Erinnerungswerkzeug vor dem Gedächtnisumbau in 4 von 51 Antworten genutzt; Sprachnachrichten 8 von 8, Gedächtnis 29 von 29 automatischen Tests |
| 07.12.2026 | Schlafmodus: Warteschlange unverarbeiteter Erlebnisse, Schlafzyklen, Träume mit Herkunft | an echten Daten geeicht |
| 08.12.2026 | Rechenprogramm Strata; erste Bausteine nach Gehirn-Vorbild im bestehenden System | 69 bis 70 Wortteile/s (Testprogramm); erstes Wort 0,2 bis 0,9 s |
| 09.12.2026 | Schutzachsen: Ein starkes Gefühl überhört keine Frage mehr | weniger Monolog, keine leeren Antworten im Gesamttest |
| 12.12.2026 | Untersuchung des Modells; kleine Spezialmodelle: Englisch-Wächter und Lernkopf fürs Nachsehen | Englisch-Wächter 299 von 300 nach etwa 5 Wörtern, keine Fehlalarme in 306 echten Antworten |
| 13. bis 14.12.2026 | Analyse des Gesamtsystems; Konzept mit zwei Hälften; Neuaufbau nach Gehirn-Vorbild im Testfeld | Versuch zwei Hälften 93 % statt 58 %; mehr als 190 automatische Tests (230 am 15.12.) |
| 15.12.2026 | 17 vorgegebene Probeläufe im Testfeld; Antwortzeit, Sprache und Ehrlichkeit bei Aufträgen | erstes Wort meist 2,0 bis 3,3 s statt 6 bis 25 s; 230 automatische Tests |
| 16.12.2026 | Testfeld spricht: Stimme Stück für Stück, angeschlossen an das Schwesterprojekt True Hearing | Stimme etwa 9-mal schneller als Echtzeit, erster Ton 0,04 s; erstes Wort im Gesamtbetrieb noch 11 bis 23 s |

## Modellwahl

Anima ist an kein bestimmtes Modell gebunden. Erscheint ein besseres, frei lizenziertes Modell, das auf einem Heim-PC läuft, wird der Sprachbaustein ersetzt; Gedächtnis und Charakter bleiben erhalten. Aktuell ist es Qwen 4 35B-A3B (Apache-Lizenz 2.0).
