# Audio session voice registry

Voice names are provider-specific; verify against the speech capability available at execution time. These are generated-speech preferences, not native live-voice settings.

Default voice: Zubenelgenubi
Default delivery: brisk conversational American English, approximately 195-210 words per minute; no filler or announcer delivery.

## Saved agent voices

- mainstage-milo: **Algieba** on `gemini-3.8-flash-tts`. Picked by Michael 2026-12-20 after two audition rounds (round 1: Eldrin, Lawrence, Sadaltager, Puck; round 2: Darian, Sadachbia, Iapetus, Algieba). Direction: *General American English, no accent. Bright, polished, quietly impressive, like a top-tier executive assistant who enjoys the job. Brisk pace, a smile in the voice.* Never ask for "butler" in the direction: it pushes Gemini voices into a heavy British accent. History: Zubenelgenubi (2026-11-05, drifted too casual) → Lawrence (briefly, 2026-12-20) → Algieba.
- fmp-frank (FMP Fiona): **Despina** on `gemini-3.8-flash-tts`. Second option: **Gacrux**, same model, same direction (swap in if Michael asks for "the other Fiona voice"). Picked by Michael 2026-12-28 ("use despina settings for now but hold onto gacrux") after three audition rounds on 2026-12-23 (round 1: Kore, Sulafat, Zubenelgenubi; round 2: Erinome, Despina, Pulcherrima, Gacrux; round 3: Despina, Gacrux, Vindemiatrix, Callirrhoe). Direction: *Fiona, FileMaker lead for a university theatre program. General American English, no accent. Warm, quick and exact, the coworker at the next desk who already found the bug. Brisk pace, about 200 words a minute.* History: Kore (11-22, 12-12, unregistered) → Iapetus/Sulafat (12-23 AM, guesses, corrected) → default Zubenelgenubi (12-23 to 12-28) → Despina.

Other agents use the default until Michael selects a voice. Independent agent entries may choose different supported voices. Session overrides do not edit this registry.

## Seat rule

Any agent seated for audio replies loads this file at seat time. Speaking in the wrong voice means the seat is incomplete (Milo, 2026-12-20).
