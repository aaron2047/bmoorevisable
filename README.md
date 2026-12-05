# Bmoore Visible — 1001 Poplar St

Concept site for the 1001 Poplar St sustainable community hub and architectural facelift (bmoore visible project).

Static build migrated from `ecospace-architect.vibepreview.app`. No build step is needed: deploy the repo root as-is.

- `index.html`: pre-rendered page
- `assets/`: compiled styles and scripts (React and TanStack Router; hydrates on load)
- `media/`: concept renders and Google Earth baseline images, served from the repo

Deploy: Netlify (uses `netlify.toml`, publish dir `.`) or GitHub Pages at `https://aaron2047.github.io/bmoorevisible/` (from the `main` branch root; `.nojekyll` included). Asset paths are relative and the router detects the `/bmoorevisible` (or old `/bmoorevisable`) base path automatically, so the same files work at a domain root or under the Pages subpath.

Note: the social preview meta tags (`og:image`, `twitter:image`) still point to the original CDN image, because they need an absolute URL. Update them once the site has its own domain.

## Brand

Primary logo: **Aperture V** (`media/brand/bmoore-mark.svg`), two roof planes opening toward a sun over a ground line. Colors: emerald `#34d399` and solar amber `#fbbf24`, on near-black `#171717`. It is also used as the favicon. Alternate concepts are in `media/brand/concept-*.svg`.
