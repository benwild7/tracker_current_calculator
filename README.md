# Tracker current calculator

A single-page calculator that estimates the average transmit current of a Bluetooth® tracker on Hubble's Satellite Network, with and without a satellite downlink beacon.

- `public/index.html`: the whole page (HTML, CSS and JavaScript, no build step)
- `wrangler.jsonc`: tells Cloudflare Workers to serve `public/` as static assets

Deployed by Cloudflare Workers Builds on every push to `main`, behind Cloudflare Access (approved emails only).
