# Schema conventions for appliance-config-schema.json

The schema is read by two things: the console's editor (Monaco's JSON language service), for
completion, hover and validation as the configuration is typed, and `pondhawk-one package`, which
refuses a build whose schema does not parse as a JSON Schema. Write for the editor; the package check
only needs it to be valid.

## Shape

```json
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "title": "<Appliance> configuration",
    "type": "object",
    "required": [ ... ],
    "additionalProperties": false,
    "properties": { ... }
}
```

- The root is always `"type": "object"`. The console refuses to save any other root.
- Leave the keys Pondhawk One writes to `mission.json` out of `properties` (see SKILL.md). If
  `additionalProperties` is `false`, that is harmless: they are never in the editor's document.

## Mapping .NET types

The configuration binder converts strings, so it is more forgiving than the schema. The schema states
the type the option *means*, which is what people should type.

| .NET property type | Schema |
|---|---|
| `string` | `"type": "string"` |
| `bool` | `"type": "boolean"` |
| `int`, `long`, `short`, `byte` | `"type": "integer"`, plus `minimum`/`maximum` when the code enforces or assumes a range (a port is 1-65535) |
| `double`, `decimal`, `float` | `"type": "number"` |
| an `enum` | `"enum": [ "NameA", "NameB" ]` -- the member names, which is what the binder accepts |
| `TimeSpan` | `"type": "string"`, `"pattern": "^(\\d+\\.)?\\d{1,2}:\\d{2}:\\d{2}(\\.\\d+)?$"`, and say the format (`00:00:30`) in the description |
| `Uri` | `"type": "string", "format": "uri"` |
| `DateTime`, `DateTimeOffset` | `"type": "string", "format": "date-time"` |
| `Guid` | `"type": "string", "format": "uuid"` |
| `List<T>`, `T[]`, `IEnumerable<T>` | `"type": "array", "items": { <T> }` |
| `Dictionary<string, T>` | `"type": "object", "additionalProperties": { <T> }` |
| a nested class | `"type": "object"` with its own `properties`, `required` and `additionalProperties` |
| a nullable (`int?`, `string?` where null is meaningful) | the underlying type; do not add `null` unless the code treats null differently from absent |

Use the property's exact spelling as the key.

## <a id="required"></a>Required

An option is `required` only when all of these hold:

- the property has no initialiser, or its initialiser is an empty value the code rejects (`""` for a
  connection string that is used unconditionally);
- the appliance's own `configuration.yml` (or other shipped defaults) does not supply it;
- Pondhawk One does not supply it through `mission.json`;
- the appliance fails to start, or cannot do its job, without it -- find the code that proves it.

When in doubt, leave it optional and say in its description what happens without it.

## additionalProperties

Set `"additionalProperties": false` on an object only when **every** key the appliance reads from it is
known -- all reads go through bound classes you have inventoried. It makes a mistyped option name an
error, which is the most common configuration mistake there is.

Leave it out (open) when the appliance reads keys directly by name that you cannot enumerate, or when
a section is handed whole to a library (a reverse proxy's route table, a logging provider's settings).
A false error on a legitimate key is worse than no check.

## Descriptions

Every property gets a `description`. It is the hover text in the editor, read by someone about to type
a value, so it answers what they need at that moment:

- what the option does, in one sentence;
- the unit or format when it is not obvious (`seconds`, `a base64-encoded 256-bit key`, `an ARN`);
- the default, when there is one and it matters (`Defaults to 50, below the load balancer's idle
  timeout.`);
- what happens when it is wrong or missing, if that is surprising.

Keep it to two or three sentences. Longer explanation belongs in `appliance-config.md`.

Also useful:

- `"default"` -- the property's initialiser, when it has one.
- `"examples"` -- one realistic value for strings with a format (`[ "arn:aws:sqs:us-east-2:123456789012:queue" ]`).
- `"enumDescriptions"` -- one line per enum member, in the same order; the editor shows them in completion.
- `"markdownDescription"` -- only when a description needs a code span or a link; keep `description` as
  well, for anything that does not read Markdown.

## Checks before you finish

- Parses as JSON, and as a JSON Schema (the coverage test checks this with JsonSchema.Net, the library
  the package command uses).
- Every `required` name is a key in `properties`.
- No key in `properties` is one Pondhawk One writes to `mission.json`.
- Every key corresponds to something the appliance actually reads.
