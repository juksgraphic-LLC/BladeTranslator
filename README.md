# BladeTranslator

[![Latest Version on Packagist](https://img.shields.io/packagist/v/juksgraphic/bladetranslator.svg?style=flat-square)](https://packagist.org/packages/juksgraphic/bladetranslator)
[![GitHub Tests Action Status](https://img.shields.io/github/actions/workflow/status/juksgraphic/bladetranslator/run-tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/juksgraphic/bladetranslator/actions?query=workflow%3Arun-tests+branch%3Amain)
[![Total Downloads](https://img.shields.io/packagist/dt/juksgraphic/bladetranslator.svg?style=flat-square)](https://packagist.org/packages/juksgraphic/bladetranslator)
[![License](https://img.shields.io/packagist/l/juksgraphic/bladetranslator.svg?style=flat-square)](LICENSE.md)

**BladeTranslator** is an AI-powered PHP/Laravel package designed to automate the extraction, translation, and management of language files directly from your Blade views.

It automatically sanitizes unneeded HTML/SVG markup, extracts translatable text, manages batch splitting during AI response truncation, self-corrects invalid AI responses, and securely stores translations in JSON format.

---

## Features

- 🧹 **Smart Blade Extraction**: Removes comments, `<svg>` tags, and unnecessary HTML noise before sending payloads to the AI.
- 🤖 **AI-Driven Translation**: Flexible integration with feedback loops for self-correction when keys or placeholders are mismatched.
- 📦 **Dynamic Batch Splitting**: Automatically splits batches into smaller chunks if the AI response gets truncated (`finish_reason: length`).
- 🔒 **Secure JSON Storage**: Prevents path traversal attempts and supports optional alphabetical key sorting.
- 🌐 **Robust Translation Loader**: Full support for dynamic placeholders (`:name` and `{name}`) and intelligent locale fallback chains.

---

## Requirements

- **PHP**: `^8.4`
- **Composer**

---

## Installation

You can install the package via Composer:

```bash
composer require juksgraphic/bladetranslator
```

---

## Quick Start

### 1. Configure

```php
use Juksgraphic\BladeTranslator\Dto\TranslatorConfig;
use Juksgraphic\BladeTranslator\Storage\JsonFileStore;

$config = new TranslatorConfig(
    translationsPath: __DIR__.'/lang',
    sourceLocale: 'fr',
    targetLocales: ['en', 'es'],
    doNotTranslate: ['Juksgraphic'],
    viewsPath: __DIR__.'/views',
);

$store = new JsonFileStore($config);
```

### 2. Extract and translate (a command or an admin action)

```php
use Juksgraphic\BladeTranslator\PageTranslator;
use Juksgraphic\BladeTranslator\Providers\CerebrasProvider;

$translator = PageTranslator::make(new CerebrasProvider($apiKey, $model), $config);

// Blade file -> lang/fr/pages/pages/about.json
$translator->generate(__DIR__.'/views/pages/about.blade.php');

// -> lang/en/... and lang/es/...
$translator->translate('pages/about');
```

`generate()` does **not** change your Blade file: replace the texts yourself, with the keys of the JSON.
Both methods only **add missing keys**. Your manual corrections are never overwritten, and a text changed in the view
keeps its old value until you delete its key from the JSON files.

### 3. Show the texts (on every page, no AI call)

```php
use Juksgraphic\BladeTranslator\TranslationLoader;

$loader = new TranslationLoader(
    store: $store,
    locale: 'en',
    fallbackLocales: ['fr'],
    onError: fn (Throwable $e) => error_log($e->getMessage()),
);

$t = fn (string $key, array $replace = []) => $loader->get('pages/about', $key, $replace);
```

```blade
<h1>{{ $t('hero.title', ['name' => $user->name]) }}</h1>
```

---

## Security

- **Texts are not escaped.** Print them with `{{ }}`. Extraction may keep tags such as `<strong>`: if you print with
  `{!! !!}`, escape the replaced values yourself (`['name' => e($name)]`).
- **Your Blade files are sent to the AI provider**, PHP code and `<script>` included: no secret in a view.
- Read the translations before you publish them: keys and variables are checked, the meaning is not.

---

## Project structure and docs

| Folder | Job |
|---|---|
| [`src`](src/README.md) | `PageTranslator`, `TranslationLoader` and the dependency rule |
| [`src/Contracts`](src/Contracts/README.md) | Interfaces: replace the AI, the storage, the prompts... |
| [`src/Dto`](src/Dto/README.md) | Every option of `TranslatorConfig` and `ProviderOptions` |
| [`src/Providers`](src/Providers/README.md) | AI providers, retries, `FakeProvider` |
| [`src/Storage`](src/Storage/README.md) | JSON files |
| [`src/Support`](src/Support/README.md) | Prompts, validation, `SlugCatalog` for an admin screen |
| [`src/Exceptions`](src/Exceptions/README.md) | Errors |
| [`tests`](tests/README.md) | Tests |

`architecture.docx` is the full guide: how it works, class by class.

---

## Testing

Run the test suite via Pest PHP:

```bash
composer test
```

---

## Changelog

Please see [CHANGELOG.md](CHANGELOG.md) for more information on what has changed recently.

---

## Contributing

Please see [CONTRIBUTING.md](.github/CONTRIBUTING.md) for contribution guidelines.

---

## Security Vulnerabilities

If you discover any security-related issues, please email [contact@juksgraphic.com](mailto:contact@juksgraphic.com) instead of using the public issue tracker.

---

## Credits

- [Kingsley Guillaume](https://github.com/juksgraphic-LLC) — Lead Developer & Creator
- [All Contributors](../../contributors)

---

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
