# Locale Seat Reservation

A lightweight, single-page seat reservation demo. It runs as a static site and
does not require a server or build step.

## Run locally

Open `index.html` in a browser.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the site whenever changes
are pushed to the `main` branch. In the repository settings, set **Pages →
Build and deployment → Source** to **GitHub Actions**.

The app stores reservations, layout settings, and theme preferences in the
current browser's `localStorage`. Data is not shared across visitors or devices.
The admin controls are a demo feature and are not password-protected.
