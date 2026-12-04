# Dua-e-Zahra — portfolio site

A static single-page site: `index.html` plus `media/`. There's no build step.

## Go live (pick one)

**Netlify (easiest):** sign in at app.netlify.com, open "Add new site → Deploy manually", and drag this `site` folder onto the page.

**Vercel:** install the CLI (`npm i -g vercel`), then run `vercel` inside this folder and accept the defaults.

## After it's live (once you know the address)

1. In `index.html`, change `og:image` to the full address, e.g. `https://duaezahra.com/og-image.jpg`. LinkedIn and WhatsApp previews need the full URL.
2. Add `<link rel="canonical" href="https://YOUR-ADDRESS/">` and `<meta property="og:url" ...>` next to it.
3. Custom domain: in Netlify or Vercel, open Domains, add the domain, and follow the DNS steps.

## Adding work

- Images: export them as WebP (`cwebp -q 80 in.jpg -o media/name.webp`), at about 600×750 for 4:5 posts.
- Vertical clips: `ffmpeg -i in.mp4 -an -vf scale=360:-2 -c:v libx264 -crf 30 -movflags +faststart media/name.mp4`, plus a poster frame.
- Copy an existing `<figure class="phone">` or `.case` block and change the text.
