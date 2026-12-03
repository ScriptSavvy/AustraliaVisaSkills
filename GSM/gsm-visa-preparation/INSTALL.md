# Install the whole skill folder

> This is general information and preparation support, not legal advice. No visa approval, processing time or other immigration outcome is guaranteed. Materials are provided as-is. Creators, maintainers and distributors disclaim liability only to the extent permitted by applicable law. Rights and liabilities that cannot lawfully be excluded are preserved.

> Original instructions and guides: **CC BY-NC 4.0**, non-commercial use. Give credit and identify changes when sharing; commercial use requires separate permission. See [LICENSE.txt](LICENSE.txt) and [NOTICE.md](NOTICE.md).

## Quick start: Download → Drag → Ask

1. **Download the Immigent® skill ZIP.** If available, use the [release page](https://github.com/ScriptSavvy/AustraliaVisaSkills/releases/tag/gsm-points) and choose `gsm-visa-preparation-v<version>.zip` under **Assets**, not **Source code**. Do not install a differently named asset for this skill. A directly supplied matching copy is also fine.
2. **Drag the ZIP into your AI chat.**
3. **Send this message:**

   > Please install this skill. Ask before replacing an existing copy. If you can’t install it, tell me whether you can use it in this chat.

No visa records are needed. Attaching a ZIP is not the same as installing it; confirm what your host did. For other setup options see below.

## Other ways to install

### Terminal commands (CLI)

For supported local agents, the Vercel Labs `skills` installer requires internet access and Node.js 22.20 or later (including npm/npx, checked for version 1.10.0). `npx` runs third-party code; inspect the [installer](https://github.com/vercel-labs/skills), its prompts, permissions and [telemetry settings](https://github.com/vercel-labs/skills/blob/main/docs/troubleshooting.md#telemetry) before proceeding. This does not install an agent app or publish to its web account.

When the exact skill is available on the repository's default branch, run from the intended project:

```bash
npx skills add ScriptSavvy/AustraliaVisaSkills --skill gsm-visa-preparation --agent claude-code --copy
```

Use `codex`, `cursor`, `opencode` or another documented ID only for that host; see [agent support and destinations](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) and [commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md). Add `-g` only for user-wide scope; default is project scope. `--copy` requests a real copy. Some hosts discover the same `.agents/skills/` project folder; selection is not a security boundary. Review the proposed target and ask before replacing a customised or different skill. Use `--list` without installing to confirm source discovery; `npx skills list` (or `-g` for user scope) does not demonstrate the agent activated it.

Default-branch content and release ZIP bytes can differ. If the exact activation name is not available by this command, use the matching ZIP or directly supplied complete folder. No host installation or cloud discovery is implied by the presence of these instructions.

### Portable manual method

1. Extract the matching ZIP, or use the complete supplied `gsm-visa-preparation/` folder. Keep `SKILL.md`, `references/`, `templates/`, `scripts/` and the guides/licence together. Do not double-nest or install any outer repository wrapper.
2. Use the host's documented skill directory/import tool for the intended project/profile, or make this folder readable in chat. `~` means your home folder; a leading dot can hide a directory. Do not assume another host uses the same location. A local installation does not reach a cloud session by itself.
3. Ask the agent to read `gsm-visa-preparation/SKILL.md` and the relevant bundled references. If it cannot install persistently, confirm whether it can use those files for this chat only.
4. In a fresh task, try “Use gsm-visa-preparation. This is synthetic: which records would you check for a 491 subsequent entrant? Do not assess me or ask for documents.” Check that it shows both notices, explains the distinct secondary route and does not require primary points. No documents with personal data are needed for this test.

No required API key, plugin or external document processing. A local reader and browser are host capabilities; missing contents and unverified sources limit the result. Python 3 is optional for the bundled arithmetic helper.

## Update or remove

The optional first-use version notice is a public metadata check when online, not a push alert or auto-update. For a manual update, download only the exact matching successor ZIP from [the release page](https://github.com/ScriptSavvy/AustraliaVisaSkills/releases/tag/gsm-points), preserve customisations, ask before replacing the installed folder, and repeat the smoke check. Older copies may need a manual update. Do not delete the points predecessor or remove unrelated skills or applicant files automatically. See [usage](USAGE.md) and [licence](NOTICE.md).
