# Project Flux — team site

**Single-file** static site (all HTML/CSS/JS + logo inlined in `index.html`, no
build step, no backend) for **Project Flux**, a student aeronautical engineering
team. Replaces the old Instagram as the place people go to see who we are and
what we're building.

## Structure

Everything lives in **one runnable file**, `index.html`. Navigation is a hash
router: each "page" is a `<section class="view" id="view-NAME">`, shown/hidden
by the `<script>` at the bottom based on `location.hash` (e.g. `#stratos`).

Content is sourced from `SOURCE_BRIEF.md` (program architecture, corrections)
and `Companion_Timeline_v1.md` (competition calendar, team roles) — the team's
own source-of-truth docs. Keep those two files authoritative; update the site
from them, not the other way around.

```
project-flux/
├── index.html          # THE site — all views, styles, script, and logo inlined
├── assets/img/logo.svg # Standalone logo asset (index.html inlines its own copy)
├── README.md
└── .nojekyll
```

The six project views inside `index.html`:

| Hash | Project | What it is |
|---|---|---|
| `#stratos`  | **S.T.R.A.T.O.S.** | MRAC rocket — 2×2 factorial roll-control study |
| `#synapse`  | **S.Y.N.A.P.S.E.** | 22-DoF myoelectric robotic arm |
| `#phasar`   | **P.H.A.S.A.R.**   | Active-flow-control front splitter |
| `#caliber`  | **C.A.L.I.B.E.R.** | Telemetry pipeline + sim-calibration platform |
| `#flowtech` | **F.L.O.W.T.E.C.H.** | Subsonic wind-tunnel test stand |
| `#chronos`  | **C.H.R.O.N.O.S.** | ARC competition rocket (separate from STRATOS) |

Plus `#home`, `#team`, `#timeline`.

> **Note — CHRONOS ≠ STRATOS.** The ARC vehicle (CHRONOS, Niketh-lead) is a
> physically separate rocket from the MRAC research vehicle (STRATOS). They are
> distinct projects, not two views of one rocket.

## Run locally

Open `index.html` directly (double-click), or use VS Code's **Live Server**
extension, or serve the folder:

```bash
cd project-flux
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy (free)

**GitHub Pages**
1. Push this folder to a repo (e.g. `project-flux`).
2. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
3. Site goes live at `https://<user>.github.io/<repo>/`.
   (`.nojekyll` is included so GitHub serves the files as-is.)

**Vercel**
1. Import the repo at vercel.com (or run `vercel` in this folder).
2. Framework preset: **Other** / static. No build command, output dir = root.

## TODO before finalizing — search the code for `TODO`

- [x] **Logo / favicon** — inlined SVG mark (delta wing + flux line) in the nav
      and favicon. A reusable standalone copy is kept at `assets/img/logo.svg`.
- [x] **Content & naming** — six projects (STRATOS/SYNAPSE/PHASAR/CALIBER/
      FLOWTECH/CHRONOS) with full titles, subtitles, and domains; specs, phases,
      roles, and the competition calendar sourced from the two docs.
- [ ] **Photos** — replace `.photo-ph` blocks with real `<img>` from `assets/img/`.
- [ ] **Headshots** — deferred; initials avatars stay for now (`#team` view).
- [ ] **Email** — replace `team@projectflux.example` (3 spots in `index.html`).
- [ ] **Social links** — deferred; Off Nominal (YouTube) / GitHub stay as "soon"
      until the accounts/links exist.
- [ ] **Approximate dates** — entries marked `~` or "window" in the timeline
      (e.g. ~Dec 6 ARC, ~Feb 15 NRC, ~Mar 7 Genius) are the doc's own estimates;
      confirm exact dates with each organizer as they publish.

Remaining placeholders are marked with `TODO` comments in the source.

## Theme

Dark canvas, signal-cyan accent, amber for deadlines, monospace technical
headers. Edit design tokens (colors, fonts) in the `:root` block at the top of
the `<style>` section in `index.html`.
