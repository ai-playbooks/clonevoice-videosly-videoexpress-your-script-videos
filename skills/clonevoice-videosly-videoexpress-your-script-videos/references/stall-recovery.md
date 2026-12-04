# Keep a Videosly video from hanging

Two failures showed up in testing on 2026-12-04. Follow this page on every run that uses a cloned voice: the checks under **Prevent** come before `videosly_generate_video`, the rest after it.

## What was observed

| Failure | What it looked like | What is known |
|---|---|---|
| **Voice take never arrives** | Two of five cloned-voice projects that were generating at the same time stayed on `status: "generating"`, step "Creating the scenes", one voice take short (`4 of 5`, `1 of 2`) with `failed: 0`, through the last look 25 minutes later. They never became `failed`, so `videosly_retry_video` was refused. | CloneVoice **My Audio** showed every expected take as **Completed**. Where the two systems fell out of step is unknown. The same two compositions finished in about 2 minutes each when submitted again on their own. |
| **Clip file not found** | A project run on its own had both voice takes ready in under 2 minutes, then went to `status: "failed"`: "The file the video opens on could not be used: Request failed with status code 404". | The clip had been finished in VideoExpress for over 20 minutes. One unchanged `videosly_retry_video` made the project ready. |

Running one project at a time is a precaution drawn from these few runs. They do not prove that a project run alone can never stall.

## Prevent (before the create call)

1. **One queue.** Cloned-voice projects go through one queue, one at a time. Start the next only when the one before is `ready`, `failed` and dealt with, or a verified stall that has been reported (below).
2. **Finished clips only.** For every clip: the take you previewed and accepted in VideoExpress, its exact `ve:` ID, and a positive number in `durationSec` from `videosly_find_media`. That field is in milliseconds (`7041.667` is about 7.04 seconds). `null` can last through rendering and a short while after: look at the same clip again later. A number there still does not guarantee Videosly can fetch the file, which is what the retry below is for.
3. **Write the attempt down before sending it.** Save the approved composition, its `idempotencyKey`, the time, and whether it is the original or the replacement. Save the returned `videoId` at once.
4. **Keys.** An unclear create (timeout, restart, lost answer) is repeated only with the identical payload, title and key, inside the 24-hour window: that returns the first attempt instead of making a second. A new key is used for one thing only, the single deliberate replacement of a verified stall. At most two projects are ever created for one approved video, across all sessions. If the outcome of a create is still unknown after the window, stop and report.

## Watch (after the create call)

At each `pollAfterSec`, record the time, `status`, `step` and all three voiceover counts (`total`, `ready`, `failed`).

- **The stall clock** runs only while `status` is `generating`, `total` is above 0, `ready` is below `total` and `failed` is 0. That includes `ready: 0`. It restarts whenever a count or the step changes.
- Once `ready` equals `total`, the voice part is done. Leave this section and wait for assembly.
- If `failed` is above 0, read the error. Do not treat it as a stall.
- A poll that errors or lacks these fields proves nothing. Poll again.
- Slow is not stalled: a ten-take film took 13.5 minutes in testing and finished on its own.

**At 5 minutes with no change**, open CloneVoice **My Audio** (`app.clonevoice.ai/audio`, newest first, 20 per page). Match every expected take of this attempt one to one. When shots share a passage, match one take using the first words of the passage. The row's "Created" time must fit this attempt's submit time. A replacement uses the same words, so the time tells attempts apart. Write down when all matched takes first show **Completed**.

**A verified stall** needs all of these:

1. the Videosly counts have not changed for at least 20 minutes;
2. two My Audio checks at least 10 minutes apart both show every matched take Completed;
3. a fresh `videosly_get_video` right now still shows the same counts.

If My Audio cannot be opened, a match is unclear, or a take is Processing, failed or missing, there is no verified stall. Keep polling. At 30 minutes without change, report what both apps show and ask the user. Time alone never allows a replacement.

## Recover

| State | Action |
|---|---|
| `status: "failed"`, first-clip 404 as above, `retriesLeft` above 0 | Note the retry, call `videosly_retry_video` once on this ID with no changes, and poll to the end. If that call's answer is unclear, read status and `retriesLeft` before doing anything else. If the 404 comes back, report the ID and the error. |
| `status: "failed"` for another reason | Find the input the error names first: wrong voice ID (use the numeric `id`), a missing clip, a limit. Keep the approved clone, script and clips. Three retries are allowed by the service; that is a ceiling and gives no licence to use them all. |
| Verified stall | Refresh the original first. If it moved, go back to watching it. If it is `ready`, review it. If it is `failed`, use the rows above. If it still meets the test, create **one** replacement: same composition, a new key, a title that marks it as the second attempt, at a moment when no other cloned-voice project is progressing or being diagnosed. The stalled original still counts toward the account's concurrent limit (5 in testing). If no slot is free, report that. |
| The replacement stalls or fails too | Stop. Report both IDs, the counts and what My Audio shows. No third project. |

Keep both IDs. Deliver only the one that passes the check below. Tell the user the ID of the stalled one; deleting it is their choice.

## Before delivery

On the chosen `videoId`:

1. `videosly_get_video` returns `status: "ready"`.
2. `videosly_open_video` lists one scene per approved segment, in order, each with the approved script and a length.
3. Play it. Check that the narration is audible and in the chosen clone, the accepted footage runs through each cut, captions match the words, and there is no unwanted silence, clip sound or frozen frame. A scene much longer than its clip holds the last frame.
4. For a requested MP4, check for `mp4Status: "completed"` and the returned `downloadUrl`. If automatic export failed, follow the [one re-render procedure](videosly-mcp-flow.md#deliver-or-render).

If playback cannot be checked, hand it over as work in progress and name the check that is open. Apply only wording changes the user specifies. Check the updated script on the same project and replay the changed scenes.
