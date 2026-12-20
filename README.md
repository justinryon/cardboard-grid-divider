# Cardboard Grid Divider Generator

A single-page web app that generates laser-cutter SVG files for slotted corrugated-cardboard grid dividers, designed for LightBurn.

**Live app:** https://justinryon.github.io/cardboard-grid-divider/

- Size the grid to fit a box's inside dimensions, or by cell size (mm or inches, fractions accepted)
- Set the number of dividers in each direction, with an optional interlocking outer frame
- Common cardboard thickness presets (F, E, B, C, A flute; BC double-wall) or a custom value
- Slot clearance, extra slot depth, box fit clearance, lead-in chamfer and kerf compensation
- Automatic layout across sheets of your laser bed size, with a 2D preview of the cut file
- 3D preview of the assembled grid, with an explode slider
- SVG output in true mm, with cut and engrave layers in LightBurn palette colors; labels are single-stroke vector text

No dependencies: it's just `index.html`.
