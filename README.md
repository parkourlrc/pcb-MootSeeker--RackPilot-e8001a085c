# RackPilot

RackPilot ist eine Platine für einen Raspberry Pi, mit der Server kontrolliert ein- und ausgeschaltet werden sollen. Sie verbindet den 40-poligen GPIO-Anschluss des Raspberry Pi mit zwei Serveranschlüssen und stellt zwei relaisbasierte Steuerkanäle bereit.

Ziel ist eine automatisierte Serververwaltung, beispielsweise mit GPIO-Startimpulsen, Shutdown-Kommandos und zeitgesteuerten Abläufen über Airflow. Dieses Repository enthält aktuell die Hardwareentwicklung und die Fertigungsdaten; Steuerungssoftware und Airflow-DAGs sind noch nicht enthalten.

## Projektstatus

**V1.0.0 – alles bei JLCPCB bestellt.**

Dieser Release hält den vorhandenen Hardware- und Fertigungsstand fest. Ergebnisse zur Inbetriebnahme und zu Funktionstests der gefertigten Platinen sind bisher nicht dokumentiert.

## Hardware

- 40-poliger Raspberry-Pi-GPIO-Anschluss (`J1`).
- Zwei 2×5-polige Serveranschlüsse (`J101`, `J102`) mit Signalen für Power-Taster, Reset-Taster, Power-LED und HDD-LED.
- Zwei Omron-G5V-2-Relais (`K101`, `K102`) mit AO3400A-MOSFETs und Freilaufdioden.
- Vier Anzeige-LEDs, jeweils zwei gelbe und zwei weiße.
- CAT24C256-EEPROM am HAT-ID-Interface sowie ein Lötjumper für den Schreibschutz.

Die verbindliche Verdrahtung und Pinbelegung stehen im [Schaltplan](RackPilot/RackPilot.kicad_sch). Die Kompatibilität mit einem konkreten Raspberry-Pi-Modell oder Server ist bislang nicht durch dokumentierte Tests belegt.

## Dateien im Repository

| Datei / Verzeichnis | Inhalt |
| --- | --- |
| [RackPilot.kicad_pro](RackPilot/RackPilot.kicad_pro) | KiCad-Projekt |
| [RackPilot.kicad_sch](RackPilot/RackPilot.kicad_sch) | Schaltplan |
| [RackPilot.kicad_pcb](RackPilot/RackPilot.kicad_pcb) | Leiterplattenlayout |
| [production_files](RackPilot/jlcpcb/production_files) | Gerber-Archiv, Stückliste und Bestückungspositionen für JLCPCB |
| [gerber](RackPilot/jlcpcb/gerber) | Ergänzender NPTH-Bohrplan als PDF |

Zum Bearbeiten das Projekt `RackPilot/RackPilot.kicad_pro` in einer KiCad-Version öffnen, die die enthaltenen Dateiformate unterstützt. Schaltplan und Layout verwenden die Formatstände `20260306` bzw. `20260206`.

## Fertigung und Release V1.0.0

Alle Fertigungsdateien sind als einzelne Assets im [Release V1.0.0](https://github.com/MootSeeker/RackPilot/releases/tag/V1.0.0) verfügbar:

| Release-Asset | Verwendung |
| --- | --- |
| `GERBER-RackPilot.zip` | Gerber- und Bohrdaten für die Leiterplattenfertigung |
| `BOM-RackPilot.csv` | Stückliste mit Bauteilreferenzen, Mengen und LCSC-Artikelnummern |
| `CPL-RackPilot.csv` | Bestückungspositionen, Drehwinkel und Leiterplattenseite |
| `RackPilot-NPTH-drl_map.pdf` | Ergänzender Plan für nicht durchkontaktierte Bohrungen |
| `SHA256SUMS.txt` | SHA-256-Prüfsummen der vier Fertigungsdateien |

Für die Fertigung das Gerber-ZIP verwenden; für die Bestückung zusätzlich BOM und CPL verwenden. Die Fertigungsdateien werden für diesen Release unverändert aus dem Repository übernommen. Der Quellstand ist über den Tag `V1.0.0` und die von GitHub angebotenen Quellarchive verfügbar.

## Inbetriebnahme und Serversteuerung

Vor dem Anschließen die Pinbelegung des jeweiligen Server-Frontpanel-Headers mit dem Schaltplan abgleichen. Die GPIO-Zuordnung und das Verhalten der Relais zunächst bei der Inbetriebnahme prüfen.

Für ein kontrolliertes Ausschalten muss die spätere Steuerungssoftware das Herunterfahren des Betriebssystems auslösen und dessen Abschluss berücksichtigen. Ein Power-Taster-Signal allein bestätigt keinen erfolgreichen Shutdown. Konkrete GPIO-Impulszeiten, Shutdown-Kommandos und Zeitpläne sind in diesem Repository noch nicht implementiert.

## Lizenz

Das Projekt steht unter der [GNU General Public License v3.0](LICENSE).
