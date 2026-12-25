# Konzept – Rengar Companion

Stand: 2026-12-25 · Status: Planung, noch kein Code

Persönliche erste Version des LOL Companion, nur für Rengar im Jungle. Sie setzt F3 (Matchup-Tipps) und F4 (Winrate & Schwierigkeit) aus dem [Teamplan](../../Planning/features.md) für einen einzigen Champion um und ergänzt Notizen nach dem Match.

## Ziel

Du lädst ins Spiel, schaust auf den zweiten Monitor und weißt nach etwa 20 Sekunden Lesen:

1. Wie schwer ist das Matchup?
2. Kann ich auf Level 3 invaden?
3. Was soll ich tun, was soll ich lassen?
4. Was habe ich mir beim letzten Mal gegen diesen Champion notiert?

Nach dem Match hältst du fest, was gut und was schlecht lief. Beim nächsten Spiel gegen denselben Champion steht das ganz oben.

**Nicht dabei:** In-Game-Overlay, Timer, Tipps während des Spiels, andere Champions als Rengar.

## Ablauf

| Phase | Was die App macht |
|---|---|
| App läuft im Hintergrund | Prüft, ob es einen neuen Patch gibt. |
| Ladebildschirm | Erkennt den gegnerischen Jungler, holt die aktuellen Daten und zeigt die Matchup-Ansicht auf dem zweiten Monitor. |
| Im Spiel | Die Ansicht bleibt unverändert stehen, falls du nachlesen willst. |
| Nach dem Spiel | Öffnet das Notizformular mit bereits eingetragenen Spieldaten. |

Spielst du nicht Rengar, passiert nichts. Erkennt die App den Jungler nicht oder falsch, wählst du ihn über ein Suchfeld selbst aus.

## Matchup-Ansicht

Beispiel mit echten Daten (Patch 16.24, abgerufen am 2026-12-25). Die Notiz oben ist erfunden. Die Winrate ist hier noch für Emerald+, in der App gilt dein aktueller Rang.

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
│ PATCH: Bel'Veth in 26.24 nicht geändert                    │
│ ▸ Originaltext von ScrubNoob     ▸ Lolalytics öffnen       │
└────────────────────────────────────────────────────────────┘
```

Regeln für die Anzeige:

- Höchstens drei Punkte pro Spalte. Der ganze Originaltext ist aufklappbar.
- Die Tipps sind auf Englisch, die Beschriftungen auf Deutsch.
- Schwierigkeit und Winrate stehen nebeneinander und werden **nicht** verrechnet. Das eine ist ScrubNoobs Einschätzung auf hohem Niveau, das andere der Durchschnitt vieler Spieler.
- Zur Winrate steht immer die Zahl der Spiele. Unter 200 Spielen (Startwert, anpassbar) erscheint „wenig Daten“ und zusätzlich der Wert für Emerald+.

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

## Datenquellen

| Quelle | Liefert | Aktualisierung |
|---|---|---|
| [ScrubNoob's Rengar Bible](https://docs.google.com/spreadsheets/d/1Ap-eyaX3nmLWQibwFEh2nHS367Mw5_WVfn_-jFOzrGk/edit?usp=sharing) | Schwierigkeit 1–10, Kommentare | Bei jedem Spiel |
| [Lolalytics](https://lolalytics.com/lol/rengar/vs/belveth/build/?lane=jungle&vslane=jungle) | Winrate, Abstand zum Durchschnitt und Anzahl Spiele pro Matchup, für deinen aktuellen Rang | Pro Matchup höchstens einmal am Tag |
| [Riot Patch Notes](https://www.leagueoflegends.com/en-us/news/tags/patch-notes/) | Änderungen an Rengar und am Gegner | Bei neuem Patch |
| Riot Data Dragon | Aktuelle Patch-Nummer, Champion-Namen und Bilder | Bei neuem Patch |
| League-Client auf deinem PC | Champions, Rollen, Spielphase, dein Rang, Endergebnis | Laufend |
| Deine Notizen | Gut / schlecht / nächstes Mal | Nach jedem Match |

### Wie die Tipps aktuell bleiben

Die Kurzfassungen (Do, Don't, Invade) werden einmal vorbereitet und mitgeliefert. Es läuft keine KI in der App, es entstehen keine Kosten. Dadurch können sie veralten. Die App geht damit so um:

- **Sheet geändert:** Sie vergleicht den Originaltext mit dem Stand, aus dem die Kurzfassung entstand. Weicht er ab, zeigt sie den neuen Originaltext und den Hinweis „Kurzfassung veraltet“.
- **Champion geändert:** Wurde der Gegner oder Rengar im aktuellen Patch geändert, steht die Änderung aus den Patch Notes direkt in der Ansicht. Ob das Matchup dadurch leichter wird, behauptet die App nicht. Das siehst du an der Winrate.
- **Frischer Patch:** Gibt es noch zu wenige Spiele, erscheint zusätzlich die Winrate des vorigen Patches.

### Lücken im Sheet

- 55 Einträge. Aatrox, Ambessa, Jax und Jayce sind leer.
- Hecarim und Kindred haben Text, aber statt einer Zahl steht dort „Depends“.
- Manche Jungler fehlen ganz, zum Beispiel Maokai.
- In diesen Fällen zeigt die App Winrate, Patch-Änderungen und deine Notizen und sagt offen, dass es keine Tipps gibt. Erfundene Tipps gibt es nicht.
- Schreibweisen müssen zugeordnet werden: Im Sheet steht „Naafari“, und „Jarvan IV“ enthält einen Zeilenumbruch.
- Riot nennt denselben Patch zweimal unterschiedlich: Data Dragon und Lolalytics **16.24**, Patch Notes **26.24**.

## Notizen nach dem Match

Automatisch eingetragen: Datum, Gegner, Sieg/Niederlage, KDA, CS, Spieldauer, Patch.

Du füllst aus (alles freiwillig, Ziel unter einer Minute):

- **Was lief gut?**
- **Was lief schlecht?**
- **Worauf achte ich nächstes Mal?** Dieser Satz steht beim nächsten Matchup ganz oben.
- **Level-3-Invade:** nicht versucht / geklappt / schiefgegangen
- **Gefühlte Schwierigkeit:** 1–10

Dazu eine Übersicht aller Notizen, filterbar nach Gegner, mit deiner eigenen Bilanz pro Matchup. Die Notizen liegen nur auf deinem PC und nicht im Repo.

## Technik

**Electron mit TypeScript.** Die App kann sich damit selbst auf dem zweiten Monitor öffnen und lokal mit dem League-Client sprechen. Das Team hat Electron im Teamplan ebenfalls als Option, der Code wäre also später nutzbar.

- **Erkennung:** Der Client bietet lokal eine Schnittstelle (LCU), über die Champions und Spielphase schon im Ladebildschirm abrufbar sein sollten. Der gegnerische Jungler ist der Gegner mit Smite. Die offizielle Live Client Data API ist die zweite Quelle, antwortet aber vermutlich erst, wenn das Spiel geladen ist.
- **Tempo:** Alle Quellen werden gleichzeitig abgefragt. Zuerst erscheint, was lokal gespeichert ist, der Rest kommt nach. Fällt eine Quelle aus, zeigt die App den letzten Stand mit Datum.
- **Speicherung:** Dateien im Benutzerordner auf dem PC. Kein Server, kein Konto, kein Riot-API-Key.

## Risiken

| Risiko | Umgang |
|---|---|
| Riot unterstützt die LCU nicht offiziell, sie kann sich ändern. | Die Handauswahl funktioniert immer. |
| Laut Riot müssen alle Produkte im Developer Portal registriert werden, auch bei Nutzung der LCU. | Vor der ersten Nutzung mit dem Client registrieren. Das machst du mit deinem Riot-Konto. |
| Lolalytics hat keine öffentliche Schnittstelle, die App liest die Webseite. Ändert sich der Aufbau, fehlt die Winrate. Die Nutzungsbedingungen sind noch nicht geprüft. | Wenige Abrufe, Zwischenspeicher, Link zur Quelle. Bedingungen vor dem Bau prüfen. u.gg scheidet aus, die Seite blockiert automatische Abrufe. |
| ScrubNoobs Texte gehören ihm. | Nur für dich nutzen. Vor einer Veröffentlichung im Teamprojekt ihn fragen. |

## Bauschritte

| # | Schritt | Fertig, wenn … |
|---|---|---|
| 1 | Matchup-Ansicht mit Handauswahl, Kurzfassungen für alle ausgefüllten Einträge | du jeden Champion auswählen kannst und die Ansicht stimmt. Geht ohne League. |
| 2 | Aktuelle Daten: Sheet, Winrate, Patch Notes | Werte mit Datum und Quelle erscheinen und ein Ausfall die Ansicht nicht stört. |
| 3 | Notizen nach dem Match, zuerst von Hand | eine Notiz beim nächsten gleichen Matchup oben steht. |
| 4 | Automatische Erkennung auf dem Windows-PC | die Ansicht in drei Spielen hintereinander im Ladebildschirm von selbst erscheint. |
| 5 | Spieldaten automatisch ins Notizformular | Ergebnis, KDA und CS ohne Tippen stimmen. |

Nach Schritt 3 ist die App schon nutzbar, nur eben mit Auswahl von Hand. Schritt 4 kommt spät, weil er nur auf deinem PC im echten Spiel getestet werden kann.

## Festgelegt am 2026-12-25

- **Elo für die Winrate:** dein aktueller Rang. Emerald+ nur als Ergänzung bei wenig Daten.
- **Technik:** Electron, als Annahme. Du hast der Empfehlung nicht widersprochen, bis zum ersten Bauschritt lässt sie sich ohne Aufwand ändern.
