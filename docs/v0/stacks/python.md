# Stack note: Python

How to satisfy handbook rules with Python. The code needs only the standard library.

| Rule | In Python |
| --- | --- |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Keep [the functions](#persian-text-normalization) in one module. Call them where the value is assigned; ORM bulk updates and inserts often skip model save hooks, so call them there explicitly. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build cache keys in one helper that calls the same module. A memoizing decorator uses the argument as typed, so normalize before calling the decorated function. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `normalize_persian` for `stored-text`, passing `western_digits=False` when `backend.persianText.digits` is `keep`, and `persian_search_key` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```python
import re
import unicodedata

# Code points, because the characters look the same in an editor.
_LETTERS = {
    0x064A: 0x06CC, 0x0649: 0x06CC,  # Arabic yeh, alef maksura -> Persian yeh
    0x0643: 0x06A9,  # Arabic kaf -> Persian kaf
    0x06BE: 0x0647, 0x06C1: 0x0647, 0x06D5: 0x0647,  # other forms of heh
    0x00A0: 0x0020, 0x202F: 0x0020,  # non-breaking spaces
}
_DIGITS = {zero + n: ord("0") + n for zero in (0x06F0, 0x0660) for n in range(10)}

# Extra folding for the search key only.
_FOLDS = {
    0x0622: 0x0627, 0x0623: 0x0627, 0x0625: 0x0627, 0x0671: 0x0627,  # alef
    0x0624: 0x0648, 0x0626: 0x06CC,  # waw and yeh with hamza
    0x0629: 0x0647, 0x06C0: 0x0647,  # teh marbuta, heh with yeh above
    0x200C: 0x0020,  # half-space
}

_PRESENTATION = re.compile(r"[\uFB50-\uFBB1\uFBD3-\uFBFF\uFE80-\uFEFC]")
# Kashida, vowel marks, hamza above or below, invisible joiners and direction marks.
_IGNORED = re.compile(r"[\u0640\u064B-\u0655\u0670\u200D-\u200F\u202A-\u202E\u2066-\u2069\uFEFF]")
# Listed, because \s and strip() also match control characters that other languages keep.
_SPACE = r"[\t-\r \x85\xA0\u1680\u2000-\u200A\u2028\u2029\u202F\u205F\u3000]+"
_SPACES = re.compile(_SPACE)
_ENDS = re.compile(rf"\A{_SPACE}|{_SPACE}\Z")


def normalize_persian(value: str | None, western_digits: bool = True) -> str | None:
    """For stored values and for phrases compared with them."""
    if value is None:
        return None
    text = _PRESENTATION.sub(lambda m: unicodedata.normalize("NFKC", m.group()), value)
    text = unicodedata.normalize("NFC", text).translate(_LETTERS)
    if western_digits:
        text = text.translate(_DIGITS)
    return _ENDS.sub("", text)


def persian_search_key(value: str | None) -> str | None:
    """For the search key and for phrases compared with it. Never shown to users."""
    if value is None:
        return None
    text = _IGNORED.sub("", normalize_persian(value)).translate(_FOLDS)
    return _ENDS.sub("", _SPACES.sub(" ", text))
```
