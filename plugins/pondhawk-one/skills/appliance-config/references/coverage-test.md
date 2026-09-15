# Coverage test

Add this to the appliance's test project the first time you write the two files. It fails the build when
they drift from the code, which is what keeps them true after the change that prompted them:

- the schema is not a JSON Schema, or its root is not an object;
- the code binds an option the schema does not describe;
- the schema describes an option the code no longer binds;
- the schema describes a key Pondhawk One supplies through `mission.json`;
- the example in `appliance-config.md` does not satisfy the schema.

It checks the top level of the bound class. Nested classes are checked by the example validating;
extend `BoundOptions` if a nested section deserves the same scrutiny.

## Setup

The test project needs JsonSchema.Net, the library `pondhawk-one package` uses to check the schema:

```xml
<PackageReference Include="JsonSchema.Net" Version="7.4.0" />
```

And the two files copied beside the test assembly, linked from wherever the appliance project keeps them:

```xml
<ItemGroup>
  <None Include="..\..\src\<Appliance>\appliance-config.md" Link="appliance-config.md" CopyToOutputDirectory="PreserveNewest" />
  <None Include="..\..\src\<Appliance>\appliance-config-schema.json" Link="appliance-config-schema.json" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

Replace `<OptionsClass>` with the class the configuration binds to, and `<Appliance>` with the
appliance's namespace. If the appliance binds more than one class at the root, union their properties in
`BoundOptions`.

Written for NUnit, and proven against JsonSchema.Net 7.4 -- it passes on a matching pair, and fails when
an option is added to the code alone or the example is given a wrong type. For xUnit, drop
`[TestFixture]`, make each `[Test]` a `[Fact]`, replace `TestContext.CurrentContext.TestDirectory` with
`AppContext.BaseDirectory`, and use `Assert.Empty`/`Assert.True`. A later major of JsonSchema.Net may
evaluate a `JsonElement` rather than a `JsonNode`; if `Evaluate` does not accept the parsed node, pass
`JsonDocument.Parse(...).RootElement`.

## The test

```csharp
using System.Reflection;
using System.Text.Json.Nodes;
using System.Text.RegularExpressions;
using Json.Schema;
using NUnit.Framework;

namespace <Appliance>.Tests;

/// <summary>
/// appliance-config-schema.json and appliance-config.md describe the configuration this build binds.
/// These fail the build when they stop doing so: an option added to the code and not to the schema, one
/// removed from the code and left in the schema, a schema that is not one, or an example that no longer
/// validates.
/// </summary>
[TestFixture]
public class ApplianceConfigCoverageTests
{
    // The class the appliance's configuration binds to.
    private static readonly Type OptionsType = typeof(<OptionsClass>);

    // Written by the Pondhawk One agent to mission.json, not typed in the console, so not in the schema.
    private static readonly HashSet<string> SuppliedByPondhawkOne = new(StringComparer.OrdinalIgnoreCase)
    {
        "MissionName", "Environment", "ApplianceName", "ApplianceBuild", "ApplianceBuildDate",
        "ApplianceId", "ApplianceRoot", "ApplianceStartTime", "GatewayTokenSigningKey", "ServiceEndpoints",
    };

    // Where the files sit relative to the test's output directory. Adjust to the appliance's layout, or
    // copy them into the test output as the appliance project copies them into its own.
    private static string PathOf(string file) => Path.Combine(TestContext.CurrentContext.TestDirectory, file);

    private static JsonSchema Schema() => JsonSchema.FromText(File.ReadAllText(PathOf("appliance-config-schema.json")));

    private static JsonObject SchemaProperties() =>
        JsonNode.Parse(File.ReadAllText(PathOf("appliance-config-schema.json")))!["properties"]!.AsObject();

    private static IEnumerable<string> BoundOptions() =>
        OptionsType.GetProperties(BindingFlags.Public | BindingFlags.Instance)
            .Where(p => p.CanWrite && p.SetMethod!.IsPublic)
            .Select(p => p.Name)
            .Where(name => !SuppliedByPondhawkOne.Contains(name));


    [Test]
    public void The_schema_is_a_json_schema_with_an_object_root()
    {
        // The same library, and the same call, that pondhawk-one package uses to refuse a broken schema.
        var schema = Schema();

        Assert.That(JsonNode.Parse(File.ReadAllText(PathOf("appliance-config-schema.json")))!["type"]!.GetValue<string>(),
            Is.EqualTo("object"), "the console refuses to save any other root");
        Assert.That(schema, Is.Not.Null);
    }


    [Test]
    public void Every_bound_option_is_in_the_schema()
    {
        var documented = SchemaProperties().Select(p => p.Key).ToHashSet();

        Assert.That(BoundOptions().Where(o => !documented.Contains(o)), Is.Empty,
            "options the code binds that the schema does not describe");
    }


    [Test]
    public void Everything_in_the_schema_is_bound_by_the_code()
    {
        var bound = BoundOptions().ToHashSet();

        Assert.That(SchemaProperties().Select(p => p.Key).Where(k => !bound.Contains(k)), Is.Empty,
            "options the schema describes that the code no longer binds");
    }


    [Test]
    public void Nothing_pondhawk_one_supplies_is_in_the_schema()
    {
        Assert.That(SchemaProperties().Select(p => p.Key).Where(SuppliedByPondhawkOne.Contains), Is.Empty);
    }


    [Test]
    public void The_documented_example_satisfies_the_schema()
    {
        var markdown = File.ReadAllText(PathOf("appliance-config.md"));

        // The first json code block after the "## Example" heading.
        var match = Regex.Match(markdown, @"^## Example\s*$.*?^```json\s*$(?<body>.*?)^```\s*$",
            RegexOptions.Multiline | RegexOptions.Singleline);
        Assert.That(match.Success, Is.True, "appliance-config.md has no json block under ## Example");

        var result = Schema().Evaluate(JsonNode.Parse(match.Groups["body"].Value),
            new EvaluationOptions { OutputFormat = OutputFormat.List });

        var errors = result.Details.Where(d => d.HasErrors)
            .SelectMany(d => d.Errors!.Select(e => $"{d.InstanceLocation}: {e.Value}"));

        Assert.That(result.IsValid, Is.True, string.Join(Environment.NewLine, errors));
    }
}
```
