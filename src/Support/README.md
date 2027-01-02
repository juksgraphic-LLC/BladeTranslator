# Support

The workers of `PageTranslator`, and the page catalog for an admin screen.

| Class | Job |
|---|---|
| `PromptBuilder` | Writes the instructions: extraction (key names, what to ignore) and translation |
| `ResponseParser` | Takes the JSON out of the answer; ignores `<think>` blocks and Markdown fences |
| `TranslationValidator` | Same keys in and out, then checks the placeholders |
| `PlaceholderValidator` | Finds `:name`, `{name}`, `%s`, `%1$s` and `{{ $x }}` in a text |
| `SlugResolver` | Blade path → slug |
| `SlugCatalog` | Lists, reads and edits the pages |

## Key names

The prompt asks for `{section}.{element}`: `hero.title`, `faq.items.free_trial.question`. Existing keys are sent with the file so
the AI uses them again. This is an instruction, not a check: read the result of a first extraction.

Extraction is **not validated** like a translation: look at the variables (`:name`) in the source file.

## SlugResolver

1. The path starts with `viewsPath`: the rest is the slug.
2. Else, what follows the first `/views/`.
3. Else a relative path is used as it is, and an absolute path is refused.

`.blade.php` and `.php` are removed. Give `viewsPath`, so a second `views` folder in the path changes nothing.

## SlugCatalog

Made for an admin page where people correct the texts.

```php
$catalog = new SlugCatalog($config, $store, labels: ['pages/home' => 'Home page']);

$catalog->overview()['pages/home']['en'];     // ['exists' => true, 'keys' => 40, 'missing' => 2]
$catalog->save('pages/home', 'en', ['hero.title' => 'Welcome']);
```

| Method | What it does |
|---|---|
| `slugsFor($locale)`, `all()`, `allSlugs()` | Pages of a locale, by locale, of every locale |
| `missingFor($locale)` | Pages of the source with no file in this locale |
| `overview()` | For each page and locale: `exists`, `keys`, `missing` |
| `load($slug, $locale)` | Texts of a page, `[]` when missing |
| `save($slug, $locale, $values)` | Overwrites the given keys. Keys unknown in the source are ignored |
| `replace($slug, $locale, $data)` | Replaces the **whole** file, without that check |
| `label($slug)`, `group($slug)`, `labeled()` | Readable name and group |
| `has($slug)`, `locales()`, `sourceLocale()` | |
| `refresh()` | Call it after `generate()` or `translate()`: the lists are kept in memory |

- `$groups` (prefix → name) and `$hiddenSegments` replace the default groups and hidden parts of labels.
- Check `has()` and the locale before you use values from a form.
- It needs a `JsonFileStore`, not any `StoreInterface`, because it reads the folder.

Depends on `Contracts`, `Dto`, `Exceptions`; `SlugCatalog` also on `Storage`.
