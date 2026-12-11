# POIDH: Proof Hunter

A mobile-first browser arcade game inspired by POIDH. Collect 8 camera-proof tokens, avoid glitch hazards, and complete the bounty before losing all three hearts.

## Play locally
Open `index.html` in a modern browser. No build tools, dependencies, backend, or external assets are required.

## Controls
- Mobile: use the ◀ and ▶ buttons to move; ▲ JUMP to jump.
- Desktop: A/D or arrow keys to move; Space, W, or ↑ to jump.

## Deploy with GitHub Pages
1. Create a public GitHub repository (for example, `poidh-proof-hunter`).
2. Upload `index.html`, `og-image.png`, `README.md`, and `LICENSE` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Your URL will look like `https://YOUR-USERNAME.github.io/poidh-proof-hunter/`.

## Bounty link
The footer currently links to POIDH's public site and docs. Replace or add the exact POIDH bounty URL in `index.html` once you have the bounty page link.

## Open Graph
`og-image.png` is a 1200×630 social preview. The page metadata points to it. After deployment, confirm the image URL is publicly accessible and use the full absolute URL in `og:image` if your hosting setup requires it.

## License
MIT. See `LICENSE`.
