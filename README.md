# frontend-design-craft

An [Agent Skill](https://agentskills.io/) that stops coding agents from shipping generic AI-slop landing pages, docs sites, and web UIs.

Born while shipping a real product site: the first AI-generated draft came back with every familiar tell—a floating green-dot eyebrow pill, fake macOS traffic lights around a toy badge diagram, thick curved `border-left` callouts, and gradient headline text. Turning the cleanup into a reusable `SKILL.md` keeps those clichés from sneaking back in.

## What the skill enforces

### Hard bans
1. **No floating pill badges with status dots** above headlines
2. **No fake macOS traffic-light (`🔴🟡🟢`) chrome** around screenshots or code blocks
3. **No toy badge-soup HTML diagrams** ("Source Box → Glowing Sync Pill → Target Box")
4. **No thick `border-left` callout stripes** on rounded boxes (curved hooks at top/bottom)
5. **No gradient-painted headline text, neon button glows, or purple/blue fog blobs**
6. **No cookie-cutter 6-card grids** with identical pastel icon squares
7. **No raw emojis as UI icons** (use monochrome stroke SVGs or plain typography)
8. **No leaked personal names, avatars, or workspace IDs** in public screenshots

### What it pushes toward
- Contemporary display + body typography (`Plus Jakarta Sans` + `Inter` / `DM Sans`)
- Bold hero headlines paired with real product screenshots (clean `1px` borders, no fake chrome)
- Comfy, balanced vertical spacing (neither cramped nor 200px hollow voids)
- Warm white/stone surface contrast (`#FFFFFF` / `#FAF9F6`) with one disciplined accent color
- A **mandatory full-page QA gate**: desktop (`1280px`) + mobile (`390px`) visual inspection of every page, DOM overflow/broken-image checks, and CSS cache-busting verification on live CDN URLs

## Install

### Using `skills` CLI (works with Claude Code, Cursor, Codex, Antigravity, etc.)

```bash
npx skills add Santhosh-004/frontend-design-craft
```

### Manual install

Copy [`skills/frontend-design-craft/SKILL.md`](skills/frontend-design-craft/SKILL.md) into your agent's skills folder:

- **Claude Code:** `~/.claude/skills/frontend-design-craft/SKILL.md` (or `.claude/skills/frontend-design-craft/SKILL.md` per repo)
- **Codex / Antigravity / generic Agent Skills:** `.agents/skills/frontend-design-craft/SKILL.md`
- **Cursor:** copy into `.cursor/rules/frontend-design-craft.mdc`

## License

MIT
