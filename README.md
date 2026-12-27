# AWTRIX NG PV-Indikatoren – Home Assistant Blueprint

[![Blueprint in Home Assistant öffnen](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FleschNUX%2Fhomeasstistant-blueprints-pv-indicator%2Fblob%2Fmain%2Fawtrix_ng_pv_indicator.yaml)

Blueprint, der die drei Indikatoren einer **AWTRIX-NG**-Uhr (zum Beispiel Ulanzi TC001) abhängig von PV-Überschuss und Netzbezug steuert. Er sendet direkt per MQTT und braucht kein Hilfsskript wie `script.awtrix_indicator`.

## Funktionen

| Indikator | Bedingung (Standard) | Farbe (Standard) |
|---|---|---|
| 1 (oben) | Einspeisung über 2000 W | Gelb (251, 243, 9) |
| 2 (Mitte) | Einspeisung über 500 W bis einschließlich 2000 W | Lila (152, 42, 188) |
| 3 (unten) | Netzbezug über 500 W | Rot (251, 45, 9) |
| 3 (unten) | Einspeisung unter 300 W | Orange (255, 64, 21) |

Alle Schwellwerte, Farben, Fade- und Blink-Intervalle lassen sich im Blueprint einstellen.

- Der Netzbezug hat bei Indicator 3 Vorrang vor „kein Überschuss“.
- Es wird nur gesendet, wenn sich die Stufe eines Indikators ändert, sowie beim Start von Home Assistant. Das verhindert, dass der Fade bei jeder Sensoraktualisierung neu startet.
- Die Zustände `unavailable` und `unknown` werden ignoriert.
- Zum Ausschalten sendet der Blueprint `{}` an das jeweilige Topic.

## Voraussetzungen

- AWTRIX NG auf der Uhr, verbunden mit einem MQTT-Broker
- MQTT-Integration in Home Assistant, eingerichtet für denselben Broker
- Zwei Leistungssensoren in Watt:
  - Einspeisung (Leistung ins Netz)
  - Netzbezug (Leistung aus dem Netz)
- Liefern deine Sensoren kW, passe die Schwellwerte entsprechend an.

## Installation

1. Klicke auf den Button oben, bestätige den Import in Home Assistant und speichere den Blueprint.
2. Alternativ legst du die Datei `awtrix_ng_pv_indicator.yaml` unter  
   `config/blueprints/automation/DEIN_USER/` ab und lädst die Blueprints neu.
3. Erstelle unter Einstellungen → Automationen → Blueprints eine Automation daraus.
4. Wähle Einspeisung, Netzbezug und den MQTT-Präfix der Uhr. Der Standard ist `awtrixNG`.

## Einstellungen

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `supplied_entity` | – | Sensor Einspeisung (W) |
| `absorbed_entity` | – | Sensor Netzbezug (W) |
| `mqtt_prefix` | `awtrixNG` | MQTT-Präfix der Uhr |
| `fade_ms` | 1100 | Fade-Intervall, 0 = aus |
| `blink_ms` | 0 | Blink-Intervall, 0 = aus |
| `i1_min` | 2000 | Indicator 1 an über … W |
| `i2_min` / `i2_max` | 500 / 2000 | Indicator 2 an über `i2_min` bis einschließlich `i2_max` |
| `i3_grid_min` | 500 | Indicator 3 rot über … W Netzbezug |
| `i3_low_max` | 300 | Indicator 3 orange unter … W Einspeisung |
| `c1`, `c2`, `c3_grid`, `c3_low` | siehe oben | Farben als RGB |

## Hinweise zur Migration

Dieser Blueprint ersetzt vier ältere Automationen („Indicator_PV_Uberschuss“, „PV Indikator Netzbezug“, „PV Indikator_kein_Ueberschuss“ und „Indicator PV kleiner Uberschuss 500W“). Er behebt folgende Fehler:

- Das alte Hilfsskript nutzte das AWTRIX-3-Topic `awtrix/indicator{n}` und das Feld `fade`. AWTRIX NG erwartet `<Präfix>/cmd/indicators/1…3` mit `color`, `blinkMs` und `fadeMs`.
- Indicator 3 wurde von zwei Automationen gesteuert, die sich gegenseitig ausschalteten.
- Der Netzbezug-Indikator hatte keinen Aus-Zweig.
- Zwischen 1000 und 2000 W leuchtete kein Indikator. Der Standard für Indicator 2 deckt jetzt 500–2000 W ab.
- Der Fade startete bei jeder Wertänderung neu.

Deaktiviere oder lösche die vier alten Automationen, bevor du den Blueprint aktivierst, sonst steuern sie weiter dieselben Indikatoren.

## Fehlersuche

- **Nichts passiert:** Prüfe in den MQTT-Einstellungen der Uhr den Präfix und teste in Home Assistant unter Entwicklerwerkzeuge → Aktionen `mqtt.publish` mit Topic `awtrixNG/cmd/indicators/1` und Payload `{"color":"#FF0000"}`.
- **Indikator geht nicht aus:** Das Topic muss `…/cmd/indicators/N` heißen. Der Blueprint sendet dafür `{}`.
- **Ungültiger Befehl:** AWTRIX NG meldet abgelehnte Befehle auf einem eigenen Topic. Das hilft bei der Fehlersuche.

## Credits

- Firmware: [AWTRIX NG](https://blueforcer.github.io/awtrix-ng/) von Blueforcer
