# FortiTerm

Native macOS-Terminal für **serielle Konsole** (`/dev/cu.*` / `/dev/tty.*`), **SSH** und **Telnet** – mit Vorlagen für Fortinet-Produkte (FortiGate, FortiSwitch, FortiAP, FortiManager/FortiAnalyzer, FortiExtender).

## Download & Installation

Die aktuelle Version liegt unter [Releases](https://github.com/THans-Germany/FortiTerm/releases/latest) als **signiertes und von Apple notarisiertes** DMG bzw. ZIP (macOS 14 oder neuer, Apple Silicon und Intel). DMG öffnen und FortiTerm in den Programme-Ordner ziehen.

FortiTerm prüft beim Start, ob hier eine neuere Version liegt, und bietet sie zum Download an; manuell über **FortiTerm ▸ Nach Updates suchen …**.

Der Quellcode ist nicht öffentlich – die Archive „Source code (zip/tar.gz)“, die GitHub automatisch an jedes Release hängt, enthalten nur diese README.

## Funktionen
- Tabs mit mehreren gleichzeitigen Sitzungen (SwiftTerm, xterm-256color); Rechtsklick im Terminal: Kopieren/Einfügen; Rechtsklick auf Tab: Neu verbinden / Trennen / Speichern / Schließen
- **Schnellverbindung (ad hoc)** rechts, solange keine Sitzung offen ist, sowie über das „+“ neben den Tabs bzw. ⌘T: Typ + `benutzer@host:port` (oder Schnittstelle/Baudrate), optional Passwort und „Als Verbindung speichern“; nicht gespeicherte Sitzungen später per Tab-Rechtsklick speicherbar
- Tabs in die linke Leiste ziehen = Ad-hoc-Verbindung speichern (auf einen Ordner: dort ablegen); Verbindungen per Drag & Drop sortieren
- Verbindungen in Ordnern (bis 3 Ebenen) mit Farbe und Symbol: alle SF Symbols mit Kategorien und Suche, Emojis oder beliebige Zeichen (Zeichenübersicht); Doppelklick auf Ordner öffnet die Auswahl, Drag & Drop, Schnellfilter Alle/Konsole/SSH/SFTP/Telnet
- **SFTP-Datei-Browser** über `/usr/bin/sftp` (gleiche ssh-Konfiguration/Schlüssel), wahlweise einspaltig oder zweispaltig (LOKAL | REMOTE, Dateien zwischen den Spalten ziehen oder per Knopf übertragen), alle Übertragungen laufen über eine sortierbare Warteschlange (Pausieren, Abbrechen, Erneut versuchen): navigieren, Hochladen per Drag & Drop oder Dialog, Herunterladen, Ordner anlegen, Umbenennen, rekursiv Löschen, Fortschritt mit Abbruch
- **FTP-/FTPS-Client** als eigener Verbindungstyp mit derselben Oberfläche wie SFTP (zweispaltig, Warteschlange, Ordner rekursiv hoch-/herunterladen und löschen): über `/usr/bin/curl`, passiv oder aktiv, FTPS (explizit, AUTH TLS) optional; Zugangsdaten gehen über stdin an curl, nie in die Prozessliste
- **SSH-Tunnel** pro SSH-Profil: Lokal (-L), Remote (-R), SOCKS (-D), optional „Nur Tunnel“ (ssh -N); belegte Ports werden als Fehler gemeldet
- **Torrent-Downloader** als eigener Tab-Typ (Version 1.2): Magnet-Links und .torrent-Dateien (einfügen, öffnen oder hineinziehen), Dateiauswahl, Anhalten/Fortsetzen/Entfernen (optional mit Dateien), Fortschritt/Tempo/Peers/Restzeit, Download-Limit. **Upload ist standardmäßig gesperrt** (1 Byte/s, kein Seeden nach dem Download) und lässt sich pro Torrent über das Schloss freigeben
- **TFTP-Server** als eigener Verbindungstyp (Profil mit Ordner/Port, startet beim Verbinden im Tab, stoppt beim Schließen) und unter Werkzeuge ▸ TFTP-Server (⇧⌘T): Ordner, Port und Schnittstelle wählbar, Downloads (Firmware) und Uploads (Konfig-Backups; standardmäßig aus, vorhandene Dateien werden nur nach Rückfrage überschrieben), blksize/tsize, große Images > 32 MB
- **FTP-Server** als eigener Verbindungstyp und unter Werkzeuge ▸ FTP-Server (⇧⌘F): Ordner, Port, Schnittstelle, Benutzer/Passwort (Schlüsselbund), optional anonym nur lesend, Uploads standardmäßig aus; PASV/EPSV/PORT, Wurzelordner-Sperre (auch gegen Symlinks), Bremse nach Fehlversuchen, fertige FortiOS-Befehle (`execute restore image ftp …`, `execute backup config ftp …`) – Passwort nur auf Wunsch eingesetzt
- **MCP-Server für KI-Assistenten** (Einstellungen ▸ KI / MCP, standardmäßig aus): Claude (Code/Desktop), ChatGPT & Co. können Verbindungen auflisten/anlegen/ändern, Sitzungen öffnen, Befehle und Vorlagen ausführen (Ausgabe bis zum Prompt, `--More--` wird weitergeblättert), Terminal-Ausgabe lesen, SFTP/FTP-Dateien übertragen und TFTP-/FTP-Server steuern – siehe Abschnitt „KI / MCP“
- TFTP- und FTP-Server lassen sich auch auf Port 69/21 an eine einzelne Schnittstelle binden (macOS erlaubt Ports < 1024 ohne root nur auf der Wildcard-Adresse; gefiltert wird nach Zieladresse)
- Seriell: Baudrate (auch krumme Raten), Datenbits 5–8, Parität N/E/O, Stoppbits 1/2, Flusskontrolle RTS/CTS bzw. XON/XOFF, exklusiver Portzugriff
- **Baudrate erkennen**: sendet an 9600/115200/38400/19200/57600 je ein CR und wertet die Antwort aus
- SSH über `/usr/bin/ssh` (es gelten `~/.ssh/config`, Schlüssel und ssh-agent); zusätzliche Optionen z. B. für alte KEX-Verfahren
- Telnet-Client mit ECHO/SGA/TTYPE/NAWS-Aushandlung
- Profile in `~/Library/Application Support/FortiTerm/profiles.json`, Passwörter im macOS-Schlüsselbund
- Optional Benutzer/Passwort beim ersten Login-Prompt automatisch senden (einmal pro Verbindung, max. 90 s)
- Session-Logs mit Zeitstempel (ANSI-bereinigt) in `~/Library/Application Support/FortiTerm/Logs`
- Vorlagen (`Resources/templates.json`): Konsolen-Presets, Befehls-Snippets mit Platzhaltern `{{name|standard}}`, Erstkonfiguration, Recovery-Abläufe (BIOS/TFTP, maintainer, Werksreset), VPN/IPsec-Fehlersuche (Phase 1/2, IKE-Debug, Sniffer, Debug Flow, SSL-VPN) – Quelle: docs.fortinet.com / Fortinet-Community
- **FortiOS-Syntax-Highlighting** in den Vorlagen (Befehlstext, Abläufe, Platzhalter-Vorschau) und in der Terminal-Ausgabe (config/edit/set/next/end, Attribute, Strings, IP-/MAC-Adressen, enable/disable, #-Kommentare); abschaltbar unter Darstellung ▸ Syntax-Highlighting (FortiOS). Eigene Farben des Geräts und Vollbild-Programme (vi, top) bleiben unberührt
- Mehrzeilige Vorlagen und **Datei senden …** (⌥⌘U) gehen zeilenweise raus: die nächste Zeile erst, wenn der Prompt (`FGT # `, `FGT (interface) # `, `(y/n)`) wieder da ist; „--More--“ wird automatisch weitergeblättert, Zeitlimit und Muster einstellbar (Einstellungen ▸ Senden, Profil), Abbruch mit ⌘. – ohne Prompt-Erkennung wie bisher mit fester Pause
- **Automatische Platzhalter**: `{{tftp_server}}`/`{{local_ip}}` = Adresse dieses Macs in Richtung Gerät, `{{host}}`, `{{user}}`, `{{datum}}`, `{{zeit}}`, `{{seriennummer}}` (aus dem Gerätestatus) – vorausgefüllt und markiert, vor dem Senden änderbar
- **Konfig-Backup** (⌥⌘S): `show full-configuration` (Befehl einstellbar) wird mitgeschnitten, unter `~/Library/Application Support/FortiTerm/Backups/<Profil>` gespeichert (0600) und mit dem vorigen Backup verglichen (Diff-Ansicht, optional FileMerge)
- **Geräte-Backup erstellen/zurückspielen** (Rechtsklick auf eine SSH-Verbindung, ohne offene Sitzung): erkennt Fortinet-Geräte (`get system status`) und Neutrino-Receiver (`/.version`) automatisch, Typ auch im Profil wählbar. Fortinet: nur **verschlüsselte** Backups – die FortiGate schickt sie per TFTP an einen kurzzeitigen Server der App (`execute export config standard encrypted tftp …`, ältere FortiOS: `execute backup config tftp …`, UDP 69, nur ein einmaliger Dateiname); das zufällige Backup-Passwort (24 Zeichen) liegt daneben in `<backup>.conf.pwd` (0600). Unverschlüsselte Konfigurationen (`show`, ⌥⌘S) werden nie zurückgespielt – FortiOS maskiert darin Passwörter/Schlüssel. Restore per `execute restore config tftp … <passwort>`. Hinweis: Mit `cli-audit-log` steht das Backup-Passwort im Ereignisprotokoll der FortiGate. Neutrino: `backup.sh` / `restore.sh` des Geräts (tar, auch im Neutrino-Menü wiederherstellbar). Passwort kommt aus dem Schlüsselbund (SSH_ASKPASS, nur für den Zielhost), letzte 30 Backups je Profil, unveränderte werden nicht erneut gespeichert. Restore nur nach Bestätigung – das Gerät startet neu.
- **Gerätestatus** (pro Profil): nach dem Login `get system status` auswerten – Hostname, Modell, Version, Seriennummer und HA-Modus in Tab-Tooltip und Statusleiste
- **Automatisch neu verbinden** (pro Profil): SSH/Telnet mit wachsender Pause (2 … 60 s, Stopp nach drei sofort fehlgeschlagenen Anmeldungen), Konsole sobald der USB-Adapter wieder da ist – auch unter neuem `/dev`-Namen (USB-Seriennummer)
- **USB-Seriell-Adapter** werden mit Hersteller/Produkt/Seriennummer angezeigt (IOKit); Mitteilung beim Anstecken (abschaltbar)
- **Broadcast**: Eingaben (und Vorlagen) an mehrere Tabs gleichzeitig (Tab-Rechtsklick, ⌥⌘I bzw. ⇧⌥⌘I für alle) – deutliches oranges Banner und Rahmen
- **Geteilte Ansicht**: zwei Terminal-Tabs nebeneinander (Tab-Rechtsklick „Rechts daneben anzeigen“, ⌥⌘D); Klick wählt die aktive Hälfte
- **Suche** über der Verbindungsliste (Name, Host, Benutzer, Ordner) und **Suche im Terminal-Verlauf** (⌘F, ⌘G, ⇧⌘G)
- **Einstellungen** (⌘,): Schrift, Schriftgröße (auch ⌘+ / ⌘− / ⌘0), Farbschema, Scrollback, Prompt-Warten, Backup-Befehl, eigene **Hervorhebungsregeln** (Regex → Farbe), Tabs beim Start wiederherstellen (nie/nachfragen/immer)
- Seriell/Telnet: Zeilenende CR/LF/CRLF, lokales Echo, Pause je Zeichen; für alle Terminals **Hex-Ansicht** und **Zeitstempel** pro Zeile (Statusleiste ▸ Mehr)
- SSH-Profile: eigene Felder für **Jump-Host** (`-J`), **Schlüsseldatei** (`-i`) und **Keepalive**; zusätzliche Optionen dürfen jetzt Anführungszeichen enthalten (`-o "ProxyCommand …"`)
- **Eigene Vorlagen** in `~/Library/Application Support/FortiTerm/templates.json` (gleiche ID ersetzt eine mitgelieferte) mit Editor (Vorlagen ▸ … bzw. Rechtsklick „Als eigene Vorlage bearbeiten“)
- **Vorlagen-Ordner** bis 3 Ebenen und Reihenfolge per **Drag-and-Drop**: Vorlage auf Vorlage = davor einsortieren (nach unten gezogen: dahinter), auf einen Ordner = ans Ende; Ordner auf Ordner gleicher Ebene = umsortieren, sonst hineinschieben. Rechtsklick: Neuer (Unter-)Ordner, Umbenennen, Verschieben nach, Löschen (nur leer); „Ordner & Reihenfolge zurücksetzen“ im …-Menü. Gespeichert unter `layout` in der eigenen templates.json – neue mitgelieferte Vorlagen erscheinen weiter in ihrer Kategorie
- **Import/Export** (Datei-Menü): Verbindungen als JSON ohne Passwörter; Import aus `~/.ssh/config` (Host-Aliase), SecureCRT-Sitzungen und PuTTY-Registry-Export (.reg)
- TFTP-Server: fertige Gerätebefehle (Firmware/Konfig einspielen, Backup) mit Adresse und Datei zum Kopieren, Mitteilung bei fertiger Übertragung
- **KI-Assistent** als rechte Spalte im Hauptfenster (Toolbar-Knopf, ⇧⌘A oder Werkzeuge ▸ KI-Assistent einblenden; Breite per Maus am Trenner): Chat zu FortiGate/FortiOS & Co. Anbieter in den Einstellungen (⌘, ▸ KI-Assistent) wählbar: **Claude** (Anthropic Messages API, Standard `claude-opus-5-5`) oder **ChatGPT** (OpenAI Responses API, Standard `gpt-6.2-astra`), Modell frei eintragbar, API-Schlüssel im Schlüsselbund. Als Referenz sucht das Modell per Websuche nur auf **docs.fortinet.com** und **community.fortinet.com** (abschaltbar) und nennt die Quellen. Optional wird die Terminal-Ausgabe der aktiven Sitzung mitgeschickt – Passwörter, PSKs, Schlüssel und Private Keys werden vorher geschwärzt. Befehle aus Antworten: „Kopieren“, „Einfügen“ (einzeilig, ohne Enter) oder „Ausführen …“ (nach Bestätigung Zeile für Zeile in der aktiven Sitzung; die Ausgabe geht danach geschwärzt automatisch an den Assistenten zurück, der sie bewertet). **Terminal-Übernahme** (abschaltbar): Der Assistent kann selbst Sitzungen auflisten, gespeicherte Verbindungen öffnen, Befehle ausführen und die Ausgabe lesen. Beim ersten Zugriff fragt er einmal in der Spalte „Darf der Assistent die Terminals übernehmen?“ – danach keine weiteren Rückfragen, bis der Chat geleert, die Freigabe entzogen („Freigabe aktiv“) oder die App beendet wird. Gefährliche Befehle (execute reboot/factoryreset/restore/formatlogdisk, purge, delete, rm, reboot, flash_erase …) und das Bestätigen von (y/n)-Rückfragen brauchen trotzdem eine Einzelbestätigung; ausgeführte Schritte sind in der Antwort aufklappbar. **Aufgaben** (Menü neben dem Eingabefeld): Gerätestatus, WiFi-Status, Switch-Status, WiFi- und Switch-Status, IPsec-Status, SD-WAN-Status, Extender-Status (FortiExtender LTE/5G), Multicast-Status (PIM/IGMP) und je ein passendes Troubleshooting – für FortiGate (Wireless-/Switch-/Extender-Controller) sowie direkt auf FortiSwitch, FortiAP und FortiExtender. Der Assistent erkennt den Gerätetyp, führt nur lesende/diagnostische Befehle aus (Debug wird danach zurückgesetzt) und liefert Zusammenfassung, Werte-Tabelle und Ampel; Änderungen schlägt er nur als Codeblock vor. Text im Eingabefeld gilt beim Troubleshooting als Fehlerbeschreibung. **Passwortmanager**: Wartet eine frisch geöffnete Sitzung auf die Anmeldung, meldet FortiTerm sie auf Wunsch des Assistenten mit den gespeicherten Zugangsdaten an (nicht mehr, sobald KI/MCP die Sitzung gesteuert hat – Schutz vor vorgetäuschten Prompts). Neue Passwörter und PSKs (VPN, WLAN, neue Benutzer/Admins, neue Verbindungen) erzeugt FortiTerm zufällig und legt sie im **Tresor** ab (Werte im Schlüsselbund, Liste unter ⌘, ▸ KI-Assistent: Anzeigen/Kopieren/Löschen); das Modell kennt nur den Platzhalter {{secret:NAME}}. FortiTerm setzt den Wert erst beim Senden ein – nur als ganzen Wert einer passenden set-Zeile (psksecret in vpn ipsec phase1(-interface), passphrase/sae-password in wireless-controller vap/mpsk-profile, password in system admin, passwd in user local) mit config-Block im selben Befehl ab oberstem Prompt – und maskiert ihn in allen Ausgaben an Modell, MCP und Logs. Der Assistent kann außerdem SSH-/Telnet-Verbindungen samt Passwort aus dem Tresor speichern. Grenzen: Maskiert werden nur wörtliche Treffer (nicht z. B. Base64); im Terminalfenster selbst bleibt das Echo sichtbar
- **Update-Check**: Beim Start fragt FortiTerm still bei GitHub nach, ob unter [THans-Germany/FortiTerm](https://github.com/THans-Germany/FortiTerm/releases) eine neuere Version liegt, und bietet dann den Download (DMG) an; „Beim Start nicht mehr prüfen“ schaltet das ab. Manuell jederzeit über FortiTerm ▸ Nach Updates suchen …

## Tastenkürzel
| Aktion | Kürzel |
|---|---|
| Neue Verbindung | ⌘N |
| Neu verbinden | ⌘R |
| Tab schließen | ⌘W |
| TFTP-Server | ⇧⌘T |
| FTP-Server | ⇧⌘F |
| KI-Assistent ein-/ausblenden | ⇧⌘A |
| BREAK senden (seriell: tcsendbreak, Telnet: IAC BRK, SSH: ~B) | ⇧⌘B |
| Passwort senden | ⇧⌘P |
| Logging ein/aus | ⇧⌘L |
| Nächster/vorheriger Tab | ⇧⌘] / ⇧⌘[ |
| Im Verlauf suchen / weiter / zurück | ⌘F / ⌘G / ⇧⌘G |
| Schrift größer / kleiner / Originalgröße | ⌘+ / ⌘− / ⌘0 |
| Konfig sichern | ⌥⌘S |
| Datei senden | ⌥⌘U |
| Senden abbrechen | ⌘. |
| Broadcast für diesen Tab / alle Tabs | ⌥⌘I / ⇧⌥⌘I |
| Rechts daneben anzeigen | ⌥⌘D |
| Einstellungen | ⌘, |

## KI / MCP

FortiTerm enthält einen MCP-Server (Model Context Protocol, Streamable HTTP ohne SSE) mit 24 Werkzeugen (`profile_*`, `session_*`, `terminal_run/send/read`, `template_list/run`, `file_*`, `server_*`).

- **Einschalten:** Einstellungen ▸ KI / MCP ▸ „MCP-Server aktivieren“ – lauscht auf `http://127.0.0.1:8765/mcp`, Zugriff nur mit Bearer-Token (Schlüsselbund, dort anzeigen/kopieren/neu erzeugen).
- **Claude Code:** `claude mcp add --transport http fortiterm http://127.0.0.1:8765/mcp --header "Authorization: Bearer <token>"`
- **Claude Desktop** (`claude_desktop_config.json`): `{"mcpServers": {"fortiterm": {"command": "/Applications/FortiTerm.app/Contents/MacOS/FortiTerm", "args": ["--mcp-stdio"]}}}` – die Brücke liest das Token selbst aus dem Schlüsselbund, FortiTerm muss laufen.
- **ChatGPT** (Entwicklermodus-Connector) erreicht nur Server im Internet: HTTPS-Tunnel (z. B. `cloudflared tunnel --url http://127.0.0.1:8765`), „Token im URL-Pfad erlauben“ einschalten und `https://<tunnel>/mcp/<token>` eintragen.
- **Freigabe:** „Pro Sitzung bestätigen“ (Standard) fragt beim ersten steuernden Zugriff auf einen Tab nach (Tab zeigt dann ✨, Rechtsklick ▸ „KI-Freigabe entziehen“); Profile ändern, Verbindungen öffnen und Server steuern wird jedes Mal bestätigt. „Immer erlauben“ fragt nie. Lesen geht immer ohne Rückfrage.
- **Grenzen:** Passwörter sind nur setzbar, nie lesbar; ssh-Zusatzoptionen, Jump-Host, Schlüsseldatei und Tunnel sind per MCP nicht änderbar; lokale Dateien nur im Austauschordner (Standard `~/Downloads/FortiTerm`); Host-Key- und Anmeldeabfragen beantwortet der Benutzer. Jeder Aufruf steht in `Logs/mcp.log` (ohne Passwörter).

## Fortinet-Konsolen-Defaults (Kurzfassung)
| Produkt | Konsole |
|---|---|
| FortiGate / FortiWiFi | 9600 8N1, keine Flusskontrolle |
| FortiSwitch | 115200 8N1 |
| FortiAP | 115200 (ältere Modelle 9600) |
| FortiManager / FortiAnalyzer | 9600 (ältere Versionen teils 115200) |
| FortiExtender | 115200 |

## Drittsoftware
FortiTerm enthält **aria2 1.37.0** (© Tatsuhiro Tsujikawa, GNU GPL v2 oder neuer) als eigenständiges Programm `aria2c` für den Torrent-Tab.
Lizenztext: `FortiTerm.app/Contents/Resources/COPYING`, Quelltext: https://github.com/aria2/aria2/releases/tag/release-1.37.0.
