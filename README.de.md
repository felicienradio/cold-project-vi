<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:ff5fa2,50:ffc371,100:5f6dff&text=Julia's%20Launcher&fontColor=ffffff&fontSize=56&fontAlignY=36&desc=GTA%20VI%20auf%20deinem%20PC%20%E2%80%94%20ein%20Fenster%2C%20ein%20Knopf&descAlignY=58&animation=fadeIn" alt="Julia's Launcher" width="100%"/>

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-222?style=for-the-badge" alt="English"/></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-222?style=for-the-badge" alt="Français"/></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-222?style=for-the-badge" alt="Español"/></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-ff5fa2?style=for-the-badge" alt="Deutsch"/></a>
</p>

<p>
  <a href="https://github.com/felicienradio/cold-project-vi/releases/latest"><img src="https://img.shields.io/github/v/release/felicienradio/cold-project-vi?style=for-the-badge&label=download&color=ff5fa2" alt="Download"/></a>
  <a href="https://vi.felicien.xyz"><img src="https://img.shields.io/badge/community-vi.felicien.xyz-ffc371?style=for-the-badge" alt="Community"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Windows"/>
  <img src="https://img.shields.io/badge/Linux-Proton%20%7C%20Steam%20Deck-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-76B900?style=flat-square" alt="GPU"/>
  <img src="https://img.shields.io/badge/Updates-signiert%20%26%20automatisch-845ec2?style=flat-square" alt="Signierte Updates"/>
</p>

</div>

**Julia's Launcher** richtet GTA VI auf dem PC ein und startet es aus **deiner eigenen, legal erworbenen Kopie** des
Spiels. Er wählt die beste Engine und die passenden Einstellungen für deinen PC, startet das Spiel sauber, hält sich
selbst aktuell und bringt die Spieler zusammen: geteilte Screenshots und Spielstände, ein Live-Chat und Discord.

> [!IMPORTANT]
> **Hier gibt es keine Spieldateien.** Du brauchst deine eigene Kopie des Spiels. Dieses Projekt steht in keiner
> Verbindung zu Rockstar Games oder Take-Two Interactive und wird von ihnen nicht unterstützt. Dieses Repository
> enthält nur die veröffentlichten Versionen; der Launcher wird in einem privaten Repository entwickelt.

## Inhalt

[Download](#download) · [Erster Start](#erster-start) · [Spielen](#spielen) · [Start](#start) ·
[Community](#community) · [Discord](#discord) · [Einstellungen](#einstellungen) · [Engines](#engines) ·
[Tasten im Spiel](#tasten-im-spiel) · [Controller](#controller) · [Spielstände](#spielstände) ·
[Melden](#melden-und-hilfe) · [Updates](#updates-und-sicherheit) · [Linux](#linux-und-steam-deck) ·
[Datenschutz](#datenschutz) · [Probleme](#häufige-probleme) · [Lizenz](#lizenz)

## Download

1. Öffne die **[neueste Version](https://github.com/felicienradio/cold-project-vi/releases/latest)**.
2. Lade **`VI-Setup-<Version>.exe`** (Windows-Installer) oder nur `Julias-Launcher.exe` herunter.
   Linux und Steam Deck: `VIctory-Linux-<Version>.AppImage` (oder die `.zip` / `.tar.gz`).
3. Starte es.

**Was du brauchst:** Windows 10 oder 11 (64 Bit), eine DirectX-12-Grafikkarte (NVIDIA, AMD oder Intel; am besten mit
6 GB Videospeicher oder mehr, 4 GB reichen für den leichtesten Modus), 16 GB RAM (8 GB im leichtesten Modus) und
deinen Spielordner.

## Erster Start

Der Launcher führt dich einmal durch die **Einrichtung**:

- **Spielordner**: wähle deine Kopie des Spiels. Er prüft, ob alle nötigen Dateien da sind, und nennt fehlende.
- **Engine**: er lädt die passende Engine für deine Karte herunter und prüft sie (signierte Dateien, SHA-256).
- **Dein PC**: ein 3-Sekunden-Test von Prozessor und Grafikkarte wählt eine passende Voreinstellung. Du kannst
  später alles ändern.
- **Shader**: das erste Spiel bereitet die Shader vor; dieser erste Start dauert länger, die nächsten sind schnell.

## Spielen

1. Drücke **SPIELEN** auf der Startseite.
2. Der Launcher nimmt die **richtige Engine für deine Karte** (larp-amd auf Radeon, die edupode-Engine auf NVIDIA und
   Intel), außer du hast selbst eine gewählt.
3. Er übernimmt deine Einstellungen (Voreinstellung, Auflösung, FPS-Limit, Frame Generation) und startet das Spiel
   **still**: kein Konsolenfenster, nichts einzutippen.
4. Das Spiel öffnet sich in einem Fenster namens **GTA VI**, und dein Discord zeigt **Spielt GTA VI · Im Spiel**.
5. Nach dem Spiel behält der Launcher dessen Log: Wenn etwas schiefging, schickt ein Klick es ab (siehe
   [Melden](#melden-und-hilfe)).

## Start

- Ein großer **SPIELEN**-Knopf mit dem Stand deiner Einrichtung („Bereit“ oder der nächste Schritt).
- Eine **Diashow mit GTA-VI-Bildern** mit langsamem Zoom und Überblendungen, ausgewählt vom Team des Portals.
- **Wie viele Spieler gerade online** sind und wie viele im Spiel, dazu Neuigkeiten vom Portal.
- Die **offiziellen Trailer**, die Neuerungen dieser Version und eine kurze Übersicht deines PCs.

## Community

Die Seite **Community** (das Personen-Symbol in der Leiste) und die Website
**[vi.felicien.xyz](https://vi.felicien.xyz)**:

- **Screenshots**: teile deine GTA-VI-Screenshots (Bild wählen, Titel geben), stöbere in allen nach Datum oder
  Likes, öffne sie groß, like und speichere sie.
- **Spielstände**: teile deinen Spielstand mit Titel und Notiz; **importiere den eines anderen mit einem Klick**.
  Das Spiel muss geschlossen sein, und deine eigenen Spielstände werden vorher gesichert, also holt „Sicherung
  wiederherstellen“ sie immer zurück.
- **Chat**: ein Live-Chat mit den anderen Spielern; neue Nachrichten erscheinen in unter einer Sekunde.
- **Konto**: melde dich mit **Discord** an, um zu teilen, zu liken und zu schreiben. Lesen geht ohne Konto.
  Abmelden jederzeit.
- **Moderation**: jeder Screenshot und Spielstand hat einen **Melden**-Knopf. Ein Beitrag, den drei Spieler melden,
  wird ausgeblendet, bis ein Moderator ihn prüft. Eigene Beiträge kannst du löschen.

## Discord

- **Rich Presence**: bei offenem Launcher zeigt Discord „Im Launcher“; beim Spielen **Spielt GTA VI · Im Spiel**,
  die Engine und wie lange du schon spielst, mit einem Knopf zur Community.
- Das Spielfenster heißt **GTA VI** (nicht mehr „Americas“): Taskleiste, Alt+Tab und Discord zeigen den richtigen
  Namen.
- Der **Discord**-Knopf unten in der Leiste öffnet unseren Server.

## Einstellungen

Alle Einstellungen findest du unter **Einstellungen**, in Tabs. Keine Datei muss bearbeitet werden.

| Tab | Inhalt |
|---|---|
| **Grafik** | Das Bild von larp-amd: Schnell-Voreinstellung, Konsolenprofil (Series X schärfer / Series S schneller), AMD FSR und seine Qualität, Frame Generation, FPS-Limit, Texturen, Anti-Freeze, Maus und Tastatur. |
| **Spiel & Voreinstellungen** | Die Modi, jeweils in zwei Versionen (1: die meisten FPS, 2: flüssiger): **Fastest, Ultra Low, Modest PC, Beefy PC mode, Sharp, Classic cgbj, Custom**; die Auflösung (1080p bis 4K, 8K experimentell); 60 FPS; erweiterte Einstellungen (Fußgänger und Verkehr, Engine-Schalter, jeweils erklärt). |
| **Leistung** | Frame Generation (Automatisch, NVIDIA Smooth Motion, DLSS Frame Generation, AMD FSR 3, VIctory Frame Generation, AMD Fluid Motion Frames, Lossless Scaling), FPS-Limit, leichtere Spieldetails. |
| **Engine & Hardware** | Die Engine, deine Karte und die Treiberprüfung, deine Hardware-ID, die Durchschnitts-FPS der Spieler pro Karte, der Spielstand-Editor. |
| **Shader** | Shader vorbereiten, der Shader-Cache (Altes wird von selbst aufgeräumt). |
| **Einrichtung** | Spielordner, Engine-Download, Prüfungen. |

Die Leiste hat außerdem **Controller**, **Updates** und **Hilfe**, und unten **Discord**, **Melden**, **Sprache**
(English, Português, Français, Español, Deutsch, Italiano, Русский) und **Design** (Leonida, Plum, Midnight, Vice,
Graphite, Daylight, Console).

## Engines

| Engine | Für | Hinweise |
|---|---|---|
| **edupode-Engine** | NVIDIA und Intel (Standard) | Unsere eigene Engine, basierend auf VIctory. DLSS, Frame Generation, das F1-Menü, die F8-Cheats und Mods. |
| **larp-amd** (von iceboerg00) | Radeon RX 6000 / 7000 / 9000 (Standard) | FSR und Frame Generation; F10 Grafikmenü, F9 FPS. Aus der offiziellen Version geladen (geprüft). |
| **Belobugs Engine** | Alternative | Für Spieler, die sie wählen. |

Der Launcher wählt die beste für deine Karte. Wählst du selbst eine in den Einstellungen, bleibt es bei deiner Wahl.

## Tasten im Spiel

| Taste | edupode-Engine | larp-amd |
|---|---|---|
| **F1** | Einstellungsmenü (gilt ab dem nächsten SPIELEN) | |
| **F2** | Steuerungsliste | |
| **F3** | Statistik (FPS, Graphen, CPU, Speicher) | |
| **F4** | Maus freigeben (für Menüs) | |
| **F5 / F6** | Hilfe zur Steuerung / FAQ | |
| **F7** | Tastenliste aus- oder einblenden | |
| **F8** | Cheat-Menü (Xbox Game Trainer von edupode) | |
| **F9 / F10** | | FPS / Grafikmenü |
| **Ziffernblock 1-9** (oder Alt + 1-9) | Ein Problem markieren und ein Bild für deinen Bericht aufnehmen | |

Mit der Tastatur fahren: **Feststelltaste** einschalten.

## Controller

Xbox- und PlayStation-Controller (PS4 / PS5) funktionieren sofort, mit den richtigen Tastensymbolen. Maus und
Tastatur ebenfalls, in QWERTY und AZERTY. Die Seite **Controller** zeigt die ganze Steuerung.

## Spielstände

- **Spielstand-Bibliothek**: deine Spielstände mit einer Sicherung vor jeder Änderung und „Sicherung
  wiederherstellen“.
- **Spielstand-Editor** (Engine & Hardware > Spielstände bearbeiten, Xbox Game Trainer von edupode): Geld, Figuren,
  Waffen, Autos, Fortschritt und jeder Wert eines Spielstands erklärt, in sechs Sprachen.
- **Meinen Spielstand teilen** / **einen geteilten Spielstand importieren** über die [Community](#community).

## Melden und Hilfe

- **Melden** (unten in der Leiste): schickt dem Team die Logs deiner letzten Spiele, deine Markierungen
  (Ziffernblock 1-9) und bis zu 3 Bilder.
- **Hilfe**: Antworten auf häufige Probleme und ein Link zu unserem Discord.

## Updates und Sicherheit

- Der Launcher **aktualisiert sich selbst** innerhalb von 5 Minuten nach einer neuen Version, bei geschlossenem
  Spiel. Updates tauschen alle Dateien auf einmal und machen alles rückgängig, wenn etwas fehlschlägt.
- Jedes Update ist **signiert**: Der Launcher lehnt jede Datei ab, deren Signatur oder SHA-256 nicht passt
  (`SHA256SUMS.txt` in jeder Version). Die Programme werden von GitHub Actions gebaut.
  Mehr in [docs/SAFETY.md](docs/SAFETY.md).

## Linux und Steam Deck

Das Linux-Paket (AppImage, zip oder tar.gz) enthält Julia's Launcher für Linux. Er findet **Proton** (von Steam, GE,
CachyOS) oder **Wine**, nutzt ein eigenes Präfix und startet dieselbe Engine mit dem gewählten Modus.

## Datenschutz

Der Launcher spricht mit unserem eigenen Server, **vi.felicien.xyz**:

- einmal pro Minute, dass er offen ist und ob ein Spiel läuft (um die Spieler online zu zählen), mit einer zufälligen
  Installations-ID;
- Berichte, nur wenn du auf Melden drückst;
- deine Hardware und FPS, nur wenn das Teilen der Hardware eingeschaltet ist (für die Durchschnittswerte).

**Es werden kein Name und keine IP-Adresse gespeichert.** Die Discord-Anmeldung dient nur dazu, deinen Namen und dein
Avatar bei deinen Beiträgen zu zeigen, und lässt sich durch Abmelden entfernen.

## Häufige Probleme

- **Windows Defender meldet eine Bedrohung (Wacatac)**: ein Fehlalarm bei neuen, unsignierten Programmen.
  Windows-Sicherheit > Schutzverlauf > Auf dem Gerät zulassen.
- **„Eine Spieldatei fehlt“**: der Launcher nennt sie; dein Spielordner ist unvollständig.
- **Der erste Start ist langsam**: die Shader werden vorbereitet; die nächsten Starts sind schnell.
- **W fährt das Auto nicht**: Feststelltaste einschalten. **F5** im Spiel hilft bei der Steuerung.
- Alles andere: **Melden** in der Leiste, und sag uns auf Discord Bescheid.

## Lizenz

Julia's Launcher und die Engine stehen unter der **GPL-3.0-or-later** ([LICENSE](LICENSE)); der Quellcode des
Launchers liegt jeder Version bei (`launcher-source.zip`). Rechtliches: [LEGAL.md](LEGAL.md). Danke an edupode, die
Autoren von VIctory und alle, auf deren Arbeit die Engine aufbaut.
