# Palette and contrast

The canonical definitions are in [colors.toml](../colors.toml). Teal identifies focus. Amber marks warnings and the repaired joints in wallpaper 04. Graphite is the reading surface. Midnight and steel separate recessed and raised surfaces. The electric violet and deep purple from the brief inform the artwork. Syntax uses a lifted violet, and muted text is lifted from #8290A3 to #94A2B4 for small type.

## Measured pairs

Read from the 4.6.0-1 generated files with the shipped shell section applied. Ratios use WCAG sRGB relative luminance, (lighter + 0.05) / (darker + 0.05). Alpha is composited in sRGB before measuring. Targets are 4.5 for normal text and 3 for controls. Lock tests use a solid white backing as a conservative bound. Foot regular 0 is the terminal background itself by native design. Explicit black-on-default terminal output is invisible. Applications need to choose an appropriate foreground.

| Use | Foreground | Surface | Ratio | Result (target) |
|---|---|---|---:|---|
| Bar text | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Notifications text | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Menu text | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Popups text | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Menu selected label | #2DD4BF | #22272e | 8.07 | Pass (4.5) |
| Control normal label | #E6EDF3 | #1a1f26 | 14.02 | Pass (4.5) |
| Control normal outline against fill | #798595 | #1a1f26 | 4.42 | Pass (3) |
| Control focus label | #E6EDF3 | #22272e | 12.72 | Pass (4.5) |
| Control focus outline against fill | #2dd4bf | #22272e | 8.07 | Pass (3) |
| Control selected label | #E6EDF3 | #373d44 | 9.29 | Pass (4.5) |
| Control selected outline against fill | #b699ff | #373d44 | 4.70 | Pass (3) |
| Lock text over white backing | #E6EDF3 | #11161d | 15.37 | Pass (4.5) |
| Lock placeholder over white backing | #AAB6C5 | #11161d | 8.83 | Pass (4.5) |
| Lock text-error over white backing | #FF929B | #11161d | 8.51 | Pass (4.5) |
| Hyprland active border | #54DFCD | #1A212B | 9.88 | Pass (3) |
| Hyprland inactive border | #627185 | #1A212B | 3.26 | Pass (3) |
| Active versus inactive stroke | #54DFCD | #627185 | 3.04 | Pass (3) |
| Terminal selection | #E6EDF3 | #2A3442 | 10.65 | Pass (4.5) |
| Foot regular 0 | #11161D | #11161D | 1.00 | Below target (4.5) |
| Foot regular 1 | #FF929B | #11161D | 8.51 | Pass (4.5) |
| Foot regular 2 | #89D8A1 | #11161D | 10.72 | Pass (4.5) |
| Foot regular 3 | #F59E0B | #11161D | 8.46 | Pass (4.5) |
| Foot regular 4 | #38BDF8 | #11161D | 8.48 | Pass (4.5) |
| Foot regular 5 | #B699FF | #11161D | 7.77 | Pass (4.5) |
| Foot regular 6 | #78DFE2 | #11161D | 11.63 | Pass (4.5) |
| Foot regular 7 | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Foot bright 0 | #94A2B4 | #11161D | 6.99 | Pass (4.5) |
| Foot bright 1 | #FFB7BB | #11161D | 11.02 | Pass (4.5) |
| Foot bright 2 | #ADF0BD | #11161D | 13.82 | Pass (4.5) |
| Foot bright 3 | #FFD07C | #11161D | 12.60 | Pass (4.5) |
| Foot bright 4 | #96D9FF | #11161D | 11.82 | Pass (4.5) |
| Foot bright 5 | #D4BFFF | #11161D | 10.98 | Pass (4.5) |
| Foot bright 6 | #A4F4F2 | #11161D | 14.53 | Pass (4.5) |
| Foot bright 7 | #F7FAFC | #11161D | 17.33 | Pass (4.5) |
| Helix keyword | #B699FF | #11161D | 7.77 | Pass (4.5) |
| Helix function | #38BDF8 | #11161D | 8.48 | Pass (4.5) |
| Helix string | #89D8A1 | #11161D | 10.72 | Pass (4.5) |
| Helix comment | #94A2B4 | #11161D | 6.99 | Pass (4.5) |
| Helix constant | #F59E0B | #11161D | 8.46 | Pass (4.5) |
| Helix variable | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Claude text | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
| Claude subtle | #94A2B4 | #11161D | 6.99 | Pass (4.5) |
| Claude success | #89D8A1 | #11161D | 10.72 | Pass (4.5) |
| Claude warning | #F59E0B | #11161D | 8.46 | Pass (4.5) |
| Claude error | #FF929B | #11161D | 8.51 | Pass (4.5) |
| Pi user message | #E6EDF3 | #1e232a | 13.37 | Pass (4.5) |
| T3 Code toolbar | #E6EDF3 | #11161D | 15.37 | Pass (4.5) |
