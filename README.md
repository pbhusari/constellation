# constellation

**Live:** [constellation-orpin.vercel.app](https://constellation-orpin.vercel.app)

![Screenshot of the constellation map, showing HN stories as colored dots grouped by topic](./screenshot.png)

A 2D map of the current Hacker News front page. Each dot is a story from the top ~90 on HN, positioned by a real sentence embedding of its title (`all-mpnet-base-v2`, 768 dims) reduced to two dimensions with t-SNE, so stories with similar meaning end up near each other regardless of shared words. Dot size is HN points; color is a topic area assigned by hand across eight categories.

It's a static snapshot, not a live feed: the data was pulled once via the public Algolia and Firebase HN APIs and baked into the page. Re-run the pipeline to refresh it.

## Running it

It's a single static `index.html` with no build step and no external JS dependencies (Google Fonts is the only remote asset). Open it directly or serve the directory:

```bash
python3 -m http.server 8000
```

## Regenerating the data

The embedding and layout were computed offline with `sentence-transformers` and `scikit-learn` (not included here) against titles fetched from `hacker-news.firebaseio.com/v0/topstories.json`. The resulting `{x, y, category, ...}` array is inlined directly in `index.html` as `const DATA`.
