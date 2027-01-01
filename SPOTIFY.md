# PuderBot und Spotify

Stand: Version 1.4.0

PuderBot kann zwei Dinge mit Spotify. Sie sind unabhängig voneinander und werden getrennt eingerichtet.

| | Teil 1: Anzeigen und steuern | Teil 2: Songwünsche |
|---|---|---|
| **Was** | laufenden Song posten, weiter, zurück, Pause | Zuschauer wünschen sich Songs per Kanalpunkte |
| **Version** | alle | ab 1.4.0 |
| **Spotify Premium** | nicht nötig | nötig |
| **Anmeldung bei Spotify** | nicht nötig | nötig, mit eigener Client-ID |
| **Twitch Affiliate oder Partner** | nicht nötig | nötig |
| **Einrichtung** | Spotify öffnen, fertig | 5 Schritte |

Der Bot überträgt keine Musik in den Stream. Er zeigt und steuert nur, was auf deinem Gerät läuft. Ob du ein Lied im Stream spielen darfst, musst du selbst klären.

---

# Teil 1: Song anzeigen und steuern

## So funktioniert es

Der Bot liest den Titel des Spotify-Fensters auf deinem PC und schickt Tastenbefehle wie „Weiter“ nur an dieses Fenster. Deshalb braucht er kein Spotify-Passwort.

## Einrichten

1. Installiere die **Spotify-App für Windows** auf dem PC, auf dem auch der Bot läuft.
2. Öffne Spotify und starte einen Song.
3. Schreibe `!song` in deinen Twitch-Chat.

Der Bot antwortet zum Beispiel: `🎵 Gerade läuft: Interpret - Titel`

## Befehle

| Befehl | Wirkung | Wer darf (ab Werk) |
|---|---|---|
| `!song` | zeigt den laufenden Song | alle |
| `!skip` | nächster Song | Mods |
| `!prev` | vorheriger Song | Mods |
| `!pause` | pausiert | Mods |
| `!play` | spielt weiter | Mods |

Unter **Befehle** kannst du Name, Antworttext, Cooldown und „Wer darf“ ändern.

- **Variablen bei `!song`:** `{song}`, `{artist}`, `{title}`, `{user}`
- **Stille Steuerung:** Löschst du bei `!skip`, `!prev`, `!pause` oder `!play` den Antworttext, führt der Bot den Befehl ohne Chatnachricht aus.
- **Mods im Web-Dashboard:** Mit dem Recht „Spotify steuern“ können sie die Musik auch dort bedienen.

## Was nicht geht

- Spotify im Browser, auf dem Handy oder auf einem anderen PC
- einen bestimmten Song starten (dafür ist Teil 2 da)

---

# Teil 2: Songwünsche per Kanalpunkte

Ab Version 1.4.0.

## So funktioniert es

Ein Zuschauer löst die Belohnung ein und schreibt Titel und Interpret oder einen Spotify-Link dazu. Der Bot sucht den Song, prüft deine Regeln und stellt ihn in deine Spotify-Warteschlange.

## Das brauchst du

- **Spotify Premium**
- ein Gerät, auf dem Spotify **gerade spielt**
- einen Twitch-Kanal mit **Affiliate- oder Partner-Status**
- die Anmeldung des Streamers im Programm unter **Einstellungen → Streamer anmelden**

## Schritt 1: App bei Spotify anlegen

1. Öffne <https://developer.spotify.com/dashboard> und melde dich mit **deinem Premium-Konto** an.
2. Klicke auf **Create app** und trage ein:

   | Feld | Eintrag |
   |---|---|
   | App name | frei wählbar, zum Beispiel `Mein Songbot` |
   | App description | frei wählbar |
   | Redirect URI | `http://127.0.0.1:8888/callback` |
   | Which API/SDKs are you planning to use? | **Web API** |

   Übernimm die Redirect URI genau so. `localhost` statt `127.0.0.1` lehnt Spotify ab.
3. Speichere, öffne die Einstellungen der App und kopiere die **Client ID**.

Das **Client Secret** brauchst du nicht. Gib es niemandem.

Soll Musik über ein **anderes** Spotify-Konto laufen als das, mit dem du die App angelegt hast, trage dieses Konto in der App unter **User Management** ein.

## Schritt 2: Bot mit Spotify verbinden

1. Öffne im Programm **Songwünsche** und füge die **Spotify Client-ID** ein.
2. Klicke auf **Mit Spotify verbinden**.
3. Bestätige die Anfrage im Browser. Dafür hast du 5 Minuten Zeit.

Im Programm steht danach **„Mit Spotify verbunden.“**

## Schritt 3: Belohnung auf Twitch anlegen

1. Öffne auf Twitch dein **Creator-Dashboard** und dort die Belohnungen für Kanalpunkte.
2. Lege eine eigene Belohnung an, zum Beispiel `Songwunsch`, und stelle den Preis ein.
3. Schalte ein, dass Zuschauer **Text eingeben müssen**.
4. Trage im Programm bei **Name der Belohnung** genau denselben Namen ein.

Lehnt der Bot einen Wunsch ab, gibt er die Punkte nicht von selbst zurück. Das machst du in der Warteschlange der Belohnungen auf Twitch. Eine automatische Rückgabe ist geplant.

## Schritt 4: Regeln einstellen

| Einstellung | Bedeutung | Ab Werk |
|---|---|---|
| Maximale Länge (Min.) | längere Songs werden abgelehnt, 0 = keine Grenze | 7 |
| Wiederholung sperren (Min.) | derselbe Song geht erst danach wieder, 0 = aus | 30 |
| Gesperrte Wörter/Künstler | mit Komma trennen | leer |
| Explicit sperren | lehnt Songs mit Explicit-Kennzeichnung ab | an |
| Erst nach Freigabe einreihen | du bestätigst jeden Wunsch | aus |

Hake zum Schluss **Songwünsche einschalten** an und klicke auf **Speichern**.

## Schritt 5: Testen

1. Starte in Spotify einen Song.
2. Trage im Programm bei **Test-Wunsch** einen Titel mit Interpret ein und klicke auf **Einreihen**.
3. Sieh in Spotify in der **Warteschlange** nach. Der Song sollte dort stehen.
4. Löse danach die Belohnung einmal auf Twitch ein.

## Wünsche annehmen oder ablehnen

Mit „Erst nach Freigabe einreihen“ erscheinen Wünsche in der Liste als „wartet auf Freigabe“. Klicke einen an und wähle **Freigeben** oder **Ablehnen**.

**Achtung:** Beendest du das Programm, gehen wartende Wünsche im Bot verloren. Auf Twitch bleiben die Einlösungen offen, dort kannst du sie selbst abschließen oder erstatten.

---

# Daten und Sicherheit

- **Teil 1** braucht keine Zugangsdaten und verbindet sich nicht mit Spotify.
- **Teil 2** speichert die Anmeldung in `spotify.json` im Ordner des Programms. Windows verschlüsselt sie für dein Benutzerkonto. Gib die Datei trotzdem nicht weiter.
- Der Bot darf bei Spotify nur den Wiedergabestatus lesen und die Wiedergabe steuern. Dein Passwort sieht er nicht.
- **Verbindung lösen:** Klicke unter **Songwünsche** auf **Trennen**. Entferne die App zusätzlich in deinem Spotify-Konto unter **Apps verwalten**.
- Nach einem Umzug auf einen anderen PC musst du dich neu mit Spotify verbinden.

# Wenn etwas nicht klappt

| Meldung oder Problem | Lösung |
|---|---|
| „Gerade läuft nichts auf Spotify.“ | Spotify-App für Windows nutzen und einen Song starten |
| „Spotify ist nicht geöffnet.“ | Spotify-App auf demselben PC öffnen |
| `!skip` funktioniert nur für Mods | So gewollt, änderbar unter **Befehle → Wer darf** |
| „Die Client-ID hat 32 Zeichen“ | Client ID neu kopieren, nicht das Client Secret |
| Spotify meldet „INVALID_CLIENT“ oder eine ungültige Redirect URI | In der Spotify-App genau `http://127.0.0.1:8888/callback` eintragen und speichern |
| „Port 8888 ist belegt“ | Das andere Programm schließen und neu verbinden |
| „Anmeldung abgebrochen (keine Bestätigung)“ | Noch einmal verbinden und innerhalb von 5 Minuten bestätigen |
| „Spotify ist nicht verbunden.“ | Unter **Songwünsche** neu verbinden |
| „Spotify spielt gerade auf keinem Gerät.“ | Erst einen Song starten, dann wünschen |
| „Spotify erlaubt das nicht (Premium nötig).“ | Mit einem Premium-Konto verbinden. Bei einem fremden Konto **User Management** prüfen |
| „Dazu habe ich nichts gefunden.“ | Titel und Interpret genauer schreiben oder einen Spotify-Link nehmen |
| Belohnung wird eingelöst, aber nichts passiert | „Songwünsche einschalten“ angehakt? Name genau gleich? Streamer angemeldet? |
| Punkte kommen nicht zurück | In der Belohnungs-Warteschlange auf Twitch selbst erstatten |
| Die Anmeldung bei Spotify bricht ab, obwohl alles stimmt | Auf manchen PCs fehlen Windows Stammzertifikate. Das ist ein bekannter Fehler, eine Korrektur ist geplant. Melde dich auf dem Discord-Server, wenn du betroffen bist. |

Kein offizielles Produkt von Spotify oder Twitch.
