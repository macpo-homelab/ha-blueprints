# Cover Automation (CA) – Ablauf und Bedingungen

Bezieht sich auf [cover_automation.yaml](cover_automation.yaml), Version 2026.12.04.

Die Automation läuft im Modus `queued` (max. 10). Jeder Lauf wird durch genau einen Trigger
ausgelöst. Danach prüft ein `choose` die Zweige in fester Reihenfolge: **Öffnen → Schließen →
Beschattung Start → Beschattung Ende → Belüftung → Erzwingen → Manuell → Resets**. Der erste
passende Zweig wird ausgeführt und beendet den Lauf mit `stop`.

## Grundlagen

### Globale Bedingungen (gelten für jeden Trigger)

1. Hat der Trigger einen `to_state`, darf dieser nicht ungültig sein (`unavailable`, `unknown`, …).
2. **Entire Automation Activated** (`global_condition`) ist nicht gesetzt oder `on`.
3. **Tagesfilter für Zeit-Trigger:**
   - `open_early`/`open_late` nur an Arbeitstagen, `open_*_non_workday` nur an freien Tagen
     (Sensor *Workday Today*).
   - `close_early`/`close_late` nur, wenn morgen ein Arbeitstag ist, `close_*_non_workday` nur,
     wenn morgen frei ist (Sensor *Workday Tomorrow*).
   - Ohne Arbeitstag-Sensor gelten immer die Arbeitstag-Zeiten.
   - Die Dämmerungs-Trigger `open_sun` und `close_sun` gelten an allen Tagen.
4. **Filter für die Beschattung:** `shading_start_pending_*` nur, wenn im Status-Helper
   `shading.a = 0` steht. `shading_end_pending_*` nur, wenn dort `shading.a = 1` steht.

### Zeiten des Tages

Abhängig von den Arbeitstag-Sensoren gelten die Arbeitstag-Zeiten oder die Zeiten für freie
Tage:

| Variable | Arbeitstag | Freier Tag | Entscheidet |
|---|---|---|---|
| `time_open_early_today` | `time_open_early` | `time_open_early_non_workday` | heute |
| `time_open_late_today` | `time_open_late` | `time_open_late_non_workday` | heute |
| `time_close_early_today` | `time_close_early` | `time_close_early_non_workday` | morgen |
| `time_close_late_today` | `time_close_late` | `time_close_late_non_workday` | morgen |

Daraus ergeben sich diese Phasen:

| Phase | Zeitraum |
|---|---|
| `is_opening_phase` | open_early ≤ jetzt < open_late |
| `is_daytime_phase` | open_early ≤ jetzt < close_early |
| `is_time_open_late` | open_late ≤ jetzt < close_early |
| `is_closing_phase` | close_early ≤ jetzt < close_late |
| `is_evening_phase` | jetzt ≥ close_early |
| `is_time_close_late` | jetzt ≥ close_late |
| `is_shading_allowed_window` | open_early − 1 h ≤ jetzt ≤ close_late |

Zusätzlich gibt es zwei Dämmerungs-Variablen. Sie nutzen die Sonnenhöhe (`elevation`) des
*Sun Sensor*, fest eingestellt auf die bürgerliche Dämmerung bei −6°:

| Variable | Bedingung |
|---|---|
| `environment_allows_opening` | Sonnenhöhe ≥ −6° (nach der Morgendämmerung) |
| `environment_allows_closing` | Sonnenhöhe < −6° (nach der Abenddämmerung) |

### Status-Helper (`input_text`, JSON)

| Feld | Bedeutung |
|---|---|
| `open.a` / `close.a` | Rollo gilt als geöffnet bzw. geschlossen |
| `shading.a` | Beschattung aktiv (bzw. vorgemerkt) |
| `shading.p` | Zeitpunkt der geplanten Ausführung für den Beschattungsstart (0 = nichts geplant) |
| `shading.q` | Zeitpunkt der geplanten Ausführung für das Beschattungsende (0 = nichts geplant) |
| `vpart.a` / `vfull.a` | Belüftung teilweise (gekippt) bzw. vollständig (offen) |
| `manual.a` | Manueller Eingriff erkannt |
| `*.t` | Zeitstempel der letzten Änderung des jeweiligen Felds |
| `t` | Zeitstempel der letzten Änderung des Helpers (wird für die Fahrzeit-Erkennung benötigt) |

Fast alle Zweige setzen einen gültigen Status-Helper voraus. Ohne ihn funktionieren nur Öffnen
und Schließen, und auch das nur eingeschränkt.

## Morgendliches Hochfahren

**Trigger:**
- `open_early` und `open_late` (Arbeitstag)
- `open_early_non_workday` und `open_late_non_workday` (freier Tag)
- `open_sun`: Die Sonnenhöhe steigt über −6° (Morgendämmerung).
- `ha_start` (Nachholen nach einem Neustart)

**Ergebnis:** Das Rollo öffnet zur Morgendämmerung, frühestens zur frühen und spätestens zur
späten Zeit.

**Bedingungen (alle müssen erfüllt sein):**
1. Das Rollo ist noch nicht offen: `open.a = 0` oder die Position ist nicht die Öffnungsposition.
2. Es liegt kein manueller Eingriff vor (`manual.a = 0`).
3. Heute wurde noch nicht geöffnet. Ausnahme: Der manuelle Eingriff ist älter als die letzte
   Öffnung.
4. Eine der folgenden Bedingungen ist erfüllt:
   - **Späte Zeit erreicht:** `is_time_open_late`. Das Rollo öffnet unabhängig von der Dämmerung.
   - **Frühe Zeit und Dämmerung vorbei:** `is_opening_phase` oder `is_daytime_phase`, es ist
     noch nicht Abend, **und** `environment_allows_opening` gilt.

**Aktion** (nach einer zufälligen Verzögerung):
- **Beschattung aktiv oder vorgemerkt:** Steht `shading.a = 1` oder ist `shading.p` gesetzt,
  fährt das Rollo auf die **Beschattungsposition**. Danach gilt: `open.a = 1`, `shading.a = 1`.
- **Sonst:** Es fährt auf die **Öffnungsposition**. Danach gilt: `open.a = 1`, alles andere 0.
  Das passiert nicht, wenn das Rollo bereits auf der Beschattungsposition steht.

## Beschattung

### Start

**Trigger:**
- `shading_start_pending_sun`: Der Azimut erreicht den Bereich zwischen `azimuth_start` und
  `azimuth_end`.
- `shading_start_pending_brightness`: Die Helligkeit steigt über `brightness_start`.
- `shading_start_pending_temperature`: Die Raumtemperatur steigt über `temperature_min`.
- `shading_start_pending_forecast`: Die Prognose steigt über `forecast_min`.
- `shading_start_pending_time`: 1 Stunde vor `time_open_early` bzw.
  `time_open_early_non_workday`. Damit kann die Beschattung schon vor dem Öffnen vorgemerkt
  werden.
- `shading_start_execution`: Der in `shading.p` gespeicherte Zeitpunkt ist erreicht.

**Bedingungen für den Zweig:**
1. Der Status-Helper ist gültig.
2. Die Beschattung ist noch nicht aktiv, oder es läuft keine Belüftung.
3. Es liegt kein manueller Eingriff vor (`manual.a = 0`), oder es handelt sich um den Trigger
   `shading_start_execution`.

**Startbedingungen (`shading_start_conditions`, alle müssen erfüllt sein):**
- Der Azimut liegt zwischen `azimuth_start` und `azimuth_end`.
- Die Helligkeit ist mindestens `brightness_start`.
- Die Raumtemperatur ist mindestens `temperature_min`.
- Die Prognose ist mindestens `forecast_min`.

Ein Sensor mit ungültigem Wert verhindert den Start.

**Ablauf:**
1. **Vormerken:** Ein Trigger `*_pending_*` löst aus und die Startbedingungen sind erfüllt.
   Außerdem ist noch nichts vorgemerkt und `is_shading_allowed_window` gilt. Dann wird
   `shading.a = 1` gesetzt und `shading.p` auf jetzt + `shading_waitingtime` (Standard 300 s).
2. **Ausführen:** `shading_start_execution` löst aus und die Startbedingungen sind weiterhin
   erfüllt.
   - **Fenster offen oder gekippt:** Das Rollo fährt nicht. Gespeichert wird `shading.a = 1` und
     `vfull = 1`.
   - **Rollo steht über der Beschattungsposition:** Es fährt auf die **Beschattungsposition**.
   - **Rollo ist geschlossen** (`close.a = 1`): Es wird nur `shading.a = 1` gespeichert. Beim
     Öffnen am Morgen fährt das Rollo dann auf die Beschattungsposition.
3. **Startbedingungen nicht mehr erfüllt:**
   - **Innerhalb von open_early bis close_late:** Die Wartezeit beginnt von vorn
     (`shading.p` wird neu gesetzt).
   - **Außerhalb dieses Zeitraums:** Die Beschattung wird abgebrochen (`shading.a = 0`).

### Ende

**Trigger:**
- `shading_end_pending_sun`: Der Azimut steigt über `azimuth_end`.
- `shading_end_pending_brightness`: Die Helligkeit fällt unter `brightness_end`.
- `shading_end_pending_temperature`: Die Raumtemperatur fällt unter `temperature_min`.
- `shading_end_pending_forecast`: Die Prognose fällt unter `forecast_min`.
- `shading_end_execution`: Der in `shading.q` gespeicherte Zeitpunkt ist erreicht.

**Bedingungen für den Zweig:**
1. Der Status-Helper ist gültig.
2. Es liegt kein manueller Eingriff vor.
3. Das Rollo gilt nicht als geschlossen (`close.a = 0`).
4. Die Beschattung ist aktiv (`shading.a = 1`), oder das Rollo steht auf der Beschattungsposition.
5. Das Rollo steht nicht auf der Schließposition.

**Endbedingungen (`shading_end_conditions`, eine genügt):**
- Der Azimut liegt außerhalb von `azimuth_start` bis `azimuth_end`.
- Die Helligkeit liegt unter `brightness_end`.
- Die Raumtemperatur liegt unter `temperature_min`.
- Die Prognose liegt unter `forecast_min`.

Ein Sensor mit ungültigem Wert zählt nicht als Grund zum Beenden.

**Ablauf:**
1. **Vormerken:** `shading.q` wird auf jetzt + 120 s gesetzt (feste Wartezeit).
2. **Ausführen:** Die Endbedingungen sind weiterhin erfüllt.
   - **Fenster offen oder gekippt und Rollo unter der Lüftungsposition:** Das Rollo fährt nicht.
     Gespeichert wird `shading.a = 0` und `vfull = 1`.
   - **Fenster gekippt:** Das Rollo fährt auf die **Lüftungsposition**.
   - **Sonst:** Das Rollo fährt auf die **Öffnungsposition**.
3. **Endbedingungen nicht mehr erfüllt:** `shading.q` wird zurückgesetzt und die Beschattung
   bleibt aktiv.

### Reset

Um **23:55 Uhr** werden `shading.a`, `p` und `q` auf 0 gesetzt.

## Belüftung

### Über Fensterkontakte

**Trigger:**
- `contact_opened_changed`: Der Kontakt *Contact Open Sensor* ändert sich.
- `contact_tilted_changed`: Der Kontakt *Contact Tilted Sensor* ändert sich.

Der neue Zustand muss `contact_delay` lang stabil sein.

**Bedingungen:** Der Status-Helper ist gültig, und der alte und der neue Zustand sind gültig.
Nach einer weiteren Wartezeit von `contact_delay` wird der aktuelle Zustand neu gelesen.

**Aktion:**

| Situation | Weitere Bedingung | Aktion | Status |
|---|---|---|---|
| Fenster **offen** | Rollo nicht auf Öffnungsposition | **Öffnungsposition** (Aussperrschutz, zu jeder Uhrzeit) | `vfull = 1` |
| Fenster **gekippt** (nicht offen) | Rollo unter oder auf der Lüftungsposition, oder vorher `vfull` und Rollo darüber | **Lüftungsposition** | `vpart = 1` |
| Fenster **zu**, Beschattung aktiv | vorher Belüftung oder Rollo auf Lüftungs-/Öffnungsposition, kein manueller Eingriff | **Beschattungsposition** | `vpart`/`vfull = 0` |
| Fenster **zu**, Status „offen“ | wie oben, keine Beschattung aktiv | **Öffnungsposition** | `vpart`/`vfull = 0` |
| Fenster **zu**, Status „geschlossen“ | wie oben | **Schließposition** | `vpart`/`vfull = 0` |

Ein manueller Eingriff blockiert nur die Rückkehr nach dem Schließen des Fensters, nicht das
Öffnen bzw. Kippen.

### Zusammenspiel mit Schließen und Beschattung

- **Schließen bei offenem Fenster:** Das Rollo bleibt oben. Gespeichert wird `close.a = 1` und
  `vfull = 1`. Wird das Fenster geschlossen, fährt das Rollo zu.
- **Schließen bei gekipptem Fenster:** Das Rollo fährt auf die Lüftungsposition. Gespeichert
  wird `close.a = 1` und `vpart = 1`.
- **Start oder Ende der Beschattung bei offenem oder gekipptem Fenster:** Siehe Abschnitt
  Beschattung.

### Erzwungen

- **Force Ventilation `on`:** Das Rollo fährt auf die Lüftungsposition. Der Status bleibt
  unverändert.
- **Force Shading `on`:** Das Rollo fährt auf die Beschattungsposition. Der Status bleibt
  unverändert.
- **Wieder `off`:** Das Rollo kehrt anhand des Status zurück. Die erste passende Regel gilt:
  1. volle Belüftung (`vfull`) → Öffnungsposition (Aussperrschutz)
  2. teilweise Belüftung (`vpart`) → Lüftungsposition
  3. geschlossen → Schließposition
  4. Beschattung → Beschattungsposition
  5. offen → Öffnungsposition

  Vor der Fahrt wird der Zeitstempel `t` gesetzt, damit die Fahrt nicht als manueller Eingriff
  erkannt wird.

## Abendliches Herunterfahren

**Trigger:**
- `close_early` und `close_late` (morgen ist ein Arbeitstag)
- `close_early_non_workday` und `close_late_non_workday` (morgen ist frei)
- `close_sun`: Die Sonnenhöhe fällt unter −6° (Abenddämmerung).
- `ha_start` (Nachholen nach einem Neustart)

**Ergebnis:** Das Rollo schließt zur Abenddämmerung, frühestens zur frühen und spätestens zur
späten Zeit.

**Bedingungen (alle müssen erfüllt sein):**
1. Das Rollo ist noch nicht geschlossen: `close.a = 0` oder die Position ist nicht die
   Schließposition.
2. Seit `time_close_early_today` wurde noch nicht geschlossen. Ausnahme: Der manuelle Eingriff
   ist älter als das letzte Schließen.
3. Eine der folgenden Bedingungen ist erfüllt:
   - **Späte Zeit erreicht:** `is_time_close_late`. Das Rollo schließt unabhängig von der
     Dämmerung.
   - **Frühe Zeit und Dämmerung vorbei:** `is_closing_phase` oder `is_evening_phase`, **und**
     `environment_allows_closing` gilt.

Ein manueller Eingriff am Tag blockiert das Schließen **nicht**. Öffnet man das Rollo aber
abends von Hand, nachdem die CA es bereits geschlossen hat, bleibt es bis zum nächsten Tag offen.

**Aktion:**
1. **Fenster offen:** Aussperrschutz. Das Rollo fährt nicht, nur der Status wird gespeichert
   (`close.a = 1`, `vfull = 1`).
2. **Fenster gekippt:** Das Rollo fährt auf die **Lüftungsposition** (`close.a = 1`, `vpart = 1`).
3. **Rollo steht schon auf oder unter der Zielposition:** Das gilt auch, wenn die
   Beschattungsposition nicht über der Schließposition liegt. Dann wird nur der Status
   gespeichert.
4. **Sonst:** Nach einer zufälligen Verzögerung fährt das Rollo auf die **Schließposition**.
   Danach gilt: `close.a = 1`, alles andere 0.

## Manuelle Eingriffe

**Trigger:** Das Attribut `current_position` des Rollos ändert sich und bleibt 60 s stabil.

**Erkennung:** Die letzte Aktion der CA liegt mehr als `drive_time` + 60 s zurück (Feld `t` im
Status-Helper), und die Position hat sich tatsächlich geändert. Dann wird `manual.a = 1`
gesetzt. Zusätzlich wird der Status passend zur neuen Position gesetzt: offen, Belüftung,
Beschattung, geschlossen oder unbekannt.

**Folgen von `manual.a = 1`:**
- Öffnen sowie Start und Ende der Beschattung sind blockiert.
- Das abendliche Schließen ist **nicht** blockiert. Es setzt `manual.a` wieder auf 0.
- Die Rückkehr nach dem Schließen des Fensters ist blockiert.

**Zurücksetzen:**
- täglich um **02:01 Uhr**
- über die Entität *Reset Manual Override*

## Sonstiges

- **Neustart (`ha_start`):** Durchläuft die Prüfungen für Öffnen und Schließen. So wird ein
  während des Neustarts verpasster Zeit-Trigger nachgeholt.
- **Konfigurationsprüfung:** Ist `check_config` aktiv und passt kein Zweig, schreibt die
  Automation Konfigurationsfehler als `info` mit dem Logger `blueprints.mp.ca` ins Log.
