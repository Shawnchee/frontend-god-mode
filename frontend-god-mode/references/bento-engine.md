# Bento 2.0 — The Motion-Engine Paradigm

> Adapted from [taste-skill](https://github.com/leonxlnx/taste-skill), Copyright (c) Leonxlnx, MIT License.

Use only for a marketing page with independent visual demonstrations. For a sequence, show steps. For shared attributes, align rows. For an operational dashboard, use Dashboard Hardening in `layout.md`.

Give the largest area to the demo that answers the buyer’s main question. If the other tiles only repeat text, drop the grid.

## The Aesthetic

**Use the project's tokens from `DESIGN.md` — never hardcode Zinc/Slate/Stone.** Values below are illustrative; replace with the project's actual neutral family.

- **Background:** the project's `--bg-subtle` (e.g., `oklch(0.985 0.005 H)` where H matches the chosen hue family)
- **Card surface:** the project's `--surface` (e.g., off-white in light mode, `oklch(0.18 0.005 H)` in dark)
- **Card border:** `border border-[var(--border)]/60` — token, not literal `border-zinc-200`
- **Card radius:** reuse the project surface token
- **Diffusion shadow:** wide + low-opacity + tinted toward bg hue (see `color.md`). NOT `rgba(0,0,0,...)`.
- **Internal padding:** `p-8 md:p-10`
- **Title placement:** OUTSIDE and BELOW the cards (gallery-style), not inside

## The Grid

```tsx
<section className="bg-[var(--bg-subtle)] py-24">
  <div className="max-w-7xl mx-auto px-6 md:px-10">
    <div className="mb-16 max-w-2xl">
      <h2 className="text-4xl md:text-5xl tracking-tighter">
        Plan the next release
      </h2>
    </div>

    {/* Bento grid — 3 cols, 2 rows, asymmetric spans */}
    <div className="grid grid-cols-1 md:grid-cols-3 md:grid-rows-2 gap-4">
      <Card span="md:col-span-2 md:row-span-2">
        <IntelligentList />
      </Card>
      <Card>
        <CommandInput />
      </Card>
      <Card>
        <ReleaseCalendar />
      </Card>
    </div>
  </div>
</section>
```

## Choose a demonstration

Default to a static result. Give one tile a user-triggered interaction when it explains the feature. Keep fixtures visibly labeled. Never shuffle rows while someone is reading.

### Priority list

Use a reversible sort with stable ties. Preserve keyboard focus on the trigger.

```tsx
'use client';
import { useState } from 'react';
import { motion, useReducedMotion } from 'framer-motion';

const tasks = [
  { id: 1, label: 'Draft release notes', rank: 2 },
  { id: 2, label: 'Fix checkout regression', rank: 1 },
  { id: 3, label: 'Update screenshots', rank: 3 },
];

export function IntelligentList() {
  const [sorted, setSorted] = useState(false);
  const reduce = useReducedMotion();
  const rows = sorted ? [...tasks].sort((a, b) => a.rank - b.rank) : tasks;
  return (
    <section aria-label="Release tasks">
      <p>Sample data</p>
      <button type="button" aria-pressed={sorted} onClick={() => setSorted(!sorted)}
        className="min-h-11 px-3 focus-visible:outline-2 aria-pressed:underline">
        Sort by priority
      </button>
      <ol>
        {rows.map(task => (
          <motion.li key={task.id} layout={reduce ? false : 'position'}
            transition={{ type: 'spring', stiffness: 240, damping: 30 }}>
            P{task.rank} — {task.label}
          </motion.li>
        ))}
      </ol>
    </section>
  );
}
```

### Supporting tiles

- **Command input** — show a command and its preview together. Keep it selectable.
- **Release calendar** — show a scheduled date with its time zone and owner.
- **Document review** — pair a selected phrase with the corresponding comment.
- **Comparison** — align the original and revised values on one baseline.

## Performance — Critical Rules

- **Memoize every animated card** with `React.memo`
- **No re-renders on the parent layout** when cards animate
- **Cleanup intervals** in `useEffect` returns

## Spring Defaults for Bento

```ts
const springSmooth = { type: 'spring', stiffness: 100, damping: 20 };  // standard
const springSnappy = { type: 'spring', stiffness: 400, damping: 30 };  // taps
```

## Common Bento Mistakes

- ❌ All cards the same size (1:1:1) — must be asymmetric
- ❌ Multiple moving tiles competing for attention
- ❌ Title INSIDE the card — put it OUTSIDE, below
- ❌ `shadow-md` — use diffusion shadow
- ❌ Padding under `p-6` — needs to breathe
- ❌ Same archetype on every card — vary them

## Mobile Behavior

Below `md:`, the bento grid collapses:
- All `col-span` becomes 1
- Stack vertically
- Disable horizontal carousels (use static grid)
- Reduce padding to `p-6`
- Keep the primary demo first and its controls reachable by touch.
