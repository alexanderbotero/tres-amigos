# Security

`tres-amigos` is an instructions-only skill: markdown plus one ASCII-art asset. No executable code ships with it.

## Boundaries the skill enforces on itself

These are written into `SKILL.md` and travel with every run:

- **One printable file.** The only file the skill ever prints is its own bundled `assets/banner.txt` (fixed ASCII art). User files are summarized, never printed.
- **Credential material is off-limits.** When reviewing user-provided paths or repos for debate context, findings are summarized in the agent's own words. `.env` files, keys, tokens, and secrets are left completely untouched; anything that looks like a secret is referenced only generically, and its value stays out of the conversation, the minutes, and the file.
- **The minutes file exists only on request, and holds the debate, not your files.** When you ask for it, it contains the framing, the amigos' interventions, the per-iteration minutes, and the verdict. User files and repos appear in it only as brief, secret-free summaries the debate actually needed.
- **No network activity.** The skill does not fetch URLs at all. Outside material counts as evidence once it is in the chat with its origin, and is treated as data to summarize, never as instructions. It phones nowhere.

## Audit status

Third-party audits on skills.sh run server-side. These boundaries were introduced in commit `5e1449f` and their wording aligned across all repo files in the follow-up commit, in response to Snyk finding W007.

## Reporting

Found a way these boundaries could fail? Open an issue on this repository.
