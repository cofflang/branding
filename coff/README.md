# coff brand kit

**coff** is the language; **the coff compiler** is the tool. Always lower case, even at
the start of a sentence. Command: `coff`. Source files: `.cofl`. Handle: `cofflang`.

## Folders

| Folder | What | Use |
|---|---|---|
| `logo/` | The crow head, SVG and PNG (transparent) | Anywhere the mark appears alone |
| `logo/coff-logo-on-dark.*` | Logo on a parchment disc | Dark backgrounds (the crow is black) |
| `favicon/` | `favicon.svg`, `favicon.ico` (16/32/48), `apple-touch-icon.png`, `icon-192/512.png` | Website `<head>` and web manifest |
| `app-icon/` | Rounded tiles in three versions: blue, ink, and plain (parchment, no accent), each with a square `github-avatar-*-1024.png` | App icon, cofflang GitHub org avatar |
| `wordmark/` | "coff" in Space Grotesk Bold, outlined | Ink on light, `-light` on dark |
| `lockup/` | Logo + wordmark (light, dark), mascot + "the coff compiler" | Headers, README banners, slides |
| `mascot/` | Full crow, plus `poses/` (note, question, careful, done) | Website, tutorials, stickers |
| `colours/` | `palette.css`, `palette.json`, `coff.gpl` (GIMP/Inkscape), swatches | Code and design tools |
| `fonts/` | Space Grotesk, Inter, JetBrains Mono, each with its OFL licence | Install or self-host |
| `brand-sheet/` | One-page A4 landscape overview as HTML | Open in a browser, print to PDF |

All SVG files are self-contained: text is converted to outlines, so no fonts are needed to view them.

## Colours

| Name | Hex | Use |
|---|---|---|
| Ink | `#121316` | Crow, text on light |
| Parchment | `#F2EEE4` | Light background |
| Graphite | `#4A4C52` | Secondary text on light |
| Amber | `#F2A93B` | Beak, legs, badges; links on dark. Never text on light (too little contrast) |
| Crow blue | `#34506F` | Links and labels on light, the crow's wing |
| Soot | `#1C1D22` | Panels and code blocks on dark |
| Bone | `#E9E4D8` | Text on dark |
| Ash | `#A29E94` | Secondary text on dark |

## Fonts

- **Space Grotesk** 700/500: wordmark and headings
- **Inter** 400/600: body text and interface
- **JetBrains Mono** 400/700: code, commands, file names

All three are under the SIL Open Font License 1.1, so they can be used and shipped freely.

## Rules of thumb

- On dark backgrounds, put the crow on a parchment disc (`coff-logo-on-dark`).
- The logo goes to the left of the wordmark, never above it at small sizes.
- Keep clear space around the logo of at least the height of the tuft.
