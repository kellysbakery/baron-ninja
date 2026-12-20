# Best Day Ever Comics

## Adding a comic

Copy a comic JSON file into `src/comics/YYYY/` and update its fields. Use a
lowercase image filename in `src/images/comics/full/` and a matching WebP
thumbnail in `src/images/comics/thumb/`.

Keep the children anonymous. Never use their real names or internal IDs in
titles, descriptions, summaries, alt text, dialogue, or public labels.

| Internal ID | Family relationship |
| --- | --- |
| `kid-1` | oldest granddaughter |
| `kid-2` | grandson |
| `kid-3` | youngest granddaughter |

Introduce each child in context, then use pronouns or sibling relationships
when clear. For example, “Grandma watches her grandson share a book with his
little sister.” Write alt text that describes the action and preserves the joke.
The site reuses descriptions and alt text in search and social metadata.

Keep IDs in `characters`, applicable `tags`, and the `matchAny` list in
`src/_data/characters.json`. Character pages display the cast entry’s `name`
and group the children under “The Grandchildren.”

Run `npm ci` to install dependencies. Run `npm run validate:comics` to check
assets and public text across all years. Extend the public field lists in
`scripts/validate-comic-assets.mjs` when adding new prose fields.
`npm run build` runs validation before generating `_site/`. Review the comic,
its metadata, and its archive entries before publishing.
