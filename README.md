# pet-Sephiroth

Codex-compatible animated desktop pet package for Sephiroth.

## Install

Copy the contents of `codex-pet/sephiroth` into:

```text
C:\Users\Diotima_C\.codex\pets\sephiroth
```

The installed package contains:

- `pet.json`
- `spritesheet.webp`

## QA

The `qa` folder contains:

- `contact-sheet.png` for reviewing all animation states
- `review.json` with frame extraction checks
- `videos/*.mp4` with animation previews

Atlas validation passed with no errors or warnings:

- Format: WebP RGBA
- Size: 1536x1872
- Cell size: 192x208
- States: idle, running-right, running-left, waving, jumping, failed, waiting, running, review
