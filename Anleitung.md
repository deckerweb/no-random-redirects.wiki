[English](User-guide) · [Startseite](Home)

![No Random Redirects – Kein URL-Roulette](https://raw.githubusercontent.com/deckerweb/no-random-redirects/main/assets/banner-github-de-1280x640.png)

Version **0.1.0** · Plugin-Voraussetzungen **WordPress 7.0+**, **PHP 8.3+** · Zufallsweiterleitungen **ab WordPress 7.2**

Erfolgreich mit WordPress 7.2 getestet.

## Downloads

- [Plugin-ZIP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-0.1.0.zip)
- [MU-Einzeldatei](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects.php)
- [Snippet-Paket](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-0.1.0-snippets.zip)

| Snippet-Manager | PHP | JSON-Import |
| --- | --- | --- |
| Code Snippets | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.json) |
| FluentSnippets | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-fluent-snippets.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-fluent-snippets.json) |
| WPCode Lite | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcode-lite.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcode-lite.json) |
| WPCodeBox 2 | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcodebox-2.php) | — |
| Scripts Organizer | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-scripts-organizer.php) | — |
| Advanced Scripts | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-advanced-scripts.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.json) |

## Erste Schritte

No Random Redirects deaktiviert die nativen Zufallsweiterleitungen ab WordPress 7.2. Das reguläre Plugin setzt laut Metadaten WordPress 7.0 und PHP 8.3 voraus. Die Zufallsweiterleitungen gibt es erst ab WordPress 7.2.

Wähle eine Installationsart.

- **Plugin** — Öffne **Plugins → Plugin hinzufügen → Plugin hochladen**, wähle das Plugin-ZIP und aktiviere No Random Redirects. Mit der Netzwerkaktivierung gilt es im gesamten Multisite-Netzwerk.
- **MU-Plugin** — Kopiere die vollständige Einzeldatei `no-random-redirects.php` direkt nach `wp-content/mu-plugins/`. Lege den Ordner bei Bedarf an. WordPress lädt die Datei automatisch für die gesamte Installation. Prüfe vor dem Kopieren die PHP- und WordPress-Version.
- **Snippet** — Entpacke das Snippet-Archiv, öffne die PHP-Datei für deinen Manager und kopiere den Inhalt in ein neues PHP-Snippet. Lass die erste Zeile `<?php` weg, wenn der Editor sie bereits vorgibt. Verwende den unten genannten websiteweiten PHP-Modus und aktiviere das Snippet. Lass Zeitpläne und Bedingungen ausgeschaltet. Prüfe bei Multisite den Ausführungsbereich für jede vorgesehene Website.

| Manager | Ausführungsbereich für PHP |
| --- | --- |
| Code Snippets | Functions (PHP), Snippet überall ausführen |
| FluentSnippets | Functions, Run Everywhere |
| WPCode Lite | PHP Snippet, Auto Insert, Run Everywhere |
| WPCodeBox 2 | PHP, automatische Ausführung, Run Everywhere |
| Scripts Organizer | PHP, Trigger Everywhere |
| Advanced Scripts | PHP, früher websiteweiter Trigger wie `plugins_loaded`, sofern in deiner Version verfügbar |

Für Code Snippets, FluentSnippets und WPCode Lite gibt es auch eigene JSON-Importdateien. In Advanced Scripts verwendest du die Code-Snippets-Datei über dessen Code-Snippets-Import. Prüfe danach den websiteweiten Ausführungsbereich und aktiviere das Snippet.

Öffne nach dem Aktivieren oder Entfernen auf jeder betroffenen Website **Einstellungen → Permalinks → Änderungen speichern**. Behalte deine bisherige Linkstruktur bei. WordPress baut so die gespeicherten Rewrite-Regeln neu auf. Leere den Seiten- oder CDN-Cache, falls er eine frühere Weiterleitung ausliefert. Normale Seiten und Weiterleitungen anderer Plugins können unter denselben Adressen weiterhin erreichbar sein.

Updates installierst du manuell über GitHub-Releases. Lade das neue Plugin-ZIP hoch, ersetze die MU-Datei oder aktualisiere das vorhandene Snippet mit der passenden Datei. Zum Wiedereinschalten der WordPress-Funktion deaktiviere das Plugin oder Snippet oder entferne die MU-Datei. Speichere danach erneut die Permalinks.

## Video-Anleitung

[![Deutsche Video-Anleitung auf YouTube ansehen](https://raw.githubusercontent.com/deckerweb/no-random-redirects/main/assets/video-preview-de.svg)](https://www.youtube.com/watch?v=zfI9spHxWew)

## Fragen nach Themen

### Was passiert mit /random/?

WordPress verwendet den nativen Zufalls-Endpunkt nicht mehr. Das gilt auch für eine übersetzte oder angepasste Random-Basis und ihre Archivvarianten. Eine normale Seite oder eine separate Weiterleitung kann unter derselben Adresse weiterhin erreichbar sein.

### Warum muss ich die Permalinks speichern?

WordPress speichert die erzeugten URL-Regeln in der Datenbank. Öffne nach der Aktivierung oder Entfernung **Einstellungen → Permalinks → Änderungen speichern**. Behalte deine bisherige Struktur bei. Wiederhole das in einer Multisite-Installation für jede betroffene Website.

### Was ändert sich in WordPress vor 7.2?

Die nativen Zufallsweiterleitungen gibt es seit 7.2. Ältere Versionen verwenden den Filter dieses Plugins noch nicht.

### Wie installiere ich Updates?

Hole dir die passende Datei aus GitHub Releases. Lade das neue Plugin-ZIP hoch, ersetze die MU-Datei oder aktualisiere das vorhandene Snippet.

### Was gilt, wenn ich Site Essentials schon verwende?

Site Essentials enthält seit Version 1.3.0 eine Einstellung für native Zufallsweiterleitungen. Verwende diese Einstellung, falls Site Essentials bereits aktiv ist. [Site Essentials](https://deckerwebplugins.com/de/plugins/site-essentials/)


## Changelog

### 0.1.0

- **Neu:** Native Zufallsweiterleitungen über den WordPress-Filter abschalten. Verfügbar als reguläres Plugin, MU-Plugin und separate Snippets.

## Hilfe und Sicherheit

[Fehler melden](https://github.com/deckerweb/no-random-redirects/issues) · [Sicherheit](https://github.com/deckerweb/no-random-redirects/blob/main/SECURITY.md) · [Website](https://deckerwebplugins.com/de/bonus/no-random-redirects/)
