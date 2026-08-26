# Für Entwickler

Node.js wird nur zum Bauen gebraucht, nicht auf dem Bar-PC.

```bash
npm install
```

Zum Testen starten:

```bash
npm start
```

### Tests

Es gibt zwei Sorten. Die schnellen rechnen nur — Zeitfenster, Timetable,
Häufigkeiten, Formathinweise, Stand der Fassung. Sie brauchen keinen Bildschirm
und laufen in unter einer Sekunde:

```bash
npm test
```

Die zweite Sorte fährt das Programm wirklich: **Playwright** startet den
Webdienst in einer Wegwerf-Ablage und bedient die Seiten in einem echten
Browser — und das Electron-Programm gleich mit.

```bash
npm run test:e2e
```

Beides zusammen:

```bash
npm run test:alles
```

Was dabei geprüft wird:

| Datei | Was läuft |
|---|---|
| `test/e2e/anzeige.spec.js` | die Anzeige, wie sie am Raspberry Pi läuft: Laufschrift, Schleife, Info-Slides |
| `test/e2e/bedienseite.spec.js` | die Bedienseite über das Netz: Vorschaubilder, Hochladen, gleichzeitiges Speichern |
| `test/e2e/handy.spec.js` | dieselbe Seite auf einem iPhone-Bildschirm — in **WebKit**, also der Engine, die auf dem Telefon wirklich rechnet |
| `test/e2e/electron/` | das Fenster am Bar-Rechner: Bildschirmauswahl, Autostart, Speichern bis auf die Anzeige durch |

Jeder Test bekommt einen eigenen Port und eine eigene, leere Datenablage in
einem Wegwerf-Ordner. Eine echte Konfiguration kann ein Testlauf damit nicht
anfassen — beim Entwickeln ist genau das einmal passiert.

Beim ersten Mal müssen die Browser einmalig geholt werden (~250 MB, landen im
Benutzerprofil, nicht im Projekt):

```bash
npx playwright install chromium webkit
```

Bei einem Fehlschlag legt Playwright Bild und Ablaufaufzeichnung unter
`test-results/` ab. Zum Durchklicken:

```bash
npm run test:e2e:ui
```

> **Playwright wird nicht mitgeliefert.** Es steht in `devDependencies`, und ins
> gebaute Programm gehen nur die Dateien aus `build.files` in der
> `package.json`. Das Programm selbst hat überhaupt keine Produktivabhängigkeit.

Pakete bauen – die Ergebnisse landen in `dist/`:

```bash
npm run dist
```

```bash
npm run dist:linux
```

```bash
npm run dist:mac
```

Beim ersten Bauen holt das Projekt die ffmpeg-Binärdateien für alle Plattformen nach
`vendor/` (absichtlich nicht im Repository). Jeder Download wird gegen eine hinterlegte
SHA-256-Prüfsumme geprüft. Einzeln anstoßen:

```bash
npm run vendor:ffmpeg
```

Jede Plattform baut nur auf sich selbst: **AppImage und `.deb` brauchen Linux, `.dmg`
braucht macOS.** Deshalb baut der Ablauf auf GitHub alle drei parallel.

**AppImage und `.deb` lassen sich nur auf einem Linux-System bauen** – electron-builder
braucht dafür Linux-Werkzeuge. Unter Windows entsteht nur ein `tar.gz`, dem außerdem die
Ausführungsrechte fehlen. Der bequeme Weg ist der Ablauf in
`.github/workflows/release.yml`: einen Tag anlegen und schieben, dann baut GitHub alle
Pakete für Windows und Linux und hängt sie an das Release.

```bash
git tag v1.3.1 && git push origin v1.3.1
```

### Reproduzierbare Releases

Damit ein Release später aus demselben Stand nochmal gebaut werden kann:

- **Abhängigkeiten sind festgenagelt.** `package-lock.json` liegt im Repository, der
  Ablauf auf GitHub benutzt `npm ci` — nie `npm install`.
- **ffmpeg ist auf Prüfsumme festgelegt.** `scripts/fetch-ffmpeg.js` kennt für jede
  Plattform die erwartete SHA-256 und Dateigröße und bricht ab, wenn etwas nicht passt.
  Ein stillschweigend ausgetauschter Download fällt damit auf.
- **Tag und Version müssen zusammenpassen.** Der Ablauf vergleicht den Git-Tag mit der
  Version in `package.json` und bricht bei Abweichung ab, bevor irgendetwas gebaut wird.
- **Prüfsummen liegen dem Release bei.** Zu jeder Plattform gibt es eine
  `SHA256SUMS-*.txt`. Damit lässt sich eine heruntergeladene Datei gegenprüfen:

```bash
sha256sum -c SHA256SUMS-linux.txt
```

Ein Release entsteht ausschließlich über den Ablauf auf GitHub, nie von Hand:
Version in `package.json` setzen, committen, Tag anlegen und schieben.
Schlägt ein Lauf fehl, steht der Auszug aus dem Protokoll direkt in der
Zusammenfassung des Laufs.

### Aufbau

| Datei | Zweck |
|---|---|
| `main.js` | Fenster, Konfiguration, Medien-Import, Umwandlung, Bildschirmwahl, Autostart |
| `preload.js` | abgesicherte Brücke zwischen Fenster und System |
| `src/common.js` | Zeitfenster-Logik und Timetable-Berechnung, von beiden Fenstern genutzt |
| `src/player.*` | die Vollbild-Anzeige: Schleife, Übergänge, Slides |
| `src/settings.*` | das Einstellungsfenster |
| `src/fonts/` | Josefin Sans (Open Font License, Lizenztext liegt bei) |
| `src/branding/` | die mitgelieferten Logos und das Warnzeichen für Lichteffekte |
| `test/schedule.test.js` | Tests der Rechenlogik aus `src/common.js` |
| `test/dienst.test.js` | Tests des Webdienstes: Stand der Fassung, Formathinweise |
| `test/e2e/` | Playwright: das laufende Programm in Browser und Electron |
| `playwright.config.js` | welche Tests in welchem Browser laufen |
| `lib/webserver.js` | der Webdienst, von Electron und vom Pi gestartet |
| `pi/server.js` | startet den Dienst auf dem Pi |
| `lib/konfigablage.js` | liest und schreibt die Konfiguration auf dem Pi — und in den Tests |
| `pi/install.sh` | Einrichtung auf dem Pi |
| `pi/kiosk.sh` | startet die Vollbildanzeige, wartet vorher auf den Webdienst |
| `src/api-http.js` | Ersatz für die Electron-Brücke im Browserbetrieb |
| `src/qr.js` | QR-Erzeugung, mitgeliefert statt nachgeladen |
| `src/eingabefelder.js` | macht Datums- und Uhrzeitfelder betippbar |
| `lib/zeitstatus.js` | fragt das System, ob die Uhr aus dem Netz kommt |
| `lib/dateiname.js` | entschärft Dateinamen, von beiden Wegen genutzt |
| `lib/fotos.js` | welche Fotos benutzt werden — die eine Antwort fürs Aufräumen |
| `lib/hochladen.js` | nimmt Dateien entgegen, prüft Format und Platz |
| `lib/anmeldung.js` | PIN-Schutz der Bedienseite im Netzwerk |
| `src/upload.js` | Dateiauswahl und Hochladen am Handy |
| `scripts/fetch-ffmpeg.js` | holt ffmpeg für Windows, Linux und macOS nach `vendor/`, mit Prüfsumme |
| `build/` | Programmsymbole, aus dem L300-Logo erzeugt |
| `.github/workflows/release.yml` | baut auf GitHub alle Pakete und hängt sie an ein Release |

### Mitgelieferte Fremdbestandteile

- **Josefin Sans** – SIL Open Font License 1.1, Lizenztext in `src/fonts/OFL.txt`
- **ffmpeg** – wird beim Bauen nach `vendor/` geholt, siehe `scripts/fetch-ffmpeg.js`
- **qrcode-generator** – MIT, als `src/qr.js` mitgeliefert
- **Electron** – Laufzeitumgebung
