# alguea.github.io

Portfolio site. Plain HTML and CSS, no build step.

- `index.html`: the page. Each project is an `<article class="card">`. Add
  `featured` to the class to make a card span the full width.
- `assets/<project>/loop.mp4`: a muted looping clip, H.264, under 1 MB.
  `poster.jpg` is its first frame and shows until the clip loads.
- `assets/og.jpg`: the 1200 × 630 image for link previews.

Preview locally:

```sh
python3 -m http.server 8000
```
