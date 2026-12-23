# Stack note: Go

How to satisfy handbook rules with Go. Unicode normalization needs the `golang.org/x/text` module; adding it follows the project's dependency rules.

| Rule | In Go |
| --- | --- |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Keep [the functions](#persian-text-normalization) in one package. Call them on the phrase before it is passed as a query argument. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build cache keys in one helper that calls the same package, for in-process maps and for the shared cache client. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `persiantext.Normalize` for `stored-text`, passing `false` when `backend.persianText.digits` is `keep`, and `persiantext.SearchKey` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```go
package persiantext

import (
	"strings"
	"unicode"

	"golang.org/x/text/unicode/norm"
)

// Escapes, because the characters look the same in an editor.
var letters = strings.NewReplacer(
	"\u064A", "\u06CC", "\u0649", "\u06CC", // Arabic yeh, alef maksura -> Persian yeh
	"\u0643", "\u06A9", // Arabic kaf -> Persian kaf
	"\u06BE", "\u0647", "\u06C1", "\u0647", "\u06D5", "\u0647", // other forms of heh
	"\u00A0", " ", "\u202F", " ", // non-breaking spaces
)

// Extra folding for the search key only.
var folds = strings.NewReplacer(
	"\u0622", "\u0627", "\u0623", "\u0627", "\u0625", "\u0627", "\u0671", "\u0627", // alef
	"\u0624", "\u0648", "\u0626", "\u06CC", // waw and yeh with hamza
	"\u0629", "\u0647", "\u06C0", "\u0647", // teh marbuta, heh with yeh above
	"\u200C", " ", // half-space
)

// Normalize is for stored values and for phrases compared with them.
func Normalize(value string, westernDigits bool) string {
	var expanded strings.Builder
	for _, r := range value {
		if isPresentationLetter(r) {
			expanded.WriteString(norm.NFKC.String(string(r)))
		} else {
			expanded.WriteRune(r)
		}
	}
	text := letters.Replace(norm.NFC.String(expanded.String()))
	if westernDigits {
		text = strings.Map(westernDigit, text)
	}
	return strings.TrimSpace(text)
}

// SearchKey is for the search key and for phrases compared with it. Never show it to users.
func SearchKey(value string) string {
	text := strings.Map(func(r rune) rune {
		if isIgnored(r) {
			return -1
		}
		return r
	}, Normalize(value, true))
	return strings.Join(strings.FieldsFunc(folds.Replace(text), unicode.IsSpace), " ")
}

func isPresentationLetter(r rune) bool {
	return r >= 0xFB50 && r <= 0xFBB1 || r >= 0xFBD3 && r <= 0xFBFF || r >= 0xFE80 && r <= 0xFEFC
}

func westernDigit(r rune) rune {
	switch {
	case r >= 0x06F0 && r <= 0x06F9: // Persian
		return r - 0x06F0 + '0'
	case r >= 0x0660 && r <= 0x0669: // Arabic-Indic
		return r - 0x0660 + '0'
	}
	return r
}

// Kashida, vowel marks, hamza above or below, invisible joiners and direction marks.
func isIgnored(r rune) bool {
	return r == 0x0640 || r == 0x0670 || r == 0xFEFF || r >= 0x064B && r <= 0x0655 ||
		r >= 0x200D && r <= 0x200F || r >= 0x202A && r <= 0x202E || r >= 0x2066 && r <= 0x2069
}
```

For a nullable value, keep the `nil` pointer or invalid `sql.NullString` as it is and call the functions only when there is a value.
