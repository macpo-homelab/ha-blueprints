# Home Assistant Blueprints

A collection of Home Assistant blueprints.

| Blueprint | Description | Import |
|---|---|---|
| [Cover Automation (CA)](#cover-automation-ca) | Opens, closes and shades roller shutters based on time, sun position, brightness and temperature | [![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmacpo-homelab%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fcover_automation.yaml) |

---

## Cover Automation (CA)

Cover Automation manages your covers (for example roller shutters) automatically, based on time, the position of the sun, brightness and temperature.

### Features

- Opening and closing within configurable time windows, with separate times for workdays and non-workdays. Within the window, civil twilight (sun elevation −6°) decides; at the late time the cover moves anyway
- Sun shading based on sun azimuth (east/west), brightness, room temperature and the day's forecast high temperature: it starts when **all** conditions are met and ends as soon as **one** no longer is
- Missed time triggers are caught up after a Home Assistant restart
- Waiting time before shading starts, so the motor isn't moved too often
- Ventilation position when a window or door is tilted
- Lockout protection: the cover isn't closed and shading isn't started while a door or window is open
- Detects manual position changes and doesn't override them; can be reset with a switch
- Random drive delay, so all covers don't start at the same time
- Optional switches to turn off the whole automation (for example a party mode), force shading or force ventilation

### Requirements

- Home Assistant **2025.10.0** or newer
- A cover (roller shutter **without tilt**) that provides the `current_position` attribute
- An `input_text` helper **for each cover** (see below)
- Binary sensors for "workday today" and "workday tomorrow", for example from the [Workday integration](https://www.home-assistant.io/integrations/workday/)
- The [Sun integration](https://www.home-assistant.io/integrations/sun/) (`sun.sun`)
- A brightness sensor (lx), used for shading
- An indoor temperature sensor
- A sensor with the forecast high temperature of the day
- Optional: binary sensors for an open door/window and for a tilted window

### Installation

1. Click the **Import** button above, or go to **Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste this URL:
   ```
   https://github.com/macpo-homelab/ha-blueprints/blob/main/blueprints/cover_automation.yaml
   ```
2. Create the status helper (see below).
3. Create an automation from the blueprint and fill in the inputs.

### Creating the status helper

CA saves its last state (opened, closed, shaded, ventilation, manual change) as JSON in a text helper. You need **one separate helper per cover**.

1. Go to **Settings → Devices & Services → Helpers → Create Helper → Text**.
2. Choose a name, for example `CA Status Living Room`.
3. Set **Maximum length** to **254**. The default of 100 is too short.
4. Pick this helper as the **Status Helper** in the automation.

You don't need to fill the helper in. CA writes it the first time it runs.

### Notes

- **Positions:** 0 % = closed, 100 % = open. Brightness start must be above brightness end.
- **Manual change:** If you move a cover by hand, CA detects it and stops opening and shading that cover. Closing in the evening still happens, unless you opened the cover by hand after it was closed that evening. The block is lifted every day at 02:01 or by the optional *Reset Manual Override* switch.
- **Drive time:** Within this time CA assumes it made the last position change itself. Set it to at least the time your cover needs to move all the way.
- **Detailed logic:** All triggers, conditions and actions are described in [cover_automation.md](blueprints/cover_automation.md) (German).

### Changelog

#### 2026.12.04

- **Changed:** Opening and closing now follow civil twilight (sun elevation −6°) instead of the brightness sensor. Brightness start/end are only used for shading now.
- **Changed:** Shading starts only when azimuth, brightness, room temperature and forecast are **all** met, and only during the day. It ends as soon as one of them is no longer met. Before, a single condition was enough to start.
- **Changed:** A manual change no longer blocks closing in the evening.
- **Changed:** Triggers use time and numeric state triggers instead of templates. Workday and non-workday times have their own triggers.
- **Added:** Missed opening/closing is caught up after a Home Assistant restart.
- **Fixed:** The random drive delay between several covers could fail with small values.

#### 2026.12.01

- **Fixed:** The shading end checks were never filtered correctly, because a wrong trigger name was checked. They now only run while shading is active.
- **Changed:** The blueprint moved to GitHub. If you imported it from another source, import it again from the URL above.
- **Changed:** The two version numbers inside the blueprint now match.

#### 2026.09.01

- First public release.

---

## Support

Found a bug or have an idea? Please open an [issue](https://github.com/macpo-homelab/ha-blueprints/issues).

If you like this blueprint: [Buy me a Coffee](https://buymeacoffee.com/macpo) · [GitHub Sponsors](https://github.com/sponsors/macpo)

## License

[MIT](LICENSE)
