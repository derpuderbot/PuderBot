# PuderBot installieren: Schritt für Schritt

Stand: Version 1.4.0

Die Schritte 1 bis 6 reichen, damit der Bot läuft. Alles ab Schritt 7 kannst du auch später machen.

## Das brauchst du

- Windows 10 oder 11 (64 Bit) und Internet
- ein Twitch-Konto mit eingeschalteter Zwei-Faktor-Anmeldung (Twitch verlangt sie, um in Schritt 3 eine Anwendung zu registrieren)
- auf Wunsch ein zweites Twitch-Konto für den Bot. Dann schreibt er unter eigenem Namen. Ohne zweites Konto schreibt er unter deinem.

Python oder andere Zusatzprogramme brauchst du nicht.

## Vorgeschlagene Ordnerstruktur

```text
C:\Users\<dein Name>\PuderBot\
│
├── Programm\              hier läuft der Bot
│   └── PuderBotGUI.exe
│
├── Material\              deine Originale für die Alerts
│   ├── Bilder\            GIF, PNG, JPG, WebP, WebM, MP4
│   └── Sounds\            MP3, OGG, WAV
│
└── Sicherungen\           Kopien von „Programm“
    └── 2027-01-15\
```

**Warum so?**

- **`Programm`**: Der Bot speichert alle Daten direkt neben der EXE. In einem eigenen Ordner bleibt alles beisammen.
- **`Material`**: Der Bot kopiert gewählte Dateien selbst nach `Programm\alerts_media`. Deine Originale bleiben hier unberührt.
- **`Sicherungen`**: Geht etwas schief, kopierst du einen alten Stand zurück.

**Nicht geeignet sind:**

- `C:\Programme`: Dort darf der Bot nichts speichern.
- Ordner, die OneDrive, Dropbox oder Ähnliches abgleicht. Oft gehören auch „Dokumente“ und „Desktop“ dazu. Der Abgleich kann die Datenbank stören, und deine Zugangsdaten landen in der Cloud.
- der Ordner „Downloads“, weil man dort leicht etwas versehentlich löscht

## Schritt 1: Ordner anlegen

1. Drücke **Windows-Taste + R**, gib `%USERPROFILE%` ein und drücke Enter.
2. Lege dort den Ordner `PuderBot` an.
3. Lege darin die Ordner `Programm`, `Material` und `Sicherungen` an.
4. Lege in `Material` die Ordner `Bilder` und `Sounds` an.

## Schritt 2: Herunterladen und starten

1. Lade `PuderBotGUI.exe` von <https://github.com/derpuderbot/PuderBot/releases/latest>. Nutze nur diese Adresse.
2. Verschiebe die Datei nach `PuderBot\Programm`.
3. Starte sie dort mit einem Doppelklick.
4. Windows warnt eventuell, weil die Datei nicht signiert ist. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

Links unten steht jetzt **„Bot beendet - siehe Protokoll und Einstellungen“**. Das ist beim ersten Start normal, denn Kanal und Client-ID fehlen noch.

**Verknüpfung für den Desktop:** Rechtsklick auf die EXE, unter Windows 11 zuerst **Weitere Optionen anzeigen**, dann **Senden an → Desktop (Verknüpfung erstellen)**. Die EXE selbst bleibt im Ordner `Programm`.

## Schritt 3: Anwendung bei Twitch registrieren

Damit bekommst du eine Client-ID. Mit ihr meldet sich der Bot bei Twitch an.

1. Öffne <https://dev.twitch.tv/console/apps> und melde dich an.
2. Klicke auf **Anwendung registrieren** und trage ein:

   | Feld | Eintrag |
   |---|---|
   | Name | frei wählbar, muss auf Twitch einmalig sein, zum Beispiel `Bot von DeinKanal` |
   | OAuth-Weiterleitungs-URL | `http://localhost` |
   | Kategorie | Chat Bot |
   | Client-Typ | **Public** (Öffentlich) |

3. Speichere, öffne die Anwendung über **Verwalten** und kopiere die **Client-ID**.

Ein Client-Secret brauchst du nicht.

## Schritt 4: Bot zum Moderator machen

Nur nötig, wenn der Bot ein eigenes Konto hat. Schreibe als Streamer in deinen Twitch-Chat:

```text
/mod NameDesBotKontos
```

Ohne Mod-Rechte kann der Bot keine neuen Follower begrüßen und nicht moderieren.

## Schritt 5: Kanal eintragen und anmelden

1. Öffne im Programm **Einstellungen**.
2. Trage bei **Kanal** den Namen des Streamer-Kanals ein und bei **Client-ID** die kopierte ID. **Access-Token** und **Refresh-Token** bleiben leer.
3. Klicke auf **Speichern und Bot neu starten**.
4. Öffne **Protokoll**. Dort steht ein Anmeldelink.
5. Öffne den Link in einem Browser, in dem das Konto angemeldet ist, **unter dem der Bot schreiben soll**. Hat der Bot ein eigenes Konto, nimm am besten ein privates Browserfenster.
6. Bestätige die Anfrage. Fragt Twitch nach einem Code, findest du ihn ebenfalls im Protokoll.

Links unten steht danach grün **„Verbunden als … in #deinkanal“**.

## Schritt 6: Testen

1. Öffne **Befehle → + Neuer Befehl**.
2. Nenne den Befehl `!hallo`, trage als Antwort `Hallo {user}!` ein und speichere.
3. Schreibe `!hallo` in deinen Twitch-Chat.

Antwortet der Bot, ist die Grundeinrichtung fertig.

## Schritt 7: Weitere Funktionen einrichten (freiwillig)

### Im Programm chatten und moderieren

Klicke auf der **Übersicht** über dem Chat auf **Mit Twitch anmelden** und bestätige mit deinem eigenen Konto.

### Abo-Zahl und Kanalpunkte

Diese Daten gibt Twitch nur dem Streamer. Klicke auf **Einstellungen → Streamer anmelden** und bestätige mit dem Streamer-Konto. Kanalpunkte gibt es nur mit Affiliate- oder Partner-Status.

### Alerts in OBS

1. Lege Bilder und Töne in `Material\Bilder` und `Material\Sounds`. Jede Datei darf bis zu 40 MB groß sein.
2. Hake unter **Alerts** „Alertbox einschalten“ an und klicke auf **Kopieren**.
3. Füge in OBS eine **Browserquelle** hinzu, setze die Adresse ein und nimm zum Beispiel 800 × 600.
4. Wähle im Programm je Ereignis Bild, Sound und Text und klicke auf **Speichern**.
5. Prüfe alles mit **Test abspielen**.

Die Adresse ist geheim. Zeig sie nicht im Stream.

### Clips nach Discord

1. Lege in Discord unter **Kanal bearbeiten → Integrationen → Webhooks** einen Webhook an und kopiere die Adresse.
2. Trage sie unter **Einstellungen → Discord-Webhook** ein.
3. Ist „Alle neuen Clips nach Discord posten“ angehakt, schickt der Bot jeden neuen Clip des Kanals. Ohne Haken schickt er nur die mit `!clip` erstellten.
4. Klicke auf **Speichern und Bot neu starten**.

Auch diese Adresse ist geheim.

### Spotify

Installiere die Spotify-App für Windows auf demselben PC und starte einen Song. Für `!song`, `!skip` und Co. ist mehr nicht nötig. Spotify im Browser oder am Handy erkennt der Bot dabei nicht.

**Songwünsche per Kanalpunkte** brauchen Spotify Premium und eine eigene App bei Spotify. Wie das geht, steht in der [Spotify-Anleitung](SPOTIFY.md).

### Web-Dashboard für Mods

1. Hake unter **Fernzugriff** „Web-Dashboard einschalten“ an und klicke auf **Übernehmen**.
2. Lege mit **+ Neuer Benutzer** für jede Person einen Zugang an. Das Passwort braucht mindestens 10 Zeichen.
3. Vergib nur die Rechte, die die Person wirklich braucht.

Mit „Für Geräte im Heimnetz erreichbar“ geht das auch am Handy im eigenen WLAN. Der Browser warnt dabei vor dem Zertifikat, weil der Bot es selbst erstellt. Fragt die Windows-Firewall nach, erlaube den Zugriff nur für private Netzwerke.

Für Zugriff von unterwegs brauchst du einen Tunnel-Dienst wie Tailscale. Richte dafür **keine** Portweiterleitung im Router ein.

### Automatisch mit Windows starten

1. Drücke **Windows-Taste + R**, gib `shell:startup` ein und drücke Enter.
2. Lege in diesen Ordner eine **Verknüpfung** zur EXE, nicht die EXE selbst.

## So sieht der Ordner „Programm“ später aus

Der Bot legt diese Dateien selbst an, manche erst, wenn du die Funktion nutzt.

| Datei oder Ordner | Inhalt | Weitergeben? |
|---|---|---|
| `PuderBotGUI.exe` | das Programm | besser den Download-Link schicken |
| `config.json` | Einstellungen, Befehle, geheime Adressen | **nein** |
| `tokens.json`, `tokens.json.bak` | Anmeldung des Bots | **nein** |
| `streamer_tokens.json` | Anmeldung des Streamers | **nein** |
| `chat_account.json` | Anmeldung für den Chat im Programm | **nein** |
| `spotify.json` | Anmeldung bei Spotify für Songwünsche | **nein** |
| `web_cert.pem`, `web_key.pem` | Zertifikat und Schlüssel des Web-Dashboards | **nein** |
| `puderbot.db` (auch mit `-wal`, `-shm`) | Statistik und Web-Zugänge | **nein** |
| `puderbot.log` | Protokoll, enthält Nutzernamen | **nein** |
| `aktivitaet.jsonl` | Aktivitätsverlauf, enthält Nutzernamen | **nein** |
| `counters.json` | Zählerstände der Befehle | unkritisch |
| `theme.json`, `themes\` | Design und eigene Vorlagen | unkritisch |
| `alerts_media\` | Bilder und Sounds der Alerts | unkritisch, Urheberrecht beachten |
| `emote_cache\` | zwischengespeicherte Emotes | unkritisch |

Verschiebe oder lösche hier nichts, während der Bot läuft.

## Sichern, aktualisieren, umziehen

**Sichern:** Schließe das Programm. Kopiere den Ordner `Programm` nach `Sicherungen` und benenne die Kopie nach dem Datum. Darin stecken auch deine Zugangsdaten, gib sie also nicht weiter.

**Aktualisieren:** Das Programm sucht beim Start nach neuen Versionen. Gibt es eine, erscheint links oben ein Knopf. Der Bot installiert sie erst, wenn du zustimmst. Deine Daten bleiben erhalten.

**Von 1.0.0, 1.1.0 oder 1.1.1 umsteigen:** Diese Versionen aktualisieren sich nicht selbst. Schließe das Programm und ersetze die alte EXE einmal von Hand durch die neue. Klicke danach über dem Chat auf **Neu anmelden**.

**Ältere Version nutzen:** Alle Versionen stehen unter <https://github.com/derpuderbot/PuderBot/releases>. Nimm dafür einen eigenen, leeren Ordner, denn ältere Versionen kennen neuere Einstellungen nicht.

**Auf einen anderen PC umziehen:** Schließe das Programm und kopiere den ganzen Ordner `PuderBot`. Auf dem neuen PC musst du dich bei Twitch und Spotify neu anmelden, weil die Anmeldungen an dein Windows-Konto gebunden sind.

**Entfernen:** Schließe das Programm und lösche den Ordner `PuderBot` sowie die Verknüpfungen. Entferne danach auf Twitch unter **Einstellungen → Verbindungen** den Zugriff und lösche die Anwendung in der Entwicklerkonsole.

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| „Bot beendet“ | Meldung unter **Protokoll** lesen, Kanal und Client-ID prüfen |
| Kein Anmeldelink im Protokoll | Client-ID prüfen. Steht der Client-Typ bei Twitch auf **Public**? |
| Anmeldelink abgelaufen | Kurz warten, im Protokoll erscheint ein neuer |
| Mit dem falschen Konto angemeldet | **Einstellungen**: „Neu bei Twitch anmelden“ anhaken und speichern |
| Bot antwortet nicht | Beim Befehl den Haken „Aktiv“, „Wer darf“ und den Cooldown prüfen |
| Bot antwortet doppelt | Er läuft zweimal. Ein Fenster schließen |
| Neue Follower werden nicht begrüßt | Bot zum Moderator machen (Schritt 4), dann neu starten |
| Bei Abos steht nur „–“ | **Einstellungen → Streamer anmelden** |
| `!clip` geht nicht | Clips gehen nur, während der Stream live ist |

Hilfe gibt es auf dem Discord-Server: <https://discord.gg/7yaEkRby6D>. Poste dort keine der Dateien, die oben mit „nein“ markiert sind.

## Checkliste

- [ ] Ordner angelegt, EXE liegt in `Programm`
- [ ] Anwendung bei Twitch registriert, Client-Typ **Public**
- [ ] Bot ist Moderator (nur bei eigenem Bot-Konto)
- [ ] Kanal und Client-ID eingetragen, Anmeldelink bestätigt
- [ ] Links unten steht „Verbunden“
- [ ] `!hallo` getestet
- [ ] erste Sicherung gemacht
