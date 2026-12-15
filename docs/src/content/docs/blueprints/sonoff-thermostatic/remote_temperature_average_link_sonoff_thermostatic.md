---
title: Sync Average Temperature to SONOFF Thermostatic Devices
description: Share one Home Assistant temperature average across SONOFF thermostats and radiator valves.
slug: blueprints/sonoff-thermostatic/remote_temperature_average_link_sonoff_thermostatic
blueprint: remote_temperature_average_link_sonoff_thermostatic
sidebar:
  label: Shared average temperature
  order: 1
---

Calculate one equal-weight temperature average in Home Assistant and send it to
one or more TRVZB, TRV-ZBT, TRV-ZBL, or TP-WGZBA devices. Models and integrations
can be mixed in the same automation.

[![External room readings converge into one HA average, then reach multiple SONOFF models.](/home-assistant-blueprints/diagrams/remote_temperature_average_link_sonoff_thermostatic.svg)](/home-assistant-blueprints/diagrams/remote_temperature_average_link_sonoff_thermostatic.svg)

## Before you start

- Home Assistant Core **2025.10.0 or later**.
- Enable external temperature mode on every target. Use one measured-temperature
  synchronization automation per target to avoid competing writes.
- Select sensors from other devices, with numeric temperatures in °C, °F, or K.
- Create one dedicated date-and-time helper per source, as described below.
- TRV-ZBL needs a compatible ZHA device handler or Zigbee2MQTT converter that
  accepts a single external temperature input. Its separate multi-source feature
  is not used by this blueprint.

## Create the timestamp helpers

Each helper stores the last accepted temperature report for one source. This
keeps later battery or other attribute updates from cancelling that reading's
remaining validity.

1. Open **Settings > Devices & services > Helpers**, select **Create helper**,
   and choose **Date and/or time**. See Home Assistant's
   [helper instructions](https://www.home-assistant.io/integrations/input_datetime/).
2. Enable **both date and time** and give the helper a name identifying its
   source, such as **Living room temperature report**.
3. Set its value to **yesterday**, before enabling the automation. This avoids
   treating the helper's initial value as a recent temperature report.
4. Repeat for every selected source. Keep each helper exclusive to that source
   in this automation; do not reuse it for another source or automation.

The blueprint updates these helpers automatically. Leave their values alone
after setup.

## Configure the automation

Follow [the import and creation steps](../../../getting-started/), then set:

| Input | Selection and default |
| --- | --- |
| **Temperature source notifications** | Optional · off by default. Show source issues in Home Assistant. |
| **Temperature validity period** | Default **60 min**, range **1–120 min**, shared by all sources. |
| **External temperature sensors** | One or more sensors, each counted once with equal weight. |
| **Source timestamp helpers** | Required · map every selected sensor to its own date-and-time helper. |
| **SONOFF thermostatic devices** | One or more target devices; models can be mixed. |

In **Source timestamp helpers**, enter a YAML mapping using your actual sensor
and helper entity IDs. Put the sensor on the left and its helper on the right:

```yaml
sensor.living_room_temperature: input_datetime.living_room_temperature_report
sensor.bedroom_temperature: input_datetime.bedroom_temperature_report
```

Paste these pairs directly into the input; do not add a `source_helpers:` wrapper.
Keep the mapping aligned with **External temperature sensors** when adding,
removing, or renaming sources. Reordering the source selection does not change
which helper belongs to each sensor.

When replacing an existing temperature automation, disable it before enabling
this one. Sensors belonging to **any** selected target are excluded from the
shared source pool, even when sending to another target.

### Upgrade an existing automation

The helper mapping is a new required input. Disable the automation, follow
[the blueprint update steps](../../../updating/), create and initialize its
helpers, then fill in **Source timestamp helpers** on the existing automation.
Save and re-enable it after every selected source has its own helper.

## When it synchronizes

On source updates, Home Assistant startup, automation reload, target mode
changes, and every minute. Recovery of a writable temperature input also
triggers a check. Each target must still be in external mode when its turn runs.
An unavailable or failed target does not prevent updates to the others.

## Source validity and notifications

Home Assistant converts valid °C, °F, and K readings to Celsius before averaging.
Unavailable, nonnumeric, unsupported-unit, and expired readings are excluded.
If none remain, updates stop until a valid source returns; the blueprint does
not switch targets back to internal mode.

Validity measures time since the sensor last reported its temperature. A repeated
identical reading extends it. An attribute-only update neither extends validity
nor cancels the time remaining from a previous report. The helpers retain the
report times between automation runs. Expiration is checked every minute;
restarting Home Assistant may extend validity.

A source is also excluded if its helper is missing, unavailable, lacks date or
time, has an invalid timestamp, or appears more than once in the mapping.
Other valid sources continue supplying the average.

Enable **Temperature source notifications** for one English persistent
notification listing unavailable, invalid, or expired sources and helper
configuration problems. It clears when no issues remain. Sources belonging to
selected targets are omitted from alerts.
After turning notifications off, reload automations to clear an existing alert.

The average is converted to each writable input's unit. Values must fit that
target's accepted range; TRV-ZBL through ZHA accepts **−30 to 100 °C**.

## Example and verification

Two external sensors read **20 °C** and **22 °C**. Select a TP-WGZBA and a TRVZB:
both receive a **21 °C measured external temperature**, not a heating setpoint.
If the 20 °C source expires, the remaining source supplies **22 °C**.

1. Enable external mode on each target and cause a real source temperature change.
2. Check each device's external temperature input or remote reading. With the
   example above, expect **21 °C** on every eligible target.
3. Open the automation's **Traces** and confirm the writes ran for each target.
4. If notifications are enabled, make a source unavailable and check the alert;
   restore a valid reading and confirm it clears when no other issues remain.
5. After a repeated temperature report, allow up to a minute for its helper to
   update. A later attribute-only update should leave that stored time unchanged
   and keep the source valid until its validity period ends.

The device's main display may show a different quantity. See
[Check your automation](../../../checking/) for common checks. The guide is
based on source and offline validation; live Home Assistant and hardware
validation has not been performed here.
