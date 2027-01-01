# Talkback Player · next build spec

Status: In review (spec v2). Owner: Dev Dexter. ClickUp side: ClickUp Coach Corey.
Deliberation: Agent Activity Board task "Maestro Mira + Workshop (Opus 5.5) · Talkback Player · Jan 1" (rounds 1 to 3). This file holds rulings and synthesis only.
Preview (sample data, v3 lean thread): https://app.clickup.com/36074068/artifact/12cwjm-70713

## What it is

A chat-thread player for agent audio replies. Sessions or agents on the left, the thread on the right, one play button per message, words light as it plays, auto-continues down the thread. Replaces audio files dropped into chat.

## Rulings (Michael, Jan 1 2027)

- Real backend database.
- Browse by session and by agent.
- Text under the recording, lyric style. Lean chat-thread look, no ornament.
- Michael's input is captured for reference.
- Voices are editable in the app as the real agent voice settings.
- Generated voice for every agent. Device speech is fallback only.

## Grain

One record per message, from anyone, Michael included. The record is an index card, not a copy: text lives once, in the source comment.

Message fields:
- Speaker: agent slug from the Agent Index, or michael
- Model: e.g. Opus 5.5
- Source Comment: link to the comment that holds the text
- Excerpt: 200 characters, only when the source can't be read by the player (Brain-chat prompts)
- In Reply To: self-join to the parent message; fallback url field if the database can't self-relate
- Session Task: link to this chat's Agent Activity Board task
- Workstream: link to the first session task in the pickup/handoff chain
- Audio: attached generated file
- Status: New, Played (agent messages only)

No Session table (Agent Activity Board tasks are the sessions). No Agent table (the Agent Index is). No voice on the record.

## Voices

Agent Index fields: Generated Voice, TTS Model, Voice Direction, Device Voices (comma list, platform names mixed).

Lookup per message: attached file, then Speaker's Device Voices installed on this device, then default pool by stable slug hash, then device default.

Cast before play: the whole workstream is cast before the first word, in order of first appearance. Collisions go to the speaker's next name, then the pool, then a shared voice with alternating pitch. Rate is Michael's only.

One voice per seat, across models.

Visible fallback tags: device voice, unknown speaker, can't speak here. Agent Index unreachable: last saved cast. Playback never waits on a lookup.

Editor: this device's voices, audition on the agent's last real message, one approval to save. Generated voices shown as text with a re-audition-in-chat link.

## Write path (per message, audio mode on)

1. Post the message as the session-task comment (already required by the transcript gate). Written for the ear; links go in a written-only tail.
2. Generate audio in the Speaker's registered voice from that same text. Never a second script.
3. Create one Message record with the fields above and the file attached.
4. Chat gets a Play link only after step 3 is confirmed.

Never transcribe generated audio.

## Ordering and integrity

Thread order: reply chain first, created time second. Edited source after the file was made: "source changed" tag. Deleted source: greyed removed row.

## Pickup and handoff

Handoff warm-start block carries one line: Workstream: <first session task link>. Pickup copies it forward. The player opens a workstream at the last played message.

## Build step 0 (before any UI)

Prove: comment read by link for task comments and Brain-chat prompts; database self-join; Fiona's real Agent Index slug (registry keys her as fmp-frank).

## Ship checklist

- audio-session.md: step 3 rewritten to write once + record write + delivery to player
- audio-session-voices.md: Milo and Fiona move to Agent Index fields; audition history stays; seat rule repointed, same commit
- Handoff template: Workstream line
- Tool Index row for Talkback Player
- VERSIONS.md line
- Sidebar pin

## Cost note

Generated-for-all keeps per-message audio generation. Savings come from write-once text, no duplicate script, no re-transcription, and short index records. Workshop turns generate one file per lens. Measure one week against the old flow before calling it a win.

## Out of v1

Session voice overrides, per-agent pitch, archive automation, settings screen.
