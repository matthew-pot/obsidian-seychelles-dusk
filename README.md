# Seychelles Dusk

English · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

An [Obsidian](https://obsidian.md) theme in the colours of a pink beach in the Seychelles at dusk, with a light and a dark mode.

![Seychelles Dusk, light mode: a note being edited beside a canvas, with a checklist, a callout, a code block and coloured cards](images/light.png)

![Seychelles Dusk, dark mode: the same note and canvas after sunset](images/dark.png)

## Inspiration

**A song.** The theme began with "Dreaming of the Seychelles Islands" (憧れのセーシェル諸島) by the Japanese guitarist Masayoshi Takanaka, from his 1976 debut solo album *SEYCHELLES*.

**A real beach.** Its colours come from Anse Source d'Argent, on the island of La Digue in the Seychelles. I sampled photographs of the beach at dusk, area by area: dry sand, wet sand, lagoon, clouds, sky, trees and granite.

**The whole landscape.** Pink sand is the main subject, but not the only one. The jungle, the blue sky, the sea and the rocks each have a colour of their own.

## The palette

### Surfaces

The window is laid out like the view: evening clouds along the top, dry sand in the middle, wetter sand towards the edges. Code and tables are pools of lagoon water left on the sand.

| Landscape | Where | Light | Dark |
|---|---|---|---|
| Dry sand | Note | `#FEE5EE` | `#2F1825` |
| Damp sand | Sidebars | `#FDD7E6` | `#26111D` |
| Wet sand | Ribbon, inline code | `#FACBE0` | `#1F0B16` |
| Evening cloud | Tab bar, title bar | `#F3D3EF` | `#27142A` |
| Lagoon | Code, tables | `#E4F4FE` | `#182D3B` |
| Violet cloud | Quotes | `#EDE3FB` | `#31263E` |

Some of these surfaces shade gently into a neighbouring colour.

### Ten accents

Hues are angles in the OKLCH colour space.

| Accent | Motif | Hue in the photographs | Hue in the theme | Light | Dark |
|---|---|---|---|---|---|
| sand | Pink sand | 346–2° | 2° | `#A5355E` | `#E8819F` |
| glow | Afterglow on the horizon, lit rock | 38–51° | 45° | `#9F4207` | `#E7885D` |
| sun | Sky near the sun | 63–103° | 85° | `#775A09` | `#C69A2E` |
| palm | Palm leaves | 103–110° | 122° | `#526608` | `#91AB47` |
| jungle | Jungle | 108–115° | 152° | `#086C36` | `#55B373` |
| sea | Lagoon | 239° | 220° | `#0A677D` | `#17B0D3` |
| sky | Blue sky | 258–281° | 270° | `#4157B5` | `#839DF3` |
| dusk | Violet clouds | 308–326° | 308° | `#7B46A4` | `#BC8FE4` |
| cloud | Pink clouds | 339–347° | 338° | `#963A80` | `#DA84C2` |
| rock | Granite | 20–69° | 52° | `#775846` | `#BC9A86` |

`palm`, `jungle` and `sea` were moved away from the measured hues on purpose, so that neighbouring colours are easier to tell apart.

## The optics behind the colours

### What happens on the beach

- **Pink sand and afterglow.** When the sun is low, its light crosses much more air. Air molecules scatter short wavelengths far more strongly (Rayleigh scattering, proportional to 1/λ⁴: about four times more at 450 nm than at 650 nm), so the light that arrives directly is rich in orange and red. Pale sand reflects whatever light falls on it, and so takes on the colour of the evening.
- **Blue sky, violet clouds.** The scattered short wavelengths make the sky blue. Clouds at dusk receive reddened sunlight and blue skylight together, and the mixture looks pink to violet.
- **Wet sand.** A film of water makes sand darker: light is reflected back inside the film, and is scattered further forward between wet grains, so more of it is absorbed. In the photographs wet sand is also more saturated. The theme follows this from note to sidebar to ribbon: OKLCH lightness falls from 0.945 to 0.916 to 0.888, while chroma rises from 0.030 to 0.046 to 0.060.
- **Blue lagoon.** Water absorbs red light more than blue, and the pale sea bed sends the remaining blue-green light back up.
- **Green jungle.** Chlorophyll absorbs blue and red light strongly and green light less.

### From photograph to screen

The photographs supply the hues; legibility decides the lightness. For each text colour, the build script fixes a hue and a target chroma, then searches for the lightness that reaches the required contrast on every surface that colour is meant for.

| Text | Minimum contrast (WCAG 2) |
|---|---|
| Body text, folder names, callout titles, tags | 7:1 |
| Headings, bold, italics, links, code | 4.5:1 |

- **Why coloured text is not 7:1.** At 7:1 on pale pink, every hue comes close to black and the colours can no longer be told apart.
- **Why the pink leans slightly to blue.** The sand surfaces sit at 350–354°. In the photographs wet sand moves towards orange, but a very pale orange-pink looks beige on a screen.
- **Why blocks are blue.** Code and tables differ from the note in hue, not only in lightness, so their edges stay clear without heavy lines.

Photographs depend on the light, the camera and the editing. The measured hues describe the scene in those pictures; they are not a scientific measurement of the sand itself.

## What it does

- **Folders in colour.** Each top-level folder and its contents form one card in one of the ten accents. The colour comes from the folder's name, so it does not change when you scroll or reorder. The folder under the pointer lights up.
- **Six heading colours.** From H1 to H6 the hue runs one way: pink, violet, blue, green, yellow, orange.
- **One colour per role.** Bold is sand, italics are sea, links are sky. Body text stays one colour throughout.
- **Tables** with alternating rows, and **callouts** coloured by type.
- **Never colour alone.** Links are underlined, callouts have icons, and folders have their names. Some pairs of folder colours are hard to distinguish with colour vision deficiency, so colour is only an extra cue.
- **System settings.** Follows "increase contrast" and "reduce motion".
- No external fonts, images or network requests.

## Installation

Requires Obsidian 1.15.0 or later.

1. Download `theme.css` and `manifest.json` from the [latest release](https://github.com/matthew-pot/obsidian-seychelles-dusk/releases/latest) and put them in `<vault>/.obsidian/themes/Seychelles Dusk/`.
2. In Obsidian, open **Settings → Appearance → Themes** and choose **Seychelles Dusk**.

Install it as a theme, not as a CSS snippet. No plugin is needed.

## Choosing a folder's colour

Folder names that start with a Latin letter, a digit, Japanese kana, or a common Japanese or Simplified Chinese character are spread over the ten colours. Names in other scripts, or starting with an emoji, are mostly pink. You can choose the colour of any folder yourself.

Add a CSS snippet with the folder's name and a number:

```css
.nav-folder-title[data-path="Projects"],
.nav-folder-title[data-path="Projects"] + .nav-folder-children { --ad-i: 1; }
```

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| sand | sea | sun | dusk | jungle | glow | sky | palm | cloud | rock |

## Tested on

Obsidian 1.15.0 and 1.16.2 on macOS. The mobile layout was checked only with the desktop app's mobile emulation; phones, tablets, Windows and Linux have not been tested yet.

## License

[MIT](LICENSE)

## Credits

Made by [Matthew (matthew-pot)](https://github.com/matthew-pot).

Photo in `screenshot.png`: "[Seychelles sunset over beach](https://www.flickr.com/photos/46917231@N05/52312571649/)" by Ben & Gab, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), cropped. The photo is not covered by the MIT license.

The reference photographs are not included. This is an independent work, not affiliated with or endorsed by Masayoshi Takanaka or the rights holders of his music.
