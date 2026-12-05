# Spirit Crash — project description and provenance

This record documents the project and the materials in this source package. It is not a claim of eligibility under an admissions policy or a substitute for the applicant's own submission disclosure.

## Work and interaction

Spirit Crash is a browser-based sound artwork built around the anticipation and feedback of a three-reel machine. The game independently draws a result for each spin. The reels then reveal it, and the software routes the result to music. In Browser Music mode, the previous loop stays audible while the reels move; the next result selects a different prepared loop as needed. In Ableton MIDI mode, the application sends an event to a separate Live set. It does not send an audio stream to Ableton.

| Result    | Probability | Total virtual credit return | MIDI note |
| --------- | -----------:| ---------------------------:| ---------:|
| Miss      | 85%         | 0×                          | 36        |
| Near Miss | 10%         | 1.5×                        | 37        |
| Jackpot   | 5%          | 10×                         | 38        |

The nominal expected return is 65% of the stake before whole-credit rounding. There is no real-money wagering, payment, or redeemable prize. React and TypeScript implement the interface and state; Web Audio schedules local playback, Web MIDI routes the optional control signals, and Vite builds both editions as static sites. The app uses rule-based selection and playback, not a runtime generative-AI service or emotion classifier.

## Division of work

| Contributor or tool                        | Documented contribution                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Applicant / project creator                | Conceived and directed the interaction between chance, game feedback, and music; specified the audiovisual behavior, MIDI cues, and revisions; developed the music in Ableton Live and supplied audio exports for the production edition.                                                                                                                                     |
| Applicant and project team — TouchDesigner | Built and configured the separate TouchDesigner setup for motion detection. The team's TouchDesigner project is not included in this repository.                                                                                                                                                                                                                              |
| OpenAI Codex / ChatGPT — web application   | Generated and revised substantial portions of the web implementation, including game and interface code, reel animation, Web Audio and MIDI handling, and tests. Also assisted with debugging, deployment, source packaging, and documentation, including this record. This was generative coding, not limited to autocomplete or debugging.                                  |
| Third-party tools and assets               | React, React DOM, TypeScript, Vite, and related build dependencies are listed in [the package manifest](../package.json) and pinned in the lockfile. Ableton Live and loopMIDI are external tools for the optional MIDI setup. The TouchDesigner setup uses an external MediaPipe pose-tracking component. The archive includes two separately credited Freesound recordings. |

The applicant's direction, music-production work, and review of iterations are distinct from writing the web application code. The available record does not establish unaided authorship of particular web code sections, a reliable percentage split, or authorship of every sound used in the production mix.

## Audio, assets, and editions

- **Production work:** The music project was developed in Ableton Live and exported as WAV files for browser playback. The production masters, production sound effects, original cover image, and DAW project are not distributed in this package. The exact composition, performance, engineering, and production roles, as well as any source samples, plugins, collaborators, and automated production tools used in the submitted audio, should be confirmed by the applicant against the Live set. No blanket claim of exclusively original or non-AI source audio is made here.
- **Public source package:** [The demo audio script](../scripts/generate-demo-audio.mjs), generated with Codex, creates deterministic test loops and effects at build time. These tracks are placeholders to demonstrate the logic, not the applicant's Ableton production or submitted music. The browser switches among files; it does not compose new music during play.
- **v25 archive:** This is the earlier MIDI-first edition. It preserves the result and cue mapping, reel timing, and the gear/motor reel effects; scene music still requires a separate Ableton set. Its shared-host port changes asset path resolution and isolates leaderboard storage. [Running Gear](https://freesound.org/people/Vurca/sounds/315753/) by Vurca and [SFX-motor-loop-001.wav](https://freesound.org/people/henrikcederblad/sounds/456324/) by henrikcederblad are [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) assets, not field recordings made by the applicant. The code uses them as layers and applies filtering, gain changes, loop treatment, and rate changes tied to reel motion.
- **TouchDesigner reference example:** [The optional callback](../integrations/touchdesigner/) illustrates how normalized pose landmarks can be converted into movement signals without inferring emotion. It is a separate example, not a copy of the team's TouchDesigner project or evidence of the team's implementation. The website neither imports the script nor accesses a camera.

See [Audio and credits](AUDIO.md) for the complete repository audio mapping and [MIDI](MIDI.md) for event-level routing. CC0 for the two recordings does not license the production music or the repository's source code.

## Reproduction and verification

- `pnpm install --frozen-lockfile`, `pnpm test`, and `pnpm build` were checked with Node.js 24.22.3 and pnpm 11.25.0 on Windows.
- The automated checks cover tested game rules and state transitions, MIDI messages using simulated ports, audio scheduling with mocked Web Audio, and the generated WAV format. The build verifies both HTML entry points and their packaged assets. Both editions and representative audio files were served successfully in local development and preview.
- These checks do not verify the applicant's production audio mix, an Ableton hardware/loopMIDI performance, TouchDesigner camera behavior, network accessibility for reviewers, or autoplay on every browser.

Before using this record in an application, identify the exact submitted sample and confirm the personal contribution, collaborator roles, any reused material and its source, manual edits or routing choices, and the tools used to make the actual audio or video being evaluated. Read the policy for the specific program before deciding whether to submit the software, audio, or both.
