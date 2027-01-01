<p align="center"><img src="docs/img/logo.webp" width="180" alt="PuderBot-Maskottchen: Bär mit Kopfhörern"></p>

# PuderBot

Kostenloser Twitch-Chat-Bot für Windows. Er läuft auf deinem eigenen PC: Einstellungen, Befehle und Statistiken bleiben bei dir, ein PuderBot-Konto gibt es nicht.

**[⬇ Version 1.4.0 herunterladen](https://github.com/derpuderbot/PuderBot/releases/latest)**  ·  **[Projektseite mit Demo](https://derpuderbot.github.io/PuderBot/)**  ·  **[Discord](https://discord.gg/7yaEkRby6D)**

Hier gibt es das fertige Programm und die Projektseite. Der Quellcode ist nicht öffentlich.

![Übersicht mit Zahlen, Aktivität und Live-Chat (Beispieldaten)](docs/img/uebersicht.webp)

## Funktionen

- **Befehle** mit Zählern, Cooldown, Rechten, Zufallstexten und Variablen
- **Events:** begrüßt Follower, Abos, verschenkte Abos und Raids, auf Wunsch mit Shoutout
- **Alertbox für OBS** mit eigenen Bildern, GIFs, Videos und Sounds
- **Bits und Kanalpunkte**, mit eigener Grafik und eigenem Ton für einzelne Belohnungen
- **Moderation:** Löschen, Timeout und Bann per Klick, AutoMod, Chat-Befehle wie `/slow` oder `/vip`
- **Chat** mit Emotes von Twitch, BetterTTV, 7TV und FrankerFaceZ
- **Clips** per `!clip`, auf Wunsch auch nach Discord
- **Spotify:** Titel anzeigen und steuern, Songwünsche per Kanalpunkte
- **Statistik:** Rangliste der Chatter, Verläufe und vergangene Streams
- **Web-Dashboard** mit Rollen und Einzelrechten (ab Werk aus)
- **Design:** Farben, Schrift, Vorlagen und Aufbau

## Neu in 1.4.0

- **Songwünsche per Kanalpunkte:** Zuschauer schreiben Titel und Interpret oder einen Spotify-Link, der Song landet in deiner Spotify-Warteschlange (Spotify Premium nötig)
- Regeln dafür: Explicit sperren, maximale Länge, gesperrte Wörter und Künstler, keine Wiederholungen, auf Wunsch erst nach Freigabe

Alle Versionen stehen im [Changelog](https://derpuderbot.github.io/PuderBot/#changelog), geplante Funktionen in der [Roadmap](https://derpuderbot.github.io/PuderBot/#roadmap). Ältere Versionen gibt es unter [Releases](https://github.com/derpuderbot/PuderBot/releases).

## Installation

Kurzfassung. Ausführlich mit Ordnerstruktur und Problemlösungen: **[Schritt-für-Schritt-Anleitung](INSTALLATION.md)**

1. [`PuderBotGUI.exe`](https://github.com/derpuderbot/PuderBot/releases/latest) laden und in einen eigenen Ordner legen, nicht nach `C:\Programme` (Windows 10 oder 11, 64 Bit).
2. Starten. Die Datei ist nicht signiert, Windows warnt eventuell: „Weitere Informationen“ → „Trotzdem ausführen“.
3. Auf [dev.twitch.tv](https://dev.twitch.tv/console/apps) eine Anwendung registrieren: Weiterleitungs-URL `http://localhost`, Kategorie „Chat Bot“, Client-Typ **Public**. Die Client-ID kopieren.
4. Im Programm unter **Einstellungen** Kanal und Client-ID eintragen, dann **Speichern und Bot neu starten**.
5. Den Anmeldelink unter **Protokoll** öffnen und bestätigen.

**Kanalpunkte und Abo-Zahl** gibt Twitch nur dem Streamer. Dafür meldet er sich unter **Einstellungen → Streamer anmelden** an. Kanalpunkte brauchen Affiliate- oder Partner-Status.

## Spotify und Songwünsche

`!song`, `!skip` und Co. brauchen nur die Spotify-App für Windows auf demselben PC. Für Songwünsche legst du einmal eine eigene App bei Spotify an: **[Spotify-Anleitung](SPOTIFY.md)**

## Alertbox in OBS einrichten

1. Unter **Alerts** „Alertbox einschalten“ anhaken.
2. Die Adresse kopieren und in OBS als **Browserquelle** einfügen, zum Beispiel mit 800 × 600.
3. Bild, Ton und Text je Ereignis einstellen, speichern und mit **Test abspielen** prüfen.

Die Adresse ist geheim, zeig sie nicht im Stream.

## Updates

Das Programm sucht beim Start nach neuen Versionen und installiert sie nach deiner Bestätigung. Einstellungen und Daten bleiben erhalten.

**Umstieg von 1.0.0, 1.1.0 oder 1.1.1:** Diese Versionen aktualisieren sich nicht selbst. Ersetze die alte `PuderBotGUI.exe` einmal von Hand durch die neue und klicke danach über dem Chat auf **Neu anmelden**.

## Daten

Alles bleibt auf deinem PC, im selben Ordner wie das Programm. Gib `config.json`, die Token-Dateien, `chat_account.json`, `spotify.json`, `puderbot.db` und die Dateien mit `web_` am Anfang nicht weiter. Auch `puderbot.log` und `aktivitaet.jsonl` enthalten Nutzernamen.

Der Bot verbindet sich mit Twitch, den Emote-Diensten und GitHub (Update-Suche), mit Spotify nur für Songwünsche, mit Discord nur, wenn du einen Webhook einträgst.

## Fragen, Fehler und Wünsche

PuderBot wird noch getestet und weiterentwickelt. Rückmeldungen sind auf dem [Discord-Server](https://discord.gg/7yaEkRby6D) willkommen.

---

Kein offizielles Produkt von Twitch, Spotify, BetterTTV, 7TV oder FrankerFaceZ.
