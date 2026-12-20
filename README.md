# carousel-renderer

Render social carousels from a JSON spec — 1080×1350 slides, eight editorial templates, six palettes, deterministic style rotation, and a PDF bundler for LinkedIn document posts.

No design tool and no AI image generation: each slide is HTML you can edit, rendered in Chromium at exact store sizes.

## Why

Carousels get saved and shared because of the *words and the layout*, not because an image model drew something. This turns a small JSON file into a consistent set of slides you can edit by changing a line of text instead of re-rolling a generation.

It also solves a specific problem: posting the same visual style twice in a row gets noticeably less reach. `--auto` picks a template and palette while avoiding the last few you used, and records its choices in `.style-history.json` so consecutive posts differ.

## Spec

```json
{
  "title": "47 Biopharma × AI Deals Closed in Q3",
  "subtitle": "Q3 2026 · AI deal tracker",
  "chips": ["AI Dealtracker", "Q3 2026"],
  "metrics": [
    {"label": "Total Value", "value": "$2.3B"},
    {"label": "Deals", "value": "47"},
    {"label": "Median Size", "value": "$49M"}
  ],
  "note": "Optional footer line."
}
```

## Usage

```bash
pip install -r requirements.txt
playwright install chromium        # one-time browser download

# The renderer lays out each slide as HTML and screenshots it, so text
# metrics are real CSS rather than hand-placed pixels. It connects to a
# Chrome debug port:
#   CDP_HTTP=http://127.0.0.1:9222   (default)
# Start one with:  chrome --remote-debugging-port=9222
# or let Playwright launch its own: playwright install chromium

# single slide, explicit look
python3 src/creative_post.py --style quote --palette kraft \
        --spec examples/spec.json --out out/slide-01.jpg

# let it choose, avoiding recent combinations
python3 src/creative_post.py --auto --spec examples/spec.json --out out/slide-01.jpg

# bundle slides into a PDF (LinkedIn document post)
python3 src/make_carousel_pdf.py out out/carousel.pdf
```

**Templates:** paper, receipt, comic, sticky, board, quote, split, blueprint
**Palettes:** bone, sage, midnight, kraft, oxblood, lime

The PDF bundler warns on mixed slide sizes and refuses to exceed LinkedIn's 300-page / 100 MB limits rather than producing a file that gets rejected on upload.

## Notes

- Output is 1080×1350 (4:5), which is what Instagram carousels and LinkedIn documents both want.
- Fonts are whatever Pillow can resolve; install a serif you like and point `--font` at it if you want control.
- `.style-history.json` lives next to the script — delete it to reset the rotation.

## Licence

MIT — see `LICENSE`.
