# Bedienung vom Handy

Jede Fassung — Windows, Linux, macOS und Raspberry Pi — bietet dieselbe
Bedienseite im Netzwerk an. Damit lassen sich Timetable, Preise, Durchsagen und
alle Texte vom Handy ändern, ohne an den Bar-Rechner zu gehen. Änderungen
erscheinen **sofort** auf der Anzeige.

Die Adresse steht unter *System → Bedienung vom Handy*, mit QR-Code zum
Abscannen. Hat der Rechner mehrere Netzwerkverbindungen, werden **VPN-Zugänge
und virtuelle Anschlüsse** (WSL, VirtualBox, Hyper-V) herausgefiltert – deren
Adressen sehen brauchbar aus, führen vom Handy aus aber ins Leere:

![Bedienung vom Handy im Reiter System](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/einstellungen-system.png)

Beim Start blendet die Anzeige sie außerdem eine Minute lang ein, damit niemand
die Adresse des Rechners heraussuchen muss:

![Adresse beim Start](https://raw.githubusercontent.com/Tarmac-Festival/bar-display/main/docs/screenshots/anzeige-starthinweis.png)

| Einstellung | Bedeutung |
|---|---|
| **Bedienseite im Netzwerk anbieten** | Schaltet den Dienst ein und aus |
| **Port** | Standard 8080. Ist er belegt, meldet die Karte das im Klartext |
| **Adresse beim Start einblenden** | Der Hinweis oben, eine Minute lang |

> **Ohne PIN darf jeder ändern, der im selben Netz ist.** Die PIN unter
> *System → Start & Schutz* schützt beides: das Einstellungsfenster am Gerät und
> die Bedienseite im Netz. Im offenen Gäste-WLAN gehört sie gesetzt.
>
> Gelesen werden darf immer — die Anzeige holt sich ihre Konfiguration über
> dieselbe Schnittstelle und kann keine PIN eintippen. Ändern, Hochladen und
> Löschen verlangen sie.

Auf der Bedienseite selbst sind die Schalter dafür ausgeblendet: wer den Dienst
von dort abschaltet, sägt den Ast ab, auf dem er sitzt. Ebenso der Autostart –
den stellt man am Gerät ein, nicht aus der Ferne. **Der Bildschirm lässt sich
dagegen auch vom Handy wählen**, samt *Bildschirme nummerieren*; am Raspberry Pi
gibt es nichts zu wählen, dort verschwindet die Karte.
