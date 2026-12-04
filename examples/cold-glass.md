# Why a cold glass gets wet

**User input** — “The attached MP3 is my voice. Read this script in my voice. Use landscape 16:9.”

```text
You fill a dry glass with ice water. A moment later, drops appear on the outside. Where did they come from?
Even when a kitchen looks perfectly clear, the air around you holds water as an invisible gas called water vapor.
When that air touches the cold glass, it cools. Some of its water vapor turns into liquid droplets on the glass.
Wipe the outside dry and watch. As long as the glass stays cold, fresh drops can form.
```

## Shot approval

**79 words, about 36 seconds** at 2.2 words per second. Check the estimate against the account's `limits.video.max_duration_sec` before making anything. Captions are on and music is off. Show this table and wait for approval of the split and visuals. **(to confirm in a run)**

| Shot | Exact script words | Estimated seconds | Request seconds | Proposed visual |
|---|---|---:|---:|---|
| S01 | You fill a dry glass with ice water. A moment later, drops appear on the outside. Where did they come from? | 9.5 | 10 | Droplets appear on the dry glass. |
| S02 | Even when a kitchen looks perfectly clear, the air around you holds water as an invisible gas called water vapor. | 9.1 | 10 | Sparse blue dots drift beside the glass to illustrate vapor. |
| S03 | When that air touches the cold glass, it cools. Some of its water vapor turns into liquid droplets on the glass. | 9.5 | 10 | A macro view shows the vapor illustration give way to a bead on the glass. |
| S04 | Wipe the outside dry and watch. As long as the glass stays cold, fresh drops can form. | 7.7 | 8 | A cloth wipes the glass and droplets return. |

## From approval to assembly

Reuse the completed clone or have the user attach the MP3 and tick the terms box in CloneVoice. Take the numeric `id` from My Voices.

Make one private, silent 16:9 clip per shot. Use a fresh project tag on both prompts. For S01, the image prompt could be `GLASS-K4 S01 T1 - Dry straight-sided glass of ice water on a dark blue counter. Side light from the left.` The motion prompt could be `GLASS-K4 S01 T1 - Hold the camera still as small droplets appear outside the glass and catch the light.`

Match the finished takes to their returned `ve:` IDs using `videosly_find_media {"source":"videoexpress"}`. Replace the placeholders below. All four shots share passage 1, so they use one voice take. Join the narration fields with spaces and check they match the script above after normalising whitespace. Send the composition once.

```json
{
  "title": "Why a cold glass gets wet",
  "description": "Watch condensation form on a glass of ice water.",
  "hashtags": ["condensation"],
  "aspectRatio": "16:9",
  "composition": {
    "language": "en",
    "segments": [
      {"passage": 1, "narration": "You fill a dry glass with ice water. A moment later, drops appear on the outside. Where did they come from?", "images": [{"media": "ve:<S01 matched id>"}]},
      {"passage": 1, "narration": "Even when a kitchen looks perfectly clear, the air around you holds water as an invisible gas called water vapor.", "images": [{"media": "ve:<S02 matched id>"}]},
      {"passage": 1, "narration": "When that air touches the cold glass, it cools. Some of its water vapor turns into liquid droplets on the glass.", "images": [{"media": "ve:<S03 matched id>"}]},
      {"passage": 1, "narration": "Wipe the outside dry and watch. As long as the glass stays cold, fresh drops can form.", "images": [{"media": "ve:<S04 matched id>"}]}
    ]
  },
  "look": {
    "voice": "clonevoice:<numeric id>",
    "captions": {"preset": "<returned caption preset id>", "position": 80},
    "music": {"track": "none", "volume": 0}
  },
  "idempotencyKey": "<unique run key>"
}
```

Open the ready project. Listen to the clone through all four shots, check the captions for “water vapor” and report the actual runtime. Deliver the player or project link. [Review and export](../PLAYBOOK.md#6-review-edit-and-deliver)
