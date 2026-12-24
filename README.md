# Media

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

Media makes supported files safe, accessible, reusable and accountable: an optional Nuxt 4 layer over a framework-independent core for personal and organisational media libraries.

**Status: target contract only. Nothing is implemented or released, and nothing here can be installed.**

## Capabilities

- Verified upload and isolated processing of JPEG, PNG, WebP, AVIF and HEIC images, PDF, plain text, CSV and Markdown.
- Immutable revisions, safe renditions, alternative text, rights and consent declarations.
- Private, group and public delivery with current permission checks.
- Reference-aware reuse and retirement, allowances, holds, revocation and erasure.
- Optional library, picker, upload, detail and administration components.

It does not store bytes itself, decide permissions, scan for threats, run moderation cases or publish content. Video, audio, SVG, HTML and office files are excluded.

## Installation and integration

[CONTRACT.md](CONTRACT.md) is the integration document: *Installation and composition* and *Ports the host supplies* for hosts, *Service operations* and *HTTP API* for consumers, *Consumer obligations* and *Test substitutes* for developing before the implementation exists. The host needs Nuxt 4, PostgreSQL 18, Storage and isolated processing workers.

## Dependencies

Required: Storage, Identity, Authentication, Authorisation, Content Security, Clock, UUID Generator, Cryptographic, Error Normalisation and File Library. Optional capabilities and infrastructure are listed in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json).

## Documents

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract |
| [AGENTS.md](AGENTS.md) | Instructions for implementers and agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [RESOURCES.md](RESOURCES.md) | External authorities |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [docs/design.md](docs/design.md) | Superseded legacy note |
| [LICENSE](LICENSE) | Licence |
