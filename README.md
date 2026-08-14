# King of the Hill

An autonomous multiplayer strategy auto-battler. Four players, one base each,
and a tiny army that fights on its own for control of the hill.

## Website

The official site lives in [`site/`](site/):

- Hosted on Cloudflare Pages
- Downloads are served from GitHub Releases
- Edit [`site/index.html`](site/index.html) → the `window.KOTH` config block
  (version, githubOwner, githubRepo, updates) before each release

## Releases

Create a new release (export + zip + publish) with:

```bash
./tools/deploy/release.sh 0.2.0
```

## Platforms

- Windows (zip)
- Linux (zip)
- Android (APK)

## How to play

- **Plan** — short planning phase before each round
- **Build** — spend gold on units, talents and mass production
- **Battle** — your army fights automatically; counters decide the outcome

Win by holding 30 units on the hill for 30 seconds, or by controlling the hill
when the match timer runs out.
