# ivan-shared-brain

The shared knowledge base (KB) and skills for Ivan, Nav Thethi's digital twin. One copy of this repo
serves all three Ivan instances. Each instance is its own Hermes profile and reads only the folders
it is allowed to read.

| Instance | Hermes profile | Who talks to it |
| --- | --- | --- |
| 1. Website | `ivan-web` | Public website visitors |
| 2. Nav personal | `nav-personal` | Nav only (Hermes Desktop) |
| 3. Slack | `ivan-slack` | TNT4 staff |

## Layout

The top-level folders are unchanged. Each KB folder now holds one skill folder, because Hermes reads
knowledge as skills: a folder with a `SKILL.md`.

```text
ivan-shared-brain/
  kb/
    public/                          shared by all 3 instances
      ivan-kb-public/
        SKILL.md                     table of contents for the public KB
        references/*.md              the KB files (7 today)
    internal/                        ivan-slack + nav-personal
      ivan-kb-internal/
        SKILL.md                     starter file; Rulebook to be added
        references/
    personal/                        nav-personal only
      ivan-kb-personal/
        SKILL.md                     starter file
        references/
  skills/
    shared/<skill>/SKILL.md          all 3 instances (4 skills today)
    web/<skill>/SKILL.md             ivan-web only (empty today)
    slack/<skill>/SKILL.md           ivan-slack only (empty today)
    nav/<skill>/SKILL.md             nav-personal only (empty today)
```

## Who reads what

| Folder | `ivan-web` | `ivan-slack` | `nav-personal` |
| --- | --- | --- | --- |
| `kb/public` | yes | yes | yes |
| `kb/internal` | no | yes | yes |
| `kb/personal` | no | no | yes |
| `skills/shared` | yes | yes | yes |
| `skills/web` | yes | no | no |
| `skills/slack` | no | yes | no |
| `skills/nav` | no | no | yes |

## How each Hermes profile reads this repo

Each profile lists only its allowed folders under `skills.external_dirs` in its own
`~/.hermes/profiles/<profile>/config.yaml`. `<BRAIN_DIR>` is where this repo is synced on the server.

```yaml
# ivan-web
skills:
  external_dirs:
    - <BRAIN_DIR>/skills/shared
    - <BRAIN_DIR>/skills/web
    - <BRAIN_DIR>/kb/public
```

```yaml
# ivan-slack
skills:
  external_dirs:
    - <BRAIN_DIR>/skills/shared
    - <BRAIN_DIR>/skills/slack
    - <BRAIN_DIR>/kb/public
    - <BRAIN_DIR>/kb/internal
```

```yaml
# nav-personal
skills:
  external_dirs:
    - <BRAIN_DIR>/skills/shared
    - <BRAIN_DIR>/skills/nav
    - <BRAIN_DIR>/kb/public
    - <BRAIN_DIR>/kb/internal
    - <BRAIN_DIR>/kb/personal
```

Check with `hermes -p <profile> skills list`: the skills from these folders show as "external".

What the Hermes documentation says, and why the layout follows it:

- A skill is a folder with a `SKILL.md`, plus optional folders such as `references/`.
- `skills.external_dirs` lists extra folders that Hermes scans for skill folders. Folders that do not
  exist yet are skipped silently, so empty tiers cause no error.
- Ivan sees only the short skill list at first and opens a reference file with
  `skill_view(name, path)` only when a question needs it, so the KB does not fill every prompt.
- External folders are not write-protected. Ivan must not be able to edit skills on `ivan-web` and
  `ivan-slack` (skill editing off, or the synced folder read-only for the Hermes process).

Sources: [Skills system](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills),
[Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles).

## Adding or changing a KB file

1. Put the file in the right tier: `kb/<tier>/ivan-kb-<tier>/references/<name>.md`.
2. Add one row for it to the table in that tier's `SKILL.md`, saying what it covers.
3. Open a PR. Workflow A sends it to Nav for approval; nothing merges without his click.

File names use only letters, digits, `.`, `_` and `-` (Workflow A's naming rule). Keep each KB file
to a few thousand tokens: Ivan loads a reference file whole.

Adding a skill: create `skills/<shared|web|slack|nav>/<skill-name>/SKILL.md` with `name`,
`description` and `version` in its front matter, then open a PR.

## Open items

- Remove `kb/public/Nav Behaviour & Voice.md` from the repo. It is behaviour content (now the
  `nav-behaviour-voice` skill), it sits outside a skill folder so Hermes never loads it, and its
  name breaks the naming rule.
- `website.md`, `podcasts.md` and `smaf-5x5-pillars.md` are held back until they are split into
  smaller topic files (about 195k, 75k and 55k tokens). SMAF 5x5 first.
- Confirm that Workflow A accepts a KB file and its `SKILL.md` row in the same PR.
- Confirm `<BRAIN_DIR>` on the VPS (Workflow S syncs to `/opt/agentic-army-hq/ivan/ivan-kb`).
- `SOUL.md` files are not part of this repo. Each lives in its own Hermes profile folder.
