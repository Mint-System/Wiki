---
kind: reference
section: infrastructure
---

[[Jenkins]] ist eine Open-Source-Automatisierungsplattform, die für das automatische Erstellen, Testen und Bereitstellen von Softwareprojekten verwendet wird. Die Plattform ermöglicht Continuous Integration (CI) und Continuous Deployment (CD), was bedeutet, dass Entwickler ihre Änderungen kontinuierlich in einem zentralen Repository integrieren können, und diese Änderungen dann automatisch getestet und bei erfolgreicher Prüfung bereitgestellt werden können.

## Servicebeschreibung

Die Wartung des Services beinhaltet diese Leistungen:

| Laufend                    | Geplant                    | Ungeplant                      |
| -------------------------- | -------------------------- | ------------------------------ |
| Tägliche Backups ausführen | Docker Image aktualisieren | Build Pipelines anpassen       |
|                            | Plugins aktualiseren       | Probleme Build Pipelines lösen |
