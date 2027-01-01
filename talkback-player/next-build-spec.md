# Talkback Player | next build spec

Status: Scratch. Owner: Dexter (app). Corey (ClickUp side).

## Why

Audio-session replies currently pay for speech generation on every reply, and the hook has each answer written twice (task comment plus a separate listening script). Talkback Player moves speech to the device: Brain writes one text record per reply, a ClickUp Live Artifact reads it and speaks it with the browser's built-in voice. Generation cost for audio goes to zero. Text is written once.

## Shape

Live Artifact with its own private database. Not a GitHub Pages app: the repo is public, and replies must stay private.

One record type: Reply.

- Title: first line of the reply, for scanning.
- Description: the full spoken text. Written for the ear; this IS the transcript.
- Agent: dropdown (Dexter, Corey, Fiona, Milo, Brain, other). Drives voice choice.
- Session Task: url back to the session task, when there is one.
- Written Tail: long-text for links, field lists, anything that should be read not heard. Shown, never spoken.
- Statuses: New, Played, Archived.

## Player screens

Thin index router plus one module per screen.

- Queue: newest first, dark theme. Each card shows agent, time, first line, play button, tail links. Tapping play speaks the reply and marks it Played.
- Player controls: play/pause, skip back 15s equivalent (restart current sentence), rate slider (default ~1.15 to match the 195-210 wpm target), voice picker per agent, saved on device.
- Settings: voice map per agent, auto-advance to next New reply after one finishes (chain continues without extra taps once started).

## Brain write path

One create-task call per reply into the Reply database. No reads of prior replies, no appends, no file rewrites. Chat reply carries the player link and the session task link only.

audio-session.md gains a delivery option: `delivery=player` (new default once shipped) writes a Reply record; `delivery=generated` keeps today's speech generation for cases that need a real audio file (sharing, export). Step 3 becomes: compose once in spoken register; that text is both the record and the session comment.

## Corey (ClickUp side)

- Where the Reply database sits relative to session tasks; whether the session task comment becomes a pointer to the Reply record instead of a second copy.
- Archive rule so the queue stays short (Played older than 7 days to Archived).
- Whether the player link gets pinned in the sidebar.

## Risks and edge cases

- iOS/iPadOS blocks speech that starts without a tap. First play of a listening session needs one tap; auto-advance after that is allowed while the page stays foregrounded.
- Screen lock or app switch stops speechSynthesis on iOS. Player must resume from the current sentence, not the top.
- Long replies: some browsers cut off very long utterances. Split text into sentence chunks and queue them.
- Voice quality depends on installed device voices. Enhanced or Premium Siri voices need a one-time download in iOS Settings > Accessibility > Spoken Content > Voices.
- Live refresh: the player must poll or refetch on focus; no claim of push or autoplay.
- Does not reduce the cost of writing the reply itself. Savings are speech generation plus the duplicate script.
- Unknown: whether Michael's usage cap counts speech generation separately from text. Measure before and after a week of use.

## Out of scope

Live voice calling, background monitoring, exporting audio files.
