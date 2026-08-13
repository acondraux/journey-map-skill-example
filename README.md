# Journey Map Skill

A Claude Skill that turns notes, transcripts, or a description of a process into a polished, interactive HTML journey map — the kind UX researchers and service designers use to show who does what, where it breaks, and what could be better, all in one view.

Read the backstory: [I packaged my journey mapping process](https://uxadjacent.substack.com/p/i-packaged-my-journey-mapping-process) on UX Adjacent.

## What's in this repo

| File | What it is |
|---|---|
| `journey-map.skill` | The packaged skill. Install this into Claude to teach it how to build journey maps. |
| `index.html` | An example map built with the skill — a Hospital Emergency Department patient flow journey map — open it in a browser to see what the output looks like. |

`journey-map.skill` is a zip archive containing:

- **`SKILL.md`** — the instructions Claude follows: what questions to ask before building (roles, phases, current vs. future state, etc.), how to structure the HTML, and a quality checklist before saving.
- **`assets/base-template.html`** — the self-contained HTML/CSS/JS foundation (swimlane grid, card styles, modal, current/future toggle) that Claude fills in with your content.
- **`references/card-types.md`** — the card taxonomy (Action, Pain Point, System/Automated, Manual Workaround, Future Opportunity, Note, and a customizable Special type) with guidance on writing cards that actually land.

The output is always a single, self-contained `.html` file — no server, no dependencies, just double-click and it opens in a browser. Roles run down the side as rows, phases run across as columns, and clicking any card opens a detail modal.

## How to install

### Claude.ai or the Claude desktop app

1. Download `journey-map.skill` from this repo.
2. In Claude, go to **Settings → Capabilities → Skills**.
3. Upload `journey-map.skill`.

### Claude Code (CLI)

Skills for Claude Code live as an unzipped folder on disk:

1. Download `journey-map.skill`.
2. Unzip it — it expands to a `journey-map/` folder containing `SKILL.md`, `assets/`, and `references/`.
3. Move that folder into your skills directory:
   - Personal (available in every project): `~/.claude/skills/journey-map/`
   - Project-specific: `<your-project>/.claude/skills/journey-map/`

```bash
unzip journey-map.skill -d ~/.claude/skills/
```

Claude will pick up the skill automatically the next time you start a session.

## How to use it

Once installed, just ask for it in plain language — no slash command needed. For example:

> "Create a journey map for our customer onboarding process. Roles are: customer, sales rep, onboarding specialist, and our CRM. Phases: signup, kickoff call, setup, go-live."

Or paste in raw material and let Claude do the structuring:

> "Here are my interview notes with three case managers about our intake process — turn this into a journey map with a current state / future state toggle."

Claude will ask for anything it's missing (title, roles, phases, whether you want a current-vs-future toggle), then generate a single HTML file you can open, share, or drop into a deck.
