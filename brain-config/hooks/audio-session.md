# Audio session

Use when Michael invokes `/audio-session`, `/audio-session=on`, or asks to work through a session task with spoken replies. `/audio-session=off` ends spoken delivery for this session. `/audio-session voice=<voice>` changes the current voice without changing saved defaults.

Keep the written working record in one session task; deliver audio through Talkback Player and navigation back to that task in the invoking conversation. This complements talkback-mode.md, which owns register and compression, not audio routing.

## Talkback Player

App: https://app.clickup.com/36074068/artifact/12cwjm-70713
Database: Talkbacks, list id `1400600000009868`, task type Talkback (1048).
Spec: `talkback-player/next-build-spec.md`.

Field ids:
- Speaker `542aae27-9959-432b-b1ce-b6de3e8a82bd` (short text: Agent Index slug, or `michael`)
- Model `b87239c1-6ff2-4790-b1f2-71169b28ecb2` (short text)
- Source Comment `15c83b78-457d-4c1b-bb2f-600fa76d4e32` (url of the comment holding the text)
- Excerpt `41b3641c-5f7d-4f42-98f9-e5536a9dceb6` (text, 200 characters, only when the source is a Brain-chat message)
- Session Task `a3469ad6-182a-4488-b3e4-7617e5d5c691` (url)
- Workstream `ab503cfc-5687-4189-9787-c697c2031045` (url of the first session task in the pickup/handoff chain)
- In Reply To `2e05487b-bee6-49b4-a0f6-2ba65dba653b` (relationship to another Talkback, by task id; custom-field type `tasks`)
- Audio `4f273ee4-7ccb-4b69-af16-ce4a15c548f5` (attachment)

Statuses: New, Played (the player closes on finish).

## Start or resume

Resolve the invoked repo-agent normally. Use the supplied session task or locate the current session's task before creating another on the Agent Activity Board. Do not silently adopt a different model session's task. Read its description and current discussion. Keep the task URL as the session return address. Capture enough context for a cold pickup, marking proposals separately from accepted decisions.

Workstream: a fresh session copies the Workstream line from its handoff warm-start block. No line = this session task is the Workstream.

Enabling this mode requests routine transcript posting to the chosen task and record writes to the Talkbacks database; comply with any platform confirmation requirements. It is not approval for messages to other recipients, destructive operations, or unrelated edits.

## Each substantive reply

1. Read only what changed in the task discussion since your last posting; do not expand the full thread when the conversation already holds it.
2. Write the answer ONCE, for the ear: brisk, no preambles, no repeated conclusions, critical uncertainty kept. Field catalogs, ids and URLs go in a short written-only tail after a `---` line. Post it as the peer task comment (collaboration: the existing contribution thread; single session: standalone comment). Verify the receipt.
3. Generate audio from that same text above the `---` line, in the speaker's registered voice. Never a second script. Never transcribe generated audio.
4. File one Talkback record: title (6 words max, headline style, no agent name), Speaker, Model, Source Comment = the receipt URL, Session Task, Workstream, In Reply To = the Talkback it answers. Michael's own prompt gets its own record first (Speaker `michael`, Excerpt, no audio), so replies point at it. Attach the audio file to the record.
5. Only after steps 2 to 4 are confirmed, return in the invoking conversation: one line, the Talkback Player link, and the session-task link. No audio file in chat, no third copy of the text.
6. If any step fails, say which one and hand over what exists. A failed record write means no Play link. Never claim a save without a receipt.

Workshop and other multi-voice turns: every seated voice gets its own record replying to the opening post's record, in its own voice.

## Voice selection

Read audio-session-voices.md. Resolve session override, then saved agent entry, then default. Verify the voice is supported by the speech generator available in the current environment. Unsupported choices require a visible fallback, not a fabricated match. A seat change resolves the new seat's voice; a session-wide explicit override remains until cleared. Voice belongs to the seat, not the model.

Voice identity belongs in the registry; procedure stays here. Save permanent agent assignments only when selected or approved. Leave unassigned agents on the fallback instead of inventing permanent personalities. Voice changes affect generated audio only, not any native live-voice feature. (Planned: registry moves to Agent Index fields per spec v2; until then this file is the source.)

## Scope

This is an on-demand session procedure, not background monitoring, live calling, or an automatic interceptor for every ClickUp conversation. A slash trigger is honored when its instructions are available to the responding session. Do not claim platform-level command registration or automatic playback.

## Checks

- Existing task: reuse it, post one written contribution, file one record, return the player link.
- Agent swap: resolve the new saved voice without copying procedure into its profile.
- Missing voice or audio failure: report it, still file the record without audio (the player speaks it with a device voice and tags it).
- Off: stop generating audio and filing records; retain the task and its history.
