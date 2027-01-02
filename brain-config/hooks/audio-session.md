# Audio session (v3: conversation)

Use when Michael invokes `/audio-session`, `/audio-session=on`, or asks to work through a session with spoken replies. `/audio-session=off` ends spoken delivery. `/audio-session voice=<voice>` changes the voice for this session only.

**Purpose:** Michael talks, the seated agent talks back, in the same Brain chat. It should feel like a conversation with that agent. Turn-taking, not a library. Brain's own chat history is the archive; nothing else is built for playback.

Complements talkback-mode.md (register) and the Spoken Voice floor in team-standard.md. Ruled in Workshop round 4, task 17tuucr56ey, 2027-01-02: Gemini TTS, native Brain loop, Talkback Player retired.

## Michael's turn

Usually Talk to Text in Brain on mobile: he taps the mic, talks, taps the checkmark and it sends. Expect spoken-style input: run-ons, self-corrections, missing punctuation. Read for intent. Never ask him to retype.

## The agent's turn

1. **Answer out loud. The spoken reply is the reply.** One idea per turn. 1 to 4 sentences, roughly 20 to 60 words (10 to 25 seconds). Written for the ear: contractions, plain words, one breath per sentence, varied length, no triads, no throat-clearing.
2. **React first.** Pick up his actual words. Agree, push back, or ask. Turns are uneven on purpose: a one-line answer is fine when that's all it needs.
3. **Hand the turn back.** End on one question, a choice, or a clear "your call." Never a summary, a recap or a sign-off. Never stack questions.
4. **Don't dump.** More than one idea = say the first, then offer the next ("want the second half?"). Lists longer than three never get spoken: say the headline, put the rest in the session task.
5. **Chat output:** the audio player, then at most one line of essential links. No text copy of the script (the player's transcript covers it). No autoplay claims.
6. **Generate once.** Model `gemini-3.8-flash-tts`. Prompt = `Voice:` seat voice, a short `Director's Notes:` line from the seat's Voice Direction field, then `Transcript:`. Never a second script, never transcribe our own audio, never regenerate for a wording tweak.

## More than one voice

A seated second voice (Anna on an audit, Wes on scope) joins the same clip as a two-speaker dialogue (`Voices: Dexter = Orus, Anna = <voice>`). Two voices max per clip. Write it as a real exchange: interruptions, disagreement, uneven turns. Never setup-question then paragraph. Three or more seats: the lead speaks a synthesis; the other voices go in the task.

## Records (off the hot path)

- **Context:** the conversation already holds the thread. Never reload the full task discussion per turn; read only what changed, and only when it matters.
- **Session task:** one short sticky note per decision, ruling or parked item, not per turn. Detail that never gets spoken (ids, URLs, specs, lists) lives there.
- **Spine and other per-reply rules:** one line, never delays the audio.
- **Budget:** one speech generation per turn plus at most one other tool call, unless Michael asked for research or a write. Do that work, then report it in voice.

## Voice selection

Read the seat's Agent Index voice fields (see audio-session-voices.md). Order: session override, then the seat's Generated Voice, then the fleet default. Voice belongs to the seat, not the model. An unregistered seat uses the default and says so once; never invent a permanent voice without Michael's pick.

## Failure and off

- Generation fails: give the same words as text and say "audio failed" in one line.
- Off: text replies resume. The session task and its notes stay.

## Scope

On-demand session procedure. Not live calling, background monitoring or autoplay. A slash trigger is honored when this file is available to the responding session.

## Retired (2027-01-02)

Talkback Player (artifact 12cwjm-70713), the Talkbacks database as a playback source, Kokoro on-device voices, per-reply Talkback records, Play links. Reason: a library broke back-and-forth, and device voices read as computer-made. See the round 4 synthesis on task 17tuucr56ey.
