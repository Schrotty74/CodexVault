<p align="center">
  <img src="Assets/AppIcon/CodexVault-Transparent-Large.png" width="180" alt="CodexVault App-Icon">
</p>

# CodexVault

[English](README.md)

> **End of Life:** CodexVault wird nicht mehr weiterentwickelt. Es gibt keine weiteren Updates.

CodexVault ist eine lokale macOS-App zum Erstellen geprüfter Sicherungen von
ausgewählten Arbeitsordnern und Codex-bezogenen Daten. Die Wiederherstellung
erstellt immer neue Ordner und überschreibt keine vorhandenen Dateien. Es gibt
keinen Upload und keine stillen Backups.

## Funktionen

- Geprüfte ZIP-Backups für einen oder mehrere ausgewählte Projekte mit
  Quellvorschau, wiederverwendbaren Profilen, eigenem Namen für mehrere Quellen,
  Zielprüfung, SHA-256-Integritätsprüfung, gezielter Wiederherstellung und
  Finder-Links.
- Lokale Unterstützung für ChatGPT-Exporte als `conversations.json`-Datei oder
  ZIP sowie Projektvorschläge, die erst nach Bestätigung übernommen werden.
- Passwortgeschützte normale Backup-Pakete; Passwörter werden nie gespeichert.
- Vollständige lokale ZIP-Backups für erkannte Codex-App-Daten, den sichtbaren
  Arbeitsbereich und ausgewählte Projektordner mit Fortschritt, Prüfung,
  Aufbewahrung, Projektsuche und optionalem täglichen oder wöchentlichen
  Zeitplan, solange CodexVault geöffnet ist.
- Dauerhaftes Archiv mit Finder-, Integritäts- und direkter
  Wiederherstellungsaktion sowie lokaler Codex-Speicherübersicht und einer
  bestätigungspflichtigen Bereinigung ausgewählter nicht zugeordneter Einträge.
- Englische und deutsche Oberfläche, dauerhafte datensparsame KI-Hilfe,
  offizielle GitHub- und Discord-Links, kompakte Backup-Ansicht und vier
  Darstellungsvarianten: Liquid Glass, Full Glass, Graphite & Lime und Midnight.

## Screenshots

<table>
  <tr>
    <td align="center"><a href="docs/images/overview.png"><img src="docs/images/overview.png" width="280" alt="CodexVault Übersicht"></a><br><sub>Übersicht und KI-Hilfe</sub></td>
    <td align="center"><a href="docs/images/backup.png"><img src="docs/images/backup.png" width="280" alt="CodexVault Backup"></a><br><sub>Normales Backup</sub></td>
    <td align="center"><a href="docs/images/full-backup.png"><img src="docs/images/full-backup.png" width="280" alt="CodexVault erweiterte Backup-Ansicht"></a><br><sub>Erweiterte Backup-Ansicht</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/images/restore.png"><img src="docs/images/restore.png" width="280" alt="CodexVault Wiederherstellung"></a><br><sub>Wiederherstellung</sub></td>
    <td align="center"><a href="docs/images/archive.png"><img src="docs/images/archive.png" width="280" alt="CodexVault Archiv"></a><br><sub>Archiv</sub></td>
    <td align="center"><a href="docs/images/settings.png"><img src="docs/images/settings.png" width="280" alt="CodexVault Einstellungen"></a><br><sub>Einstellungen und Themes</sub></td>
  </tr>
</table>

Eine kompakte Vorschau anklicken, um das datenschutzbereinigte Original in voller Größe zu öffnen.

## Dokumentation

- [Deutsches Handbuch (PDF)](docs/CodexVault-Handbuch-DE.pdf)
- [English manual (PDF)](docs/CodexVault-Manual-EN.pdf)
- [Projektkontext für neue Codex-Chats](PROJECT_CONTEXT.md)
- [Aktuelle Entwicklungsaufgaben](NEXT_STEPS.md)

## Voraussetzungen und lokaler Start

CodexVault benötigt macOS 26 und Xcode 26.6 oder neuer. App, lokale
Bundle-Skripte und Verpackung verwenden nur macOS-/Xcode-Werkzeuge einschließlich
`/bin/bash`; Homebrew ist nicht erforderlich. Nur der optionale PDF-Handbuch-
Generator benötigt zusätzlich Python 3 mit `reportlab`.

Zum lokalen Starten des Swift Packages:

```zsh
swift run
```

Für lokale Bundles stehen die Skripte in `Scripts/` bereit:

```zsh
Scripts/build-development.sh
Scripts/build-beta.sh
Scripts/build-final.sh
```

Die Skripte bauen ausschließlich lokal und veröffentlichen keine App.

## Gatekeeper-Hinweis für Beta- und Final-Builds

CodexVault-Beta- und -Final-Builds sind bewusst ad-hoc signiert und nicht
notarisiert. macOS kann den ersten Start deshalb blockieren. Die DMG (empfohlen)
oder das ZIP nur aus dem offiziellen Release laden. Die DMG öffnen und die App
auf den enthaltenen Link **Applications** ziehen.

Wenn Gatekeeper CodexVault auf einer aktuellen macOS-Version blockiert:

1. `CodexVault.app` einmal normal zu öffnen versuchen, damit macOS den blockierten Start registriert.
2. **Systemeinstellungen → Datenschutz & Sicherheit** öffnen und zum Bereich **Sicherheit** scrollen.
3. Bei CodexVault auf **Dennoch öffnen** klicken.
4. Die Warnung mit **Öffnen** bestätigen und bei Bedarf authentifizieren.

Die Option **Dennoch öffnen** wird nach einem blockierten Startversuch nur für begrenzte Zeit angezeigt. Gatekeeper nur für eine CodexVault-Version übersteuern, die aus dem offiziellen GitHub-Release stammt. Dadurch wird nur für diese konkrete App eine Ausnahme angelegt; Gatekeeper wird nicht systemweit deaktiviert.

Siehe [Apples Anleitung zum sicheren Öffnen von Apps](https://support.apple.com/102445).
Jede Veröffentlichung enthält einen eigenen Datenschutzbericht mit den
SHA-256-Prüfsummen beider Release-Artefakte.

## Datenschutz und Veröffentlichungen

CodexVault arbeitet lokal. Normale Backups schließen typische Geheimnisse und
Build-Artefakte aus. Vollständige Backups können sensible lokale Codex-Daten
enthalten und gehören deshalb nur in ein vertrauenswürdiges Ziel.

Dev-App-Bundles werden niemals verpackt oder veröffentlicht. Jede separat
beauftragte Beta- oder Final-Veröffentlichung enthält immer DMG (mit
**Applications**-Link), ZIP und einen fertigen Datenschutzbericht mit beiden
SHA-256-Prüfsummen als separaten Release-Anhang. Die Vorlage steht in
[docs/RELEASE_PRIVACY_REPORT_TEMPLATE.md](docs/RELEASE_PRIVACY_REPORT_TEMPLATE.md).

## Community

Fragen, Feedback und Diskussionen sind auf [Discord](https://discord.gg/Zy93AaYFaj) willkommen.

## Lizenz

CodexVault steht unter der [GNU GPL v3.0](LICENSE).
