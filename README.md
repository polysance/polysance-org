# Polysance

The main website for the Polysance effort is a static site in [`docs/`](docs/). It uses plain HTML and CSS and does not require Jekyll or a build step.

To preview it locally, run `python3 -m http.server --directory docs 8000` and open <http://localhost:8000/>.

To publish on GitHub Pages, push the site files to GitHub, then in the repository's **Settings → Pages**, select **Deploy from a branch**, choose the branch to publish (for example, `main`) and select the `/docs` folder. Save the settings. GitHub will display the site URL when it is available. The `docs/.nojekyll` file tells GitHub Pages to serve the files without Jekyll. Oh, yeah.
