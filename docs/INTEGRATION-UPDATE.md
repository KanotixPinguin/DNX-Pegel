# Geprüfter DNX-Integrationsstand

## Einordnung
Diese Installation basiert auf OpenWebRX/OpenWebRX+ und wurde individuell um DNX-Funktionen erweitert. Sie ist keine offizielle Veröffentlichung des OpenWebRX-Projekts. Bedienung und Funktionsumfang können von der Standardversion abweichen. Bestehende Lizenz- und Urheberrechtshinweise bleiben gültig.

**Dies ist eine Veröffentlichung ausgewählter Integrationsquellen und Dokumentation, kein neues universelles Standalone-Release.** Vorhandene Installer, Images und alte Release-Tags werden dadurch nicht stillschweigend ersetzt. Quellen unter `integration/current/` müssen mit den passenden Begleitmodulen integriert werden. Kein Installationsbefehl in dieser Aktualisierung startet einen Empfänger oder einen Dienst.

## Abgeschlossene Anpassungen
- Neutrale Überschrift **Bedienhilfe**; durchsuchbare Hilfe mit **130 Themen**. Die Hilfe erklärt Profile, Decoder, Fenster, Gastpausen, Verwarnungen, Schutzsperren und Meldungsausblendung.
- Einstiegshinweis **„Bitte lies dir die Hilfeübersicht durch.“** mit **Ignorieren** und **Akzeptieren & Hilfe lesen**. Freiwillig, kein Zugangsrecht und keine rechtlich protokollierte Zustimmung. Ignorieren schließt nur den Hinweis; Lesen öffnet sofort die Übersicht. Einmal je Seitendokument, nach Neuladen wieder möglich; eine vorhandene Begrüßung wird zuerst abgewartet.
- Hinweis und BEIDE Schaltflächen sind für **24 Sprachen** hinterlegt: DE, EN, NL, FR, ES, IT, PT, PL, CS, SK, HU, RO, BG, HR, SL, EL, TR, RU, UK, SV, DA, NO, FI, LT. Vorrang hat `sprache` aus dem bestehenden Zugangs-/Schutzdienst `/api/guard`; bei Fehler/Timeout Browsersprache, sonst Englisch. **Die gesamte Hilfeübersicht ist damit nicht in 24 Sprachen übersetzt.**
- Farben aus tatsächlichen Werkzeugzuständen: HAM-Oberflächen offen/aus; Wetterballon **Empfang aktiv**, nicht nur Fenster offen; Viewport-Auswahl offen/geschlossen; FFT-Werkzeugfenster offen/geschlossen. Grün = an, Grau = aus. Vorhandene Theme-Regeln überdecken diese Zustände nicht mehr.
- Receiver nach unten links minimieren und über gemeinsame Rückholkachel bzw. oberen Schalter wiederherstellen; zusätzlicher Konflikt mit dem alten Toolbar-Handler korrigiert. Receiver-Minus auch bei übersetzter Oberfläche nach stabilen Kennungen statt sichtbarem Titel behandelt. Eine erneute ausdrückliche Nutzerabnahme der übersetzten Ansicht ist nicht dokumentiert.
- SQ-Mausrad in **Einerschritten im bestehenden Bereich −150 bis 0 dB**, einschließlich SQ-Aus. Keine unbeauftragte Erweiterung auf ±100 und keine Änderung sämtlicher Funkgeräte-Regler.
- Gemeinsames modeless Fenster-Stapeln und getrennte Decoder-Ausgabefenster. Obere/untere QO-100-CW-Bake haben getrennte Puffer; nur die ausgewählte Bake bekommt das vorhandene Browseraudio. Kein Nachweis zweier gleichzeitig unabhängig abgestimmter Livebaken.
- Eigener PSK-/BPSK400-Textpuffer mit eigenem Fenster, Minimieren/Restore und Inaktivstatus. Signalmitte 10,4897500 GHz; vorhandener USB-Dial 10,4897485 GHz liegt 1500 Hz darunter. Die Fensteranpassung verändert keine Bookmarks oder Empfangsfrequenzen.
- QO-100-Multimedia: unabhängige passive Ansicht, eigene Wasserfall-/Konstellationsdarstellung und begrenzte Inhalte. Die Öffnung kann als eigenes Sitzungsereignis an verbundene Besucher gemeldet werden, ohne eine Abstimmung vorzutäuschen. Restore/Minimize sind keine neuen Öffnungsereignisse.
- Meldungen lassen sich pro Meldungsart **im aktuellen Tab bis zum Neuladen** ausblenden, auch unterstützte Warte-/Sperrwarnungen. Die Auswahl ist flüchtig. Countdown, Rechte und serverseitige Sperren bleiben wirksam.

## Gastpausen und Schutz sind verschiedene Mechanismen
Gäste: **120 Sekunden zwischen expliziten Profil-/Quellenwechseln**, **30 Sekunden zwischen Frequenz-/Bookmarkänderungen**. Serverseitige feste Fristen je sichtbarer Verbindungsadresse; abgewiesene Versuche verlängern die Frist nicht. Tabs und Reload umgehen die Pause nicht. Serverseitig bestätigte aktive angemeldete Rollen erhalten diese zusätzlichen Gastpausen nicht; Rollen- und Profilrechte bleiben dennoch erforderlich.

Der automatische Verbindungs-/Flatter-Schutz wurde auf der betreuten Installation wieder eingeschaltet. Die dort dokumentierten Verwaltungswerte waren Beobachtungsfenster 180 Sekunden, Schwelle 10, zwei Verwarnungen, danach 15 Minuten Sperre, Aktion `warn+sperre`, Hinweis-Anzeige 20 Sekunden. **Das sind dokumentierte Betreiberwerte, keine durch diesen Export erzwungenen allgemeinen Vorgaben.** Auf anderen Anlagen entscheidet der Administrator. Eine 15-Minuten-Sperre ist keine 30-/120-Sekunden-Umschaltpause; eine fehlende Profilberechtigung verschwindet nicht durch Abwarten.

## Bekannte offene Punkte – ausdrücklich NICHT als behoben melden
1. Echte `log_message`-Ablehnungen werden im betrachteten Corepfad nur geloggt; daraus entsteht nicht zuverlässig eine Vordergrundwarnung.
2. Erneuter Profilbedienversuch bei bereits serverbestätigter Gastwartezeit und `blocked:null` kann ohne neue Warnung bleiben, wenn kein neuer Ablehnungsframe eintrifft.
3. Frühere erfolgreiche Popup-/Protokollfixtures beweisen keine vollständige Reparatur dieser realen Bedienpfade. Die beiden Lücken wurden mit injizierten Frames an echte Handler reproduziert, nicht durch neue RF-/RateLimit-Verstöße.
4. Der Multimedia-Worker war bei der letzten Betriebsprüfung bereits inaktiv. Code und frühere Testdaten sind kein Nachweis aktuellen Liveempfangs. Es wurde keine neue Aktivierung oder Paketaktualisierung für diese Veröffentlichung durchgeführt.

## Prüfumfang und Grenzen
Für die installierten Fassungen liegen dokumentierte Prüfungen vor: Statusfarben Candidate25/Live25; Hilfe-Katalog Candidate14/Live14; Einstiegshinweis Candidate11/Live11; Sprachfixtures je28 Fälle einschließlich 24 Sprachen und Fallbacks; abschließender deutscher Wortlaut Live11. Mehrere ältere Fenster-/Decoderprüfungen nutzten archivierte Audiodaten oder injizierte Protokollereignisse. Diese Zahlen werden als historische Nachweise beschrieben, nicht als in dieser GitHub-Veröffentlichung erneut komplett ausgeführte RF-Tests.

Die veröffentlichte, datensparsam angepasste Fassung wird zusätzlich syntaktisch und mit den beigelegten Offline-/Browser-Smokes geprüft. Wetterballon-AN wurde im Farbtest nur in einer isolierten Darstellungsfixture geprüft; kein Sondenempfang wurde dafür gestartet. Bei Receiver-Browserprüfungen blieben Frequenz/Modus/Profil und Zahl blockierter mutierender Sendversuche vor/nach identisch.

## Öffentlichkeit und Integration
Nicht enthalten: Zugangstoken, SSH-Schlüssel, Konten-/Sitzungsdatenbanken, Besucher-/Sperrlisten, empfangene private Inhalte, Livekonfiguration, Gerätekennungen, private LAN-Endpunkte oder persönliche Screenshots. Die Bezeichnungen historischer interner Codeversionen können aus Kompatibilitätsgründen erhalten bleiben; sie sind keine öffentlichen Stationsadressen.

Öffentliche Anpassungen gegenüber den installierten Dateien:
- Private Radio-Profilkarte wird durch `window.DNXRadioProfileFamilies` ersetzt. Ohne Betreiberkonfiguration bleibt die Familienauswahl sicher auf `none`.
- Legacy-Hardwarekennungen sind Platzhalter. Die generische QO-100-Erkennung im Styler hängt nicht mehr von einer bestimmten SDR-UUID ab.
- Private Projektmanager-Dokument-IDs werden durch öffentliche Hilfeanker ersetzt. Die öffentliche Hilfe verlinkt auf das Handbuch in OWRXP-DNX; persönliche Projektmanager-Zuordnungen müssen Betreiber selbst konfigurieren.
- Die vollständige Konten-/Systemsteuerung und der Core müssen zu den Integrationsquellen passen. `owrx/connection.py` ist ein Referenzstand, **kein blind über einen anderen OpenWebRX-Versionsstand zu kopierender Patch**. Rechteprüfung und Guestfilter müssen vor mutierenden Aktionen greifen.
- Anzeigen, Karten oder Simulationen allein belegen keinen Empfang und erteilen keine zusätzlichen Bedienrechte.

## Bezug zu diesem Repository

Dokumentierter Integrationsabgleich: Receiver-/Fenstergeometrie, Frequenzdarstellung und Anzeigeaktionen bleiben von RF-Bedienung getrennt. Der eigenständige Pegelalgorithmus wird nicht als neu implementiert ausgegeben.
