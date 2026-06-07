# Hempuli Font Bundle — TTF conversion

These TrueType fonts were generated from the PNG bitmap spritesheets in the
[Hempuli Font Bundle](https://hempuli.itch.io/hempuli-font-bundle) by Arvi
Teikari (Hempuli). The original pack ships only `.png` sheets; this folder is a
derivative that vectorizes each sheet into an installable `.ttf`.

## License

SIL Open Font License 1.1 — see `OFL.txt` (must stay with these files).
Copyright (c) 2023, Arvi Teikari (https://www.hempuli.com).

## How they were made

Each PNG is a 16-column grid of equal cells; a cell's grid position maps to a
character. A converter slices the grid, traces the on/off pixel boundary into
crisp polygon outlines (holes kept hollow), and assembles the TTF with fontTools.
Spacing is **proportional** (each glyph trimmed to its inked width + 1px).

## The fonts

| TTF                | source sheet            | character set                                     |
| ------------------ | ----------------------- | ------------------------------------------------- |
| Baba.ttf           | baba_24_48.png          | A–Z, 0–9, `- . ? ! , ' : _ > < ( ) & + { } / ☺ %` |
| BabaJam.ttf        | baba_jam_4_12.png       | A–Z, 0–9, `- .`                                   |
| BadlandQuest.ttf   | badland_quest_6_12.png  | A–Z, 0–9, `. , ! ? : ; ( ) / \ ' " - _ #`         |
| CavesofPeril.ttf   | caves_of_peril_6_9.png  | A–Z, a–z, 0–9, `/ , ! ? : ; ' "`                  |
| Cwoun.ttf          | cwoun_8_9.png           | A–Z, 0–9, `. , ? ! _ -`, ♥                        |
| ESA1.ttf           | esa1_yellow_4_6.png     | A–Z, 0–9, `. , : ; ! ? [ ] ) ( - _ + ' " /`       |
| ESA2Old.ttf        | esa2_old_8_16.png       | A–Z, a–z, 0–9, `. , ! ? : ; ' "`                  |
| SalvageStar.ttf    | salvage_star_4_11.png   | A–Z, 0–9, `. !`                                   |
| Stumblehill.ttf    | stumblehill_48_99.png   | A–Z, 1–8, `. , ! ?`                               |
| SublunarVessel.ttf | sublunar_vessel_4_6.png | A–Z, 0–9, `: . , ! ? -`                           |
| Wtow.ttf           | wtow_6_9.png            | A–Z, a–z, 0–9                                     |

## Notes

- **Color variants merge:** `esa1_red/blue/green/white/alien` are pixel-identical
  outlines, so esa1 is a single monochrome font.
- **Stumblehill** had only digits 1–8 in the source sheet (no 0 or 9 were drawn).
- **Wtow**: only its tail punctuation was too ambiguous to map safely, so it ships
  with letters + digits only.
- Faithful to the artwork: e.g. Cwoun's `K` is drawn like an `H` in the original
  bitmap, and that quirk is preserved.
- Baba's extended set (Cyrillic, accented Latin) exists in the source but was
  intentionally left out of this build (Latin + digits + punctuation scope).

## Installing

- **macOS:** double-click a `.ttf` → "Install Font" (or drop into Font Book).
- **Windows:** right-click → Install.
- **Linux:** copy to `~/.local/share/fonts/` then `fc-cache -f`.
