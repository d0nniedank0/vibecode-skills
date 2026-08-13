---
name: vibecode-ship
description: "Ship single-file webapps: test, push, Cloudflare deploy."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [webapp, html, testing, jsdom, cloudflare-pages, github, deploy, vibecode]
    related_skills: [github-auth, claude-design, verify-html-artifact]
---

# Vibecode → Ship

Turn a single-file HTML webapp into a live Cloudflare Pages site with a verified pipeline: **build → node-test the engine → jsdom-test the UI → git push → auto-deploy → curl-verify live**.

User convention: projects live in `~/MEGA/Vibes/Project N/` (one git repo per project), deployed via Cloudflare Pages connected to GitHub (`push` = auto-deploy). See `github-auth` skill for SSH setup.

## When to use
- User asks to build, tweak, or ship a "vibecoded page" / novelty webapp / single-file HTML artifact
- Follow-up iterations on an already-deployed page (push + verify)

## Workflow

### 1. Build
- **Split structure** (professional layout, no build step — Cloudflare Pages serves static files as-is, framework preset = **None**):
  - `index.html` — markup + head (hub-readiness tags)
  - `css/styles.css` — all styles
  - `js/engine.js` — DOM-free engine, ends with `if (typeof module !== "undefined") module.exports = {...};` so Node can require it directly
  - `js/app.js` — UI layer, starts with `"use strict";` and keeps the `if (typeof document === "undefined") return;` IIFE guard
- Convert legacy single-file apps by extracting `<style>` and splitting the `<script>` at the `UI LAYER` section comment (engine before it, UI after) — do it with a script, never by hand.
- Avoid AI-design clichés (dark+mono+terminal, macOS dots, emoji everywhere, feature-card grids). For a designed look load `claude-design` and commit to a surface archetype first. Deadpan/bureaucratic or nostalgic themes read as deliberately human.
- Font choice matters for readability: distressed display fonts (e.g. Special Elite) are great for headings/stamps but muddy at body size — pair with a clean workhorse (e.g. Courier Prime) for body text.
- Keep the engine DOM-free (pure functions) and guard the UI IIFE with `if (typeof document === "undefined") return;` so Node can test it.
- **Hub-readiness (do this in the same build pass, not later):**
  - `<meta name="description">` — one-line pitch
  - Favicon via data-URI SVG (emoji text works great: `<text y=".9em" font-size="90">🔮</text>`)
  - OG tags: `og:title`, `og:description`, `og:type=website`, `og:url` → the live pages.dev URL (makes links render as cards in Discord/WhatsApp/Slack)
  - `<meta name="theme-color">` matching the page chrome (can be updated dynamically via JS for reactive designs)
  - `README.md` at repo root (tone: what it is, how it works, privacy/stack, how to run tests)
  - Repo visibility/homepage/topics are dashboard clicks for the user — remind them (public repo + homepage=live URL + topics)

### 2. Engine tests (Node, no DOM)
`js/engine.js` carries its own module guard, so tests require it directly:

```js
const { roast } = require("./js/engine.js"); /* or vibeFor, generateNPC, ... */
```

Test: bad input scores low & triggers many findings; good input scores high with zero false-positive categories; typo input caught; tiny/empty input short-circuits; score clamps to 0–100.

### 3. UI tests (jsdom)
`npm i jsdom`, inline the external scripts into the HTML (attribute-tolerant regex — script tags carry `defer`), then load with `runScripts: "dangerously"` and drive the DOM:

```js
function inlineScripts(html) {
  return html.replace(/<script src="([^"]+)"[^>]*><\/script>/g, function (_, src) {
    return "<script>" + fs.readFileSync(path.join(__dirname, src), "utf8") + "</scr" + "ipt>";
  });
}
const html = inlineScripts(fs.readFileSync("index.html", "utf8"));
const { JSDOM } = require("jsdom");
const dom = new JSDOM(html, {
  runScripts: "dangerously", url: "http://localhost/", pretendToBeVisual: true,
  beforeParse(window) {   // REQUIRED: jsdom has no matchMedia
    window.matchMedia = window.matchMedia || function () {
      return { matches: false, addListener(){}, removeListener(){}, addEventListener(){}, removeEventListener(){}, dispatchEvent(){ return false; } };
    };
  },
});
```

Drive clicks/toggles/keyboard via `document.getElementById(...).click()` and `dispatchEvent(new window.KeyboardEvent("keydown", {...}))`; assert with **`.textContent`** (jsdom's `innerText` is undefined); collect console errors via `window.addEventListener("error", ...)`; await stagger/animation timers with `setTimeout` sleeps.

### 4. Git + push
```bash
git init -b main && git add . && git commit -m "..."
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```
- User creates the repo in browser first (`github.com/new`, public unless they want private — private works with Pages but the app's "source on github" link 404s for visitors).
- Repo name = app name convention; pages.dev project name defaults from it.

### 5. Cloudflare Pages (user does dashboard clicks; agent guides)
Dashboard path (it's hidden): **Workers & Pages → Create application → "Pages" TAB (next to "Worker") → Connect to Git** → select repo → framework **None** → Save and Deploy. Direct shortcut: `https://dash.cloudflare.com/?to=/:account/pages/new`.
- `*.workers.dev` URLs mean they deployed a **Worker** (one-time upload, NO git integration, no auto-deploy). Pages git-connected = auto-deploy on every push.
- First deploy serves the repo's current state; ~30–60s after that for rebuilds.

### 6. Verify live (agent's job)
Poll with curl until a marker appears — **grep must match RAW HTML, not rendered text** (spans split phrases: `Office of <span>Employment</span> Review` won't match `Office of Employment Review`):
```bash
for i in $(seq 1 9); do
  R=$(curl -s https://<project>.pages.dev/)
  echo "$R" | grep -q "<MARKER>" && { echo "LIVE"; break; }
  sleep 10
done
```
Also verify the GitHub side with `git ls-remote git@github.com:<user>/<repo>.git` (anonymous API returns 404 for private repos).

## Pitfalls (all learned the hard way)
- **Script tags carry attributes** (`defer`) in the split structure — the jsdom inline-loader regex must tolerate `[^>]*` or scripts silently never load and UI tests render nothing.
- **`module.exports` in browser code** must be guarded with `if (typeof module !== "undefined")` or the shipped page throws ReferenceError.
- **jsdom lacks `window.matchMedia`** → shim in `beforeParse` or the page script throws on load.
- **jsdom `innerText` is undefined** → use `textContent`.
- **`eval("(" + script + ")")` is a SyntaxError** for scripts with top-level `const` (parens can't wrap declarations) → use the require/extract pattern instead.
- **Remote browser daemons block localhost/file:// URLs** → can't visually verify local builds; node+jsdom is the verification path. A local `python3 -m http.server` gives the USER a preview URL instead.
- **Cloudflare Worker dashboard deploy = one-time upload**; only git-connected Pages auto-deploys.
- **Anonymous GitHub API 404s private repos** → use SSH `git ls-remote` to confirm existence.
- **Test assertions must match actual copy/case** (e.g. title-case labels uppercased by CSS `text-transform` read differently in `textContent`).
- **Distressed fonts hurt readability** at body sizes — pair display font with a clean body font.
- Empty placeholder dirs (css/js/img) aren't tracked by git — tell the user so they're not confused.

## Deliverable checklist
- [ ] Engine tests pass (bad/good/typo/tiny/empty/clamp cases)
- [ ] UI tests pass with **zero console errors**
- [ ] Commit pushed; `git ls-remote` shows new HEAD
- [ ] Live URL serves 200 with a new-content marker (raw-HTML-safe grep)
- [ ] Tell user the live URL + what changed
