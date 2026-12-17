---
section: blog
kind: explain
draft: true
title:
---

> Wir helfen Odoo-Kunden ihre eigenen Module mit KI zu bauen.

Die Art und Weise wie Odoo implementiert und erweitert wird, verändert sich durch KI in mehreren Dimensionen. Mit KI ist möglich, was bis anhin aufwändig oder fehleranfällig war:

- Ein Odoo Modul entwickeln und in Betrieb nehmen
- Datenmigration nach Odoo planen und ausführen
- ODie doo Oberfläche, Berichte und Dashboards anpassen

Als Odoo Implementations-Partner haben wir das dazu benötige Wissen aufgebaut und verkauften es als Dienstleistung. Mit KI als Odoo-Implementations-Partner wird diese Dienstleistung in Frage gestellt. Inzwischen haben wir aber konkrete Antworten wie wir mit dieser neuen Spannung umgehen wollen.

Intern arbeiten bereits länger mit KI und haben unsere Entwicklungs- sowie Implementationsprozesse entsprechend angepasst. Von dieser Arbeitsweise und den Erfahrungen im Umgang mit KI profitieren unsere Kunden nur indirekt. In einem nächsten Schritt wollen wir Kunden befähigen, dass sie selbstständig und zielgerichtet KI-Tools einsetzen können.

Hier ein paar Beispiele wie KI die Arbeit mit Odoo erleichtert:

- Für die Entwicklung von Odoo Modulen erstellen wir Spezifikationen und übergeben die Implementation dem Agenten
- Für die Datenmigration lassen wir sog. Jupyter-Notebooks generieren und erhalten damit ausführbare Programme
- Anhand unseres Snippet-Katalog kann KI die Odoo Oberfläche, Berichte und Dashboards anpassen

## Achtung bei der Entwicklung mit KI

Machen wir aber noch einen Schritt zurück. Wir haben festgestellt, dass KI vielfältig eingesetzt werden kann, jedoch altbekannte Probleme beim unachtsamen Einsatz mit sich bringt:

**Engineering: Verhindern Einsatz von Anti-Patterns**

Wenn LLMs Code generieren, dann liegt die Qualität des Codes im Durchschnitt. Funktional erfüllt er die Kriterien, weisst jedoch viele Qualitätsmängel auf. Erst mit der Zeit werden die Mängel spürbar. Im Kontext von KI heisst das mehr Tokens und höhere Kosten um den Code anzupassen und in Stand zu halten.

**Finanzen: Reduktion der technischen Schulden**

Mit KI wird in einer Codebase mehr Code produziert als entfernt wird. Die technischen Schulden der Systeme nehmen damit rasant zu. Ideen und Impulse lassen sich mit KI ohne Prüfung und Validierung umsetzen. Wir fordern bei der Entwicklung eine Validierung des Lösungsansatzes ein und geben Anweisungen damit nur die benötigten Funktionalitäten eingebaut werden. 

**Organisation: Aufforderung zur technischen Review**

KI kann keine Verantwortung tragen. Damit Verantwortung übernehmen kann, müssen Änderungen im Entwicklungsprozess nachvollziehbar sein. Wir halten fest wer der Author eines Prompts ist, welche Änderungen dieser Prompt gemacht hat und welche Ressourcen (Model, Provider, Harness, Tokens, ...) zur Umsetzung verwendet wurden. Der Author wird zur einer Review aufgefordert und muss die Resultate bestätigen.

## Vom Prototyp zum OCA-Standard

Schauen wir uns die Modul-Entwicklung genauer an. Die [Modul-Architektur](https://wiki.mint-system.ch/odoo-modul-architektur/) von Odoo macht das System so erfolgreich. Das System lässt sich mit Modulen ganz einfach erweitern und anpassen. Bei der Entwicklung von Modulen geniesst man viel Freiheit. Odoo prüft lediglich das Modul-Manifest, also die Metadaten eines Moduls. Odoo prüft die Qualität des Codes nicht, entsprechend gross sind die Qualitätsunterschiede der einzelnen Module.

Ähnlich wie beim 3-Druck eignet sich KI besonders gut für das Prototyping von Modulen. Für den produktiven Einsatz muss das Modul "gehärtet" werden. Mint System strebt den Qualitätsstandard der Odoo Community Association (OCA) an. Dieser gilt als Goldstandard in der Qualität von Modulen.

## Setup für die KI-gestützte Modul-Entwicklung

Jetzt wird es technisch. Was genau sind diese Qualitätsstandards? Wie werden diese angewendet? Schauen wir uns das genauer an.

Die OCA hat eine Vorlage für Modul-Repos <https://github.com/OCA/oca-addons-repo-template>. Diese Vorlage übernehmen wir für jede Odoo Version <https://odoo.build/Development/#update-repo-template-from-oca-repo-template>. In dieser Vorlage sind sog. Linter-Konfiguration enthalten. Linter prüfen den Code nach bestimmten Merkmalen und korrigieren diese wenn möglich. 

https://github.com/Mint-System/Odoo-Apps-Server-Tools/tree/20.0

https://github.com/Mint-System/Odoo-Apps-Customer-Repo

## Workflow aus Sicht des Kunden

https://ansible.build/Guides/deploy-odoo-module-repo/

## Wartung aus Sicht Mint System
