# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned. Reviewed 2026-12-24.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Media conceptual design | Ownership, behaviour, interfaces and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/media/capability-record.md) |
| Media descriptor | Interface identifiers and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/media/artefact.json) |
| Architecture Standard | Applicable requirements | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Applicable requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Applicable requirements | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Applicable requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Applicable requirements | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Privacy Standard | Applicable requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Security Standard | Applicable requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| TypeScript Package Standard | Applicable requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Presentation Standard | Applicable requirements | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Information architecture | Shared values and error exchange | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Installation architecture | Installation-local identity and sharing | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0004 | Documentation Placement | [ADR-0004-documentation-placement.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0008 | Continuous Development and Layer Integration | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless Capability Layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation Style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Trivial Composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Development Toolchain Baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Technical specifications

Referenced by edition; the publishers' pages were not retrieved when this contract was written.

| Entry | Kind | Relied on for | Reference |
|---|---|---|---|
| HTTP semantics | Normative | Methods, ranges, status codes | [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) |
| Content-Disposition | Normative | Attachment names | [RFC 6266](https://www.rfc-editor.org/info/rfc6266/) |
| Problem details | Normative | HTTP error bodies | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| UUIDs | Normative | Identifiers | [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) |
| Timestamps | Normative | Instants | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| Language tags | Normative | Metadata language | [BCP 47](https://www.rfc-editor.org/info/bcp47/) |
| UTF-8 | Normative | Text intake | [RFC 3629](https://www.rfc-editor.org/info/rfc3629/) |
| CSV | Normative | CSV parsing | [RFC 4180](https://www.rfc-editor.org/info/rfc4180/) |
| Markdown media type | Normative | Markdown intake | [RFC 7763](https://www.rfc-editor.org/info/rfc7763/) |
| JPEG | Normative | Image validation | [ITU-T T.81](https://www.itu.int/rec/T-REC-T.81) |
| PNG | Normative | Image validation | [PNG specification](https://www.w3.org/TR/png/) |
| WebP | Normative | Images and renditions | [RFC 9649](https://www.rfc-editor.org/info/rfc9649/) |
| AVIF | Normative | Image validation | [AVIF specification](https://aomediacodec.github.io/av1-avif/) |
| HEIF | Normative | HEIC containers | [ISO/IEC 23008-12](https://www.iso.org/standard/83650.html) |
| HEVC | Normative | HEIC coding | [ITU-T H.265](https://www.itu.int/rec/T-REC-H.265) |
| PDF | Normative | PDF validation | [ISO 32000-2](https://www.iso.org/standard/75839.html) |
| WCAG 2.2 | Normative | Presentation, level AA | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| Alternative text | Informative | Alt and decorative images | [WAI images tutorial](https://www.w3.org/WAI/tutorials/images/) |
| Application security verification | Normative through the Security Standard | Security baseline | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) |
| Nuxt layers | Informative | Layer composition | [Nuxt layers](https://nuxt.com/docs/getting-started/layers) |

## Related public contracts

Informative. Published contracts consumed or checked for compatibility. Where an owner publishes none, the design entry stands in. They do not add to this contract.

| Entry | Used for | Verified reference |
|---|---|---|
| Storage contract | Files facet and source evidence | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) |
| Identity contract | Standing and scope | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authentication contract | Caller assertion | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Authorisation contract | Decisions and permission declarations | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Content Security contract | Eligibility facet | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| Clock contract | Time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator contract | Identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic contract | Digests | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Error Normalisation contract | Errors | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| File Library contract | Attachment values | [CONTRACT.md](https://github.com/nuxt-layers/file-library/blob/master/CONTRACT.md) |
| Configuration contract | Settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Audit contract | Evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Privacy contract | Source owner port | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Reporting contract | Report source | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Location contract | Source owner port | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/master/CONTRACT.md) |
| Publisher contract | Asset resolver port | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Subscription contract | Entitlement (no Media facet yet) | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| Legal Compliance contract | Constraints and holds | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Scheduler contract | Tasks | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Message Queue contract | Relay | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Logging contract | Diagnostics | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability contract | Signals | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Caching contract | Cache | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| Profile contract | Uploader display | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| Localisation contract | Translation | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Workflow contract | Approval outcomes | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Metadata contract | Shared vocabulary | [CONTRACT.md](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md) |
| Integrations contract | External exchange | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| IAM Integration contract | Suite composition | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| UI contract | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Theme Manager contract | Semantic presentation theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Moderation design | Case intake and decisions | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/moderation/capability-record.md) |
| Search design | Source projection | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/search/services-record.md) |
| Metadata design | Vocabulary | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/metadata/capability-record.md) |
