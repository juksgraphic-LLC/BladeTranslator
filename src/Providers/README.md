# Providers

They send one question to an AI and return an `AiResponse`.

| Class | For |
|---|---|
| `OpenAiCompatibleProvider` | Any API with `/chat/completions`: Groq, Mistral, OpenRouter, Ollama... |
| `CerebrasProvider` | The same, with the Cerebras URL |
| `OpenAiProvider` | The same, with the OpenAI URL |
| `FakeProvider` | Tests: gives prepared answers, no network |

```php
$provider = new CerebrasProvider($apiKey, $model);

$provider = new OpenAiProvider($apiKey, $model, new ProviderOptions(temperature: null, maxTokensField: 'max_completion_tokens'));

$provider = new OpenAiCompatibleProvider('', 'llama3.1', 'http://localhost:11434/v1');   // Ollama, no key
```

An empty model throws `InvalidConfigurationException` **when the object is created**: build the provider only when you
need it, or an app without a key stops at boot.

## Retries

| Error | Retried |
|---|---|
| Network, timeout, unreadable answer | yes |
| 429 | yes, after `Retry-After` when given |
| 500 and above | yes |
| Other 4xx (wrong key...) | no |
| Truncated answer | not an error: returned with `isTruncated()` |

Wait: `retryBaseDelayMs` × 2, × 4... plus a small random part, 60 seconds at most.

**Known bug:** a 4xx or 5xx answer (except 429) **with** a `Retry-After` header throws a PHP `TypeError` instead of being retried:
`ProviderException::httpError()` receives the number of seconds in place of the previous exception.

## Another vendor

Extend `OpenAiCompatibleProvider` and give the URL to the parent. `payload()`, `headers()`, `delayFor()` and
`pause()` are `protected` and can be changed. For another API format, implement
[`AiProviderInterface`](../Contracts/README.md).

## FakeProvider

```php
$provider = new FakeProvider(['{"hero.title": "Hello"}']);
$provider->push(new AiResponse('{', 'length'));      // a cut answer
$provider->push(new RuntimeException('down'));       // an error

$provider->callCount();
$provider->calls()[0]['user'];                       // the prompt that was sent
```

Depends on `Contracts`, `Dto`, `Exceptions` and Guzzle.
