# Ponytail audit: SONOFF shared average temperature

What this blueprint does: It averages selected room temperatures in Home Assistant and sends the result to one or more SONOFF TRVZB, TRV-ZBT, TRV-ZBL, or TP-WGZBA devices through ZHA or Zigbee2MQTT. The expected load is one home with a few targets and ordinary household state changes.

This report was critically reassessed on **2026-12-15**. The original finding numbers are preserved, but the classifications and recommendations below supersede the original audit. This revision changes the report only.

## Reassessment scope and verdict

- Original audited commit: `3b8936749029c89c3cad58dc9f9952f307a8fc18`.
- Rechecked current commit: `a5a867349c8a25ab0b02e5fbb5d518a82aadcd93`, branch `dev2`.
- Also compared the first freshness fix, `3ea15b7`, with the original and current implementations.
- Reviewer: GPT-6 Astra through the Codex harness in T3 Code, using the ponytail audit criteria.
- Evidence: blueprint YAML, its dedicated tests and offline runner, the matching manual, historical YAML from Git, and the linked Home Assistant implementation/documentation and Zigbee2MQTT device documentation.

| Finding | Revised classification | Priority and current status |
| --- | --- | --- |
| 1. Steady temperature expires | Confirmed correctness bug in the original code | Highest priority of these five; reproduced cases fixed in current code, verified offline |
| 2. Global state-change listener | Performance improvement | Optional; queue-overflow claim is incorrect, critical impact not demonstrated |
| 3. Repeated equal-value writes | Potential traffic optimization | Measure first; withdraw equality-only suppression recommendation |
| 4. No target-specific notification | Diagnostics enhancement | Useful for troubleshooting; fail-closed behavior and error isolation are intentional |
| 5. Scalar source input | Defensive input handling | Low priority; outside the multiple-entity selector's expected input shape |

**Finding 1 deserved a fix before performance work. Finding 2 is not critical on the evidence available.** None of the five establishes an emergency or a safety-critical failure. For finding 1, the demonstrated impact is an incorrect average or stopped external-temperature updates; the eventual heating behavior depends on the device and firmware. The current commit fixes the tested freshness failures, so they should not remain listed as open bugs against that commit.

## Correctness bug: fixed in the tested scenarios

### 1. A live, unchanged temperature could expire

**Classification:** A real bug in `3b89367`; the first fix was incomplete; the current fix passes the reproduced scenarios. Original code: source-age checks around lines 197 and 301. Current code: `automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml`, `source_samples` at lines 186–226 and its reuse before target dispatch.

- **What this is:** The validity period should exclude a source that stopped reporting, without excluding one solely because its measured temperature stayed constant.
- **Problem:** The original code used `last_changed`. A source initially reporting 20 °C, then reporting 20 °C again after the validity interval, remained expired. Losing one source changes the average; losing the only source stops writes. Notifications being disabled does not cause the bug, but makes it less visible.
- **Fix and status:** `3ea15b7` introduced a shared age calculation using `last_reported` when newer than `last_updated`. That fixes repeated identical reports alone, but a subsequent attribute-only update makes those timestamps equal again and loses the evidence. `a5a8673` preserves report evidence in per-source timestamp helpers and consults the previous state on source events. Both reproduced cases now pass, and the source still expires at the timeout.
- **If left unfixed in an older version:** Normal repeated readings can be excluded and targets receive an incomplete average or no updates. This is a functional failure, not merely wasted work. It does not prove that the heating stops or becomes unsafe.

The original proposed timestamp expression was therefore **not a complete fix**. Replacing it with `last_reported` unconditionally would also be wrong for the stated contract: attribute-only state writes could keep an old temperature alive. Home Assistant's timestamp records integration state writes, not independently verified physical temperature packets. A report that changes attributes at the same time cannot always be distinguished from an attribute-only update using these timestamps alone. See [Home Assistant's explanation of `last_reported`](https://contributors.home-assistant.io/blog/2024/03/20/state_reported_timestamp/).

The current fix has a real setup cost: every source now requires a dedicated date-and-time helper and a mapping. Existing automations need the documented migration; this is not a transparent re-import. Missing or invalid helpers exclude affected sources. The current manual documents that requirement. Passing offline tests verifies the modeled sequences, not every integration's reporting behavior or live helper persistence.

## Optional performance work

### 2. Unrelated state changes evaluate the automation's variables

**Classification:** Confirmed unnecessary computation; **not a demonstrated queue-overflow bug or critical fix**. Current YAML: `target_entities`, `target_mode_entities`, and `target_value_entities` at lines 124–151; global event trigger and condition at lines 166–181; per-target event guard at lines 341–344.

- **What this is:** An unfiltered `state_changed` listener enables immediate checks when a target changes mode or its writable input recovers.
- **Problem:** Unrelated changes still evaluate the top-level variables and rediscover target entities before being rejected. Replaying 100 unrelated light changes produced 100 variable evaluations, zero action executions, and zero service calls. This proves overhead, not meaningful slowness in a normal home.
- **Optional change:** If waiting until the next source update or minute tick is acceptable, remove the global listener, its top-level condition, the two dedicated filter lists, and the per-target event guard. Keep `target_entities`: it also excludes targets' own sensors from the source average. Otherwise retain immediate recovery and investigate narrower trigger filtering separately.
- **If unchanged:** The overhead remains. There is no evidence here that it drops legitimate updates or warrants urgent work. Measure live event-loop load or latency before assigning higher severity.

**Correction to the original audit:** Home Assistant renders variables, checks the automation's top-level conditions, and only then calls the action script. Rejected unrelated events never enter its action queue. The default limit is ten executing-plus-waiting runs, not ten waiting runs. This ordering is visible in [Home Assistant 2025.10.0 `AutomationEntity.async_trigger`](https://github.com/home-assistant/core/blob/2025.10.0/homeassistant/components/automation/__init__.py), and the admission rule and limit are documented in [automation modes](https://www.home-assistant.io/docs/automation/modes/).

Bursts of **accepted** triggers during slow writes could still exhaust a finite queue. That is a different scenario and was not demonstrated by this finding. The offline runner cannot measure HA scheduling or queue behavior. Removing the listener also changes documented responsiveness; it is not a behavior-neutral cleanup.

### 3. Equal temperatures are sent on periodic refreshes

**Classification:** Potential optimization, with unmeasured benefit and a correctness risk in the original recommendation. Current YAML: minute trigger at lines 157–159, number write at lines 390–404, and raw ZHA attribute write at lines 374–388.

- **What this is:** Eligible targets receive periodic external-temperature updates, including when the computed value has not changed.
- **Problem:** A continuously eligible target can receive 1,440 scheduled service calls per day, plus event-driven calls. This counts service calls, not measured radio packets or battery cost. Repeated values may also provide necessary refreshes or recovery attempts.
- **Recommendation:** Keep periodic refreshes until each supported device/integration's refresh requirements and actual traffic are established. If optimization is justified, preserve a bounded refresh interval and recovery writes; do not make numeric equality the sole reason to skip a send.
- **If unchanged:** Existing traffic continues. Excessive battery drain, unacceptable latency, and unnecessary radio traffic have not been established by this audit.

**Withdraw the original “skip when the number entity already holds the value” fix.** The current code deliberately sends while a target is in `remote_source_offline`. In a concrete offline fixture with cached value 22 °C and average 22 °C, it sends a recovery write; an equality-only check would suppress it. An HA entity's cached number does not prove when the physical device last accepted that value.

Zigbee2MQTT documents remote-source offline fallback and recovery for [TRVZB](https://www.zigbee2mqtt.io/devices/TRVZB.html#temperature-sensor-select-enum) and [TRV-ZBT](https://www.zigbee2mqtt.io/devices/TRV-ZBT.html#temperature-sensor-select-enum). Those pages do not establish one safe refresh interval for every supported firmware. The same uncertainty applies to number-based transports, not just raw ZHA attribute writes. Proposed intervals and temperature thresholds in the upstream discussion remain suggestions, not measurements.

## Diagnostics and defensive handling

### 4. Skipped targets have no dedicated user notification

**Classification:** A diagnostics enhancement, not evidence that the guards or failure isolation are broken. Current YAML: device/control validation and mode gating at lines 288–354; isolated target write ending with `continue_on_error` at line 405.

- **What this is:** Missing or ambiguous controls, unsupported identities, and inactive external modes cause a target to be skipped. Handled service failures allow later targets to continue.
- **Problem:** A user may not notice a misconfigured target without examining traces. However, the original claim that failed writes have “no signal” and only appear in traces is too strong: Home Assistant's script error handler also logs service exceptions. A failed condition is different from a failed service call.
- **Optional change:** Add targeted diagnostics for missing or ambiguous controls if users need them. Keep intentional internal/off modes quiet and preserve failure isolation. Failure notifications need an actual failure signal; `continue_on_error` alone is not a success/failure variable that the next YAML step can inspect.
- **If unchanged:** Troubleshooting remains less convenient. Refusing to guess an ambiguous control is correct behavior, and a missing handler is a prerequisite problem. No additional synchronization defect follows merely from the absence of a persistent notification.

The offline checks confirm that a missing mode control causes no write, while a simulated handled failure on the first target records an error and still attempts the second target. [Home Assistant 2025.10.0's script implementation](https://github.com/home-assistant/core/blob/2025.10.0/homeassistant/helpers/script.py) logs exceptions separately from deciding whether to continue; configuration errors and unhandled exception types are not all suppressed. A service call returning also does not necessarily confirm device receipt, particularly for asynchronous transports, so a proposed notification must not promise delivery verification it cannot provide.

### 5. A scalar source input is iterated as characters

**Classification:** Confirmed template behavior for unexpected input; low-priority hardening, not a bug in the normal selector flow. Current YAML: `source_entities` input at lines 30–38, variable at line 80, and source loop at line 188.

- **What this is:** The blueprint expects a list of source entity IDs. Unlike target devices, it does not normalize a single string to a list.
- **Problem:** In the offline runner, `source_entities: sensor.source` yields no target writes, while `source_entities: [sensor.source]` yields one. The scalar is iterated character by character; enabling notifications can report those characters as missing sources.
- **Optional change:** Normalize strings if supporting hand-written scalar inputs is desired, or require the documented list shape. Do not describe scalar input as something the multi-entity UI normally emits.
- **If unchanged:** Users supplying the expected list are unaffected. A manually authored scalar can fail if it reaches execution; the offline runner bypasses HA configuration validation, so it does not establish which UI/API entry points accept that configuration.

[Home Assistant's entity selector documentation](https://www.home-assistant.io/docs/blueprint/selectors#entity-selector) specifies a list when `multiple: true`, including for a single selection. Normalizing the source variable would also need to preserve the trigger's handling of the original input; this review did not implement that change.

## Verification and limits

The dedicated suite passed: **34 tests**, using:

```sh
/tmp/hab-venv/bin/python -m unittest tests.test_remote_temperature_average_link_sonoff_thermostatic -q
```

Additional temporary probes executed the actual YAML through the existing offline runner. Historical probes used `git show` to load each revision; coverage accounting was disabled for those probes because historical action paths differ from the current coverage inventory. Blueprint conditions and actions were not mocked.

- With a one-minute validity period, the original revision made no target write after an identical report at two minutes. The first fix wrote once, then incorrectly stopped after an attribute-only update one second later. The current fix wrote in both cases and stopped after expiry.
- The current global listener evaluated variables 100 times for 100 unrelated light events, without executing actions.
- Two periodic runs with the destination already equal to the average still made two number writes. Offline mode with that same cached value still caused a recovery write.
- A missing control was skipped; a simulated handled service failure did not prevent the next target attempt.
- List and scalar source inputs produced one and zero target writes respectively.

These are behavioral checks, not HA performance benchmarks. No blueprint, test, runner, README, or Pages file was changed for this reassessment. The full repository suite and Pages build were not rerun for this report-only edit.

**Verdict:** Preserve and validate the freshness fix first. Do not label finding 2 critical, and do not implement finding 3's original recommendation without proving it preserves refresh and recovery. Findings 4 and 5 are optional diagnostics and input-hardening work.

**Not checked:** Live Home Assistant import/execution, physical ZHA/Zigbee2MQTT devices, exact firmware expiry intervals, packet counts, battery impact, queue saturation under accepted triggers, and every integration's interpretation of a repeated reading. The current helper-based fix still requires live validation. No exact line-saving claim is retained: deleting behavior is not automatically an improvement.

## Original audit metadata

| | |
| --- | --- |
| Date | 2026-12-14 21:45 +0100 (20:45 UTC) |
| Time spent | 7m 39s (T3 Code session timer, as reported; not measured by the model) |
| Model | grok-4.7 |
| Harness | T3 Code through the Cursor harness |
| Skill | ponytail-audit (one-shot quality audit, report only) |
| Repo | `/home/bob/src/iotDevelopmentLab/home-assistant-blueprints` |
| Branch | `dev2` (tracking `origin/dev2`, in sync, clean working tree at audit time) |
| Commit | `3b8936749029c89c3cad58dc9f9952f307a8fc18` |
| Commit subject | docs: centralize compatibility status for v0.1.1 (#43) |
| Commit author | Jiyon Yu \<hey.jiyon.yu@gmail.com\> |
| Commit date | 2026-11-28 13:27:45 +0800 |
| Scope | `automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml` only |
| Also read | the blueprint's doc page, its offline tests, `tools/blueprint_runner.py`, and Home Assistant's script runner and state machine (to check repeat conditions, the default queue of 10, and `last_changed` / `last_updated` / `last_reported`) |
| Upstream notes | [viys/home-assistant-blueprints#44](https://github.com/viys/home-assistant-blueprints/issues/44) and the original review on [issue 27](https://github.com/viys/home-assistant-blueprints/issues/27) |
| Load assumed | one home, one Home Assistant process, a few valves, and the rest of the house changing state all day |
