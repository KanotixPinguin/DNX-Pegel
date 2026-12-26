# Integration und Abhängigkeiten

Nicht den produktiven `init.js`, die Datenbank oder `settings.json` ungeprüft ersetzen. Sicherung, Versionsabgleich und Testanlage verwenden. Diese Veröffentlichung enthält weder eine Wiederherstellung privater Konfiguration noch eine automatische Dienstaktivierung.

## Frontend
Die Dateien unter `integration/current/receiver/` sind für den vorhandenen Receiver-Assetpfad `/static/plugins/receiver/` bestimmt; Unterordner beibehalten. Vorhandenen Loader und Rechteprovider benutzen, nicht doppelt initialisieren.

- Konten/Rechte: `DNXReceiverRights` bzw. der bestehende verifizierte Rollenprovider, `dnx_access_control/*`, gegebenenfalls der passende Core. Gastpausen bleiben serverseitig maßgeblich.
- Gemeinsame Basis: Styler stellt u. a. `DNXTaskRail` und bestehende Receiver-/Decoder-Integration bereit. `dnx_window_stack.js` ordnet Fenster; `dnx_decoder_views.js` benötigt diese gemeinsame Basis für Minimierkacheln.
- `dnx_notices.js` vor den zugehörigen Meldungspfaden laden; es ist keine serverseitige Autorität. Die zwei in `docs/INTEGRATION-UPDATE.md` genannten Warnlücken bleiben offen.
- Hilfe: `dnx_help.js`, `dnx_help_catalog.json`, `dnx_help.html` zusammen veröffentlichen. Der Katalog-/JS-Versionsvertrag bleibt zusammengehörig. Der Einstieg erscheint nur am Receiverpfad `/`, nicht erneut auf der eigenständigen Hilfeseite. Browser-/Verbindungssprache betrifft den Einstiegshinweis, nicht automatisch alle Katalogtexte.
- `dnx_radio_profiles.js` braucht die vorab gesetzte öffentliche Betreiberkarte `window.DNXRadioProfileFamilies`. Beispiel: `{"YOUR_SDR_ID|YOUR_PROFILE_ID":"ham"}` oder `"cb"`. Keine Beispiel-ID ist eine echte Hardwarefreigabe.
- `dnx_ham_radios.js` benötigt die vorhandenen Funkgerätegrafiken aus dem HF-Repository und die abgestimmte Rechte-/Profilintegration. Die aktuelle integrierte Fassung mit zwei HAM-Oberflächen ersetzt nicht stillschweigend den vorhandenen Dreigeräte-Standalone-Installer.
- `dnx_navigation.js` verwendet vorhandene Wasserfall-/3D-Steuerelemente und `dnx_fft_tools.js`. `dnx_viewport.js` braucht die zugehörige CSS-/HTML-Datei. Karten-/Wetterballon-Werkzeuge benötigen ihre vorhandenen Kartenabhängigkeiten und Decoder-/Bookmarkpfade; Vendor-Bibliotheken werden hier nicht dupliziert.

## QO-100
`dnx_qo100_f1a.js` nutzt den vorhandenen Audiopfad und den zugehörigen Worker; Decoderfenster sind keine zusätzliche Hardwarequelle. Multimedia benötigt die vorhandenen geschützten Status-/Datei-/WebSocketendpunkte sowie den passiven Backendadapter. Das ist keine reine statische JS-Installation.

Backendquellen unter `integration/current/qo100-mm/` behalten GPL-Hinweise/COPYING und Upstreamreferenzen. Benötigt werden u. a. passende vorhandene GNU-Radio-/gr-satellites-, NumPy- und SciPy-Versionen. Der C-Loop kann separat kompiliert werden; keine automatische Systempaketaktualisierung ist Teil dieses Exports. `NOTICE.txt` beschreibt teilweise ein separates historisches Quellbundle; dieses Bundle und historische Funkaufnahmen sind hier nicht enthalten.

Der Worker liest ausschließlich einen bereits laufenden passenden IQ-Fanout. Fehlende Quelle bedeutet Warten, nicht Hardware öffnen oder Profil umschalten. Bereits eingebauter Quell-/Raten-/Frequenzabgleich muss geprüft und beibehalten werden. Empfangene HTML-/JS-Inhalte sind nicht vertrauenswürdig und dürfen nicht im Receiver-Origin ausgeführt werden. Keine Laufzeitdaten, empfangenen Dateien oder Binärbibliotheken werden mitpubliziert.

## Veröffentlichung ist kein Rollout
Die neuen Quellpfade ergänzen die vorhandenen Repositorystände. Bestehende Installer/Release-Tags werden nicht als aktualisierte Komplettinstallation ausgegeben. Vor Integration müssen Betreiber private Zuordnungen selbst einsetzen, Abhängigkeiten prüfen und eigene Backups/Rollbackmöglichkeiten vorbereiten. Ein Repository-Commit verändert keinen laufenden Receiver.
