# Fedaykin Themes for Halloy

Dune-inspired themes for the [Halloy](https://halloy.chat) IRC client: 16 dark and 2 light.
An unofficial port of the [Fedaykin themes for VS Code](https://github.com/btriapitsyn/fedaykin-themes).

![Dune Arrakis Incandescent preview](previews/dune-arrakis-inc.svg)

See [all 18 previews](#previews). They are drawn from the theme colors and are not screenshots.

## Themes

### Houses and factions

| Theme | File | Description |
| --- | --- | --- |
| Dune Giedi Prime | [`dune-giedi-prime`](themes/dune-giedi-prime.toml) | Stark industrial monochrome with subtle pastel accents |
| Dune Harkonnen | [`dune-harkonnen`](themes/dune-harkonnen.toml) | Dark and industrial, with cold blues and purples |
| Dune House Atreides | [`dune-house-atreides`](themes/dune-house-atreides.toml) | Deep ocean blues, sea greens and misty grays |
| Dune Sardaukar Imperial | [`dune-sardaukar-imperial`](themes/dune-sardaukar-imperial.toml) | Imperial purple and gold with crimson |
| Dune Bene Gesserit | [`dune-bene-gesserit`](themes/dune-bene-gesserit.toml) | Midnight blues, silver and subtle gold |

### Characters

| Theme | File | Description |
| --- | --- | --- |
| Dune Muad'Dib | [`dune-muaddib`](themes/dune-muaddib.toml) | Fremen blue, royal purples and survival greens |
| Dune Fremen Sietch | [`dune-fremen-sietch`](themes/dune-fremen-sietch.toml) | **Light.** Warm beige with earth tones and water blues |

### Planets

| Theme | File | Description |
| --- | --- | --- |
| Dune Arrakis Incandescent | [`dune-arrakis-inc`](themes/dune-arrakis-inc.toml) | Warm desert tones, golden spice and sunset rose |
| Dune Sandworm | [`dune-sandworm`](themes/dune-sandworm.toml) | Sandy beiges, deep browns and electric spice blue |
| Dune Caladan Storm | [`dune-caladan-storm`](themes/dune-caladan-storm.toml) | Storm grays, ocean navy and lightning blues |
| Dune Kaitain | [`dune-kaitain`](themes/dune-kaitain.toml) | Deep ocean background with olive, amber and bright blue |
| Dune Salusa Secundus | [`dune-salusa-secundus`](themes/dune-salusa-secundus.toml) | Volcanic reds, ash grays and molten metal |
| Dune Ix Technology | [`dune-ix-technology`](themes/dune-ix-technology.toml) | Sleek metallics, circuit greens and holographic purples |

### Guild and commerce

| Theme | File | Description |
| --- | --- | --- |
| Dune Guild Navigator | [`dune-guild-navigator`](themes/dune-guild-navigator.toml) | Deep space blacks, nebula purples and spice orange |
| Dune Spacing Guild | [`dune-spacing-guild`](themes/dune-spacing-guild.toml) | Steel grays, gold accents and technology blues |

### Mystical and mental

| Theme | File | Description |
| --- | --- | --- |
| Dune Water of Life | [`dune-water-of-life`](themes/dune-water-of-life.toml) | Luminous blues, ethereal whites and purples |
| Dune Mentat | [`dune-mentat`](themes/dune-mentat.toml) | **Light.** Clean whites, Sapho reds and precise blues |
| Dune Spice Vision | [`dune-spice-vision`](themes/dune-spice-vision.toml) | Golden amber, electric blue, purples and oranges |

## Install

1. Download this repository, or just the files you want from [`themes/`](themes).
2. Copy the `.toml` files into the `themes` folder of your Halloy configuration directory:

   | System | Folder |
   | --- | --- |
   | macOS | `~/Library/Application Support/halloy/themes` or `~/.config/halloy/themes` |
   | Linux | `~/.config/halloy/themes` |
   | Linux (Flatpak) | `~/.var/app/org.squidowl.halloy/config/halloy/themes` |
   | Windows | `%AppData%\halloy\themes` |

3. Set the theme at the top of `config.toml`, before any section, then reload the configuration:

   ```toml
   theme = "dune-muaddib"
   ```

To follow your system's light or dark appearance, set one of each:

```toml
theme = { light = "dune-mentat", dark = "dune-kaitain" }
```

## Previews

<details>
<summary>Show all 18 themes</summary>

### Dune Giedi Prime

![Dune Giedi Prime preview](previews/dune-giedi-prime.svg)

### Dune Harkonnen

![Dune Harkonnen preview](previews/dune-harkonnen.svg)

### Dune House Atreides

![Dune House Atreides preview](previews/dune-house-atreides.svg)

### Dune Sardaukar Imperial

![Dune Sardaukar Imperial preview](previews/dune-sardaukar-imperial.svg)

### Dune Bene Gesserit

![Dune Bene Gesserit preview](previews/dune-bene-gesserit.svg)

### Dune Muad'Dib

![Dune Muad'Dib preview](previews/dune-muaddib.svg)

### Dune Fremen Sietch

![Dune Fremen Sietch preview](previews/dune-fremen-sietch.svg)

### Dune Arrakis Incandescent

![Dune Arrakis Incandescent preview](previews/dune-arrakis-inc.svg)

### Dune Sandworm

![Dune Sandworm preview](previews/dune-sandworm.svg)

### Dune Caladan Storm

![Dune Caladan Storm preview](previews/dune-caladan-storm.svg)

### Dune Kaitain

![Dune Kaitain preview](previews/dune-kaitain.svg)

### Dune Salusa Secundus

![Dune Salusa Secundus preview](previews/dune-salusa-secundus.svg)

### Dune Ix Technology

![Dune Ix Technology preview](previews/dune-ix-technology.svg)

### Dune Guild Navigator

![Dune Guild Navigator preview](previews/dune-guild-navigator.svg)

### Dune Spacing Guild

![Dune Spacing Guild preview](previews/dune-spacing-guild.svg)

### Dune Water of Life

![Dune Water of Life preview](previews/dune-water-of-life.svg)

### Dune Mentat

![Dune Mentat preview](previews/dune-mentat.svg)

### Dune Spice Vision

![Dune Spice Vision preview](previews/dune-spice-vision.svg)

</details>

## Credits and license

The colors and theme descriptions come from [Fedaykin Themes](https://github.com/btriapitsyn/fedaykin-themes) by FedaykinDev.
The mapping to Halloy is an adaptation. MIT licensed; the original copyright notice is kept in [LICENSE](LICENSE).
