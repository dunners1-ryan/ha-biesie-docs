# HABiesie — Alert System Test Plan
> Created: 2026-04-14
> Update after each test run with results and any fixes applied.
> Run this after any alert pipeline changes to verify end-to-end behaviour.
>
> **⚠️ 2026-08-21: this plan has never actually been run** — the Test Run Log below has
> exactly one entry, from creation day, with no Pass/Fail results filled in anywhere in
> the document. Meanwhile the alert pipeline changed substantially in the 4+ months
> since (BUG-A08 through BUG-A19, BUG-N15 through BUG-N18 — STD_Alerts breaking and
> getting fixed twice, Cancel Alert buttons added to every domain, delivery moving from
> `alert:` entity notifiers to `route_*_alert` automations). Two concrete stale claims
> found and fixed in a docs-only pass this session (temperature bypass claimed still
> pending — fixed since 2026-06-19; a deprecated camera referenced in a known-issue row).
> Treat every other expected-result cell as **unverified against current delivery
> mechanics**, not confirmed passing — re-read ALERTS_CONTRACT.md's current Domain
> Pipeline Audit (Section 4) before trusting a specific check in this plan, especially
> Test 6 (Security) and Test 7 (Quiet Hours), which test mechanisms that have since
> changed. This plan is due a real run, not just a doc-drift correction.
>
> **⚠️ 2026-08-24: Device Battery Fleet pipeline (`packages/alerts/alerts_device_
> batteries.yaml`) has no dedicated test in this plan at all** — do not confuse with
> TEST 4B below, which is the Power domain's inverter/UPS battery, a different pipeline
> entirely (see that package's own header: explicitly excludes/does not duplicate the
> device-fleet one). This session added a new `stale` severity tier to the device-fleet
> pipeline (a device that's stopped reporting for >`input_number.device_battery_stale_
> hours` now reports "stale" instead of trusting its frozen last-known SOC — see
> ALERTS_CONTRACT.md and PROJECT_STATE.md's 2026-08-24 session log entry for the full
> writeup) — this changes escalation/message mechanics for that domain exactly like
> the changes noted above did for others, so it belongs in this plan's scope, but there's
> no existing section to mark "due for re-run" since none was ever written. Needs a new
> TEST section (roster: `sensor.device_battery_fleet`, `sensor.device_battery_alert_
> context`, `binary_sensor.device_battery_alert_active`, `alert.device_battery_alert`,
> now also covering the `stale` severity path) before this pipeline can be considered
> covered by this plan.
>
> **⚠️ 2026-09-17: BUG-N18 (`notifiers: STD_Alerts` double-delivery) fully closed across
> all 13 affected files** (was 2 of 9 fixed as of the note above — see
> `NOTIFICATIONS_CONTRACT.md` BUG-N18 for the complete list: critical_sensor_health,
> device_battery, gas, dash_battery, device_power, media, presence, garden, doors, power,
> and all 4 temperature domains). Also fixed the same session: `not_from`/`not_to`
> reload-safety guards on 14 automations (`CODING_STANDARDS.md` Rule 3b) — a
> `template.reload` was found to spuriously re-trigger unguarded automations and, via the
> since-removed `notifiers:` blocks, bypass every delivery guard entirely. This changes
> delivery-path mechanics for essentially every domain in this plan at once (not
> escalation/message content, but whether a SECOND, unguarded push goes out on a config
> reload) — every "expected results" cell that assumes a single delivery per event should
> be re-verified, not just the domains this plan already flagged as stale. See
> `PROJECT_STATE.md`'s 2026-09-17 session log entry for the full incident writeup.
>
> **⚠️ 2026-08-31: same still-unwritten Device Battery Fleet TEST section now also needs
> to cover BUG-A22** — the `stale` severity path above got a second dimension: entities
> labelled `battery_monitor_sparse_reporter` (currently the 10 SNZB-04P Zigbee door/gate
> battery sensors) now check `input_number.device_battery_stale_hours_sparse` (96h)
> instead of the global `input_number.device_battery_stale_hours` (24h) in
> `sensor.device_battery_fleet`'s `eff_stale_h` calc. Live-verified this session that the
> override applies only to labelled entities (unaffected phones/watch/laptop still flagged
> `stale` correctly under the global threshold) but that was a state-inspection check via
> the Supervisor/WebSocket APIs, not a run through this plan. When the new TEST section
> above is finally written, add a case for: a `battery_monitor`-labelled entity that also
> carries `battery_monitor_sparse_reporter` should NOT go `stale` until
> `device_battery_stale_hours_sparse` hours have passed, even past the global threshold.
>
> **⚠️ 2026-08-31: BUG-S77 changed visitor-alert delivery mechanics and TEST 6 doesn't
> cover them at all** — Method A/B and the Expected Results table below only exercise
> `sensor.security_threat_level` → `binary_sensor.security_alert_active` (the repeat-
> reminder pipeline). The "Visitor at gate" push (`security_event_router`'s `visitor`
> branch, `security_automations.yaml`) is a separate, one-shot classifier-transition
> notification never touched by this test. This session added: a staff-aware cooldown
> (30s non-staff / 1800s staff-loitering, via `sensor.security_event_classification`'s
> new `staff` attribute), a scoped mute (`input_boolean.security_visitor_alerts_
> suppressed`), and a Cancel Alert action button (`input_boolean.visitor_alert_snoozed` +
> `automation.security_visitor_alert_cancel_from_notification` / `_snooze_reset`) — see
> SECURITY_CONTRACT.md BUG-S77. None of this has been exercised against a real gate event
> since shipping. When TEST 6 is finally run, add checks for: (1) a staff-hours gate-
> loitering event gets exactly one critical push then stays silent for 30min while staff
> remain, (2) a non-staff visitor still gets a fresh push every 30s, (3) tapping Cancel
> Alert (phone action + Telegram button) silences further pushes until staff leave or the
> gate's quiet 10min, (4) `security_visitor_alerts_suppressed` ON blocks the push entirely
> without affecting arrival/departure/intruder.
>
> **⚠️ 2026-08-31: new Vacuum alert pipeline (`packages/integrations/vacuum.yaml`) has no
> section in this plan at all** — same gap class as Garden (never had one either) and
> Device Battery Fleet above, not a regression of an existing tested pipeline. Built
> 2026-08-31: `binary_sensor.deebot_alert_active` (fault code OR low consumable lifespan,
> folded into one pipeline rather than two — see SMART_CLEANING_CONTRACT.md Section 3b) →
> `sensor.deebot_alert_context` → `automation.route_deebot_alert` (script.
> notify_system_event, Cancel Alert action) → `alert.deebot_alert` (not yet live, needs an
> HA restart — real delivery doesn't depend on it). Exercised once for real, not through
> this plan: error code 103 (wheel jam) fired live 2026-08-31 and a notification went out
> — confirmed by the user seeing it on the dashboard, not by a deliberate test run. Never
> exercised: the Cancel Alert button (mobile action + Telegram), the snooze/reset cycle, or
> the low-lifespan branch (all 3 consumables currently 92-97%, nothing to trigger it with).
> Needs a new TEST section (roster: `binary_sensor.deebot_alert_active`,
> `sensor.deebot_alert_context`, `alert.deebot_alert`, `input_boolean.deebot_alert_
> snoozed`, `input_boolean.deebot_alert_notify`) before this pipeline is covered by this
> plan — could reasonably fold into the eventual Device Battery Fleet section's write-up
> pass rather than a fully separate effort, since both are "new domain, no section yet"
> gaps discovered the same week.
>
> **⚠️ 2026-09-20: BUG-S85 changed what `input_boolean.security_alert_notify` does — TEST 6 is due for a re-run and
> must be extended.** It now ALSO mutes every `security_event_router` threat push (logged as `MUTED …`) and the pool
> siren, and is restored daily at 06:00 by `automation.security_alert_mute_morning_reset`. Add checks for: (1) mute
> ON + a grounds/visitor classification → logbook `MUTED` entry, no push; (2) mute ON → pool siren does not fire;
> (3) morning reset restores all three toggles (`security_alert_notify`/`security_system_enabled` on,
> `security_visitor_alerts_suppressed` off) and sends one information push; (4) nothing re-arms between
> mute-time and 06:00. Only (3) has been exercised so far (manual trigger, 2026-09-20). See SECURITY_CONTRACT.md BUG-S85.
>
> **⚠️ 2026-10-03: TEST 2 (Door/Gate Alerts) due for re-run — gate/garage action buttons added.**
> `notify_gate_opened`, `route_door_alert_repeat_reminder`, `route_door_sustained_open_escalation`
> and `house_secured_check` now attach Close Gate / Close Garage buttons (live-state, gated by
> `input_boolean.security_gate_alert_control_enabled` / `security_garage_alert_control_enabled`);
> visitor/perimeter/gate-activity security pushes attach Open Gate + Pedestrian. Check: buttons appear
> only for what's open, a tap moves the gate and `script.security_access_verify` stays silent, a tap
> with the toggle off is refused with a warning, Telegram buttons answer the callback. None exercised yet.
>
> **⚠️ 2026-09-02: TEST 2 (Door/Gate Alerts) doesn't cover the new laundry door+gate mute**
> — `input_boolean.laundry_door_alert_notify` (`alerts_doors.yaml`) mutes BOTH
> `binary_sensor.laundry_door_sensor` and `binary_sensor.laundry_security_gate_sensor`
> together (split out of the shared Tier 2 severity/`devices`-attribute loop into their
> own gated block, same pattern as the 2026-08-23 garage-door split-out) and auto-resets
> to `on` at 00:00:00 via `automation.laundry_door_alert_midnight_reset` — never exercised
> against a real open event, only toggled with the doors already closed (no-op check).
> Also added to the Operations → Security "Door Control" dashboard card, unverified in a
> browser. When TEST 2 is run, add checks for: (1) laundry door/gate open + mute OFF →
> `sensor.door_alert_context` and its `devices` attribute exclude both, same as any other
> closed door; (2) laundry door/gate open + mute ON → normal severity/notification
> behaviour, unaffected; (3) kitchen door / garage security gate remain unaffected by the
> mute either way (still in the shared Tier 2 loop); (4) mute left OFF overnight → back to
> `on` by the next day without manual intervention.
>
> **⚠️ 2026-09-11 (BUG-A24), updated 2026-11-23 (BUG-N19/BUG-A28): `clickAction`
> (tap-through) added to every domain's mobile push — still not exercised with a real
> push since shipping, on any version.** All 6 `notify_*_event` scripts send `clickAction`
> in the nested `data:` block of every warning/critical AND — as of 2026-11-23 — every
> `information`/escalation `notify.mobile_app_*` call too (previously only security/system
> had tap-through on info; the other 4 scripts used `notify.send_message`, which can't
> carry it — see NOTIFICATIONS_CONTRACT.md BUG-N19). Gas, Water Cooler, Vacuum, and Load
> Shedding (all `notify_system_event` callers, didn't exist at BUG-A24 time) also gained
> their own `click_url` override. See NOTIFICATIONS_CONTRACT.md "Alert Click-Through" and
> ALERTS_CONTRACT.md BUG-A24/BUG-A28 for the full per-domain default/override table. This
> is a delivery-payload change across every test in this plan (1 through 8 all send at
> least one push through one of these 6 scripts) — when each TEST is next run, add a check
> that tapping the notification opens the documented view, **including an information-
> severity push now, not just warning/critical**: Security→Security Control, Power→Power
> Control, Water→Water Control, Network/Temperature-WAN-LAN→Network Control,
> Media/Temperature-Device-Storage→Media Control, Batteries→Batteries, Device
> Power/System Health→HA System, Gas→Gas Bottles, Water Cooler→Water Cooler,
> Vacuum→Vacuum, Load Shedding→Power Control, Garden→Alerts page fallback (no dedicated
> view yet).

---

## 🎯 Test Objectives

1. Verify each alert domain fires correctly and appears in global context
2. Verify dashboard alert widget shows correct severity and device details
3. Verify notifications deliver to correct channels (mobile + Telegram)
4. Verify quiet hours suppress info-level correctly
5. Verify alerts clear correctly when condition resolves
6. Verify no duplicate notifications

---

## 📋 Pre-Test Checklist

Before running any test:
- [ ] HA fully loaded — no startup errors in logs
- [ ] `sensor.global_alert_context` = normal (no active alerts)
- [ ] `sensor.total_active_alerts` = 0
- [ ] Notifications enabled: `input_boolean.notifications_enabled` = ON
- [ ] Quiet hours OFF: `input_boolean.notifications_quiet_hours` = OFF
- [ ] Note current time — alerts dashboard shows last-changed timestamps

---

## 🌡️ TEST 1 — Temperature Alerts

**Easiest test — use threshold manipulation**

### Method
```
Developer Tools → States → input_number.device_temp_high_trigger
Set to: 30
Wait 10–15 seconds
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.device_temp_alert_active` | ON | |
| `sensor.device_temp_alert_context` | warning or critical | |
| `sensor.global_alert_context` | warning or critical | |
| Alert widget shows device name | e.g. "Asus ROG Router" | |
| Mobile notification received | ✅ | |
| Telegram notification received | ✅ | |
| Alert clears after threshold raised | ✅ | |

### Restore
```
Set input_number.device_temp_high_trigger back to 55
```

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

## 🔒 TEST 2 — Door/Gate Alerts

> ⚠️ **DUE FOR RE-RUN (2026-10-23):** non-perimeter doors now push via `route_door_entry_alert` / `alert.door_entry_alert` (45 s delay), kitchen + laundry door/gate have their own rules (study session / exit window), and `route_door_sustained_open_escalation` dedupes against it. Not yet exercised with a real door event — add cases: kitchen at night, laundry gate at night with/without study session.

**Trigger: Open main gate or leave it open past escalation threshold**

### Method A — Physical test
```
Open main gate
Wait > input_number.door_warning_escalation_minutes (default 5 min)
```

### Method B — Threshold manipulation
```
Developer Tools → States → input_number.door_warning_escalation_minutes
Set to: 0
Open/close main gate sensor via Developer Tools if no physical access
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.door_alert_active` | ON | |
| `sensor.door_alert_context` | warning → critical after escalation | |
| Alert widget shows gate name + duration | ✅ | |
| Mobile notification | ✅ | |
| Escalation notification after repeat interval | ✅ | |
| Alert clears when gate closed | ✅ | |

### Notes / Result
```
Date tested:
Result:
Issues found:
```

**⚠️ Due for re-run (2026-09-17):** `garage_door_sensor` no longer follows this test's
generic main-gate escalation path — its home-branch (`boundary_lights_on AND all_home`)
now caps at `warning` and can never reach `critical`; only the nobody-home branch
escalates to `critical` (after `door_warning_escalation_minutes`). See
`domains/ALERTS_CONTRACT.md` (Doors Domain change log, "Garage door critical restricted
to nobody-home"). This test plan has no garage-door-specific case — main gate/front
security gate behavior above is unaffected.

---

## 💧 TEST 3 — Water Alerts

> ⚠️ **Re-run due (2026-09-25):** `route_water_tank_alert` dedupe (`escalate` trigger now requires `water_alert_active` on) and `water_alert_active` / `water_alert_context` no longer treating "refilling + pump on" as bad changed alert-delivery behaviour (ALERTS_CONTRACT BUG-A27, WATER_CONTRACT Issue 21). Confirm one push per event, not two.

> ⚠️ **Re-run due (2026-11-01):** the no-rise warning notification (`script.notify_water_event`
> call inside `water_borehole_no_rise_protection`) gained three mobile action buttons —
> "Pool filling" (`WATER_DRAIN_POOL`), "Other known drain" (`WATER_DRAIN_OTHER`), "Unknown"
> (`WATER_DRAIN_UNKNOWN`) — handled by new automation `water_known_drain_response`
> (WATER_CONTRACT Issue 23, BUG-W04). Not yet tested live: pressing Pool/Other actually sets
> `input_boolean.water_known_drain_active` + `input_text.water_known_drain_reason`, clears
> `water_refill_aborted_due_to_safety`, and lets the control automation resume the fill;
> pressing Unknown leaves the abort flag set and logs it. Also confirm all 3 buttons render
> on each of the 4 mobile targets (no prior test of a 3-button push in this codebase to
> compare against) and that the Telegram mirror (which only carries a single
> inline-keyboard button via `telegram_action` — not wired up for this notification) simply
> has no buttons, rather than failing.

**Two test paths — threshold and state override**

### Method A — Lower depth threshold
```
Developer Tools → States → input_number.water_depth_critical
Set to: 2.0 (above current tank level — forces critical state)
Wait 10–15 seconds
```

### Method B — Force water_state directly
```
Note: sensor.water_state is a template sensor — cannot force it directly.
Use Method A or lower input_number.water_depth_low to trigger low state first.
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.water_alert_active` | ON | |
| `sensor.water_alert_context` | warning or critical | |
| `sensor.global_alert_context` | reflects water | |
| Alert widget shows tank level + depth | ✅ | |
| Mobile notification via script.notify_water_event | ✅ | |
| Water alert appears in active alerts list | ✅ | |
| Alert clears when threshold restored | ✅ | |

### Safety note
```
Do NOT test by actually running the tank dry.
Always restore thresholds immediately after testing.
```

### Restore
```
Set input_number.water_depth_critical back to correct value
Check WATER_CONTRACT.md for correct threshold values
```

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

## ⚡ TEST 4 — Power Alerts

> **⚠️ 2026-09-25: due for re-run.** `Power Battery Low Alert Active` and `Power Alert Context` now read the aggregate `sensor.inverter_battery_soc` (was per-inverter `sensor.inverter_1_battery`); snooze booleans (`power_alert_snoozed`) no longer reset to off on Core restart. Any expected-result cell keyed to `inverter_1_battery` is stale.

### TEST 4A — Grid Offline

### Method
```
Developer Tools → States
Find: group.inverter_grid
Override state to: off
Wait > input_number.grid_off_delay_trigger (default 20s)
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.power_grid_offline_alert_active` | ON | |
| `sensor.power_alert_context` | critical | |
| Alert widget shows grid offline | ✅ | |
| Mobile + Telegram notification | ✅ | |
| Battery runtime visible in alert details | ✅ | |

### Restore
```
Remove override on group.inverter_grid (set back to on)
```

---

### TEST 4B — Battery Low

### Method
```
Developer Tools → States → input_number.inverter_battery_soc_warning_trigger
Set to: 100 (forces battery always below threshold)
Wait 10–15 seconds
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.power_battery_low_alert_active` | ON | |
| `sensor.power_alert_context` | warning or critical | |
| Battery appears in alert devices list | ✅ — verified BUG-A07 fix | |
| SOC value shows in device detail | ✅ | |

### Restore
```
Set input_number.inverter_battery_soc_warning_trigger back to 30
```

---

### TEST 4C — Prepaid Drift

### Method
```
Developer Tools → States → sensor.prepaid_drift_percentage
Note: template sensor, cannot force directly.
Alternative: set input_number.prepaid_alignment_offset to extreme value
to cause drift, then run script.prepaid_realign_offset to restore.
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.prepaid_meter_drift_alert_active` | ON | |
| Prepaid appears in power alert devices list | ✅ — verified BUG-A07 fix | |
| Drift percentage shows in value field | ✅ | |

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

### ⚠️ TEST 4D — Pool/Geyser Switch Unavailable + Tuya Offline (NEW 2026-12-05, UNTESTED)
Added same day as POWER_CONTRACT Issue 43 (BUG-PWR-POOLOFF01) and INFRA_CONTRACT
BUG-INFRA-TUYA02 — this sub-test does not exist yet as a real run, only as a flag that
one is owed before these are trusted hands-off:

```
Method: unplug/power off the pool pump or geyser Tuya plug (or disable its Wi-Fi) for
30+ min; separately, do it to ALL tracked Tuya devices at once (geyser, pool, pond,
water tank sensor) to exercise the whole-outage path.
Expected:
  - Single device unavailable 30 min → automation.pool_pump_switch_unavailable_alert /
    automation.geyser_switch_unavailable_alert fires a warning; recovery → info after
    reconnect (only if out >30 min).
  - ALL devices unavailable → sensor.tuya_cloud_health = "offline" within a tick;
    automation.tuya_cloud_offline_alert fires a warning at 15 min instead of the two
    device-specific alerts (they defer to it — verify no duplicate notifications);
    reload attempted only if sensor.wan_noc_status is not "offline".
  - Pool running when the switch is forced off-hours (16:05-07:55) →
    automation.pool_pump_after_hours_watchdog turns it off within 15 min.
  - script.pool_verified_turn_off escalates to a critical alert only if the plug
    genuinely won't confirm off after retries — not yet verified against a real
    stuck plug.
Restore: reconnect the device(s); confirm recovery notifications and that
sensor.tuya_cloud_health returns to healthy.
```
Date tested: _(not yet run)_

---

## 🌐 TEST 5 — Network Alerts

### Method A — Lower uptime trigger
```
Developer Tools → States → input_number.network_uptime_trigger
Set to: 1
Restart any monitored network device OR wait for next ping cycle
```

### Method B — Disconnect a monitored device briefly
```
Power cycle a switch or access point briefly
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.network_alert_active` | ON | |
| `sensor.network_alert_context` | warning or critical | |
| **Real-time update** — no 60s lag | ✅ — verified BUG-A05 fix | |
| `sensor.global_alert_context` updates immediately | ✅ | |
| Mobile notification | ✅ | |

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

## 🛡️ TEST 6 — Security Alerts

> ⚠️ **Re-run due (2026-09-25):** `security_alert_repeat_reminder` now resolves one camera for name + image (SECURITY_CONTRACT BUG-S86). At the 5-min reminder confirm a single "Camera:" line and that the image matches it.

### Method A — Lower threat score threshold
```
Trigger any rear camera motion (wave hand, walk past)
Verify sensor.security_threat_level reaches "warning"
```

### Method B — Force threat level
```
Developer Tools → Template → test template:
{{ states('sensor.security_threat_level') }}
Then manually trigger motion on a camera
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| `binary_sensor.security_alert_active` | ON during threat | |
| `sensor.security_alert_context` | warning or critical | |
| Alert widget shows classification + camera | ✅ | |
| `skip_first: true` means NO duplicate with security_automations notification | ✅ | |

> **⚠️ Due for re-run — 2026-09-15 (BUG-A25):** `binary_sensor.security_alert_active` no
> longer treats `elevated` as alert-worthy while anyone's home (only `warning`/`critical`
> do now). Method A/B above target `warning`, which is unaffected — but add a case with
> someone home AND a rear-camera trigger that only reaches `elevated` (e.g. a single
> uncorroborated grounds hit) and confirm NO push/repeat-reminder fires in that case,
> confirming it still fires when nobody's home. Same-day follow-up: the "Camera:" field in
> both `alert.security_alert` and the repeat-reminder now reads `sensor.security_trigger_
> camera` instead of `input_text.security_last_motion_camera` — confirm the reported
> Camera name matches a currently-active camera consistent with the Path field, not a
> stale/unrelated one. See ALERTS_CONTRACT.md BUG-A25.
>
> **⚠️ Also due for re-run — 2026-09-17 (BUG-A26):** the repeat reminder now attaches
> `input_text.security_last_motion_image` as `image:` — confirm a "Security Alert still
> active" push actually renders a photo (it never did before this fix). See
> ALERTS_CONTRACT.md BUG-A26. Separately (BUG-L25, LIGHTING_CONTRACT.md): `security_
> visibility_poor`/`security_weather_low_light` gained 10min delay_on/delay_off — no test
> in this plan currently exercises boundary/entrance lighting stability during fluctuating
> weather; worth adding one on the next partly-cloudy day. Also (SECURITY_CONTRACT.md
> BUG-S80, live-verified this session): `sensor.security_threat_level` no longer sticks at
> `elevated` for staff-on-site grounds/perimeter motion — add a case with a scheduled
> gardener/maid window active and confirm `threat_level` reads `low` (not `elevated`) for
> their ordinary movement, and that `boundary_security_off` releases lights normally
> instead of waiting for them to leave.
| Escalation reminder after 5 min if threat persists | ✅ | |
| Alert clears after motion stops + delay_off (30s) | ✅ | |

### False Positive Status (Dogs)
```
Current debounce settings:
- Rear cameras: delay_on 2s, delay_off 45s
- Adjustment needed: increase delay_on if dogs still triggering

To tune: increase delay_on for cam09/cam10/cam11 to 5s
This means motion must persist 5s before valid trigger
Dogs typically trigger 1-3s bursts
```

### Notes / Result
```
Date tested:
Result:
Dog false positive rate:
Adjustment made:
```

---

## 🔔 TEST 7 — Quiet Hours Suppression

### Method
```
1. Enable quiet hours: input_boolean.notifications_quiet_hours = ON
2. Trigger an INFO-level alert (lower temp threshold to 30°C)
3. Verify NO mobile notification received
4. Verify NO Telegram message received
5. Trigger a WARNING-level alert (lower battery trigger to 100%)
6. Verify warning notification IS received despite quiet hours
7. Restore all thresholds and disable quiet hours
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| Info alert fires → no notification | ✅ suppressed | |
| Warning alert fires → notification received | ✅ bypasses quiet hours | |
| Critical alert fires → notification received | ✅ always delivered | |
| Alert still visible in dashboard during quiet hours | ✅ — only notifications suppressed | |

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

## 📊 TEST 8 — Global Context Aggregation

**Verify global_alert_context reflects highest severity across all domains**

### Method
```
1. Trigger info-level alert only → global = info
2. Add warning-level alert → global = warning  
3. Add critical-level alert → global = critical
4. Resolve critical → global drops back to warning
5. Resolve warning → global drops back to info
6. Resolve all → global = normal
```

### Expected Results
| Check | Expected | Pass/Fail |
|---|---|---|
| Global context = highest active severity | ✅ | |
| Dashboard header card updates in real-time | ✅ | |
| Alert counts (critical/warning/info) correct | ✅ | |
| Acknowledged alerts show in acknowledged section | ✅ | |
| Acknowledging doesn't clear the underlying alert | ✅ | |

### Notes / Result
```
Date tested:
Result:
Issues found:
```

---

## 🐛 Known Issues / Accepted Behaviours

| Issue | Status | Notes |
|---|---|---|
| Dogs triggering rear cameras | 🟡 Ongoing (re-verify — not checked in this pass) | delay_on tuning in progress — hardware fix (NVR zones) preferred. SECURITY_CONTRACT.md's active bug catalog is the current source for camera false-positive status, not this row. |
| ~~cam01/cam04/cam07 no snapshots~~ | ✅ Moot, doc-drift correction 2026-08-21 | `cam01` was deprecated 2026-05-08 (replaced by ipcam01+ipcam02) — no longer part of the active camera fleet at all, so a snapshot gap referencing it can't recur. cam04/cam07 status not re-checked this pass. |
| Water alert fires at 10% tank level | ✅ By design (threshold recalibrated since — see below) | Threshold is `input_number.water_depth_critical`, now 0.25m default (≈12.8% of the 1.95m max depth, per WATER_CONTRACT.md's 2026-07-17 dashboard recalibration) — the "10%" figure here is a rough approximation, not exact, but the by-design status still holds. |
| Security alert skip_first = true | ✅ By design (delivery mechanism has changed since, see note below) | Avoids duplicate with security_automations immediate notify. **Note 2026-08-21:** `alert.security_alert`'s own `notifiers:` was removed 2026-07-10 (BUG-A10) — repeats now deliver via `automation.security_alert_repeat_reminder`, and a Cancel Alert button was added 2026-08-18 (BUG-A19). This test's specific expected-results checklist (Test 6) predates both changes and should be re-read against ALERTS_CONTRACT.md's current Security Domain section before re-running. |
| ~~Temperature alerts bypass notify script~~ | ✅ FIXED — doc-drift correction 2026-08-21 | BUG-A03 fixed 2026-06-19 (confirmed again live during today's ALERTS_CONTRACT.md sweep) — temperature routing automations call `script.notify_system_event`, not `notify.STD_*`. No longer "pending" or "on the Group C fix list" (that list is itself fully done, see PROJECT_STATE.md Group C). |
| Known Problems with notes (ALERTS_CONTRACT.md Section 4D) | 🔴 Re-run owed, never executed | Added 2026-12-05 — mark/remove verified once via the Supervisor API (gas alert: totals dropped, alert acknowledged, survived a template reload) and a 30-min auto-clear timer was started but not watched to completion. No test here yet for: a real repeat notification actually suppressed, dashboard mark/remove buttons clicked by hand, or survival across a full HA restart. Add as TEST 9 next time this pipeline is touched. |

---

## 📅 Test Run Log

| Date | Tests Run | Pass | Fail | Notes |
|---|---|---|---|---|
| 2026-04-14 | Pipeline implementation | — | — | BUG-A01/02/04/05/07 fixed |
| | | | | |

---

*Last updated: 2026-04-14*
*Update after each test session with results*
