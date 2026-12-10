<p align="center">
  <img src="docs/logo.png" width="112" alt="Echo Logo">
</p>

<h1 align="center">Echo Suite</h1>

<p align="center">
  <b>Eigenständige Windows-Programme für Streamer, Creator und Teams</b><br>
  Jedes Programm einzeln installierbar · eigene Desktop-Verknüpfung · automatische Updates
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download (neueste Version)</b></a>
</p>

---

## Programme

| Programm | Wofür | Download |
|---|---|---|
| **Echo Stream Kit** | OBS-Overlays gestalten: Uhr, Session-Timer, Social-Leiste, Follower-Alerts | `EchoStreamKit-Setup-x.y.z.exe` |
| **Echo Thumbnails** | Thumbnails für YouTube (16:9) und Shorts/TikTok (9:16) | `EchoThumbnails-Setup-x.y.z.exe` |
| **Echo Squad** | Team- und Turnierplaner mit Discord-Ankündigungen | `EchoSquad-Setup-x.y.z.exe` |

Alle Setups liegen unter [Releases](../../releases/latest). Du kannst dir auch nur das Programm holen, das du brauchst.

> Weitere Programme sind in Arbeit: Echo Boost, Echo Vault, Echo Server Manager, Echo Script Studio, Echo Clips und Echo Aim Trainer.

---

## Echo Stream Kit

<p align="center">
  <img src="docs/screenshot-streamkit.png" alt="Echo Stream Kit – Overlay-Studio" width="900">
</p>

- **Overlay-Studio** mit 16:9-Vorschau: Widgets per Drag & Drop platzieren, Größe, Hintergrund (Glas, Fläche, keiner), Akzent- und Textfarbe einstellen.
- **Widgets:** Uhr, Session-Timer („Live seit“), Social-Leiste mit wechselnden Kanälen, Follower-Alert, freier Text.
- **Live in OBS:** In OBS eine *Browser-Quelle* mit `http://localhost:7842/overlay` (1920 × 1080) anlegen. Jede Änderung im Studio erscheint sofort im Stream.
- **Twitch-Follower-Alerts** über die offizielle Twitch-Schnittstelle. Die Anmeldung läuft per Code im Browser, dein Passwort sieht Echo nie.
- Der Overlay-Server läuft nur auf deinem PC und braucht keine Administratorrechte.

## Echo Thumbnails

<p align="center">
  <img src="docs/screenshot-thumbnails.png" alt="Echo Thumbnails – Thumbnail-Studio" width="900">
</p>

- **Formate:** YouTube 1280 × 720 und Shorts / TikTok / Reels 1080 × 1920. Beim Formatwechsel wird das Layout automatisch umgerechnet.
- **Vorlagen:** Highlight, Tutorial, Versus, Update, Shorts Hook.
- **Text-Effekte:** Kontur, 3D-Tiefe, Glow, Schatten, Drehung. Dazu eigene Bilder (z. B. Facecam oder Screenshot), Formen, Pfeile und Badges.
- **Export:** PNG oder JPG, auf Wunsch beide Formate auf einmal. Rückgängig/Wiederholen, Projekte als `.echothumb` speichern.

<p align="center">
  <img src="docs/beispiel-thumbnail.png" alt="Beispiel-Thumbnail" width="560">
  <img src="docs/beispiel-shorts.png" alt="Beispiel Shorts-Thumbnail" width="176">
</p>

## Echo Squad

<p align="center">
  <img src="docs/screenshot-squad-kalender.png" alt="Echo Squad – Kalender" width="900">
</p>

- **Kalender:** Wochenansicht für Training, Matches und Turniere, mit dem nächsten Termin immer im Blick.
- **Verfügbarkeit:** Wer kann an welchem Abend? Der beste Abend wird automatisch markiert.
- **Turnier-Bracket:** K.-o.-System für 2 bis 32 Teams mit automatischen Freilosen. Ein Klick auf ein Team trägt es als Sieger ein.
- **Discord:** Termine, Verfügbarkeit und Turnierstand per Webhook direkt in euren Kanal posten.

<p align="center">
  <img src="docs/screenshot-squad-bracket.png" alt="Echo Squad – Turnier-Bracket" width="900">
</p>

---

## Installation

1. Das gewünschte Setup unter [Releases](../../releases/latest) herunterladen und starten.
2. Eine Desktop-Verknüpfung ist vorausgewählt und lässt sich im Setup abwählen.
3. Keine Administratorrechte nötig (Installation für den eigenen Benutzer).

Windows SmartScreen kann bei neuen Programmen warnen („Unbekannter Herausgeber“): **Weitere Informationen → Trotzdem ausführen**.

**Updates:** Jedes Programm prüft beim Start, ob es eine neue Version gibt, und bietet sie dir an. Der Download wird vor der Installation per SHA-256 geprüft.

**Deine Daten** liegen unter `%AppData%\Echo\<Programm>` und bleiben bei einer Deinstallation erhalten.

## Systemvoraussetzungen

- Windows 10 oder 11 (64 Bit)
- Keine zusätzliche Software nötig (.NET ist enthalten)

## Fair Play

Kein Echo-Programm greift in Spiele ein: kein Auslesen von Spielspeicher, keine Eingabe-Automatisierung, keine DLL-Injection.

## Lizenz

Kostenlos nutzbar, siehe [LICENSE.txt](LICENSE.txt). Der Quellcode ist nicht öffentlich.
