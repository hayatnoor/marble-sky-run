# Marble sky run

A 3D rolling-ball obstacle course for phones, with 20 levels: 10 straight and 10 winding. Tilt to roll and steer the marble; drag or use the arrow keys where there is no motion sensor.

The whole game is `index.html`, with no build step. Three.js loads from a CDN. Levels are lists of obstacle pieces in the `LEVELS` array.

## Run it locally

    python3 -m http.server

Then open http://localhost:8000. Phones only share the motion sensor over HTTPS, so test tilt on the deployed site.

## Deployment

GitHub Pages publishes the `main` branch, so every push to `main` updates https://hayatnoor.github.io/marble-sky-run/. This relies on **Settings > Pages > Source** being **Deploy from a branch**, with `main` and `/ (root)`. The `.nojekyll` file makes Pages serve the files as they are.
