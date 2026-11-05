# Nächste Schritte – CodexVault

Stand: 5. November 2026

## Offener Vorschlag: Codex- und MCP-Sicherungen

CodexVault soll geprüft und bei Eignung erweitert werden, damit ein gemeinsamer Ablauf die Codex-Konfiguration und ausgewählte MCP-Server sichert. Die Sicherungen sollen getrennt bleiben und unabhängig voneinander wiederhergestellt werden können. Die Erweiterung ist noch nicht umgesetzt.

- Einen eigenen Menüeintrag für MCP-Sicherungen vorsehen, über den sich Sicherung und Wiederherstellung der MCP-Server erreichen lassen.
- Den Umfang für Codex-Einstellungen, Skills, Plugins und ausgewählte MCP-Server festlegen. Dabei auch Starthelfer, Konfigurationen, Abhängigkeiten und symbolische Links berücksichtigen, soweit sie für eine Wiederherstellung benötigt werden.
- Für ausdrücklich ausgewählte, eindeutig zugeordnete Zugangsdaten eine sichere Schlüsselbund-Sicherung und Wiederherstellung prüfen. Zugangsdaten dürfen nicht in Protokollen oder unverschlüsselten Zwischenkopien landen; vorhandene Einträge dürfen nicht unbemerkt überschrieben werden.
- Zwei auswählbare Sicherungsziele und einen Vergleich der erstellten Kopien vorsehen. Eine Aufbewahrungsregel erst nach erfolgreicher Prüfung anwenden; Löschungen müssen den bestehenden Bestätigungsregeln entsprechen.
- Eine Wiederherstellung auf demselben oder einem neuen Mac vorbereiten: Installationsort wählen, bestehende Dateien und Registrierungen schützen sowie erforderliche macOS-Berechtigungen und erneute Kontoanmeldungen erklären.
- Die Erweiterung mit synthetischen Testdaten prüfen. Bestehende Backup-Formate und Funktionen erhalten; Datenschutz, Fehlerfälle und die Wiederherstellbarkeit vor einer Veröffentlichung gesondert prüfen.

## Offene Aufgabe: Projekt-Backups und Ausschlüsse

Projekt-Backups sollen auf Wunsch vollständig möglich sein. Nutzende sollen auswählen können, ob Ausschlüsse gelten und welche Dateien oder Kategorien sie betreffen. Die Erweiterung ist noch nicht umgesetzt.

- Ausschlüsse vor der Sicherung mit Pfad und Grund anzeigen; die Auswahl für den jeweiligen Sicherungslauf verständlich machen.
- Eine vollständige Sicherung des gewählten Projektordners ermöglichen und dabei insbesondere versteckte Dateien, Versionshistorie, Abhängigkeiten, App-Pakete und symbolische Links einschließlich ihrer sicheren Wiederherstellung berücksichtigen.
- Bestehende Schutzregeln als bewusste Auswahl erhalten. Wenn vertrauliche Dateien eingeschlossen werden, vor dem Sicherungsstart klar darauf hinweisen und die vorhandene Möglichkeit zum Passwortschutz anbieten; Zugangsdaten nicht in Protokollen offenlegen.
- Die Wiederherstellung ohne Überschreiben bestehender Daten und die Integritätsprüfung mit synthetischen Projekten prüfen. Vor einer Umsetzung das Zusammenspiel mit den bestehenden Backup-Arten und der geplanten MCP-Sicherung klären.
