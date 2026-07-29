# Relevance Rules (Inclusion Criteria)

These rules define which entries are included in OpenPolitik Phase 1.
The goal is a consistent, traceable, and source-backed dataset.

## 1) General must-have criteria

An entry is only included if **all** of the following are met:

1. **Scope fits**: The entry belongs to `person`, `party`, or `organization` and has a connection to Germany.
2. **Public relevance**: The person or organization holds a public political mandate, is a candidate, or has a demonstrably political function.
3. **Official profile**: There is at least one official social media profile, or an officially confirmed web presence as a fallback.
4. **Verifiable sources**: `sources` contain reliable, public URLs.
5. **Clean references**: References (`party`, `roles`, `profiles[].platform`) are valid and resolvable.

## 2) Entity-specific inclusion

## People (`type: person`)

Included are office holders, candidates, and relevant former office holders.

Include a person if at least **one** of the following applies:

- Member of the European Parliament.
- Member of the German Bundestag.
- Member of a state parliament (`Landtag`).
- Member of a municipal representative body or comparable municipal mandate, such as a district council, city council, municipal council, or regional assembly.
- Ran directly for the European Parliament, the Bundestag, or a state parliament.
- Ran as the lead candidate on a list for the European Parliament, the Bundestag, or a state parliament.

Former members are also allowed if their membership in one of the bodies listed above was in effect or ended in 2025 or later.

In justified cases, the following may also be included:

- former office holders who still have clear public political relevance,
- people with more than one of the roles listed above, with the most relevant current role used as the main reason for inclusion.

Do not include:

- purely private individuals without a mandate, candidacy, or political function,
- people without a connection to the European Parliament, Bundestag, state parliaments, or a municipal representative body / comparable municipal mandate,
- fan, satire, or clearly unofficial accounts,
- people who are only relevant to bodies or institutions outside the political electoral and mandate system.

## Parties (`type: party`)

Include a party if at least **one** of the following applies:

- represented in the European Parliament,
- represented in the Bundestag,
- represented in at least one state parliament,
- linked to a relevant person or organization with nationwide relevance.

Do not include:

- short-lived projects without demonstrable political activity,
- parties without a verifiable official presence.

## Organizations (`type: organization`)

Include political organizational units with nationwide relevance, in particular:

- federal ministries,
- parliamentary groups in the Bundestag,
- party-affiliated federal organizations with an official political function,
- European institutions with a direct connection to Germany,
- state ministries and state parliamentary groups when they are relevant to federal politics.

Not prioritized in Phase 1:

- purely local sub-units without a nationwide role,
- informal initiatives without a clear institutional status.

## 3) Source standard (`sources`)

- **People**: at least 2 sources, or at least 1 primary source (for example, Bundestag, ministry, party).
- **Parties/organizations**: at least 1 primary source.
- A social profile counts as official if at least one of the following applies:
  - linked from an official website,
  - confirmed by an official verified source,
  - clearly official on the platform itself (for example, verified) and backed by a source.

## 4) Backlog prioritization

If many candidates are open, prioritize in this order:

1. Federal level before state level.
2. Active office holders before former ones.
3. Fully documented entries before incomplete ones.
4. Entities with multiple official profiles before entries without a profile.

## 5) Maintainer decision workflow

1. **Scope check**: verify the entity type and the connection to Germany.
2. **Relevance check**: map the political function against the rules above.
3. **Profile check**: validate the official account / web presence.
4. **Source check**: is the minimum standard for `sources` met?
5. **Merge decision**:
   - `accept`: all criteria are met,
   - `needs-info`: data or sources are incomplete,
   - `reject`: clear exclusion criteria apply.

## 6) Edge cases

- **Youth organizations**: only with a clear federal structure and an official political role.
- **Dual roles** (party + office): model as one `person`, represent roles in `roles`.
- **Inactive accounts**: may remain if historically relevant and correctly marked as inactive (a future field may be added).


