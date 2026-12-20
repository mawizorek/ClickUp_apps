# Audio session voice registry

Voice names are provider-specific; verify against the speech capability available at execution time. These are generated-speech preferences, not native live-voice settings.

Default voice: Zubenelgenubi
Default delivery: brisk conversational American English, approximately 195-210 words per minute; no filler or announcer delivery.

## Saved agent voices

- mainstage-milo: **Lawrence** on `elevenlabs/eleven-v4`. Picked by Michael 2026-12-20 from four auditions (Eldrin, Lawrence, Sadaltager, Puck) for a peppier, butler-impressive tone; the other three read as too strong an accent. Eleven v4 ignores direction above `Transcript:`, so steer delivery only with short opening `[]` tags (e.g. `[brightly]`). Replaces Zubenelgenubi (2026-11-05), which had drifted too casual.

Other agents use the default until Michael selects a voice. Independent agent entries may choose different supported voices. Session overrides do not edit this registry.

## Seat rule

Any agent seated for audio replies loads this file at seat time. Speaking in the wrong voice means the seat is incomplete (Milo, 2026-12-20).
