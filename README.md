# Data Engineering Interview Hub — prep.muditkumar.in

Standalone static site (single self-contained `index.html`). Hosted separately from the portfolio at **https://prep.muditkumar.in**.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The Interview Hub (no build step, no external assets except Google Fonts) |
| `CNAME` | Custom domain for GitHub Pages: `prep.muditkumar.in` |
| `.nojekyll` | Serve files as-is (skip Jekyll processing) |

## Deploy with GitHub Pages

1. Create a new **public** GitHub repo (e.g. `interview-prep`) and push this folder to its `main` branch:
   ```bash
   git init -b main
   git add .
   git commit -m "Data Engineering Interview Hub"
   git remote add origin https://github.com/<your-username>/interview-prep.git
   git push origin main
   ```
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)`.
3. In the same page, set **Custom domain** to `prep.muditkumar.in` (already set by `CNAME`).
4. At your DNS provider for `muditkumar.in`, add:

   | Type  | Name / Host | Value |
   |-------|-------------|-------|
   | CNAME | `prep` | `<your-username>.github.io` |

5. After DNS propagates (minutes to a few hours), tick **Enforce HTTPS** in Settings → Pages.

## Deploy with Vercel

1. Push this folder to a GitHub repo (step 1 above).
2. https://vercel.com/new → **Import** the repo → Framework Preset: **Other**, no build command, output directory: root → **Deploy**.
3. Project → **Settings → Domains** → add `prep.muditkumar.in`.
4. At your DNS provider, add the record Vercel shows (usually `CNAME prep → cname.vercel-dns.com`). If `muditkumar.in` already uses Vercel nameservers, this is automatic.
5. Wait for the domain to show **Valid Configuration**; HTTPS is issued automatically.

The `CNAME` and `.nojekyll` files are only used by GitHub Pages and are ignored by Vercel.

## Updating the hub

Replace `index.html` with the new export, keep lines 7–13 (description, canonical and Open Graph meta tags), commit and push.

The portfolio blog post that introduces the hub is `blog-interview-hub.html` in the portfolio repo; it links here.
