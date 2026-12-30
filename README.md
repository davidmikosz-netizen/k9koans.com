# K9 Koans

Short dialogues, quiet observations from the yard, and deadpan Zen koans starring Gary and Layla.

**Live site:** [k9koans.com](https://k9koans.com)

## Overview

K9 Koans is built as a single-file static site (`index.html`) with embedded CSS, local system/serif typography, and an inline SVG enso favicon. It has no build step, no external frameworks, no JavaScript, and **zero telemetry or third-party requests**.

- **Art:** Sumi-e ink and watercolor illustrations (`images/`) blended onto the warm parchment background (`mix-blend-mode: multiply`).
- **Media:** Native HTML5 `<video>` entries—either standalone clips or **With Context** / **Just the Koan** pairs—with collapsed-by-default `<details>` transcript disclosures so punchlines aren't spoiled before playback.

## Koan Sequence

1. **`#koan-01` — The Delivery Truck** *(Gary & Layla)* — Single video (`videos/Barking.mp4`)
2. **`#koan-02` — Yesterday's Ball** *(Gary)* — Single cartoon (`images/Gary and Ball.jpeg`)
3. **`#koan-03` — Through the Glass** *(Gary)* — Single video (`videos/barking2.mp4`)
4. **`#koan-04` — The Squirrel** *(Gary & Layla)* — Paired videos: With Context (`videos/Squirrelwhole.mp4`) + Just the Koan (`videos/Squirrelkoanonly.mp4`)
5. **`#koan-05` — Embrace the Now** *(Layla)* — Paired videos: With Context (`videos/VP4 Embrace.mp4`) + Just the Koan (`videos/EmbraceLayla.mp4`)
6. **`#koan-06` — Know Your Worth** *(Gary)* — Paired videos: With Context (`videos/VP5Goodboy2.mp4`) + Just the Koan (`videos/Knowgoodboy2.mp4`)
7. **`#koan-07` — Further Thoughts on Barking at Others** *(Layla)* — Single video (`videos/letgolayla.mp4`)

## Companion Ecosystem & Support

- **[fallow.garden](https://fallow.garden)** — Companion anthology of quiet, client-side tools for attention restoration and mindfulness.
- **[youaremorethanyou.com](https://youaremorethanyou.com)** — Audio dispatches, short films, and illustrated margin notes.
- **Support:** [Buy Me a Coffee](https://buymeacoffee.com/davidmikosz)

## Project Structure

```text
.
├── index.html
├── llms.txt
├── README.md
├── robots.txt
├── sitemap.xml
├── images/
│   ├── Gary and Ball.jpeg
│   ├── Gary and Layla.webp
│   └── k9koans-header.jpg
└── videos/
    ├── Barking.mp4
    ├── barking2.mp4
    ├── EmbraceLayla.mp4
    ├── Knowgoodboy2.mp4
    ├── letgolayla.mp4
    ├── Squirrelkoanonly.mp4
    ├── Squirrelwhole.mp4
    ├── VP4 Embrace.mp4
    ├── VP5Goodboy2.mp4
    └── Yardiswithin2.mp4
```
