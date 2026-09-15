# Worked example

A finished pair for a small, invented appliance -- a relay -- to compare against. Its configuration binds
to this class:

```csharp
public enum LogLevelOption { Debug, Information, Warning, Error }

public sealed class Upstream
{
    public string Name { get; set; } = "";
    public string Url { get; set; } = "";
}

public sealed class RelayOptions
{
    public int ListeningPort { get; set; }                                  // no default: required
    public LogLevelOption LogLevel { get; set; } = LogLevelOption.Information;
    public List<Upstream> Upstreams { get; set; } = [];                     // empty is useless: required
    public int TimeoutSeconds { get; set; } = 10;
    public string GatewayTokenSigningKey { get; set; } = "";                // Pondhawk One supplies it
}
```

What to notice:

- `GatewayTokenSigningKey` is bound but not in the schema, and the Markdown says Pondhawk One supplies it.
- `ListeningPort` and `Upstreams` are required: one has no default, the other's default is empty and the
  relay cannot work without an upstream.
- `additionalProperties` is `false` at both levels, because every key the relay reads is on these classes.
- The Markdown's options table is one line per option; the hover text lives in the schema.
- The example validates against the schema. The coverage test passes on this pair.
