# dossier

A self-onboarding workflow that turns primary-source research into short, verifiable cold DMs and emails for founders, CTOs, and hiring leads.

Instead of letting an AI guess product flaws and write flattering outreach in one pass, this repo splits the job into three strict steps: **tailored onboarding**, **verified research with a hard stop gate**, and **constrained drafting**.

## Why it works

- **Separates research from writing.** The agent only outputs a compact Handoff Brief first. You verify the links before anything gets drafted.
- **Refuses weak outreach.** If a target lacks a sharp, current, unanswered public artifact, the agent outputs `INSUFFICIENT SIGNAL` instead of forcing generic praise.
- **Adapts to any role.** Engineering, product, design, growth, or ops: on first run, the agent interviews you once and configures itself around where your target companies leave real public clues.
- **Keeps your data private.** Personal profile files, experience notes, and saved company briefs are gitignored by default.

## Repo structure

```text
dossier/
├── CLAUDE.md                 # Core 3-mode system instructions (auto-loaded by Claude Code)
├── README.md                 # Setup and workflow guide
├── profile.template.md       # Blank onboarding template with [UNFILLED] markers
├── rules_and_swipes.md       # 8 outreach rules, super prompts, and anonymized swipes
├── .gitignore                # Ignores personal profile, experience bank, and briefs/
├── profile.md                # Generated during Mode 0 onboarding (gitignored)
├── experience_bank.md        # Generated during Mode 0 onboarding (gitignored)
└── briefs/                   # Optional saved Handoff Briefs per company (gitignored)
```

## Quickstart

### Option 1: Claude Code (recommended)

```bash
git clone [https://github.com/](https://github.com/)<your-username>/dossier.git
cd dossier
claude
```

Type `hi` to start. Because `CLAUDE.md` loads automatically and `profile.md` does not exist yet, the agent immediately launches **Mode 0 (Onboarding)**, asks 6 short questions in one turn, and writes your local `profile.md` and `experience_bank.md`.

### Option 2: Claude Projects, ChatGPT, or web chat

1. Create a new Project or custom assistant.
2. Paste `CLAUDE.md` into the **Instructions** field.
3. Upload `profile.template.md` and `rules_and_swipes.md` to Project Knowledge.
4. Send `hi`. Answer the 6 onboarding questions, save the two printed Markdown blocks as `profile.md` and `experience_bank.md`, and upload them back into Project Knowledge.

### Option 3: Cursor, Codex, or other coding agents

Add a one-line `AGENTS.md` or `.cursorrules` file containing:

```text
See CLAUDE.md for full instructions.
```

## How the 3-mode workflow runs

1. **Mode 0: Onboarding (once).** Answer 6 questions covering your intro line, forbidden disclosures (for example, graduation date or GPA), target role/stage, top public research sources, 2 to 5 blunt proof points, and voice/CTA rules. Run `update profile` or `reset profile` anytime to change them.
2. **Mode 1: Research (default).** Send a company name (for example, `Research Acme` or `Research Acme for a CEO email`). The agent digs through your prioritized public sources and returns a single-artifact Handoff Brief or `INSUFFICIENT SIGNAL`.
3. **Human check (90 seconds).** Click the 1 to 2 cited URLs to confirm an issue is still open or a doc page is live. Optionally test one real edge case in their public demo and note what happened.
4. **Mode 2: Draft.** Reply `verified` (plus any manual test note). The agent drafts the message using `rules_and_swipes.md`, prints a mobile subject check and a Pass/Fail rule audit, and offers a Door-Opener CTA swap. Ask for a `Day 5 follow-up` to generate a short bump under 35 words.

If you use a separate sending or tracking tool, paste the verified Handoff Brief into that tool's prompt, or paste the final Mode 2 draft straight into your inbox or DM.

## Tips for better signal

- **Feed raw manual tests.** Public docs are good; testing one messy edge case in a free tier, CLI, or onboarding flow is better. Add what broke when you reply `verified`.
- **Target the owner of the artifact.** A sharp technical DM to an engineer or CTO owning a repo usually beats a broad email to a CEO at a post-Series B startup.
- **Check your `.gitignore` before pushing.** Never commit `profile.md`, `experience_bank.md`, or `briefs/` to a public fork.

## Customization

- Edit `rules_and_swipes.md` to swap in your own favorite cold messages, word caps, or banned words.
- Keep `experience_bank.md` strictly factual: one short line per build or win, describing what broke and what changed. Skip full resumes.
- If a tool cannot browse live links directly, paste raw GitHub issue text, doc excerpts, or pricing copy into the chat and the agent will still enforce the same verification gates.

## License

MIT. Fork, adapt, and share freely.
