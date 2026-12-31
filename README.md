# Marble sky run

A 3D rolling-ball obstacle course for phones. Tilt to roll and steer the marble; drag or use the arrow keys where there is no motion sensor.

The whole game is `site/index.html`, with no build step. Three.js loads from a CDN.

## Run it locally

    python3 -m http.server --directory site

Then open http://localhost:8000. Phones only share the motion sensor over HTTPS, so test tilt on the deployed site.

## Deployment

Every push to `main` publishes the `site` folder to GitHub Pages through `.github/workflows/deploy.yml`. This needs **Settings > Pages > Source** set to **GitHub Actions** once.
