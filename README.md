# ATLAS — Glow Orb MCP (Minimal Cinematic Prototype)

This is **Step 1**: a single living object.

Not a Hero. Not a Scene. Not a system.
One Orb. One verification:

> "Is this thing alive?"

## Run

```bash
cd atlas
npm install
npm run dev
```

Open http://localhost:3000

## What to feel (success criteria)

- The Orb breathes (4s idle cycle, slight scale + opacity drift).
- Move your cursor near it — it should feel pulled toward you, not just hovered.
- A 1px ring appears at the cursor when you hover. No pointer arrow.
- Click — the Orb collapses to a point and the halo expands and dissolves.

## What this is NOT testing

- Typography
- Hero scene composition
- Timing system unification
- Scene transitions

Those come in Step 2+ only **after** the Orb feels alive.
