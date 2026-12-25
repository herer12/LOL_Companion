# Konzept – Rengar-Matchup, Champion-Infos und Counterpick

Stand: 2026-12-25 · Status: Vorschlag fürs Team, noch kein Code

Persönliche Windows-App für dich und höchstens drei Freunde. Sie läuft neben League und hat drei Menüs:

| Menü | Champions | Aus dem [Teamplan](../../Planning/features.md) |
|---|---|---|
| **1. Rengar-Matchup** mit Notizen nach dem Match | nur Rengar im Jungle | F3, F4 |
| **2. Champion-Infos** mit Builds, WPA, One-Tricks, Matchups | alle | F1, F4 (WPA und One-Tricks sind neu) |
| **3. Counterpick** nach deinem Champion-Pool | alle | F2 |

Alles läuft lokal auf dem PC. Es gibt keinen Server und keine Website. „Du“ meint in diesem Dokument immer die Person, die die App benutzt.

## Mit dem Team zu klären

Das Konzept baut auf dem [Techstack- und Architekturplan](https://github.com/herer12/LOL_Companion/blob/Planning/Planning/techstack.md) auf. An vier Stellen weicht es davon ab. Das muss das Team entscheiden, bevor diese Teile gebaut werden:

| # | Thema | Teamplan | Dieses Konzept | Vorschlag |
|---|---|---|---|---|
| 1 | **Spiele sammeln** | Persönliche Keys werden nicht zum massenhaften Sammeln benutzt, daraus entstehen keine globalen Winrates. | Menü 2 braucht viele fremde Spiele für WPA und Winrates, Menü 3 für die Matchups. | Zuerst bei Riot anfragen. Riot erlaubt persönliche Keys für „personal research“, nennt zusammengefasste Spielerstatistiken aber als Beispiel für Production-Keys. |
| 2 | **Externe Daten** | Keine externe Matchup-Quelle im MVP. | Winrates von Lolalytics, Schwierigkeit und Tipps aus ScrubNoobs Sheet. | Nutzungsbedingungen prüfen und ScrubNoob fragen. |
| 3 | **Sprache** | Alle Inhalte auf Deutsch. | Rengar-Tipps auf Englisch. | Tipps beim Vorbereiten übersetzen, falls das Team dabei bleibt. |
| 4 | **Tabellen teilen** | Matchdaten werden nicht weitergegeben. | Eine Person rechnet, die anderen bekommen die fertigen Tabellen. | Hängt an Punkt 1. Sonst sammelt jeder mit eigenem Key. |

**Ohne diese Entscheidungen baubar:** Rengar-Matchup mit Handauswahl, die festen Item-Regeln und die Notizen. ScrubNoobs Texte bleiben bis zu seiner Zusage nur lokal und kommen nicht ins Repo.

## Menü 1: Rengar-Matchup

### Ziel

Du lädst ins Spiel, schaust auf den zweiten Monitor und weißt nach etwa 20 Sekunden Lesen:

1. Wie schwer ist das Matchup?
2. Kann ich auf Level 3 invaden?
3. Was soll ich tun, was soll ich lassen?
4. Welche Items lohnen sich gegen dieses Gegnerteam?
5. Was habe ich mir beim letzten Mal gegen diesen Champion notiert?

Nach dem Match hältst du fest, was gut und was schlecht lief. Beim nächsten Spiel gegen denselben Champion steht das ganz oben.

**Nicht dabei:** In-Game-Overlay, Timer, Tipps während des Spiels.

### Ablauf

| Phase | Was die App macht |
|---|---|
| App läuft im Hintergrund | Prüft, ob es einen neuen Patch gibt, und sammelt Spiele für Menü 2 und 3. |
| Ladebildschirm | Erkennt den gegnerischen Jungler und die vier anderen Gegner, holt die aktuellen Daten und zeigt die Matchup-Ansicht auf dem zweiten Monitor. |
| Im Spiel | Die Ansicht bleibt unverändert stehen, falls du nachlesen willst. |
| Nach dem Spiel | Öffnet das Notizformular mit bereits eingetragenen Spieldaten. |

Spielst du nicht Rengar, öffnet sich diese Ansicht nicht. Erkennt die App den Jungler nicht oder falsch, wählst du ihn über ein Suchfeld selbst aus.

### Matchup-Ansicht

Beispiel mit echten Daten (Patch 16.24, abgerufen am 2026-12-25). Die Notiz oben und das Gegnerteam (Sett, Bel'Veth, Ekko, Jinx, Karma) sind erfunden. Die Winrate ist hier noch für Emerald+, in der App gilt dein aktueller Rang.

```
┌────────────────────────────────────────────────────────────┐
│ RENGAR  vs  BEL'VETH                 Schwierigkeit 10 / 10 │
│ 2,9 Punkte schlechter als Rengars Durchschnitt             │
│ Winrate 43,8 %  (1.882 Spiele, Emerald+, Patch 16.24)      │
├────────────────────────────────────────────────────────────┤
│ DEINE NOTIZ VOM LETZTEN MAL                                │
│ "Raptoren-Ward vergessen, auf Level 2 gestorben."          │
├────────────────────────────────────────────────────────────┤
│ LEVEL-3-INVADE:  keine Angabe im Sheet                     │
├──────────────────────────────┬─────────────────────────────┤
│ DO                           │ DON'T                       │
│ • Ward raptor entrance early │ • Fight her at level 1-2    │
│ • Jump first, burst her      │ • Take an even 1v1          │
│ • Root her to stop Q dashes  │ • Leap into her W           │
├──────────────────────────────┴─────────────────────────────┤
│ ITEMS GEGEN DIESES TEAM                                    │
│ • Serpent's Fang – 3x Shields: Sett, Ekko, Karma           │
│ • Edge of Night – Bel'Veths W unterbricht deinen Sprung    │
├────────────────────────────────────────────────────────────┤
│ PATCH: Bel'Veth in 26.24 nicht geändert                    │
│ ▸ Originaltext von ScrubNoob     ▸ Lolalytics öffnen       │
└────────────────────────────────────────────────────────────┘
```

Regeln für die Anzeige:

- Höchstens drei Punkte pro Spalte. Der ganze Originaltext ist aufklappbar.
- Die Tipps sind auf Englisch, die Beschriftungen auf Deutsch.
- Schwierigkeit und Winrate stehen nebeneinander und werden **nicht** verrechnet. Das eine ist ScrubNoobs Einschätzung auf hohem Niveau, das andere der Durchschnitt vieler Spieler.
- Zur Winrate steht immer die Zahl der Spiele. Unter 200 Spielen (Startwert, anpassbar) erscheint „wenig Daten“ und zusätzlich der Wert für Emerald+.

### Items gegen das Gegnerteam

Hier zählt das **ganze** Gegnerteam, nicht nur der Jungler. Die Ansicht beantwortet zwei Fragen:

1. **Was ist gerade allgemein gut?** Die stärksten Rengar-Items im aktuellen Patch nach WPA und Winrate, aus denselben Daten wie Menü 2. Das kommt erst, wenn genug Spiele gesammelt sind.
2. **Was lohnt sich gegen diese fünf Gegner?** Feste Regeln, die sofort funktionieren:

| Gegnerteam | Vorschlag für Rengar |
|---|---|
| Mindestens 2 Gegner mit starken Shields, z. B. Karma, Ekko, Sett | Serpent's Fang |
| Mindestens 2 Gegner mit starker Heilung, z. B. Soraka, Aatrox | Früh Executioner's Calling, später Mortal Reminder oder Chempunk Chainsword |
| Wichtige Fähigkeit, die deinen Sprung abbricht, z. B. Poppy, Rek'Sai, Wukong | Edge of Night |
| Mindestens 2 Tanks | Serylda's Grudge, Lord Dominik's Regards oder Black Cleaver |
| Mindestens 3 Gegner mit magischem Schaden | Mercury's Treads, Hexdrinker und später Maw of Malmortius |
| Mindestens 3 Gegner mit viel Schaden durch Angriffe | Plated Steelcaps |

Die Zahlen sind Startwerte und werden nach echten Spielen angepasst.

- **Nur passende Items:** Jeder Champion hat eine Liste erlaubter Items. Rengar bekommt nur, was zu AD und Lethality passt. Am Anfang gibt es diese Liste nur für Rengar.
- **Immer mit Grund:** Neben dem Item stehen die Gegner, wegen denen es vorgeschlagen wird. Höchstens drei Vorschläge, der stärkste zuerst.
- **Vorschlag, keine Vorschrift:** Trifft keine Regel zu, steht dort „kein spezielles Item nötig“.
- **ScrubNoob zählt mit:** Nennt sein Sheet ein Item gegen den gegnerischen Jungler, steht es zuerst. Das gilt für Edge of Night (Gragas, Nocturne, Poppy, Rek'Sai, Wukong, Zac), Serpent's Fang (Ivern) und Mortal Reminder (Dr. Mundo, Zac).
- **Stand Ladebildschirm:** Die Vorschläge richten sich nach den Champions. Was die Gegner im Spiel kaufen, wird nicht ausgewertet.

**Woher die App weiß, wer Shields hat:** In Riots Data Dragon sind Shields und Heilung in den Fähigkeitstexten markiert. In Patch 16.24 finden sich so 53 Champions mit Shields. Das reicht allein nicht: Blitzcrank und Malphite fehlen, weil ihr Shield nur im Passiv-Text steht, und die Stärke steht nirgends. Deshalb wird die Liste einmal von Hand geprüft und in „stark“ und „schwach“ eingeteilt.

### Winrate richtig lesen

Die Winrate gilt für deinen **aktuellen Rang**. Rengar ist schwer zu spielen, deshalb kann seine Winrate insgesamt niedrig sein, ohne dass das einzelne Matchup schlecht ist. Die App zeigt darum zuerst den **Abstand zu Rengars Durchschnitt** im selben Rang:

- Rengar gewinnt im Schnitt 46,7 %, gegen Bel'Veth 43,8 %: Das Matchup ist 2,9 Punkte schlechter als üblich.
- Dass Rengar allgemein schwer ist, steckt in beiden Zahlen und fällt beim Vergleich weitgehend heraus.
- Nicht herausgerechnet wird, wenn ein bestimmtes Matchup nur für ungeübte Rengar-Spieler schwer ist. Dafür stehen ScrubNoobs Einschätzung und deine eigene Bilanz daneben.

Den Rang liest die App aus dem League-Client (Solo/Duo). Klappt das nicht oder hast du keinen Rang, stellst du ihn von Hand ein.

### Level-3-Invade

Die Einstufung wird von Hand aus dem Sheet übernommen. Eine automatische Textsuche nach „level 3“ wäre falsch: Bei Bel'Veth heißt es zum Beispiel „survive until level 3“.

| Stufe | Champions (Stand 2026-12-25) |
|---|---|
| **Ja** (23) | Amumu, Briar, Diana, Ekko, Evelynn, Jarvan IV, Kha'Zix, Kindred, Lillia, Naafiri, Nunu, Olaf, Qiyana, Rammus, Sejuani, Shyvana, Sylas, Taliyah, Talon, Vi, Viego, Volibear, Zac |
| **Bedingt** (7) | Elise (wenn du ihren Weg kennst), Fiddlesticks (mit Prio), Gwen (wenn du sie überraschst), Hecarim (niedrige Elo), Skarner (schwer), Trundle (schwer), Warwick (nur unter Gold) |
| **Nein** (5) | Karthus, Lee Sin, Rek'Sai, Zed, Zyra |
| **Keine Angabe** (20) | Aatrox, Ambessa, Bel'Veth, Brand, Dr. Mundo, Gragas, Graves, Ivern, Jax, Jayce, Kayn, Master Yi, Nidalee, Nocturne, Pantheon, Poppy, Shaco, Udyr, Wukong, Xin Zhao |

Warnt das Sheet davor, dass der Gegner **dich** früh invadet (Elise, Kayn, Kindred, Nidalee, Shaco), bekommt das eine eigene Zeile.

### Notizen nach dem Match

Automatisch eingetragen: Datum, Gegner, Sieg/Niederlage, KDA, CS, Spieldauer, Patch.

Du füllst aus (alles freiwillig, Ziel unter einer Minute):

- **Was lief gut?**
- **Was lief schlecht?**
- **Worauf achte ich nächstes Mal?** Dieser Satz steht beim nächsten Matchup ganz oben.
- **Level-3-Invade:** nicht versucht / geklappt / schiefgegangen
- **Gefühlte Schwierigkeit:** 1–10

Dazu eine Übersicht aller Notizen, filterbar nach Gegner, mit deiner eigenen Bilanz pro Matchup. Die Notizen liegen nur auf deinem PC und nicht im Repo.

## Menü 2: Champion-Infos

Du suchst einen Champion und siehst sofort den zuletzt berechneten Stand:

- **Builds, Items, Runen:** WPA, Winrate und Anzahl der Spiele nebeneinander. Runen bekommen am Anfang nur die Winrate, weil ihre WPA auch Spielerstärke und Draft braucht.
- **Matchups:** gute und schlechte Gegner auf der Lane.
- **One-Tricks:** was Spieler bauen, die fast nur diesen Champion spielen. Riot hat dafür keine Liste, die App muss diese Spieler selbst finden. Das kostet viele Abfragen, deshalb zuerst nur für Rengar.

### Was WPA bedeutet

> WPA = Winrate mit dem Item − durchschnittliche Siegchance direkt vor dem Kauf

Eine hohe Winrate kann nur heißen, dass das Item gekauft wird, wenn man schon vorne liegt. WPA rechnet das heraus. Die Methode ist [öffentlich beschrieben](https://coachless.gg/wpa). Gerechnet wird nur mit eigenen Riot-Daten, nichts wird von Coachless übernommen.

WPA steht nie ohne Anzahl der Käufe da. Unter 1.000 Käufen erscheint „wenig Daten“ (Startwert, anpassbar).

## Menü 3: Counterpick

1. Du trägst den Gegner und deine Rolle ein.
2. Du siehst mehrere Picks, sortiert nach Matchup-Stärke und deiner Mastery, jeweils mit kurzer Begründung.
3. Du filterst: nur Champions, die du spielst, oder einzelne ausblenden. Die Auswahl bleibt gespeichert.

Beispiel (erfunden): Qiyana ist gegen den Gegner am stärksten, du spielst sie aber nicht. Ekko ist nur Dritter, hat bei dir aber die dritthöchste Mastery. Er steht deshalb oben.

Die App zeigt immer mehrere Möglichkeiten. Riot erlaubt keine Apps, die Entscheidungen vorschreiben.

## Eigene Daten sammeln

> **Noch nicht freigegeben:** widerspricht dem aktuellen Teamplan, siehe „Mit dem Team zu klären“, Punkt 1.

Der Sammler holt Ranked-Solo/Duo-Spiele über die Riot-API, solange die App läuft. Sie sollte deshalb mit Windows starten und im Hintergrund bleiben. In jedem Spiel stecken zehn Champions, dadurch entstehen automatisch Daten für alle.

Ein persönlicher Key erlaubt 100 Anfragen pro 2 Minuten und Region. Bei zwei Anfragen pro Spiel sind das höchstens rund 1.500 Spiele pro Stunde. Gerechnet für eine Region, 14 Tage pro Patch und einen Champion, der in 5 % der Spiele vorkommt:

| App läuft pro Tag | Spiele pro Patch | Käufe eines beliebten Items | Unsicherheit |
|---|---|---|---|
| 3 Stunden | ca. 63.000 | ca. 950 | ca. ±2,9 Punkte |
| 8 Stunden | ca. 168.000 | ca. 2.500 | ca. ±1,8 Punkte |

- **Neuer Patch:** Die App erkennt ihn und zählt neu. Bis genug Spiele da sind, zeigt sie den alten Patch, klar markiert.
- **Einzelne Matchups:** Bei 63.000 Spielen kommt ein bestimmtes Lane-Matchup nur rund 160-mal vor (ca. ±8 Punkte). Deshalb werden dafür mehrere Patches zusammengerechnet.
- **Freunde:** Jeder trägt seinen eigenen Key ein, wie im Teamplan. Ob fertige Tabellen geteilt werden, ist offen (Punkt 4).

## Datenquellen

| Quelle | Liefert | Aktualisierung |
|---|---|---|
| [ScrubNoob's Rengar Bible](https://docs.google.com/spreadsheets/d/1Ap-eyaX3nmLWQibwFEh2nHS367Mw5_WVfn_-jFOzrGk/edit?usp=sharing) | Schwierigkeit 1–10, Kommentare | Bei jedem Spiel |
| [Lolalytics](https://lolalytics.com/lol/rengar/vs/belveth/build/?lane=jungle&vslane=jungle) | Winrate, Abstand zum Durchschnitt und Anzahl Spiele pro Matchup, für deinen aktuellen Rang | Pro Matchup höchstens einmal am Tag |
| [Riot Patch Notes](https://www.leagueoflegends.com/en-us/news/tags/patch-notes/) | Änderungen an Rengar und am Gegner | Bei neuem Patch |
| Riot-API (persönlicher Key) | Spiele mit Item-Käufen und Spielverlauf, Mastery | Laufend, solange die App läuft |
| Riot Data Dragon | Aktuelle Patch-Nummer, Champion-, Item- und Runen-Namen, Item-Werte, Shields und Heilung, Bilder | Bei neuem Patch |
| League-Client auf deinem PC | Champions, Rollen, Spielphase, dein Rang, Endergebnis | Laufend |
| Deine Notizen | Gut / schlecht / nächstes Mal | Nach jedem Match |

### Wie die Rengar-Tipps aktuell bleiben

Die Kurzfassungen (Do, Don't, Invade) werden einmal vorbereitet und mitgeliefert. Es läuft keine KI in der App, es entstehen keine Kosten. Dadurch können sie veralten. Die App geht damit so um:

- **Sheet geändert:** Sie vergleicht den Originaltext mit dem Stand, aus dem die Kurzfassung entstand. Weicht er ab, zeigt sie den neuen Originaltext und den Hinweis „Kurzfassung veraltet“.
- **Champion geändert:** Wurde der Gegner oder Rengar im aktuellen Patch geändert, steht die Änderung aus den Patch Notes direkt in der Ansicht. Ob das Matchup dadurch leichter wird, behauptet die App nicht. Das siehst du an der Winrate.
- **Item geändert:** Bei jedem neuen Patch prüft die App, ob es die Items aus den Regeln noch gibt und ob sich ihr Text geändert hat. Entfernte Items schlägt sie nicht mehr vor, geänderte markiert sie mit „geändert in diesem Patch“.
- **Frischer Patch:** Gibt es noch zu wenige Spiele, erscheint zusätzlich die Winrate des vorigen Patches.

### Lücken im Sheet

- 55 Einträge. Aatrox, Ambessa, Jax und Jayce sind leer.
- Hecarim und Kindred haben Text, aber statt einer Zahl steht dort „Depends“.
- Manche Jungler fehlen ganz, zum Beispiel Maokai.
- In diesen Fällen zeigt die App Winrate, Patch-Änderungen und deine Notizen und sagt offen, dass es keine Tipps gibt. Erfundene Tipps gibt es nicht.
- Schreibweisen müssen zugeordnet werden: Im Sheet steht „Naafari“, und „Jarvan IV“ enthält einen Zeilenumbruch.
- Riot nennt denselben Patch zweimal unterschiedlich: Data Dragon und Lolalytics **16.24**, Patch Notes **26.24**.

## Technik

**Nur Windows, C# mit .NET 10, WPF und SQLite.** Architektur, Projektstruktur und Bibliotheken richten sich nach dem [Teamplan](https://github.com/herer12/LOL_Companion/blob/Planning/Planning/techstack.md). Dieses Konzept ergänzt nur Folgendes:

- **Aufteilung:** Der Sammler gehört in `Infrastructure`, die WPA-Berechnung in `Application` und `Domain`. Beides lässt sich ohne Windows testen, die WPF-Oberfläche nur auf einem Windows-PC.
- **Siegchance-Modell:** wird lokal auf dem PC mit ML.NET trainiert.
- **Erkennung:** Der Client bietet lokal eine Schnittstelle (LCU), über die Champions und Spielphase schon im Ladebildschirm abrufbar sein sollten. Der gegnerische Jungler ist der Gegner mit Smite. Die offizielle Live Client Data API ist die zweite Quelle, antwortet aber vermutlich erst, wenn das Spiel geladen ist.
- **Tempo:** Alle Quellen werden gleichzeitig abgefragt. Zuerst erscheint, was lokal gespeichert ist, der Rest kommt nach. Fällt eine Quelle aus, zeigt die App den letzten Stand mit Datum.
- **Speicherung:** SQLite-Datenbank im Benutzerordner auf dem PC. Von jedem Spiel bleiben nur die nötigen Werte, nicht die kompletten Rohdaten.
- **Riot-Key:** trägst du in den Einstellungen ein. Er liegt im Windows Credential Manager und kommt nie ins Repo.

## Risiken

| Risiko | Umgang |
|---|---|
| Riot unterstützt die LCU nicht offiziell, sie kann sich ändern. | Die Handauswahl funktioniert immer. |
| Laut Riot müssen alle Produkte im Developer Portal registriert werden, auch bei Nutzung der LCU. | Vor der ersten Nutzung mit dem Client registrieren. Das machst du mit deinem Riot-Konto. |
| Lolalytics hat keine öffentliche Schnittstelle, die App liest die Webseite. Ändert sich der Aufbau, fehlt die Winrate. Die Nutzungsbedingungen sind noch nicht geprüft. | Wenige Abrufe, Zwischenspeicher, Link zur Quelle. Bedingungen vor dem Bau prüfen. u.gg scheidet aus, die Seite blockiert automatische Abrufe. |
| Zu wenig Spiele für verlässliche WPA-Werte. | Anzahl immer anzeigen, „wenig Daten“ markieren, App im Hintergrund laufen lassen, bei Bedarf weitere Regionen. |
| Riot könnte das Sammeln mit einem persönlichen Key ablehnen. | Vorher anfragen. Bei Nein entfällt WPA, Menü 2 zeigt dann nur gepflegte Builds wie im Teamplan. |
| Ein persönlicher Key ist nur für dich und eine kleine private Gruppe erlaubt. | App nicht öffentlich anbieten. Für eine öffentliche Version bräuchte es einen Production-Key. |
| ScrubNoobs Texte gehören ihm. | Nur privat nutzen. Das Repo ist öffentlich: Seine Texte kommen erst hinein, wenn er zugestimmt hat. |

## Bauschritte

| # | Schritt | Fertig, wenn … |
|---|---|---|
| 1 | Grundgerüst und Rengar-Matchup mit Handauswahl, Kurzfassungen für alle ausgefüllten Einträge | du jeden Gegner auswählen kannst und die Ansicht stimmt. Geht ohne League. |
| 2 | Sammler im Hintergrund (erst nach Klärung von Punkt 1) | er einen Tag lang ohne Fehler Spiele speichert und das Limit einhält. |
| 3 | Aktuelle Daten: Sheet, Winrate, Patch Notes | Werte mit Datum und Quelle erscheinen und ein Ausfall die Ansicht nicht stört. |
| 4 | Items gegen das Gegnerteam, Gegner zuerst von Hand eingetragen | bei Karma, Ekko und Sett Serpent's Fang mit Begründung erscheint und bei einem Team ohne Shields nicht. |
| 5 | Notizen nach dem Match, zuerst von Hand | eine Notiz beim nächsten gleichen Matchup oben steht. |
| 6 | Counterpick mit Mastery und Filter (braucht Daten aus Punkt 1 oder 2) | das Beispiel mit Qiyana und Ekko richtig sortiert wird. |
| 7 | Champion-Infos mit Winrate und WPA (braucht den Sammler) | das Modell an zurückgehaltenen Spielen geprüft ist, die Werte plausibel sind und die besten Rengar-Items auch im Matchup stehen. |
| 8 | One-Tricks, zuerst Rengar | Builds von gefundenen One-Tricks mit Spielzahl erscheinen. |
| 9 | Automatische Erkennung im Ladebildschirm | die Ansicht in drei Spielen hintereinander von selbst erscheint. |
| 10 | Spieldaten automatisch ins Notizformular | Ergebnis, KDA und CS ohne Tippen stimmen. |

Der Sammler kommt früh, damit für Schritt 6 und 7 schon Daten da sind. Nach Schritt 5 ist der Rengar-Teil nutzbar, nur eben mit Auswahl von Hand.

## Festgelegt am 2026-12-25

- **Elo für die Winrate:** dein aktueller Rang. Emerald+ nur als Ergänzung bei wenig Daten.
- **Technik:** Nur Windows, C#/.NET 10/WPF/SQLite wie im Team. Mac-Kompatibilität ist nicht nötig.
- **Items:** Vorschläge gegen das ganze Gegnerteam, nur passend zum Champion, immer mit Begründung.
- **Umfang:** Drei Menüs, alles lokal, kein Server.
