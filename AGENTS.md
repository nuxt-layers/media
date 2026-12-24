# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundary

Build Media, `@nuxt-layers/media`, to [CONTRACT.md](CONTRACT.md) and the approved design (entry *Media conceptual design*). Media owns media records, revisions, safety and disclosure state, allowance admission, use reservations and retirement. Storage owns the bytes. [docs/design.md](docs/design.md) is superseded background and governs nothing.

### Implementation responsibilities

- Every entry point, type, operation, route, limit, permission, error, event, port and provided facet in the contract.
- A framework-independent core (ADR-0019); the Nuxt layer, HTTP routes and presentation are adapters over it, and core never imports presentation.
- Owned PostgreSQL schema `media` with row-level security, additive migrations, a transactional outbox and durable jobs.
- A storage register, threat model and test specification before production code; contract and acceptance tests first, including the scenarios of *Test substitutes*.
- `capability.json`, `infrastructure-requirements.json` and the contract's status move from target to implemented only for what is implemented and verified, in the same pull request.

### Never add

Physical byte storage, a second byte reservation ledger or direct object-store access; local groups, roles, grants or memberships; a scanner, moderation case workflow, search engine or publication records; fetching of remote addresses; video, audio, SVG, HTML or other excluded formats; a fail-open or in-memory fallback in production.

### Contract obligations

- The contract is the public interface. Change it and the design together, and keep changes compatible as *Compatibility and versioning* requires. Keep `MediaFilesV2` unchanged.
- Consume providers only through their published contracts. A receiving port is Media's need, not a claim about a provider; settle *Open reconciliations* with the owners and never invent their interfaces.
- Refuse on missing, stale or unknown safety, access, time or constraint evidence.

### Conventions

- British English in prose; lower camel case fields; codes, events, permissions and settings prefixed `media.`.
- Keep files, keys, signed grants, filenames, personal claims and scanner findings out of logs and events.
- Dependencies, codecs and delegates: permissive licences only, with licence, patent and SBOM review; see the HEIC item under *Open reconciliations*.
- Keep [toolchain.json](toolchain.json) as recorded; run toolchain sync only when authorised and when a package manifest first exists.

### Verification

Prepare checks for every item under *Acceptance* in the contract. Tests and builds run in CI or by the owner; report what was not executed. Never present unit tests or substitutes as integrated acceptance.
