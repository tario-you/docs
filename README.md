# Ink docs

This repo hosts the Ink macOS app docs. It explains how to install the notarized app, grant Accessibility + Screen Recording, use overlays, and manage policies that drive the bundled GLiNER helper.

- Install: [Ink-0.0.1.dmg](https://ink-simple-storage-s3.s3.us-west-2.amazonaws.com/Ink-0.0.1.dmg)
- Read: `index.mdx` (overview), `quickstart.mdx` (install), `development.mdx` (overlays/usage), `policies.mdx` (policy selection/custom labels)
- Branding: see `docs.json`, `/logo`, and `favicon.svg`

## Preview locally

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000` to preview. Push to `main` to deploy (via the Mintlify GitHub app).
