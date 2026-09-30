# Pest Library Threat Model

Status: starter design model; maintainer review pending.
Last assessed: 2026-09-30. Suggested next review: 2026-12-30, or sooner on the
triggers below. Review responsibility: the pest-parser admin team, with
maintainers, crate owners, and site maintainers.

## Overview and Scope

Pest is an open-source Rust parsing library and parser-generation toolchain.
This model prioritizes unauthorized releases, malicious generated or runtime
code, and loss of project ownership. It covers the seven crates published by
[release.sh](release.sh): `pest`, `pest_meta`, `pest_vm`, `pest_generator`,
`pest_derive`, `pest_grammars`, and `pest_debugger`.

Relevant public interfaces include `Parser::parse`, `#[derive(Parser)]`,
`pest_generator::derive_parser`, `pest_meta::parser::parse` and `consume_rules`,
`pest_meta::parse_and_optimize`, and VM/debugger grammar loading. A compromised
library, proc macro, or build dependency executes with its host's privileges;
the library is not an independently isolated service.

In scope are contributions, dependency and tool selection, code generation,
maintainer identities, CI, publication, and downstream trust. The official
pest.rs site and its shareable editor links are adjacent trust boundaries because
users rely on the project's identity. This is not a complete site audit, consumer
application threat model, or inventory of parser vulnerabilities. Existing
[security guidance](SECURITY.md) covers grammar definitions, untrusted parse
input, and resource isolation; those risks remain relevant.

## Design-Stage Method

1. Identify the assets and privileges a proposed feature can affect, including
   execution during builds, not just runtime behavior.
2. Trace inputs, outputs, storage, and administrative operations. Mark each point
   where untrusted data, code, or identity becomes trusted.
3. Apply STRIDE to those boundaries: describe what the attacker wants and the
   concrete path to it, rather than inventing a threat for every category.
4. Separate current controls from assumptions and proposals. Assign prevention,
   detection, recovery, an owner, and a verification step to each important risk.
5. Review the design before granting privileges or publishing an API. Keep
   unresolved questions visible and update the model as the design changes.

## Assumptions and Control Status

The following combines maintainer answers with repository inspection. Private
GitHub and crates.io settings were not independently audited. This document is
not an attestation or a claim that every proposed mitigation is implemented.

| Status | Evidence or assumption |
| --- | --- |
| Maintainer-confirmed | Phishing-resistant MFA/passkeys, protected branches with required review, release-environment approval, and Trusted Publishing restricted to the intended repository/workflow/environment. |
| Maintainer-confirmed | The pest-parser GitHub admin team administers the project. `dragostis` is a crates.io owner who can change publishing settings. This is not a complete owner inventory. |
| Source-observed | The [release workflow](.github/workflows/release.yml) exchanges OIDC identity for a temporary crates.io token and runs the release script in the `release` environment. |
| Source-observed | [CI](.github/workflows/ci.yml) uses read-only repository permissions and checks regenerated meta-grammar source. [CODEOWNERS](.github/CODEOWNERS) assigns `@pest-parser/maintainers`; the file alone does not establish enforced Code Owner approval. |
| Planned | A reviewed bootstrap/release lockfile. [Setup](.github/actions/setup/action.yml) currently regenerates a minimum-version lockfile, [ignore rules](.gitignore) include Cargo.lock, and the release script does not use `--locked`. |
| Planned | Immutable Action pinning, potentially enforced through GitHub policy. Current workflows use version tags and branches; a future platform feature is not a current control. |
| Unverified | All crate owners, manual/emergency publishing paths, approval self-review and administrative bypasses, recovery backups, domain/DNS controls, audit/artifact retention, and artifact provenance. |

The sensitive operational credential named by maintainers is `GITHUB_TOKEN`.
OIDC assertions and temporary publishing credentials also require protection.
Trusted Publishing avoids a long-lived registry token in the documented workflow,
but malicious code in an authorized publishing job can still abuse that identity.

## Assets and Data Sensitivity

| Asset | Sensitivity and protection goal |
| --- | --- |
| A1: source, grammars, generated Rust, release refs and package payloads | Public but integrity-critical. Prevent unauthorized code from becoming an official release. |
| A2: maintainer accounts, crate ownership and publisher configuration | Privileged authority. Preserve legitimate control and recovery independently of any one session. |
| A3: workflow tokens, OIDC credentials and privileged runner state | Confidential credentials and execution context. Avoid disclosure or use outside the approved job. |
| A4: downstream build and runtime environments | Consumer-controlled, potentially sensitive. Malicious proc macros, build scripts, or library code can access host data and permissions. |
| A5: pest.rs, documentation, package identities and announcements | Public authenticity assets. Prevent misleading installation or security advice. |
| A6: private reports, reproductions, crash artifacts and editor contents | May contain confidential input or undisclosed vulnerabilities. Retention is unconfirmed; public issues and share links are not private storage. |

## Actors and Administrative Operations

Untrusted contributors, social engineers, dependency maintainers, and compromised
automation can submit PRs, generated-code changes, updates, report attachments,
commands, or playground links. A legitimate account or successful CI run does not
establish that submitted content is safe.

GitHub admins can change access, rulesets, environments, and workflows. Crate
owners can alter registry ownership and publishing policy. Site and domain
administrators control a separate official identity. Changes to those permissions
and recovery mechanisms are security-sensitive operations in their own right.

## Data Flows and Trust Boundaries

```mermaid
flowchart LR
    subgraph external["External inputs and identities"]
        submissions["PRs, bots, reports, reproductions"]
        upstream["Crates, Actions, tool downloads, submodules"]
        shared["User-supplied editor links"]
    end
    subgraph project["Pest maintainer-controlled workflow"]
        review["Restricted CI and independent review"]
        source["Protected source and generated code"]
        release["Approved release job"]
        admins["GitHub admins and crate owners"]
    end
    submissions -->|TB1| review
    upstream -->|TB2| review
    upstream -->|TB2 executable dependencies| release
    review --> source
    source --> release
    admins -->|TB6 permissions and recovery| source
    admins -->|TB6 publishing policy| release
    release -->|TB3 OIDC exchange and publication| registry["crates.io"]
    registry -->|TB4 package resolution| consumer["Consumer build and runtime"]
    site["Site source, dependencies, Pages and DNS"] -->|TB5| browser["pest.rs browser editor and WASM"]
    shared -->|TB5 query decoding and rendering| browser
    site -->|TB4 installation and release advice| consumer
```

| Boundary | What becomes trusted and what must be checked |
| --- | --- |
| TB1: contribution | PRs and reports enter CI and maintainer machines. Review before executing reproductions; keep them away from personal and publishing credentials. |
| TB2: upstream code | Dependencies, proc macros, Actions and installers execute on trusted hosts. Review identities and updates, not only version numbers. Do not promote untrusted artifacts/caches directly into publishing. |
| TB3: publication | Reviewed source becomes registry packages. Approval must cover the exact source ref, dependency inputs and package contents. OIDC authenticates a workflow, not its output's safety. |
| TB4: downstream adoption | Crate coordinates and official advice influence consumer builds. A publisher lockfile does not control downstream dependency resolution; consumers need their own locking and update policy. |
| TB5: official site | Site assets and shared text enter a browser under the official origin. A pest.rs URL does not endorse user-supplied grammar or input. |
| TB6: administration | Accounts change the other boundaries through ownership, approval and recovery settings. Inventory GitHub and registry authority separately. |

The release script publishes crates sequentially and skips versions already
present on crates.io. Version existence is not proof that a package matches the
approved source. Include partial multi-crate releases in recovery planning.

## Threat Register and Priorities

STRIDE: **S** spoofing, **T** tampering, **R** repudiation, **I** information
disclosure, **D** denial of service, **E** elevation of privilege. Audit evidence
and source/package attribution address R; parser APIs do not provide an identity
or non-repudiation system for consuming applications.

Priorities are qualitative, conditional on the stated attack succeeding. High
means potential downstream compromise or loss of project control, not measured
likelihood. These scenarios are not findings of active compromise. Actions below
are proposed unless listed as confirmed or observed above.

### T1: Maintainer Account Takeover

**Priority:** High. **STRIDE:** S, T, R, I, E. **Owners:** GitHub admins and crate owners.

- **Attacker wants:** legitimate authority to publish malicious crates, change
  Trusted Publishing, or remove legitimate owners.
- **Top paths:** stolen sessions, email/recovery-channel compromise, a compromised
  maintainer workstation or extension, or takeover of an individual registry owner.
- **Mitigations:** inventory and minimize ownership; use independent approval for
  permission/publisher/workflow changes; verify release self-approval and bypass
  settings; secure recovery methods off-repository; remove stale access. MFA does
  not make a stolen authenticated session or an approved malicious change safe.
- **Detection and recovery:** alert on access, publisher and release changes;
  retain audit evidence and establish another authorized recovery contact.
- **Verification:** review settings for every published crate and rehearse recovery
  without publishing or exposing real credentials.

### T2: Social Engineering and Malicious Reproductions

**Priority:** High. **STRIDE:** S, T, R, I, E. **Owners:** admins and reviewers.

- **Attacker wants:** execution on a maintainer machine, approval of malicious
  content, or weakened access controls.
- **Top paths:** fake GitHub/registry support, urgent release requests, forged
  workflow notices, convincing contributor identities, and report attachments
  or shared editor links presented as harmless reproductions.
- **Mitigations:** navigate directly to GitHub and verify the exact request;
  confirm sensitive changes with an independently contacted known maintainer.
  Never supply tokens/recovery codes or approve authentication through an
  unsolicited request. Review reproductions before running them in disposable,
  unprivileged environments. Do not waive review because of urgency or reputation.
- **Detection and recovery:** inspect audit actors and changes, not merely whether
  an event exists. Record suspicious requests privately and revoke access if used.
- **Verification:** rehearse a fake support/release request and document the safe
  reproduction and escalation procedure. Audit logs alone do not authenticate intent.

### T3: Upstream Dependency, Action or Tool Compromise

**Priority:** High. **STRIDE:** T, I, D, E. **Owners:** dependency and release/CI maintainers.

- **Attacker wants:** execution on CI, publishing or consumer hosts, or malicious
  generated/shipped code delivered through a trusted dependency.
- **Top paths:** permitted dependency updates, transitive build scripts/proc macros,
  moved Action tags/branches, compromised tool downloads, or poisoned reused artifacts.
- **Mitigations:** pin reviewed Action commits, including composite and fuzzing
  workflows, or verify an equivalent immutable policy is active; review pin updates.
  Use reviewed lockfiles and `--locked` for bootstrap/release preparation while
  keeping minimum-version compatibility CI separate. Pin/check tool downloads,
  review new dependency identities and executable build code, and add dependency
  auditing. Keep untrusted jobs and artifacts away from publishing authority.
- **Detection and recovery:** investigate unexpected dependency/lockfile changes,
  upstream advisories and package contents; pause releases and replace compromised
  inputs through clean builds. Known-vulnerability scans cannot identify every
  malicious package, and a pinned checksum does not establish benign behavior.
- **Verification:** test dependency-drift failures and publisher isolation. Treat
  the whole OIDC-enabled job as privileged, not just the token-exchange step.

### T4: Downstream Trust and Release Integrity

**Priority:** High. **STRIDE:** S, T, R, I, E. **Owners:** release approvers and crate owners.

- **Attacker wants:** consumers to install malicious code under genuine pest identities.
- **Top paths:** altered generator and matching generated output, moved release
  refs, unreviewed publishing inputs, mismatched package contents, a partial
  multi-crate release, or compromised official installation advice.
- **Mitigations:** independently review generators and generated output; bind
  approval to immutable source and reviewed dependencies. Inspect `cargo package
  --list` and `cargo publish --dry-run` in unprivileged release preparation and
  test the packaged contents. Record source/version/hash relationships and
  provenance where supported; protect release refs. The bootstrap sync check
  detects drift, not coordinated tampering of both source and generator output.
- **Detection and recovery:** inventory affected versions across all seven crates,
  coordinate registry/advisory actions, and publish corrective upgrade guidance.
  Signatures do not make authorized malicious content safe; yanking does not
  uninstall copies or protect every consumer already using an affected lockfile.
- **Verification:** compare approved inputs with package payloads and rehearse
  partial-publication and compromised-release response.

### T5: Typo-squatting and Official-Identity Impersonation

**Priority:** Medium, potentially High if executable code is adopted.
**STRIDE:** S, T, I, E. **Owners:** admins, dependency reviewers and site maintainers.

- **Attacker wants:** installation of a lookalike package or disclosure of credentials.
- **Top paths:** misspelled package/domain names, misleading dependency suggestions,
  copied documentation, fake invitations, and badges/screenshots claiming ownership.
- **Mitigations:** publish exact crate names and canonical repository/registry URLs;
  independently verify new dependency sources and owners, including executable
  transitive dependencies. Use direct navigation for access requests and report
  impersonation through the affected registry or hosting provider.
- **Detection and recovery:** monitor reported lookalikes and incorrect installation
  advice; publish corrections through verified channels. Genuine spelling is not
  protection against takeover of the genuine owner.
- **Verification:** review a harmless lookalike-package proposal and ensure project
  instructions link to canonical locations rather than search results or badges.

### T6: Official Site and Share Links

**Priority:** separate assessment; Medium, potentially High if origin/code is compromised.
**STRIDE:** S, T, I, D. **Owners:** site maintainers and admins; implementation belongs
in [pest-parser/site](https://github.com/pest-parser/site).

- **Attacker wants:** a trusted-looking URL that exposes shared data, freezes a
  visitor's browser, or delivers misleading project instructions.
- **Top paths:** malformed/oversized compressed query data, expensive grammars,
  unsafe rendering changes, compromised site dependencies, or deployment/DNS access.
- **Observed controls and gaps:** the [inspected site snapshot][site-snapshot]
  stores compressed grammar/input in query parameter `g`. Those bytes reach hosting
  and may enter logs/history; compression is not encryption. Output uses text/value
  rendering and parsing has a one-second worker timeout, but main-thread linting,
  formatting and share decoding are separate. A link-length warning is not an
  enforced decoding limit. No XSS was established; the deployed version, headers,
  logging and retention were not verified.
- **Mitigations:** validate share schemas and bound encoded/decoded data; contain
  expensive decoding, linting and formatting rather than just parsing. Preserve
  text-only sinks, replace string evaluation with typed coordinates, and test an
  appropriate Content Security Policy. Warn that share links are public; consider
  fragment-based sharing to reduce server-query exposure, without claiming it
  hides data from page scripts, browser history or recipients. Review site
  dependencies and Pages/DNS ownership separately from crate publishing.
- **Verification:** test harmless HTML-like strings, invalid/oversized payloads,
  timeout coverage and normal editor behavior in a non-credentialed browser context.
  Track site findings independently; this source review is not a live-site audit.

## Incident Response

The [Incident Response Plan](INCIDENT_RESPONSE.md) is the canonical best-effort
procedure for vulnerabilities and project-integrity incidents. It covers immediate
containment, safe investigation, disclosure, release recovery, and maintainer
unavailability without promising response times or remediation.

A coordinating maintainer works with GitHub admins, authorized crate owners, and
site operators according to the affected boundary and available access. Roles
may overlap; documented steps do not establish staffing or tested recovery
readiness. Exercise the plan as capacity permits and keep sensitive contacts,
evidence, and recovery details private.

## When to Update This Document

Review at least quarterly and after an incident or response exercise. Review the
affected boundaries whenever any of the following changes:

- Maintainers, crate owners, recovery contacts, MFA, or administrative privileges.
- Branch/ruleset enforcement, approval bypasses, release environments, publisher
  identity, credentials, or artifact provenance.
- Dependency/Action/toolchain policy, lockfile strategy, registries, executable
  build dependencies, or generated-code workflows.
- Official domains, packages, documentation channels, site deployments, editor
  sharing/storage, or worker boundaries.
- Supported consumer workflows, especially new execution privileges or externally
  supplied grammars and reproductions.

Update evidence and current-versus-planned status, not only threat descriptions.
Record the next review and owners; do not expose private access inventories or
recovery credentials in this public file.

## Evidence and Limitations

Local evidence: [release workflow](.github/workflows/release.yml),
[publication script](release.sh), [CI](.github/workflows/ci.yml),
[setup action](.github/actions/setup/action.yml), [fuzzing CI](.github/workflows/cifuzz.yml),
[CODEOWNERS](.github/CODEOWNERS), [runtime dependencies](pest/Cargo.toml),
[generator dependencies](generator/Cargo.toml), and [derive manifest](derive/Cargo.toml).
Account-policy assertions come from the maintainer interview, not an account audit.
Risk ratings are provisional and no exploitation testing was performed.

Site evidence is pinned to one source revision: [share encoding][site-share],
[editor execution][site-editor], [worker][site-worker], [WASM bindings][site-wasm],
and [deployment][site-deployment]. Future revisions may change these observations.

[site-snapshot]: https://github.com/pest-parser/site/tree/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7
[site-share]: https://github.com/pest-parser/site/blob/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7/static/scripts/shareButton.ts
[site-editor]: https://github.com/pest-parser/site/blob/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7/static/scripts/editor.ts
[site-worker]: https://github.com/pest-parser/site/blob/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7/static/scripts/parser_worker.ts
[site-wasm]: https://github.com/pest-parser/site/blob/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7/src/lib.rs
[site-deployment]: https://github.com/pest-parser/site/blob/8e9229fca6f3040e0a5397cfdc48ee93ef71e1f7/.github/workflows/publish.yml

## Library Security Hardening Checklist

These are verification or implementation tasks, not claims of completed controls.

- [ ] Admins and crate owners review all seven crates' owners and Trusted Publishing
  bindings; document independent approval, offboarding and recovery roles.
- [ ] Verify MFA, required review and release approval, including self-approval and
  admin bypasses. Require appropriate review for ownership rules, workflows,
  installers, manifests, release scripts and generators.
- [ ] Enforce reviewed immutable Action references, including composite and fuzzing
  workflows. Validate any platform pinning policy before relying on it.
- [ ] Establish reviewed bootstrap/release lockfiles and `--locked` checks with
  recorded toolchain inputs; keep minimum-version CI separate.
- [ ] Review dependency identities and build-time execution, add auditable update
  and vulnerability checks, and isolate untrusted jobs/artifacts from publication.
- [ ] Inspect/test package payloads and record source/version/hash relationships;
  rehearse partial-release and compromised-package response.
- [ ] Publish canonical identities, independently verify sensitive requests, and
  document safe reproduction handling without personal/publishing credentials.
- [ ] Site maintainers assess share-link confidentiality, schemas, decoding limits,
  main-thread processing, safe rendering and deployment/domain ownership.
- [ ] Admins and a crate owner rehearse the [Incident Response Plan](INCIDENT_RESPONSE.md),
  including release disablement, recovery and downstream notification; set
  audit/artifact retention and the next review date.