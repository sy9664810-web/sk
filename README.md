# Sunita Kumari — Portfolio Website

A single-page academic portfolio built from your CV: fingerprint/forensic theme,
soft pastel colors (lavender, sage, blush), and a hand-drawn fingerprint animation
in the hero section.

## Files

- `index.html` — the entire site (HTML + CSS + JS in one file, nothing else to install)

## How to put this on GitHub Pages

1. **Create a repository**
   - Go to [github.com/new](https://github.com/new)
   - Name it anything, e.g. `sunita-portfolio` (or `yourusername.github.io` if you
     want it at the root of your GitHub domain)
   - Keep it **Public**, then click **Create repository**

2. **Upload the file**
   - On the new repo's page, click **Add file → Upload files**
   - Drag in `index.html` from this folder
   - Click **Commit changes**

3. **Turn on Pages**
   - Go to the repo's **Settings → Pages**
   - Under "Build and deployment", set **Source** to `Deploy from a branch`
   - Set **Branch** to `main` and folder to `/ (root)`, then **Save**

4. **Visit your site**
   - After a minute or two, GitHub will show a link like:
     `https://yourusername.github.io/sunita-portfolio/`
   - That's your live site.

## Editing later

Everything — text, colors, layout — lives inside `index.html`. To change:
- **Colors**: edit the `:root { ... }` variables near the top of the `<style>` block
- **Text**: edit directly inside the matching `<section>` in the HTML body
- **Contact links**: update the `mailto:`, `tel:`, and address in the footer

No build step, no dependencies — just edit and re-upload the file to GitHub.
