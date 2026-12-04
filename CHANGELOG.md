# Changelog

## 0.1.0 (2026-12-04)

- Forked from v0.3.1 of the idea-based original. This workflow takes an MP3 and a pasted script, which becomes the narration verbatim.
- Added a duration check at about 2.2 words per second, a verbatim shot table with visual approval, and a check that the submitted narration matches the script.
- Kept the existing app workflow and stall guard. Documented one manual re-render if an automatic MP4 export fails while the video stays ready.

## Original repo history

### 0.3.1 (2026-12-04, stall guard)

- Found why two test videos hung on "generating": CloneVoice had finished every voice take and Videosly never picked one up. It happened only when several cloned-voice videos overlapped.
- Added `references/stall-recovery.md`: one cloned-voice project at a time, finished clips only, attempt and key bookkeeping, a stall clock checked against CloneVoice My Audio (verified at 20 minutes with two agreeing checks), one unchanged retry for the clip 404, one replacement for a verified stall, and a playback check before delivery. Reviewed by a second model and revised.
- Recorded a second failure (404 on the first VideoExpress clip) that one `videosly_retry_video` fixed.
- The two-clip test project now finished: 19 seconds, two scenes, cloned voice.

### 0.3.0 (2026-12-04, tested end to end)

- Ran the whole workflow once with real accounts: cloned voice in CloneVoice, two private silent clips in VideoExpress, one narrated and captioned Videosly project in the cloned voice.
- Voice ID: Videosly needs the numeric `id` from the clone's result block in CloneVoice My Voices. The `uuid` is accepted and then fails. The clone is not listed by `videosly_find_options` and still works by ID.
- CloneVoice: recorded the real form (name, language, gender, upload types, 10-minute upload limit, terms box) and the reuse-an-existing-clone check. File attach and the terms box are user steps.
- VideoExpress: recorded real defaults (public gallery ON, image prompt enhancer ON), the wide-viewport and form-fill notes, and that the Videosly label comes from the video prompt.
- Videosly: `durationSec` is milliseconds and `null` while a clip renders; added the confirmed call shape and the cloned voice's reading pace.
- Added docs/tested-run.md.

### 0.2.0 (2026-12-04, documentation draft)

- Corrected the two connections into Videosly. The cloned voice comes from CloneVoice and the silent shots come from VideoExpress.
- Added the full playbook, agent entry points, paste-in prompt, ChatGPT setup and a four-segment landscape example.
- Added a Videosly browser fallback for missing integration setup, clone selection and a single unsupported edit. Each branch returns to MCP and checks the target project.
- Corrected clip matching, privacy handoffs, retry behavior and caption troubleshooting. Distinguished observed read-only results from signed-in paths and writes still awaiting a walkthrough.

### 0.1.0 (2026-12-04)

- First draft of the MP3-to-video workflow, built from published guidance and read-only Videosly MCP calls.
