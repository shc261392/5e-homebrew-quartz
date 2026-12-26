# Quartz v4

> “[One] who works with the door open gets all kinds of interruptions, but [they] also occasionally gets clues as to what the world is and what might be important.” — Richard Hamming

Quartz is a set of tools that helps you publish your [digital garden](https://jzhao.xyz/posts/networked-thought) and notes as a website for free.
Quartz v4 features a from-the-ground rewrite focusing on end-user extensibility and ease-of-use.

🔗 Read the documentation and get started: https://quartz.jzhao.xyz/

[Join the Discord Community](https://discord.gg/cRFFHYye7t)

## Checks

GitHub Actions runs one short check (2 minutes at most) on pushes and pull requests to `main`. To run the same thing locally, with Node 22:

```bash
npm ci
npm run check       # types and formatting (fix formatting with: npm run format)
npm test
npx quartz build    # writes the site to public/
```

Nothing is deployed automatically. Preview with `npx quartz build --serve`; to publish, follow [docs/hosting.md](docs/hosting.md).

## Sponsors

<p align="center">
  <a href="https://github.com/sponsors/jackyzha0">
    <img src="https://cdn.jsdelivr.net/gh/jackyzha0/jackyzha0/sponsorkit/sponsors.svg" />
  </a>
</p>
