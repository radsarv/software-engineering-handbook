# Stack note: Node.js

How to satisfy handbook rules with TypeScript or JavaScript on Node.js. The code needs no package.

| Rule | In Node.js |
| --- | --- |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Keep [the functions](#persian-text-normalization) in one module. Call them in the service that writes and searches, not only in request validation, so imports and jobs use them too. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build cache keys in one helper that calls the same module, for in-process maps and for the shared cache client. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `normalizePersian` for `stored-text`, passing `false` when `backend.persianText.digits` is `keep`, and `persianSearchKey` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```ts
// Escapes, because the characters look the same in an editor.
const LETTERS: Record<string, string> = {
  "\u064A": "\u06CC", "\u0649": "\u06CC", // Arabic yeh, alef maksura -> Persian yeh
  "\u0643": "\u06A9", // Arabic kaf -> Persian kaf
  "\u06BE": "\u0647", "\u06C1": "\u0647", "\u06D5": "\u0647", // other forms of heh
  "\u00A0": " ", "\u202F": " ", // non-breaking spaces
};

// Extra folding for the search key only.
const FOLDS: Record<string, string> = {
  "\u0622": "\u0627", "\u0623": "\u0627", "\u0625": "\u0627", "\u0671": "\u0627", // alef
  "\u0624": "\u0648", "\u0626": "\u06CC", // waw and yeh with hamza
  "\u0629": "\u0647", "\u06C0": "\u0647", // teh marbuta, heh with yeh above
  "\u200C": " ", // half-space
};

const PRESENTATION = /[\uFB50-\uFBB1\uFBD3-\uFBFF\uFE80-\uFEFC]/g;
// Kashida, vowel marks, hamza above or below, invisible joiners and direction marks.
const IGNORED = /[\u0640\u064B-\u0655\u0670\u200D-\u200F\u202A-\u202E\u2066-\u2069\uFEFF]/g;
const SPACES = /\p{White_Space}+/gu;
const ENDS = /^\p{White_Space}+|\p{White_Space}+$/gu;

// For stored values and for phrases compared with them.
export function normalizePersian(value: string, westernDigits = true): string {
  const text = value
    .replace(PRESENTATION, (c) => c.normalize("NFKC"))
    .normalize("NFC")
    .replace(/[\u064A\u0649\u0643\u06BE\u06C1\u06D5\u00A0\u202F]/g, (c) => LETTERS[c]!);
  const digits = westernDigits
    ? text.replace(/[\u06F0-\u06F9\u0660-\u0669]/g, (c) => String(c.charCodeAt(0) & 0xf))
    : text;
  return digits.replace(ENDS, "");
}

// For the search key and for phrases compared with it. Never shown to users.
export function persianSearchKey(value: string): string {
  return normalizePersian(value)
    .replace(IGNORED, "")
    .replace(/[\u0622-\u0626\u0671\u0629\u06C0\u200C]/g, (c) => FOLDS[c]!)
    .replace(SPACES, " ")
    .replace(ENDS, "");
}
```

Callers keep `null` and `undefined` as they are and call the functions only with a string.
