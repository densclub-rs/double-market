---
id: brewkeep
kind: plan-model
template-id: plan-model-template
project-id: double-market
produced-by: machine-of-goals/plan-synthesis-agent
interaction-language: ru
artifact-language: en
goal-id: homebrew-installation-and-maintenance
branch: homebrew-readiness
plan-revision: 19
derived-from:
  - ./homebrew-installation-and-maintenance.md
  - ./path-options.md
---

<a id="brewkeep"></a>

# Plan: Install and Maintain Homebrew and Install Applications with Homebrew

Goal: [Install and Maintain Homebrew and Install Applications with Homebrew](./homebrew-installation-and-maintenance.md#homebrew-installation-and-maintenance).
Paths: [Installation and maintenance options](./path-options.md#homebrew-installation-and-maintenance-path-options).
Parent: [Software delivery channels](../installation-tool-for-platform.md#installation-tool-for-platform).

## Choose the entry point

| What the user wants | Route | Result |
| --- | --- | --- |
| Install or maintain Homebrew itself | [S01–S05](#stage-s01) | A usable Homebrew installation and a verified maintenance method. |
| Install an application through Homebrew | [Install the application](#stage-app-install) → [ask about auto-updates](#stage-s06) → [configure if accepted](#stage-s07) | The requested application is installed and verified. Its automatic upgrades follow the user's choice. |
| Enable auto-updates for applications already installed through Homebrew | [S06](#stage-s06) → [S07](#stage-s07) on acceptance | The user reviews the current inventory and chooses whether to enroll it. |
| Create the local and scheduled Homebrew CLI | [S08](#stage-s08) | A verified script and editable package catalog, followed by a revision of the stages that use them. |

If the application route finds Homebrew missing or unsuitable, use S01–S05 to prepare it, then resume the pending application installation.

## Model

- Initial state: an actual target needs Homebrew installation or its own maintenance, or the user needs a named application installed through Homebrew; a suitable installation may already exist.
- Target state: qualified Homebrew is usable and has an explicitly selected, verified own-maintenance method with usable instructions and preserved-state evidence. The requested application is installed and verified. The installation flow offers per-application automatic upgrades and can offer enrollment for the current inventory.
- Success criteria: actual platform/source/account qualified; suitable installation reused or approved installation verified; own-maintenance behavior and limits established; the requested formula or cask is present and usable, accepted enrollments match effective settings, and declines, missing consent and future installations preserve the established scope; repeat-use applicability and requester handoff accepted.

## Selection and Control Boundaries

Enter S01 for Homebrew readiness. For an application request, enter APP first. A caller that has already verified the installation, or a user requesting the bulk offer, may enter S06 directly when its inputs hold. The macOS target is a desktop running macOS, without binding this reusable plan to the computer running Codex. Identify the actual target before execution; earlier inspection is historical example evidence, not a statement about every target or a setup decision. One plan combines selectable provisioning and maintenance paths; `homebrew-readiness` is its logical lineage, not a route choice.

| Choice | Options | Stage |
| --- | --- | --- |
| Provisioning | [Reuse](./path-options.md#homebrew-reuse), [official script](./path-options.md#homebrew-official-script), [macOS package](./path-options.md#homebrew-macos-pkg); bounded remediation only after qualification | S03 |
| Own-maintenance | [Explicit update](./path-options.md#homebrew-manual-update), [built-in command-triggered update](./path-options.md#homebrew-opportunistic-update), optional [third-party scheduler](./path-options.md#homebrew-domt4-autoupdate) or [native scheduler](./path-options.md#homebrew-native-schedule) | S04 |

S02 confirms actual choices, effects and consent. Background automatic updating is a substantial convenience benefit, not a requirement. Manual and opportunistic updating may coexist; choose one owner for any independent scheduling to avoid competing jobs. A third-party tap requires its own source/trust assessment and explicit approval. No install/update/tap/shell/scheduler write is authorized by this planning artifact. Application upgrade enrollment follows S06–S07. Cleanup requires separate approval; preview incidental effects of any command before accepting it.

Linux is a retained future route within this reusable plan. When requested, re-enter S01 with exact Linux distribution/release/architecture and bootstrap/support facts; choose supported script installation and a separately qualified maintenance mechanism. macOS package and launchd routes do not apply to Linux. No Linux execution or cross-platform completion is required or claimed by a macOS-desktop invocation.

Use the current authoritative [installation](https://docs.brew.sh/Installation), [Linux guidance](https://docs.brew.sh/Homebrew-on-Linux), [manual](https://docs.brew.sh/Manpage), [FAQ](https://docs.brew.sh/FAQ), and, if selected, [third-party autoupdate upstream](https://github.com/DomT4/homebrew-autoupdate). Qualify current behavior and exact source at execution; research is not host validation. No release availability or universal rollback is promised.

Accept inputs before action and outputs before dependency continuation. Prefer observed command/configuration evidence; when unavailable, an explicit attributed user statement may support a condition but must not be described as independent verification. Missing confirmation remains unresolved. Record progress, command history, actual outcomes and acceptance in realization/stage records only. At authorized step-05 start the realization links the approved plan.

Parent integration: return installation identity, qualified target, update method/policy, instructions, observed checks and limitations. The parent owns channel selection and software-delivery integration; this subgoal owns Homebrew readiness and the upgrade choice for applications installed through that channel. No parent editable/frozen plan is changed by this synthesis; any parent transition change needs its own review. Standalone use receives the same bounded result.

## Stages

🔹 Occasional setup or verification. ♾️ Recurs on a new installation or enrollment request.

| Stage | Type | Input | Output | Next |
| --- | --- | --- | --- | --- |
| [S01: Qualify Target and Existing Homebrew](#stage-s01) | 🔹 | S01-I01–S01-I02 | S01-O01–S01-O02 | [S02](#stage-s02) |
| [S02: Choose Installation and Maintenance](#stage-s02) | 🔹 | S02-I01–S02-I02 | S02-O01–S02-O02 | [S03](#stage-s03) |
| [S03: Reuse or Install Homebrew](#stage-s03) | 🔹 | S03-I01–S03-I02 | S03-O01–S03-O02 | [S04](#stage-s04) |
| [S04: Establish Homebrew Maintenance](#stage-s04) | 🔹 | S04-I01–S04-I02 | S04-O01–S04-O02 | [S05](#stage-s05) |
| [S05: Verify Readiness and Return Instructions](#stage-s05) | 🔹 | S05-I01–S05-I02 | S05-O01–S05-O02 | Return / end, or [APP](#stage-app-install) for a pending installation |
| [APP: Install the requested application](#stage-app-install) | ♾️ | APP-I01–APP-I02 | APP-O01–APP-O02 | [S06](#stage-s06) on success |
| [S06: Offer application auto-updates](#stage-s06) | ♾️ | S06-I01–S06-I02 | S06-O01–S06-O02 | Decline / end, or [S07](#stage-s07) |
| [S07: Configure and verify selected upgrades](#stage-s07) | ♾️ | S07-I01–S07-I02 | S07-O01–S07-O02 | Return / end |
| [S08: Build double-homebrew-integration](#stage-s08) | 🔹 | S08-I01–S08-I02 | S08-O01–S08-O02 | Return to plan synthesis after validation |

<a id="stage-s01"></a>

## S01: Qualify Target and Existing Homebrew

Stage slug: `qualify-target`

### Input Conditions

- S01-I01: An actual Homebrew installation/maintenance need and target are explicit; preserve requester confirmation.
- S01-I02: Read-only inspection is authorized for the actual target; OS, architecture, user and scope can be established without assuming another host.

### Actions

Identify and confirm the target desktop running macOS, or an explicitly supplied future Linux target. Inspect OS/architecture, executable resolution, prefixes, owner, prerequisites, sources and relevant update settings with read-only commands, suppressing opportunistic updates where supported. Recheck current official support documentation. Distinguish historical inventory from new observations; identify multiple installations and unsupported conditions. Do not repair findings or execute update/install as inspection.

### Output Conditions

- S01-O01: Exact target, installation identity/presence and support/prerequisite findings are evidenced, with missing facts explicit.
- S01-O02: Reuse/install/remediation candidates and maintenance-setting observations are sufficient to explain a bounded decision; unsupported profiles are not silently accepted.

<a id="stage-s02"></a>

## S02: Choose Installation and Maintenance

Stage slug: `choose-method`

### Input Conditions

- S02-I01: S01 outputs are accepted and current.
- S02-I02: Discovery options and applicable authoritative instructions are available; exact changes and effects can be previewed before permission.

### Actions

Present reuse versus official installation/remediation and the benefits/limits of explicit updates, built-in command-triggered updates and optional independent scheduling. Preserve suitable existing installations. Select one installation route and a compatible maintenance combination. Preview precise source/version, permissions, prefix/PATH changes, update/tap/catalog effects, scheduler/trust/logging and removal/recovery limits. Keep formula/cask upgrades and cleanup outside scope unless separately authorized. Obtain an explicit decision and authorization for concrete writes and checks. If choosing Linux, qualify its native prerequisites and supported prefix separately; never import launchd or macOS package assumptions.

### Output Conditions

- S02-O01: An attributed choice identifies provisioning and own-maintenance routes, actual target, rationale, user/account and policy.
- S02-O02: Exact changes and probes are authorized; deferred/unknown effects block their affected action. Manual updating remains acceptable and no timer is mandatory.

<a id="stage-s03"></a>

## S03: Reuse or Install Homebrew

Stage slug: `prepare-homebrew`

### Input Conditions

- S03-I01: Accepted S02 selects a qualified reuse, official-script, macOS-package or explicitly bounded remediation route.
- S03-I02: Prerequisites, source integrity/provenance, managing account and permission are established before any write.

### Actions

For the approved macOS reuse or official-script route, run `./double-homebrew-integration install` from this plan directory. It reports the version and prefix and invokes the official installer only when the expected installation is absent. Select a qualified existing executable with `BREW_BIN=/absolute/path/to/brew` when needed. Verify the reported identity against S02. For the macOS package or bounded remediation route, follow its approved procedure and use the CLI to verify reuse afterwards.

For reuse, retain the qualified installation and record identity without reinstalling. Otherwise apply only the approved official installer/remediation and shell setup, recording actual commands and effects; stop at unexpected ownership, platform, integrity or dependency changes. Preserve package inventory and relevant configuration within scope. Do not install an arbitrary formula as a test. Linux installation remains ineligible until its exact host/profile and prerequisites are accepted.

### Output Conditions

- S03-O01: Homebrew is available at the accepted path/prefix for the intended account, supported by observed invocation and configuration checks.
- S03-O02: Installation/reuse matches the approved preview and existing configuration is preserved within agreed limits; deviations remain unresolved rather than claimed successful.

<a id="stage-s04"></a>

## S04: Establish Homebrew Maintenance

Stage slug: `establish-maintenance`

### Input Conditions

- S04-I01: S03 outputs and the S02 own-maintenance choice are accepted; source/profile facts remain current.
- S04-I02: The actual update invocation or scheduler definition, effects, trust, account, policy and evidence probes are authorized.

### Actions

For an explicit update run `./double-homebrew-integration update`. For the native daily schedule run `./double-homebrew-integration schedule-enable`. It switches from the legacy DomT4 job and schedules an update followed, on success, by catalog upgrades at 11:00 local time. `schedule-disable` disables scheduling, and `status` reports registration and run evidence. Review any migration or removal of the old definition on the target.

Apply the selected own-maintenance route only. An explicit brew update updates Homebrew and metadata/taps and is distinct from upgrading installed software. Built-in auto-update is command-triggered, not an independent timer; inspect/document effective settings without triggering unapproved install/upgrade commands. For approved scheduling, use either reviewed third-party autoupdate or a reviewed native job with explicit executable/account/cadence/logs/disable/removal and overlapping-run handling. Avoid optional upgrade/cleanup behavior. Record failures and stop uncovered effects. No-op/up-to-date results are valid observations, not claims a new version was installed.

### Output Conditions

- S04-O01: The selected Homebrew own-maintenance method is established and its actual observed outcome, settings and limits are recorded.
- S04-O02: Any scheduler is confined to approved scope and has identifiable status/logging and disable/removal instructions; manual/opportunistic choices create no unrequested background service.

<a id="stage-s05"></a>

## S05: Verify Readiness and Return Instructions

Stage slug: `verify-and-return`

### Input Conditions

- S05-I01: S03/S04 outputs are accepted for every selected component.
- S05-I02: Approved verification probes, baseline and current policy are available; no source-model change has invalidated this execution.

### Actions

Return the absolute path to [the CLI](./double-homebrew-integration), its `--help` output and the commands selected in S03/S04. For a scheduled policy, compare its actual program arguments and recent exit/log evidence with the selected command.

Verify Homebrew invocation, identity/version/prefix and relevant installation health; categorize diagnostics rather than silently fixing them. Check the selected maintenance method with an appropriate observed update result or explicitly limited confirmation basis. Distinguish scheduler configuration from a witnessed successful scheduled update, command-triggered behavior from periodic execution, and own-updating from package upgrades. Compare relevant state with the approved preview and preserve safe command history. Return concise invocation/update/check/error and optional disable/removal instructions with evidence and limits. Record requester acceptance. Repeat qualification/invocation where appropriate to demonstrate reuse without reinstallation; do not repeat writes merely as a test.

### Output Conditions

- S05-O01: Accepted evidence establishes usable Homebrew and the claimed own-maintenance behavior on the exact target, with preserved-state checks and no unapproved package upgrades.
- S05-O02: Requester/caller receives and accepts usable instructions and honest verification/reuse results. Unverified criteria retain partial status; Evidence from a macOS desktop establishes no Linux readiness.

<a id="stage-app-install"></a>

## APP: Install the requested application through Homebrew

### Input Conditions

- APP-I01: The user identifies the desired application and target account. Check the Homebrew executable and prefix. If unavailable or unsuitable, enter S01 with the application request retained.
- APP-I02: Resolve the exact formula or cask and its source, check existing installation state, and confirm the proposed installation and its effects are authorized.

### Actions

Use the qualified Homebrew installation to install the approved formula or cask by its exact name. If already suitably installed, retain it. Verify the installed identity and version where available, plus an appropriate usability check such as resolving the expected executable or locating the installed application bundle. Report failure or partial installation before returning to the caller.

### Output Conditions

- APP-O01: The requested application is installed or reused on the intended target, with evidence of its identity and usability.
- APP-O02: Pass the verified application identifier to S06. If installation failed, return the error and leave its update settings untouched.

<a id="stage-s06"></a>

## S06: Offer application auto-updates

### Input Conditions

- S06-I01: Confirm the target account, Homebrew prefix and current maintenance settings. If these are unknown, return to S01.
- S06-I02: The calling installation flow confirms the requested formula or cask installed successfully and supplies its identity, or the user is considering the optional bulk offer.

### Actions

Read the user catalog `double-homebrew-packages.conf` from the Double state root (`DOUBLE_STATE_DIR`, default `~/.local/state/double`) or the explicitly selected catalog file to show current enrollment. Use the exact installed identifier from `brew list --formula --full-name -1` or `brew list --cask --full-name -1`. Only offer scheduled enrollment where the user accepts Homebrew resolving required dependencies for that item. Defer narrower consent to a reviewed manual run.

The installer or calling agent asks “Включить автоматические обновления для <приложение>?” Show its current setting. An unwrapped stock `brew install` bypasses this flow. For several requested applications, collect a choice for each. Never enroll incidental dependencies as user selections.

For the optional bulk offer, show the current installed casks and user-requested formulae by name, identify exclusions and explain what future scheduled runs can change. Ask whether to enable automatic updates for that displayed set. Future installations receive a fresh prompt. Decline, cancellation or absence of an answer preserves the existing settings and the completed installation.

### Output Conditions

- S06-O01: The answer and exact identifiers covered by it are known. A decline or absent answer ends this invocation without a policy write.
- S06-O02: On acceptance, the intended selection is the previous selection plus the approved names, with duplicates removed. Record existing exclusions and separately explain any unavoidable dependency effects.

<a id="stage-s07"></a>

## S07: Configure and verify selected upgrades

### Input Conditions

- S07-I01: S06 supplies explicit consent for named applications on this target. Confirm installation and reread current settings before applying the change.
- S07-I02: The user accepts the concrete mechanism and its effects, including any job replacement. Identify the existing schedule, flags, logging and recovery procedure.

### Actions

1. The CLI creates the user directory and `double-homebrew-packages.conf` on successful `install`, during `schedule-enable`, or on first use of `upgrade-selected` with the default catalog during normal execution. The template contains commented examples. Subsequent invocations preserve user edits. For an existing checkout using the old `packages.conf`, carry its entries into the user catalog and verify them before retiring the old file. Merge approved names into the same catalog used by the scheduled command. Serialize concurrent edits, reread under the lock and replace the file atomically, preserving unrelated entries and comments. Removing an enrollment deletes its typed entry.
2. Preview with `./double-homebrew-integration upgrade-selected --dry-run`. The CLI prints the shell commands and installed-name guards without invoking Homebrew or creating a catalog. For a dependency preview, use Homebrew’s own named upgrade dry run separately. Verify the named scope and explain Homebrew's dependency effects, pins, self-updating casks and privilege requirements. Defer items whose effects exceed consent. Empty selections perform no upgrades.
3. Run locally with `./double-homebrew-integration upgrade-selected`. For scheduled upgrades use the single S04 LaunchAgent. It captures the absolute script and Homebrew paths and the user state directory at activation. Check the registered schedule, Homebrew version, selected names, installed and available versions, and Homebrew update status with `./double-homebrew-integration status`. The job writes stdout and stderr to `~/Library/Logs/double-homebrew-integration.log`.

   Use a stable accessible location on the actual target. Configure the user, logs and non-overlapping schedule with the approved Homebrew update job. Preserve the existing job, logs and recovery settings before any replacement. Read back the effective list and job arguments, verify an enrolled and an unselected name when available, and distinguish configuration evidence from an observed launch or version change.

### Output Conditions

- S07-O01: Effective settings match the approved scope and Homebrew maintenance schedule. Report any discrepancy or unsupported item individually as incomplete.
- S07-O02: The caller receives the effective selection, evidence, limitations and inspection/removal instructions. End this invocation. A new installation or bulk request may return to S06 with fresh inputs and consent.

<a id="stage-s08"></a>

## S08: Build `double-homebrew-integration`

Stage slug: `build-homebrew-cli`

### Input Conditions

- S08-I01: The requester selects CLI development. Identify the source location, target shell (Bash or Zsh) and supported macOS environment. Review the existing generated launchd script for its invocation, schedule, environment and logging.
- S08-I02: Identify the catalog location and the user's selected formulae and casks. An empty catalog is a valid starting point.

### Actions

1. Write a maintainable executable named `double-homebrew-integration` with help, three Homebrew operations, schedule activation and deactivation, and a read-only status command. The install operation reuses a suitable Homebrew installation or invokes the qualified installation procedure. The update operation updates Homebrew and its metadata. The selected-upgrade operation reads a separate editable catalog file on every invocation.
2. Document the catalog format with formula and cask examples. Treat entries as data, validate the complete file before upgrading, and pass installed selections by exact identifier. An empty catalog performs no upgrades. Initialize a missing default catalog. A missing custom catalog or invalid file produces a diagnostic and failure status. Report skipped and failed items.
3. Provide GNU-style `--help`, a global and per-command `--explain` synopsis linking the project, goal and plan, and command-only `--dry-run` for every operation. Use muted terminal colors and parenthesized stage IDs, with plain redirected output. Document local invocation and the equivalent scheduled invocation using absolute paths. Maintenance commands must work without a terminal or interactive shell startup files and return meaningful exit status and logs. Keep installation explicit. Test with an isolated catalog and a stand-in for Homebrew so verification does not require software changes on the workstation.
4. Verify installation and reuse, update-only behavior, and upgrades with a mixed catalog, an unselected package, an empty file and invalid input. Repeat the maintenance checks with a minimal scheduler environment. Record what was simulated and what was observed on the target.

### Output Conditions

- S08-O01: The script, catalog and invocation examples are available at recorded paths. Checks demonstrate that the local and unattended commands honor the selected operation and catalog scope.
- S08-O02: After validation, return to plan synthesis. Revise [S03](#stage-s03) to use the verified install command, [S04](#stage-s04) to use its update command and [S05](#stage-s05) to verify and document those invocations. Connect the choices from [S06](#stage-s06) to catalog changes and the scheduled selected-upgrade command in [S07](#stage-s07). Use the actual paths and tested syntax. Review the revised plan before deploying any change to the existing 11:00 launchd job.
