# crates.fyi — Claude Code Context

## What This Project Is

**crates.fyi** is the editorial marketing site for **onStanBox.com** — a stan/fan community and music creator platform.

- `crates.fyi` = content hub (landing page + blog) that funnels users into onStanBox
- `onStanBox.com` = the actual platform (external, not in this repo)
- The `.fyi` domain leans into record crate culture — digging, discovery, real fandom

---

## Repo Structure

```
/
├── index.html          # Main landing page
├── netlify.toml        # Netlify build + headers config
├── _redirects          # Selective 301s to onStanBox.com (must be at root — publish dir is .)
└── CLAUDE.md           # This file
```

---

## Tech Stack

- **Pure HTML/CSS/JS** — no framework, no build step
- **Hosted on Netlify** — publish directory is `.` (root)
- **Domain:** crates.fyi via Namecheap DNS → Netlify nameservers
- **Fonts:** Playfair Display, DM Mono, Newsreader (Google Fonts)

---

## Design System

### Color Tokens (CSS variables in `index.html`)
| Variable        | Value     | Usage                        |
|-----------------|-----------|------------------------------|
| `--ink`         | `#0e0d0b` | Dark backgrounds, text on light |
| `--paper`       | `#f2ede6` | Primary light text, light bg |
| `--vinyl`       | `#1a1714` | Hero / section backgrounds   |
| `--groove`      | `#2e2a26` | Card backgrounds             |
| `--dust`        | `#7a7268` | Secondary / muted text       |
| `--amber`       | `#c9892a` | Primary accent, CTAs         |
| `--amber-light` | `#e8a83e` | Hover state for amber        |
| `--cream`       | `#ede7db` | Soft light surface           |
| `--red`         | `#b83222` | Emphasis / highlight in copy |
| `--label-bg`    | `#d4c9b8` | Decorative / label surfaces  |

### Typography
- **Display / Headlines:** `Playfair Display` — serif, weights 700 & 900, italic used for emphasis
- **Mono / Labels / Nav / CTAs:** `DM Mono` — all caps, tracked, weights 300–500
- **Body / Editorial:** `Newsreader` — serif, weight 300, line-height 1.7

### Aesthetic Direction
Dark vinyl record culture. Editorial. Tactile. Not tech — music. Every section should feel like a record sleeve or music magazine, not a SaaS landing page. Avoid: gradients on white, purple, rounded cards, Inter/Roboto, generic startup copy.

---

## Redirect Logic

Selective 301s live in `_redirects` at the repo root (Netlify publish dir is `.`, so `_redirects` must be at root). Paths that go directly to onStanBox:

```
/join     → https://onStanBox.com/signup
/app      → https://onStanBox.com
/beta     → https://onStanBox.com
/signup   → https://onStanBox.com/signup
/platform → https://onStanBox.com
```

Everything else resolves on crates.fyi. **Do not add a wildcard `/*` redirect** — that would kill the site.

---

## Content Tone & Voice

- **Audience:** Music obsessives, stan culture natives, independent artists, people who dig through crates (literal and metaphorical)
- **Voice:** Confident, editorial, a little confrontational. Like a music writer who actually knows the history.
- **Avoid:** Corporate language, streaming service platitudes, "community-driven platform" buzzwords
- **Lean into:** Crate digging metaphors, the loss of real fan relationships, underground culture, artists who built followings the hard way

### Key Brand Lines
- *"Every artist has a crate."*
- *"Stop streaming. Start stanning."*
- *"The culture finally has a home."*
- *"Dig deeper."*

---

## Blog / Content Strategy

Posts live as individual HTML files (or later a static site generator if the blog grows). Planned content pillars:

1. **Stan Culture** — history and evolution of fan communities
2. **Platform Build Log** — transparent dev/product updates on onStanBox
3. **Artist Spotlights** — deep dives using the 122k+ artist database
4. **Music History** — essays on how fan relationships shaped careers

Blog post file naming: `blog/YYYY-MM-slug.html`

---

## Common Tasks

### Add a new blog post
Create `blog/YYYY-MM-your-slug.html` using the same design tokens and typography as `index.html`. Include a back link to `/#blog`.

### Add a new redirect to onStanBox
Append a line to `_redirects` (at repo root):
```
/new-path    https://onStanBox.com/destination    301
```

### Update hero copy
Edit the `.hero-content` block in `index.html`. Keep the eyebrow, headline, and sub structure intact.

### Add a feature card
Copy an existing `.feature-card` div in the `#what` section. Increment the `feature-num`. Keep the reveal class.

---

## Deployment

- **Push to GitHub** → Netlify auto-deploys on merge to `main`
- **Build command:** none
- **Publish directory:** `.`
- **Environment variables:** none required

### DNS (Namecheap → Netlify)
Nameservers set to Netlify's custom DNS in Namecheap dashboard. SSL provisioned via Let's Encrypt through Netlify.

---

## What NOT to Do

- Don't add a JS framework — keep it vanilla HTML/CSS/JS
- Don't add a `/*` wildcard redirect (kills the site)
- Don't use Inter, Roboto, or system fonts
- Don't use purple gradients or rounded SaaS card styles
- Don't reference internal onStanBox platform code (separate repo)
- Don't add analytics scripts without confirming the provider first
