# Afarbound

Afarbound is a travel discovery guide for the United Kingdom, Netherlands, France, Switzerland, Belgium, Germany, Italy, and Japan. It brings together destination ideas, local dishes, and hotel links in an interactive single-page site.

## Run locally

Open `outputs/index.html` in a browser, or serve the `outputs` folder with a local static web server.

## Deploy

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the contents of `outputs/` to GitHub Pages whenever a commit is pushed to `main` or `master`. After enabling GitHub Pages with **GitHub Actions** as the build and deployment source in repository settings, each successful deployment publishes the site.
