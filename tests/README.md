# tests

Tests are written with [Pest](https://pestphp.com). No real AI call, no key needed.

```bash
composer test
vendor/bin/pest --filter=SlugCatalog
composer format
vendor/bin/deptrac analyse --config-file=deptrac.php    # dependency rules
```

| File | What it checks |
|---|---|
| `ArchTest.php` | No `dd`, `dump` or `ray` left in the code |
| `Unit/PageTranslatorTest.php` | Extraction, truncated batch cut in two, correction of a wrong answer |
| `Unit/TranslationLoaderTest.php` | Placeholders, fallback locales, damaged file |
| `Unit/JsonFileStoreTest.php` | Read, write, merge, unsafe slugs |
| `Unit/SlugCatalogTest.php` | Lists, overview, save, labels, groups |

## Rules

- Use `FakeProvider` for the AI and a temporary folder for the files, deleted in `afterEach()`.
- To test retries, give a Guzzle `MockHandler` client and `retryBaseDelayMs: 0` to the provider.

## Not tested

The HTTP providers, `SlugResolver`, `ResponseParser` and `PlaceholderValidator` have no test file of their own.
The bug described in [`Providers`](../src/Providers/README.md) lives there.
