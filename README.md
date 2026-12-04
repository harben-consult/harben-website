# harben.uk

Static website for Harben Consulting Ltd, deployed by Netlify from the `main` branch.

- No build step: Netlify publishes the repository root as it is.
- `_headers` sets the security headers, including a Content Security Policy that allows no scripts and no inline styles. Keep all styling in `styles.css`.
- Pages: `/` (index.html), `/privacy/`, `/terms/`.
- The privacy notice and terms are approved texts from HB Operations. Change them only from an approved version.
- The repository is public by design: it holds only what harben.uk already publishes.
