# Assemble and edit with Videosly MCP

Read-only calls were exercised on December 4, 2026. They returned the guide, account limits, caption and voice options, and connected VideoExpress clips with `ve:` IDs. A full run on the same day then confirmed `videosly_generate_video` with connected `ve:` clips and a `clonevoice:` voice, polling with `videosly_get_video` and automatic MP4 rendering. Edit operations and the browser handoffs are still **(to confirm in app)**. Use the current tool schema for required fields and allowed operations. Tool arguments below are examples.

## Check the connector

Call `videosly_get_guide {}` once in the conversation and `videosly_get_usage {}`. Check `features.has_mcp`, `limits.video.max_duration_sec` and concurrency. Confirm the generate and edit tools are present. If missing, have the user connect or reauthorize privately, then repeat the reads. Estimate script seconds as word count divided by 2.2. If it exceeds the duration limit, report both values and stop before making anything. Keep the script intact. A project with a clip in each segment needs no workflow preset.

## Resolve the voice

1. Carry forward the unique clone name, language and any explicitly identified, nonsecret voice ID from CloneVoice. The generation schema accepts `look.voice` as `"clonevoice:<voice id>"`. Add the prefix once.
2. Without an ID, use `videosly_find_options` with `{"kind":"voices","query":"<exact clone name>"}` and the language if known. Check that a match is explicitly the connected CloneVoice clone. In testing the voice search returned only built-in narrators: **a CloneVoice clone is not listed there, yet it works by ID**. So take the numeric `id` from the clone's result block in CloneVoice **My Voices** and pass `look.voice: "clonevoice:<id>"`. Do not use the `uuid` from the same block: the call is accepted and the video then fails with "CloneVoice: The voice id field is required." An empty search does not establish that the integration is disconnected.
3. If lookup cannot identify the clone, use the [Videosly browser fallback](videosly-browser-fallback.md). Its pre-generation and existing-project branches have different exit conditions. Never guess an ID, accept a suggested near match or let an omitted voice default silently. Use a provisional voice only under the fallback's explicit approval conditions. Establish a viable voice route before making clips where possible.

## Match the connected clips

Call `videosly_find_media {"source":"videoexpress","limit":20}`. A returned `ve:<id>` is already usable as scene media. There is no download, upload or second import call in this workflow.

- For each approved segment, match the accepted take using its tag, preview and the VideoExpress ID if available. Use the exact ID **returned by MCP**. A tag such as `GLASS-K4 S03 T1` distinguishes this job and take from another `S03`.
- Keep a small map of segment, approved narration, target seconds, accepted take and returned `ve:` ID. Put rows in script order regardless of result order. Page or narrow the lookup using the live schema if the relevant clip is outside the first result set.
- If clips are missing, check that they finished in VideoExpress, refresh the lookup after allowing for sync, then use the [connection fallback](videosly-browser-fallback.md) only if indicated. A permission error, zero results and a disconnected integration require different checks. Never fill missing slots with a similar clip or stock picture.
- `durationSec` is in **milliseconds** despite its name: a 7-second clip returned `7041.667`. It can be `null` while VideoExpress renders the clip and for a short while after: look again before using the clip. `label` is the start of the clip's Video and Audio Prompt, which is where the tag shows. `start` and `end` in `images[]` are in seconds.

## Prepare the composition

Use the verbatim script slices from the approved shot table. The cloned voice read about 2.2 words per second (149 words in 69 seconds and 93 in 44 seconds on 2026-12-04). The guide's 2.9 is for built-in narrators. Spoken wording changes come from the user.

Use `videosly_find_options {"kind":"captions","query":"clean"}` and use the returned preset ID. For music, use `kind: "music"` and a returned track. Default to no music with the documented `none` choice. Use the user's requested caption and music choices when supplied.

## Create one editable project

Apply the [stall guard](stall-recovery.md). Use one `videosly_generate_video` request for the approved composition. Set a supported `aspectRatio` and fill the title, description and hashtags per the guide. Supply `composition.language` and one `segments` entry per approved shot in order. Each has a `passage` number, its exact `narration` and `images: [{"media":"ve:<actual id>"}]`. Consecutive shots may share a `passage` to use one voice take while keeping a clip per shot. `look` holds the clone, captions and music. Testing used `{"media":"ve:<id>","start":0,"end":7,"volume":0}` and `look: {"voice":"clonevoice:<id>","music":{"track":"none"}}`.

**Before generation (to confirm in a run)**, join the actual segment `narration` fields with spaces. After normalising whitespace on both sides, the result must equal the user's pasted script or the version they explicitly revised. Check before either a direct clone call or a provisional read. Resolve any mismatch before submitting.

This two-shot request illustrates the direct clone-ID route. Replace the sample metadata and every placeholder. Supply one segment per approved shot.

```json
{
  "title": "Rain on the window",
  "description": "See how two small drops on a window meet and run down the pane. A close view of the glass follows their path as they form a single larger drop and begin to move.",
  "hashtags": ["raindrops", "windows"],
  "aspectRatio": "9:16",
  "composition": {
    "language": "en",
    "segments": [
      {"passage": 1, "narration": "<first exact script slice>", "images": [{"media": "ve:<first matched id>"}]},
      {"passage": 1, "narration": "<next exact script slice>", "images": [{"media": "ve:<next matched id>"}]}
    ]
  },
  "look": {
    "voice": "clonevoice:<resolved voice id>",
    "captions": {"preset": "<returned preset id>", "position": 80},
    "music": {"track": "none"}
  },
  "idempotencyKey": "<unique project run>-v1"
}
```

To merge the shots into one video, send one ordered composition. Use media `start`/`end` in measured seconds if trimming is needed. A short shot can hold on its last frame or use `loop: true` if the action loops naturally. For a visibly short non-looping shot, choose a better take or extend its source in VideoExpress and match the new connected ID. Keep clip audio muted.

Save the returned `videoId` immediately. With a timeout, check whether the job already exists before resubmission. If an identical generate request needs a retry, reuse its idempotency key. Never reuse it for a different payload. For a picker-only clone, follow the [same-project draft and explicit approval conditions](videosly-browser-fallback.md#if-the-picker-needs-a-project-and-this-is-a-new-video). With an approved provisional voice, the same composition call creates the private working project. After it is ready, use the picker and return to this ID.

## Review and edit the same project

Call `videosly_get_video {"videoId":"<returned id>"}`. While you wait, follow the [stall guard](stall-recovery.md). Wait the returned `pollAfterSec` between checks. Continue on `status: "ready"`. On failure, inspect the reported reason and any `missingPictures` before editing or retrying. For `videosly_open_video`, pass the same `videoId`. Use the returned player and scene IDs. An editor URL is **(to confirm in app)**. Share only a URL the tool or app actually returned.

Compare the applied look and audible narration with the selected clone, the clip order with the segment map, and captions with what is heard. Check the actual runtime and the cut into each shot. Distinguish a voice selection verified in project state from playback you could actually hear. If a critical check is unavailable, say exactly which one is pending.

For changes, use `videosly_edit_video` with the same `videoId` and an `operations` array. Read the current schema. For a script change supplied by the user, use `videosly_get_scene` with the actual scene ID and repeat the exact-text check before regenerating speech. Examples from the definitions:

| Change | MCP operation and inputs |
|---|---|
| Replace a wrong clip | `replace_picture` with the returned `sceneId`, `picture: 1` and the matched `media` ID |
| Change caption style or emphasis | `set_captions` with the preset and position, or `set_highlights` with exact words and the scene ID. Highlights style words. They do not fix transcription. |
| Change music or a transition | `set_music` with the track and volume, or `set_transition` with a supported type and scene ID |
| Apply the intended voice to an existing project | `change_voice` if the current operation accepts the resolved CloneVoice ID **(to confirm in app)**. If it cannot apply the clone, use only the voice-picker fallback. |

Read back every change before retrying an uncertain write. Verify all affected scenes, especially after a voice change regenerates audio or captions. Use the [browser fallback](videosly-browser-fallback.md) for a specific edit only when MCP cannot perform it.

## Deliver or render

Give the user the returned player or link, project ID, selected clone, duration and any pending checks. For a requested MP4, check `mp4Status` with `videosly_get_video` and wait while queued or rendering. If no render started, call `videosly_render_video` once. On 2026-12-04 an automatic MP4 render failed near the end while the project stayed ready. One `videosly_render_video` on the same ID fixed it. For that failure, re-render once and poll at the supplied interval. Return the issued `downloadUrl` when `mp4Status` is `"completed"`. If the manual render fails, report the reason and deliver the ready project. Leave scheduling, posting, deletion and purchases outside this workflow.
