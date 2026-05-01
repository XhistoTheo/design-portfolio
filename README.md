# Design Portfolio - 5 Premium Landing Pages

A collection of five production-ready landing pages across five industries, bundled into a portfolio showcase.

## Projects

| # | Name | Industry | Style |
|---|------|----------|-------|
| 01 | Flowmind | SaaS / AI Tool | Dark, acid green, dashboard UI |
| 02 | Aurum Estates | Luxury Real Estate | Cream, gold, editorial serif |
| 03 | Ironform | Fitness Brand | Black, bold red, Bebas Neue |
| 04 | Velo | Fintech App | Light, electric blue, phone mockup |
| 05 | OKRA Studio | Creative Agency | Parchment, lime green, custom cursor |

## File Structure

```
portfolio/
  index.html          <- Main portfolio gallery page
  vercel.json         <- Vercel deployment config
  README.md           <- This file
  projects/
    01-saas-flowmind.html
    02-realestate-aurum.html
    03-fitness-ironform.html
    04-fintech-velo.html
    05-agency-okra.html
```

---

## Deploy to Vercel (Free, Recommended)

### Option A - GitHub + Vercel (Best for long-term)

1. **Create a GitHub repo**
   - Go to github.com and create a new repository (e.g. `design-portfolio`)
   - Keep it public (required for free Vercel)

2. **Push your files**
   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio deploy"
   git remote add origin https://github.com/YOUR_USERNAME/design-portfolio.git
   git push -u origin main
   ```

3. **Deploy on Vercel**
   - Go to vercel.com and sign up with your GitHub account
   - Click "Add New Project"
   - Import your `design-portfolio` repo
   - Framework preset: **Other** (it's plain HTML)
   - Root directory: leave as `/`
   - Click **Deploy**

4. **Done.** Vercel gives you a URL like `design-portfolio.vercel.app`
   - Every time you push to GitHub, it auto-deploys

### Option B - Vercel CLI (Quick, no GitHub needed)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy from the portfolio folder:
   ```bash
   cd portfolio
   vercel
   ```

3. Follow the prompts. It will give you a live URL in about 30 seconds.

### Option C - Netlify Drop (Fastest, no account needed)

1. Go to **app.netlify.com/drop**
2. Drag the entire `portfolio/` folder into the drop zone
3. Get a live URL immediately

---

## Customization

### Update your contact email
In `index.html`, replace `hello@example.com` with your real email (appears in the nav and bottom CTA).

### Update the GitHub link
In `index.html`, replace `https://github.com` with your actual GitHub profile URL.

### Add your name / branding
In `index.html`, update the `.nav-logo` text and the bottom CTA copy.

### Update the page title + meta description
In `index.html` `<head>`, update the `<title>` and `<meta name="description">` tags for better SEO.

---

## Tech Stack

- Pure HTML5 + CSS3 (no frameworks)
- Vanilla JavaScript (filter + modal only)
- Google Fonts (loaded via CDN)
- Unsplash images (loaded via CDN, no download needed)
- Zero build step - just static files

## Browser Support

Tested and working in Chrome, Firefox, Safari, and Edge (latest versions).
