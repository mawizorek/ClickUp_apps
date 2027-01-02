# Prove-on-Target Gate

**Mode:** ACTION, HARD. Fires before building any app, artifact or feature whose core depends on something not yet proven on the device and host where Michael will actually use it: a runtime, an ML model, a voice engine, a file format, a browser API, an app frame.

**Born:** 2027-01-02, Talkback Player / Kokoro. About 24 hours, 11 player versions, 5 workshop rounds, zero sentences heard on Michael's phone. Michael: "doctrine this extreme failure."

## What happened

- **The goal drifted and nobody held it.** "Talk back and forth with my agents" became a music-player library with a record per reply. Four rounds ran without a written goal spec to check against.
- **The surface got built before the risk was proven.** Player, Talkbacks database, voice registry and Agent Index fields all shipped before anyone knew whether an 88 MB voice model could run inside the ClickUp iPhone app.
- **Proof ran on the wrong host.** A sandbox run ("2.5 seconds of speech") and a preview browser that can't read task files were reported as progress. Neither resembles the iPhone app frame.
- **Walls surfaced one per phone test:** no fetch (v7); no browser cache (v8); fetch stays hidden even after it's restored (v9); a file missing from the download list (v10); a wasm URL crash whose error escaped the load, so it sat at 90% for hours (v11); an engine crash still unidentified (v11).
- **Errors were invisible until v6** (tooltip only, unreachable on a phone). Michael became the debugger, relaying screenshots for hours.
- **Stop rules were set, then bent.** "Last try" was said twice.

## Doctrine

1. **Goal spec before build.** The true purpose in one sentence, plus done-when, in Michael's words. Anna holds it, and every round checks against it. Changing the shape takes Michael's ruling.
2. **Riskiest unknown first, on the real target.** Name the one piece that kills the design if it fails. Prove it with the smallest spike on Michael's actual device and app before any surface is built. Sandbox or preview passes are not proof.
3. **Audit the host before choosing it.** Known hostile, ClickUp artifact in the iPhone app: no fetch (it stays hidden), no Cache Storage, no usable import.meta.url, no dynamic import, no network; files only arrive through task attachments. A design that leans on any of these doesn't go in an artifact.
4. **Errors visible from v1.** Every load path shows its failure reason on screen, has a deadline, and catches escaped errors. No spinner without a timeout.
5. **Complete dependency manifest.** Before asking Michael to download anything, trace every file the runtime actually requests, not the ones a README lists.
6. **The stop rule binds.** Set it before the first on-target test (default: two failed spikes means change host or approach). Breaking it takes Michael's explicit OK, not agent judgment.
7. **Michael is not the test harness.** When only his device can show the result, build a self-reporting test (logs, one-tap diagnostic), batch the fixes, and ask for one test per real change.

**Applies to:** Dev Dexter, Maestro Mira, Workhorse Wes, any build seat. Audit Anna checks every workshop round against it.

**Composes with:** when-building-apps, clickup-app-build-playbook, silent-fallback-law (rule 4), post-build-verify (runs after; this gate runs before).

## Changelog

- v1 (2027-01-02): initial, from the Talkback Player / Kokoro failure. Source: https://app.clickup.com/t/17tuucr56ey
