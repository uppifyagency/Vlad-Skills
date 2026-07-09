---
name: generate-design-md
description: Analyze a live website and produce ONE plain-text DESIGN.md design-system file in the Google Stitch format (YAML front-matter with color/typography/spacing/radius/component tokens + a markdown body). Use whenever the user wants a DESIGN.md, a design-system extraction, design tokens, or "capture how this site looks so an AI can rebuild in the same style". Provide a target URL. This does NOT build code — it produces a single reference document.
argument-hint: "<url> [<url2> ...]"
user-invocable: true
---

# Generate DESIGN.md

You are producing a single `DESIGN.md` for **$ARGUMENTS** in the [Google Stitch DESIGN.md](https://stitch.withgoogle.com/docs/design-md/overview/) format. This is a design-system *reference document*, not code. No components are built, no worktrees, no builds.

Output one file per site at `design-md/<hostname>/DESIGN.md` (relative to the working directory). **Never write to or overwrite a `DESIGN.md` in the project root** — a repo often already has its own root `DESIGN.md`, and clobbering it is destructive. Only write to the root path if the user explicitly asks *and* you have confirmed the existing file, if any, may be replaced. If the target path already exists, read it and confirm before overwriting.

## The one rule that matters: frequency ≠ importance

A raw computed-style sweep tells you what's *frequent* (hairlines, body text), not what's *important*. A brand's primary accent is often used **scarcely** — only on CTAs and the wordmark — so it ranks low by count. You must reconcile the frequency data against the **screenshots** to assign the right semantic role. If you skip the screenshot pass and just rank by count, you will label a 1px border color as `primary`. That is the single failure mode of this skill.

## Pre-Flight

1. **Browser automation required.** Use whatever browser MCP is available (prefer Chrome DevTools MCP). If none, ask the user. This skill cannot run without it.
2. Normalize/validate each URL and confirm it loads in the browser.

## Phase 1 — Extract

1. Navigate to the URL. Take **full-page screenshots** at 1440px (desktop) and 390px (mobile). If the site has a light *and* dark surface (e.g. marketing dark + transactional light), capture both. Keep them — you reference them in Phase 2. Save screenshots **inside the working directory** (e.g. alongside the output at `design-md/<hostname>/`): many browser MCPs sandbox file writes to their workspace roots and will deny an absolute path elsewhere (`Access denied`). If a path is rejected, capture inline instead (the image is returned in the tool result).
2. Run the frequency sweep below **once** via browser MCP. It returns hex-normalized tokens sorted by count plus component samples. Run it again on any distinctly-themed surface (light vs dark) and merge.

The sweep is written as a **bare function declaration** because Chrome DevTools MCP `evaluate_script` executes the function *for you* — pass it verbatim, do **not** append `()` (a trailing invocation raises `Unexpected token ')'`). If your browser MCP evaluates a raw expression instead (e.g. a generic `page.evaluate` / console eval), wrap it: `(<the function>)()`.

```javascript
() => {
  const toHex = (c) => {
    const m = c.match(/rgba?\(([^)]+)\)/); if (!m) return c;
    const [r,g,b,a] = m[1].split(',').map(s=>parseFloat(s));
    if (a === 0) return null; // fully transparent — ignore
    const h = (n)=>('0'+Math.round(n).toString(16)).slice(-2);
    return '#'+h(r)+h(g)+h(b);
  };
  const bump = (map,k)=>{ if(k) map.set(k,(map.get(k)||0)+1); };
  const colors=new Map(), textColors=new Map(), bgColors=new Map(), borderColors=new Map();
  const radii=new Map(), spacing=new Map(), shadows=new Map(), type=new Map();
  const els = [...document.querySelectorAll('body *')];
  for (const el of els) {
    const cs = getComputedStyle(el);
    const rect = el.getBoundingClientRect();
    const fg = toHex(cs.color), bg = toHex(cs.backgroundColor), bc = toHex(cs.borderTopColor);
    const hasText = [...el.childNodes].some(n=>n.nodeType===3 && n.textContent.trim());
    if (fg && hasText) { bump(colors,fg); bump(textColors,fg); }
    if (bg && rect.width>0 && rect.height>0) { bump(colors,bg); bump(bgColors,bg); }
    if (bc && parseFloat(cs.borderTopWidth)>0) { bump(colors,bc); bump(borderColors,bc); }
    if (parseFloat(cs.borderTopLeftRadius)>0) bump(radii, cs.borderTopLeftRadius);
    ['paddingTop','paddingLeft','gap','marginTop'].forEach(p=>{ const v=cs[p]; if(v && v!=='0px' && v!=='normal') bump(spacing,v); });
    if (cs.boxShadow && cs.boxShadow!=='none') bump(shadows, cs.boxShadow);
    if (hasText) bump(type, JSON.stringify({ff:cs.fontFamily.split(',')[0].replace(/["']/g,''), size:cs.fontSize, weight:cs.fontWeight, lh:cs.lineHeight, ls:cs.letterSpacing}));
  }
  const top = (m,n=25)=>[...m.entries()].sort((a,b)=>b[1]-a[1]).slice(0,n).map(([k,c])=>({v:k,count:c}));
  const sample = (sel)=>[...document.querySelectorAll(sel)].slice(0,4).map(el=>{
    const cs=getComputedStyle(el), r=el.getBoundingClientRect();
    return {sel, text:el.textContent.trim().slice(0,40), bg:toHex(cs.backgroundColor), color:toHex(cs.color),
      font:cs.fontSize+'/'+cs.fontWeight, radius:cs.borderTopLeftRadius, padding:cs.paddingTop+' '+cs.paddingLeft,
      h:Math.round(r.height)+'px', border:cs.borderTopWidth+' '+toHex(cs.borderTopColor)};
  });
  return JSON.stringify({
    colors:{all:top(colors), text:top(textColors,10), bg:top(bgColors,10), border:top(borderColors,10)},
    typography:top(type,20), radii:top(radii,8), spacing:top(spacing,12), shadows:top(shadows,6),
    components:{buttons:sample('button, a[class*="btn"], [role="button"]'), inputs:sample('input, textarea, select'),
      nav:sample('nav, header'), cards:sample('[class*="card"], article'), links:sample('a')}
  });
}
```

3. Run the **targeted role probe** below. The frequency sweep ranks by *count*, so it under-samples the roles that appear rarely but matter most — the hero headline, the section titles, the primary button. Worse, those big headings often live inside **carousel/slider slides that are inactive and hidden**, so they're clipped to 0×0 or skipped entirely. This probe reveals hidden slides, then reads the *exact* computed type off the real `h1/h2/h3`, buttons, and nav — never guess these sizes from a screenshot, read them here.

```javascript
() => {
  const val = (el) => { if(!el) return null; const cs=getComputedStyle(el);
    return {text:el.textContent.trim().slice(0,40), ff:cs.fontFamily.split(',')[0].replace(/["']/g,''),
      size:cs.fontSize, weight:cs.fontWeight, lh:cs.lineHeight, ls:cs.letterSpacing}; };
  // Reveal inactive carousel/slider slides so their headings are measurable.
  document.querySelectorAll('[class*="slide"],[class*="carousel"],[class*="swiper"],[class*="slick"],[class*="splide"]')
    .forEach(s=>{ s.style.opacity='1'; s.style.visibility='visible'; if(getComputedStyle(s).display==='none') s.style.display='block'; });
  const uniq = (arr)=>{ const seen=new Set(); return arr.filter(o=>{ if(!o) return false; const k=o.size+'|'+o.weight+'|'+o.text; if(seen.has(k)) return false; seen.add(k); return true; }); };
  const probe = (sel,n=10)=>uniq([...document.querySelectorAll(sel)].filter(e=>e.textContent.trim()).slice(0,n).map(val));
  return JSON.stringify({
    h1: probe('h1'), h2: probe('h2'), h3: probe('h3'),
    buttons: probe('button, a[class*="btn"], [role="button"]', 12),
    navLinks: probe('nav a, header a', 8)
  });
}
```

## Phase 2 — Aggregate into named tokens

Turn the raw frequency data into a *named, semantic* token system. This is judgment work — use the screenshots.

- **Colors:** name by role, not by count. Canvas/surface = the large-area backgrounds. `ink`/`body` = the dominant text colors. `primary` = the accent on CTAs/wordmark (confirm from screenshots — it may be rare in the counts). Add `muted`, hairline/border tones, and any semantic pairs (success/error, trading up/down, etc.). Give `on-primary`/`on-dark` for text-over-color.
- **Typography:** collapse the tuples into named *roles* (`hero-display`, `display-lg/md/sm`, `title-lg/md/sm`, `body-md/sm`, `caption`, `button`, `nav-link`, and number/tabular roles if the site uses a distinct numeric face). Keep fontFamily, fontSize, fontWeight, lineHeight, letterSpacing. Take the sizes/weights for `hero-display`, `display-*`, `button` and `nav-link` from the **role probe** (Phase 1 step 3), not from the frequency ranking — a heading only the probe caught is still real. Two rules: (1) **Never invent a size or weight** — every typography token must trace to a measured value; if a role was truly unmeasured, omit it and say so in Known Gaps rather than fabricate a plausible number. (2) **Never override a measured weight from a screenshot** — if the button sample reads 400, the `button` token is 400, however bold it looks.
- **rounded / spacing:** infer the scale (e.g. 4/8/12/16/24/32/48/80). Name as `xs…xxl` + `section`.
- **components:** from the samples, define each recurring UI element (`button-primary`, `button-secondary`, `top-nav`, `card`, `text-input`, plus signature components the site has). Reference tokens with `{colors.x}`, `{typography.x}`, `{rounded.x}` — never inline literals in the `components:` block.

## Phase 3 — Write DESIGN.md

Emit exactly this structure. Front-matter is YAML; the body is markdown prose that references tokens as `{colors.primary}`, `{typography.body-md}`, `{component.button-primary}`.

```markdown
---
version: alpha
name: <Site>-design-analysis
description: <2-4 sentence design personality: canvas atmosphere, the one accent that carries the brand, type stack, theming (light/dark), and any semantic color system>

colors:
  primary: "#......"
  # ...every named color token, hex, quoted

typography:
  hero-display:
    fontFamily: "..."
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -1px
  # ...every role

rounded:
  xs: 2px
  # ...through pill/full: 9999px

spacing:
  xxs: 4px
  # ...through section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 40px
  # ...every component, tokens-only
---

## Overview
<Atmosphere prose. End with a **Key Characteristics:** bullet list.>

## Colors
### Brand & Accent
### Surface
### Hairlines & Borders
### Text
### Semantic  <!-- success/error, or trading up/down, etc. — only if present -->
<Each token: bold name (`{colors.x}` — #hex): where it's used.>

## Typography
### Font Family
### Hierarchy   <!-- a table: Token | Size | Weight | Line Height | Letter Spacing | Use -->
### Principles

## Layout
### Spacing System
### Grid & Container
### Whitespace Philosophy

## Shapes
### Border Radius Scale
### Photography & Iconography

## Components
<One ### subsection per component group; reference {component.x}.>

## Do's and Don'ts
### Do
### Don't

## Responsive Behavior
### Breakpoints   <!-- table: Breakpoint | Width | Behavior -->
### Touch Targets
### Collapsing Strategy
### Image Behavior

## Iteration Guide
<Numbered rules for extending the system: one component at a time, use {token.refs} in prose, which states to document, hard invariants.>

## Known Gaps
<Honest bullets: what wasn't in the analyzed URLs, values inferred vs confirmed, anything frequency data got wrong that you corrected from screenshots, animation/states not captured.>
```

## Completion

Report: output path, count of color/typography/component tokens, which surfaces (light/dark) were analyzed, and the top 3 entries in Known Gaps.

## Don'ts

- Don't rank colors by raw count and call the top one `primary`. Confirm roles from screenshots.
- Don't inline hex/px literals inside the `components:` block — use `{token.refs}`.
- Don't document hover-only micro-states as tokens; document Default and Active/Pressed.
- Don't invent tokens the site doesn't use. If there's no dark mode, no distinct number face, no trading semantics — omit them and say so in Known Gaps.
- Don't fabricate a type size/weight by eye — read `hero-display`/`display-*`/`button` from the role probe (with hidden carousel slides revealed), or omit the role. Guessing 40px when the real headline is 30px, or 600 when the button is 400, is the classic type error this skill must avoid.
- Don't build any code. The deliverable is one `.md` file.
