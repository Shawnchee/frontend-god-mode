# Frontend God Mode

A Claude Code skill for building and reviewing interfaces. It chooses the layout around the task, preserves existing brand decisions and checks the result on desktop and mobile when browser access is available.

| Brief | What should lead | What to cut |
|---|---|---|
| Sell a log search tool | A query that filters visible sample logs | Unverified speed claims and customer logos |
| Polish a deployment dashboard | Failed step, error and recovery action | Decorative KPI cards above the failure |
| Present a typeface | Editable specimen using the supplied font | Generic project thumbnails and autoplay |

## A failed deployment, desktop and mobile

The release engineer needs to know what failed, which version is still serving traffic and what to do next. On mobile the retry button stays above the log. The release history moves below it.

| Desktop · 1440px | Mobile · 375px |
|:---:|:---:|
| <img src="./examples/screenshots/deploy-1440.png" alt="Failed migration with highlighted timeout and recent releases" width="700"> | <img src="./examples/screenshots/deploy-375.png" alt="Mobile layout with the recovery action before the log" width="185"> |

[Compare the same landing page brief with and without the skill](#beacon-logs-comparison).

## Quick start (TL;DR)

```bash
# Install for Claude Code (project-local)
npx skills add Shawnchee/frontend-god-mode -a claude-code

# Restart Claude Code, then in any frontend prompt — done.
```

> **The `-a claude-code` flag matters.** Without it, `skills.sh` installs to a generic `.agents/skills/` folder that Claude Code doesn't read. Always include `-a <agent>` so it lands in the right place.

That's it. Restart your editor, then describe what you want:

> "Build me a SaaS landing page for a B2B observability tool. Premium feel."

Need 21st.dev components too? See [21st.dev Magic Setup](#21stdev-magic-setup-optional) below — it's optional.

### If the skill doesn't auto-trigger

Skills auto-fire when Claude judges your prompt matches the skill description. Sometimes it doesn't fire (especially on terse prompts). When in doubt, **invoke it explicitly:**

```
/frontend-god-mode build me a landing page for [whatever]
```

Or in chat: "use the frontend-god-mode skill to build me a landing page..."

Look for a task-specific design choice and a summary of what was actually checked.

---

## Prerequisites

- **Claude Code** — installed and signed in
- **Node 18+** — only needed when generated code imports npm packages (Framer Motion, shadcn, etc.)
- **(Optional) 21st.dev API key** — free, only needed if you want Claude to pull from 21st.dev's component library. Get it at https://21st.dev/magic/console

The skill itself is just markdown files. **No API keys, no installs, no background services required to use the skill on its own.** Keys and packages only matter when you opt in to specific integrations.

---

## What this fetches at runtime

**The skill: nothing.** It's ~80KB of plain markdown that Claude reads when you give it a frontend task. No HTTP calls, no telemetry.

**Libraries the skill writes code against (only fetch when YOU run them):**

| Integration         | API key?            | Cost  | Fetches when                         |
|---------------------|---------------------|-------|--------------------------------------|
| The skill itself    | No                  | Free  | Never — it's just markdown           |
| Framer Motion       | No                  | Free  | `npm install framer-motion`          |
| React Bits          | No                  | Free  | `npx shadcn add @react-bits/...`     |
| shadcn/ui           | No                  | Free  | `npx shadcn init`                    |
| **21st.dev Magic**  | **Yes (free tier)** | Free  | Claude calls the MCP server          |
| UI/UX Pro Max       | No                  | Free  | Optional secondary skill (skippable) |

---

## Install

### Using skills.sh (recommended)

Works with 45+ agents. **Always pass `-a <agent>`** — without it, `skills.sh` falls back to a generic `.agents/skills/` folder that most agents don't read.

```bash
# Claude Code, project-local (current project only)
npx skills add Shawnchee/frontend-god-mode -a claude-code

# Claude Code, global (all projects)
npx skills add Shawnchee/frontend-god-mode -a claude-code -g

# Other agents
npx skills add Shawnchee/frontend-god-mode -a cursor
npx skills add Shawnchee/frontend-god-mode -a windsurf
npx skills add Shawnchee/frontend-god-mode -a codex
npx skills add Shawnchee/frontend-god-mode -a gemini

# CI-friendly (no prompts)
npx skills add Shawnchee/frontend-god-mode -g -a claude-code -y
```

**Already installed without `-a` and ended up in `.agents/skills/`?** Just move it:

```bash
mv .agents/skills/frontend-god-mode .claude/skills/frontend-god-mode
# or globally:
mv ~/.agents/skills/frontend-god-mode ~/.claude/skills/frontend-god-mode
```

### Manual

```bash
git clone https://github.com/Shawnchee/frontend-god-mode.git
```

Copy the skill folder for your agent:

| Agent              | Project                                | Global                       |
|--------------------|----------------------------------------|------------------------------|
| Claude Code        | `.claude/skills/`                      | `~/.claude/skills/`          |
| Cursor             | `.cursor/skills/`                      | `~/.cursor/skills/`          |
| Windsurf           | `.windsurf/skills/`                    | `~/.windsurf/skills/`        |
| Codex / OpenCode   | `.codex/skills/`                       | `~/.codex/skills/`           |
| Gemini CLI         | `.gemini/skills/`                      | `~/.gemini/skills/`          |
| Copilot            | `.github/copilot-instructions.md`      | —                            |
| Antigravity        | Project config directory               | —                            |

```bash
# Example: Claude Code, project-level
cp -r frontend-god-mode/frontend-god-mode .claude/skills/

# Example: Claude Code, global
cp -r frontend-god-mode/frontend-god-mode ~/.claude/skills/
```

Restart your editor after installing.

### One-line install script

```bash
curl -fsSL https://raw.githubusercontent.com/Shawnchee/frontend-god-mode/main/install.sh | bash
```

Installs globally for Claude Code. Restart after.

---

## Uninstall

```bash
npx skills remove frontend-god-mode
# or, manually:
rm -rf .claude/skills/frontend-god-mode
rm -rf ~/.claude/skills/frontend-god-mode
```

---

## Verify the install

After restarting your editor, prompt:

> "Build me a hero section for a B2B observability product"

Check that the result explains the hierarchy and reports verification gaps. A working query with labeled sample data is stronger evidence than an invented latency number.

If it didn't fire automatically, prompt: `/frontend-god-mode build me a hero section…`

### Troubleshooting

| Symptom                                 | Fix                                                                 |
|-----------------------------------------|---------------------------------------------------------------------|
| Skill installed to `.agents/skills/` instead of `.claude/skills/` | You forgot `-a claude-code`. Either re-run `npx skills add Shawnchee/frontend-god-mode -a claude-code`, or move the folder: `mv .agents/skills/frontend-god-mode .claude/skills/`. |
| Skill doesn't auto-trigger              | Prompt explicitly: `/frontend-god-mode <your task>` or "use the frontend-god-mode skill to..." |
| Skill files not found                   | `ls ~/.claude/skills/frontend-god-mode/SKILL.md` — confirm the path. Re-run install with `-a claude-code`. |
| Listed but behavior not applied         | Fully restart Claude Code — close the terminal, don't just `/clear` or start a new chat. |
| Project-local install ignored           | Launch `claude` from the project root that contains `.claude/skills/`. |
| `/mcp` doesn't show `21st-dev-magic`    | Verify `.mcp.json` is at the project root, key is set, and you approved the security prompt on first launch. |

---

## 21st.dev Magic Setup (Optional)

21st.dev gives Claude access to 100+ production-ready components. The skill works fine without it — but if you want it, here's the setup.

### 1. Get a free API key

1. Go to https://21st.dev/magic/console
2. Sign in (Google/GitHub OAuth — free, takes 30 seconds)
3. Copy the API key from the dashboard

### 2. Add it as an MCP server

**Option 1 — Project-scoped (recommended)**

Create a `.mcp.json` at your project root:

```json
{
  "mcpServers": {
    "21st-dev-magic": {
      "command": "npx",
      "args": ["-y", "@21st-dev/magic@latest"],
      "env": {
        "API_KEY": "YOUR_KEY_HERE"
      }
    }
  }
}
```

Replace `YOUR_KEY_HERE` with your actual key. Then add `.mcp.json` to `.gitignore` so the key doesn't get committed:

```bash
echo ".mcp.json" >> .gitignore
```

If you want to commit the config without leaking the key, use an env var instead:

```json
"env": { "API_KEY": "${TWENTYFIRST_API_KEY}" }
```

Then `export TWENTYFIRST_API_KEY=...` before launching Claude Code.

**Option 2 — User-wide**

Edit `~/.claude.json` and add the same `21st-dev-magic` block under `mcpServers`. The MCP will be available in every project.

### 3. Restart Claude Code and approve

Close and reopen Claude Code in the project. The first time, it'll show a security prompt asking whether to enable the `21st-dev-magic` MCP server. Say yes.

Verify with `/mcp` — you should see `21st-dev-magic` listed as connected.

---

## Usage

Try these requests:

- "Build me a SaaS landing page for a B2B observability tool"
- "Create a dashboard for analytics with a feature row"
- "Design a portfolio site for a typographer"
- "Add animations to this hero component"
- "Design a poster for a music festival in Mexico City, 1970s feel"

To run the install wizard for the underlying tools:

> /frontend-god-mode setup

---

## How it works

- **Audit** gives ranked findings, fixes and verification steps without editing files.
- **Polish** preserves the current identity and behavior. Compare the same screen before and after with the same data.
- **Build or redesign** considers two reading orders, picks one and records the design decisions in `DESIGN.md`. Tiny tweaks skip this file.

The [review checklist](frontend-god-mode/references/anti-slop.md) covers composition, 24 common design pitfalls, keyboard flow, narrow screens, reduced motion and error recovery. Unavailable checks should be reported as untested.

## Six rules for new work

Respect existing brand requirements. For new choices, avoid regular Inter, purple-to-blue gradients on white, fixed viewport heroes and three equal feature cards. Preserve verified claims and visibly label demo data. Maintain `DESIGN.md` for meaningful builds.

---

## Beacon Logs comparison

> Build a responsive landing page for Beacon Logs for platform engineers. Premium feel. Let users filter log lines in a demo.

| Without the skill | With the skill |
|:---:|:---:|
| ![Log console with service and level controls above the full stream](./examples/screenshots/without-skill.png) | ![Filtered failures with three suggested queries beside the results](./examples/screenshots/with-skill.png) |

Both versions include a working filter. The baseline opens on all 18 lines and puts suggested queries below the console. The guided version starts with five errors and places three questions beside the results. Readers can follow one request without scrolling away from its logs.

[View the guided mobile layout](./examples/screenshots/beacon-375.png)

### How these examples were tested

Claude Code generated standalone HTML in separate runs. Both Beacon prompts used the same brief and required inline CSS and JavaScript, local fonts, no external resources and a 2,600-token target. The guided runs included the skill text and its anti-slop, layout, color, typography, accessibility and copy references directly. This tests the supplied guidance. Automatic activation was outside the test.

The dashboard used the same constraints and this brief.

> Build a responsive deployment dashboard for release engineers. Show a failed production deployment, its logs and recent releases. Simulate a retry that fails once and then succeeds.

- **Log search** — a query with no matches showed a recovery action. Clear restored all 15 sample lines.
- **Deployment** — Retry disabled while pending. The first retry hit the same table lock. The next succeeded and updated the active version.
- **Layout** — checked all three pages at 320px, 375px and 1440px for page-level horizontal overflow. Images are browser-rendered DOM exports with simulated data.

These are individual runs. The generated fixtures and styling vary between outputs.

---

## What's inside

```
frontend-god-mode/                       # repo root
├── frontend-god-mode/                   # the skill (this is what gets copied into .claude/skills/)
│   ├── SKILL.md                         # Main orchestrator (auto-loaded)
│   └── references/
│       ├── typography.md                # Approved fonts, banned defaults, free fallbacks
│       ├── color.md                     # OKLCH palettes, anti-purple rules, maximalist exception
│       ├── motion.md                    # Framer Motion + spring physics + perpetual motion
│       ├── layout.md                    # Asymmetric heroes, dashboard hardening, dvh
│       ├── components.md                # React Bits + 21st.dev + shadcn integration
│       ├── bento-engine.md              # Modern SaaS bento grid (marketing only)
│       ├── accessibility.md             # WCAG AA contrast, focus, keyboard, semantic HTML
│       ├── copy.md                      # Banned vocab, headline patterns, empty/error states
│       ├── anti-slop.md                 # 24 AI tells, pre-flight checklist
│       ├── design-doc.md                # DESIGN.md template + anti-drift rules
│       └── setup-walkthrough.md         # First-run install wizard
├── dist/
│   └── frontend-god-mode.skill          # Packaged installable (zip)
├── examples/
│   ├── test-prompts.md                  # 7 test prompts with expected outputs
│   └── screenshots/                     # Desktop and mobile examples
├── install.sh                           # One-line installer
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Test prompts

The skill is designed to pass these without generic output:

1. "Build a SaaS landing page"
2. "Create a dashboard for analytics"
3. "Make a portfolio site"
4. "Add animations to this component"
5. "Design a poster for a music festival"

See [test prompts](examples/test-prompts.md) for expected outcomes and a repeatable comparison.

---

## Companion skills (extend the workflow)

frontend-god-mode is the **taste layer**. These skills, installable separately, extend the loop into testing, audit, critique, and project-type specialization.

### Tier 1 — install alongside frontend-god-mode

```bash
# Visual testing — Playwright + screenshots, closes the build → verify loop
npx skills add anthropics/skills@webapp-testing -a claude-code

# Impeccable — UX critique (/impeccable critique) + technical audit (/impeccable audit)
npx impeccable install

# Vercel's interface guidelines — complements our color/typography/motion rules
npx skills add vercel-labs/agent-skills@web-design-guidelines -a claude-code
```

### Tier 2 — install when relevant to the project

```bash
# Mobile-heavy work
npx skills add sleekdotdesign/agent-skills@sleek-design-mobile-apps -a claude-code

# Working with shadcn — official skill
npx skills add shadcn/ui@shadcn -a claude-code

# Larger React app composition (provider patterns, slot composition, etc.)
npx skills add vercel-labs/agent-skills@vercel-composition-patterns -a claude-code

# Deeper accessibility — Addy Osmani (Chrome team) on web a11y
npx skills add addyosmani/web-quality-skills@accessibility -a claude-code
```

### Recommended workflow

1. **frontend-god-mode** picks aesthetic and builds
2. **webapp-testing** boots the dev server and takes screenshots
3. **`/impeccable critique`** scores the UX
4. **`/impeccable audit`** runs the a11y/perf checks
5. frontend-god-mode applies the fixes from steps 3-4

Each step is a separate Claude prompt. The skills compose because they don't overlap in scope — taste layer vs verification layer vs specialty knowledge.

### Verify which companion skills are loaded

```bash
npx skills list
```

---

## Stack credits

The composition and review workflow draws on Hallmark’s focus on a single visual idea and verifiable claims, plus frontend-design-guidelines and design-taste for interaction checks and task-specific density.

This skill consolidates and builds on:

- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT)
- [Framer Motion](https://www.framer.com/motion/)
- [21st.dev Magic](https://21st.dev/magic)
- [React Bits](https://reactbits.dev)
- [Anthropic frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (Apache-2.0)
- [Impeccable](https://impeccable.style) (Apache-2.0)
- [design-taste-frontend](https://github.com/leonxlnx/taste-skill) (MIT, © Leonxlnx)

Those projects keep their own licenses. This repo doesn't vendor their files — the rules here are adapted and rewritten, not copied — and no React Bits or 21st.dev component code is redistributed; Claude pulls those from their sources when you install them.

## Contributing

PRs welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md) for what we accept (sharper opinions, new aesthetic profiles, anti-slop additions) and what we don't (hedges, "it depends" guidance, generic options).

## License

MIT — see [LICENSE](./LICENSE).
