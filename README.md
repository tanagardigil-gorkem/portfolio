# Portfolio

Next.js portfolio for [gorkemtanagardigil.com](https://gorkemtanagardigil.com), deployed as a static export on Cloudflare Workers.

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm run preview
```

## Cloudflare Workers (production)

`npm run build` writes a static export to `out/`, which Cloudflare serves as Workers static assets. There is no server code.

| File | Purpose |
|--------|--------|
| `wrangler.jsonc` | Worker name and asset settings |
| `public/_redirects` | Legacy `/log/*` redirects |
| `public/_headers` | Image content types and long-term caching |

```bash
npm run preview   # build and serve locally with the Workers runtime
npm run deploy    # build and deploy
```
