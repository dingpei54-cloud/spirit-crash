# Spirit Crash

An interactive music artwork that uses a three-reel game to select musical material. Each settled result selects a prepared audio loop or sends a MIDI cue to Ableton Live. Credits are virtual; there are no deposits, cash prizes, or payments.

[Authorship and provenance](docs/PROVENANCE.md) · [MIDI mapping](docs/MIDI.md) · [Audio and credits](docs/AUDIO.md) · [Publication checklist](docs/PUBLISHING.md)

## Reviewer notes

The applicant directed the work and developed the Ableton Live music project. The applicant and project team built a separate TouchDesigner motion-detection setup, which is not included here. OpenAI Codex generated and revised substantial portions of the web application under the applicant's direction. The repository generates demonstration tracks so its behavior can be reproduced without the applicant's production audio or Ableton project. See the [provenance record](docs/PROVENANCE.md) for the division of work, credits, and verification limits.

## Run locally

Use Node.js 24 LTS and pnpm 11.25.0.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open the address printed by Vite. The current edition is at `/`. Choose **Start the Machine**, then **Pull Chance** to hear a result select a track. The September 16 archive is at `/archive/v25/` on the same host. If the browser blocks audible autoplay, click **Enable Menu Sound** or **Start the Machine**.

The v25 archive does not play background music in the browser. It keeps the older gear and motor sounds and expects Ableton to play scene music when connected via MIDI. Virtual credits and rankings are separate between editions and persist only in the current browser.

## Build and test

```sh
pnpm test
pnpm build
pnpm preview
```

`pnpm build` writes both editions to `dist/`, checks TypeScript, and verifies that the relative page and asset URLs resolve. Serve `dist/` with a static server. Don't open the HTML as a file: audio fetching and Web MIDI depend on the browser environment. Use localhost or HTTPS for MIDI. No backend, API key, or Sites account is required.

## Project layout

| Path                          | Purpose                                                                                |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| `app/`, `lib/`, `src/`        | Current game interface, audio engines, animation, and browser entry                    |
| `archive/v25/`                | Historical MIDI-first edition with its own tests and entry                             |
| `scripts/`                    | Reproducible demo audio generation and production build checks                         |
| `tests/`                      | Game rules, audio switching, asset mapping, and simulated MIDI regression tests        |
| `integrations/touchdesigner/` | Optional Script CHOP reference example, separate from the team's TouchDesigner project |

## Source and media

This package contains a standalone port of the current edition and the v25 snapshot. It does not contain a live account export, production audio, the Ableton project, credentials, or deployment identities.

The project-wide source license is pending the author's choice. See [audio credits and scope](docs/AUDIO.md) for the separately licensed historical effects.
