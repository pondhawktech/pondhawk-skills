# What an appliance can rely on at run time

How the host runs an appliance, and how the appliance reaches its settings, secrets, AWS, callers'
identities and its database.

## How it runs

- One systemd system unit per appliance, `pondhawk-appliance@<alias>.service`, `Type=notify`, from one
  template. There are **no per-appliance unit settings**: nothing in a build or a mission changes the
  command, the user or the sandbox.
- The command is always `/usr/bin/dotnet exec <InstallDir>/<entry>.dll`, with no arguments.
- Every appliance of a mission runs as the user `pondhawk`. Appliances trust each other: they share the
  user and every secret.
- The install directory is the orchestrator's, read-only to the appliance, and rebuilt on every
  deployment. The appliance writes only to its `PrivateTmp` (`/tmp`), the database and S3.
- Stop: systemd sends SIGTERM; `AddPondhawkOne()` turns it into a normal host shutdown, with the host's
  `ShutdownTimeout` a little under systemd's 30 s. Finish in-flight work within that.

## Configuration

```
appsettings.json < environment.json < mission.json < secrets.json < environment variables < command line
```

| Source | Holds |
|---|---|
| `appsettings.json` | The appliance's own defaults, shipped in the build |
| `environment.json` | The mission's `Configuration` object for this appliance, typed in the console |
| `mission.json` | Supplied by the orchestrator: `MissionName`, `Environment`, `DeploymentId`, `ApplianceName`, `ApplianceAlias`, `ApplianceBuild`, `ApplianceBuildDate`, `ApplianceRoot`, `ApplianceStartTime` |
| `secrets.json` | Every secret of the mission, decrypted at each run into `/run` (never disk). The file `PONDHAWK_ONE_SECRETS_FILE` names |

- Bind options the usual way (`builder.Services.Configure<OrdersOptions>(builder.Configuration.GetSection("Orders"))`).
- A secret is just a key: `builder.Configuration["Smtp:Password"]`. Never read the secrets file
  yourself, never log a secret.
- The files are read once at start. A changed setting or secret is a new deploy, which restarts the
  appliance.
- Every external name (bucket, queue, URL, connection target) is a setting. Do not derive one from the
  mission or environment name.

## AWS: the mission role

- Construct clients with no credentials and no region: `new AmazonS3Client()`,
  `new AmazonSQSClient()`. The unit's `AWS_CONFIG_FILE` gives the SDK the region and a
  `credential_process` for the mission role's credentials, refreshed by the orchestrator.
- The mission role has only what the mission's appliances need. A call that is denied is fixed in the
  mission role's policy, not in code.
- IMDS is blocked for appliances. Never call it, never configure an instance-role fallback.
- No mission role means no AWS credentials; an appliance that needs no AWS needs nothing.

## The identity token

On an authenticated route (`Bff` or `Bearer`), the gateway drops the caller's `Authorization` and
`Cookie`, and sends its own JWT in `Authorization: Bearer`:

| Claim | |
|---|---|
| `iss` | `http://127.0.0.1:17000` (the gateway's key-publication URL) |
| `aud` | The route's `Upstream.Audience`, by default the route's `Id` |
| `sub`, `idp` | The caller's subject, and the issuer of their IdP: `sub` is unique only within `idp` |
| `roles`, `scope` | From the IdP profile's claim mapping |
| `tenant`, `preferred_username`, `given_name`, `family_name`, `email` | When mapped and present |
| `auth_method` | `bff` or `bearer` |
| `correlation_id`, `jti`, `iat`, `nbf`, `exp` | Lifetime 60 s by default, minted per request |

It is signed **ES256**; the public keys are at `http://127.0.0.1:17000/.well-known/jwks.json`, on a
loopback listener systemd holds. Verify it with `Microsoft.AspNetCore.Authentication.JwtBearer`
(`dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer`):

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        var gateway = builder.Configuration["Gateway:Issuer"] ?? "http://127.0.0.1:17000";
        o.Authority = gateway;
        o.RequireHttpsMetadata = false;        // loopback only; the payload is a public key
        o.MapInboundClaims = false;            // keep "sub", "roles", "scope" as the gateway wrote them
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = gateway,
            ValidAudience = builder.Configuration["Gateway:Audience"] ?? "orders",
            ValidAlgorithms = [SecurityAlgorithms.EcdsaSha256],
            RoleClaimType = "roles",
            NameClaimType = "preferred_username",
        };
    });
builder.Services.AddAuthorization();
// ...
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/orders", ...).RequireAuthorization(p => p.RequireRole("orders-reader"));
```

Tested against a stand-in key server: a valid token with the role gets 200, without it 403; a wrong
audience, another key or no token get 401.

- **The gateway authenticates; the appliance authorizes.** Decide what the caller may do from `roles`
  and `scope`; never trust a header for identity.
- Give every route to one appliance the same `Audience` in the mission, so the appliance validates one
  audience whether the caller came by `Bff` or `Bearer`.
- On an `Anonymous` route there is no token, and the caller's `Authorization` is dropped. The gateway
  still strips forgeable identity headers (`X-Forwarded-User`, `Remote-User` and the like) and sets
  clean `X-Forwarded-For/Proto/Host`.
- On a `Passthrough` route there is no token either, but the caller's `Authorization` arrives
  unchanged: for an appliance that checks credentials of its own, such as an identity provider
  (`client_secret_basic`, access tokens it issued). There, never read `Authorization` as the
  gateway's token. The gateway's own cookies and the forgeable identity headers are still dropped.
- A route with `Match.Hosts` sends the request's own `Host`, one of the names it lists, so the
  appliance can build URLs from it. A route without sends `Host: localhost:<port>`. Never build URLs
  from `X-Forwarded-Host`.
- The appliance listens on plain http on loopback. TLS ends in front of the gateway, and an https
  destination is refused.
- Under `dotnet run` there is no gateway; test authorized endpoints with tokens your tests mint, or
  leave them anonymous in development only.

## The database

- Local PostgreSQL 18, **peer authentication** over the Unix socket, as the shared role `pondhawk`
  (which has `CREATEDB`). With Npgsql: `Host=/var/run/postgresql;Username=pondhawk;Database=orders`. No
  password exists or is needed. Take the connection string from a setting so development can differ.
- The appliance **creates its own database** if it is missing (connect to `postgres`,
  `CREATE DATABASE orders`) and **runs its own migrations at startup**, before it reports ready.
- During a fleet rollout old and new builds run side by side against their own instances' databases;
  migrations must tolerate the previous build still running.
- An installation can run without a local database (`LocalDatabase: false`, on any multi-instance
  fleet). An appliance that needs one says so; it must fail at start, clearly, when the socket is
  missing.
- A local VM always has a local database. It is backed up when the VM uses an AWS emulator (such as
  Floci) and not with Roles Anywhere.

## Logging

```csharp
builder.Logging.ClearProviders();
builder.Logging.AddJournald(LogLevel.Information);
```

Structured events become journal fields; logship ships the unit's journal to the installation's log
group `/pondhawk/<mission>-<environment>`. No CloudWatch settings, no credentials for logging.

## Not available

- No per-appliance user, unit setting, port reservation or sandbox change.
- No starting processes as services, no systemd user units, no cron.
- No container, script or native executable as the appliance.
- No writing to the install directory; no files that must survive a restart outside the database and S3.
- No AWS Secrets Manager or Parameter Store: secrets come from the mission.
