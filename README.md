# OpenPolitik Data

Open, structured political data for Germany.

This repository contains the canonical OpenPolitik dataset in YAML format.
The goal is to make publicly available political information reusable for developers, journalists, researchers, and civic tech projects.

## Scope (Phase 1)

The initial dataset focuses on official social media profiles of:

- People (members and candidates of the European Parliament, Bundestag, state parliaments, and municipal representative bodies such as district councils, city councils, municipal councils, or regional assemblies)
- Parties
- Parliamentary groups
- Ministries

## Principles

- Facts over opinions
- Publicly verifiable sources
- Stable identifiers
- Normalized entities (link by ID instead of duplicating data)
- Transparent changes via Git

## Repository Structure

```text
.
├── people/
├── parties/
├── organizations/
├── platforms/
├── roles/
├── examples/
├── schemas/
├── docs/
├── LICENSE.md
└── README.md
```

## Data Format

The canonical source format is YAML.
Each entity lives in its own file and is referenced by ID.

### Example (`people/max-mustermann.yaml`)

```yaml
id: max-mustermann
type: person
name: Max Mustermann
country: de
party: spd
roles:
  - member-of-bundestag
profiles:
  - platform: instagram
    username: maxmustermann
    url: https://instagram.com/maxmustermann
sources:
  - https://www.bundestag.de/
```

## Conventions

- `id`: kebab-case, stable, unique
- `type`: one of `person`, `party`, `organization`, `platform`, `role`
- `profiles[].platform`: references a file in `platforms/`
- `party`, `roles[]`: references IDs from `parties/` and `roles/`
- `sources`: list of public URLs for traceability

## Validation (Planned)

Validation will check:

- Required fields by entity type
- Unique IDs
- Valid references between entities
- URL shape for profile links

## Licensing

| Component | License |
| --- | --- |
| Data | Open Database License (ODbL) 1.0 |
| Documentation and helper code | MIT License |

See `LICENSE.md` for details.

## Contributing

Contributions are welcome:

- Add missing entities
- Fix incorrect profile URLs
- Improve sources and references
- Extend schema and validation rules
- Follow the relevance criteria in `docs/relevanz-regeln.md`

Please keep changes factual, source-backed, and minimal per commit.

---

OpenPolitik is an independent community project and is not affiliated with any government institution or political party.
