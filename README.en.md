<p align="center">
  <img src="docs/img/banner-en.png" alt="MMSdock — OpenDeck plugin for the Mars Gaming MSD-ONE" width="100%">
</p>

<p align="center"><a href="README.md">Français</a> · <b>English</b></p>

# MMSdock

**MMSdock** makes your **Mars Gaming MSD-ONE** work in [OpenDeck](https://github.com/ninjadev64/OpenDeck) and adds everything it is missing: clock, weather, calendar, sound control, macros, animated GIFs, a wallpaper across all 18 keys, light effects, themes… all configured from **one single window**, with no config file to edit.

One plugin to install. The old separate plugins (audio, weather, clock, image/GIF, profile switch, monitor input, app launcher) are all built in.

## Install in 2 minutes

1. Download **`MMSdock.plugin.zip`** from [Releases](../../releases/latest).
2. In OpenDeck: **Plugins → Install from file**.
3. Uninstall any **AKP153** / **MGDC** plugin (they claim the same device) and the old separate plugins listed above.
4. Plug in the MSD-ONE and drag the actions from the **MMSdock** category onto your keys.

Open the settings with the gear icon next to MMSdock in OpenDeck's *Plugins* tab. Everything saves automatically.

## 20 actions

<p align="center"><img src="docs/img/actions-en.png" alt="The 20 MMSdock actions" width="100%"></p>

**8 MMSdock actions** — *Clock* (any country, 12/24 h, fully styled) · *Precise Weather* (Open-Meteo, free, no key; several views per press) · *Agenda* (next event with countdown from an iCal link or .ics file; recurring events supported) · *Image / GIF* (still or animated) · *Chained Macro* (up to 50 steps: shortcuts, apps, waits; press again to stop) · *Open an Application* (app, file, URL, `steam://…`) · *Open a Profile* · *Switch Monitor Input* (DDC/CI).

**12 audio actions (Windows)** — Volume +, Volume −, Mute, Master (animated bars), Mic mute, Fixed volume, Play/Pause, Now playing (scrolling), Previous, Next, Switch output, Sound settings. Smart target: browser tab, the app that is playing, or system volume.

## Highlights

- **Animated wallpaper**: one GIF spread over the 18 keys as a single 6 × 3 screen.
- **Light effects** on startup, shutdown, profile change and wake: 8 shapes, 10 palettes, custom 2–4 colour palette, trail, *Test* button.
- **3 page themes** (Liquid glass, Christmas, Monochrome) and **4 icon themes** including a fully **Custom** editor.
- **Sleep** (turn off or dim, with an image or the time across the whole screen), **brightness** with a day/night schedule, screen off when Windows is locked.
- **Gestures**: long press and double press via virtual key rows.
- **Backup & restore** in a single .zip with preview and automatic safety copy.
- **Signed automatic updates** (Install now / Later / Skip).
- **Browser extension** (Brave, Chrome, Edge): per-tab volume and a small control panel.
- Interface in **English and French**, chosen automatically from the Windows language, or manually in *Appearance → Language*.
- The settings page is served on your computer only (127.0.0.1).

<p align="center"><img src="docs/img/settings-language-en.png" alt="Language selector in Settings › Appearance" width="85%"></p>

<p align="center"><img src="docs/img/icon-themes-en.png" alt="Icon themes" width="100%"></p>

## Good to know

- Audio actions, monitor input switching and automatic update installation are **Windows** features.
- The **first-generation MSD-ONE** does not report key release, so long press cannot work on it; use double press.
- The device USB link carries about **30 key images per second**: a full-screen GIF can look choppy; a GIF with a large static area stays smooth.
- A calendar's secret address is stored in the key settings and therefore in backups: do not share a backup file.

## License

**GPL-3.0** (see [LICENSE](LICENSE)). Based on [opendeck-akp153](https://github.com/4ndv/opendeck-akp153) by Andrey Viktorov, through the `mirajazz` library. Weather by [Open-Meteo](https://open-meteo.com). Developer notes: [docs/DEVELOPPEMENT.md](docs/DEVELOPPEMENT.md).
