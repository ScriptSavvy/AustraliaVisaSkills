# Install Remaining Relative visa preparation

> **Important disclaimer:** This skill provides general information and document-preparation support, not legal advice. No visa approval, processing time or other immigration outcome is guaranteed. The materials are provided as-is. To the extent permitted by applicable law, the creators, maintainers and distributors disclaim liability for loss or damage from use of or reliance on the skill. Nothing excludes rights or liabilities that cannot lawfully be excluded.

> **Content licence:** Immigent® original materials are offered under CC BY-NC 4.0 for non-commercial use. When sharing, retain attribution and indicate changes. Commercial use requires separate rights-holder permission unless another lawful basis applies. See [LICENSE.txt](LICENSE.txt) and [NOTICE.md](NOTICE.md).

## Quick start: Download → Drag → Ask

1. **Download** the versioned skill ZIP from **Assets**, not **Source code**, on the [GitHub release page](https://github.com/ScriptSavvy/AustraliaVisaSkills/releases/tag/remaining_relative_visas). You can also use a directly supplied ZIP. No visa documents are needed.
2. **Drag** it into your AI chat.
3. **Ask:** “Please install this skill. Ask before replacing an existing copy. If you can’t install it, tell me whether you can use it in this chat.”

An attachment does not prove a persistent installation. See [Other ways to install](#other-ways-to-install) and read [the usage guide](USAGE.md) before sharing case information.

## Other ways to install

### Cross-agent CLI

After the source folder is on the [repository](https://github.com/ScriptSavvy/AustraliaVisaSkills) default branch, use the third-party Vercel Skills CLI for a supported installed local agent. It needs npm and Node.js 22.20.0 or newer for the checked CLI 1.9.1. Review the repository and target paths; back up customised copies, and inspect prompts before permitting replacement. Example for Claude Code:

```sh
npx skills add ScriptSavvy/AustraliaVisaSkills --skill remaining-relative-visa-preparation --agent claude-code --copy
```

Run from a project for a project install; use `-g` only if you want user-wide installation. `--copy` copies instead of linking. Choose the actual agent ID from [the installer documentation](https://github.com/vercel-labs/skills); some agents share directories. Set `DISABLE_TELEMETRY=1` before running if desired. CLI installation is not cloud upload, persistent activation on every host, or automatic updating. Default-branch and attached release ZIP contents can differ.

### Manual install or current chat

Extract and copy the entire **remaining-relative-visa-preparation** folder, so `SKILL.md` is directly inside it, with `references` and `templates`. Do not install the `RemainingRelativeVisas` repository wrapper or double-nest the inner folder. Use the skills location the host actually reads. For Hermes, use the active profile's `skills` directory; `hermes profile show <profile>` resolves the home and `hermes -p <profile> skills list --source local --enabled-only` checks discovery. Open a new chat in that profile. See [Hermes Working with Skills](https://hermes-agent.nousresearch.com/docs/guides/work-with-skills). A web or remote chat may not see local files. If a host cannot install, give it the entire readable folder and ask it to follow `SKILL.md` and its references for this chat only, if supported.

### Check, update or remove

Smoke test in a fresh chat: “Use remaining-relative-visa-preparation. No personal data: explain what you cover and which references you consult. Do not assess an invented applicant.” Check that both notices come first. The optional online update check runs once on use, only with available and permitted web access. It neither updates the files nor checks visa rules. Older copies need a manual check. Choose the attached skill ZIP under the exact stable release tag `remaining_relative_visas`. If your installed copy is v0.1.0, use this page to check manually because that copy checks a different tag. Compare installed and ZIP versions, back up the old folder, and deliberately replace only this skill if desired. Disable or remove only this skill, not case files. Open a new chat and smoke-test again.

Installer and Hermes documentation checked 1 December 2026. Host compatibility varies.
