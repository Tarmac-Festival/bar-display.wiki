# Die Einstellungen

Das Einstellungsfenster hat sechs Reiter. Am Handy (Raspberry Pi) sind es dieselben,
nur untereinander statt nebeneinander — siehe [[Raspberry Pi]].

Die Reiter stehen nach Häufigkeit: **Durchsage, Timetable, Karte,
Videos, Anzeige, System.** Vorn steht, was jeden Abend angefasst wird; hinten,
was einmal beim Aufbau eingestellt wird. Beim Öffnen ist *Durchsage* aktiv —
am Rechner wie am Handy.

### Durchsage

![Einstellungen Durchsage](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-durchsage.png)

Der erste Reiter — dafür kommt man meistens her.
Text eintippen, **Jetzt anzeigen** — der Balken steht binnen einer Sekunde auf
allen Bildschirmen, die an derselben Konfiguration hängen. **Ausblenden** nimmt
ihn wieder weg. Beide Knöpfe speichern sofort, ohne den Speichern-Knopf oben.

Optional blendet sich die Durchsage nach 5, 15, 30 oder 60 Minuten von allein
aus — praktisch für „Letzte Runde", damit niemand daran denken muss.

Im Browserbetrieb steht auf demselben Reiter eine **Vorschau**: so sehen
Timetable und Preise gerade aus, ohne zum Bildschirm zu laufen. Videos werden
darin weggelassen, damit die Vorschau den Pi nicht zusätzlich belastet.

Darunter liegen die **geplanten Durchsagen**.

![Geplante Durchsagen](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-durchsage-plan.png)

Pro Eintrag: Text, Wochentage, Von–Bis, Darstellung und zwei Haken.

- **aktiv** schaltet einen Eintrag vorübergehend ab, ohne ihn zu löschen.
- **{zeit} einfügen** setzt den Platzhalter dort ein, wo der Cursor gerade steht.
- **Countdown mitlaufen lassen** bestimmt, ob die Uhr überhaupt zählt.
- Die Pfeile rechts ändern die Reihenfolge — bei gleichzeitig passenden Plänen
  gewinnt der oberste.
- Neben *aktiv* steht in Klartext, was der Eintrag gerade tut: „läuft gerade –
  noch 10:54", „Sa+So 08:00-09:30", „abgeschaltet" oder ein roter Hinweis, wenn
  Text oder Wochentag fehlen und deshalb nie etwas erscheinen würde.

**Vorlage „Bar schließt"** legt einen fertigen Eintrag mit Countdown an, bei dem
nur noch die Uhrzeiten anzupassen sind.

### Videos

![Einstellungen Videos](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-videos.png)

Hier steht die Schleife. Die Reihenfolge in der Liste ist die Reihenfolge auf dem
Bildschirm, verschieben geht mit den Pfeilen links.

- **+ Videos & Bilder hinzufügen** kopiert die Dateien in den Medien-Ordner des
  Programms. Die Originale können danach weg.
- Das **Häkchen** schaltet einen Beitrag vorübergehend ab, ohne ihn zu löschen.
- **immer laufen lassen** / **nur zu bestimmten Zeiten**: Bei der zweiten Wahl erscheint
  ein Zeitfenster mit Wochentagen und Uhrzeiten. Mehrere Fenster pro Beitrag sind möglich,
  die Schnellwahl *Mo-Fr*, *Fr-So* und *alle* spart Klicks.
- Bei Bildern erscheint zusätzlich ein Feld **Standzeit** in Sekunden. Bleibt es leer,
  gilt die globale Vorgabe aus dem Reiter *Anzeige*.
- Das Fähnchen rechts zeigt live an, ob der Beitrag gerade läuft, pausiert oder
  deaktiviert ist – inklusive der Zeitfenster im Klartext.
- **Clips prüfen & umwandeln** testet alle Videos und bietet an, nicht abspielbare
  Formate nach MP4 umzurechnen. Der Knopf gibt es nur am Rechner mit der Anzeige:
  ob ein Clip läuft, kann nur das Gerät beantworten, das ihn zeigen soll — nicht
  der Browser eines Handys nebenan.

### Wie oft die Info-Slides kommen

Timetable, Karte und Lichteffekte laufen zwischen den Beiträgen mit; wie oft,
steht im jeweiligen Reiter unter *Wie oft und wie lange*. Neben der Zahl steht
die **Einheit** — jede Seite entscheidet für sich:

| Einheit | Wann die Seite kommt |
|---|---|
| **Beiträgen** | Nach so vielen Beiträgen. Bilder zählen mit. |
| **Minuten** | Sobald die Zeit seit dem letzten Mal um ist. Der laufende Beitrag läuft noch zu Ende. |

Nach Beiträgen zu zählen ist schwer einzuschätzen, wenn ein Clip acht Sekunden
und der nächste zwei Minuten läuft — dann sind Minuten das ehrlichere Maß. Bei
30-Sekunden-Beiträgen und „alle 2 Minuten" kommt die Seite nach je vier
Beiträgen; die Runde selbst gerät dabei nicht durcheinander, die Beiträge laufen
in ihrer Reihenfolge weiter.

Sind zwei Seiten gleichzeitig fällig, kommt die dran, die länger gewartet hat —
sonst würde eine häufige Seite die seltene dauerhaft verdrängen.

Beim Zählen nach Beiträgen läuft der Zähler über die Runden hinweg weiter —
sonst käme „nach je 5 Beiträgen" bei drei Beiträgen nie.

Sind es **weniger Beiträge als die eingestellte Zahl**, lässt sich die Häufigkeit
nicht wörtlich einhalten: bei zwei Bildern und „nach je 3" müsste ein Bild ein
zweites Mal laufen, bevor der Timetable kommt. Genau so sah es auch aus —
dieselben zwei Bilder immer wieder, dazwischen viel zu selten eine Information.
Deshalb wird die Häufigkeit auf die Zahl der vorhandenen Beiträge gedeckelt:

| Beiträge | Einstellung | Was läuft |
|---|---|---|
| 2 | nach je 3 | Bild 1 · Bild 2 · **Timetable** · Bild 1 · Bild 2 · **Timetable** … |
| 1 | nach je 5 | Bild · **Timetable** · Bild · **Timetable** … |
| 6 | nach je 3 | Bild 1–3 · **Timetable** · Bild 4–6 · **Timetable** … |

Jeder Beitrag läuft also einmal, danach kommt die Information — kein Beitrag
wird wiederholt, nur damit die Rechnung aufgeht.

### Timetable

![Einstellungen Timetable](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-timetable.png)

Eine Zeile pro Act: Datum, Von, Bis, Name und ein optionaler Zusatz.

**Datum und Uhrzeit lassen sich tippen.** Die eingebauten Felder von Windows,
Linux und macOS verhalten sich dabei unterschiedlich – mal nimmt man Eingaben
an, mal geht nur die Auswahl auf. Deshalb steht überall ein normales Textfeld,
und der kleine Knopf daneben öffnet weiterhin Kalender bzw. Uhr.

Beim Tippen ist das Feld großzügig; geschrieben wird immer sauber:

| Getippt | Wird zu |
|---|---|
| `3.10.26`, `03.10.2026`, `3/10/2026`, `031026`, `2026-10-03` | 03.10.2026 |
| `9`, `900`, `9:00`, `9.00` | 09:00 |
| `2130`, `21:30`, `21.30` | 21:30 |
| `7:5` | 07:05 |

Ausgewertet wird beim Verlassen des Feldes oder mit **Enter** – während des
Tippens springt nichts um. Steht etwas Unbrauchbares drin, färbt sich das Feld
rot und der bisherige Wert bleibt stehen; **Esc** stellt ihn wieder her.

Das gilt überall gleich: Timetable, Zeitfenster der Clips, geplante Durchsagen
und Ruhezeit. Der gerade laufende
Act ist in der Tabelle farbig hinterlegt, vergangene sind ausgegraut.

- **Wie oft und wie lange**: nach wie vielen **Beiträgen oder Minuten** der
  Timetable erscheint, wie lange er stehen bleibt und wie viele kommende Acts er
  zeigt. `0` schaltet ihn ganz ab — siehe
  [Wie oft die Info-Slides kommen](#wie-oft-die-info-slides-kommen).
- **+ Act hinzufügen** setzt die Startzeit automatisch auf das Ende des vorigen
  Acts — über Mitternacht hinweg springt dabei auch das Datum mit.
- **Foto**: Klick auf *+ Foto* wählt ein Bild, Klick auf die Miniatur tauscht es,
  das rote × entfernt es.
- **Ausschnitt**: der kleine Knopf unten rechts auf der Miniatur öffnet die
  Ausschnittwahl — siehe unten.
- **Starke Lichteffekte**: darunter die eigene Liste — Datum, Von, Bis und eine
  Bemerkung. Eine Zeile ohne Endzeit wird rot umrandet, weil sie auf der Anzeige
  nicht erscheint. Siehe [[Starke Lichteffekte|Die-Anzeige]].
- **Nach Zeit sortieren** bringt die Liste in die richtige Reihenfolge.
- **Vergangene löschen** räumt nach dem Festival auf.
- **Unbenutzte Fotos aufräumen** löscht Bilder, die nirgends mehr vorkommen —
  weder bei einem Act noch bei einer Position auf der Karte, einer Gruppen-
  Hervorhebung oder dem Spezialshot.
- **Timetable weitergeben / übernehmen**: siehe [[Mehrere Bars ausstatten]].

Endet ein Act nach Mitternacht, einfach `23:00` bis `01:30` eintragen – das Programm
erkennt den Tageswechsel selbst.

#### Bildausschnitt wählen

Die Anzeige beschneidet Act-Fotos auf eine quadratische, organisch geformte Fläche.
Ohne Zutun sitzt der Ausschnitt mittig – bei einem Hochformat trifft das gern den
Bauch statt des Gesichts:

| mittig (Standard) | selbst gewählt |
|---|---|
| ![Foto mittig beschnitten](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/foto-mittig.png) | ![Foto mit gewähltem Ausschnitt](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/foto-ausschnitt.png) |

Der Knopf unten rechts auf der Miniatur öffnet dafür ein Fenster:

![Ausschnitt wählen](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-ausschnitt.png)

- **Bild verschieben**, bis der richtige Teil im Fenster steht — mit der Maus
  ziehen, am Handy mit dem Finger.
- **Vergrößern** holt einen kleineren Ausschnitt heran, bis zum Vierfachen.
- **Zurücksetzen** stellt wieder auf mittig.

Das Fenster hat dieselbe Form und denselben Zuschnitt wie die Anzeige — was dort
steht, steht später auch auf dem Bildschirm. Der Ausschnitt gehört zum Act, nicht
zur Bilddatei: dasselbe Foto kann bei zwei Acts unterschiedlich sitzen, und beim
*Timetable weitergeben* wandert er mit.

### Karte

![Einstellungen Preise](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-preise.png)

Gruppen wie *Bier*, *Longdrinks* oder *Vom Grill*, darin je eine Position pro Zeile.
Die Größe darf leer bleiben, die Reihenfolge der Gruppen lässt sich mit den Pfeilen
ändern.

**Jede Gruppe entscheidet selbst, wie sie aussieht** — der Umschalter steht neben
dem Gruppennamen:

| Darstellung | Wofür |
|---|---|
| **Kompakt** (Name … Preis) | Getränkekarte. Zwanzig Positionen passen nebeneinander. |
| **Mit Foto und Beschreibung** | Essenstand. Foto links, daneben Name, Beschreibung und Preis. |

Beides geht auf derselben Seite: oben die Getränke kompakt, daneben die Speisen mit
Foto. Ein reiner Essenstand stellt einfach alle Gruppen um.

![Karte mit Getränken und Speisen](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-speisekarte.png)

Die Fotos liegen im selben Ordner wie die Act-Fotos und werden genauso behandelt:
quadratisch beschnitten, mit demselben Ausschnitt-Editor, vom Handy hochladbar.

**Gibt es nur eine Gruppe**, gehört ihr der ganze Bildschirm: sie läuft über die
volle Breite und wird deutlich größer gesetzt — wie der Spezialshot, der aus
demselben Grund groß ist. Genau der Fall für einen Stand, der nur eine Karte hat.

![Eine einzige Gruppe](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-speisekarte-einzeln.png)

**Etwas hervorheben** kann jede Gruppe für sich — *Shot des Abends* bei den
Getränken, *Tagesgericht* beim Essen, beides gleichzeitig. Überschrift, Name,
Größe, Preis, Beschreibung und optional ein Foto. Eine Gruppe, in der nur das
Hervorgehobene steht, erscheint trotzdem; am Essenstand ist das manchmal alles,
was dransteht.

> Der **Spezialshot** ganz unten auf der Seite gibt es weiterhin und er bleibt
> unverändert: ein Band über die volle Breite, für die ganze Seite. Die neuen
> Hervorhebungen stehen dagegen jeweils in ihrer Gruppe. Wer beides gleichzeitig
> nutzt, hat zwei Blickfänge auf einer Seite — meist ist eines genug.

Oben steht **Wie oft und wie lange**: nach wie vielen Beiträgen die Preisliste
erscheint und wie lange sie stehen bleibt. `0` schaltet sie ab. Es gilt dasselbe
wie beim Timetable — siehe
[Wie oft die Info-Slides kommen](#wie-oft-die-info-slides-kommen).

Ganz unten steht die Karte **Spezialshot**. Einmal den Haken setzen, dann Überschrift,
Name, Größe, Preis und Beschreibung eintragen – fertig. Ohne Haken erscheint das Band
gar nicht. Die Überschrift ist frei wählbar, also auch *AKTION*, *HAPPY HOUR* oder was
sonst passt.

### Anzeige

![Einstellungen Anzeige](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-anzeige.png)

- **Logo**: Zwei Logos sind mitgeliefert und mit einem Klick wählbar – das
  **L300-Zeichen** und der **TARMAC-Schriftzug**. Beim Wechsel stellt sich die
  Höhe passend mit ein: der Schriftzug ist mit 7,8:1 sehr breit und braucht eine
  kleinere Zahl als das kompakte Zeichen. Daneben lässt sich ein eigenes Logo
  hochladen oder das Logo ganz abschalten.

  ![Logo-Auswahl](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-logo.png)

  | L300-Zeichen | TARMAC-Schriftzug |
  |---|---|
  | ![Anzeige mit L300-Logo](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/logo-l300.png) | ![Anzeige mit dem Schriftzug](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/logo-wortmarke.png) |

  Die Höhe ist in Prozent der Bildschirmhöhe angegeben. Sehr breite Logos werden
  zusätzlich in der Breite gedeckelt, damit sie die Kopfzeile nicht sprengen.
- **Beschriftung**: der **Floor- oder Bar-Name** oben links, eine zweite Zeile
  darunter (Betreiber, Ort oder Motto) und die Überschriften der Info-Seiten.
  Lässt man den Namen leer, steht dort nur das Logo.
- **Übergänge**: die Liste zum Anhaken, die Reihenfolge und die beiden Dauern —
  siehe [[Übergänge|Die-Anzeige]].
- **Farben, Form & Schrift**: Fläche hinter dem Seitentitel (Blob, Balken oder
  ohne), Hintergrundmuster, Hintergrund-, Akzent- und Signalfarbe, zwei
  Voreinstellungen, optional eine eigene Schriftdatei.
> **Umgezogen:** *Anzeige drehen*, *Sparmodus* und *Ruhezeit* stehen jetzt unter
> **System**. Das sind Einstellungen, die man einmal beim Aufbau macht und nie
> wieder — sie standen zwischen Logo und Farben nur im Weg. Der Reiter *Anzeige*
> ist damit das, was sein Name sagt: wie die Anzeige aussieht.

Unter **System** dazugekommen:

- **Sparmodus**: schaltet Hintergrundmuster, Schatten, die Form hinter dem
  Seitentitel und alle Blenden ab und schneidet hart. Für den Raspberry Pi
  gedacht. Die übrigen Einstellungen bleiben gespeichert — der Schalter
  überstimmt sie nur, solange er gesetzt ist.
- **Anzeige drehen**: 90, 180 oder 270 Grad. Gedacht für senkrecht montierte
  Bildschirme — der Fernseher wird gedreht aufgehängt, die Anzeige dreht mit.
  Wirkt sofort und gilt auf jedem System gleich, auch auf dem Raspberry Pi,
  wo die Drehung über das Betriebssystem umständlich ist.
- **Ruhezeit**: Von–Bis, außerhalb dessen bleibt der Bildschirm schwarz. Über
  Mitternacht hinweg funktioniert es wie bei den Clips, also auch 04:00 bis 14:00
  für eine Bar, die nachts läuft. Unbrauchbare Zeiten schalten die Ruhezeit ab,
  statt den Bildschirm dauerhaft schwarz zu lassen.
- **QR-Code**: Haken setzen, Adresse und Beschriftung eintragen — dann erscheint
  unten links auf dem Timetable ein Code. Ohne Haken bleiben die Felder ausgegraut
  und gespeichert, es erscheint aber nichts.

### System

![Einstellungen System](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-system.png)

- **Automatisch mit Windows starten**
- **PIN** für die Einstellungen (nur Ziffern, leer = kein Schutz). Sie schützt
  zweierlei: das Einstellungsfenster am Bildschirm und die Bedienseite im
  Netzwerk — siehe [[Raspberry Pi|Raspberry-Pi]].
- **Bedienung vom Handy**: Adresse, QR-Code, Port und der Startbildhinweis –
  siehe [[Bedienung vom Handy|Bedienung-vom-Handy]].
- **Uhrzeit**: Datum, Uhrzeit und ob sie aus dem Netz abgeglichen ist. Unter
  Windows und macOS steht dort nur die Zeit — diese Systeme haben eine
  Hardware-Uhr und halten sie selbst in Ordnung. Auf einem Raspberry Pi ist das
  die wichtigste Zeile im ganzen Fenster.
- **Bildschirm**: auf welchem Monitor die Anzeige läuft. *Bildschirme nummerieren*
  blendet kurz eine große Ziffer auf jedem Schirm ein, damit die Zuordnung klar ist.
  Wird der gewählte Monitor abgezogen oder ausgeschaltet, wandert die Anzeige auf
  den Hauptbildschirm — die Einstellung bleibt aber stehen und springt zurück,
  sobald er wieder da ist. Die Einstellungsseite sagt in dem Fall, dass gerade
  eingesprungen wird.
- **Konfiguration sichern / laden** als JSON-Datei
- **Programm beenden**
