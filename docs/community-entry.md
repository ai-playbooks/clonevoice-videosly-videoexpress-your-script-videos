# Your Script, Your Voice, Your Video

- **Built with** CloneVoice.ai, VideoExpress.ai and Videosly.ai
- **Workflow slug** `your-script-video-three-apps`
- **Version** 0.1.0 · 2026-12-04
- **Tags** Voice cloning, faceless video, captions, browser automation, MCP

Give the agent an MP3 of your voice and your pasted script. CloneVoice makes the narrator, VideoExpress makes the silent shots and Videosly combines them in an editable video. Your script is read word for word.

## What you need

- An MP3 with a single clear speaker. Use your own voice or one you have written permission to clone.
- The script you want read aloud.
- Access to voice creation in CloneVoice, clip generation in VideoExpress and the Videosly MCP. Videosly includes its MCP with All-Access. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)
- One chat with browser control and the Videosly MCP enabled. If a connection needs a key, you enter it privately in the app.

## Run the workflow

1. Paste the prompt below, attach your MP3 and paste your script. Defaults are vertical 9:16, captions on and no music.
2. Check the word count and estimated runtime. Approve the verbatim split and proposed visuals before assets are created.
3. The agent reuses or creates your clone in CloneVoice, makes private silent shots in VideoExpress and assembles the video in Videosly. You handle file attachment, Terms, sign-in, permission, consent and billing.
4. Review the project and ask for any edits. Say “render an MP4” when you want a file.

The original idea-based workflow was tested end to end on 2026-12-04. Pasted-script intake, shot approval and the exact-text check are **(to confirm in a run)**. The Videosly voice picker fallback is **(to confirm in app)** and a temporary working narrator requires your explicit agreement. [Original test record](tested-run.md)

## Copy this prompt

```text
Use my attached MP3 and pasted script to make one editable Videosly video in my cloned voice. Default to 9:16, captions on and no music. Ask for missing inputs or unclear voice permission. If I give an idea, topic or notes, ask whether I want to paste a script here or use the idea-based original. Keep my script verbatim.

1. Check browser automation and Videosly MCP in this chat. Read videosly_get_guide and videosly_get_usage. Flag headings, scene or speaker labels, stage directions, URLs, emojis, hashtags, numbers or symbols such as "$787K" and "7%", and claims I may want to check. Ask what to do about each item. Wait for my answer and apply only changes I specify. Estimate seconds as word count divided by 2.2. If it exceeds limits.video.max_duration_sec, report the estimate and limit and stop before creating anything. Keep my words intact.
2. Split at sentence or clause boundaries. Split sentences over about 22 words and merge shots under 3 seconds with a neighbour if there is one. Round up the estimated seconds for each clip request, within 3–10 seconds. Longer reads hold the last frame. Give the total word count and runtime estimate, plus a table with shot number, exact script slice, estimated seconds, requested clip length and proposed visual. Wait for approval of the split and visuals before creating assets.
3. Reuse my completed clone in CloneVoice My Voices if one exists. Otherwise open the form at app.clonevoice.ai. I attach the MP3 and tick the terms box. I handle sign-in, codes, keys, authorization, consent, Terms, billing and user screens privately. Pause observation until I return control on a nonsensitive screen. Use the numeric id from the clone's result block as clonevoice:<id>. The uuid fails. If lookup fails, use the Videosly browser for that step. Script → CloneVoice is in the editor (to confirm in app). Prefer a supported unvoiced draft if the picker needs a project. A private temporary narrator needs my explicit approval after you explain any extra revoicing usage. Apply my clone in the same project before delivery.
4. Make one private, silent clip per approved shot at app.videoexpress.ai. Tag both prompts with a unique project, shot and take. Switch public gallery sharing off before Create Image and Create Video. Set the ratio, Advanced Mode, Video Only (No Sound) and the manual clip length. Leave narration and lip sync off. Preview each take.
5. Use videosly_find_media {"source":"videoexpress"} and match each finished take to its ve:<id> by tag and preview. Choose captions and any requested music with videosly_find_options. Assemble the shots in one videosly_generate_video composition or the agreed draft. Consecutive shots can share a passage to reduce voice takes. Before generation, join the actual narration fields with spaces and check they equal my script after normalising whitespace on both sides. Set look.voice to my clone, record videoId and use a unique idempotencyKey. Reuse the key for identical retries only.
6. Run one cloned-voice project at a time. Poll videosly_get_video at pollAfterSec. Retry a failed first-clip 404 once unchanged if retries remain. If voice progress stops, check CloneVoice My Audio after 5 minutes. Replace a stalled project once with a new key only if it stays generating with counts unchanged for 20 minutes, at least one take is missing and none failed, every expected take is Completed in My Audio on two checks at least 10 minutes apart, and a fresh status check agrees. Open the ready project to verify my voice, words, clips, captions and runtime. Use videosly_edit_video for fixes, or the Videosly browser for a single unsupported edit or connection, then verify by MCP. Return the player or actual link and flag unchecked playback.
7. On request for an MP4, wait for any active export. If none started or the automatic export failed while the video stayed ready, call videosly_render_video once on that videoId. Return the download link when ready. If the manual render fails, report the error and give me the ready project. Leave posting, scheduling and deletion out.
```

## Example

Attach your MP3 and paste the exact lines you want spoken. See how a pasted script about a cold glass becomes four shots in the [worked example](../examples/cold-glass.md).
