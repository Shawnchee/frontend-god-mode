---
name: frontend-god-mode
description: Use for frontend design, builds, redesigns, audits, polish and animation. Covers landing pages, dashboards, portfolios, mobile UI and components. Trigger on requests like "make it premium", "less generic", "anti AI slop", or "improve design taste". Choose a composition from real content, preserve brand constraints, verify interactions and maintain DESIGN.md.
---

# Frontend God Mode

Start with what the visitor needs to see or do. A palette swap cannot fix a page where every section has the same weight.

## Workflow

### 1. Inspect before choosing a direction

Read the brief, project instructions, existing DESIGN.md and brand guide, then inspect tokens, adjacent screens, available content and assets. Reuse the current stack. Run setup only on explicit request. Never install tools for an audit.

- **Audit:** report observed issues in order of impact. Give the location, consequence, smallest fix and a way to verify it. Leave files untouched.
- **Polish:** preserve routes, behavior, content and identity. Fix hierarchy and spacing before adding effects. Keep a small fix local.
- **Build or redesign:** follow the requested scope. For a redesign, name what stays and what changes. Preserve established brand requirements over conflicting style defaults. Keep accessibility and factual accuracy throughout.

### 2. Choose the composition

For page work, privately complete “A [visitor] needs to [task]. Show [specific object] first so they can [next action].” Sketch two arrangements in words with different reading orders. Reject one for a concrete reason. Build only the winner. Skip this exercise for isolated fixes.

| What matters | Start with | On narrow screens |
|---|---|---|
| One workflow | Show one input and its result together. Trace the same example through the page. | Keep the result beside its trigger in reading order. |
| Comparing alternatives | Align shared attributes in a table with one highlighted difference. | Keep row labels visible and scope scrolling to the table. |
| Resolving an incident | Lead with the failed step and recovery action. Put evidence directly below. | Keep the error and action above the log. |
| Judging creative work | Lead with a supplied piece at useful scale. Let its proportions set the grid. | Reframe for the subject. Keep the credit attached. |

Choose one recognizable detail native to the subject. A log query that filters the example below it earns space. A decorative terminal beside a second screenshot competes with it. If assets are missing, use an honest text or interaction-led composition.

Set DESIGN_VARIANCE for layout freedom (2 for established tools, 7 for new editorial work), VISUAL_DENSITY for information load (8 for operations, 3 for galleries), and MOTION_INTENSITY for feedback (2 by default, 6 for an explicit motion brief). These are internal 1–10 guides. High values never require decoration or autoplay.

### 3. Route to the right reference

Load only what's relevant for the task — don't dump every reference into context.

| Task                                            | Load                                                |
|-------------------------------------------------|-----------------------------------------------------|
| Picking fonts, sizing, hierarchy                | `references/typography.md`                          |
| Picking palette, accents, dark mode             | `references/color.md`                               |
| Adding animations, transitions, micro-physics   | `references/motion.md`                              |
| Spacing, grids, hero structure                  | `references/layout.md`                              |
| Pulling pre-built components                    | `references/components.md`                          |
| Independent marketing demos (optional bento)  | `references/bento-engine.md`                        |
| Analytics / data-dense **dashboard**            | `references/layout.md` (Dashboard Hardening) — NOT bento-engine |
| Accessibility, contrast, focus, keyboard        | `references/accessibility.md`                       |
| Headlines, button labels, empty states, errors  | `references/copy.md`                                |
| Generating / updating the project's DESIGN.md   | `references/design-doc.md`                          |
| Final pass before "done"                        | `references/anti-slop.md` (always — pre-flight)     |

**Important distinction:** "SaaS bento" (marketing feature row) and "data dashboard" are different problems. Bento-engine.md applies only to the marketing context. Real analytics dashboards delete the cards and use `divide-y` rows — see Dashboard Hardening in `layout.md`.

### 4. Enforce the pre-flight checklist

Read `references/anti-slop.md`. Run the composition tests and applicable implementation checks. For audits, report findings. For builds, fix failures and repeat the checks.

### 5. Write or update DESIGN.md at the project root

After finishing a meaningful build, write `./DESIGN.md` (create if missing, append to "Last updated" if exists) using the template in `references/design-doc.md`. This is the project's persistent design memory — without it, future sessions drift.

**Skip this step only when:** the user is making a tiny, isolated tweak (e.g., "fix this button label") that doesn't change tokens or aesthetic.

## The Six Hard Rules (Memorize These)

Apply these to new work within the constraints in step 1.

1. **No regular Inter.** Banned. Use Geist, Satoshi, Cabinet Grotesk, Outfit, Instrument Serif, or PP Editorial New. Match the font to the aesthetic — never default. (`Inter Tight` and `Inter Display` are allowed as body cuts only — see `references/typography.md`.)

2. **No purple-to-blue gradients on white.** This is the #1 AI tell. If you want color drama, pick one saturated accent (emerald, electric blue, deep rose, terracotta) under 80% saturation against a tinted neutral. **Maximalist exception:** for posters, editorial layouts, music/festival/event design, zines, brutalist/avant-garde briefs, or an explicit maximalist brief, you may use a curated 3-color palette instead of one accent — but the palette must be intentional (e.g., terracotta + mustard + cream, NOT random Tailwind defaults). Still no purple→blue gradient. When in doubt, default to ONE accent.

3. **No `h-screen` on heroes.** Let content set height. For an explicitly full-height section use `min-h-[100dvh]`.

4. **No three equal cards in a row** as the "features" pattern. Use 2-col zig-zag, asymmetric bento, horizontal scroll, or kill the cards entirely and use `divide-y`.

5. **Keep claims verifiable.** Preserve supplied values exactly. Never invent clients, benchmarks, endorsements, prices or live status. Label synthetic demos visibly as “Sample data”. When evidence is missing, show how a feature works or omit the claim.

6. **DESIGN.md is mandatory.** On any meaningful UI build, read `./DESIGN.md` first if it exists, or create it after the build using `references/design-doc.md` as the template. Skip ONLY for tiny isolated tweaks (single button label, one className change). Never skip on first-time builds.

## Architecture Defaults (Don't Ask, Just Apply)

For greenfield projects without a stack or brand brief:

- **Framework:** React or Next.js. In Next.js App Router default to Server Components; isolate motion/state into leaf Client Components with `"use client"` at the top.
- **Styling:** Tailwind. Check `package.json` for v3 vs v4 — never mix syntaxes. For v4, do NOT use `tailwindcss` plugin in `postcss.config.js`; use `@tailwindcss/postcss`.
- **Icons:** `@phosphor-icons/react` or `@radix-ui/react-icons`. Standardize stroke width globally (1.5 or 2.0). **Never emojis.**
- **Layout containers:** `max-w-[1400px] mx-auto` or `max-w-7xl`. CSS Grid over flex math. Mobile collapses to single column with `px-4` below `md:`.
- **Dependencies:** Before importing any 3rd party lib, check `package.json`. If missing, output the install command first. Never assume.
- **Shadcn:** Allowed, but never default. Customize radii, colors, shadows.
- **Images:** `https://picsum.photos/seed/{string}/800/600` for placeholders. Never broken Unsplash URLs.

## When User Asks "Just Build Me X"

Don't ask 10 questions. Make 90% of decisions yourself based on the brief and these rules. Only ask if a single missing piece would derail the design (e.g., "is this for a B2B SaaS or a creative agency?" when it's truly ambiguous).

After building: state the aesthetic direction you picked in one sentence so they can redirect if wrong.

## When User Asks To "Add Animation" / "Make It Feel Alive"

Load `references/motion.md`. Identify the state change. Animate its cause and effect once with transform or opacity. Keep direct manipulation immediate. Provide a static reduced-motion path. Never hide essential content behind an entrance.

## When User Asks To "Polish" / "Make It Better"

Capture the existing screen when possible. Fix the most consequential reading or interaction problem first. Compare at the same viewport with the same data. Explain the visible change in terms of the task.

## Setup Walkthrough Trigger

If the user says any of: "set up website builder", "install design tools", "/website-builder-setup", "/frontend-god-mode setup" — run the full walkthrough at `references/setup-walkthrough.md`. Otherwise assume tools are already installed and proceed directly to building.

## Delivery

Use the checklist in `references/anti-slop.md` as the single final pass. Report the chosen direction, what you verified and any untested states. For meaningful builds, record the defining detail, its purpose and mobile behavior alongside tokens in DESIGN.md. Do not recommend extra tools by default.

## Credits

Adapts ideas from [taste-skill](https://github.com/leonxlnx/taste-skill) (Copyright (c) Leonxlnx, MIT) and [Anthropic frontend-design](https://github.com/anthropics/skills) (Apache-2.0). See the README for full stack credits.
