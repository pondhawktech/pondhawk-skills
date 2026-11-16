# Pondhawk Skills

Skills for Claude Code that know the Pondhawk ecosystem: its conventions, its file formats, and the
procedures that keep them right. A Claude Code plugin marketplace -- add it once, then install the plugins
for the products you work on.

## Install

In Claude Code:

```
/plugin marketplace add pondhawktech/pondhawk-skills
/plugin install pondhawk-one@pondhawk-skills
```

`/plugin marketplace update pondhawk-skills` picks up new skills and changes to existing ones.

To try a local checkout instead, add the directory: `/plugin marketplace add ~/repositories/pondhawk-skills`.

## Plugins

### pondhawk-one

For building appliances that Pondhawk One deploys.

| Skill | What it does |
|---|---|
| `appliance` | Creates a Pondhawk One appliance, or makes an existing .NET web app into one, and takes it to a running deployment: the project and `Program.cs`, the publish rules the packager enforces, configuration, secrets, the mission role, verifying the gateway's identity token, the local database, logging, then packaging a numbered build, adding it to a mission with a route, pinning and deploying. |
| `appliance-config` | Writes and maintains an appliance's `appliance-config.md` and `appliance-config-schema.json` -- the documentation the Pondhawk One console shows beside an appliance's configuration, and the JSON Schema it checks that configuration against as it is typed. Finds every option from the code, maps .NET types to the schema, and adds a test that fails the appliance's build when the two drift. |

Claude uses a skill on its own when the task matches -- "document this appliance's configuration", or a
change to the options class -- or ask for it by name.

## Layout

```
.claude-plugin/marketplace.json     the catalogue: every plugin and where it lives
plugins/<plugin>/
  .claude-plugin/plugin.json        name, description, version
  skills/<skill>/SKILL.md           the skill: when to use it, and the procedure
  skills/<skill>/references/        detail the skill loads only when it needs it
```

One plugin per product, so a team installs only what it works on.

## Adding a skill

1. Put it under the plugin for the product it serves, as `skills/<name>/SKILL.md`, with `name` and a
   `description` that says both what it does and when to use it -- the description is what Claude reads
   to decide.
2. Keep `SKILL.md` to the procedure. Conventions, templates and examples go in `references/`, linked from
   it, so they cost nothing until they are needed.
3. Base it on real code in the ecosystem, and prove anything it tells Claude to write -- a test, a
   project file, a command -- before it ships.
4. Bump the plugin's `version` in both `plugin.json` and `marketplace.json`.
5. `claude plugin validate --strict .` and `claude plugin validate --strict plugins/<plugin>` must pass;
   CI runs both.
