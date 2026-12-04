# Dua-e-Zahra — portfolio site

A static single-page site: `index.html` plus `media/`. There's no build step.

## Live site

https://duaezahraa.github.io/ is hosted on GitHub Pages from the `duaezahraa/duaezahraa.github.io` repository (branch `main`).

To update it: edit the files, then in GitHub Desktop write a short summary, click **Commit to main** and then **Push origin**. The live site updates in 1 to 2 minutes.

Custom domain later: Repository → Settings → Pages → Custom domain, then follow GitHub's DNS steps. After that, change `duaezahraa.github.io` in `index.html`, `robots.txt` and `sitemap.xml` to the new domain.

## Adding work

- Images: export them as WebP (`cwebp -q 80 in.jpg -o media/name.webp`), at about 600×750 for 4:5 posts.
- Vertical clips: `ffmpeg -i in.mp4 -an -vf scale=360:-2 -c:v libx264 -crf 30 -movflags +faststart media/name.mp4`, plus a poster frame.
- Copy an existing `<figure class="phone">` or `.case` block and change the text.
