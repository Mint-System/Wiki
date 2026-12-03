---
kind: howto
section: process
---

## Modul-Repo erstellen

Arbeittschritte:

- Öffnen <https://github.com/organizations/Mint-System/repositories/new> und `Odoo-Apps-$REPO` erstellen
- Öffnen `Odoo-Build` Projekt in Terminal
- Erstellen Repo mit `task create-repo addons/$REPO`
- Hinzufügen Repo zu `.gitmodules` gemäss Ausgabe
- Navigation in das Repo `cd addons/$REPO` und committen
- Speichern `.gitmodules` mit `task save-version` und committen

## Modul implementieren

Arbeitsschritte:

- Modul anhand Spezifikation erstellen `task create-module addons/$REPO/$MODULE`
- Modul-Ressourcen mit den `generate-module-*`-Befehlen generieren
- Modul-Funktionalität gemäss Spezifikation implementieren
- Entwicklungsumgebung starten und Modul testen `task start source`
