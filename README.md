# Unraid templates

What Community Applications reads to list my plugins and containers. The apps themselves live in their own repositories.

| App | Kind | Source |
|---|---|---|
| Unrest | Plugin | https://github.com/ragequitninja/unrest |

## Layout

| Path | What |
|---|---|
| `ca_profile.xml` | Who I am, shown beside the apps |
| `plugins/` | One file per plugin |
| `templates/` | One file per Docker container, when there is one |

## Adding an app

1. Add its file to `plugins/` or `templates/`. The [field reference](https://ca.unraid.net/submit/help/xml-field-reference) says what each tag takes.
2. Add it to the table above.
3. Push, then run Validate and Scan at https://ca.unraid.net/submit/new. A plugin also has to be approved before it is listed.

Icons and screenshots have to be on GitHub or another host the field reference allows.
