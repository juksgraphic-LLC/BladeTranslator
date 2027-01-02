# Storage

`JsonFileStore` keeps one JSON file per page and per locale:

```
{translationsPath}/{locale}/pages/{slug}.json
lang/fr/pages/pages/about.json          slug "pages/about"
```

```json
{
    "hero.title": "Bonjour :name",
    "hero.button": "Commencer"
}
```

The map is flat: key → text. Any other value throws `TranslationFileException`.

## Methods

| Method | What it does |
|---|---|
| `read($slug, $locale)` | Throws when the file is missing or damaged |
| `readIfExists($slug, $locale)` | `[]` when missing, throws when damaged |
| `write($slug, $locale, $data)` | Replaces the whole file |
| `merge($slug, $locale, $incoming, $overwrite = false)` | Adds keys. Existing ones win unless `$overwrite` |
| `exists($slug, $locale)` | |
| `locate($slug)` | First locale that has the page, source first |
| `pathFor($slug, $locale)` | Full path. Not in `StoreInterface` |

`new JsonFileStore($config, sortKeys: true)` sorts the keys: cleaner Git changes, but the page order is lost.

## Safety

- Writing goes to a temporary file, then renames it: a crash never leaves half a file.
- Slugs with `..`, `\`, `:`, a leading `/` or an empty part are refused, and so are bad locales.
- **No lock between processes:** do not translate the same page twice at the same time, the last one wins.

Depends on `Contracts`, `Dto`, `Exceptions`.
