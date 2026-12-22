# Leicester Atlas

A Christmas travel guide to Leicester: sights, food, shops, festive spots and a map.
It's a single static page (`index.html`) with no build step.

## Put it on GitHub Pages

1. Create a new repo, e.g. `leicester-atlas`, and add `index.html` and this README.
2. In the repo go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://<your-username>.github.io/leicester-atlas/`.

Or with the command line:

```bash
git init && git add . && git commit -m "Leicester Atlas"
gh repo create leicester-atlas --public --source=. --push
gh api -X POST repos/{owner}/leicester-atlas/pages -f "source[branch]=main" -f "source[path]=/"
```

## Photos

Card photos are linked from Wikimedia Commons (free licences) and credited on each card.
If a photo can't load, the card falls back to its drawing, so nothing looks broken.
To swap a photo, edit the `PHOTOS` list in `index.html`: the key is the place id, `f` is the
exact Commons file name, and `by` is the credit.

## Editing places

All places are in the `ITEMS` array in `index.html` (name, area, summary, facts, tip, tags,
map position `x`/`y` from 0 to 100, and a source link). Chinese card and detail content is in `ZH`;
Xiaohongshu recommendations use the optional `red` link on each place.

Information checked on 22 December 2026; check opening hours before you go.
