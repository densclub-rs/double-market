---
id: installation-tool-for-platform-path-options
kind: path-options
template-id: path-options-template
project-id: double-market
produced-by: machine-of-goals/path-discovery-agent
interaction-language: ru
artifact-language: en
goal-id: installation-tool-for-platform
goal-artifact: ./installation-tool-for-platform.md
parent-goal-id: null
derived-from:
  - ./installation-tool-for-platform.md
  - user-request-2026-10-23-software-channels
---

<a id="installation-tool-for-platform-path-options"></a>

# Path Options: Installation Tool for the Platform

## 1. Source Goal

- Goal: [Installation Tool for the Platform](./installation-tool-for-platform.md#installation-tool-for-platform).
- Parent goal: none mandatory; the same reusable goal can be used independently or as a subgoal.
- Current state: four software-delivery families are established; background automatic updates are a strongly preferred benefit, not a mandatory filter. The editable plan is revision 8, requiring renewed review.
- Target state: qualified, prepared delivery/update channels with explicit sources, manager/build mechanisms, integration, ownership/priority rules, and an explicit maintenance method and honest optional auto-update status.
- Success criteria: assess all four families, support three-platform qualification, demonstrate accepted preparation/readiness and repeat use, preserve configuration, and provide a package-independent readiness result.
- Constraints: actual need and applicable confirmation govern activation. No mandatory universal channel. The current request concerns macOS/Linux; the reusable goal retains Windows. Comparison/refactoring authorizes no host setup or updater activation.

## 2. Discovery Scope

- Mode: `research`; the channel taxonomy and integration/update distinctions were checked on 2026-10-23. Earlier official candidate research remains background, not evidence of configured support.
- Sources inspected: [Flatpak introduction](https://docs.flatpak.org/en/latest/introduction.html) and [usage](https://docs.flatpak.org/en/latest/using-flatpak.html), [Debian package management](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html), [RPM](https://rpm.org/about.html), [DNF5 upgrade](https://dnf5.readthedocs.io/en/latest/commands/upgrade.8.html), [Snap updates](https://snapcraft.io/docs/how-to-guides/manage-snaps/manage-updates/), [mise upgrade](https://mise.jdx.dev/cli/upgrade.html), [Homebrew FAQ](https://docs.brew.sh/FAQ), [Ubuntu automatic updates](https://ubuntu.com/server/docs/how-to/software/automatic-updates/), and [App Store settings](https://support.apple.com/en-gb/guide/app-store/mchlp2257/mac).
- Existing analogs checked: documented native/additional-manager delivery and update mechanisms; no external plan imported. Project-build/source-build details must come from the selected project's authoritative documentation when a concrete profile is qualified.
- Known limitations: documentation-based comparison, with no host inventory, installation, build, or update trial. Candidate freshness and automatic-update coverage require application/context-specific checks. Recommendations, costs, and risks below are engineering assessments.

A channel profile distinguishes source/publisher, repository/store, package/build format, installation tool and update owner. The families overlap: a project can publish a native repository, and a native manager can bootstrap an additional one. APT/aptitude are interfaces in Debian's package-management stack; RPM and DNF/YUM describe different layers in RPM-based stacks, not equivalent independent repositories.

Flatpak repositories and transactions remain separate from apt/rpm. Integration through a graphical software center such as GNOME Software or KDE Discover can make native and Flatpak applications accessible together, but availability, plugins, update settings, and actual automatic installation need verification. Snap, Homebrew, mise and a project's own updater have different update mechanisms. A common UI, metadata refresh, manual upgrade command, or newer upstream release alone does not establish auto-updating.

## 3. Path Options

Four families describe how software is delivered; reuse applies across all of them. Select one or a complementary combination with explicit ownership/priority per software item. Development tools are software covered by these channels, not a separate exclusive category.

<a id="platform-tool-reuse"></a>

### 3.1. Path: Reuse a Configured Channel

- Path id: `platform-tool-reuse`.
- Path type: minimal.
- Description: Reuse existing sources, tools, integration and update settings when they meet the request.
- Why plausible: Preserves suitable working configuration and supports repeat use.
- Required resources: Existing configuration/evidence, requested coverage and readiness probes.
- Main risks: Incorrect source/account identification or assuming an updater is active without evidence.
- Expected cost: Low for a healthy configuration.
- Expected value: High when suitable channels already exist.
- Unknowns: Actual configuration and update behavior are invocation-dependent inputs.
- Reuse / import opportunity: Reuse native or additional tools without adopting unrequested ownership.
- Lifecycle: included-in-plan.
- Plan element: [Reuse a Configured Channel](./plan.md#stage-s04).
- Recommendation: include-in-plan.

<a id="channel-project-builds"></a>

### 3.2. Path: Use Project-Published Builds

- Path id: `channel-project-builds`.
- Path type: direct.
- Description: Use authoritative project releases, installers, archives or a project-operated repository; prepare the documented delivery/update route.
- Why plausible: Projects may distribute their own supported builds directly.
- Required resources: Selected project/release documentation, platform build, provenance checks, installer/update information.
- Main risks: Manual-only maintenance, platform gaps, unclear update ownership or native-package repository assumptions.
- Expected cost: Low to medium per qualified project route.
- Expected value: High when the project provides the required build and maintainable update path.
- Unknowns: The selected project/build, actual updater coverage and prerequisites must be qualified per invocation.
- Reuse / import opportunity: Reference authoritative project procedures; no generic installer is assumed.
- Lifecycle: included-in-plan.
- Plan element: [Use Project-Published Builds](./plan.md#stage-s05).
- Recommendation: include-in-plan.

<a id="channel-additional-managers"></a>

### 3.3. Path: Use Additional Managers and Distribution Systems

- Path id: `channel-additional-managers`.
- Path type: tool-based.
- Description: Use Homebrew, Flatpak with an appropriate remote, mise, Snap or another suitable manager/catalog; qualify native bootstrap and desktop/update integration separately.
- Why plausible: Official documentation describes concrete source/catalog, installation and update mechanisms.
- Required resources: Compatible manager/backend/repository, host context, permitted initialization and updater settings.
- Main risks: Overlapping installations, source trust, GUI/plugin assumptions and unsupported automatic-update coverage.
- Expected cost: Medium per qualified combination.
- Expected value: High when native sources lack the needed coverage, version or maintenance behavior.
- Unknowns: Already-installed state, exact software versions, backend coverage and update policy are context-dependent.
- Reuse / import opportunity: Reuse compatible native bootstrap and configured repositories when covered; do not impose an extra manager.
- Lifecycle: included-in-plan.
- Plan element: [Use Additional Managers and Distribution Systems](./plan.md#stage-s05).
- Recommendation: include-in-plan.

<a id="channel-native-management"></a>

### 3.4. Path: Use Native OS or Distribution Channels

- Path id: `channel-native-management`.
- Path type: tool-based.
- Description: Use supported OS/distribution repositories or stores through the appropriate native tooling, including APT/aptitude, RPM-based stacks with suitable DNF/YUM interfaces, and platform stores.
- Why plausible: Native package/store and update mechanisms are documented by their maintainers.
- Required resources: Exact OS/distribution, supported repositories/store, frontend, permissions and update policy.
- Main risks: Version availability may differ from upstream; unsupported sources or auto-update origins may be overlooked.
- Expected cost: Low when configured; medium for approved source/policy preparation.
- Expected value: High for platform-integrated package ownership and maintenance.
- Unknowns: Actual repository versions, OS support, enabled origins and unattended-update settings depend on the target.
- Reuse / import opportunity: Retain supported native management and integrate complementary channels without replacing its database.
- Lifecycle: included-in-plan.
- Plan element: [Use Native OS or Distribution Channels](./plan.md#stage-s05).
- Recommendation: include-in-plan.

<a id="channel-source-builds"></a>

### 3.5. Path: Build Locally from Project Sources

- Path id: `channel-source-builds`.
- Path type: direct.
- Description: Use authoritative open-source project sources and a documented local build/install route; prepare reproducible prerequisites and a maintenance recipe.
- Why plausible: A source-distributed project can provide a supported build procedure even when packaged binaries do not fit the request.
- Required resources: Source revision/license, authoritative build/install documentation, build tools, dependencies, prefix/ownership and update/removal procedure.
- Main risks: Build complexity, platform drift, unmanaged files and absence of an automatic rebuild/update mechanism.
- Expected cost: High relative to available packaged routes.
- Expected value: High when source-specific control or unavailable binary coverage justifies maintenance effort.
- Unknowns: Project-specific dependencies, reproducibility and maintainable automatic rebuilding need qualification; do not assume them.
- Reuse / import opportunity: Reference the project build procedure and optional native packaging; actual end-product build/install belongs to the requester.
- Lifecycle: included-in-plan.
- Plan element: [Build Locally from Project Sources](./plan.md#stage-s05).
- Recommendation: keep-as-alternative.

### Earlier Capability Labels

<a id="platform-tool-general-manager"></a>
<a id="platform-tool-development-manager"></a>

Earlier revisions used general-manager versus development-manager labels. They are retained here only as navigation anchors for earlier frozen plans; their capabilities now fall within the four channel families rather than determine exclusive choices. The reuse path retains its stable ID.

## 4. Comparison

| Path | Fit | Cost | Risk | Uncertainty | Expected Value | Recommendation |
| --- | --- | --- | --- | --- | --- | --- |
| [Reuse](#platform-tool-reuse) | High when existing channels meet the request | Low | Low/medium | Current configuration | High | Include |
| [Project builds](#channel-project-builds) | Project/platform-dependent | Low/medium | Updater/provenance-dependent | Project-specific | High when supported | Include |
| [Additional managers](#channel-additional-managers) | Coverage/backend-dependent | Medium | Coexistence/integration | Profile-specific | High when complementary | Include |
| [Native management/stores](#channel-native-management) | Strong platform integration | Low/medium | Source/policy-dependent | Available versions/update scope | High | Include |
| [Local source build](#channel-source-builds) | High for source-specific needs | High | Maintenance/reproducibility | Project-specific | Conditional | Keep as alternative |

Prefer applicable existing channels without imposing a fixed global ranking. Compare the actual application/version and maintenance needs and optional auto-update benefits across families. A multi-channel result can combine native management and additional/project channels, provided installation/update ownership and source priority are explicit. Source builds remain valid but must not be described as automatically maintained without a verified mechanism.

## 5. Rejected or Deferred Paths

- One universally mandatory manager or a development-versus-other-software split: rejected as the organizing principle.
- Equating Flatpak desktop integration with apt/rpm ownership: rejected; verify each layer and updater.
- Guaranteed newest versions or automatic installation merely from a channel name: rejected; qualify actual availability and update behavior.
- Silent duplicate installation, native-manager replacement, repository-policy bypass, or migration: outside the normal scope.
- Installing/building an arbitrary end product just to claim channel readiness: requires the requester's approved product-specific scope.
- Exhaustive distributions/managers, enterprise management and offline provisioning: deferred extensions requiring their own qualification.
- Shell, Python, agent or manual execution: realization media for these paths, not new channel families.

## 6. Open Questions

No conceptual question blocks this four-family model. Concrete software, source priorities, actual target hosts, automatic-update coverage/cadence/version policy and required changes are invocation/profile inputs to resolve before affected action. The current general macOS/Linux clarification is not a host-setup authorization.

The revised [plan](./plan.md#installation-tool-for-platform-plan), revision 8, records optional background automatic updating as a substantial selection advantage. It was approved with explicit successor-start authorization. Historical realizations and frozen plans are preserved; the revision-8 successor is active with corrected S01 context awaiting validation.
