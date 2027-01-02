# Dto

Read-only objects. They check their values when they are created and never call the AI or the disk.

## TranslatorConfig

| Parameter | Default | What it does |
|---|---|---|
| `translationsPath` | **required** | Root folder of the JSON files |
| `sourceLocale` | `en` | Language of the texts in the views |
| `targetLocales` | `['fr', 'es', 'ht']` | The source is removed from it; at least one must stay |
| `localeLabels` | `[]` | Names given to the AI: `['pt-BR' => 'Brazilian Portuguese']`. Added to `DEFAULT_LOCALE_LABELS` (en, fr, es, pt, de, it, ht) |
| `doNotTranslate` | `[]` | Brands and words to keep as they are |
| `batchSize` | `40` | Keys per request |
| `viewsPath` | `null` | Root of the views, to build the slugs |
| `placeholderStyle` | `PlaceholderStyle::Colon` | How the AI writes variables when it extracts: `:name` or `{name}` |

Methods: `labelFor($locale)`, `allLocales()` (source first), `isValidLocale($locale)` (static).

Valid locales: `en`, `pt-BR`, `zh-Hant`. Refused: `pt_BR`, `EN`, `../x`.

## ProviderOptions

| Parameter | Default | What it does |
|---|---|---|
| `temperature` | `0.1` | 0 to 2, `null` = not sent |
| `maxTokens` | `null` | Longest answer, `null` = the provider decides |
| `maxTokensField` | `max_tokens` | `max_completion_tokens` for recent OpenAI models |
| `jsonResponseFormat` | `false` | Asks the API for JSON, if it supports it |
| `timeout` | `180` | Seconds |
| `maxRetries` | `3` | After the first try |
| `retryBaseDelayMs` | `1000` | Doubled at each retry |
| `extraPayload` | `[]` | Added to the request last, so it wins |

## Others

| Class | Job |
|---|---|
| `AiResponse` | Answer of a provider: `content`, `finishReason`, tokens, `model`; `isTruncated()`, `totalTokens()` |
| `PlaceholderStyle` | Enum `Colon` / `Brace`, `format('name')` |
| `TranslationSource` | `locale` and `path` of the file found by `locate()` |

`PageTranslator` does not give the token counts back. To follow the cost, wrap the provider and read `totalTokens()`.

Depends on `Exceptions` only.
