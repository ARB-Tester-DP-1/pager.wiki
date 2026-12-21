# ESP32-Pager – Wiki

Ein selbst gebauter Pager auf Basis eines ESP32. Nachrichten werden über eine Website abgeschickt und erreichen den Pager auf zwei Wegen: über **Mobilfunk (LTE-M)** und zusätzlich über **433-MHz-Funk**. Der Pager vibriert, blinkt, zeigt den Text an und schickt per Tastendruck eine Quittung zurück.

> **Kein Meldeempfänger-Ersatz.** Privates Lern- und Bastelprojekt, nicht für sicherheitskritische Alarmierung. Siehe [Rechtliches](Rechtliches).

```mermaid
flowchart LR
    B[Website] --> M[(MQTT-Broker)]
    M -- LTE-M --> P[📟 Pager]
    M --> F[Funksender] -. 433 MHz .-> P
    P -- Quittung --> M
```

## Wo anfangen?

| Ich möchte … | Seite |
|---|---|
| das System **ohne Hardware ausprobieren** | [Schnellstart](Schnellstart) · [Simulator](Simulator) |
| verstehen, **wie es funktioniert** | [Architektur](Architektur) |
| eine **Hardware-Variante wählen** | [Hardware-Varianten](Hardware-Varianten) |
| den Pager **bauen** | [Bauanleitung C3](https://github.com/ARB-Tester-DP-1/pager/blob/main/docs/ANLEITUNG_C3.md) · [Bauanleitung LilyGO](https://github.com/ARB-Tester-DP-1/pager/blob/main/docs/ANLEITUNG_LILYGO.md) |
| wissen, **was fertig ist** | [Stand und Roadmap](Roadmap) |
| ein **Problem lösen** | [Fehlersuche](Fehlersuche) · [FAQ](FAQ) |

## Alle Seiten

**Grundlagen**
- [Architektur](Architektur) – Aufbau, Nachrichtenablauf, Entwurfsentscheidungen, Fehlerfälle
- [Schnellstart](Schnellstart) – lokal testen, bauen, betreiben

**Hardware**
- [Hardware-Varianten](Hardware-Varianten) – C3 oder LilyGO
- [Hardware C3](Hardware-C3) – Bauteile, Schaltungen, Pinbelegung
- [Hardware LilyGO](Hardware-LilyGO) – Board, PMU, Pinbelegung
- [Stromverbrauch](Stromverbrauch) – Strombudget, Schlafmodi, Messen
- [Einkaufsliste](Einkaufsliste)

**Software**
- [Firmware](Firmware) – Aufbau, Build, Konfiguration
- [MQTT-Protokoll](MQTT-Protokoll) – Themen und Nachrichtenformate
- [Website](Website) – Funktionen, Konfiguration, Betrieb
- [Server und Broker](Server-und-Broker) – Mosquitto, TLS, Benutzer
- [Funkweg 433 MHz](Funk-433-MHz) – Protokoll, Taktung, Funksender
- [Konzept Mobilfunk](Konzept-Mobilfunk) – SIM, Erreichbarkeit, Datenbudget, Schlafmodi, Testplan
- [Konzept Funk](Konzept-Funk) – Sendezeit, Link-Budget, Paketformat v2, Testplan
- [Tests und CI](Tests-und-CI)
- [Simulator](Simulator) – simulierter Pager zum Testen ohne Hardware

**Betrieb und Projekt**
- [Sicherheit](Sicherheit)
- [Fehlersuche](Fehlersuche)
- [Rechtliches](Rechtliches)
- [Stand und Roadmap](Roadmap)
- [Mitwirken](Mitwirken)
- [FAQ](FAQ)
- [Glossar](Glossar)
