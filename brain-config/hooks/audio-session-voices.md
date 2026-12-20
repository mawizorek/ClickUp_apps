# Audio session voice registry

Voice names are provider-specific; verify against the speech capability available at execution time. These are generated-speech preferences, not native live-voice settings.

Default voice: Zubenelgenubi
Default delivery: brisk conversational American English, approximately 195-210 words per minute; no filler or announcer delivery.

## Saved agent voices

- mainstage-milo: **Algieba** on `gemini-3.8-flash-tts`. Picked by Michael 2026-12-20 after two audition rounds (round 1: Eldrin, Lawrence, Sadaltager, Puck; round 2: Darian, Sadachbia, Iapetus, Algieba). Direction: *General American English, no accent. Bright, polished, quietly impressive, like a top-tier executive assistant who enjoys the job. Brisk pace, a smile in the voice.* Never ask for "butler" in the direction: it pushes Gemini voices into a heavy British accent. History: Zubenelgenubi (2026-11-05, drifted too casual) → Lawrence (briefly, 2026-12-20) → Algieba.

Other agents use the default until Michael selects a voice. Independent agent entries may choose different supported voices. Session overrides do not edit this registry.

## Seat rule

Any agent seated for audio replies loads this file at seat time. Speaking in the wrong voice means the seat is incomplete (Milo, 2026-12-20).
