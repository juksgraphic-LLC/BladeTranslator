# src

Source code of `juksgraphic/bladetranslator`. Namespace root: `Juksgraphic\BladeTranslator`.

The library has **two sides** that share the same JSON files:

| Side | Class | When it runs | Calls the AI |
|---|---|---|---|
| Write | `PageTranslator` | Sometimes: a command or an admin button | yes |
| Read | `TranslationLoader` | On every page | **never** |

```
Blade file ─► PageTranslator::generate() ─► lang/fr/pages/{slug}.json
                                                   │
              PageTranslator::translate() ◄────────┘
                        │
                        ▼
              lang/en/pages/{slug}.json ─► TranslationLoader::get() ─► your page
```

## PageTranslator.php

| Method | Returns | What it does |
|---|---|---|
| `make(AiProviderInterface $provider, TranslatorConfig $config)` | `self` | Static. Builds it with `JsonFileStore` and every default part |
| `slugFor(string $bladePath)` | `string` | Slug of a Blade file: `views/pages/about.blade.php` → `pages/about` |
| `generate(string $bladePath)` | `array` | The AI extracts the texts; they are added to the **source** locale |
| `translate(string $slug, string\|array\|null $locales = null)` | `array` | Translates the **missing** keys; `null` = every target locale. Result by locale |

The constructor accepts your own prompt builder, parser, slug resolver and validator.

Rules:

- **Existing keys are never changed**, by `generate()` or by `translate()`: manual corrections are safe.
  The other side of this rule: when a text changes in the Blade file under the same key, the old text stays.
  Delete the key from the JSON files, in every locale, then run both methods again.
- Keys removed from the Blade file stay in the JSON.
- `generate()` sends the whole file in one request (without Blade comments, `<style>` and `<svg>`).
  A file too long for the model throws `ResponseTruncatedException`: split the view or raise `maxTokens`.
- `translate()` works by batches of `batchSize` keys. Each finished batch is saved, so an error loses nothing.
- A truncated batch is cut in two and sent again, down to one key.
- A wrong answer (bad JSON, missing key, changed placeholder) is sent back **once** with the reason, then throws.
- If the source locale has no file, `translate()` starts from the first locale that has one.
- `translate()` accepts a valid locale that is not in the configuration.

## TranslationLoader.php

| Method | Returns | What it does |
|---|---|---|
| `get(string $slug, string $key, array $replace = [], ?string $locale = null)` | `string` | The text, or the **key** when no locale has it |
| `has(string $slug, string $key, ?string $locale = null)` | `bool` | Does one locale of the chain have the key? |
| `all(string $slug, ?string $locale = null)` | `array` | Every text of a page, gaps filled by the fallbacks (for JavaScript) |
| `setLocale(string $locale)`, `locale()` | | Active locale |
| `flush()` | `void` | Forgets the files in memory (long-running process) |

Rules:

- Order: asked locale → `fallbackLocales` (default `['en']`).
- Each file is read once per object.
- A broken file never breaks the page: `$onError` gets the exception and the next locale is tried.
- `:name` and `{name}` are both replaced. An unknown placeholder stays as it is.
- **Nothing is escaped**, not even the replaced values: see the security note of the main README.

## Folders

| Folder | Job |
|---|---|
| [`Contracts/`](Contracts/README.md) | Interfaces of every replaceable part |
| [`Dto/`](Dto/README.md) | Configuration and data objects |
| [`Providers/`](Providers/README.md) | Calls to the AI |
| [`Storage/`](Storage/README.md) | JSON files |
| [`Support/`](Support/README.md) | Prompts, parser, slugs, validation, page catalog |
| [`Exceptions/`](Exceptions/README.md) | All library errors |

## Dependency rule

```
Exceptions ◄─ Dto ◄─ Contracts ◄─ Support ◄─ Providers ◄─ PageTranslator
                         ▲────── Storage ◄──────────────── TranslationLoader
```

`deptrac.php` at the root checks it: `vendor/bin/deptrac analyse --config-file=deptrac.php`.
One exception exists today: `Support\SlugCatalog` uses `Storage\JsonFileStore`, and deptrac reports it (2 violations).
