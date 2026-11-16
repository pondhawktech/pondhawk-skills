---
name: appliance
description: Create a new Pondhawk One appliance, or make an existing .NET web application into one, and take it to a running deployment -- the project, Program.cs, the publish rules the packager enforces, packaging a numbered build with the pondhawk-one CLI, adding it to a mission with a gateway route, pinning and deploying. Also covers what an appliance may rely on at run time (configuration layers, secrets, the mission role for AWS, the gateway's identity token, the local PostgreSQL database, journald logging) and what it must not do. Use when asked to create, scaffold, start or port an appliance for Pondhawk One, to make an app deployable by Pondhawk One, to fix a build the packager refuses, or to verify the identity token in an appliance.
---

# Creating a Pondhawk One appliance

An **appliance** is a .NET application Pondhawk One runs on its instances: an API, a UI, a worker. The
orchestrator installs a numbered build, runs it as a systemd unit, and waits for it to report ready. What
makes an application an appliance is small, and every rule below exists because something on the host
depends on it. Follow them exactly; do not invent extra platform features.

## The rules

| Rule | Why |
|---|---|
| References the NuGet package `Pondhawk.One.Appliance` and calls `builder.AddPondhawkOne()` | It tells systemd the app is ready (`Type=notify`). Without it the start times out and the deployment fails |
| `net10.0`, framework-dependent, **no runtime identifier**, not self-contained, AnyCPU, no ReadyToRun | The host runs it on the image's own .NET, on x86-64 or Graviton. The packager refuses anything else |
| Exactly one `*.runtimeconfig.json` at the root of the publish output | The build starts one way only: `dotnet exec <entry>.dll`, no arguments |
| Native libraries for both `linux-x64` and `linux-arm64`, or none | Any build must run on either architecture |
| Listens on loopback, on a port its settings name (`Urls`) | The gateway forwards to it; nothing else should reach it |
| Logs to the journal with `Pondhawk.Logging.Journald` | logship ships the unit's journal to CloudWatch. No CloudWatch settings, no logging credentials |
| No state on local disk except `/tmp` | The install directory is rebuilt read-only on every deploy; a replacement instance starts empty |
| Every bucket, queue or address it uses is a setting | The image knows none of them; nothing is found by convention |

## Procedure

### 1. The project

```bash
dotnet new web -n Acme.Orders
cd Acme.Orders
dotnet add package Pondhawk.One.Appliance
dotnet add package Pondhawk.Logging.Journald
```

In the `.csproj`, keep `<TargetFramework>net10.0</TargetFramework>` and add
`<InvariantGlobalization>true</InvariantGlobalization>` unless the app needs culture data. **Never** add
`RuntimeIdentifier(s)`, `SelfContained`, `PublishSingleFile`, `PublishAot`, `PublishReadyToRun` or a
`PlatformTarget` other than AnyCPU.

For an existing application: add the two packages, the `Program.cs` lines below, and remove anything in
the table above that breaks a rule.

### 2. Program.cs

```csharp
using Pondhawk.Logging.Journald;
using Pondhawk.One.Appliance;

var builder = WebApplication.CreateBuilder(args);
builder.AddPondhawkOne();                          // readiness, the orchestrator's config files, orderly stop
builder.Logging.ClearProviders();
builder.Logging.AddJournald(LogLevel.Information);

var app = builder.Build();
app.MapGet("/", (IConfiguration c) => Results.Json(new { Appliance = c["ApplianceName"], Build = c["ApplianceBuild"] }));
app.Run();
```

`AddPondhawkOne()` is harmless outside systemd: the app runs under `dotnet run` and in tests without the
orchestrator's files. An app that builds its own host can call the two halves instead:
`AddPondhawkOneFiles()` on its `IConfigurationBuilder` and `AddPondhawkOneLifetime()` on its
`IServiceCollection`.

Do not set a listening address in code. Put a development default in `appsettings.json`
(`"Urls": "http://localhost:5010"`) and let the mission's `Configuration` set the real one.

### 3. What it can rely on at run time

Read [runtime.md](references/runtime.md) before writing anything that touches configuration, secrets,
AWS, authentication or a database. In short:

- **Configuration**, lowest to highest: `appsettings.json` < `environment.json` (the mission's
  `Configuration` for this appliance) < `mission.json` (mission, environment, appliance name, alias,
  build, build date, install root, start time) < `secrets.json` (every secret of the mission) <
  environment variables < command line. Read all of it through `IConfiguration`; no code for secrets.
- **AWS**: `new AmazonS3Client()` with no credentials or region in code. The SDK's default chain finds
  the **mission role**. Never the instance role, never IMDS.
- **Identity**: the gateway authenticates the caller and sends an ES256 token it signs itself. **The
  gateway authenticates; the appliance authorizes.** See [runtime.md](references/runtime.md#the-identity-token).
- **Database**: local PostgreSQL 18, peer authentication over the Unix socket as role `pondhawk`. The
  appliance creates its own database and runs its own migrations at startup.

### 4. Publish and check locally

```bash
dotnet publish -c Release -o ./publish
```

Then check what the packager will check (it refuses, naming the cause):

1. no `includedFrameworks` in the entry's `*.runtimeconfig.json` (not self-contained);
2. `runtimeTarget.name` in `*.deps.json` has no `/<rid>` suffix;
3. under `runtimes/`, a native library for `linux-x64` has its `linux-arm64` twin and the reverse;
4. every managed assembly is AnyCPU, not ReadyToRun;
5. exactly one `*.runtimeconfig.json` at the root, and its assembly is there.

If a package drags in a single-architecture native library, replace the package or add the other
architecture's asset; never pin a runtime identifier to make it go away.

If the appliance has settings an operator types in the console, use the **appliance-config** skill to
write `appliance-config.md` and `appliance-config-schema.json` into the publish output.

### 5. Package, add to the mission, deploy

Read [deploy.md](references/deploy.md). In short: `pondhawk-one package <build> ./publish --appliance
<name>` publishes a numbered, immutable build to the repository; the appliance is added to the mission
(a `Deployments[]` entry and a gateway route) in the console; `pondhawk-one mission latest` pins it;
`pondhawk-one deploy` deploys.

## Verify before saying it is done

- `dotnet build` with no warnings you introduced, and the app answers under `dotnet run`.
- `dotnet publish` output passes the five checks above (or `pondhawk-one package` accepts it).
- After a deploy: the console's fleet status shows the build on every instance and `ready`, and the
  route answers through the gateway. Its logs are in CloudWatch under `/pondhawk/<mission>-<environment>`
  (only Warning and above by default, so a quiet log group is normal).

Report what you could not verify (no repository access, no installation to deploy to) rather than
claiming it works.
