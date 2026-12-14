# CI/CD Demo — GitHub Actions 🚀

A minimal Node.js app with a GitHub Actions pipeline — built to practise the
CI side of DevOps: every push to `main` automatically checks out the code,
installs dependencies, builds, and runs tests.

> **CI checks first, CD delivers after.** This repo is the "CI checks" half,
> done hands-on.

## The app

A tiny Express server that answers `Hello CI/CD!`:

```js
const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hello CI/CD!'));
app.listen(3000, () => console.log('Server running'));
```

Run it locally:

```bash
npm install
npm start        # http://localhost:3000
```

## The pipeline

[`.github/workflows/cicd.yml`](.github/workflows/cicd.yml) runs on every push
to `main`:

| Step | What it does |
|---|---|
| Checkout | `actions/checkout@v3` — pulls the code |
| Setup Node.js | `actions/setup-node@v3` — Node 16 |
| Install | `npm install` |
| Build | `npm run build` (skips gracefully if absent) |
| Test | `npm test` |

```yaml
name: Node.js CI/CD
on:
  push:
    branches: [ main ]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '16'
    - run: npm install
    - run: npm run build || echo "No build step"
    - run: npm test
```

## What I learned

- A workflow is just YAML: **trigger → jobs → steps**.
- CI catches broken code before it reaches anyone — the same reason banks
  gate deployments behind checks and approvals.
- Small pipelines first: install → build → test is the skeleton every bigger
  pipeline grows from.

## Roadmap for this repo

- [ ] Real tests (replace the placeholder `npm test`)
- [ ] Dockerize the app and build the image in CI
- [ ] Push the image to a registry (GHCR)
- [ ] Deploy step — the CD half (GitHub Pages / Cloudflare / a VM)
- [ ] Status badge in this README

## About me

Win Paing Soe — Linux System Administrator with 4+ years in core banking
(Temenos T24, Oracle) and cloud infrastructure, now building toward
Cloud / DevOps / SRE in Japan 🇯🇵

- Portfolio: https://winpaing.github.io
- LinkedIn: https://www.linkedin.com/in/win-paing-soe-b53183100
