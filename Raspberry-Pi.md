# Raspberry Pi

Auf einem Raspberry Pi läuft **nicht** die Electron-Fassung. Electron bringt sein
eigenes Chromium mit, und das nutzt die Hardware-Dekodierung des Pi nicht — 1080p
wäre damit auf einem Pi 3 unbrauchbar. Stattdessen läuft dort ein kleiner Dienst,
der dieselbe Anzeige ausliefert, und das Chromium von Raspberry Pi OS zeigt sie an.
**Die Anzeige selbst ist Zeile für Zeile dieselbe** — Design, Schleife, Zeitfenster,
Timetable, Spezialshot, alles identisch.

### Einrichten

Raspberry Pi OS flashen, ins Terminal, ein Befehl:

```bash
curl -fsSL https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/pi/install.sh | bash
```

Das Skript installiert Node.js, Chromium und `cage`, legt das Programm nach
`/opt/bar-display` und richtet zwei Dienste ein: einen für den Webdienst, einen für
die Vollbildanzeige. Nach dem Neustart läuft alles von allein.

> **Der Pi muss ohne Arbeitsfläche starten.** Die Vollbildanzeige übernimmt `tty1`;
> läuft dort schon ein Desktop, kommen sich beide in die Quere und die Anzeige
> bleibt schwarz. Das Skript sagt Bescheid, wenn es das bemerkt. Umstellen:
>
> ```bash
> sudo systemctl set-default multi-user.target && sudo reboot
> ```
>
> Wer das gleich mit erledigen will, ruft das Skript mit `KONSOLENSTART=ja` auf.
> Zurück geht es jederzeit mit `sudo systemctl set-default graphical.target`.
> Ohne Desktop bleibt auf einem Pi 3B nebenbei deutlich mehr Speicher für die
> Videos übrig.

### Bedienung vom Handy

Am Pi gibt es keine Tastatur. Die Einstellungen laufen deshalb über das Netzwerk.
Das geht inzwischen auf jedem System gleich, siehe
[[Bedienung vom Handy|Bedienung-vom-Handy]] — im selben WLAN im Browser aufrufen:

```
http://<IP-des-Pi>:8080/einstellungen
```

Die Seite ist für schmale Bildschirme ausgelegt. Änderungen erscheinen **sofort** auf
der Anzeige, ohne Neustart. Timetable, Preise, Spezialshot, Durchsagen, alle Texte,
Farben, Häufigkeiten und Zeitfenster lassen sich dort ändern.

### Dateien vom Handy hochladen

Clips, Standbilder, Act-Fotos, das Logo und eine eigene Schrift könnt ihr direkt
vom Handy hochladen — dieselben Knöpfe wie am Rechner, nur öffnet sich statt eines
Systemdialogs die Dateiauswahl des Telefons.

![Hochladen vom Handy](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/handy-hochladen.png)

Statt eine Datei zu suchen, könnt ihr das Foto auch **direkt aufnehmen** — das
Telefon bietet die Kamera in derselben Auswahl an. Bis das Bild fertig ist,
vergehen ein paar Sekunden; solange steht unten *Bild wird übernommen …*. Danach
ist es sofort verwendbar, samt Vorschau und Ausschnitt.

Ein Balken am unteren Rand zeigt den Fortschritt; über WLAN dauert ein Video seine
Zeit. **Fotos werden vor dem Hochladen im Browser verkleinert** — aus einem
6-MB-Handyfoto werden rund 260 KB. Act-Fotos landen auf der Anzeige ohnehin
quadratisch beschnitten bei wenigen hundert Pixeln, es geht also nichts verloren.
Welcher Teil des Fotos das ist, lässt sich pro Act wählen — auch am Handy.

Zwei Dinge, die man wissen sollte:

**iPhone-Videos spielen auf einem Pi meist nicht.** iPhones nehmen standardmäßig in
HEVC (H.265) auf, und ein Pi 3B kann das nicht dekodieren — auch nicht langsam. Das
Programm schaut direkt nach dem Hochladen in die Datei und sagt es, statt den Clip
abends stillschweigend zu überspringen. Abhilfe: am iPhone unter *Einstellungen →
Kamera → Formate* auf **Maximale Kompatibilität** stellen, oder den Clip am Rechner
nach MP4 umwandeln.

Hängt die Anzeige dagegen an einem **Rechner**, fällt die Warnung milder aus: die
meisten Rechner spielen HEVC ab. Der Hinweis nennt dann nur den Weg für den Fall,
dass der Clip doch übersprungen wird.

**Umwandeln geht am Handy nicht.** Dafür fehlt dem Pi ffmpeg, und ein Pi 3B wäre
damit auch viele Minuten beschäftigt. Das bleibt dem Rechner vorbehalten.

Wer lieber am Rechner arbeitet, kann Dateien weiterhin einfach in die Ordner auf dem
Pi kopieren:

```
~/.config/Bar Display/media      Videos und Standbilder
~/.config/Bar Display/photos     Act-Fotos
~/.config/Bar Display/branding   eigenes Logo
```

Praktisch: Die Konfigurationsdatei hat auf allen Systemen dasselbe Format. Ihr könnt
also am Rechner alles einrichten und `config.json` samt Ordnern auf den Pi kopieren.

### PIN für die Bedienseite

Die Bedienseite ist über das Netzwerk erreichbar, und seit sich darüber Dateien
hochladen lassen, gehört sie geschützt. Ist unter *System* eine PIN hinterlegt, fragt
die Seite beim Öffnen danach.

![PIN-Abfrage am Handy](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/handy-pin.png)

- **Lesen bleibt offen.** Die Anzeige selbst holt sich ihre Konfiguration über
  dieselbe Schnittstelle und kann keine PIN eintippen.
- **Ändern, Hochladen und Löschen verlangen die PIN.**
- Die PIN steht zwar in der Konfiguration, wird aber nur an angemeldete Geräte
  ausgeliefert — aus der offen lesbaren Fassung lässt sie sich nicht ablesen.
- Die Anmeldung gilt einen Festivaltag lang und überlebt keinen Neustart des
  Dienstes. Wird die PIN geändert, müssen sich alle neu anmelden.

Ohne PIN bleibt alles wie bisher: jeder im selben WLAN darf ändern. Für eine Bar im
abgeschlossenen Backstage-Netz ist das in Ordnung — im offenen Gäste-WLAN eher nicht.

### Die Uhr

Ein Raspberry Pi hat **keine batteriegepufferte Uhr**. Ohne Abgleich aus dem Netz
startet er mit der Zeit des letzten Herunterfahrens. Das sieht plausibel aus und
ist trotzdem falsch — und daran hängt alles: Timetable, Zeitfenster der Clips,
Ruhezeit und die geplanten Durchsagen greifen dann zur falschen Stunde, ohne dass
irgendwo eine Fehlermeldung erscheint.

Das Installationsskript richtet deshalb ein:

- **systemd-timesyncd** holt die Zeit von `pool.ntp.org`, mit
  `time.cloudflare.com` und `time.google.com` als Rückfall.
- Zusätzlich wird **der eigene WLAN-Router** als Zeitquelle eingetragen. Auf einem
  Flugplatz ohne Internet beantwortet der oft die Zeitanfrage — immer noch besser
  als gar kein Abgleich.
- **fake-hwclock** merkt sich die Zeit beim Herunterfahren, damit der Pi nach
  einem Stromausfall wenigstens nicht im Jahr 1970 landet.

Nach der Einrichtung sagt das Skript, ob der Abgleich durchgekommen ist. Später
prüfen:

```bash
timedatectl status
```

Der Dienst startet absichtlich auch **ohne** geglückten Zeitabgleich — eine
laufende Anzeige mit Warnhinweis ist besser als ein schwarzer Bildschirm. Der
Hinweis erscheint dann klein auf der Anzeige und im Klartext unter
*System → Uhrzeit*.

> Ohne jeden Netzzugang kann sich der Pi die Zeit nirgends holen. Dann bleibt nur,
> sie einmalig von Hand zu stellen: `sudo date -s "2026-08-28 17:30"` — und danach
> den Pi nicht vom Strom zu nehmen.

### Wenn kein Bild kommt

Meldet das Protokoll `Found 0 GPUs` oder `Unable to create the wlroots backend`,
findet die Anzeige kein Grafikgerät. Erste Prüfung:

```bash
ls /dev/dri/
```

Kommt dort „nicht gefunden", ist der Grafiktreiber nicht geladen. Dafür fehlt in
`/boot/firmware/config.txt` die Zeile `dtoverlay=vc4-kms-v3d`.

**Das repariert das Einrichtungsskript von selbst.** Einmal laufen lassen und
neu starten:

```bash
curl -fsSL https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/pi/install.sh | bash && sudo reboot
```

Es legt vorher eine Sicherungskopie als `config.txt.vor-bar-display` an. Ist die
Datei leer, schreibt es den Standardinhalt von Raspberry Pi OS; fehlt nur die
eine Zeile, hängt es sie an und lässt eure übrigen Einstellungen in Ruhe.
Danach prüft es nach – und spielt die Sicherung zurück, falls etwas schiefging.

Von Hand ginge es so:

```bash
sudo tee /boot/firmware/config.txt > /dev/null <<'ENDE'
# For more options and information see http://rptl.io/configtxt
dtparam=audio=on
camera_auto_detect=1
display_auto_detect=1
auto_initramfs=1
dtoverlay=vc4-kms-v3d
max_framebuffers=2
disable_fw_kms_setup=1
arm_64bit=1
disable_overscan=1
arm_boost=1

[cm4]
otg_mode=1

[cm5]
dtoverlay=dwc2,dr_mode=host

[all]
ENDE
```

Vor dem Neustart nachsehen, ob es angekommen ist – `wc -c /boot/firmware/config.txt`
sollte einige hundert Bytes melden. Dann `sudo reboot`.

> **Vorsicht bei Befehlen mit `>`.** Ein versehentliches Größerzeichen hinter
> einem Befehl leitet die Ausgabe um und **kürzt die genannte Datei auf null**.
> Genau so kann eine `config.txt` leer werden.

### Wieder an den Pi kommen

Läuft die Anzeige im Vollbild, ist der Bildschirm belegt und es gibt keine
Eingabeaufforderung mehr. Zurück kommt man so:

```bash
bar-display-konsole
```

Das hält die Anzeige an und holt die Eingabeaufforderung zurück. Weiter geht es
mit `bar-display-anzeige`. Beides muss man von irgendwo aufrufen können – dafür
gibt es zwei Wege:

- **Strg + Alt + F2** am Pi schaltet auf eine zweite Konsole, dort meldet man
  sich normal an. Die Anzeige läuft dabei weiter.
- **Über das Netzwerk** mit `ssh benutzer@<IP-des-Pi>`. Das ist der bequemere
  Weg, gerade wenn an der Bar weder Tastatur noch Maus hängt.

> **SSH am besten gleich einschalten**, solange man noch bequem drankommt:
> `sudo raspi-config` → *Interface Options → SSH*. Danach erreicht man den Pi
> von jedem Rechner im selben Netz.

Der automatische Login auf `tty1` kommt nach dem Anhalten der Anzeige **nicht
von allein zurück** – die Anzeige beendet ihn beim Start und startet ihn nicht
wieder. `bar-display-konsole` erledigt beides in einem Zug.

Ganz zurück zur Arbeitsfläche geht es mit:

```bash
sudo systemctl set-default graphical.target && sudo reboot
```

Für Timetable, Preise und Durchsagen braucht man das alles nicht – das läuft
über die Bedienseite am Handy.

### Was der Pi leisten muss

| | |
|---|---|
| Getestet gedacht für | Pi 3B mit 1 GB |
| Videos | H.264 in MP4, Hardware-Dekodierung über Chromium |
| Nicht empfohlen | Pi Zero 2 W — 512 MB sind für Chromium zu knapp |

Nützliche Befehle auf dem Pi:

```bash
bar-display-update
```

Das holt den neuen Stand aus dem Repository und startet die Dienste neu. Ändert
sich einmal etwas an den Diensten selbst, muss stattdessen das Einrichtungsskript
noch einmal laufen – das steht dann in den Release-Hinweisen.

```bash
journalctl -u bar-display-kiosk -f
```

### Wenn es ruckelt

**Der Sparmodus zuerst.** Unter *Anzeige → Sparmodus* fällt alles weg, was die
Grafikeinheit des Pi pro Bild erneut beschäftigt: das gekachelte Punktmuster,
sämtliche Schatten, die Maske hinter dem Seitentitel, die Weichzeichner der
Bedienflächen — und statt zu blenden wird hart geschnitten. Die Anzeige wirkt
flacher, läuft dafür deutlich ruhiger.

| Normal | Sparmodus |
|---|---|
| ![Normale Anzeige](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-normal.png) | ![Anzeige im Sparmodus](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-sparmodus.png) |

**Videos auf 720p herunterrechnen.** Ein Pi 3B dekodiert 1080p nur mit
Hardwareunterstützung flüssig, und die greift nicht bei jedem Format.

**Läuft die Dekodierung überhaupt in Hardware?** In Chromium auf dem Pi die
Adresse `chrome://gpu` öffnen und die Zeile *Video Decode* lesen. Steht dort
Software, hilft das Herunterrechnen am meisten.

Das Installationsskript nimmt außerdem folgende Einstellungen vor:

> **Finger weg von `gpu_mem`.** Diese Einstellung stammt aus der Zeit des alten
> Grafiktreibers. Aktuelles Raspberry Pi OS nutzt `vc4-kms-v3d` und verteilt den
> Speicher selbst — mit gesetztem `gpu_mem` kam der Treiber auf einem Pi 3B gar
> nicht mehr hoch, `/dev/dri` verschwand und die Anzeige fand kein Grafikgerät.
> Das Skript entfernt die Zeile deshalb, falls sie vorhanden ist. Steht sie noch
> bei euch drin:
>
> ```bash
> sudo sed -i '/^gpu_mem=/d' /boot/firmware/config.txt && sudo reboot
> ```

- **Chromium sparsam gestartet** — ein Renderprozess, Sparmodus für schwache
  Geräte, kein Crash-Reporter, kein Komponenten-Update, kein Hintergrundfunk.
- **Zwischenspeicher im RAM** statt auf der SD-Karte. Die Karte ist im
  Dauerbetrieb das schwächste Glied; je weniger darauf geschrieben wird, desto
  länger hält sie. Aus demselben Grund landen auch die Protokolle im RAM.
- **WLAN-Stromsparen aus.** Sonst verzögert der Treiber die Push-Verbindung zur
  Bedienseite, und Durchsagen vom Handy kämen mit Verspätung an.

### Ehrlicher Hinweis

Der Dienst, die Anzeige im Browser, die Bedienseite und das Live-Nachladen sind
geprüft — allerdings auf einem PC, nicht auf einem Pi. Ob 1080p auf einem Pi 3B
wirklich flüssig läuft und ob der Speicher reicht, lässt sich nur am Gerät
feststellen. Wenn es klemmt, sind das die wahrscheinlichsten Stellschrauben:
Videos auf 720p herunterrechnen und den Sparmodus einschalten. Auch die
Chromium-Startoptionen und `gpu_mem` sind nach bestem Wissen gesetzt, aber nicht
am Gerät nachgemessen — ob die Videodekodierung wirklich in Hardware läuft,
sieht nur jemand vor dem Pi über `chrome://gpu`.
