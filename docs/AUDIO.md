# Audio and credits

## Current edition

Run `pnpm audio:demo` to generate a small, deterministic set of test WAVs locally. `pnpm dev` and `pnpm build` do this automatically. No audio is downloaded. Existing files are never overwritten. The demo generator was written with Codex; its output is not the applicant's portfolio music. The production music and sound effects are not included in the source package. See [project provenance](PROVENANCE.md) for the distinction.

| Local file | Trigger | Behavior |
| --- | --- | --- |
| `public/music/menu-v2.wav` | Menu / returning to Menu | Loop; attempts autoplay |
| `public/music/miss.wav` | Miss | Loop |
| `public/music/near-miss-v3.wav` | Near Miss | Loop |
| `public/music/jackpot.wav` | Jackpot | Loop |
| `public/music/game-over-v2.wav` | Game Over | Loop, takes priority over the result |
| `public/audio/spinning-user.wav` | Pull Chance | Reel movement sound |
| `public/audio/win-cue.wav` | Reels finish | One shot, separate from the background loop |

For a local performance, replace the matching files with WAV exports you are authorized to use. PCM WAV is recommended, with music exported to a clean bar-aligned loop. Background music is preserved during a new spin; a different result changes it after settlement. The listed directories are ignored by Git. **A build still copies everything under `public/` into `dist/`**, so build in a clean checkout with demo assets for any public distribution.

## v25 archive

`public/archive/v25/audio/` contains two recordings used by the historical reel audio engine:

- [Running Gear](https://freesound.org/people/Vurca/sounds/315753/), by Vurca.
- [SFX-motor-loop-001.wav](https://freesound.org/people/henrikcederblad/sounds/456324/), by henrikcederblad.

Both are available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). See the original [source notes](../public/archive/v25/audio/SOURCES.md) for filenames and processing. Their terms are separate from the eventual project source license.
