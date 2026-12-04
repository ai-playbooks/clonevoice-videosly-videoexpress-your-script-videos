# What the test run confirmed (2026-12-04)

This is the original idea-based run. The pasted-script step has yet to have its own end-to-end run. Script intake, shot approval and the exact-text assembly check are **(to confirm in a run)**.

One full run with real, signed-in accounts: a voice cloned in CloneVoice, two private silent clips made in VideoExpress, and one narrated, captioned 16:9 Videosly project in the cloned voice. The agent drove CloneVoice and VideoExpress in a browser and Videosly through its MCP tools.

## Confirmed

| Step | What happened |
|---|---|
| CloneVoice form | Clone Voice has Voice Name, Language, an optional sample script, an uploader (MP3, WAV, WEBM, OGG, M4A, up to 10 minutes; microphone up to 1 minute), Gender, a terms-of-service checkbox and one Clone Voice button. |
| Clone status | My Voices shows the clone's card with name, language, gender and status **Completed**. |
| Voice ID | The card's result block holds a `uuid` and a numeric `id`. Videosly takes `clonevoice:<numeric id>`. With the `uuid` the call is accepted and the video then fails: "CloneVoice: The voice id field is required." |
| Voice lookup | `videosly_find_options` (voices) lists built-in narrators only. The clone is not listed and still works by ID. |
| VideoExpress dialog | Create with AI → Create Video From Prompt. Public gallery sharing and the image prompt enhancer are on by default and were switched off. Video Only (No Sound) and a manual length of 7 and 8 seconds were set. Each clip started from a generated image (about 20 seconds). |
| Clips reach Videosly | `videosly_find_media {"source":"videoexpress","query":"<tag>"}` returned both clips as `ve:<id>`. The label is the start of the video prompt. `durationSec` is in milliseconds and is `null` while a clip renders. |
| Assembly | One `videosly_generate_video` call with `{"media":"ve:<id>","start":0,"end":N,"volume":0}` per segment, `look.voice` set to the clone and `music.track: "none"`. The finished project is 19 seconds, two scenes, default captions, in the cloned voice. The first attempt stalled and the second needed one retry: see the [stall guard](../skills/clonevoice-videosly-videoexpress-your-script-videos/references/stall-recovery.md). |
| Longer films | Four films of 60 to 150 seconds built from uploaded clips (`lib:<id>`) were narrated in the same cloned voice through the same call. Three finished on the first attempt; one stalled while five videos overlapped and finished in about 2 minutes when resubmitted alone. A 60-second film (149 words) came out at 69 seconds, 1920×1088, with its MP4 rendered automatically. |
## Not covered by this run

- **Attaching the MP3 by the agent.** The tester's clone already existed, so the agent reused it. In the browser used, the agent had no way to fill a file input, so attaching the file is written as a user step, together with the terms box.
- **The Videosly browser fallback** (voice picker, connection setup screens). The connections were already in place and MCP did everything.
- **`videosly_edit_video` operations** such as `change_voice` or replacing a clip.
- **Vertical 9:16.** The run was 16:9. Both apps offer 9:16.
- **Posting or scheduling.** Out of scope for this workflow.

## Practical notes

- Widen the browser to about 1440×900 before opening the VideoExpress dialog.
- Fill prompt boxes with a form-fill action. Select-all and type merged the new text into the old.
- Use one fresh tag per run at the start of the video prompt so the clips can be found by search.
- Run one cloned-voice project at a time. With five generating together, two stayed one voice take short for 25 minutes although CloneVoice showed every take Completed. Keep polling while a job moves; for a count that stops, follow the [stall guard](../skills/clonevoice-videosly-videoexpress-your-script-videos/references/stall-recovery.md) before replacing anything.
