# Stack note: Java

How to satisfy handbook rules with Java. The code needs only the standard library and Java 17 or later; Kotlin can call it unchanged.

| Rule | In Java |
| --- | --- |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Use one utility class such as [`PersianText`](#persian-text-normalization). Call it on the phrase before it is bound as a query parameter, and set the key in the service or entity method that sets the value. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build cache keys in one helper that calls `PersianText`. With declarative caching, call the helper in the key expression; the default key uses the phrase as typed. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `PersianText.normalize` for `stored-text`, passing `false` when `backend.persianText.digits` is `keep`, and `PersianText.searchKey` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```java
import java.text.Normalizer;
import java.util.Map;
import java.util.regex.Pattern;

public final class PersianText {
    // Code points, because the characters look the same in an editor.
    private static final Map<Integer, Integer> LETTERS = Map.of(
        0x064A, 0x06CC, 0x0649, 0x06CC,                 // Arabic yeh, alef maksura -> Persian yeh
        0x0643, 0x06A9,                                 // Arabic kaf -> Persian kaf
        0x06BE, 0x0647, 0x06C1, 0x0647, 0x06D5, 0x0647, // other forms of heh
        0x00A0, 0x0020, 0x202F, 0x0020);                // non-breaking spaces

    // Extra folding for the search key only.
    private static final Map<Integer, Integer> FOLDS = Map.of(
        0x0622, 0x0627, 0x0623, 0x0627, 0x0625, 0x0627, 0x0671, 0x0627, // alef
        0x0624, 0x0648, 0x0626, 0x06CC, // waw and yeh with hamza
        0x0629, 0x0647, 0x06C0, 0x0647, // teh marbuta, heh with yeh above
        0x200C, 0x0020);                // half-space

    private static final Pattern PRESENTATION =
        Pattern.compile("[\\x{FB50}-\\x{FBB1}\\x{FBD3}-\\x{FBFF}\\x{FE80}-\\x{FEFC}]");
    // Kashida, vowel marks, hamza above or below, invisible joiners and direction marks.
    private static final Pattern IGNORED = Pattern.compile(
        "[\\x{0640}\\x{064B}-\\x{0655}\\x{0670}\\x{200D}-\\x{200F}\\x{202A}-\\x{202E}\\x{2066}-\\x{2069}\\x{FEFF}]");
    private static final String SPACE = "[\\x{09}-\\x{0D}\\x{85}\\p{Z}]+";
    private static final Pattern SPACES = Pattern.compile(SPACE);
    private static final Pattern ENDS = Pattern.compile("\\A" + SPACE + "|" + SPACE + "\\z");

    private PersianText() {}

    // For stored values and for phrases compared with them.
    public static String normalize(String value, boolean westernDigits) {
        if (value == null) return null;
        String text = PRESENTATION.matcher(value)
            .replaceAll(m -> Normalizer.normalize(m.group(), Normalizer.Form.NFKC));
        text = map(Normalizer.normalize(text, Normalizer.Form.NFC), LETTERS);
        if (westernDigits) {
            text = text.codePoints().map(PersianText::westernDigit)
                .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append).toString();
        }
        return ENDS.matcher(text).replaceAll("");
    }

    // For the search key and for phrases compared with it. Never shown to users.
    public static String searchKey(String value) {
        if (value == null) return null;
        String text = map(IGNORED.matcher(normalize(value, true)).replaceAll(""), FOLDS);
        return ENDS.matcher(SPACES.matcher(text).replaceAll(" ")).replaceAll("");
    }

    private static String map(String text, Map<Integer, Integer> mapping) {
        return text.codePoints().map(c -> mapping.getOrDefault(c, c))
            .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append).toString();
    }

    private static int westernDigit(int c) {
        if (c >= 0x06F0 && c <= 0x06F9) return c - 0x06F0 + '0'; // Persian
        if (c >= 0x0660 && c <= 0x0669) return c - 0x0660 + '0'; // Arabic-Indic
        return c;
    }
}
```
