# Pest Incident Response Plan

This document describes the best-effort process for responding to suspected security vulnerabilities and project-integrity incidents affecting pest and its associated crates.

pest is maintained primarily by a solo maintainer with limited availability. This plan is therefore guidance rather than a service-level agreement. It does not guarantee acknowledgment, investigation, remediation, or disclosure within any fixed period. Response times may vary substantially depending on maintainer availability, the complexity and severity of the issue, and whether contributors are available to help.

The goals of this plan are to:

- handle vulnerability reports carefully and responsibly;
- protect users while avoiding unnecessary disclosure of sensitive details;
- prioritize limited maintenance time according to risk;
- provide a repeatable process without creating commitments the project cannot reliably meet; and
- coordinate fixes and disclosure when reasonably possible.

The process may be shortened, reordered, or adapted as circumstances require.

See [SECURITY.md](SECURITY.md) for reporting and supported-version policy, and
[THREAT_MODEL.md](THREAT_MODEL.md) for the assets, trust boundaries, and threats
that inform this plan. A documented procedure is not a guarantee of tested
recovery capability.

## Scope

This plan applies to suspected vulnerabilities in pest-maintained code, including published crates contained in this repository.

It also covers suspected compromise of project accounts, publishing workflows,
release artifacts, and upstream build inputs. Incidents involving the official
site or distribution channels should be coordinated with their operators. This
does not imply control over third-party services or a comprehensive infrastructure
response capability.

A defect is generally considered a security vulnerability when it is plausibly exploitable and has a meaningful negative impact on confidentiality, integrity, or availability.

Not every panic, denial-of-service possibility, unexpected parse result, or unsafe use is necessarily a vulnerability. Security impact depends on factors such as:

- whether untrusted input can trigger the behavior;
- whether affected applications are expected to enforce resource limits;
- whether the behavior violates a documented security boundary;
- the amount of attacker-controlled computation or memory required;
- whether exploitation requires unusual or unsupported use of an API; and
- whether the root cause is in pest, an application using pest, or a third-party dependency.

Suspected active compromise may need containment before its root cause or security
classification is confirmed. Use the immediate-response path below when appropriate.

## Roles and Authority

Identify a coordinating maintainer when someone is available to take that role.
Day-to-day investigation may still fall to a single maintainer; the following
roles identify authority, not guaranteed staffing or response times.

| Role | Responsibilities within their verified access |
| --- | --- |
| Coordinating maintainer | Track evidence, decisions, next steps, and disclosure; request help as needed. |
| pest-parser GitHub admins | Manage repository and organization access, workflows, and release-environment controls. |
| Authorized crates.io owners | Review crate ownership and Trusted Publishing settings; coordinate registry actions and yanks where appropriate. |
| Site, hosting, or DNS operators | Contain affected deployments and recover official-site or domain control. |

Roles may overlap, and GitHub administration does not automatically confer
registry or domain access. Verify current permissions through known channels.
Keep recovery contacts and credentials private, and preserve legitimate recovery
access when revoking compromised access. Seek independent review when available;
urgency is not a reason to bypass existing approval requirements.

## Immediate Response to Suspected Compromise

For account takeover, unauthorized publication, or other ongoing harm, consider
these steps before completing the ordinary vulnerability investigation:

1. Verify the report through direct navigation and an independently contacted
   known maintainer. A familiar account or audit-log entry does not prove benign
   intent. If project channels may be compromised, contact GitHub, crates.io, or
   the hosting provider through independently verified official channels.
2. Ask the appropriate authority to pause affected release/deployment paths and
   running or pending privileged jobs. Revoke affected sessions or credentials
   and disable compromised publisher access as appropriate, preserving recovery
   access. Disabling future OIDC exchanges does not necessarily invalidate tokens
   already issued or undo changes already made.
3. Preserve available evidence alongside containment: UTC timestamps, workflow
   run IDs, source refs and hashes, package names/versions/hashes, and permission
   or publisher-policy changes. Do not delay urgent containment for exhaustive
   collection, or delete evidence as a default cleanup step.
4. Identify affected users and artifacts, then choose a disclosure strategy and
   recovery path. Record what is confirmed, what remains uncertain, and who can
   take the next action. Token expiry alone does not resolve persistent compromise.

| Scenario from the threat model | Focus of containment and investigation |
| --- | --- |
| Account or publisher takeover (T1) | GitHub admins and crate owners check unauthorized access, policy changes, and publications; use independent recovery channels if needed. |
| Social engineering or malicious reproductions (T2) | Stop executing supplied material or approving requests; assess exposure on any machine or account already used. |
| Upstream or release compromise (T3, T4) | Pause affected publishing; identify executable dependencies, Actions, package payloads, and all partially published versions. |
| Typo-squatting or impersonation (T5) | Preserve package/domain identifiers, report through the provider, and correct misleading installation guidance through verified channels. |
| Official site or hostile share link (T6) | Involve site operators; assess deployed assets, domain control, and browser-side exposure without assuming every report is an injection vulnerability. |

Maintain a small private incident record as useful: report reference; coordinating
and authority roles; confirmed facts versus hypotheses; affected versions and
evidence references; containment actions and decisions; next action and owner;
advisory and recovery status. Do not put tokens, recovery codes, confidential
inputs, or sensitive share URLs in public issues or this document.

## Guiding Principles

1. **Best effort, not guaranteed response times**  
   Reports will be handled as maintainer availability permits. There is no guaranteed acknowledgment or remediation deadline.

2. **Risk-based prioritization**  
   Issues with credible, severe, and broadly applicable impact take priority over speculative, low-impact, or highly constrained issues.

3. **Minimal necessary coordination**  
   The response process should remain proportional to the issue. Administrative work should not unnecessarily delay investigation or remediation.

4. **Coordinated disclosure when practical**  
   The preferred approach is to prepare a fix privately and publish it together with an advisory. Public disclosure before a fix may be appropriate when the issue is already public, actively exploited, or unlikely to receive a timely fix.

5. **Community assistance is welcome**  
   Trusted contributors, reporters, and downstream users may be asked to help reproduce, investigate, test, document, or remediate an issue.

6. **No embargo guarantees**  
   The project may attempt to coordinate an embargo, but cannot guarantee a particular embargo period or release date.

## Disclosure Strategies

Depending on the circumstances, one of the following approaches may be used.

### Advisory With a Fix

This is the preferred approach when practical:

1. investigate the report privately;
2. prepare and test a fix;
3. release corrected crate versions; and
4. publish the security advisory at approximately the same time.

### Advisory Before a Fix

An advisory may be published before a fix is available when:

- the vulnerability is already public;
- there is credible evidence of active exploitation;
- users would benefit from mitigations or warnings before a fix can be prepared;
- a fix is unlikely to be available within a reasonable period;
- the affected behavior cannot be safely fixed without substantial design work; or
- maintainer availability makes a coordinated release impractical.

The public advisory should clearly state that no fix is currently available and describe any known mitigations without unnecessarily providing exploitation instructions.

### Public Issue Handling

If a suspected vulnerability is first reported publicly, sensitive technical details may be removed or moved to a private advisory when possible. However, information that has already been published should be treated as public.

The response should focus on assessing impact, providing mitigations where possible, and deciding whether an accelerated advisory or release is warranted.

## Phase One: Intake and Initial Assessment

### 1. Receive the Report

Reports should preferably use the [private reporting channel in SECURITY.md](SECURITY.md#reporting-a-vulnerability). If that channel may be compromised, follow the independent-contact guidance in [Immediate Response to Suspected Compromise](#immediate-response-to-suspected-compromise).

A reporter should include, where possible:

- the affected crate or component;
- affected versions;
- a description of the security impact;
- the conditions required to trigger the issue;
- a minimal reproducer or proof of concept;
- expected and actual behavior;
- relevant platform or compiler information;
- suggested mitigations or fixes, if known; and
- whether the issue has already been disclosed elsewhere.

Reports lacking this information may require more time to assess.

### 2. Acknowledge When Possible

The maintainer should acknowledge receipt when reasonably possible, but no fixed response time is promised.

An acknowledgment does not mean that:

- the report has been confirmed;
- the behavior has been accepted as a vulnerability;
- a fix will be developed;
- a particular disclosure timeline has been accepted; or
- a CVE will be requested.

Automated GitHub notifications or status changes may serve as acknowledgment when a personal response is not immediately practical.

### 3. Perform an Initial Screening

The initial assessment should determine:

- whether the report concerns pest-maintained code, accounts, publication, or official distribution channels;
- whether the reported behavior is reproducible or otherwise credible;
- whether untrusted input can reach the affected code;
- whether there is plausible impact on confidentiality, integrity, or availability;
- whether the issue is already public;
- whether there are known mitigations;
- whether a third-party dependency is the primary source of the issue; and
- whether immediate user notification may be necessary.

Reports that are clearly invalid, out of scope, or unrelated to pest may be closed or redirected without a full investigation.

An upstream root cause does not rule out impact on pest releases or users. Check
for ongoing harm and containment needs before redirecting responsibility.

### 4. Preserve Confidentiality

Until a disclosure strategy is chosen, avoid sharing sensitive report details outside the people needed to investigate the issue.

If help is required, the maintainer may invite trusted contributors, the reporter, or relevant downstream maintainers into a private discussion. Participants should be told that the issue is not yet public.

The project cannot guarantee confidentiality if information is independently disclosed, if a platform exposes it unexpectedly, or if legal obligations require disclosure.

### 5. Assign a Preliminary Priority

A formal CVSS calculation is optional. A simple priority classification is usually sufficient:

- **Critical:** credible risk of severe compromise in common configurations, especially with little or no user interaction;
- **High:** significant impact that is plausibly exploitable in realistic deployments;
- **Moderate:** meaningful security impact requiring notable preconditions or affecting narrower use cases;
- **Low:** limited impact, difficult exploitation, strong environmental constraints, or straightforward mitigation;
- **Unclear:** more information or reproduction work is required.

Priority may change as new information becomes available.

## Phase Two: Investigation

Investigation should be proportional to the likely risk.

### 1. Reproduce the Issue

When practical:

- inspect the reporter's reproducer, commands, dependencies, and proposed patches before execution;
- run needed reproductions in a disposable, unprivileged environment without personal or publishing credentials;
- use time and memory limits and supervised child processes for crash-sensitive cases, including cleanup of returned data;
- minimize the input or test case;
- verify the behavior on a supported Rust toolchain;
- determine whether debug and release builds behave differently; and
- identify any platform-specific behavior.

If no reproducer is provided, the maintainer may ask the reporter to supply one. Limited maintainer availability may make reports without a usable reproducer substantially slower to investigate.

Private reporting does not make supplied code trustworthy. Do not open suspicious
playground links in a credential-bearing browser profile, or move unreviewed
reproductions into privileged CI. For account or release incidents, investigate
audit and artifact evidence rather than requiring an executable reproducer.

### 2. Determine the Affected Surface

Attempt to identify:

- affected crates and features;
- affected public APIs;
- affected versions or the commit that introduced the behavior;
- required input characteristics;
- supported platforms on which the issue occurs;
- whether default features or common configurations are affected;
- whether generated parsers, runtime components, procedural macros, or supporting tools are involved; and
- whether applications using pest can mitigate the issue independently.

Exact version-range analysis may be deferred when it would require disproportionate effort. In that case, the advisory should clearly state that the affected range is approximate or not yet fully determined.

For supply-chain incidents, also identify relevant source commits, dependency and
Action revisions, package contents, ownership/publisher changes, and credentials
or permissions that may have been used. Check whether malicious code ran during
compilation through a proc macro or build script, not only at application runtime.

### 3. Evaluate Security Impact

Relevant questions include:

- Can an attacker provide the grammar, the parsed input, or both?
- Can the behavior cause excessive CPU use, memory use, recursion, stack consumption, or process termination?
- Can it produce an incorrect parse that bypasses application validation?
- Can it expose data from outside the intended input or parser state?
- Does exploitation depend on application-specific assumptions?
- Are practical input-size, recursion, timeout, or resource limits available?
- Is the behavior inherent to the documented parsing model, or is it an implementation defect?

The distinction between a general robustness issue and a security vulnerability should be documented in the private advisory or investigation notes.

### 4. Check Related Code

When practical, inspect nearby code for variants of the same issue. This review should remain focused and should not be treated as a requirement for a comprehensive security audit.

### 5. Consider Dependencies and Downstream Users

If the root cause is in a dependency:

- determine whether updating the dependency is sufficient;
- determine whether pest requires a workaround or defensive change; and
- coordinate with the dependency maintainers when practical.

Direct coordination with downstream users should generally be reserved for severe issues or cases where testing a fix requires downstream expertise.

## Phase Three: Response Decision

After the initial investigation, select the most practical response.

Possible outcomes include:

1. **Not a vulnerability**  
   The behavior may be handled as an ordinary bug, documentation issue, unsupported use case, or application-level concern.

2. **Mitigation or documentation only**  
   A code fix may be impractical or unnecessary, but documentation can explain safe use, limitations, or resource controls.

3. **Private fix followed by coordinated release**  
   Use this path when a fix can reasonably be prepared without immediate disclosure.

4. **Public advisory before a fix**  
   Use this path when users need timely notice or private remediation is unlikely to happen promptly.

5. **Transfer or coordinate responsibility**  
   If the issue primarily affects a dependency or another project, coordinate with that project and clarify which project will manage disclosure.

6. **Defer pending assistance**  
   If maintainer availability or required expertise is insufficient, the project may request help from the reporter or trusted contributors. The advisory should not promise a remediation date.

## Phase Four: Remediation

### 1. Design the Fix

A fix should, where practical:

- address the root cause rather than only the supplied proof of concept;
- preserve compatibility unless breaking behavior is needed for safety;
- avoid introducing significant new complexity;
- cover related variants that can be identified with reasonable effort; and
- document any remaining limitations.

If a complete fix is not immediately practical, a smaller mitigation may be released first.

### 2. Develop Privately When Appropriate

GitHub's private security advisory facilities and temporary private forks may be used for sensitive changes.

Private development is preferred when the patch would clearly reveal an undisclosed vulnerability. Ordinary branches and pull requests may be used when the issue is already public or the change does not expose meaningful security details.

### 3. Add Tests

Where reasonably possible, add regression tests that:

- reproduce the original failure;
- cover the expected corrected behavior;
- test relevant boundary conditions; and
- avoid embedding an unnecessarily weaponized exploit.

For denial-of-service issues, tests should be designed to remain reliable and fast in continuous integration. Benchmarks, bounded tests, or structural assertions may be more suitable than tests that intentionally exhaust resources.

### 4. Review the Fix

The solo maintainer may request review from:

- the original reporter;
- an established pest contributor;
- a maintainer of an affected dependency;
- a downstream user with relevant expertise; or
- another trusted Rust ecosystem maintainer.

External review is encouraged for high-impact changes but is not guaranteed.

### 5. Identify Release Requirements

Determine:

- which crates require new releases;
- whether dependency constraints need to be updated;
- whether semver-compatible remediation is possible;
- whether release notes should include migration instructions; and
- which earlier release lines, if any, can reasonably receive backports.

Backports are best effort. The project does not guarantee fixes for every previously published minor or major release line.

For release incidents, inventory each affected crate separately. The current
[release script](release.sh) publishes `pest`, `pest_meta`, `pest_vm`,
`pest_generator`, `pest_derive`, `pest_grammars`, and `pest_debugger` sequentially.
It skips versions already on crates.io without verifying their contents against
approved source. Do not blindly rerun it after a partial or compromised release.

## Phase Five: Advisory and Release

### 1. Prepare the Advisory

The advisory should include, as accurately as practical:

- a concise summary;
- affected crates;
- affected version ranges;
- impact and realistic attack conditions;
- patched versions, if available;
- known mitigations or workarounds;
- credits for the reporter and contributors, subject to their preferences;
- relevant references; and
- a CVE identifier, if one has been assigned.

Uncertainty should be stated explicitly rather than concealed.

### 2. Request a CVE When Appropriate

A CVE may be requested through GitHub's security advisory interface when the issue has meaningful security impact and the affected product and version range can be described adequately.

Requesting a CVE is not mandatory for every report. Administrative work may be deferred or omitted for low-impact issues when it would impose disproportionate maintenance overhead.

### 3. Publish and Release

Publishing a GitHub Release currently triggers the
[crates.io publishing workflow](.github/workflows/release.yml). Treat that event
as an operational publication step, not just an announcement. Recheck the current
workflow before acting, especially while containing a publishing incident.

Before corrective publication or resuming an affected release/deployment path,
the responsible maintainer and relevant authority should, as practical:

- confirm legitimate account, crate-owner, and publisher settings and remove identified unauthorized changes;
- review a known-good source commit, dependencies, Actions, and package or site contents in a clean environment;
- complete the applicable existing review and approval checks without introducing an unreviewed emergency credential path; and
- record the decision to resume, remaining uncertainty, and who can respond if the incident recurs.

Changing credentials does not remove malicious source, workflow changes, published
packages, or deployed assets. Already-published crate versions cannot be replaced;
coordinate new corrected versions and any appropriate yanks with authorized crate
owners. Yanking does not uninstall downloaded copies or protect every consumer
already using an affected lockfile.

For coordinated disclosure, attempt to publish the advisory and corrected crate releases close together.

Exact simultaneity is not guaranteed. Registry, automation, availability, or tooling problems may cause delays between the advisory and crate releases.

If the advisory was published before a fix:

- update it with patched versions;
- add release and migration information;
- revise mitigations as necessary; and
- clearly indicate that a fix is now available.

### 4. RustSec Notification

For vulnerabilities affecting published Rust crates, a RustSec advisory should be proposed when appropriate.

The GitHub advisory and RustSec advisory should be materially consistent, although formatting and ecosystem-specific metadata may differ.

The maintainer may ask the reporter or another contributor to prepare the RustSec submission. Lack of maintainer time should not prevent a community member from proposing an accurate advisory after public disclosure.

### 5. Public Communication

For most vulnerabilities, the GitHub and RustSec advisories should be sufficient.

Additional announcements may be considered when:

- the issue is severe;
- many users are likely to be affected;
- users need to take action beyond updating;
- the patched release introduces compatibility concerns; or
- misinformation about the issue needs correction.

Communications should focus on practical user action and avoid sensational language.

Use verified advisories and release notes as the primary record, with forums and
Discord as supplemental channels when useful. If an official account or site is
suspect, coordinate an independent provider channel rather than relying only on
that identity. There is no guarantee of reaching every downstream user.

For malicious-release or dependency incidents, explain whether build hosts or
runtime processes may have executed attacker-controlled code. Updating the
dependency alone may not resolve prior credential or host exposure. State what
is known and any incident-specific investigation or recovery advice, without
claiming that all consumers have the same exposure.

## Phase Six: Follow-up

After publication, the maintainer should perform follow-up as time permits.

### 1. Monitor for Problems

Watch for reports that:

- the fix is incomplete;
- the patch causes regressions;
- affected version ranges are incorrect;
- additional crates or APIs are affected;
- mitigations are ineffective; or
- the release cannot be adopted by important downstream users.

### 2. Correct Advisories

Update the GitHub or RustSec advisory when material inaccuracies or important new information are discovered.

Minor editorial differences do not require urgent action.

### 3. Consider Additional Hardening

Where practical, consider whether the incident suggests:

- additional tests;
- fuzzing targets;
- resource or recursion limits;
- safer defaults;
- API documentation improvements;
- dependency updates;
- compiler or linter configuration changes; or
- broader review of a risky implementation pattern.

These improvements may be tracked separately and are not necessarily prerequisites for resolving the incident.

### 4. Record Lessons Learned

For significant incidents, briefly record:

- how the issue was introduced;
- why existing tests or review did not catch it;
- which parts of the response were unexpectedly difficult;
- whether this plan should be changed; and
- which preventive improvements offer the greatest benefit relative to their maintenance cost.

A formal retrospective is optional.

## Handling Delays or Maintainer Unavailability

Because pest is maintained with limited time, an investigation or fix may stall.

When practical, the maintainer may:

- inform the reporter that progress is delayed without promising a new deadline;
- ask the reporter to help prepare a reproducer, patch, tests, or advisory text;
- invite a trusted contributor to the private advisory;
- publish a limited advisory with mitigations if continued private handling would expose users to unnecessary risk; or
- document that the issue remains unconfirmed or unresolved.

Silence or delay should not be interpreted as a statement that the report is invalid.

If a reporter believes users face immediate risk and cannot obtain a response, they are encouraged to make reasonable attempts to coordinate before publishing. However, pest cannot require or guarantee any particular disclosure schedule.

## Reporter Recognition

Reporters will be credited when they request or consent to attribution. Anonymous reporting and anonymous credit requests will be respected where practical.

The project does not currently promise monetary bug bounties or other compensation.

Good-faith security research is appreciated. Reporters should avoid:

- accessing data belonging to others;
- disrupting shared services;
- testing against systems without authorization;
- publishing sensitive details before making a reasonable coordination attempt; or
- demanding payment or other consideration in exchange for withholding disclosure.

## Maintenance of This Plan

This is a living, best-effort document. It may be updated as the project, maintainer capacity, available tooling, and Rust security ecosystem practices evolve.

Review it alongside the [threat model](THREAT_MODEL.md#when-to-update-this-document),
especially after ownership, publishing, CI, or site changes, significant incidents,
or response exercises. As capacity permits, walk through an ordinary vulnerability
and a maintainer-takeover or partial-release scenario with the people who hold the
relevant access. Record missing authority, untested recovery paths, and follow-up
work without treating the existence of this plan as proof of readiness.

Nothing in this document creates a contractual obligation, guaranteed response time, support commitment, or warranty.