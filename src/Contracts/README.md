# Contracts

One interface per replaceable part. `PageTranslator` and `TranslationLoader` know only these.

| Interface | Question it answers | Included |
|---|---|---|
| `AiProviderInterface` | Which AI answers? | `OpenAiCompatibleProvider`, `CerebrasProvider`, `OpenAiProvider`, `FakeProvider` |
| `StoreInterface` | Where are the texts kept? | `JsonFileStore` |
| `PromptBuilderInterface` | What do we ask the AI? | `PromptBuilder` |
| `ResponseParserInterface` | How is the answer read? | `ResponseParser` |
| `SlugResolverInterface` | Which name for this page? | `SlugResolver` |

`TranslationValidator` and `SlugCatalog` have no interface.

## Rules for your own class

- `AiProviderInterface::ask()` returns an `AiResponse`. Give `finishReason: 'length'` when the answer is cut:
  the translator needs it to split the batch. Any failure must be a `ProviderException`.
- `StoreInterface::merge()` keeps existing keys unless `$overwrite` is `true`: this protects manual corrections.
- `StoreInterface::readIfExists()` returns `[]` for a missing page, but **throws** for a damaged one.

```php
use Juksgraphic\BladeTranslator\Contracts\AiProviderInterface;
use Juksgraphic\BladeTranslator\Dto\AiResponse;

final class MyProvider implements AiProviderInterface
{
    public function ask(string $system, string $user): AiResponse
    {
        $reply = my_ai_call($system, $user);

        return new AiResponse($reply['text'], $reply['cut'] ? 'length' : 'stop');
    }
}

$translator = PageTranslator::make(new MyProvider(), $config);
```

Depends on `Dto` and `Exceptions` only.
