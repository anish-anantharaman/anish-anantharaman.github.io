# Anish Anantharaman · Portfolio

My personal portfolio website, showcasing my skills, experience and contact information.

**Live site:** <https://anish-anantharaman.github.io/>

## Tech stack

- HTML, CSS and JavaScript, with no frameworks or build step
- GitHub Pages for hosting, deployed through GitHub Actions

## Run locally

```bash
git clone https://github.com/anish-anantharaman/anish-anantharaman.github.io.git
cd anish-anantharaman.github.io
```

Then open `index.html` in your browser. To use a local server instead, pick any one of these:

- **VS Code:** install the Live Server extension, then click **Go Live**.
- **Node.js:** run `npx serve`, then open the URL it prints.
- **Python:** run `python3 -m http.server 8000`, then open <http://localhost:8000>.

## Project structure

```
├── index.html    # Page content
├── styles.css    # Styling
├── script.js     # Résumé download helper
├── 404.html      # Redirect for old and unknown URLs
├── assets/       # Images, logos and résumé
└── .github/      # Deployment workflow
```

## Deployment

Pushing to `main` deploys the site automatically.

## License

[MIT](LICENSE)
