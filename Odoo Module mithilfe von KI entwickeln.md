---
section: blog
kind:
draft: true
title:
---

> Wir helfen Odoo-Kunden ihre eigenen Module mit KI zu bauen.

Die Art und Weise wie Odoo implementiert und erweitert wird, verändert sich aktuell in mehrere Dimensionen. Mit KI ist möglich, was bis anhin aufwändig war:

- Ein Odoo Modul entwickeln und in Betrieb nehmen
- Datenmigrationen nach Odoo durchführen
- Odoo Oberfläche, Berichte und Dashboards den Bedürfnissen anpassen

Als Odoo Implementations-Partner hat Mint System das nötige Wissen dazu aufgebaut und verkauft es als Dienstleistung. Mit KI als Odoo Implementations-Partner wird die Rolle von Mint System in Frage gestellt.

Nun arbeiten wir auch intern schon länger mit KI und haben unsere Entwicklungs- sowie Implementationsprozesse dementsprechend angepasst. Vom Wissen und unserer Erfahrung im Umgang mit KI-Tools sollen unsere Kunden profitieren.

Nun wie sieht das konkret aus. Eine Ergänzung zu den genannten Beispielen:

- Für die Entwicklung von Odoo Modulen erstellen wir Spezifikationen und übergeben die Implementation dem Agenten
- Für die Datenmigration lassen wir sog. Jupyter-Notebooks generieren und erhalten damit ausführbare Programme
- Anhand unseres Snippet-Katalog kann KI die Odoo Oberfläche, Berichte und Dashboards anpassen

In unseren KI-gestützten Entwicklungsprozess lösen wir Probleme, die viele KI-Modelle ausser acht lassen:

**Engeering: Verhindern Einsatz von Anti-Patterns**

Wenn LLMs Code generieren, dann liegt die Qualität des Codes im Durchschnitt. Funktional erfüllt er die Kriterien, weisst jedoch viele Qualitätsmängel auf. Erst mit der Zeit werden die Mängel spürbar. Im Kontext von KI heisst das mehr Tokens und höhere Kosten um den Code anzupassen und in Stand zu halten.

**Finanzen: Reduktion der technischen Schulden**

Mit KI wird in einer Codebase mehr Code produziert als entfernt wird. Die technischen Schulden der Systeme nehmen damit rasant zu. Ideen und Impulse lassen sich mit KI ohne Prüfung und Validierung umsetzen. Wir fordern bei der Entwicklung eine Validierung des Lösungsansatzes ein und geben Anweisungen damit nur die benötigten Funktionalitäten eingebaut werden. 

**Organisation: Aufforderung zur technischen Review**

KI kann (und wir nie) Verantwortung tragen können. In unserem Entwicklungsprozess bleibt alles nachvollziehbar. Es wird festgehalten wer der Author eines Prompts ist, welche Änderungen dieser Prompt gemacht hat und welche Ressourcen zur Umsetzung verwendet wurden. Der Author wird zur einer Review aufgefordert und muss die Resultate explizit bestätigen.

## Vom Prototyp zum OCA-Standard

Schauen wir uns die Modul-Entwicklung genauer an. Die [Modul-Architektur](https://wiki.mint-system.ch/odoo-modul-architektur/) von Odoo macht das System so erfolgreich. Das System lässt sich mit Modulen ganz einfach erweitern und anpassen. Bei der Entwicklung von Modulen geniesst man viel Freiheit. Odoo prüft lediglich das Manifest, also die Metadaten eines Moduls. Odoo prüft die Qualität des Codes nicht, entsprechend gross sind die Qualitätsunterschiede der einzelnen Module.

Ähnlich wie beim 3-Druck eignet sich KI besonders gut für das Prototyping von Modulen. Für den produktiven Einsatz muss das Modul "gehärtet" werden. Mint System strebt den Qualitätsstandard der Odoo Community Association (OCA) an. Dieser gilt als Goldstandard in der Modul-Entwicklung.

## Setup für die KI-gestützte Modul-Entwicklung

## Workflow aus Sicht des Kunden

## Wartung aus Sicht Mint System