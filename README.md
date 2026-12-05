# bmoorevisable — 1001 Poplar St

Concept site for the 1001 Poplar St sustainable community hub and architectural facelift (bmoore visible project).

Static build migrated from `ecospace-architect.vibepreview.app`. No build step is needed: deploy the repo root as-is.

- `index.html`: pre-rendered page
- `assets/`: compiled styles and scripts (React and TanStack Router; hydrates on load)
- `media/`: concept renders and Google Earth baseline images, served from the repo

Deploy: Netlify (uses `netlify.toml`, publish dir `.`) or GitHub Pages (from the `main` branch root; `.nojekyll` included).

Note: the social preview meta tags (`og:image`, `twitter:image`) still point to the original CDN image, because they need an absolute URL. Update them once the site has its own domain.
