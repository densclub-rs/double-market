---
id: homebrew-installation-and-maintenance
kind: goal-artifact
template-id: goal-template
project-id: double-market
produced-by: machine-of-goals/goal-formulation-agent
owner-id: densclub
interaction-language: ru
artifact-language: en
parent-goal-id: installation-tool-for-platform
derived-from:
  - ../installation-tool-for-platform.md
  - user-request-homebrew-subgoal-2026-10-23
  - user-request-homebrew-application-auto-updates-2026-12-10
---

<a id="homebrew-installation-and-maintenance"></a>

# Goal: Install and Maintain Homebrew and Install Applications with Homebrew

## 1. Summary

This goal serves two installation requests:

1. **Install and maintain Homebrew itself.** Reuse a suitable installation or install Homebrew on the intended platform, then select and verify its maintenance method.
2. **Install an application through Homebrew.** Identify the requested formula or cask, install it or reuse a suitable existing installation, verify the application is usable, and ask whether to enable automatic upgrades for it.

The second request can start on a machine with Homebrew already installed or use the first route to prepare it. A separate optional offer covers applications already installed through Homebrew. Both routes support standalone use and use from the parent goal.

Parent goal: [Installation Tool for the Platform](../installation-tool-for-platform.md#installation-tool-for-platform).

## 2. Subject of the Goal

### Subject

- The user or confirmed calling agent that needs Homebrew as a software-delivery channel.
- Homebrew's installation and maintenance on the target platform, and the automatic upgrade policy for applications installed as formulae or casks.

## 3. Motivation

Provide a dependable Homebrew channel without unnecessary reinstallation, and distinguish maintaining Homebrew itself from upgrading the software it manages. Make installation and later maintenance understandable and repeatable.

## 4. Current State

### Known facts

- The user explicitly requested a subgoal for installation and updating of Homebrew itself, after selecting Homebrew as a preferred macOS channel.
- Homebrew is also available on Linux. The user explicitly wants Linux installation to remain a future path to investigate; availability does not establish compatibility or readiness for an unspecified Linux host.
- Historical example only, not a binding target: the user authorized read-only inspection of the desktop running macOS on which Codex was running. The inspection in this conversation reported macOS 26.6.2 (build 25G83), arm64, Homebrew 7.0.8 at `/opt/homebrew/bin/brew`, and Command Line Tools at `/Library/Developer/CommandLineTools`.
- Homebrew already lists installed formulae and casks; its presence does not establish that installation health, support tier or updates have been validated.
- The [completed macOS realization](./_realizations/2026-10-23T18-23-11/realization.md#homebrew-installation-and-maintenance-2026-10-23T18-23-11) established a daily 11:00 local Homebrew update-only schedule. Package upgrades were disabled. The December extension adds application upgrade choices to the goal.

### Relevant environment

The macOS scope is a desktop running macOS, not necessarily the computer running Codex. The actual target is identified before execution. Recheck actual version, architecture, account, prefix, shell invocation, prerequisites and supported installation conditions before changes. Linux is explicitly retained as a future installation and maintenance path within this reusable subgoal. Its distribution/version, architecture, prerequisites, installation prefix and interaction with native package management must be qualified separately when that path is developed; no Linux host or Linux setup is selected now.

### Existing related goals or subgoals

Direct-reference parent: [software delivery channels](../installation-tool-for-platform.md#installation-tool-for-platform). Related accepted preference: [workstation channel strategy](../../../knowledge/workstation-software-channel-strategy/workstation-software-channel-strategy.md#workstation-software-channel-strategy).

## 5. Target State

- For an application request, the named application is installed through the intended Homebrew installation and is usable by the intended account.
- Existing installation is qualified and retained when suitable; an absent or unsuitable installation has an approved installation/remediation route and a verified result.
- The source, supported platform, prerequisites, prefix, ownership and usable invocation are established for the intended context.
- The distinction between Homebrew/catalog updates and upgrades of installed formulae/casks is explicit. Any action that also affects installed software is identified before approval.
- Applicable manual, built-in opportunistic and separately scheduled maintenance options are researched and compared, including scope, triggers, privileges, observability and recovery limits. No background mechanism is assumed present or mandatory.
- The requester chooses a bounded method for maintaining Homebrew itself; configuration or actual updates occur only within the accepted preview and authorization.
- The user or caller receives verified installation identity, chosen maintenance procedure, evidence, limitations and instructions for repeat use.

- At installation, ask whether to enable automatic upgrades for the application being installed. An affirmative answer configures automatic upgrades for that application. A decline or unanswered prompt leaves its update settings as they were and allows installation to finish.
- A separate optional offer covers all applications currently installed through Homebrew. Show which applications the offer covers and any exceptions before the user decides. Apply this choice only with explicit consent. Future installations still receive their own prompt.

## 6. Success Criteria

- Application installation: confirm the installed formula or cask identity and an appropriate usability check before offering enrollment. Failed installation leaves the upgrade policy untouched.
- Homebrew readiness: installation/reuse and own-maintenance method are qualified for the actual target desktop running macOS, the selected actions are authorized, and relevant checks establish usable Homebrew plus the maintenance behavior actually claimed.
- For an individual installation, verify that accepting enables automatic upgrades for the named application only. Verify that declining or skipping leaves the existing upgrade policy intact. In each case the installation can complete.
- When the bulk offer is used, verify the configured scope against the accepted application list and report any application the mechanism cannot cover. Declining the offer leaves existing policies intact.
- Verify application upgrade settings separately from the Homebrew update schedule. Record the effective selection and how the user can check it. A scheduled Homebrew catalog update alone supplies evidence only for Homebrew maintenance.
- An actual update can be verified without requiring a newer release to exist; distinguish an up-to-date result from an applied change and record observable outcomes.
- Preserve installed software and user configuration within the approved scope. A repeat invocation can detect a suitable existing installation and avoid reinstallation.
- High-quality success: clear instructions and observable maintenance outcomes reduce manual effort; optional background automation may improve the result when selected.
- Partial success: only comparison/instructions exist, or installation/maintenance behavior remains unverified.
- Failure / not achieved: Homebrew is unusable, required checks are unconfirmed, or changes exceed approval. A user declining optional automation satisfies the consent criterion. An accepted application upgrade policy that could not be configured or verified remains incomplete.

## 7. Constraints

- Goal formulation and research authorize no installation, update, migration, ownership change or background scheduling.
- Use current authoritative documentation and qualify effects before proposing commands. Preserve repository/source trust and supported installation boundaries.
- Do not assume that updating Homebrew leaves every dependency, metadata file or integration untouched; preview actual effects and limits.
- Time and budget constraints have not been specified.

## 8. Resources

- Explicit user request, prior read-only inspection results and the accepted parent channel strategy.
- Official [Homebrew installation documentation](https://docs.brew.sh/Installation), [FAQ](https://docs.brew.sh/FAQ) and [manual](https://docs.brew.sh/Manpage), to be checked during discovery for applicable options and exact command behavior.
- Current host facts and read-only checks as necessary; approvals for any proposed writes remain to be obtained.

## 9. Open Questions

No open formulation questions. Path discovery must determine how the installation flow can ask for consent, which formulae and casks can be covered, and how to configure and verify the selected scope alongside the existing Homebrew schedule.

## 10. Boundaries / Non-Goals

- Covers Homebrew maintenance and consent-based automatic upgrades of applications installed through Homebrew. The bulk offer applies to the current Homebrew application inventory on the target.
- Applications installed through other channels and management of those channels are outside this goal.
- No replacement of native macOS management, arbitrary test application installation or unrequested reinstallation.

## 11. Machine of Goals Artifacts

Discovery: [installation and maintenance options](./path-options.md#homebrew-installation-and-maintenance-path-options).

| Branch | Review revision | Plan |
| --- | --- | --- |
| homebrew-readiness | 19 | [Install Homebrew or install applications through Homebrew](./plan.md#brewkeep) |

Revision 2 generalizes the target wording to a desktop running macOS. Revision-1 approval remains historical and does not approve the changed file. Synthesis is complete. Next: `04-plan-review-and-decision`, mode `review`, responsible agent `plan-synthesis-agent`. No execution plan or realization has been created.


Condition-ID contract migration: stage-qualified input/output IDs are used in the editable plan revision 3. Earlier content approvals remain historical; renewed approval is required before future execution. Conditions/actions and prior acceptance results are preserved.


| Started | Frozen plan | Realization |
| --- | --- | --- |
| 2026-10-23T18:23:11+02:00 (Europe/Belgrade) | [Plan v1](./_realizations/2026-10-23T18-23-11/plan-v1.md#homebrew-installation-and-maintenance-2026-10-23T18-23-11-plan-v1) | [Current realization](./_realizations/2026-10-23T18-23-11/realization.md#homebrew-installation-and-maintenance-2026-10-23T18-23-11) |

Revision 3 was explicitly approved and start authorized in the conversation. Current work is S01 target clarification; no installation/update actions are approved yet.


Current outcome: [accepted partial macOS-desktop result](./_realizations/2026-10-23T18-23-11/realization.md#homebrew-installation-and-maintenance-2026-10-23T18-23-11). Existing Homebrew retained; DomT4 update-only schedule configured daily at 11:00 local time. Actual scheduled update success remains unverified; instructions accepted and current work ended without an immediate update. Overall goal achievement is not claimed.


Service metadata migration: editable plan revision 10 uses the sole `id: brewkeep` and matching root anchor. The duplicate `plan-id` field is removed. Conditions/actions are unchanged; historical execution evidence is preserved.

Validated macOS-desktop result on 2026-10-27: the [original realization](./_realizations/2026-10-23T18-23-11/realization.md#homebrew-installation-and-maintenance-2026-10-23T18-23-11) is completed against its frozen plan. Requester-supplied runtime evidence resolves the earlier partial result: Homebrew 7.0.11, DomT4 4.0.0, four launches and successful latest exit. No Linux result or managed-package upgrade is claimed.

The 2026-12-10 scope extension adds application auto-updates. The [application upgrade options](./path-options.md#homebrew-domt4-selection) are incorporated in [revision 12, application installation and upgrade choices](./plan.md#stage-app-install), ready for review. The completed realization covers the earlier Homebrew maintenance scope.

Revision 13 adds [S08, development of the Homebrew CLI and its package catalog](./plan.md#stage-s08). Once its outputs are validated, revise the provisioning, maintenance and enrollment stages to use the verified commands.

[CLI development realization, revision 13](./_realizations/2026-12-11T11-02-19/realization.md) records the selected S08 implementation.

Revision 14 connects [Homebrew provisioning](./plan.md#stage-s03), [maintenance](./plan.md#stage-s04) and [selected upgrades](./plan.md#stage-s07) to the [Bash CLI](./double-homebrew-integration) and editable catalog. Its command routing was verified with an isolated Homebrew stand-in. Deployment and live upgrade outcomes require target-specific review.

Revision 15 stores the editable package selection in `double-homebrew-packages.conf` under the same user state root as Double Installer. See [catalog setup and scheduled invocation](./plan.md#stage-s07).

Revision 16 assigns initial creation of the default user catalog to the CLI.

Revision 17 documents CLI explanation and command-only preview for each covered operation.

Revision 18 adds daily schedule management and installed-version reporting to the CLI.

Revision 19 reports the installed and available versions and update status for each catalog entry.
