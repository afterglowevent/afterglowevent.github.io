# Afterglow Events

Static site for GitHub Pages. Upload everything in this folder to a repo named
`<your-github-username>.github.io` (or any repo with Pages turned on, serving from the root).

## Swapping in real content
- Hero photo: replace `images/afterglow-hero.jpg` (wide 3:1, about 2400 x 800).
- Logo: replace `images/afterglow-logo-360.png` and `images/afterglow-logo-128.png`.
- Tracks: in `index.html`, each track card has a title, artwork (`images/cf-track-N.jpg`, `images/verve-track-N.jpg`),
  an empty `<div class="x-embed">` for a SoundCloud/Bandcamp/YouTube embed, and Listen/Buy buttons whose `href="#listen"`
  you replace with real links. Copy a whole `<article class="x-track">` block to add more tracks.
- Photos: replace `images/photo-1.jpg` to `photo-6.jpg` (portrait 4:5 works best). Copy a `<figure>` line to add more.
