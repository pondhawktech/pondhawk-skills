# Shape of appliance-config.md

The console renders this beside the configuration editor, in a pane perhaps a third of the width, next
to an editor that already shows each option's description on hover. So it is not a reference manual:
it is what someone configuring the appliance for a mission needs that the schema cannot tell them.

Rendering rules worth knowing:

- Standard Markdown with tables, fenced code blocks and lists.
- **Raw HTML is shown as text**, not rendered. Do not use it.
- Links open in a new window, and only `http`, `https` and `mailto` links go anywhere. A relative link
  goes nowhere -- there is no site for it to be relative to.
- No images from the repository: the file is shown on its own, without the files around it.

## Sections

Use these, in this order, and leave out any that would be empty.

```markdown
# <Appliance name>

One short paragraph: what the appliance does, and what it needs around it (a database, a queue, a
bucket, a gateway in front of it).

## Options

| Option | Required | Meaning |
|---|---|---|
| `ListeningPort` | no | The port it listens on. Defaults to 8000. |
| `DbConnectionTemplate` | yes | SQL Server connection string for the source database. |

Every option in the schema, in the order someone would set them. Keep "Meaning" to a line; the editor
shows the full description on hover.

## Supplied by Pondhawk One

Only if the appliance reads any of the keys the agent writes to mission.json: name them, and say
not to set them here.

## Example

A complete configuration for a typical deployment, in a `json` code block, that validates against the
schema. Realistic values; placeholders in angle brackets for anything secret.

## How options work together

Interactions the schema cannot express: an option that only matters when another is set, two that must
agree, a timeout that must stay below another system's.

## Worth knowing

The mistakes people make with this appliance's configuration and what they look like when they happen
-- the symptom, so it can be recognised. Environment differences (development machine versus
production). Anything about a section handed to a library, with a link to that library's documentation.
```

## Style

- Plain, direct sentences. Say what to do, and why when the why is not obvious.
- Name options in code spans, exactly as spelled in the schema.
- Describe the build this file ships with. No history ("used to", "was renamed from"): the file is read
  for one build, and the previous build's reader has the previous file.
