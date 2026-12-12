# Gemini setup and instructions — Netflix-style investigative documentary

Nothing in this repo has been run in a Gemini client yet. Every Gemini-specific step below is **(to confirm in a run)**.

## For the user: pick a Gemini client

| Client | Videosly MCP | Browser for CloneVoice | Shell for the scripts |
|---|---|---|---|
| **Gemini CLI** | Add Videosly as a remote MCP server in `~/.gemini/settings.json` under `mcpServers`, with the address from Videosly's in-account MCP tutorial. You do the authorisation. | None built in. Add a browser MCP, or pick voice answer C, or do the CloneVoice steps yourself and give the agent the numeric voice `id`. | Yes. Run `pip install -r requirements.txt` once. |
| **Antigravity** | Add Videosly as a custom MCP server in its MCP settings. | Its built-in browser agent may handle app.clonevoice.ai. | Yes, in its terminal. |
| **Gemini app (web or mobile)** | Custom MCP connectors may not be available in your account. If Videosly cannot be connected, use Gemini CLI or Antigravity instead. | Gemini in Chrome may offer browsing, separately from the app. | The app's code tool usually has no internet access: run the scripts on your own computer. |

Videosly lists MCP with All-Access. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)

Check the tools before you start. Paste: "Check that you can call videosly_get_guide and videosly_get_usage, and tell me whether videosly_upload_media, videosly_generate_video and videosly_edit_video are available. Also tell me whether you can operate a browser and run Python with network access." These reads create nothing.

**Optional: a Gem.** Use [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) as the Gem's instructions and add [PLAYBOOK.md](PLAYBOOK.md) and the [references](skills/clonevoice-videosly-wikipedia-documentary-videos/references/) as knowledge. A Gem still needs a connected Videosly MCP to build the video.

**How to start.** Paste the [compact prompt](PROMPT_COMPACT.md) with your topic on the first line, or leave it blank for 15 ideas. Answer one stage at a time, pick A, B or C at the voice question, and write **start** when the plan is right.

## For Gemini: how to run it

## Mandatory Netflix-style investigative defaults

These are production defaults for every video unless the user explicitly requests a different treatment. Do not wait for the user to ask for the style.

- **Videosly visual style:** set the style/look field to the exact Videosly value `movie`. The intended treatment is a dark, moody, premium investigative documentary: cinematic contrast, restrained palette, deep shadows, selective red highlights and deliberate compositions. Verify supported fields and enum values against the live Videosly guide/schema before every write; never invent a parameter.
- **Scene image prompts:** default to a dark evidence-board aesthetic, composed vertically at **9:16** unless the user explicitly chooses another aspect ratio. Prompt for a dark chalkboard or corkboard background; taped archival or Polaroid photographs; red-string connections; highlighted documents, ledgers and case notes; bold typewriter-style labels; dramatic chiaroscuro lighting; layered visual depth; realistic paper, tape and pin textures; restrained red accents. Keep the scene legible and uncluttered, with one clear visual focal point.
- **Truthful visual treatment:** evidence-board styling is a visual framing device, not permission to fabricate evidence. Never imply a fictional connection, forged document, fabricated quotation, or generated image is an authentic historical photograph. Label illustrative reconstructions when needed. Real identifiable people and real event photographs must use properly sourced real images, not generated likenesses.
- **Pacing and narration:** use a tight investigative hook that opens on an anomaly, contradiction, unanswered question or consequential discovery. Use short, punchy sentences, one idea per sentence, deliberate escalation and purposeful reveals. Build toward a strong closing twist, reversal or final implication that is supported by the research. Do not manufacture a twist or overstate unresolved claims.
- **Captions:** default to the exact Videosly captions preset `cinema`. Discover/confirm the preset via `videosly_find_options` and use the returned supported value. Do not silently substitute another preset.
- **Music:** default to a dark, suspenseful investigative-documentary background track. Discover available tracks with `videosly_find_options`; choose the closest supported track and keep it low beneath the narration. If the desired mood cannot be matched, report the available limitation rather than claiming a track was applied.
- **Aspect ratio:** default to 9:16 for this visual treatment. Preserve the stage-gate rule: offer/select duration and ratio at the appropriate stage, honour an explicit user choice, and check account limits. When a user explicitly selects 16:9, adapt the evidence-board layout to that canvas rather than forcing vertical output.
- **Plan consistency:** store the selected style, caption preset, music selection and aspect ratio in `output/<slug>/plan.json` where the plan schema supports them. Keep the plan aligned with the actual values sent to Videosly.


For a production request, follow [PLAYBOOK.md](PLAYBOOK.md) and the [skill](skills/clonevoice-videosly-wikipedia-documentary-videos/SKILL.md) with its references. A request to review or edit these files is a documentation task: keep the work in the files and create no project.

- Report at the start which of the three needs (Videosly MCP, browser, shell) this session has.
- Keep the stage gates: one stage per reply, wait for the user. Build only after **start**.
- Verify recent-news topics by web search before you suggest them. Every date, name, number and quote needs a source.
- Apply the mandatory Netflix-style investigative defaults in this file and route pictures by [docs/picture-routing.md](docs/picture-routing.md). Never ask an image model to draw words or a real identifiable person.
- Read the live Videosly schema before every write. Report the actual result of steps marked **(to confirm in a run)**.
- The user handles passwords, keys, connector authorisation, consent, terms and billing. No publishing, scheduling or deletion.
