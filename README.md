# Astro CMS starter kit

A static [Astro](https://astro.build) website that can be edited visually by the CMS admin.
All code and content live in this repository: the admin reads and writes the JSON files in
`content/`, and every publish is a normal Git commit.

- Astro 7, Tailwind CSS v4 and TypeScript, with no UI framework
- Eight blocks: hero, rich text, features, image + text, call to action, FAQ, testimonials, logos
- Per-page SEO files with automatic canonical, Open Graph and JSON-LD output
- `cms:check` and CI catch mistakes before they reach the live site

## Quick start

Needs a current Node.js 22 release or newer.

```bash
npm install
npm run dev
```

| Command | Purpose |
|---|---|
| `npm run dev` | local development |
| `npm run build` | type check, build to `dist/`, verify editor bindings |
| `npm run preview` | serve the build |
| `npm run cms:check` | check the project rules, no build needed |

## Make it yours

Change `cms.config.json`, the files in `content/globals/`, and `public/og-default.png`.

## Deploy

The output in `dist/` is plain HTML and runs on any static host.

- **Netlify, Vercel, Cloudflare Pages:** build command `npm run build`, output `dist`, Node 22.
- **Your own server:** copy `workflows/deploy-ssh.yml` or `workflows/deploy-ftp.yml` to
  `.github/workflows/deploy.yml` and add the secrets listed at the top of that file.

## Learn more

- [`AGENTS.md`](AGENTS.md): rules for developers and coding agents, including how to add a block
- [`CMS.md`](CMS.md): how the site and the CMS work together
