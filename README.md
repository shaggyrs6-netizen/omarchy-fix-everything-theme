# Fix Everything

A dark Omarchy theme by Lee Shand, published under Wired Differently. Five wallpapers about the people who build their own tools, repair them and share the working.

![Five wallpapers: a graphite workshop, a mesh of mineral points, a local computing core, a repaired engineering plate and a distant horizon](previews/fix-everything-collection.jpg)

## Why I made it

The bit I care about most is the join in the fourth wallpaper. Two pieces of graphite have cracked apart. You can see where someone cut keys to pull them back together, and a little amber light catches the seam. A perfectly smooth plate would have been easier to draw. It would also have lost the reason I wanted to make this theme.

I build apps, plugins and themes on Omarchy. Part of the pleasure is being able to open something up and change the bit that gets in my way. The other part is finding that somebody else has already done half the job and left their working where I can learn from it. This collection is a thank you to those people. DHH’s writing about computers we can shape for ourselves gave me the thread connecting the five pictures.

There’s a practical reason for the colours. When I come back to my desk, I want to find the keyboard focus straight away. That’s what the teal outline is for. Testing also showed that the lock prompt could fade into a bright wallpaper, so the field has an opaque backing. Those are the changes I’ll notice on a Tuesday afternoon.

## Five wallpapers

| Wallpaper | What drove the design |
|---|---|
| [01 · Midnight Forge](backgrounds/01-midnight-forge.png) | The workshop comes first. Light slips between machined layers on the right, leaving the left clear for a terminal. It’s about getting an idea far enough along to try it. |
| [02 · Signal Mesh](backgrounds/02-signal-mesh.png) | Follow one fine thread between the mineral points and another route appears. That’s how building in public feels to me. Nobody has to sit in the middle for people to help one another. |
| [03 · Local First](backgrounds/03-local-first.png) | A spindle and its orbiting modules make a complete machine. I wanted a picture of what draws me to local AI: the work happens on hardware I control. |
| [04 · Fix Everything](backgrounds/04-fix-everything.png) | The butterfly keys and amber join leave the repair visible. DHH’s line about fixing everything belongs here, on the one object you can see has already been fixed. |
| [05 · Beyond the Horizon](backgrounds/05-beyond-the-horizon.png) | A few dark planes lead out to a thin line of light. After four images about making things, I wanted one that gives your eyes somewhere to rest. |

Each wallpaper carries a dated DHH quotation in Space Grotesk. JetBrains Mono sets the smaller teal credit. A short rule separates them, with amber reserved for the repaired plate. [Quotations, original publications and dates](docs/QUOTES.md)

## Install

Tested on Omarchy **4.6.0-1**. Check your current theme with `omarchy theme current` before switching. This command clones and applies the theme immediately. Omarchy’s installer can replace an existing copy with the same name.

```bash
omarchy theme install https://github.com/shaggyrs6-netizen/omarchy-fix-everything-theme.git
```

Cycle the five wallpapers with `omarchy theme bg next`. To switch back, run `omarchy theme set "Previous Theme Name"` using the name you recorded.

The repository includes the five 3440 × 1440 Editorial PNGs. The release’s wallpaper pack includes the Editorial and text-free editions at 3440 × 1440, 3840 × 2160, 2560 × 1440 and 1920 × 1080. [Download v0.1.0-alpha](https://github.com/shaggyrs6-netizen/omarchy-fix-everything-theme/releases/tag/v0.1.0-alpha) · [Combined collection image](previews/fix-everything-collection.jpg)

## Artwork and accessibility

I used ImageGen for five separate text-free scenes, then framed them for ultrawide and standard widescreen displays. The larger exports are upscaled. The typography was set separately using Pillow. On Signal Mesh, a feathered adjustment tames the few bright points behind the letters. The generation prompts are included for anyone who wants to see how the scenes started. [Artwork prompts](artwork/prompts)

The primary desktop text measures 15.37:1 against graphite. The other measured pairs and the terminal black-on-black exception are documented in the audit. Window opacity and application settings can affect what you see. [Palette and contrast audit](docs/PALETTE.md) · [Simulated desktop preview](preview.png)

## Licence and acknowledgements

MIT applies to the project configuration, documentation and the rights I can grant in the original artwork, selection and layout. DHH’s quoted words are third-party material and are separately attributed. The font files are not distributed with the theme. [MIT licence](LICENSE) · [Quotation credits](docs/QUOTES.md)

Thanks to DHH and the Omarchy contributors for the desktop, to Hancore for the dark-theme inspiration, and to the builders who share their experiments. This is an independent Wired Differently community theme.
