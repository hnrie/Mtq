# AGENTS.md

## Cursor Cloud specific instructions

### What this is
A single static page (Hugging Face Space, `sdk: static`). `index.html` is a full-viewport
iframe wrapper around the external LMArena leaderboard (`https://lmarena.ai/leaderboard/text`,
which redirects to `arena.ai`). There is no backend, no build step, no package manager, and no
dependencies. `style.css` is leftover HF template boilerplate and is not referenced by `index.html`.

### Run it (development)
Serve the repo root as static files and open it in a browser, e.g.:

```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

There is nothing to install, lint, build, or test (no toolchain in the repo).

### Important caveat: the iframe is blocked on localhost
The embedded leaderboard returns `x-frame-options: SAMEORIGIN` and
`content-security-policy: frame-ancestors https://huggingface.co/ https://*.static.hf.space/`.
That allowlist only covers Hugging Face hosting, so when the page is served from `localhost`
(or any non-HF origin) the browser **blocks the iframe** and the leaderboard area renders blank.
This is expected and is enforced by the external service — it is not a repo bug. The embed only
renders for real once deployed to a Hugging Face static Space. To confirm the external content
itself is reachable during local dev, open `https://lmarena.ai/leaderboard/text` directly in the
browser instead of through the iframe.
