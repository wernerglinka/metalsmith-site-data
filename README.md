# metalsmith-site-data

[![metalsmith:plugin][metalsmith-badge]][metalsmith-url]
[![npm: version][npm-badge]][npm-url]
[![license: MIT][license-badge]][license-url]
[![test coverage][coverage-badge]][coverage-url]
[![ESM][modules-badge]][npm-url]

> This Metalsmith plugin is under active development. The API is stable, but breaking changes may occur before reaching 1.0.0.

> Emit read-only build artifacts (pages.json and site-data.json) that an in-situ admin editor consumes: a snapshot of page frontmatter, and the site's data namespace plus collection membership.

Emit read-only build artifacts that an in-situ admin editor fetches to browse and author a structured-content site. Two plugins, exported separately because they belong at different points in the build:

- **`pagesArtifact()`** → `assets/pages.json`: every page's source frontmatter, so the editor can list and open existing pages.
- **`dataArtifact()`** → `assets/site-data.json`: the `metadata.data` namespace plus collection membership, so sections that consume data files or collections can be authored and previewed against the site's real data.

The editor fetches both statically; there is no server component.

## Installation

```bash
npm install metalsmith-site-data
```

## Usage

```js
import Metalsmith from 'metalsmith';
import drafts from '@metalsmith/drafts';
import collections from '@metalsmith/collections';
import permalinks from '@metalsmith/permalinks';
import { pagesArtifact, dataArtifact } from 'metalsmith-site-data';

Metalsmith(import.meta.dirname)
  .use(drafts())
  .use(pagesArtifact())            // before collections/permalinks
  .use(collections({ blog: { pattern: 'blog/*.md' } }))
  .use(dataArtifact())             // after collections, before permalinks
  .use(permalinks())
  .build((err) => {
    if (err) throw err;
  });
```

### Placement matters

The two artifacts snapshot different stages of the build, so they go in different places:

- **`pagesArtifact()`** must run **after `drafts()`** (so `draft: true` pages are excluded) and **before `collections()` / `permalinks()` / `layouts()`**, so the snapshot is the clean authored frontmatter (no injected collection or card data) and the file keys are the source `.md` paths the editor writes back to.
- **`dataArtifact()`** must run **after `collections()`** (so collection membership is populated) and **before `permalinks()`** (so the member keys are still the source `.md` paths, matching `pages.json`).

`dataArtifact()` reads `metalsmith.metadata().data`; populate it however your site already does (an inline loader, `@metalsmith/metadata`, etc.) before this plugin runs.

## Options

Both plugins take a single `dest` option, the output path within the build. It must be a relative path that stays inside the build directory; an absolute path or one containing `..` throws when the plugin is created.

| Plugin | Option | Default |
|--------|--------|---------|
| `pagesArtifact` | `dest` | `'assets/pages.json'` |
| `dataArtifact` | `dest` | `'assets/site-data.json'` |

## Artifact shapes

`pages.json` — a map of source path to authored frontmatter and body:

```json
{
  "blog/hello.md": {
    "frontmatter": { "layout": "pages/sections.njk", "sections": [ ... ] },
    "content": ""
  }
}
```

`site-data.json` — the data namespace verbatim, plus each collection mapped to its ordered member source paths (the same keys as `pages.json`, so a consumer joins to it rather than duplicating entries):

```json
{
  "data": { "author": [ { "name": "Ada Lovelace" } ], "site": { "title": "..." } },
  "collections": { "blog": [ "blog/hello.md", "blog/world.md" ] }
}
```

The pure builder functions (`buildPagesArtifact(files)` and `buildDataArtifact(files, metadata)`) are also exported, for testing or custom wiring.

## Test Coverage

Tests run on Node's native test runner against `src/`. The coverage badge at the top is updated by CI on every push to `main`.

```bash
npm test            # run the tests
npm run coverage    # run them with coverage; writes coverage/lcov.info
```

## Debug

The two plugins produce no debug output. Each does one thing, and a failure (frontmatter or data that cannot be serialized to JSON) is passed to Metalsmith as a build error.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT © [Werner Glinka](https://github.com/wernerglinka)

[metalsmith-badge]: https://img.shields.io/badge/metalsmith-plugin-green.svg?longCache=true
[metalsmith-url]: https://metalsmith.io
[npm-badge]: https://img.shields.io/npm/v/metalsmith-site-data.svg
[npm-url]: https://www.npmjs.com/package/metalsmith-site-data
[license-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[license-url]: LICENSE
[coverage-badge]: https://img.shields.io/badge/test%20coverage-97%25-brightgreen
[coverage-url]: https://github.com/wernerglinka/metalsmith-site-data/actions/workflows/test.yml
[modules-badge]: https://img.shields.io/badge/module-ESM-blue
