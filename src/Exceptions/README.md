# Exceptions

Every error extends `TranslatorException`: one `catch` is enough.

```
TranslatorException                     extends RuntimeException
├── InvalidConfigurationException       bad locale, empty path, bad option
├── TranslationFileException            missing, damaged or unsafe file
├── InvalidAiResponseException          the AI answered something unusable, twice
└── ProviderException                   the request failed ($statusCode, $retryAfter)
    └── ResponseTruncatedException      the answer is cut and cannot be split more
```

```php
try {
    $translator->translate('pages/about');
} catch (ResponseTruncatedException $e) {
    // raise maxTokens
} catch (ProviderException $e) {
    $e->statusCode;        // 401, 429, 500... or null for a network error
} catch (TranslatorException $e) {
    $logger->error($e->getMessage());
}
```

Catch `ResponseTruncatedException` **before** `ProviderException`, its parent.

| Advice | Why |
|---|---|
| Do not show the message to visitors | It can hold a file path or 300 characters of the API answer |
| Create them with the named constructors | Same message everywhere |

Depends on nothing in the library.
