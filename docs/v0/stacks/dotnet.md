# Stack note: .NET

How to satisfy handbook rules with .NET, ASP.NET Core and Entity Framework Core (EF Core). Verify each API against the project's target framework.

| Rule | In .NET |
| --- | --- |
| [CODE-03](../shared/code-style.md#code-03--use-ordinary-loops-for-stepwise-work) | Do not pass `async` lambdas to `List<T>.ForEach`; they become fire-and-forget `async void` calls. Use `foreach` with `await`. |
| [CODE-11](../shared/code-style.md#code-11--handle-exceptions-at-the-boundary-already-responsible-for-them) | Rethrow with `throw;`, not `throw ex;`, to keep the stack trace. |
| [CODE-12](../shared/code-style.md#code-12--keep-null-handling-and-async-expression-local) | Keep `ConfigureAwait(false)` usage as the project has it: common in libraries, usually absent in application code. |
| [CODE-16](../shared/code-style.md#code-16--write-comments-in-the-configured-language-and-policy) | Documentation comments are XML doc comments (`///`). |
| [API-06](../backend/api-design.md#api-06--expose-api-documentation-only-in-development) | Register Swagger UI and the OpenAPI document endpoints only inside `if (app.Environment.IsDevelopment())`; do not rely on `#if DEBUG`. |
| [REL-04](../shared/retries-and-idempotency.md#rel-04--keep-accepted-work-alive-when-the-request-ends) | `HttpContext.RequestAborted` is the request's cancellation token. Run accepted work in a hosted service or queue and resolve its dependencies in a new scope (`IServiceScopeFactory`); do not capture `HttpContext` or a request-scoped `DbContext`. |
| [DATA-01](../backend/data-and-persistence.md#data-01--allocate-ids-through-the-data-access-layer) | Query the next ID with the typed `DbSet` and nullable `MaxAsync`, not raw SQL. When retries on failure are enabled, run the whole unit of work in `Database.CreateExecutionStrategy().ExecuteAsync(...)`. |
| [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) | Use one static class such as [`PersianText`](#persian-text-normalization). Call it on the phrase before building the query, not on the column inside a LINQ expression, which cannot be translated to SQL or cannot use the index. |
| [CACHE-08](../backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) | Build the keys for `IMemoryCache` and `IDistributedCache` in one helper that calls `PersianText`. |
| [TEST-26](../testing/database.md#test-26--database-tests-two-independent-default-off-modes) | Keep connection strings under `ConnectionStrings` (for example `ConnectionStrings:TestWriteConnection`). For SQL Server, disposable tests may use named LocalDB databases (`Server=(localdb)\MSSQLLocalDB;Database=<unique name>`), which run only on Windows; fail clearly when LocalDB is unavailable. Schema validation must not call `Migrate`, `EnsureCreated`, `EnsureDeleted` or `SaveChanges`. |

## Persian text normalization

An implementation of [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching). Use `Normalize` for `stored-text`, passing `westernDigits: false` when `backend.persianText.digits` is `keep`, and `SearchKey` for `search-key`. It must pass the [shared test cases](../backend/persian-text-cases.json).

```csharp
using System.Text;

public static class PersianText
{
    // Lookalike letters and spaces. Code points, because the characters look the same in an editor.
    private static readonly Dictionary<char, char> Letters = new()
    {
        ['\u064A'] = '\u06CC', ['\u0649'] = '\u06CC', // Arabic yeh, alef maksura -> Persian yeh
        ['\u0643'] = '\u06A9',                        // Arabic kaf -> Persian kaf
        ['\u06BE'] = '\u0647', ['\u06C1'] = '\u0647', ['\u06D5'] = '\u0647', // other forms of heh
        ['\u00A0'] = ' ', ['\u202F'] = ' ',           // non-breaking spaces
    };

    // Extra folding for the search key only.
    private static readonly Dictionary<char, char> Folds = new()
    {
        ['\u0622'] = '\u0627', ['\u0623'] = '\u0627', ['\u0625'] = '\u0627', ['\u0671'] = '\u0627', // alef
        ['\u0624'] = '\u0648', ['\u0626'] = '\u06CC', // waw and yeh with hamza
        ['\u0629'] = '\u0647', ['\u06C0'] = '\u0647', // teh marbuta, heh with yeh above
        ['\u200C'] = ' ',                             // half-space
    };

    // For stored values and for phrases compared with them.
    public static string? Normalize(string? value, bool westernDigits = true)
    {
        if (value is null) return null;

        var expanded = new StringBuilder(value.Length);
        foreach (var c in value)
            expanded.Append(IsPresentationLetter(c) ? c.ToString().Normalize(NormalizationForm.FormKC) : c);

        var result = new StringBuilder(expanded.Length);
        foreach (var c in expanded.ToString().Normalize(NormalizationForm.FormC))
            result.Append(westernDigits ? WesternDigit(Letters.GetValueOrDefault(c, c)) : Letters.GetValueOrDefault(c, c));
        return result.ToString().Trim();
    }

    // For the search column and for phrases compared with it. Never shown to users.
    public static string? SearchKey(string? value)
    {
        if (value is null) return null;

        var key = new StringBuilder(value.Length);
        foreach (var c in Normalize(value)!)
        {
            if (IsIgnored(c)) continue;
            var folded = Folds.GetValueOrDefault(c, c);
            if (!char.IsWhiteSpace(folded)) key.Append(folded);
            else if (key.Length > 0 && key[^1] != ' ') key.Append(' ');
        }
        return key.ToString().TrimEnd();
    }

    private static bool IsPresentationLetter(char c) =>
        c is >= '\uFB50' and <= '\uFBB1' or >= '\uFBD3' and <= '\uFBFF' or >= '\uFE80' and <= '\uFEFC';

    private static char WesternDigit(char c) => c switch
    {
        >= '\u06F0' and <= '\u06F9' => (char)(c - '\u06F0' + '0'), // Persian
        >= '\u0660' and <= '\u0669' => (char)(c - '\u0660' + '0'), // Arabic-Indic
        _ => c,
    };

    // Kashida, vowel marks and hamza above or below, and invisible joiners and direction marks.
    private static bool IsIgnored(char c) =>
        c is '\u0640' or '\u0670' or '\uFEFF' or >= '\u064B' and <= '\u0655'
          or >= '\u200D' and <= '\u200F' or >= '\u202A' and <= '\u202E' or >= '\u2066' and <= '\u2069';
}
```

With `search-key`, set the key wherever the value is set, and compare keys:

```csharp
customer.Name = request.Name;
customer.NameSearchKey = PersianText.SearchKey(request.Name);

var key = PersianText.SearchKey(phrase);
if (!string.IsNullOrEmpty(key))
    query = query.Where(c => c.NameSearchKey!.Contains(key));
```
