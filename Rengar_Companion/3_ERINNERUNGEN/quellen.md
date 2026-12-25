# Datenquellen (geprüft 2026-12-25)

- **ScrubNoob-Sheet:** ID `1Ap-eyaX3nmLWQibwFEh2nHS367Mw5_WVfn_-jFOzrGk`, ohne Login als CSV abrufbar über `/export?format=csv`. Spalten: Champion, leer, Difficulty, Kommentar. Gefunden über den Twitch-Command `!matchup`.
  - 55 Einträge; leer: Aatrox, Ambessa, Jax, Jayce; „Depends“: Hecarim, Kindred.
  - „Naafari“ = Naafiri; „Jarvan IV“ enthält einen Zeilenumbruch.
- **ScrubNoobs Invade-Video:** https://youtu.be/_3StlrAo6QY (2026-12-23, noch nicht ausgewertet).
- **Lolalytics:** `https://lolalytics.com/lol/rengar/vs/<champion>/build/?lane=jungle&vslane=jungle`. Winrate, Spielzahl und Abstand zum Durchschnittsgegner stehen im HTML. Standard ist Emerald+; wie man einen einzelnen Rang abruft, ist noch zu prüfen. robots.txt erlaubt allgemeine Abrufe, sperrt aber KI-Crawler (ClaudeBot, anthropic-ai): Claude ruft die Seite beim Entwickeln nicht massenhaft ab.
- **u.gg und lolmatchups.gg:** Abruf blockiert (403).
- **Patch Notes:** `https://www.leagueoflegends.com/en-us/news/game-updates/league-of-legends-patch-26-24-notes/`. Champions stehen in Elementen mit der Klasse `change-title`.
- **Patch-Nummern:** Data Dragon und Lolalytics 16.24 = Patch Notes 26.24.
- **Riot:** Alle Produkte müssen im Developer Portal registriert werden. LCU ist nicht offiziell unterstützt, Riot will die genutzten Endpunkte wissen.
- **WPA-Formel** (https://coachless.gg/wpa): Winrate mit Item minus durchschnittliche Siegchance direkt vor dem Kauf. Methode ausführlich: https://sal.aalto.fi/publications/pdf-files/theses/mas/tjal24a_public.pdf
- **Persönlicher Riot-Key:** 100 Anfragen pro 2 Minuten und Region, also höchstens ca. 1.500 Spiele pro Stunde und Region (2 Anfragen pro Spiel). Erlaubt für kleine private Gruppen, nicht öffentlich.
- **Data Dragon, Shields/Heilung:** `championFull.json`, Tags `<shield>` und `<healing>` in den Fähigkeitstexten. 16.24: 53 Champions mit `<shield>`. Lücken: reine Passiv-Shields (Blitzcrank, Malphite) sind nicht markiert, Stärke fehlt. Deshalb Liste von Hand prüfen.
- **Item-IDs (16.24):** Serpent's Fang 6695, Edge of Night 3814, Mortal Reminder 3033, Chempunk Chainsword 6609, Executioner's Calling 3123, Serylda's Grudge 6694, Lord Dominik's 3036, Black Cleaver 3071, Maw 3156, Hexdrinker 3155, Mercury's Treads 3111, Plated Steelcaps 3047.
