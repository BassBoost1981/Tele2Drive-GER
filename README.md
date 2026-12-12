<p align="center">
  <img src="assets/icon.png" width="128" alt="Tele2Drive-Symbol">
</p>

<h1 align="center">Tele2Drive</h1>

<p align="center">
  <b>Telegram als unbegrenztes Laufwerk unter Windows.</b><br>
  Ein Laufwerksbuchstabe im Explorer (z. B. <code>T:</code>), und alles liegt in einem privaten Kanal deines eigenen Telegram-Kontos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.11.1%20beta-2AABEE?style=for-the-badge" alt="Version 0.11.1 beta">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2B2B2B?style=for-the-badge&logo=windows" alt="Windows 10 und 11">
  <img src="https://img.shields.io/badge/Sprache-Deutsch-FFCC00?style=for-the-badge" alt="Deutsche Oberfläche">
</p>

> [!IMPORTANT]
> **Das ist eine inoffizielle deutsche Version.** Tele2Drive-GER basiert auf dem englischen Fork
> [Tele2Drive](https://github.com/dimzfrantic/Tele2Drive) von **dimzfrantic**, einer angepassten
> Kopie von [Xerife TeleDisco](https://github.com/XerifeTech-code/xerife-teledisco) von
> **Xerife Tech**. Alle Anerkennung für das ursprüngliche Programm gebührt Xerife Tech.
> Diese Version steht in keiner Verbindung zu Xerife Tech, dimzfrantic oder Telegram.

> [!WARNING]
> **Beta: Teste es nur mit Dateien, deren Verlust du verkraften kannst.** Das Programm kann noch
> Fehler enthalten, die bisher niemand gefunden hat. Leg hier keine Familienfotos, persönlichen
> Dokumente oder die einzige Kopie von irgendetwas ab. Bewahre alles Unersetzliche zusätzlich
> woanders auf.

---

## Was es ist

Tele2Drive bindet Telegram unter Windows als **Laufwerk** ein. Nach der Anmeldung erscheint im
Explorer ein Laufwerksbuchstabe, genau wie bei einem USB-Stick: Du kopierst, öffnest, benennst um
und löschst Dateien ganz normal. Im Hintergrund wird jede Datei zu einer Nachricht in einem privaten
Kanal namens **Tele2Drive**, der automatisch in deinem eigenen Konto angelegt wird.

Telegram begrenzt nicht, wie viel du insgesamt speicherst, sondern nur die Größe einer einzelnen
Datei (2 GB). Tele2Drive teilt größere Dateien automatisch auf. Für dich ist das also
**unbegrenzter Speicher ohne Größenlimit pro Datei**.

## Download

| Datei | Was es ist |
|---|---|
| [**Tele2Drive-Public-Setup.exe**](../../releases/latest/download/Tele2Drive-Public-Setup.exe) | Installiert mit Verknüpfung, startet mit Windows und installiert WinFsp |
| [**Tele2Drive-Public-Portable.exe**](../../releases/latest/download/Tele2Drive-Public-Portable.exe) | Läuft ohne Installation; speichert die Daten im Ordner `Tele2Drive-dados` neben der .exe |

Beide Versionen kommen **ohne Telegram-App-Schlüssel**: Beim ersten Start fügst du deine eigene
`api_id`/`api_hash` von [my.telegram.org](https://my.telegram.org) (*API development tools*) ein –
siehe [Telegram-App-Schlüssel](#telegram-app-schlüssel-api_id--api_hash) unten.

Voraussetzungen: Windows 10 oder 11 (64 Bit) und ein Telegram-Konto. Wenn Windows „Der Computer
wurde durch Windows geschützt“ anzeigt, klicke auf **Weitere Informationen › Trotzdem ausführen**
(das Programm hat kein kostenpflichtiges Code-Signatur-Zertifikat).

## Funktionen

- **Einfache Anmeldung:** per QR-Code (Standard) oder Telefonnummer, mit Unterstützung für die
  zweistufige Bestätigung.
- **Gespeicherte Anmeldung:** meldet sich beim Start und nach einem Neustart selbst an; ohne
  Internet versucht es weiter, statt die Sitzung zu verlieren.
- **Laufwerk im Explorer:** Laufwerksbuchstabe nach Wahl, wird automatisch eingebunden.
- **Direkter Upload, C: läuft nicht voll:** Dateien, die du aufs Laufwerk kopierst, gehen direkt
  zu Telegram – ohne temporäre Kopie und ohne Festplatten-Cache. Das kann langsamer sein, belegt
  aber keinen lokalen Platz. Wenn du lieber schnell kopierst (und Dateien direkt bearbeiten willst),
  schalte **Optionen › Mit Festplatten-Cache** ein und wähle Größe und Ordner des Caches, auch auf
  einem anderen Laufwerk.
- **Optionale Verschlüsselung:** Schaltest du sie in den Optionen ein, wird jede Datei auf deinem
  PC verschlüsselt (AES-256), bevor sie zu Telegram geht. Dort liegt dann nur eine unlesbare Datei
  mit zufälligem Namen – niemand kann sie öffnen, nicht einmal Telegram selbst. Sie öffnet sich nur
  über Tele2Drive, mit deinem Konto und deinem Passwort. Standardmäßig aus.
- **Synchronisierungs-Zeitplan:** alle 5 Minuten bis einmal am Tag, oder täglich zu einer Uhrzeit
  deiner Wahl.
- **Dateien jeder Größe:** werden unbemerkt in Teile von bis zu 2 GB aufgeteilt.
- **Verschieben, umbenennen und kopieren ohne erneutes Hochladen:** Nur der Index ändert sich.
- **Importieren, was schon auf Telegram liegt:** Holt Dateien aus Gespeicherten Nachrichten,
  Gruppen und Kanälen, sortiert in Fotos, Videos, Musik, Dokumente, Programme, Archive und
  Sonstiges – ohne zusätzlichen Platz zu belegen.
- **Ordner = private Kanäle:** Jeder Ordner, den du im Laufwerk anlegst, wird zu einem privaten
  Kanal, und jeder private Kanal, den du auf dem Handy anlegst, wird zu einem Ordner. Funktioniert
  in beide Richtungen, auch beim Umbenennen.
- **Mehrere Computer:** Melde dich auf einem anderen PC mit demselben Konto an, und das Laufwerk
  sieht genauso aus; Änderungen werden zusammengeführt, statt dass ein PC den anderen überschreibt.
- **Schnelle Symbole und Vorschaubilder:** ein Lese-Cache (Größe nach Wahl, von aus bis 10 GB)
  plus Vorladen von Vorschaubildern für Fotos, Videos, PDFs, Dokumente und Programmsymbole im
  Hintergrund.
- **Infobereich:** Das Schließen des Fensters trennt nichts; die App läuft im Hintergrund weiter.
- **Update-Hinweis:** Die App fragt höchstens einmal pro Stunde bei GitHub nach, ob es ein neueres
  Release gibt, und zeigt dann einen Hinweis mit Link. Es wird nichts automatisch heruntergeladen
  oder installiert.
- **Protokolldatei** (`registro.log` im Datenordner) für die Fehlersuche.

## So funktioniert es

```
Windows-Explorer ──► T: (WinFsp + rclone; direkter Upload, kein Festplatten-Cache)
                          │ WebDAV auf 127.0.0.1 (zufälliger Port + Token)
                          ▼
                 eingebauter Server (src/webdav.js)
                   │ Index: Ordner/Dateien → Nachrichten   (src/index-store.js)
                   ▼
                 Telegram – privater Kanal „Tele2Drive“   (src/telegram.js, GramJS/MTProto)
```

- Jede Datei wird zu einer Nachricht (Dokument) im privaten Kanal; alles über 1,9 GB wird in Teile
  aufgeteilt.
- **Streaming-Upload:** Die Bytes, die Windows kopiert, gehen in 512-KB-Stücken, mehrere
  gleichzeitig, an Telegram – ohne temporäre Datei. Eine Datei kommt erst in den Index, wenn
  Telegram sie bestätigt hat.
- **Verschlüsselung (optional):** AES-256-CTR pro Datei mit einem zufälligen Hauptschlüssel. Der
  Index enthält diesen Schlüssel nur „verpackt“ mit deinem Passwort (scrypt + AES-256-GCM); auf dem
  PC schützt ihn Windows (DPAPI). Der CTR-Modus erlaubt es, beliebige Ausschnitte zu öffnen (Video,
  Vorschaubild), ohne die ganze Datei herunterzuladen.
- Der **Index** liegt in `dados\indice.json` und zusätzlich im Kanal (als angeheftete Nachricht).
  Auf einem neuen PC findet die App den Kanal und stellt den Index wieder her; bei zwei PCs werden
  die Indizes per Drei-Wege-Abgleich zusammengeführt.
- Gelesen wird bei Bedarf: Ein Video zu öffnen lädt nicht die ganze Datei herunter. Für Symbole und
  Vorschaubilder wird nur der Anfang der Datei gelesen (und der Symbolbereich von `.exe`-Dateien).
- Der lokale Server nimmt nur Verbindungen von `127.0.0.1` an, mit einem Token, das bei jedem
  Einbinden neu erzeugt wird.

## Telegram-App-Schlüssel (api_id / api_hash)

Tele2Drive spricht über [GramJS](https://github.com/gram-js/gramjs) mit der **offiziellen
Telegram-API** – derselben öffentlichen API, die Telegram Entwicklern eigener Clients anbietet. Um
sie zu nutzen, muss eine Anwendung auf [my.telegram.org](https://my.telegram.org) (*API development
tools*) registriert werden. Dort bekommst du zwei Werte:

| Wert | Was es ist |
|---|---|
| `api_id` | Zahl, die die Anwendung gegenüber Telegram ausweist |
| `api_hash` | geheimer Code, der zur `api_id` gehört |

Es gibt zwei Wege, einen Schlüssel anzugeben:

1. **Eingebaut** – `src/chave-api.dat` wird in den Build gepackt, sodass man sich nach der
   Installation nur noch anmelden muss. So funktioniert die persönliche Version.
2. **Eigener Schlüssel** – *Optionen › Telegram-App-Schlüssel › Eigene api_id und eigenen api_hash
   verwenden*. Die **öffentliche** Version kommt ohne Schlüssel und öffnet deshalb direkt dieses
   Formular. Der Hash wird in `config.json` mit Windows-DPAPI verschlüsselt gespeichert und nach dem
   Speichern nie wieder angezeigt. Wenn du den Schlüssel änderst, wirst du abgemeldet, weil die
   Sitzung zur alten `api_id` gehört.

**Warum der Schlüssel nicht in diesem Repository liegt:** Die API-Bedingungen verlangen, dass jeder
Entwickler seinen `api_hash` geheim hält. Wäre er öffentlich, könnte ihn jeder in anderen Programmen
verwenden, und Missbrauch könnte zur Sperrung des Schlüssels führen. `src/chave-api.dat` steht
deshalb in der `.gitignore`, ebenso `.apikey.txt`. Wenn du aus dem Quellcode baust, registriere
deine eigene Anwendung und speichere deinen Schlüssel:

```bash
node build/definir-chave.js <api_id> <api_hash>
```

Verwende niemals die Schlüssel offizieller Telegram-Clients (Android, iPhone, Desktop): Das
verstößt gegen die Bedingungen und kann zur Sperrung von Konten führen.

> Tele2Drive nutzt die offizielle API, wird aber nicht von Telegram entwickelt und steht in keiner
> Verbindung zu Telegram.

## Häufige Fragen

**Ist das offiziell? Ist es sicher für mein Konto?** Es nutzt die offizielle Telegram-API mit einem
eigenen Schlüssel, der im Entwicklerportal von Telegram registriert ist. Es ist keine Telegram-App,
verbindet sich aber so, wie Telegram es erlaubt und dokumentiert.

**Ist es kostenlos?** Ja. Der Speicher kommt aus deinem eigenen Telegram-Konto, das kostenlos ist.
Premium ist nicht nötig.

**Kann jemand anderes meine Dateien sehen?** Nein. Sie liegen in privaten Kanälen deines Kontos
ohne öffentlichen Link. Das Programm hat keinen eigenen Server.

**Verliere ich meine Dateien, wenn ich es deinstalliere?** Nein. Alles bleibt in deinem Telegram.
Installiere es erneut, melde dich mit demselben Konto an, und das Laufwerk ist wieder da.

**Wofür ist es nicht geeignet?** Für Dateien, die sich ständig ändern (Datenbanken, ein
installiertes Spiel). Nutze es zum Speichern und Lesen: Fotos, Videos, Dokumente, Installer, Kurse
und Backups.

**Warum ist das Kopieren langsamer geworden?** Seit 0.10 geht die Kopie **direkt** zu Telegram,
ohne Umweg über einen Cache auf C:. Der Fortschrittsbalken von Windows zeigt die echte
Upload-Geschwindigkeit. Wenn du lieber schnell kopierst, wähle **Optionen › Mit Festplatten-Cache**.

**Was ist, wenn ich das Verschlüsselungspasswort vergesse?** Dann kann niemand die verschlüsselten
Dateien wiederherstellen. Deshalb ist die Verschlüsselung optional und standardmäßig aus. Schreib
dir das Passwort an einem sicheren Ort auf.

**Ist WinFsp nötig?** Es wird mit dem Installer mitgeliefert. Ohne WinFsp weicht die App auf den
nativen Windows-Modus aus, der auf 50 MB pro Datei begrenzt ist.

**Was passiert mit meinen Ordnern, wenn ich von der englischen Version wechsle?** Die deutsche
Version benennt die Kategorie-Ordner beim Start einmalig um (z. B. `Photos` → `Fotos`, `Other` →
`Sonstiges`). Dabei ändert sich nur der Index; nichts wird neu hochgeladen. Nutze auf einem Konto
nicht die englische und die deutsche Version gleichzeitig, sonst benennen beide die Ordner immer
wieder hin und her.

## Aus dem Quellcode bauen

Benötigt **Node.js 20+** und Windows.

```bash
git clone https://github.com/BassBoost1981/Tele2Drive-GER.git
cd Tele2Drive-GER
npm install
```

1. **Telegram-App-Schlüssel:** Lege auf [my.telegram.org](https://my.telegram.org) → *API
   development tools* eine App an und speichere deine `api_id`/`api_hash` (wird verschlüsselt in
   `src/chave-api.dat` geschrieben, die nicht im Repository liegt):
   ```bash
   node build/definir-chave.js <api_id> <api_hash>
   ```
2. **Hilfsprogramme** in `vendor/` (nicht im Repository, weil es Binärdateien sind):
   - `vendor/rclone.exe` – [rclone für Windows 64 Bit](https://rclone.org/downloads/) (MIT)
   - `vendor/winfsp.msi` – [WinFsp 2.x](https://github.com/winfsp/winfsp/releases) (GPLv3 mit
     FLOSS-Ausnahme)
3. Starten und bauen:
   - `rodar.bat` – im Entwicklungsmodus öffnen
   - `npm test` – Testsuiten (der echte Laufwerkstest braucht ein installiertes WinFsp)
   - `npm run dist:personal` – Installer + portable Version nach `dist\` (App-Schlüssel eingebaut)
   - `npm run dist:public` – Installer + portable Version nach `dist-public\` (kein App-Schlüssel;
     man gibt den eigenen ein)
   - `npm run dist` – beides

Hilfsskripte:

| Befehl | Was er tut |
|---|---|
| `node build/verify-asar.js [--public]` | prüft ein gepacktes Bundle: deutsche Oberfläche, Kategorien, Schlüssel vorhanden (persönlich) oder nicht (öffentlich) |
| `node build/check-wiring.js` | prüft, ob jede Element-ID, die die Oberfläche benutzt, im HTML existiert |
| `node build/verify-login-flow.js` | testet den Anmeldebildschirm in Electron |
| `npm run clean` | entfernt Reste von electron-builder/NSIS in `%TEMP%` (`-- --all` entfernt auch `dist\win-unpacked`) |
| `python3 build/gerar-icone-tele2drive.py` | erzeugt das **alte** Symbol der englischen Version – überschreibt das deutsche Logo in `assets/` |

Build-Hinweise, die Unterschiede zum Original und die bekannten Einschränkungen stehen (auf
Englisch) in [PROJECT-NOTES.md](PROJECT-NOTES.md).

## Projektstruktur

| Ordner / Datei | Was es ist |
|---|---|
| `main.js`, `preload.js` | Electron-Hauptprozess, Infobereich und die sichere Brücke zur Oberfläche |
| `renderer/` | Oberfläche (HTML, CSS, JS) |
| `src/engine.js` | verbindet alles: Anmeldung, Index, Server, Einbinden, Synchronisierung |
| `src/telegram.js` | Telegram-Verbindung (GramJS), Upload/Download in Stücken, Vorschau-Cache |
| `src/webdav.js` | lokaler WebDAV-Server, mit dem das Laufwerk spricht |
| `src/index-store.js` | Index der Ordner und Dateien |
| `src/mount.js` | Einbinden mit rclone + WinFsp (oder `net use`) |
| `src/sync.js`, `src/pastas.js` | Chat-Synchronisierung und Ordner = private Kanäle |
| `src/previas.js`, `src/miniaturas.js` | Lese-Cache und Vorlader für Symbole/Vorschaubilder |
| `src/cifra.js` | optionale Dateiverschlüsselung (Schlüsseltresor mit Passwort, AES-256) |
| `src/chave-api.js` | liest/schreibt den eingebauten Telegram-App-Schlüssel |
| `test/` | automatische Tests (`npm test`) |
| `build/` | Symbolgenerator, Installer-Skript (WinFsp), Schlüssel-Skript, Prüfhilfen |

Wichtige Regel im Code: Verwende im Hauptprozess niemals `fs.*Sync` auf Laufwerksbuchstaben. Der
Hauptprozess liefert die Dateien des Laufwerks selbst aus, und ein synchroner Aufruf friert alles
ein. Verwende `fs.promises`.

## Sicherheit und Datenschutz

- **Jeder nutzt sein eigenes Konto.** Kanal, Index und Sitzung bleiben auf dem Rechner und im Konto
  der Person, die es nutzt.
- **Sitzung von Windows verschlüsselt** (DPAPI, über `safeStorage` von Electron), mit einer
  Sicherungskopie der Konfigurationsdatei. PC verloren? Beende die Sitzung auf dem Handy unter
  Einstellungen › Geräte.
- **Optionale Dateiverschlüsselung** mit deinem eigenen Passwort: Nicht einmal Telegram kann die
  Inhalte öffnen.
- **Das Programm fragt nie nach deinem Kontopasswort**, nur nach dem Telegram-Code oder dem
  Passwort der zweistufigen Bestätigung, falls du eines hast.
- **Keine Telemetrie**, kein fremder Server dazwischen: Dein PC spricht direkt mit Telegram.
- **Beta:** Tele2Drive wird noch getestet. Nutze es nicht als einzigen Ort für wichtige Dateien.
  Telegram ist auch nicht als Backup-Dienst gedacht: Bewahre von allem Unersetzlichen eine Kopie an
  mehr als einem Ort auf.

## Lizenz und Danksagung

Kostenlos für den privaten und beruflichen Gebrauch; siehe [LICENSE](LICENSE) (Englisch) und die
originale [LICENCA.txt](LICENCA.txt) (Portugiesisch, maßgeblich). Keine Verbindung zu Telegram.

Ursprüngliches Programm **Xerife TeleDisco** © 2026 **Xerife Tech** ·
[youtube.com/@xerifetech](https://www.youtube.com/@xerifetech) ·
[github.com/XerifeTech-code/xerife-teledisco](https://github.com/XerifeTech-code/xerife-teledisco)

Englischer Fork und Rebranding: **dimzfrantic** ·
[github.com/dimzfrantic/Tele2Drive](https://github.com/dimzfrantic/Tele2Drive)

Deutsche Version: **BassBoost1981**.

Gebaut mit [Electron](https://www.electronjs.org/), [GramJS](https://github.com/gram-js/gramjs)
(MIT), [rclone](https://rclone.org/) (MIT) und [WinFsp](https://winfsp.dev/) (GPLv3 mit
FLOSS-Ausnahme; siehe `vendor/LICENSE-winfsp.txt`).
