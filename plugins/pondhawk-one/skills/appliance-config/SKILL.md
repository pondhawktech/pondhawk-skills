---
name: appliance-config
description: Write or update a Pondhawk One appliance's appliance-config.md and appliance-config-schema.json -- the documentation and JSON Schema the Pondhawk One console shows beside, and checks, an appliance's configuration. Use when creating these files for an appliance, when an appliance's configuration options change (a property added, renamed, retyped or given a new default on the class its configuration binds to), when asked to document an appliance's configuration or options, or when the console's configuration help for an appliance is missing, wrong or out of date.
---

# Appliance configuration documentation and schema

An appliance build can carry two files that the Pondhawk One console uses where its configuration is
typed:

| File | What the console does with it |
|---|---|
| `appliance-config-schema.json` | Validates the configuration as it is typed, completes option names, shows each option's description on hover, underlines a wrong type or a missing required option |
| `appliance-config.md` | Renders it in a pane beside the configuration editor |

Both are read for the exact build a mission pins, so they must describe **that build's** code. Your job
is to make them true to the code, complete, and kept that way. The code is the only source: never
document an option you cannot point to where it is read.

## How configuration reaches an appliance

Know this before writing anything; most mistakes come from missing one of these layers.

1. The console's editor holds a JSON object. The Pondhawk One agent writes it to **`environment.json`**
   in the appliance's installation directory. **This is the document the schema describes.**
2. The agent also writes **`mission.json`** beside it, loaded *after* `environment.json`, carrying keys
   the agent supplies itself: `MissionName`, `Environment`, `ApplianceName`, `ApplianceBuild`,
   `ApplianceBuildDate`, `ApplianceId`, `ApplianceRoot`, `ApplianceStartTime`,
   `GatewayTokenSigningKey`, `ServiceEndpoints`. Nobody types these, and anything typed under the same
   name is overridden. **Leave them out of the schema's `properties`**, even when the appliance binds
   them, and say in the Markdown that Pondhawk One supplies them.
3. An appliance may ship its own defaults, typically `configuration.yml` in its build output, loaded
   *before* both. An option with a value there is not required in the editor.
4. The appliance binds the layered result with Microsoft.Extensions.Configuration -- usually
   `configuration.Get<T>()` or `configuration.Bind(options)` onto a class of public settable
   properties -- and may also read sections or keys directly.

## Procedure

### 1. Find every option the appliance reads

Search the appliance's source, not only the obvious class:

- `Get<`, `Bind(`, `GetSection(`, `GetValue<`, `Configure<`, `configuration["`, `Configuration["`
- the file names `environment.json`, `mission.json`, `configuration.yml`, `configuration.json`
- for each bound class, its public settable properties, recursively through nested classes, lists and
  dictionaries
- sections handed to libraries whole (a reverse proxy's `Routes`, a logging section): note the section
  and the library's own format rather than inventing its keys

Build an inventory before writing: **name** (exactly as the property is spelled), **.NET type**,
**default** (the initialiser, or `configuration.yml`), **required** (see
[schema conventions](references/schema-conventions.md#required)), **meaning** (from its XML doc
comment, its uses, and how the appliance fails without it). Read how each option is used -- a
`string` that must be a connection string, an ARN, a URL or a base64 key is worth saying.

If you cannot tell what an option does from the code, say so to the user rather than guessing.

### 2. Write `appliance-config-schema.json`

Follow [references/schema-conventions.md](references/schema-conventions.md): the .NET-to-schema type
mapping, when `required` and `additionalProperties: false` are true, and what makes a description
useful on hover.

### 3. Write `appliance-config.md`

Follow [references/doc-template.md](references/doc-template.md). It is for what a schema cannot say:
what the appliance does, how options interact, a complete example, and the mistakes worth warning
about. Do not restate every description; the editor already shows those.

### 4. Put both files in the build output

They must sit at the **root of the directory the package command zips** -- normally the appliance
project's publish or build output. In the project file:

```xml
<ItemGroup>
  <None Include="appliance-config.md" CopyToOutputDirectory="PreserveNewest" CopyToPublishDirectory="PreserveNewest" />
  <None Include="appliance-config-schema.json" CopyToOutputDirectory="PreserveNewest" CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```

Keep them beside the project file, under source control, so a change to the options and a change to
these files land in the same commit.

### 5. Verify

- The schema is valid JSON Schema. `pondhawk-one package` refuses a build whose schema is not, so a
  broken one fails the release rather than reaching a console.
- The Markdown's example configuration validates against the schema.
- Every option in the inventory is in the schema, and nothing in the schema is absent from the code.

Add [the coverage test](references/coverage-test.md) to the appliance's test project the first time;
it checks all three on every build, which is what keeps these files honest after you are gone.

### 6. When options change

Re-run step 1 against the current code and diff the inventory with the schema: add, remove, retype and
re-describe until they match, then bring the Markdown's options table, example and warnings into line.
Tell the user what changed in the configuration contract -- a new required option or a removed one
breaks existing missions, and they will need to update them.

## Rules

- **Never put a real secret in the example.** Use an obvious placeholder: `"<base64 signing key>"`.
- **Never mark an option required because it is important.** Required means the appliance cannot start
  or cannot do its job without a value, and nothing else supplies one.
- **Never guess a library section's keys.** Describe the section, link the library's documentation, and
  leave the section open in the schema.
- Keep option names exactly as the code spells them. The binder ignores case; the schema does not, and
  the console completes the name as the schema has it.

For a finished pair to compare against, see [references/example](references/example/).
