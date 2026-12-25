# Entscheidungen

Alle vom 2026-12-25.

- Der Companion ist für den Nutzer selbst und höchstens 3 Freunde. Die Matchup-Ansicht (Invade, Do/Don't, Notizen) gibt es erst einmal nur für Rengar (Jungle). Die neuen Menüs unten gelten für alle Champions.
- Kein In-Game-Overlay. Anzeige auf dem zweiten Monitor, vor allem im Ladebildschirm.
- Inhalt: Schwierigkeit, Do/Don't, Level-3-Invade, aktuelle Winrate, Patch-Änderungen. Leicht verständlich.
- Nach dem Match: aufschreiben, was gut und schlecht war und worauf zu achten ist.
- Daten müssen aktuell sein (z. B. wenn ein Champion generft wird).
- League läuft auf einem Windows-PC, nicht auf dem Mac, auf dem entwickelt wird.
- Zuerst nur planen, noch kein Code.
- Ablage: eigener Branch (`docs/rengar-companion`) und eigener Ordner im Team-Repo. `Planning/features.md` bleibt unverändert.
- Winrate: für den aktuellen Rang des Nutzers, nicht Emerald+. Dem Nutzer ist bewusst, dass die Daten verfälscht sein können, weil Rengar schwer ist; er will es trotzdem so.
- Vorschlag von Claude dazu: Abstand zu Rengars Durchschnitt im selben Rang zuerst zeigen, Emerald+ nur als Ergänzung bei wenig Daten.
- **Technik: nur Windows, C#/.NET mit WPF und SQLite**, weil das Team es so festgelegt hat. Mac-Kompatibilität ist nicht nötig. Electron ist verworfen. Version: .NET 10, steht so auch im neuen Teamplan (`Planning/techstack.md` auf dem Branch `Planning`).
- Tipps: vorbereitete Kurzfassungen ohne KI in der App. Englisch ist in Ordnung.
- Items in der Matchup-Ansicht: was gerade gutes Value hat und was gegen das ganze Gegnerteam passt. Beispiel des Nutzers: 3 Gegner mit Shields (Karma, Ekko, Sett) → Serpent's Fang. Nur Items, die zum eigenen Champion passen, und der Grund wird dazugesagt.

## Erweiterung (2026-12-25, später am Tag)

Eine App mit mehreren Menüs, die neben League läuft:

- **Champion-Menü (alle Champions):** Builds mit WPA (Win Probability Added) und Winrate, was One-Tricks spielen, Matchups.
- **Counterpick-Menü:** Gegner von Hand eintragen, gute Picks dagegen sehen. Filterbar nach den Champions, die der Nutzer spielen kann, gewichtet nach Mastery. Beispiel: Qiyana wäre besser, aber Ekko wird empfohlen, weil er der dritthöchste Mastery-Champion ist.
- **Kein eigener Server, keine Website.** Alles läuft lokal auf dem Windows-PC, sobald die App gestartet ist.
- WPA wird selbst aus Riot-API-Daten berechnet (persönlicher Key). Keine Daten von Coachless übernehmen.
- Der Nutzer findet das Konzept gut und will, dass das Team Zugriff hat. Es wird auf `docs/rengar-companion` gepusht.
