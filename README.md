# Student HTML & CSS Website Projects

This repository contains a complete static website with two beginner-friendly student projects:

- `index.html` / `index.css` — project landing page for students
- `portfolio.html` / `portfolio.css` — personal portfolio website template
- `restaurant.html` / `restaurant.css` — fictional restaurant website template

## What was completed

- Personal portfolio website with:
  - homepage, profile section, navigation
  - about section, skills list, progress bars
  - project cards with Learn More buttons
  - contact form
- Restaurant website with:
  - hero banner, logo, CTA button
  - about us section, menu section, gallery, testimonials
  - contact form, address, opening hours, map placeholder
  - responsive design, Flexbox, CSS Grid, hover effects, rounded corners, and shadows

## Local preview

To test locally, run a static server from the repository root:

```powershell
cd "c:\Users\Danny dhe Dspy\data-news-site"
python -m http.server 8000
```

Then open in your browser:

- `http://127.0.0.1:8000/`
- `http://127.0.0.1:8000/portfolio.html`
- `http://127.0.0.1:8000/restaurant.html`

## Deployment

This is a static website, so it can be hosted on any static hosting service such as:

- GitHub Pages
- Netlify
- Vercel
- Render
- Firebase Hosting
- Surge

### Deploy to Render

1. Push this repository to GitHub if it is not already pushed.
2. Open https://dashboard.render.com and create a new **Static Site**.
3. Connect the GitHub repository `Dspy894/data-news-site`.
4. Choose the branch: `data-news-site`.
5. For the publish directory, use `/`.
6. Leave the build command blank for this plain HTML/CSS site.
7. Create the site and let Render deploy it.

A `render.yaml` manifest is included to help Render detect the service configuration automatically.
