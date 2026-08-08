# Portfolio

Source of my personal portfolio site — a bilingual, single-page site with no framework and no build step.

🔗 **Live:** [boughdiri-oumayma.github.io](https://boughdiri-oumayma.github.io)
🇬🇧 [English](https://boughdiri-oumayma.github.io) · 🇫🇷 [Français](https://boughdiri-oumayma.github.io/fr.html)

---

## Structure

```
.
├── index.html      English version
├── fr.html         French version
└── assets/         photo, CVs, project visuals
```

## Built with

Plain HTML and CSS. No framework, no bundler, no dependencies beyond Google Fonts — the whole site is two static files.

- Responsive down to mobile, with a scroll-synced section rail on desktop
- Lightbox gallery for project visuals (keyboard and click-outside dismissal)
- `prefers-reduced-motion` respected throughout
- Deployed on GitHub Pages from the `main` branch

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

---

**Oumayma Boughdiri** — Full-Stack Software Engineer (Flutter · Java Spring Boot · Angular)
[GitHub](https://github.com/Boughdiri-Oumayma) · [LinkedIn](https://www.linkedin.com/in/oumayma-boughdiri) · oumayma.boughdiri.tn@gmail.com
