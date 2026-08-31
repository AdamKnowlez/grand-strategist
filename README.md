# Grand Strategist

Offline, self-contained tabletop army builders served via GitHub Pages.

- `index.html` — landing page
- `40k/index.html` — Warhammer 40,000 roster builder
- `warcry/index.html` — Warcry warband builder
- `.nojekyll` — serve files as-is (no Jekyll processing)

Each app is one self-contained file (code + community data inlined). No secrets are in these
files — OpenAI / Supabase keys live only in each device's localStorage. Rebuilt from source with
`build_offline.py` in the parent working tree.

## Use on iPad
Open the Pages URL in Safari, pick an app, then Share → Add to Home Screen for a full-screen,
offline-capable app icon.
