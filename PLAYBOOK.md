# Make a narrated video from one MP3 and your script

The finished deliverable is one editable Videosly project. CloneVoice supplies the narrator through its connection to Videosly. VideoExpress supplies a silent clip for each segment through its own connection to Videosly. Videosly times the clips to the narration, adds captions and handles subsequent edits.

The idea-based run on 2026-12-04 confirmed the CloneVoice form, the VideoExpress dialog and Videosly generation with connected clips in the cloned voice. The pasted-script intake, split approval and exact-text assembly check are **(to confirm in a run)**. **(to confirm in app)** marks UI paths or writes that still need a signed-in walkthrough. Check the live tool schema and visible controls before acting. [What was tested](docs/tested-run.md)

## 1. Start with the user's two inputs

Use the user's MP3 and pasted script. Ask for either input if missing. Establish voice ownership or written permission before uploading. If the text is clearly a topic, idea or bullet notes, ask whether the user wants to paste a script here or use the idea-based original. Wait for their choice. Do not write a script for them. Defaults are vertical 9:16, captions on and no music. VideoExpress also supports landscape 16:9.

Check for browser control and Videosly MCP in the same chat. Run `videosly_get_guide {}` and `videosly_get_usage {}`. Confirm that create and edit tools are available. If access has expired, the user reauthorizes privately.

## 2. Check the script, split it into shots and get approval

**(to confirm in a run)** The pasted script is the narration, word for word. Keep its wording, punctuation and order. Flag anything likely to be spoken literally, such as headings, “Scene 1:”, bracketed directions, URLs, emojis, hashtags or speaker labels. Flag numbers or symbols the clone may misread, such as “$787K” or “7%”, and claims the user may want to check. Ask what to do about each item and wait for their answer. Apply only the changes the user specifies, then use that version as the script.

Estimate seconds as word count divided by 2.2. In cloned-voice runs on 2026-12-04, 149 words took 69 seconds and 93 took 44 seconds. The guide’s 2.9 words per second is for built-in narrators. Compare the estimate to `limits.video.max_duration_sec` from `videosly_get_usage` before creating any assets. If it exceeds the limit, tell the user the estimate and the limit, then stop. Leave their script intact. Recalculate if they supply a revision.

Make contiguous, verbatim slices at sentence or clause boundaries. A sentence over about 22 words needs two or more shots. Merge a slice under 3 seconds with a neighbour and adjust nearby boundaries if the merge would exceed 10 seconds. If no suitable split is clear, show the proposed boundary and ask the user. For a script under 3 seconds, use a single 3-second clip. Request each clip at the shot’s estimate rounded up, within 3–10 seconds. Videosly holds the last frame if the read runs longer than its clip.

Show the total word count and estimated runtime. Present a table with shot number, exact script words, estimated seconds, clip length to request and proposed visual. Join the slices in order to check that they reproduce the script, allowing only whitespace differences. Write the visuals and wait for approval of the split and visuals before creating anything. [Writing shot prompts](docs/video-prompting.md) · [Worked example](examples/cold-glass.md)

## 3. Clone the voice and identify it in Videosly

Use browser automation at app.clonevoice.ai. Reuse a completed clone of this speaker if My Voices has one. Otherwise open Clone Voice and fill in name, language and gender. Have the user attach the MP3 and tick the terms box. When they return control, click Clone Voice once and wait for Completed. Read the numeric `id` from the clone's result block. Videosly takes `clonevoice:<id>`. The `uuid` fails. Record the clone's name, language and explicitly displayed nonsecret voice ID. [CloneVoice procedure](skills/clonevoice-videosly-videoexpress-your-script-videos/references/clonevoice-browser-flow.md)

The user handles passwords, verification codes, API keys, consent boxes, Terms and connection grants. Hand over before opening a screen likely to expose a secret. Resume on a nonsensitive view after the user returns control. Leave user management, transactions, billing, purchases and upgrades with the human.

Use the actual CloneVoice ID with `look.voice: "clonevoice:<voice id>"`. If there is no ID yet, try `videosly_find_options` for the exact clone. Built-in narrators appeared in the observed voice search. A similar name is insufficient.

**(to confirm in app)** If MCP cannot identify the clone, automate only the lookup or connection at app.videosly.ai. The public help describes **Script → CloneVoice** in an existing video's editor. For a fresh run, check whether a visible chooser provides the ID before project creation. If only a name is exposed, use the picker on this job's own editable project. Prefer a documented unvoiced MCP draft that supports assembly on the same ID. If generation must come first, explain that a private working narrator and later revoicing may use extra voice generation. Obtain explicit agreement before creating the draft. If no viable route is agreed, stop before generation. [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videosly-browser-fallback.md)

## 4. Make the silent clips in VideoExpress

Use browser automation at app.videoexpress.ai. In **Create with AI → Create Video From Prompt**, make one clip for each approved segment. Start the image and motion prompts with the same unique project, segment and take tag. Set the correct ratio and turn public gallery sharing off before creating either an image or a video.

Generate and select the start image. Turn **Advanced Mode** and **Video Only (No Sound)** on. Leave lip sync and narration off. Enable **Manual Video Length, sec**, set the target, recheck it, then submit. Preview the result in **My AI Videos**. Record the chosen take and any displayed ID. Make a replacement only for a failed shot and give it a new take tag. [VideoExpress controls and checks](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videoexpress-browser-flow.md)

## 5. Bring the clips together in one Videosly project

1. Call `videosly_find_media {"source":"videoexpress"}`. The connection exposes finished clips as `ve:<id>`. Match every accepted take by its unique tag and preview. Keep an ordered segment-to-ID map. Check sync or the integration if a clip is missing. If Videosly reports the connection is absent, automate the nonsecret part at app.videosly.ai, hand over for authorization, then repeat this MCP lookup. **(to confirm in app)** [Connection handoff](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videosly-browser-fallback.md)
2. When captions are on, choose a preset using `videosly_find_options`. Honor the user's caption setting. If music is requested, look up a track and set it low enough for narration. For no music use the connector's `none` option.
3. Apply the [stall guard](skills/clonevoice-videosly-videoexpress-your-script-videos/references/stall-recovery.md). Submit one `videosly_generate_video` request with a unique `idempotencyKey`, the ratio, and `composition.segments` in approved order. Each segment has its exact `narration`, a `passage` number and `images: [{"media":"ve:<matched id>"}]`. Consecutive shots can share a passage and use one voice take, reducing the number of takes. **Before generation (to confirm in a run)**, join the actual `narration` fields with spaces and compare them to the user's script after normalising whitespace in both. They must match exactly. Set `look.voice` to the resolved clone, include the selected captions and music, and retain the returned `videoId`. [MCP fields and examples](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videosly-mcp-flow.md)
4. **(to confirm in app)** If only the picker can apply the clone, use the chosen draft route **in place of** the direct clone-ID call in item 3. For an unvoiced draft, follow the live schema. For an explicitly approved provisional read, confirm the project will be private, find the temporary voice by MCP and generate the composition once. When the draft is ready, use the Videosly picker to apply the named clone across the intended narration. Return to MCP on the same `videoId` and verify that the regenerated audio uses the clone before delivery. If revoicing fails, leave the draft pending.
5. Poll `videosly_get_video` after the supplied `pollAfterSec`. On failure, read the reason and check for missing pictures. If a request timed out, reconcile its status before retrying. Use the same key for an identical generation retry.

## 6. Review, edit and deliver

Open the ready project with `videosly_open_video`. Match the scenes to the clip map and check the requested aspect ratio and actual duration. Listen for the intended clone across every segment, clear narration, clean cuts and caption timing. Check that the opening and last words are audible. Captions produced from the clone's audio can differ from the approved text. [Videosly caption behavior](https://videosly.ai/knowledge-base/troubleshooting/)

Apply fixes through `videosly_edit_video` on the same project. Use actual scene IDs and the current operations. For an unsupported edit, use the Videosly browser for that change, then reopen the same project through MCP. Change spoken text only as the user specifies. Repeat the exact-text check before regenerating speech. If playback cannot be heard, disclose the listening check still needed.

Return the real player or returned link, the project ID, applied clone and actual duration if available. Identify outstanding checks. On an MP4 request, check `mp4Status` with `videosly_get_video`. Wait for an active render. If none started, call `videosly_render_video` once. On 2026-12-04 an automatic render failed near the end while the video stayed ready. One `videosly_render_video` call on the same ID fixed it. For that failure, re-render once and monitor. Return the issued download link on completion. If the manual render fails, report the error and deliver the ready project. Leave posting, scheduling and deletion outside the workflow. [Troubleshooting](docs/troubleshooting.md)
