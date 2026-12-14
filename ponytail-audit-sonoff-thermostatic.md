# Ponytail audit: SONOFF shared average temperature

## Metadata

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

This file is the audit report. It does not change the blueprint.

## What this blueprint does

It averages the selected room sensors in Home Assistant and writes that average to one or more SONOFF thermostats or radiator valves (TRVZB, TRV-ZBT, TRV-ZBL, TP-WGZBA, on ZHA or Zigbee2MQTT). The device-matching and per-valve write isolation are in good shape and are covered by the offline tests.

Notes from issue 44 and the original review on issue 27 are included only where the YAML produces a wrong result.

## Must fix

1. **A steady room temperature is treated as a dead sensor** (`automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml:L197`, `L301`)
   - **What this is:** Each source stays in the average only while its reading is newer than the validity period (60 minutes by default).
   - **Problem:** The clock used is `last_changed`, which moves only when the number changes. A live sensor that reports `21.0` again still looks expired, so after 60 minutes of a steady room the average drops it. If it was the only source, writes stop. Notifications are off by default, so nothing is shown. The same rule is copied in the alert text and the average; a backwards clock step drops the source from the average and does not list it in the alert. `test_expiration_boundary_and_same_value_recovery` currently requires this.
   - **Fix:** Keep one age check and use it for both the average and the alert. If `last_reported` is newer than `last_updated`, the sensor reported the same number again: use `last_reported`. Otherwise use `last_changed`, so a link-quality attribute update does not keep a stale temperature alive. Do not switch the check to `last_reported` alone.
   - **If we skip it:** A normal steady room stops updating the valves, with no alert unless notifications were turned on.

2. **Every entity change in the house wakes this automation** (`automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml:L160-175`, `L124-145`, `L353`)
   - **What this is:** One trigger listens to every `state_changed` event so a valve can be refreshed the moment its mode changes. The mode-entity lists are built before that filter runs. The automation is `queued` and does not set a queue length, so Home Assistant keeps 10 waiting runs.
   - **Problem:** A light, a power sensor, or the Zigbee write's own echoes all start a run and look up every target device's entities before the filter rejects them. While a Zigbee write is still in progress, more than 10 of those events fill the queue. Home Assistant then drops the rest, including a real sensor change and the once-a-minute sync. The offline runner never queues triggers, so no test fails when this happens.
   - **Fix:** Delete that trigger, the condition that only serves it, and `target_mode_entities` and `target_value_entities`. The existing one-minute run already rechecks mode and recovery. Mode changes then apply within a minute. Raising the queue length only piles up more useless runs.
   - **If we skip it:** On a busy house, temperature updates wait or get dropped while the automation chews through unrelated events.

## Should fix

3. **Unchanged temperatures are still written every minute** (`automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml:L151-153`, `L344-350`)
   - **What this is:** The minute trigger sends the average to every eligible valve whenever the sources are still valid.
   - **Problem:** A stable average still calls the write service 1,440 times per valve per day, plus extra calls on every source update. TRVZB, TRV-ZBT, and all Zigbee2MQTT paths write a number entity. TRV-ZBL and TP-WGZBA on ZHA write a raw Zigbee attribute, which is a radio message. Nobody has measured how many of the number writes become radio traffic. The 0.2°C / 5 minute / 15–30 minute figures in issue 44 are unmeasured starting points.
   - **Fix:** On the number path, skip `number.set_value` when the entity already holds that rounded value. Leave the raw ZHA attribute writes on the minute cadence until a firmware timeout is measured. Those two models have no stored "last value sent."
   - **If we skip it:** Battery valves get a write attempt every minute all winter, including when the room has not changed.

4. **A valve that cannot be written fails with no signal** (`automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml:L278-291`, `L351`)
   - **What this is:** Each valve is skipped when its mode or temperature control is missing, duplicated, or not in external mode. A failed write is swallowed so the next valve still runs.
   - **Problem:** A TRV-ZBL without the required handler, or a renamed temperature number, produces no service call and no notification. The same silence is used when someone deliberately picks the internal sensor. Traces are the only place this shows up.
   - **Fix:** Reuse the existing one-notification pattern. Report a target whose controls are missing, ambiguous, or whose write failed. Stay quiet when the mode control exists and is set to internal, off, or local.
   - **If we skip it:** A selected valve never receives the average, and the automation looks idle rather than broken.

## Nice to have

5. **A single source stored as text is read letter by letter** (`automation/sonoff/remote_temperature_average_link_sonoff_thermostatic.yaml:L75`, `L296`)
   - **What this is:** Target devices are wrapped into a list when Home Assistant supplies one id as plain text. Sources are not.
   - **Problem:** A hand-written `source_entities: sensor.room` is looped as characters. No character is a sensor, so no average is sent. With notifications on, each letter is reported unavailable.
   - **Fix:** Wrap sources the same way as targets, one line.
   - **If we skip it:** The form UI is fine. A hand-edited automation with one source silently sends nothing.

## Verdict

Fix the freshness clock first. A steady room is the normal case, and it is the case that stops the updates.

Lean: -37 lines, -0 dependencies possible. That is the global event trigger, its condition, and the two entity lists that exist only for it.

## Not checked

The other blueprints, a live Home Assistant run, and real Zigbee or firmware timeouts. Issue 44's per-model fallback times are not verified here. The blueprint already does not switch a valve back to its internal sensor. The offline tests cover fan-out, units, bad sources, and failed writes. They do not cover the event queue or a repeated identical report.
