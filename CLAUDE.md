# Claude workflow instructions

Use [PLAYBOOK.md](PLAYBOOK.md) for a production run, or use the packaged [skill](skills/clonevoice-videosly-videoexpress-your-script-videos/SKILL.md) with its references. Begin with the user's MP3 and pasted script. Check for browser control and working Videosly MCP in the same chat.

Clone the voice by browser at app.clonevoice.ai. Make the silent clips by browser at app.videoexpress.ai. Use Videosly MCP for connected media, composition, edits and delivery. If one operation is absent, automate just that operation at app.videosly.ai and return to MCP. The [browser fallback](skills/clonevoice-videosly-videoexpress-your-script-videos/references/videosly-browser-fallback.md) describes the unverified voice picker and same-project recovery **(to confirm in app)**.

Keep the script verbatim and apply only changes the user specifies. Check the estimated duration against `videosly_get_usage` before creating assets. Wait for approval of the shot split and visuals. Have the user attach the MP3, tick Terms and handle passwords, keys, permission grants, consent, billing and user screens privately. If the editor needs a private working narrator, explain the possible extra revoicing usage and get explicit agreement first. Verify the intended clone before delivery. Keep documentation requests in the files.
