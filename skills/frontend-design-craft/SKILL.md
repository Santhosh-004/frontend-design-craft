---
name: frontend-design-craft
description: >-
  Design rules for websites, landing pages, docs, and web UIs.
  Enforces authentic, human-crafted editorial/product design and bans common
  AI-generated SaaS clichés (floating green-dot pills, fake macOS traffic-light
  toy diagrams, thick curved left-border callout stripes, gradient text gimmicks).
  Load before building or redesigning any frontend page or briefing a UI agent.
---

# Frontend Design Craft (Anti-AI-Slop Rules)

Every landing page, docs site, marketing page, or web UI MUST look genuinely human-crafted—never like an AI-generated SaaS template.

## Hard Bans (Never Ship These)

1. **No floating pill badges with colored/glowing status dots above headlines**
   - Banned: `(● Built 100% on X · Zero External Servers)` pill floating centered above an `<h1>`.
   - Instead: Use plain, understated small text (no border, no pill, no dot) or let the headline stand on its own.

2. **No fake macOS traffic-light (`🔴🟡🟢`) chrome**
   - Banned: Red/yellow/green dots above screenshots, code blocks, or HTML mockups.
   - Instead: Frame real screenshots or code previews with a clean `1px` hairline border, subtle neutral shadow, and a crisp plain label or caption underneath.

3. **No toy "Source Box → Glowing Sync Pill → Target Box" HTML/badge diagrams**
   - Banned: Fake UI cards crammed with pastel status chips (`Parent Page`, `Attachment`, `Rendered`, `✓ 0 Duplicates`, glowing gradient arrow pills).
   - Instead: Lead with a **real product screenshot**, a crisp side-by-side of real source vs. a real rendered output screenshot, or a clean structured table/diagram with zero pastel badge soup.

4. **No thick `border-left: 3px–4px` callout banners on rounded boxes**
   - Banned: Rounded callout boxes with a thick solid colored left border (where `border-radius` bends the thick left stripe into curved hooks at top and bottom).
   - Instead: Use a uniform `1px solid` border with a gentle neutral or tinted background, clean padding, and clear bold label text—or clean unboxed editorial note styling with a subtle top/bottom hairline rule.

5. **No gradient-painted headline text, neon button glows, or purple/blue radial fog blobs**
   - Banned: `background-clip: text` gradients on half the `<h1>`, glowing colored `box-shadow` under primary buttons, and ambient purple/blue mesh blobs behind hero sections.
   - Instead: Crisp solid ink typography (`#0F172A` / `#111827`), clean neutral paper/white backgrounds with subtle structural dividers (`#E5E7EB` / `#E2E8F0`), and one disciplined brand accent used strictly for primary actions and active states.

6. **No repetitive cookie-cutter 6-card grids with identical tinted icon squares**
   - Banned: Six identical centered/boxed cards each with a pastel rounded square icon on top.
   - Instead: Vary section rhythm—combine a clean 2-column alternating showcase (copy + real screenshot), a tight 3-column typographic feature list with thin hairline dividers (no heavy card boxes everywhere), and a clean comparison or pricing table.

7. **No raw emojis as UI icons**
   - Use crisp, minimal monochrome stroke SVGs or plain typography.

8. **Never expose real personal names, photos, emails, or personal workspace IDs in public screenshots**
   - Before capturing any website or marketplace screenshot, anonymize user identity: use a clean demo persona (e.g., `Alex Rivera`), a clean avatar, and a generic team workspace name (e.g., `Engineering Docs (ENG)` instead of a personal workspace).
   - Inspect every captured screenshot pixel-by-pixel to verify zero personal names, personal avatars, or personal account hashes appear anywhere in the frame.

## What Good Looks Like (Fresh, Bold & Comfy — Never Compact or Dated)

- **Fresh, contemporary typography (never dated system-font docs):** Load a crisp modern geometric/humanist display + body font pairing (e.g., `Plus Jakarta Sans` + `Inter` or `DM Sans`, with clean fallbacks) and avoid stale corporate/bootstrap styling.
- **Bold hero headline + unmistakable visual subject:** Command attention above the fold with a genuinely bold, large display `<h1>` (`clamp(2.75rem, 5vw, 4.25rem)`, tight `-0.035em` letter-spacing, clear 2–3 line rhythm) paired with a single strong, well-staged visual subject (e.g., the real product staged inside a spacious, gently tinted gallery plinth with generous inner padding and clear tabs—never dropped raw and cramped).
- **Comfy, balanced spacing — neither cramped nor hollow:** Give components comfortable internal breathing room while avoiding giant empty bands at the top of the hero or between sections:
  - Hero top padding: `44px–56px` on desktop (`32px–40px` on mobile) so the headline sits naturally below the header with no awkward dead void
  - Section vertical padding: `56px–72px` on desktop (`44px–52px` on mobile) — never `96px–128px` (which creates ~200px empty voids between sections)
  - Secondary page headers (Docs/Support/Legal): `40px 0 32px`
  - Card internal padding: `28px–36px` (`border-radius: 14px–16px`)
  - Column/grid gaps: `36px–48px`
  - Body text: comfortable `17px` with `line-height: 1.65–1.7`
  - Tactile buttons: generous padding (`13px 24px`) and clean spacing between elements
- **Warm, inviting surface contrast:** Prefer crisp pure white (`#FFFFFF`) paired with subtle warm-stone/paper alternating surfaces (`#FAF9F6` / `#F4F3EF`) and soft warm borders (`#E6E4DD`) over cold sterile blues/greys, keeping one disciplined brand accent strictly for primary actions, links, and active states.
- **Real visuals over fake diagrams:** Real screenshots of the actual working app, cleanly staged with `1px` borders and clear captions—zero fake window chrome.
- **Honest microcopy:** Plain, specific engineering language without marketing hype or fake social proof.

## Mandatory Full-Page QA Gate (Before Reporting Done)

Never declare a website or UI change done after only checking `file://` or a single above-the-fold screenshot. Before finishing, you MUST:

1. **Audit EVERY page (not just `index.html`):**
   - Open every HTML page in a real browser at both **desktop (`1280px`)** and **mobile (`390px`)** widths.
   - Capture and visually inspect **full-page screenshots** (or scrolled sections covering top-to-bottom) of **every** page — never only the top viewport.
   - Run an automated DOM/CSS check on every page: zero horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`), zero broken images (`img.complete && img.naturalWidth > 0`), zero console errors, zero 404/failed stylesheet or asset requests, and zero HTML classes missing from CSS.
2. **Verify the LIVE deployed URL (CDN & cache check):**
   - Behind CDNs like **Cloudflare**, static `.css`/`.js` files are cached at the edge for hours (`cf-cache-status: HIT`) while `.html` refreshes immediately—mixing new HTML with old CSS breaks the entire site.
   - **Always version/cache-bust CSS & JS references** (`styles.css?v=<deploy-tag>`) on every CSS edit so browsers and Cloudflare immediately fetch the matching stylesheet.
   - After deploying, check HTTP status AND `last-modified`/`cf-cache-status` headers on the live URLs AND verify the live deployed pages render cleanly.
3. **Anti-AI-slop visual checklist:**
   - [ ] Zero floating pill/green-dot eyebrows
   - [ ] Zero macOS red/yellow/green window dots
   - [ ] Zero fake toy badge-soup diagrams
   - [ ] Zero thick `border-left` curved callout stripes
   - [ ] Zero gradient-text headlines or glowing neon button shadows
   - [ ] Every page visually inspected top-to-bottom on desktop + mobile with zero broken CSS or overflow
