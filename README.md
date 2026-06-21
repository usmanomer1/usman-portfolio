# usman-portfolio

A single-page personal site for Muhammad Usman Omer. Pure static HTML/CSS — no build step.

## Files
- `index.html` — the whole site (embedded CSS + a little JS)
- `UsmanOmer_Resume.pdf` — linked from the "Résumé" button

## Preview locally
Just open `index.html` in a browser, or:

```bash
npx serve .
```

## Deploy to Vercel
No framework, no build. Either:

**Option A — CLI**
```bash
npm i -g vercel
cd usman-portfolio
vercel        # accept defaults; framework preset: "Other"
vercel --prod
```

**Option B — Dashboard**
1. Push this folder to a GitHub repo.
2. Import it at vercel.com → **Framework Preset: Other**, leave build/output empty.
3. Deploy. Add a custom domain in Project → Settings → Domains if you want.

## Updating
Edit the project rows in `index.html` (the `.proj` blocks) and re-deploy.
Refresh the résumé by copying a new `UsmanOmer_Resume.pdf` over the existing one.
