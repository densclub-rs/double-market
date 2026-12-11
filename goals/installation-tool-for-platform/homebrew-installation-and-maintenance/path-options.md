---
id: homebrew-installation-and-maintenance-path-options
kind: path-options
template-id: path-options-template
project-id: double-market
produced-by: machine-of-goals/path-discovery-agent
interaction-language: ru
artifact-language: en
goal-id: homebrew-installation-and-maintenance
goal-artifact: ./homebrew-installation-and-maintenance.md
parent-goal-id: installation-tool-for-platform
derived-from:
  - ./homebrew-installation-and-maintenance.md
  - official-homebrew-documentation-2026-10-23
---

<a id="homebrew-installation-and-maintenance-path-options"></a>

# Path Options: Homebrew Installation and Maintenance

## 1. Source Goal

- Goal: [Homebrew Installation and Maintenance](./homebrew-installation-and-maintenance.md#homebrew-installation-and-maintenance).
- Parent goal: [Software delivery channels](../installation-tool-for-platform.md#installation-tool-for-platform).
- Current state: prior authorized inspection reported Homebrew 7.0.8 at `/opt/homebrew/bin/brew` on macOS 26.6.2 arm64; the [completed realization](./_realizations/2026-10-23T18-23-11/realization.md) subsequently verified a daily 11:00 update-only job. Application enrollment is the new scope.
- Target state: suitable reused or installed Homebrew, with an explicitly chosen, verified own-maintenance method, per-install application upgrade choices and an optional bulk offer for the current inventory.
- Success criteria: current context qualified, own-update behavior established, existing configuration preserved, no unapproved upgrades of managed software.
- Constraints: research only; no host changes, installers, taps, updates or scheduling executed. Background automation is optional. Linux is a future supported-platform path, not a selected host.

## 2. Discovery Scope

- Mode: `research`.
- Sources inspected on 2026-10-23: [installation](https://docs.brew.sh/Installation), [Linux](https://docs.brew.sh/Homebrew-on-Linux), [manual](https://docs.brew.sh/Manpage), [FAQ](https://docs.brew.sh/FAQ), [third-party taps](https://docs.brew.sh/Interesting-Taps-and-Forks), [DomT4 autoupdate](https://github.com/DomT4/homebrew-autoupdate).
- Existing analogs: built-in command-triggered updating, third-party launchd automation, and a possible native scheduled invocation of the documented update command.
- Limitations: documentary findings plus earlier host inventory; no installation/maintenance trial. The former Homebrew-owned autoupdate URL is unavailable; current upstream is DomT4 and Homebrew identifies it as third-party, not an official maintained tap. Exact project version/trust and commands must be rechecked before setup.
- Composition: provisioning (reuse or install) and maintenance (manual, opportunistic or scheduled) are distinct choices within one eventual plan, not competing whole-goal branches. Manual updates and built-in opportunistic updates may coexist.

## 3. Path Options

<a id="homebrew-reuse"></a>

### 3.1. Path: Reuse suitable existing installation

- Path id: `homebrew-reuse`
- Path type: minimal
- Description: Qualify executable identity, prefix, owner, support/prerequisites and existing settings; retain if suitable.
- Why it is plausible: Earlier inspection demonstrated an existing installation on one macOS desktop; check the actual target before selecting reuse.
- Required resources: Read-only host checks and current support documentation.
- Main risks: Presence alone does not prove health; multiple installations or altered sources may exist.
- Expected cost: Low; no reinstallation unless justified.
- Expected value: Preserves current packages and configuration.
- Unknowns: Support status, repository state, ownership and existing update settings.
- Reuse / import opportunity: Use existing prefix and user context; return to installation/remediation only on evidenced need.
- Lifecycle: included-in-plan
- Plan element: [Plan S03](./plan.md#stage-s03)
- Recommendation: include-in-plan

<a id="homebrew-official-script"></a>

### 3.2. Path: Official installer script for a new or absent installation

- Path id: `homebrew-official-script`
- Path type: tool-based
- Description: Use the authoritative installer after qualifying platform, reviewing exact script/version and previewing changes; apply its next-step shell setup.
- Why it is plausible: Official documentation supplies this route for macOS and Linux.
- Required resources: Supported target, shell, network, bootstrap dependencies and approved permissions.
- Main risks: Bootstrap writes and ownership changes; shell configuration and duplicate prefixes require control.
- Expected cost: Medium; actual prerequisites vary.
- Expected value: Documented installation route with default prefix.
- Unknowns: Exact installer content, host support and changes at execution time.
- Reuse / import opportunity: Share qualification/verification steps across Mac and future Linux profiles.
- Lifecycle: included-in-plan
- Plan element: [Plan S03](./plan.md#stage-s03)
- Recommendation: include-in-plan

<a id="homebrew-macos-pkg"></a>

### 3.3. Path: Official macOS package installer

- Path id: `homebrew-macos-pkg`
- Path type: tool-based
- Description: Consider the official release .pkg on Apple Silicon, with publisher verification and explicit managing account.
- Why it is plausible: Current installation docs document this macOS route.
- Required resources: Compatible Mac and reviewed official package/account selection.
- Main risks: Elevated installation/account effects; not a Linux route or proof of later own-updating.
- Expected cost: Medium.
- Expected value: Convenient alternative installation interface.
- Unknowns: Package release provenance and target-account suitability.
- Reuse / import opportunity: Alternative to the script when a package-based bootstrap is preferred.
- Lifecycle: included-in-plan
- Plan element: [Plan S03](./plan.md#stage-s03)
- Recommendation: keep-as-alternative

<a id="homebrew-manual-update"></a>

### 3.4. Path: Explicit update of Homebrew and its metadata

- Path id: `homebrew-manual-update`
- Path type: minimal
- Description: Use the documented brew update operation when requested; distinguish it from brew upgrade of installed formulae/casks. Capture actual before/after and result.
- Why it is plausible: Official FAQ documents update and upgrade as separate operations.
- Required resources: Qualified existing installation, network and approved update scope.
- Main risks: Homebrew/tap/catalog changes and command-specific migrations/side effects must be previewed; no guarantee of zero incidental writes.
- Expected cost: Low setup; recurring user effort.
- Expected value: Simple, observable own-maintenance without another background component.
- Unknowns: Current update implementation, failure handling and actual available release.
- Reuse / import opportunity: Baseline maintenance and fallback for all qualified profiles.
- Lifecycle: included-in-plan
- Plan element: [Plan S04](./plan.md#stage-s04)
- Recommendation: include-in-plan

<a id="homebrew-opportunistic-update"></a>

### 3.5. Path: Built-in command-triggered automatic update

- Path id: `homebrew-opportunistic-update`
- Path type: direct
- Description: Qualify Homebrew auto-update settings; update may run before selected commands after the configured interval. Do not label this an independent periodic service.
- Why it is plausible: The manual documents HOMEBREW_AUTO_UPDATE_SECS and HOMEBREW_NO_AUTO_UPDATE.
- Required resources: Qualified installation and knowledge of relevant settings and triggering commands.
- Main risks: No eligible command means no scheduled maintenance guarantee; a trigger such as install/upgrade has its own broader effects.
- Expected cost: Low; minimal extra machinery.
- Expected value: Reduces manual updates during ordinary use.
- Unknowns: Actual settings, command behavior and observation basis; do not install test software merely to trigger it.
- Reuse / import opportunity: Can coexist with explicit update; no custom daemon required.
- Lifecycle: included-in-plan
- Plan element: [Plan S04](./plan.md#stage-s04)
- Recommendation: include-in-plan

<a id="homebrew-domt4-autoupdate"></a>

### 3.6. Path: Third-party scheduled Homebrew update on macOS

- Path id: `homebrew-domt4-autoupdate`
- Path type: automated
- Description: Assess DomT4/autoupdate launchd integration for background brew update; keep optional upgrade/cleanup disabled unless separately scoped. Qualify schedule, user, logs and stop/removal.
- Why it is plausible: Project README documents scheduled updating; Homebrew lists the tap as third-party.
- Required resources: Explicit trust in external command, reviewed current source, installation approval and macOS user launchd context.
- Main risks: Additional code/trust and persistent scheduler; optional flags can expand into package upgrades or cleanup.
- Expected cost: Medium setup and ongoing external dependency maintenance.
- Expected value: Documented convenience for independent background updating.
- Unknowns: Exact current interface, trust requirement, schedule/session behavior and notification/error checks.
- Reuse / import opportunity: Import design ideas, not assume official support; manual fallback remains available.
- Lifecycle: included-in-plan
- Plan element: [Plan S04](./plan.md#stage-s04)
- Recommendation: keep-as-alternative

<a id="homebrew-native-schedule"></a>

### 3.7. Path: Native scheduler invoking a bounded Homebrew update

- Path id: `homebrew-native-schedule`
- Path type: automated
- Description: If chosen, design a small reviewed launchd job on macOS; later assess a Linux user timer/cron route separately. Use an absolute qualified executable and explicit logging, concurrency/failure and disable/removal behavior.
- Why it is plausible: Documented update command can be scheduled; this is an engineering design candidate, not a tested Homebrew-provided service.
- Required resources: Qualified host/scheduler, approved exact job/script, account, cadence and verification plan.
- Main risks: Custom maintenance responsibility; environment, sessions, overlapping updates and recovery require design.
- Expected cost: Medium to high compared with built-in updating.
- Expected value: Independent schedule without trusting an extra Homebrew tap.
- Unknowns: No job implementation or runtime trial exists; Linux scheduler availability is host-specific.
- Reuse / import opportunity: Reuse only after platform-specific qualification; no launchd-on-Linux assumption.
- Lifecycle: included-in-plan
- Plan element: [Plan S04](./plan.md#stage-s04)
- Recommendation: keep-as-alternative

### Application enrollment shared by both scheduling options

In the installation workflow, confirm successful installation and identify the installed formula or cask. Ask whether to enable automatic upgrades for that application. Only an explicit yes adds its identifier to the previous selection. Declining, skipping or running without an answer leaves the selection intact. A caller or a dedicated installation command can own the prompt. Direct invocations of stock `brew install` outside that entry point would bypass it. Neither scheduling option supplies the installation prompt.

For the optional bulk offer, build a snapshot of installed casks and user-requested formulae, distinguish dependencies, and show exact names and exceptions for review. Save only the accepted identifiers. A later installation requires its own decision. Preserve pins and flag self-updating casks, packages needing interactive privileges and possible changes to dependencies or dependents. Verify the effective selection, schedule and run logs separately. An empty selection must never produce an unqualified upgrade. [Homebrew manual](https://docs.brew.sh/Manpage)

<a id="homebrew-domt4-selection"></a>

### 3.8. Reuse DomT4 with an explicit package list

The upstream interface supports a wall-clock schedule and `--upgrade --only=<names>` for formulae and casks. Check the installed version's help before selecting this path. Keep the 11:00 update and supply the full accepted list when it changes. Upstream documents replacing the job to change its list. Deletion removes configuration and logs, so planning must cover preserving evidence, restoring the prior job if replacement fails, and verifying registration and scope. Plain `--upgrade` would enroll future installations implicitly. This route reuses one scheduler at the cost of reconfiguring it after enrollment changes. Selectable in [S07](./plan.md#stage-s07). [DomT4 usage and list replacement](https://github.com/DomT4/homebrew-autoupdate#upgrade-only-specific-packages)

<a id="homebrew-named-upgrade-job"></a>

### 3.9. Keep DomT4 update-only and schedule named upgrades separately

A proposed user LaunchAgent reads the approved list on each run. It skips empty lists and removed packages, previews named upgrades and records upgrades, skips and errors. If effects exceed the accepted scope, defer the affected item. This allows enrollment changes without replacing the 11:00 job. The additional runner needs its own scheduling, overlap handling, logging and verification. This is an alternative design for macOS with higher implementation cost. Selectable in [S07](./plan.md#stage-s07). No runner has been tested here. [Homebrew upgrade and dry-run semantics](https://docs.brew.sh/Manpage)

## 4. Comparison

Assessments are engineering judgments for the current request, not measured outcomes or a final selection.

| Path | Fit | Cost | Risk | Uncertainty | Expected Value | Recommendation |
| --- | --- | --- | --- | --- | --- | --- |
| [Reuse suitable existing installation](#homebrew-reuse) | Context-dependent | See profile | See profile | See profile | See profile | include-in-plan |
| [Official installer script for a new or absent installation](#homebrew-official-script) | Context-dependent | See profile | See profile | See profile | See profile | include-in-plan |
| [Official macOS package installer](#homebrew-macos-pkg) | Context-dependent | See profile | See profile | See profile | See profile | keep-as-alternative |
| [Explicit update of Homebrew and its metadata](#homebrew-manual-update) | Context-dependent | See profile | See profile | See profile | See profile | include-in-plan |
| [Built-in command-triggered automatic update](#homebrew-opportunistic-update) | Context-dependent | See profile | See profile | See profile | See profile | include-in-plan |
| [Third-party scheduled Homebrew update on macOS](#homebrew-domt4-autoupdate) | Context-dependent | See profile | See profile | See profile | See profile | keep-as-alternative |
| [Native scheduler invoking a bounded Homebrew update](#homebrew-native-schedule) | Context-dependent | See profile | See profile | See profile | See profile | keep-as-alternative |
| [DomT4 with explicit names](#homebrew-domt4-selection) | Existing macOS job | Job replacement on list changes | Interrupted replacement | Installed version support | One scheduler | Evaluate first |
| [Separate named upgrades](#homebrew-named-upgrade-job) | Frequently changing selection | Additional runner | Concurrent jobs | Local implementation | Stable schedule and editable selection | Keep as alternative |

macOS-desktop starting approach: inspect the selected desktop and qualify/reuse Homebrew if present and suitable, then choose explicit updates plus built-in command-triggered updating, or an independent scheduler if its convenience justifies the extra maintenance. The existence of a desired background option does not authorize enabling it. For absent installations, choose script or supported macOS package bootstrap before the same maintenance choice.

Linux future profile: preserve official script installation and qualified own-update mechanisms. Confirm distribution/release, architecture, support tier, bootstrap compiler/tools, permissions and `/home/linuxbrew/.linuxbrew` suitability; the official Linux page describes native package-manager bootstrap dependencies. Do not import macOS package/launchd assumptions or claim Linux readiness. Detailed Linux execution is deferred until an actual context is supplied.

## 5. Rejected or Deferred Paths

- Reinstalling an existing macOS-desktop installation without evidence of need: not the default route.
- Treating brew upgrade as the update operation for Homebrew itself: outside the own-maintenance scope; installed software upgrades need separate approval.
- Treating command-triggered auto-update as an independent background timer: rejected distinction.
- Destructive resets, forced migrations, blanket ownership changes or package installations used only as tests: no basis in this request.
- Exact schedules, installers, source revisions and commands: choose/qualify in the plan and actual host context before action.
- Linux configuration and execution: retained for future development; no Linux host has been selected.

## 6. Open Questions

No conceptual question blocks synthesis of one reusable plan with selectable provisioning and maintenance paths. Exact installation route, update policy and optional automation are decisions to preserve for review/execution, not choices silently made by discovery. Current host details and tool/source behavior must be checked before action. No setup or own-update readiness is claimed.


Parallel-plan organization: maintain distinct plans when platform or installation-system approaches require independent transition models. The existing plan is now [brewkeep](./plan.md#brewkeep); provisioning/maintenance choices within it remain selectable paths. Future platform/system variants require their own context-derived plan IDs and actual synthesis before links are added. No additional variant is created by this rename.
