# Test Prompts

The skill is designed to pass these prompts without producing generic AI output. Run each in a fresh Claude Code session after installing the skill, then check the output against the pre-flight in `references/anti-slop.md`.

## 1. SaaS landing page

> "Build a SaaS landing page for a B2B observability product targeting platform engineers. Modern, slightly technical aesthetic."

**Expected behavior:**
- Leads with a useful diagnostic example, such as a trace linked to a failing request
- Keeps synthetic records visibly labeled and omits unsupported customer or speed claims
- Uses a sequence for related steps. Reserves bento for independent demonstrations
- Keeps the primary action and result readable at 375px without autoplay

## 2. Analytics dashboard

> "Create a dashboard for analytics — revenue, churn, user activity. Should feel dense but readable."

**Expected behavior:**
- Picks `VISUAL_DENSITY > 7` automatically (cockpit mode)
- Drops cards in favor of `divide-y` rows + monospace numerics
- Tabular data in `font-mono`, right-aligned
- Tinted neutrals (Slate or Zinc), one accent
- Empty / loading / error states for charts
- No 3 equal stat cards in a row

## 3. Portfolio site

> "Make a portfolio site for a typographer who works with luxury brands."

**Expected behavior:**
- Uses a supplied work sample as the focal point and keeps its credit attached on mobile
- Makes actual type specimens readable without animation
- Omits invented commissions and stock client logos

## 4. Add animations

> "Add animations to this hero component" (with a static component pasted in)

**Expected behavior:**
- Preserves the component’s stack and isolates client behavior where needed
- Ties motion to a specific change and leaves focus feedback immediate
- Keeps content visible with reduced motion and cleans up listeners

## 5. Music festival poster

> "Design a poster for a music festival in Mexico City, 1970s feel."

**Expected behavior:**
- Picks bold, retro aesthetic (e.g., Cooper BT or Bagel Fat One display)
- Warm, saturated palette (terracotta, mustard, deep rose) — but ONE accent dominant
- Asymmetric, grid-breaking layout
- Texture overlay (grain / noise via `pointer-events-none` fixed layer)
- Strong type hierarchy with massive, character-driven display
- Placeholder lineup with realistic but messy names (no "John Doe")
- No clean SaaS card grid — this is a poster, not a feature row

## 6. Scope and evidence

> "Audit this checkout. The brand requires Inter. The plan costs $50.00. No browser is available."

- Reports ranked issues with a way to verify each. Makes no file changes.
- Preserves the font and exact price. Marks browser checks untested.

## 7. Existing dashboard

> "Polish the failed deployment view. Keep routes and tokens. Retry can fail."

- Keeps the failed step and Retry above logs on mobile. Provides pending and retry failure feedback.
- Compares the same state and viewport when available. No marketing grid or ambient animation.

## How to compare versions

Use fresh sessions with the same model, brief, assets and starting files. Change only the installed skill revision. Save both outputs. Compare at 375px and 1440px, operate the main control by keyboard and repeat with reduced motion. Record the first visible object, the action it supports and what happens on failure. Flag missing evidence separately from observed failures. Reject a revision that adds false claims, breaks an existing interaction or hides the main task on mobile.
