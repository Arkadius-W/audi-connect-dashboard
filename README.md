# Audi Connect Dashboard · Community Edition v1.2

**Independent, unofficial community project.** Not affiliated with or endorsed by AUDI AG or the Home Assistant project. Audi and model names are used for identification. The unbranded SUV illustration is AI-generated and depicts a fictional vehicle.

**Unabhängiges, inoffizielles Community-Projekt.** Keine Verbindung zur AUDI AG oder zum Home-Assistant-Projekt. Die Modellbezeichnung ist ein Beispiel. Die KI-generierte Abbildung zeigt ein fiktives Fahrzeug ohne Markenlogo.

[English guide](docs/installation-en.md) · [Deutsche Anleitung](docs/installation-de.md)

| Deutsch | English |
| --- | --- |
| ![Deutsche Vorschau](images/dashboard.png) | ![English preview](images/dashboard-en.png) |

## English

Download and extract the v1.2 ZIP. Open **dashboard-generator-en.html** locally in a modern browser. No sign-in or upload is required. The preview uses fictional readings. Select **Load example** to explore the layout. Replace all example IDs before installation. Only battery level and range are required. The English export includes English headings, labels and prompts. Native cards and live messages follow your system and vehicle settings.

Use a new empty Home Assistant dashboard and paste the full YAML into the raw configuration editor. Requires [button-card 7.x](https://github.com/custom-cards/button-card) and compatible vehicle entities. Check all controls before use. The optional [maintenance blueprint](blueprints/maintenance-warning.yaml) is a separate automation.

## Deutsch

ZIP entpacken und **dashboard-generator.html** im Browser öffnen. Über „Beispiel laden“ lässt sich die komplette Ansicht ausprobieren. Die Anzeige enthält fiktive Daten. Vor der Installation alle Beispiel-IDs ersetzen. Akkustand und Reichweite sind Pflichtfelder. Die Sprache vor dem Einrichten wählen. Die Dateien dashboard.yaml und dashboard-en.yaml sind Beispiele.

Für ein eigenes Dashboard die vollständige YAML in den Rohkonfigurationseditor eines neuen Dashboards einfügen. Benötigt werden [button-card 7.x](https://github.com/custom-cards/button-card) und kompatible Fahrzeugentitäten. Die [Inspektionserinnerung](blueprints/maintenance-warning.yaml) ist eine separate Automation.

## Privacy · Datenschutz

Distribute only the clean package. Keep personal YAML exports, logs, screenshots, account data and vehicle identifiers private. The offline generator makes no external requests. Map services may receive requests from the installed dashboard. Location and vehicle controls are optional.

Nur das unveränderte Paket weitergeben. Persönliche YAML-Exporte und Protokolle nicht veröffentlichen. Die Karte kann im installierten Dashboard externe Dienste ansprechen.

## Validation

Browser tests cover both languages, mobile layout, YAML downloads, validation and simulated controls. A full live installation test is still required. Test optional controls only on your own vehicle.

[Generator preview](images/generator-en.png) · [Bildherkunft / Image provenance](docs/image-generation.md) · [Software license](LICENSE)
