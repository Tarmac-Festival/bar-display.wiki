# Die Anzeige

### Timetable

Der gerade laufende Act steht als **JETZT**-Karte oben, mit großem Foto, Zeitspanne und
Zusatz wie „Live" oder „DJ-Set". Darunter folgen die nächsten Acts mit Miniaturfoto und
der Angabe HEUTE / MORGEN / Wochentag. Die Anzeige aktualisiert sich im laufenden Betrieb,
ohne dass jemand etwas anfassen muss.

![Timetable-Anzeige](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-timetable.png)

### Getränke und Speisen

Die Gruppen stehen nebeneinander, die Anzahl der Spalten richtet sich nach dem Platz.
Passt die Karte nicht auf den Bildschirm, verkleinert sich die Schrift automatisch,
bis alles zu sehen ist – abgeschnitten wird nie.

Darunter liegt optional der **Spezialshot**: ein Band über die volle Breite in der
Signalfarbe, mit Überschrift, Name, Preis und einem Beschreibungstext. Gedacht für den
Shot des Abends oder eine Aktion, die nicht in der normalen Karte untergehen soll.

![Preis-Anzeige](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-preise.png)

### Standbilder

Plakate laufen gleichberechtigt mit den Videos in der Schleife, formatfüllend und mit
eigener Standzeit.

![Standbild in der Schleife](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-standbild.png)

### Durchsage

Ein Balken am unteren Bildrand, über alles gelegt — auch über ein laufendes Video.
Es gibt ihn auf zwei Wegen:

**Von Hand**, wenn gerade etwas ansteht. Text eintippen, *Jetzt anzeigen* — der
Balken steht binnen einer Sekunde auf jedem Bildschirm, der an derselben
Konfiguration hängt, und blendet sich auf Wunsch nach 5 bis 60 Minuten von allein
wieder aus.

**Nach Plan**, für alles, was sich jeden Abend wiederholt. Wochentage und
Zeitfenster wie bei den Videos, auch über Mitternacht hinweg. Der Balken erscheint
und verschwindet von allein; niemand muss daran denken.

![Durchsage mit Countdown über einem laufenden Clip](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-durchsage.png)

#### Darstellung

Zwei Möglichkeiten, für jede Durchsage einzeln einstellbar:

| Darstellung | Wann |
|---|---|
| **steht fest** | Kurze Ansagen. Der Text steht ruhig da und ist im Vorbeigehen zu erfassen |
| **läuft von rechts nach links** | Längere Texte. Zieht durch wie bei einem Nachrichtensender |

![Laufschrift über einem Clip](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-lauftext.png)

Die Laufschrift beginnt rechts außerhalb des Bildes, zieht über die volle
Breite durch und verschwindet links wieder – danach fängt sie von vorn an. Das
Tempo gibt es in **langsam**, **normal** und **schnell** – gerechnet in
Bildschirmbreiten pro Sekunde, damit dieselbe Einstellung auf einem großen
Fernseher und auf einem kleinen Bildschirm gleich schnell wirkt. Ein längerer
Text braucht entsprechend länger, statt schneller durchzuhuschen.

Ein Countdown läuft dabei ganz normal mit.

#### Countdown

Steht `{zeit}` im Text, läuft an dieser Stelle eine Uhr mit, die sekundengenau auf
das **Ende des Zeitfensters** herunterzählt. Aus

    Letzte Runde – die Bar schließt in {zeit}

bei einem Fenster von 01:40 bis 02:00 wird also um 01:48:30 auf dem Bildschirm

    Letzte Runde – die Bar schließt in 11:30

Bei null verschwindet der Balken — das Fensterende ist zugleich das Ende der
Anzeige. Über einer Stunde steht dort `1:05:00`, darunter `mm:ss`. Die Ziffern
haben feste Breite, damit der Text bei jedem Sekundenwechsel ruhig stehen bleibt.

Wer den Platzhalter vergisst, verliert nichts: die Zeit hängt sich dann hinten an
den Text. Wer gar keinen Countdown will, nimmt in der jeweiligen Durchsage den
Haken *Countdown mitlaufen lassen* weg — der Platzhalter fällt dann aus dem Text.

Eine von Hand ausgelöste Durchsage hat immer Vorrang vor dem Plan. Passen mehrere
Pläne gleichzeitig, gilt der oberste in der Liste.

### QR-Code

Unten links auf dem Timetable kann ein QR-Code mit Beschriftung stehen — z. B. auf
die Festivalseite oder auf das ausführliche Line-up. Umlaute in der Adresse sind kein
Problem.

Der Code ist **optional**: unter *Anzeige → Beschriftung* gibt es den Haken
**QR-Code auf dem Timetable anzeigen**. Ohne Haken bleibt der Timetable frei, Adresse
und Beschriftung bleiben aber gespeichert — praktisch, wenn eine Bar den Code haben
will und die nächste nicht, oder wenn er nur an einzelnen Tagen erscheinen soll.
Ohne Adresse erscheint ebenfalls kein Code.

### Ruhezeit

Außerhalb der eingestellten Öffnungszeit bleibt der Bildschirm schwarz und die
Schleife steht still — das schont Gerät und Strom. Bewegt jemand die Maus,
erscheint kurz ein Hinweis, dass das Programm läuft und nur schläft; über die
Einstellungen kommt man weiterhin ganz normal rein.

### Gedrehte Anzeige

Für senkrecht aufgehängte Fernseher lässt sich die ganze Anzeige um 90, 180 oder
270 Grad drehen, samt Übergängen und PIN-Feld. Am Betriebssystem muss dafür nichts
eingestellt werden — praktisch besonders am Raspberry Pi.

![Timetable auf einem hochkant montierten Bildschirm](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-drehung.png)

### Wenn die Uhr nicht steht

Läuft die Systemuhr nicht gegen einen Zeitserver, färbt sich die Uhrzeit unten
rechts orange und bekommt ein Warndreieck. Absichtlich klein — Gäste sollen keine
Fehlermeldung sehen, das Barpersonal aber merken, dass etwas nicht stimmt. Im
Klartext steht es unter *System → Uhrzeit*.

![Anzeige mit Hinweis auf die ungestellte Uhr](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-uhr-warnung.png)

Warum das wichtig ist: **Timetable, Zeitfenster der Clips, Ruhezeit und geplante
Durchsagen hängen alle an der Systemuhr.** Ein Raspberry Pi hat keine
batteriegepufferte Uhr und startet ohne Netz mit der Zeit des letzten
Herunterfahrens — das sieht völlig plausibel aus und ist trotzdem falsch. Mehr
dazu unter [[Raspberry Pi|Raspberry-Pi]].

### Starke Lichteffekte

Stroboskop, Blitzer und harte Strahlenoptik sind für Menschen mit
Photosensibilität kein Deko-Detail, sondern ein Grund, den Raum zu verlassen.
Deshalb gilt hier eine andere Messlatte als beim übrigen Programm: **eine
ungefähre Angabe ist schlechter als gar keine.**

Die Zeiten stehen in einer eigenen Liste unter *Timetable → Starke
Lichteffekte* — nicht am Act. Eine Lichtphase fängt mitten in einem Set an,
läuft über zwei Acts hinweg oder liegt in einer Pause; wer sich darauf verlässt,
muss die echte Zeitspanne sehen und nicht die des DJs, der zufällig gerade
spielt. **Ein Eintrag ohne Endzeit wird nicht angezeigt.**

Auf dem Timetable bekommt das eine **eigene Spalte am rechten Rand**, mit dem
Warnzeichen als Reiter darüber. Der Balken darin sitzt genau dort, wo die Phase
innerhalb des Sets liegt: fängt das Licht mitten im Set an, fängt auch der
Balken mittendrin an. Beschriftet wird er mit seiner eigenen Zeitspanne.

![Lichteffekte im Timetable](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-lichteffekte-timetable.png)

Läuft eine Phase über zwei Acts hinweg, läuft der Balken durch — rund
abgeschlossen wird er nur da, wo sie wirklich anfängt und aufhört. Und eine
Phase, zu der gar kein Act danebensteht (in einer Pause etwa), erscheint als
Zeile **Außerdem starke Lichteffekte** unter der Liste; sie fällt nicht unter
den Tisch, nur weil die Spalte sie nicht aufnehmen kann.

Läuft gerade eine, steht sie als Balken über der Liste — nicht in einer
Tabellenzeile, aus der man sie erst heraussuchen müsste.

![Laufende Lichtphase](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-lichteffekte-jetzt.png)

Optional läuft eine **eigene Seite fürs ganze Wochenende** in der Schleife mit.
Sie ist ab Werk aus; einschalten über *Zeigen nach je… Beiträgen* im selben
Reiter. Vergangenes fällt von selbst heraus.

Sortiert wird **nach Nächten, nicht nach Kalendertagen** — genau wie in den
Ablaufplänen der Lichtcrew. Alles vor 6 Uhr zählt noch zum Vorabend: eine Phase
um 03:00 steht unter der Freitagnacht, nicht unter Samstag. Sonst würde eine
Nacht auf zwei Spalten zerrissen. Die laufende Nacht heißt **HEUTE NACHT**, die
folgenden **NACHT AUF SAMSTAG** und so weiter, mit dem Datumspaar klein
darunter.

![Übersicht der Lichteffekte](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-lichteffekte.png)

Das Warnzeichen sitzt überall auf einer weißen Plakette. Die gelieferte Grafik
ist für hellen Grund gezeichnet — schwarzes Dreieck, schwarzer Scheinwerfer —
und wäre auf dem dunklen Hintergrund der Anzeige kaum zu sehen. Eine Warnung,
die niemand liest, ist keine.

Der Knopf **Doku öffnen** oben rechts führt zu einem hinterlegten Dokument, in
dem die Crew nachschlagen kann. Die Adresse steht in denselben Einstellungen;
am Rechner geht der Systembrowser auf, am Handy ein neuer Tab.

### Übergänge

Unter *Anzeige → Übergänge* steht **eine Liste zum Anhaken** — zehn Varianten:

| Übergang | Beschreibung |
|---|---|
| Weiche Überblendung | Beitrag blendet in den nächsten über (Standard) |
| Harter Schnitt | Ohne Überblendung |
| Kurz auf Schwarz | Das Bild geht kurz auf Schwarz, wie im Kino zwischen zwei Szenen |
| Heranziehen | Das neue Bild kommt leicht vergrößert herein und setzt sich |
| Zurückweichen | Das alte Bild wird kleiner und gibt das neue frei |
| Schub zur Seite | Das neue Bild schiebt das alte seitlich hinaus |
| Schub nach oben | Dasselbe nach oben |
| Kreisblende | Das neue Bild öffnet sich als wachsender Kreis |
| Blob-Wisch | Eine organische Form fährt mit dem Logo durchs Bild |
| Logo-Blende | Eine Fläche mit dem Logo zieht auf und wieder weg |

Ohne hinterlegtes Logo erscheint bei beiden Logo-Varianten der Bar-Name.

| Logo-Blende | Blob-Wisch |
|---|---|
| ![Logo-Blende](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/uebergang-logo.png) | ![Blob-Wisch](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/uebergang-wisch.png) |

#### Einer oder mehrere

**Einer angehakt**: der kommt immer. **Mehrere angehakt**: sie wechseln sich ab.
Mehr gibt es nicht einzustellen — es gibt kein zusätzliches Klappmenü, in dem
man erst „abwechselnd" finden müsste.

Darunter steht, in welcher **Reihenfolge**:

| | |
|---|---|
| **Zufällig gemischt** (Standard) | Lebendiger. Die angehakten kommen gemischt in einen Beutel und werden daraus gezogen; ist er leer, wird neu gemischt. |
| **Der Reihe nach** | Genau die Reihenfolge der Liste, immer wieder. Vorhersagbar — praktisch beim Einrichten. |

Beim Mischen gilt: jeder Übergang kommt **gleich oft** dran, nicht zufällig mal
häufiger, und **nie zweimal hintereinander derselbe** — auch nicht beim Übergang
von einem Beutel zum nächsten.

Mindestens ein Häkchen muss stehen bleiben; sonst gäbe es keinen Wechsel mehr.

Der **Sparmodus** überstimmt die Auswahl: auf schwacher Hardware wird hart
geschnitten, egal was angehakt ist. Blenden sind auf einem Raspberry Pi der
teuerste Teil der ganzen Anzeige.

Wie sich das alles einstellen lässt, steht unter [[Die Einstellungen]].
