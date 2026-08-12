# Vibecode Skills 🚀

Reusable agent skills for **vibecoded web development** — turning single-file HTML webapps into live, verified, auto-deploying sites.

## Included skills

### `vibecode-ship`
The full pipeline for shipping a single-file HTML webapp:

1. **Build** — self-contained `index.html`, no build step, deliberately non-AI design patterns
2. **Engine tests** — extract the JS from the HTML, run it in Node, assert detection/scoring/clamping
3. **UI tests** — jsdom-driven full-page tests (clicks, toggles, keyboard, copy button, zero console errors)
4. **Git push** — SSH-based, repo-per-project convention
5. **Cloudflare Pages** — git-connected auto-deploy on every push
6. **Verify live** — curl-poll the production URL for new-content markers

Includes a hard-won pitfalls section: jsdom's missing `matchMedia`, `innerText` vs `textContent`, eval-vs-require extraction traps, the hidden "Pages" tab in Cloudflare's dashboard, one-time-upload Workers vs git-connected Pages, and raw-HTML-safe grep verification.

## How to use

Skills live in your Hermes agent's `~/.hermes/skills/` directory. Copy this skill folder there (or to the profile's skills dir), and the agent loads it automatically whenever the task matches its trigger.

```bash
cp -r vibecode-ship ~/.hermes/skills/software-development/
```

## Why "vibecode"?

Vibecoding = building small, fun, self-contained web apps by vibing with an AI agent until they're done. This repo captures the discipline that keeps the vibes from becoming chaos: tests, verification, and a one-push deploy pipeline.

---

License: MIT · Built with Hermes Agent
