# Built by Stephen (BBS) — Official Style Guide

**version:** 2025-09 • **themes:** Synthwave (dark) + Vaporwave (light) • **unifier:** Jadeite `#3bc3a6`

## Brand Notes (read first)
- **Jadeite `#3bc3a6` is the signature.** It appears in both themes as the unified “sparkle/success” accent. It’s also the 💖 in “built by Stephen”. Do not replace.
- **Carryover core:** Regal Navy `#234071` and Mustard `#DAAF1B` tie back to Condra Sykes. Use for meta chrome (borders, subtle shadows) not for primary CTAs in this system.
- **Tone:** friendly, modern, a little playful; never corporate-drab.

## Assets
Place these in your web assets repo and reference via your reverse proxy domain:
- Logo (vertical + horizontal): `/assets/brands/bbs/logo.svg`, `/assets/brands/bbs/logo-horizontal.svg`
- Icon (heart): `/assets/icons/heart-jadeite.svg` (fill `#3bc3a6`)
- Favicon set: `/assets/brands/bbs/favicon/*`
- App icon: `/assets/brands/bbs/app-icon.png`
- Optional: footer lockup “crafted with intent by Stephen 💖 and Alex 🦄” as `/assets/brands/bbs/lockup.svg`

> If you prefer existing locations, update the paths here and keep them consistent across apps.

## Palettes
- **Synthwave (dark):** `#ff0080`, `#00ffff`, `#ffff00`, `#0080ff`, `#3bc3a6` (jadeite), `#8000ff`
- **Vaporwave (light):** `#ff9ac1`, `#9ac1ff`, `#c1ff9a`, `#d4a5ff`, `#ffb5a5`, `#3bc3a6` (jadeite)
- **Text:** dark→ `#fff` / `#e0e0ff`; light→ `#2d1b3d` / `#5a4a6a`
- **Core carryover:** navy `#234071`, mustard `#DAAF1B`

## CSS
Use `bbs-themes.css` and add either `.theme-synthwave` or `.theme-vaporwave` to the `<body>`.

```html
<link rel="stylesheet" href="/css/bbs-themes.css">
<body class="theme-synthwave">...</body>
```

## JS Theme Toggle (drop-in)
```html
<button class="theme-toggle" id="toggleTheme">toggle theme</button>
<script>
  const key='bbs-theme';
  const body=document.body;
  const getStoredTheme=()=>{
    try { return localStorage.getItem(key); }
    catch { return null; }
  };
  const storeTheme=(value)=>{
    try { localStorage.setItem(key,value); }
    catch {/* storage unavailable */}
  };
  const set=(theme)=>{
    body.classList.remove('theme-synthwave','theme-vaporwave');
    body.classList.add(theme);
    storeTheme(theme);
  };
  const defaultTheme=matchMedia('(prefers-color-scheme: dark)').matches?'theme-synthwave':'theme-vaporwave';
  set(getStoredTheme() || defaultTheme);
  document.getElementById('toggleTheme').onclick=()=> set(body.classList.contains('theme-synthwave')?'theme-vaporwave':'theme-synthwave');
</script>
```

## Components
- Buttons: `.btn`, `.btn.secondary`, `.btn.success` (jadeite)
- Glass card: use `background: var(--glass-bg); border: 1px solid var(--glass-border); backdrop-filter: blur(var(--glass-blur));`

## Accessibility
- Synthwave: white on dark meets WCAG AA; avoid neon text on neon backgrounds.
- Vaporwave: `#2d1b3d` text on pastels passes AA at ≥16px.
- Keep focus states visible; motion is subtle (no parallax for content text).

## Files
- CSS: `bbs-themes.css`
- Demo: `bbs-theme-demo.html` (theme toggle + sample card)
```

