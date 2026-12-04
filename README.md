# Your Script, Your Voice, Your Video

Give the agent **one MP3 of your voice and your pasted script**. CloneVoice makes the narrator. VideoExpress makes the silent shots. Videosly brings them together in an editable, captioned video that reads your script word for word.

[Have an idea rather than a script? Use the original.](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos)

**Version 0.1.0 (2026-12-04).** The original workflow was tested end to end. Pasted-script intake, shot approval and the exact-text assembly check are **(to confirm in a run)**. [Original test record](docs/tested-run.md)

## Quick start

1. Use a chat that has browser automation and the Videosly MCP. You need access to voice cloning in CloneVoice, clip generation in VideoExpress and MCP in Videosly. Videosly documents MCP as an All-Access feature. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)
2. Paste the [short prompt](PROMPT_COMPACT.md), attach your MP3 and paste the script you want read aloud. [ChatGPT setup](CHATGPT_SETUP.md)
3. Review the word count, estimated runtime and table of verbatim script slices and proposed visuals. Approve the split and visuals before generation. The script sets the runtime. Defaults are vertical 9:16, captions on and no music.
4. Review the editable Videosly project. Ask for an MP4 when you want a file.

## How the apps connect

| App | Agent's route | What reaches the project |
|---|---|---|
| CloneVoice | Browser at app.clonevoice.ai | The MP3 becomes a named clone. Videosly uses the connected voice as `clonevoice:<voice id>`. Use the numeric `id` shown on the clone's card in My Voices, not the `uuid`. Attaching the file and the terms box are the user's steps. |
| VideoExpress | Browser at app.videoexpress.ai | One private, silent clip per shot. Videosly MCP finds the connected clips with `videosly_find_media {"source":"videoexpress"}` and returns their `ve:` IDs. |
| Videosly | `videosly_*` tools | One ordered composition with the clips, voice and captions. If MCP lacks a specific action, the agent uses app.videosly.ai for that action, then resumes by MCP. Generation with connected clips and the cloned voice was confirmed in a full run. The fallback screens are **(to confirm in app)**. |

If the clone cannot be identified or applied, the agent tells you which step is blocked. Your reference recording only needs to go into CloneVoice. You handle credentials, consent, permissions and billing privately.

## Files

| File | Use |
|---|---|
| [Playbook](PLAYBOOK.md) | Full recipe from intake through playback and optional export |
| [System prompt](SYSTEM_PROMPT.md) · [Compact prompt](PROMPT_COMPACT.md) | Instructions for a configured assistant or a single chat |
| [ChatGPT setup](CHATGPT_SETUP.md) · [Claude instructions](CLAUDE.md) · [Agent instructions](AGENTS.md) | Set up or run the workflow in your client |
| [Agent skill](skills/clonevoice-videosly-videoexpress-your-script-videos/SKILL.md) | Installable workflow with app-specific references |
| [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videosly-browser-fallback.md) | Exact handoffs for connection, voice selection and unsupported edits |
| [Shot prompting](docs/video-prompting.md) · [Worked example](examples/README.md) | A pasted script split into four shots |
| [Troubleshooting](docs/troubleshooting.md) · [Community page copy](docs/community-entry.md) · [Changelog](CHANGELOG.md) | Recovery steps, shareable instructions and revision history |
