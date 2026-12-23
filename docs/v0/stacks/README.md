# Stack notes

The handbook's rules are independent of programming language, framework and database. Stack notes map rules to the mechanisms of one stack. They are optional: a project lists the notes it uses in the `stackNotes` setting ([settings](../settings.md)), and readers skip the rest.

A stack note never adds a rule. It only says how to satisfy existing rules, referenced by ID, with that stack.

| Note | Stack |
| --- | --- |
| [dotnet](dotnet.md) | .NET with ASP.NET Core and Entity Framework Core |
| [java](java.md) | Java, also usable from Kotlin |
| [nodejs](nodejs.md) | TypeScript and JavaScript on Node.js |
| [python](python.md) | Python |
| [go](go.md) | Go |
| [php](php.md) | PHP |

Every note has an implementation of Persian text normalization ([DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching)). They give the same results and pass the same [test cases](../backend/persian-text-cases.json), so services in different languages can share data. The Java, Node.js, Python, Go and PHP notes cover only this subject so far.
