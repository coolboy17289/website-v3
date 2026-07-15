# Lihan — Personal Website

A personal site for **Lihan**, a student developer from Hawke's Bay, New Zealand. Built with hand-written HTML and CSS — no frameworks, no build step, just static files.

> Builder, tinkerer, problem-solver. Software, AI systems, and robots.

## Pages

- **`index.html`** — Home. Welcome screen with a software-launcher grid linking to the tools I use day-to-day.
- **`about.html`** — About. Bio, stats, tech stack, featured projects, timeline, values, and what I'm working on right now.
- **`contact.html`** — Contact. Direct channels, message categories, availability, and FAQ.

## Tech Stack

The site itself is intentionally minimal:

- **HTML5** — semantic markup, one file per page
- **CSS3** — design tokens, custom variables, glassmorphic cards, animations
- **Google Favicon API** — for the software-launcher icons on the home page
- **Vanilla JS** — a few lines per page (dynamic year in footer)

No JS frameworks, no bundler, no Tailwind — just what's in the HTML.

## Project Structure

```
.
├── index.html        # Home page
├── about.html        # About page
├── contact.html      # Contact page
├── styles.css        # Shared styles + page-specific sections
├── gradient.png      # Background asset for the hero
├── navbuttons.css    # Navigation button styles
└── README.md         # This file
```

## Getting Started

It's a fully static site — no dependencies, no install step.

### View it locally

Open `index.html` in your browser, or run a quick local server:

```bash
# Python 3
python3 -m http.server 8000

# Node (if you have npx)
npx serve .
```

Then visit `http://localhost:8000`.

### Deploy

Drop the folder onto any static host — GitHub Pages, Netlify, Vercel, Cloudflare Pages, or just plain S3. There's no build step.

## Featured Projects

The about page highlights three:

- **[LBOS AI](./about.html#)** — a locally hosted AI assistant focused on speed, privacy, and offline use. Custom inference pipeline and a persistent memory layer.
- **[CrisisConnect](./about.html#)** — a disaster-response platform for community emergency reporting and coordination, with live mapping and resource matching.
- **[FTC Team 30841](./about.html#)** — robot design, programming, and strategy for FIRST Tech Challenge. Tied for second at the NZ National Championship.

## Design Notes

- Dark theme with a red/pink primary accent (`#ff6b6b`) and a rainbow-animated tag box
- Glassmorphic cards using `backdrop-filter: blur()` over a gradient background
- Responsive layout with breakpoints at `960px` and `600px`
- Numbered sections (e.g. `/01`, `/02`) for the editorial feel of the about/contact pages
- Subtle hover micro-interactions on every interactive element

## Roadmap

Some ideas floating around:

- [ ] Add a `/projects` page with deeper case studies
- [ ] Wire up the contact form to actually send email (currently mailto only)
- [ ] Add a blog or writing section
- [ ] Improve Lighthouse score (some images could be optimized)
- [ ] Dark/light theme toggle

## Contact

- **Email** — [lihanbadenhorst48@gmail.com](mailto:lihanbadenhorst48@gmail.com)
- **GitHub** — [@coolboy17289](https://github.com/coolboy17289)
- **Instagram** — [@lihanbadenhorst](https://www.instagram.com/lihanbadenhorst/)
- **School** — Taradale High, Hawke's Bay, NZ (Mon–Fri, school hours)

## License

The site content and code for the website itself are free to learn from. For the underlying projects (LBOS AI, CrisisConnect, etc.), see each project's individual repository and license.

---

© Lihan · Built with curiosity.
