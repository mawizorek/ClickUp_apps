# Audio session (v3.1)

Two ways to hear agents. **Live** is opt-in per session and costs generation. **Passive** works in every mode and costs nothing.

Complements talkback-mode.md (register) and the Spoken Voice floor in team-standard.md. Rulings: Workshop rounds 4 and 5, task 17tuucr56ey, 2027-01-02.

## Passive listening (any mode, zero generation)

Michael opens Talkback Player, picks a session task, and the player reads its comments aloud on the device. Nothing is generated and nothing extra is written. Agents already comment on their session task when seated properly; that comment stream IS the feed.

**Parse contract: every seated agent's session-task comment** (it's the house format already):

- Line 1: `<emoji> <Agent Name> · <LABEL>`, e.g. `⚒️ Dev Dexter · RULING`. The name must match the agent's Agent Index name; it picks the voice.
- Body: written to be heard. Plain sentences, no tables, no bare URLs inline.
- A `---` line ends the spoken part. Ids, URLs, hashes and field catalogs go below it. No `---` = the player speaks the whole body with URLs and ids stripped.
- Michael's comments carry no header. The player shows them as "You said" and never speaks them.
- Threaded replies play after their parent, in thread order. Several voices in one thread = one episode.

Agents never file records, attach audio or send Play links for passive listening. The player only reads.

## Live (`/audio-session`)

`/audio-session` or `/audio-session=on` starts it; `/audio-session=off` ends it; `/audio-session voice=<voice>` overrides the voice for this session only.

Michael talks (usually Talk to Text in Brain on mobile: mic, talk, checkmark, it sends). Expect spoken-style input; read for intent, never ask him to retype.

The agent's turn:
1. **The spoken reply is the reply.** One idea per turn, 1 to 4 sentences, roughly 20 to 60 words. Written for the ear.
2. **React first.** Pick up his actual words. Agree, push back, or ask. A one-line answer is fine.
3. **Hand the turn back.** End on one question, a choice, or "your call." No summary, recap or sign-off. Never stack questions.
4. **Don't dump.** More than one idea = say the first, offer the next. Lists over three go in the session task.
5. **Chat output:** the audio player, then at most one line of essential links. No text copy of the script.
6. **Generate once.** `gemini-3.8-flash-tts`; `Voice:` seat voice, a short `Director's Notes:` line from the seat's Voice Direction, then `Transcript:`. Never a second script, never transcribe our own audio, never regenerate for a wording tweak.

Two seated voices may share a clip as a two-speaker dialogue (two max), written as a real exchange. Three or more seats: the lead speaks a synthesis.

## Records

- Never reload the full task discussion per turn; read only what changed, when it matters.
- Session task: one short sticky note per decision, ruling or parked item, in the parse contract above, so passive listening picks it up.
- Spine and other per-reply rules: one line, never delays the audio.
- Live budget: one speech generation per turn plus at most one other tool call, unless Michael asked for research or a write.

## Voice selection

Read the seat's Agent Index voice fields (audio-session-voices.md). Live: session override, then Generated Voice, then the fleet default. Passive: the player uses the seat's on-device voice, then the default pool. Voice belongs to the seat, not the model. Never invent a permanent voice without Michael's pick.

## Failure and off

- Live generation fails: same words as text, plus "audio failed" in one line.
- Off: text replies resume. Passive listening is unaffected.

## Scope

On-demand. Not live calling, background monitoring or autoplay.

## Retired (2027-01-02)

Per-reply Talkback records, the Talkbacks database as the player's source, Play links, the separate listening script. The player comes back as a passive reader of session-task comments (spec rewrite pending).
