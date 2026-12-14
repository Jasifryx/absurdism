# The Absurd Show

A game-show style page for the Theatre of the Absurd class activity ("Imagine Sisyphus Happy"), Drama 30.

## Controls

- **→ / Space**: next screen (Space also spins the wheel)
- **←**: back
- **F**: fullscreen
- **M**: sound on/off

## Deploy

This is a static site served by a Cloudflare Worker (`wrangler.jsonc` points at `./public`).
Connect this repo in Cloudflare: **Workers & Pages → Create → Import a repository**. Every push to `main` redeploys.
