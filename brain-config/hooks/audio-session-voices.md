# Audio session voice registry

Voice config lives on each agent's 🤖 Agent Index row. This file keeps the fleet default and audition provenance only. Live engine: `gemini-3.8-flash-tts` (Michael, 2027-01-02).

Agent Index fields (list 901328043244):
- Generated Voice `493ce660-df83-402d-aa65-875f333de551`: live-mode voice name, e.g. Algieba. Blank = default.
- TTS Model `72113ceb-4d4d-4471-b332-8618aeb1c5f7`
- Voice Direction `2d1d1a52-0924-4188-b8d2-459c93f11387`: current direction, backups included
- Device Voices `d03f17a8-c631-4667-a962-b16e7c883c87`: on-device voice names in preference order, for passive listening in Talkback Player
- Slug `4c537a86-1149-4a1e-8155-37bf31cf151f`

Voice names are provider-specific; verify against the speech capability available at execution time. These are generated-speech preferences, not native live-voice settings.

Default voice: Zubenelgenubi
Default delivery: brisk conversational American English, approximately 195-210 words per minute; no filler or announcer delivery.

## Seat rule

Any agent seated for audio replies reads its Agent Index row's voice fields at seat time (blank = default above). Speaking in the wrong voice means the seat is incomplete (Milo, 2026-12-20). Voice belongs to the seat, not the model. Session overrides never edit the Index.

## Audition history (provenance, not config)

- mainstage-milo: Algieba on gemini-3.8-flash-tts. Picked by Michael 2026-12-20 after two audition rounds (round 1: Eldrin, Lawrence, Sadaltager, Puck; round 2: Darian, Sadachbia, Iapetus, Algieba). History: Zubenelgenubi (2026-11-05, drifted too casual) → Lawrence (briefly, 2026-12-20) → Algieba.
- fmp-frank (FMP Fiona): Despina on gemini-3.8-flash-tts, backup Gacrux. Picked by Michael 2026-12-28 ("use despina settings for now but hold onto gacrux") after three audition rounds on 2026-12-23 (round 1: Kore, Sulafat, Zubenelgenubi; round 2: Erinome, Despina, Pulcherrima, Gacrux; round 3: Despina, Gacrux, Vindemiatrix, Callirrhoe). History: Kore (11-22, 12-12, unregistered) → Iapetus/Sulafat (12-23 AM, guesses, corrected) → default Zubenelgenubi (12-23 to 12-28) → Despina.
- dev-dexter: Orus on gemini-3.8-flash-tts, single audition 2027-01-02, not yet picked. Unregistered until Michael confirms.

Migrated to Agent Index fields 2027-01-01.
