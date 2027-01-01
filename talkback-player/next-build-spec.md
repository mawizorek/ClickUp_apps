# Talkback Player | next build spec

Status: In review. Owner: Dexter (app). Corey (ClickUp side).
Preview artifact (sample data, no database yet): https://app.clickup.com/36074068/artifact/12cwjm-70713

## Why

Audio-session replies currently pay for speech generation on every reply, and the hook has each answer written twice (task comment plus a separate listening script). Talkback Player moves speech to the device: Brain writes one record per reply, a ClickUp Live Artifact reads it and speaks it with the browser's built-in voice. Generation cost for audio goes to zero. Text is written once.

## Model: a music player for sessions

Session = album. Agent = artist. Reply = track. Reply text = lyrics. Michael's message = the line above the lyrics.

Live Artifact with its own private databases. Not a GitHub Pages app: the repo is public, and replies must stay private.

Record: Session

- Title: session name.
- Session Task: url to the ClickUp session task.
- Statuses: Active, Wrapped.

Record: Reply

- Title: short track title, written by the agent (not the first sentence).
- Description: the full spoken text, written for the ear. This IS the transcript.
- Your Prompt: long-text, Michael's message that triggered the reply, verbatim or trimmed to its ask. Shown above the lyrics, never spoken.
- Agent: dropdown (Dexter, Corey, Fiona, Milo, Brain, other). Drives grouping and voice choice.
- Session: relation to Session (n:1).
- Written Tail: long-text for links, field lists, anything meant to be read not heard. Shown under the lyrics, never spoken.
- Statuses: New, Played, Archived.

## Screens

Thin index router plus one module per screen.

- Library: group by session or by agent (segmented toggle), newest first inside each group, full-text search across titles, prompts and replies. Playing track shows a pulse dot.
- Now Playing: track title, agent, session; Your Prompt block; lyrics as one line per sentence, current line lights word by word from speech boundary events (rate-based estimate when a voice sends none); tap any line to jump there.
- Transport: ticked timeline with one checkpoint node per sentence (checks off as spoken, tap to jump), prev/next track within the current grouping, play/pause, rate cycle (0.9 to 1.5).
- Auto-advance: finishing a track plays the next one in the same album (or artist, when grouped by agent).
- Phone: Library and Now Playing are two tabs; wide screens show both side by side.

## Brain write path

One create call per reply into the Reply database, with Your Prompt and Session set. New session = one Session record first. No reads of prior replies, no appends, no file rewrites. Chat reply carries the player link and session task link only.

audio-session.md gains a delivery option: `delivery=player` (new default once shipped) writes a Reply record; `delivery=generated` keeps today's speech generation for cases that need a real audio file (sharing, export). Step 3 becomes: compose once in spoken register; that text is both the record and the session comment.

## Corey (ClickUp side)

- Whether the session task comment becomes a one-line pointer to the Reply instead of a second copy.
- Archive rule so the library stays skimmable (Played older than 7 days to Archived; archived still searchable behind a toggle).
- Sidebar pin for the player.

## Risks and edge cases

- iOS/iPadOS blocks speech that starts without a tap. First play needs one tap; auto-advance after that works while the page stays foregrounded.
- Screen lock or app switch stops speech on iOS. Resume from the current sentence, not the top.
- Long utterances get cut off in some browsers. Speak sentence by sentence (the preview already does).
- Voice quality depends on installed device voices. Enhanced or Premium Siri voices: one-time download in Settings > Accessibility > Spoken Content > Voices.
- Live refresh: refetch on focus; no claim of push.
- Your Prompt capture doubles nothing expensive: it's Michael's text, already in context, written once.
- Does not reduce the cost of writing the reply itself. Savings are speech generation plus the duplicate script.
- Unknown: whether Michael's usage cap counts speech generation separately from text. Measure a week before and after.

## Out of scope

Live voice calling, background audio with screen locked, exporting audio files, album art.
