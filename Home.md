# Bar Display

Anzeigeprogramm für die Bildschirme an den Bars des Tarmac Festivals. Werbeclips laufen
in einer Endlosschleife, dazwischen erscheinen der aktuelle Timetable und die
Getränkepreise im Festival-Design.

![Timetable-Anzeige](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-timetable.png)

## Schnellstart

1. Programm von der [Releases-Seite](https://github.com/Tarmac-Festival/bar-display/releases/latest)
   herunterladen und starten — es geht sofort im Vollbild auf.
2. **ESC** drücken. Das Einstellungsfenster öffnet sich.
3. Unter *System* den Autostart einschalten, unter *Videos* die Clips einlesen,
   unter *Timetable* und *Getränkepreise* den Rest pflegen.
4. **Speichern.** Die Anzeige übernimmt alles sofort.

Ausführlich: [[Installieren]] · [[Bedienung]]

## Was das Programm kann

- **Endlosschleife** aus Videos und Standbildern, startet sofort im Vollbild, immer stumm.
- **Zeitsteuerung pro Beitrag** – „immer" oder beliebig viele Zeitfenster wie
  *Fr + Sa, 20:00–02:00*. Fenster über Mitternacht funktionieren.
- **Timetable** mit Datum, Uhrzeit, Act und optionalem Foto. Die Anzeige hebt den
  laufenden Act hervor und zeigt darunter die nächsten. Vergangenes verschwindet von selbst.
- **Zeiten für starke Lichteffekte** — eigene Liste mit Warnzeichen im Timetable
  und optionaler Übersichtsseite fürs ganze Wochenende.
- **Bildausschnitt wählbar** — pro Act festlegen, welcher Teil des Fotos zu sehen
  ist. Kein abgeschnittener Kopf mehr bei Hochformat-Bildern.
- **Datum und Uhrzeit tippen statt klicken** — `3.10.26`, `031026` oder
  `2026-10-03` führen zum selben Ergebnis. Die Auswahl gibt es weiterhin,
  über den Knopf daneben.
- **Getränke und Speisen** in Gruppen. Jede Gruppe entscheidet selbst, wie sie
  aussieht: kompakt mit Punktlinie, oder mit Foto und Beschreibung für einen
  Essenstand. Pro Gruppe lässt sich etwas hervorheben.
- **Spezialshot** – ein hervorgehobenes Band über die volle Breite unter den
  Preisspalten, mit eigener Überschrift, Preis und Beschreibungstext.
- **Häufigkeit einstellbar** – z. B. Timetable nach je 3 Beiträgen, Preise nach je 5.
- **Festival-Design** in Purpur, Neongrün und Signalorange, mit Josefin Sans.
  Farben, Titel, Muster und Titelfläche sind einstellbar.
- **Zwei Logos liegen bei** – das L300-Zeichen und der TARMAC-Schriftzug –
  und ein eigenes lässt sich jederzeit hochladen.
- **Übergänge**: zehn Varianten. Einer angehakt heißt immer der; mehrere
  angehakt heißt, sie wechseln sich ab – zufällig gemischt oder der Reihe nach.
- **Zweiter Monitor** – die Anzeige kann auf einem eigenen Bildschirm laufen, während
  die Einstellungen auf dem Hauptbildschirm geöffnet bleiben.
- **Jedes Bildschirmformat** – 16:9, 16:10, 4:3, Ultrawide und Hochformat.
- **Robust im Dauerbetrieb** – defekte Dateien werden übersprungen, hängende Wiedergabe
  wird erkannt, nicht abspielbare Videoformate lassen sich automatisch umwandeln.
- **Anzeige drehbar** — 90, 180 oder 270 Grad, direkt im Programm. Für hochkant
  montierte Bildschirme, ohne am Betriebssystem etwas einzustellen.
- **Durchsage** — ein Balken über die ganze Breite, vom Handy in Sekunden
  eingeblendet. Legt sich über alles, auch über laufende Videos, und blendet
  sich auf Wunsch nach 5 bis 60 Minuten von allein wieder aus.
- **Geplante Durchsagen** — Wochentage und Zeitfenster wie bei den Videos, also
  z. B. *Fr + Sa, 01:40–02:00*. Erscheinen und verschwinden von allein, jeden
  Festivaltag aufs Neue.
- **Countdown im Balken** — mit `{zeit}` im Text läuft eine Uhr mit, die
  sekundengenau auf das Ende des Fensters herunterzählt: „Letzte Runde – die Bar
  schließt in 11:30"
- **Laufschrift** — der Text zieht von rechts nach links durch wie bei einem
  Nachrichtensender, in drei Geschwindigkeiten. Damit passt auch ein längerer
  Satz auf den Balken.
- **Ruhezeit** — außerhalb der Öffnungszeiten bleibt der Bildschirm schwarz und
  die Schleife steht still. Schont das Gerät und spart Strom.
- **QR-Code** auf dem Timetable, der auf eure Festivalseite zeigt – abschaltbar,
  ohne dass die Adresse verloren geht.
- **Uhrzeit aus dem Netz** — der Raspberry Pi stellt seine Uhr gegen einen
  Zeitserver. Klappt das nicht, sagt das Programm Bescheid, statt stillschweigend
  mit der falschen Zeit zu arbeiten.
- **Sparmodus** für schwache Geräte — ein Schalter statt drei Einstellungen.
- **Bedienung vom Handy auf jedem System** — Windows, Linux, macOS und
  Raspberry Pi bieten dieselbe Bedienseite im Netzwerk an. Die Adresse steht
  unter *System* und erscheint beim Start eine Minute lang auf der Anzeige.
- **Dateien vom Handy** — Clips, Fotos, Logo und Schrift lassen sich direkt über
  die Bedienseite hochladen, ohne Rechner.
- **PIN für die Bedienseite** — im Netzwerk darf nur ändern, wer sie kennt.

## Wo geht es weiter

| Seite | Inhalt |
|---|---|
| [[Installieren]] | Windows, Linux, macOS, erste Einrichtung |
| [[Bedienung]] | Tasten, PIN, Notausgänge |
| [[Die Anzeige]] | Timetable, Preise, Durchsage, Übergänge, Drehung |
| [[Die Einstellungen]] | jeder Reiter im Detail |
| [[Mehrere Bars ausstatten]] | einmal einrichten, überall ausrollen |
| [[Raspberry Pi]] | Anzeige auf einem Pi 3B, Bedienung vom Handy |
| [[Formate und Dateien]] | unterstützte Formate, wo die Daten liegen |
| [[Wenn etwas klemmt]] | Fehlertabelle |
| [[Für Entwickler|Fuer-Entwickler]] | bauen, testen, Releases |
