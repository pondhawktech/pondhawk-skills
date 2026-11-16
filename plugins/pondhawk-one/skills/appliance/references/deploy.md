# From a publish directory to a running deployment

## The CLI

```bash
dotnet tool install --global Pondhawk.One.Cli     # or a local tool manifest
pondhawk-one --help
```

Every command takes `--profile <aws-profile>` (default: the SDK's default chain) and `--repository
<bucket>` (default: the one repository the profile reaches). The profile needs the account's operator
policy, `pondhawk-one-operator-<region>`.

## 1. Package a numbered build

```bash
dotnet publish -c Release -o ./publish
pondhawk-one package <build> ./publish --appliance <name> --profile <profile>
```

- `<name>`: a-z, 0-9 and hyphens, starting with a letter. It is the appliance's name in every mission.
- `<build>`: digits. **A build is written once and never replaced**, even with the same contents. Use the
  next number; CI typically uses its run number.
- The packager refuses a build that breaks the publish rules (SKILL.md, step 4), naming the cause. Fix
  the project; never bypass the check.
- It uploads `appliances/<name>/<name>-<build>.zip` and a manifest holding its SHA-256, plus
  `appliance-config.md` and `appliance-config-schema.json` when the build has them.

## 2. Add the appliance to the mission

A new appliance is added to the mission in the **Pondhawk One console**, on the mission's page. The CLI
pins builds of appliances already in a mission; it does not add one (`Mission ... has no appliance
...`). The mission needs:

- a `Deployments[]` entry: `Name` (the appliance name), `Alias` (its unit name on the instance; usually
  the same), `WaitForStart: true`, and `Configuration` with at least its listening address:

  ```json
  { "Name": "orders", "Alias": "orders", "Build": 1, "Checksum": "…", "Deploy": true, "WaitForStart": true,
    "Configuration": { "Urls": "http://localhost:5010", "Orders": { "Bucket": "acme-orders-prod" } } }
  ```

  Pick a loopback port no other appliance of the mission uses, and not `17000` (the gateway's key
  publication) or the gateway's own port.

- a route in the `Gateway` section, so callers can reach it:

  ```json
  { "Id": "orders", "Match": { "Path": "/orders" }, "Auth": "Bff",
    "Upstream": { "Destination": "http://localhost:5010", "Audience": "orders" },
    "Transforms": { "PathRemovePrefix": "/orders" } }
  ```

  `Auth` is `Bff` (browser sign-in, the default), `Bearer` (API callers with a token from a trusted
  IdP) or `Anonymous`. `/_auth/*` and `/_health` are reserved. An anonymous route may not be a broad
  catch-all over protected ones. The mission is checked by the gateway's own rules when it is saved.

- secrets, if it needs any, on the same page (name and value; stored encrypted).

## 3. Pin and deploy

```bash
pondhawk-one mission latest --appliance <name> --mission <mission>-<environment>   # or a build number
pondhawk-one deploy --mission <mission>-<environment>
pondhawk-one status --mission <mission>-<environment>
```

- Pinning records the build number and its checksum together; a mission never points at "latest".
- `deploy` copies the mission into `deployments/plans/` with a new deployment id; every instance picks
  it up. Behind a load balancer it rolls out a few instances at a time (`--concurrency`).
- `pondhawk-one rollback --mission …` deploys the plan before the one in force.
- `status` shows each instance's deployment, builds and result (`ready` or the failure).

## When a deployment fails

- **Start timed out**: the appliance never reported ready. Check that `AddPondhawkOne()` is called
  and that startup (migrations, a failing dependency) finishes within the mission's
  `WaitForStartSeconds`.
- **Refused before install**: the build's runtime is not in the image's set, or the checksum doesn't
  match. Repackage under a new build number and pin it.
- **Its own errors**: the installation's log group, `/pondhawk/<mission>-<environment>`, stream per host.
