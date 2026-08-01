# spring.aakhalid.com

Landing site for Spring Hosting — a boutique consultancy for fintech architecture, integration, and delivery, run by Ahmad A. Khalid.

Static site built with [Astro](https://astro.build), three themes (Verdant / Dark / Light), deployed via GitHub Actions to a Fedora droplet running Caddy.

## Local dev

```
npm install
npm run dev       # http://localhost:4321
npm run build     # outputs to ./dist
npm run preview
```

## Deploy

Push to `main` → GitHub Actions builds and rsyncs `dist/` to `/var/www/spring.aakhalid.com/` on the droplet. Caddy serves it.
