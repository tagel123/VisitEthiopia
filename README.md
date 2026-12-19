# Visit Ethiopia: The Land of Origins Portal

An interactive, mobile-responsive tourist destination portal for six historic Ethiopian sites: Hadar, the Danakil Depression, Kaffa, Adwa, the GERD and Borena's Gadaa system.

Live site: https://tagel123.github.io/VisitEthiopia/

## Features
- Cinematic parallax hero with quick-jump destination bar
- Leaflet map with GPS pins, routes from Addis Ababa and slide-over cards
- Filterable trip explorer (Pan-African History, Human Origins, Extreme Nature, Living Democracy, Coffee & Culture)
- Six illustrated sections with interactive SVG timelines, Black History callouts and visit guides
- Elevation/depth slider, coffee ceremony rounds, GERD hotspots and the 8-year Gadaa cycle wheel
- Visit feasibility drawer and a "My trip" planner saved in the browser

## Deploy to Render
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/tagel123/VisitEthiopia)

The `render.yaml` blueprint creates a free static site that publishes the repo root and redeploys on every push to `main`.

## Run locally
It's a single self-contained `index.html`: open it in a browser, or serve the folder with any static server.

## Add a destination
Append an object to the `DESTINATIONS` array in `index.html` (and optionally an SVG builder in `ILL`).
