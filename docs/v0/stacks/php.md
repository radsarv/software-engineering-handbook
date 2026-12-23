# Stack note: PHP

How to satisfy handbook rules with PHP 8. Unicode normalization needs the `intl` extension on every server and worker.

| Rule | In PHP |
| --- | --- |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Use one class such as [`PersianText`](#persian-text-normalization). Call it where the value is assigned; ORM query-builder updates and bulk inserts often skip model mutators, so call it there explicitly. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build cache keys in one helper that calls the same class, and hash the text part where the cache library restricts key characters or length. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `PersianText::normalize` for `stored-text`, passing `false` when `backend.persianText.digits` is `keep`, and `PersianText::searchKey` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```php
<?php

declare(strict_types=1);

final class PersianText
{
    // Escapes, because the characters look the same in an editor.
    private const LETTERS = [
        "\u{064A}" => "\u{06CC}", "\u{0649}" => "\u{06CC}", // Arabic yeh, alef maksura -> Persian yeh
        "\u{0643}" => "\u{06A9}", // Arabic kaf -> Persian kaf
        "\u{06BE}" => "\u{0647}", "\u{06C1}" => "\u{0647}", "\u{06D5}" => "\u{0647}", // other forms of heh
        "\u{00A0}" => ' ', "\u{202F}" => ' ', // non-breaking spaces
    ];

    // Extra folding for the search key only.
    private const FOLDS = [
        "\u{0622}" => "\u{0627}", "\u{0623}" => "\u{0627}", "\u{0625}" => "\u{0627}", "\u{0671}" => "\u{0627}", // alef
        "\u{0624}" => "\u{0648}", "\u{0626}" => "\u{06CC}", // waw and yeh with hamza
        "\u{0629}" => "\u{0647}", "\u{06C0}" => "\u{0647}", // teh marbuta, heh with yeh above
        "\u{200C}" => ' ', // half-space
    ];

    private const PRESENTATION = '/[\x{FB50}-\x{FBB1}\x{FBD3}-\x{FBFF}\x{FE80}-\x{FEFC}]/u';
    // Kashida, vowel marks, hamza above or below, invisible joiners and direction marks.
    private const IGNORED = '/[\x{0640}\x{064B}-\x{0655}\x{0670}\x{200D}-\x{200F}\x{202A}-\x{202E}\x{2066}-\x{2069}\x{FEFF}]/u';
    private const SPACE = '[\x{09}-\x{0D}\x{85}\p{Z}]+';

    // For stored values and for phrases compared with them.
    public static function normalize(?string $value, bool $westernDigits = true): ?string
    {
        if ($value === null) {
            return null;
        }
        if (!mb_check_encoding($value, 'UTF-8')) {
            throw new InvalidArgumentException('Text must be valid UTF-8.');
        }

        $text = preg_replace_callback(
            self::PRESENTATION,
            static fn (array $m): string => Normalizer::normalize($m[0], Normalizer::FORM_KC),
            $value,
        );
        $text = strtr(Normalizer::normalize($text, Normalizer::FORM_C), self::LETTERS);
        if ($westernDigits) {
            $text = preg_replace_callback(
                '/[\x{06F0}-\x{06F9}\x{0660}-\x{0669}]/u',
                static fn (array $m): string => (string) (mb_ord($m[0], 'UTF-8') & 0xF),
                $text,
            );
        }
        return self::trim($text);
    }

    // For the search key and for phrases compared with it. Never shown to users.
    public static function searchKey(?string $value): ?string
    {
        if ($value === null) {
            return null;
        }
        $text = strtr(preg_replace(self::IGNORED, '', self::normalize($value)), self::FOLDS);
        return self::trim(preg_replace('/' . self::SPACE . '/u', ' ', $text));
    }

    private static function trim(string $text): string
    {
        return preg_replace('/\A' . self::SPACE . '|' . self::SPACE . '\z/u', '', $text);
    }
}
```

The `mbstring` extension is used as well.
