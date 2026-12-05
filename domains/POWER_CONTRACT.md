# HABiesie — Power & Energy Domain Contract
> **Living contract.** Produced by deep audit on 2026-04-13.  
> Update after every meaningful change to the power package.  
> This document supersedes `POWER_CONTEXT.md` — keep both in sync.
>
> **2026-08-21 deep drift sweep** (following the same-day 9-domain audit; POWER wasn't in
> that original list since it'd had targeted issue-closures earlier the same day, but
> never the systematic sweep): File Inventory's `power_helpers.yaml` role and the
> "Layering Violation" section both still described the pre-Issue-17 state (mixed
> `group:`/`template:` content) even though Issue 17 (same file, Known Issues) already
> documents it fixed — corrected. Section 13's Recommendations 1/2/5/6 were all already
> done (confirmed live) and Recommendation 3 was superseded by a different 4-factor Buy
> Score v2 design (Section 14's Implementation Checklist already knew this — Section 13
> didn't) — none were marked. Section 12's Error Signatures table had a stale
> `group.security_power_sensors` "missing" row for what's actually a naming confusion
> already resolved and explained in the Sprint 2 checklist. No code changes — doc-only,
> this domain's Known Issues catalog (Section 11) was already accurate and current.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [File Inventory](#2-file-inventory)
3. [Inverter Register Map](#3-inverter-register-map)
4. [Measurement Model](#4-measurement-model)
5. [Entity Reference — Real-Time Sensors](#5-entity-reference--real-time-sensors)
6. [Entity Reference — Energy & Prepaid](#6-entity-reference--energy--prepaid)
7. [Entity Reference — Strategy & Decision Layer](#7-entity-reference--strategy--decision-layer)
8. [Entity Reference — Input Helpers](#8-entity-reference--input-helpers)
9. [Data Flow Maps](#9-data-flow-maps)
10. [Cross-Domain Interface](#10-cross-domain-interface)
11. [Known Issues](#11-known-issues)
12. [Error Signatures (Watchman-Confirmed)](#12-error-signatures-watchman-confirmed)
13. [Optimization Recommendations](#13-optimization-recommendations)
14. [Implementation Checklist](#14-implementation-checklist)
15. [Package Architecture & Dependency Analysis](#15-package-architecture--dependency-analysis)

---

## 1. System Overview

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    MEASUREMENT LAYER                            │
│                                                                 │
│  Inverter 1 (Master)          Inverter 2 (Slave)               │
│  ├─ grid_power                ├─ pv_power                      │
│  ├─ grid_import/export        ├─ load_power                    │
│  ├─ losses                    ├─ battery_power                 │
│  └─ BMS / battery SOC         └─ PV string 1 & 2              │
│                                                                 │
│  Prepaid Meter (Eskom)        Solcast (Forecast)               │
│  └─ lifetime_import (manual)  └─ forecast_today / next_hour   │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                  AGGREGATION LAYER (power_core.yaml)            │
│                                                                 │
│  house_solar_power      = inv1_pv + inv2_pv                    │
│  house_load_power       = inv1_load + inv2_load                │
│  house_grid_power       = inv1_grid + inv2_grid                │
│  house_battery_power    = inv1_batt + inv2_batt                │
│  inverter_battery_soc   = (inv1_soc + inv2_soc) / 2           │
│  inverter_pv_power      = alias of house_solar_power           │
│  inverter_load_power    = alias of house_load_power            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│              DERIVED / FINANCIAL LAYER                          │
│                                                                 │
│  energy_core.yaml    ─── energy flow split, percentages        │
│  energy_helpers.yaml ─── utility meters, daily/monthly totals  │
│  prepaid_core.yaml   ─── authoritative balance, drift model    │
│  prepaid_strategy.yaml── buy score, depletion date, decision   │
│  solar_core.yaml     ─── export potential, surplus             │
│  solar_clipping.yaml ─── unused power, opportunity level       │
│  solar_state.yaml    ─── ramp rate, confidence, stability      │
│  battery_runtime.yaml─── program-aware runtime estimation      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│               STRATEGY / DECISION LAYER                         │
│                                                                 │
│  power_state.yaml     ─── house_power_health, power_state      │
│  power_strategy.yaml  ─── power_strategy, severity             │
│  energy_state.yaml    ─── orchestrator, resilience hours       │
│  grid_risk.yaml       ─── grid_risk_level, grid_risk_severity  │
│  battery_state.yaml   ─── battery_state_health                 │
│  solar_forecast.yaml  ─── inverter mode automation             │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│              CONSUMER LAYER (cross-domain)                      │
│                                                                 │
│  Water: binary_sensor.water_refill_allowed                     │
│  Alerts: sensor.house_power_health → alert routing             │
│  Lighting: sensor.power_state → energy save mode               │
│  Automations: energy_orchestrator_state → load scheduling      │
└─────────────────────────────────────────────────────────────────┘
```

### Hardware

| Component | Details |
|---|---|
| Inverter 1 (Master) | Sunsynk — measures grid, losses, BMS |
| Inverter 2 (Slave) | Sunsynk — measures PV, load, battery |
| PV strings | 4× MPPT (2 per inverter), max ~10.8 kW |
| Panels | 24× 430W JA Solar, installed 2021, north-facing (9.89 kWp nameplate, 23 usable × 430W). 1 unit damaged → 23 usable (the damaged unit itself is rated 435W, user-confirmed — not the fleet spec; a prior "24× 435W" label elsewhere was a mislabel, corrected 2026-08-21). Temporarily fully disconnected 2025-09-09→13 for roof maintenance (string reconnect confirmed via recorder data — see `private_docs/POWER_SYSTEM_AUDIT_2026.md` §3.2); still within panel warranty (2021 install) at time of writing |
| Battery bank | ~48,230 Wh total (48.2 kWh) — 3× Greenrich AF1600 (314Ah, 51.2V, 16S1P). Replaced 2× Freedom Won units 2026-06-17 (see Cost History below) — those units had suffered BMS damage from a 2025-05-16 lightning event (inverter offline 2025-05-22→06-03, ran on a 5kW loan battery in the interim; fully stable again 2025-06-05) |
| Grid | Eskom prepaid meter — **Empire CIU EV-KP**, Johannesburg City Power Area 3-11 Weltevredenpark |
| Solar forecast | Solcast integration |
| Load shedding | SePush/load_shedding integration |

### Cost History

System capex only (not personal budget/cash-flow — that stays in
`private_docs/SOLAR_UPGRADE_ROI_2026.md`, never here):

| Date | Item | Total | Trade-in/offset | Net |
|---|---|---|---|---|
| 2026-06-17 | Battery swap: 2× Freedom Won → 3× Greenrich AF1600 (48.2kWh). Included maintenance, panel-string fix, string reorg | R114,872 | R56,000 (sale of old batteries) | **R58,872** |
| On hold — tentatively 2026-09-04 (was 09-01, before that 08-31, before that 08-28, three slips — see below) | 12× 620W Canadian Solar bifacial panels + inverter swap (2×5.5kW SunSynk → 12kW Deye) via Vantage quote, not yet executed | ~R64,284 (R54,684 quote + R9,600 panels) | R10,000 net inverter trade-in already reflected in quote total | ~R64,284 |

**2026-08-29 (user-reported):** install date slipped from 2026-08-28 to **2026-08-31
(Monday)** — DB-consistent: solar production through 2026-08-28 still tracks the existing
9.89kWp array's range (see `POWER_SYSTEM_PERFORMANCE_LOG.md`'s 2026-08-29 entry), not the
17.33kWp post-upgrade profile. No reason given for the slip; not yet a concern.

**2026-08-31 (user-reported):** install date slipped again, 2026-08-31 → tentatively
**2026-09-01 (Tuesday)**, "maybe" — this time with a stated reason (still waiting on the
panels). DB-consistent as before: solar production through 08-31 still tracks the existing
9.89kWp array (see `POWER_SYSTEM_PERFORMANCE_LOG.md`'s 2026-08-31 entry). Two slips deep now
without the Vantage deposit-payment status being reconfirmed.

**2026-09-02 (user-reported):** now **on hold** — a genuine panel delivery problem, not
another unexplained date push. User is evaluating alternative panel suppliers; tentatively
re-targeting **2026-09-04 (Friday)**, treated as a placeholder pending that decision, not a
firm date. DB-consistent: solar production through 09-02 still tracks the existing 9.89kWp
array (see `POWER_SYSTEM_PERFORMANCE_LOG.md`'s 2026-09-02 entry). Three slips deep now
without the Vantage deposit-payment status being reconfirmed.

**2026-12-05 (user-reported):** panels did not arrive and the deposit was refunded. The upgrade
row above is no longer an open order; whether to re-quote is undecided.

Full ROI/payback analysis for both line items: `private_docs/POWER_SYSTEM_AUDIT_2026.md`
(battery swap — inconclusive as of 2026-08, see its §3.3/§5) and
`private_docs/SOLAR_UPGRADE_ROI_2026.md` (pending panel/inverter swap).

---

## 2. File Inventory

**Package path:** `packages/power/` — 27 files

| File | Role | Layer |
|---|---|---|
| `power_core.yaml` | Dual-inverter aggregation — all unified sensors | Aggregation |
| `power_helpers.yaml` | `input_boolean`/`input_select`/`input_number`/`input_datetime` helpers only | Helpers |
| `power_templates.yaml` | Per-inverter PV, battery, grid sub-sensors | Derived |
| `power_state.yaml` | house_power_health, power_state, inverter health, freq/temp; iron/vacuum-dock shared-plug power-signature split (2026-10-18, see Plug Device Change Log) | State |
| `power_statistics.yaml` | Rolling average sensors + solar forecast accuracy + 4-state weather correlation + season factor (P6 2026-06-14); 2026-12-05 (Issue 45, BUG-PWR-FCACC01): `solar_forecast_accuracy_7d`, `inverter_production_7d_stdev`, `house_load_7d_mean` repointed from live-updating sensors to new once-daily `solar_ratio_daily_final` (21:00), `solar_production_daily_final` (21:00), `house_load_daily_final` (23:50) trigger-template sensors, so the `sampling_size: 7` statistics actually mean 7 days, not 7 updates; 337 lines | Derived |
| `power_strategy.yaml` | power_strategy, power_strategy_status, severity | Decision |
| `power_automations.yaml` | Power domain automations — migrated from automations.yaml; includes `pool_pump_solar_control` + `automation.pool_manual_run`/`script.pool_manual_run` (added 2026-09-11, mirrors geyser's manual run) + `manual_run_stale_flag_watchdog` (pool+geyser stuck-flag recovery, 2026-10-26) | Automation |
| `overload_shedding.yaml` | Grid-off load shedding (Issue 44, BUG-PWR-OVERLOAD01, 2026-12-05): air fryer → pool → geyser → borehole (unless tank ≤ `water_depth_minimum_safety`) → Luke aircon fan → office aircon fan, one per 12s above `overload_shed_limit_w` (9000W default); warning + manual "Shed next item now" notification button from `overload_warn_limit_w` (7000W) while grid is off; grid-on warning only above `overload_warn_limit_w`; shed items held off until grid back 5 min, then released with no auto-restore; 299 lines; not yet live-tested in a real outage | Automation |
| `geyser_automations.yaml` | Geyser heat pump scheduling — 11 automations (turn_on, morning_backstop, turn_off, sports_night_scheduler, manual_run, heat_up_duration_capture, reached_temp_tracker, period_energy_snapshot, daily_minimum_check, morning_override_midday_clear, switch_unavailable_alert) + script.geyser_manual_run (E2 2026-06-14; E4 retrofit: orchestrator gate, midday solar-gated, at-temp proxy, window helpers, emergency off; grown to 10 automations across E5-E10 + BUG-PWR-GEYSER01-06 — count corrected 2026-09-15, was stale at "4" since at least E4; E11/E12 2026-09-23: reheat-message cause softened, `staff_on_site` replaces hardcoded Mon/Thu, `geyser_sports_night_override` added to sports_night_scheduler; 2026-10-27 Issue 41: Branch 3 midday-reached-temp skip, seasonal weekday start trigger split; 2026-12-05: 11th automation `geyser_switch_unavailable_alert` added (BUG-PWR-POOLOFF01 follow-up, Issue 43); 2449 lines, count corrected from stale "2334") | Automation |
| `power_contract.yaml` | Documentation notes only — no executable YAML | Docs |
| `battery_runtime.yaml` | Program-aware battery runtime, severity, confidence | Derived |
| `battery_state.yaml` | battery_state_health (strong/healthy/low/critical) | State |
| `energy_core.yaml` | Energy flow split sensors, percentages, integration sensors | Derived |
| `energy_helpers.yaml` | Area utility meters, energy series template sensor | Helpers |
| `energy_state.yaml` | Orchestrator state, economy score, loss analysis, statistics sensors | State |
| `grid_risk.yaml` | grid_risk_level, grid_risk_status, grid_dependency_eta | State |
| `grid_state.yaml` | grid_state_health (stable/risk/unstable/offline) | State |
| `load_control.yaml` | Load enable/disable helpers + turn-off automations (geyser/pool/borehole) + disabled-too-long reminder alert (Issue 24, 2026-07-17) | Helpers + Automation |
| `load_shedding.yaml` | **EMPTY** — content migrated to `packages/load_shedding/` (2026-04-21) | — |
| `prepaid_core.yaml` | Prepaid balance, drift model, utility meters, automations | Core + Derived |
| `prepaid_helpers.yaml` | All prepaid input_number helpers | Helpers |
| `prepaid_strategy.yaml` | Buy score, buy decision, depletion date, net position | Decision |
| `solar_clipping.yaml` | Unused power, opportunity level, efficiency loss, clipping; solar_production_vs_capacity (P6) | Derived |
| `solar_core.yaml` | Solar export potential, surplus sensor + binary_sensor | Core |
| `solar_forecast.yaml` | Forecast sensors, inverter mode automation (3h) | Derived + Automation |
| `solar_helpers.yaml` | solar_surplus_threshold, solar_export_tariff | Helpers |
| `solar_state.yaml` | Solar status, ramp rate, confidence, stability, window; solar_vs_forecast_ratio_today (P6) | State |

**Load shedding package path:** `packages/load_shedding/` — 1 file (new 2026-04-21, requires restart)

| File | Role |
|---|---|
| `load_shedding_templates.yaml` | Status card, active binary_sensor, severity, minutes countdown |

### Layering Violation — ✅ RESOLVED 2026-08-21, doc-drift correction (this section was stale)

This section used to say `power_helpers.yaml` mixed `group:` and `template: sensor:`
blocks into the helpers layer. That's the same fact already marked resolved in Known
Issues (Issue 17 below) — the `group:` block (11 inverter comparison groups) and
`template:` block (~30 combined-inverter sensors) were moved into `power_templates.yaml`
that same day. Confirmed live 2026-08-21: `power_helpers.yaml` now contains only
`input_boolean`/`input_select`/`input_number`/`input_datetime` keys — no `group:` or
`template:` at all. File Inventory row above corrected to match. This is exactly the
"Known Issues accurate, rest of the doc not" pattern — see `/update-docs` step 3a.

---

## 3. Inverter Register Map

### Master/Slave Assignment

```
Inverter 1 = MASTER
  Solarman device: inverter_1_*
  Measures:
    sensor.inverter_1_grid_power         ← grid import/export (W)
    sensor.inverter_1_today_energy_import← today grid imported (kWh)
    sensor.inverter_1_total_energy_import← lifetime grid imported (kWh)
    sensor.inverter_1_pv_power           ← string 1+2 PV (W)
    sensor.inverter_1_pv1_power          ← string 1 (W)
    sensor.inverter_1_pv2_power          ← string 2 (W)
    sensor.inverter_1_pv1_voltage        ← string 1 voltage (V)
    sensor.inverter_1_pv2_voltage        ← string 2 voltage (V)
    sensor.inverter_1_battery_state      ← charging/discharging/idle
    sensor.inverter_1_battery_temperature
    sensor.inverter_ac_temperature       ← AC temperature (max of both)
    sensor.inverter_dc_temperature       ← DC temperature (max of both)
    sensor.inverter_1_battery            ← contributes to averaged SOC (⚠️ RENAMED
                                            2026-08-18, BUG-PWR-DOCDRIFT02: doc previously
                                            said sensor.inverter_1_battery_soc, which does
                                            not exist — 404, confirmed live)
    sensor.inverter_1_load_power         ← contributes to combined load

Inverter 2 = SLAVE
  Solarman device: inverter_2_*
  Measures:
    sensor.inverter_2_pv_power           ← string 3+4 PV (W)
    sensor.inverter_2_pv1_power          ← string 3 (W)
    sensor.inverter_2_pv2_power          ← string 4 (W)
    sensor.inverter_2_pv1_voltage        ← string 3 voltage (V)
    sensor.inverter_2_pv2_voltage        ← string 4 voltage (V)
    sensor.inverter_2_battery_power      ← battery charge/discharge (W)
    sensor.inverter_2_load_power         ← contributes to combined load
    sensor.inverter_2_battery            ← contributes to averaged SOC (⚠️ RENAMED
                                            2026-08-18, BUG-PWR-DOCDRIFT02 — see above)
```

### Combined Sensor Aggregation Rules

| Combined Sensor | Rule | Source |
|---|---|---|
| `sensor.house_solar_power` | inv1_pv + inv2_pv | power_core.yaml |
| `sensor.house_load_power` | inv1_load + inv2_load | power_core.yaml |
| `sensor.house_grid_power` | inv1_grid + inv2_grid | power_core.yaml |
| `sensor.house_battery_power` | inv1_batt + inv2_batt | power_core.yaml |
| `sensor.inverter_battery_soc` | (inv1_soc + inv2_soc) / 2 | power_core.yaml |
| `sensor.inverter_ac_temperature` | max(inv1, inv2) | power_state.yaml |
| `sensor.inverter_dc_temperature` | max(inv1, inv2) | power_state.yaml |
| `sensor.inverter_grid_frequency` | (inv1_freq + inv2_freq) / 2 | power_state.yaml |

### Known Aggregation Workaround — ✅ REMOVED 2026-08-21 (doc-drift correction 2026-09-03)

`sensor.inverter_today_energy_import` used to compute `inverter_1_today_energy_import * 2`
when inverter_2 read zero (Solarman Slave quirk where it doesn't reliably report grid
import). **This was deleted as dead code 2026-08-21 — see Issue 7 below.** This section
still described it as a live, current workaround for two weeks after removal; corrected
during the 2026-09-03 dashboard-bug session that found the one real consumer Issue 7's
"zero consumers" repo grep had missed (a `.storage/lovelace.*` dashboard card, outside
`packages/`). The real authoritative daily grid-import figure is
`sensor.grid_energy_import_today` (UI-defined `utility_meter` helper).

### PV String Layout

```
Inverter 1 (Master):
  PV1 → string 1 (roof section A)
  PV2 → string 2 (roof section B)

Inverter 2 (Slave):
  PV1 → string 3 (roof section C)
  PV2 → string 4 (roof section D)

sensor.inverter_1_pv_voltage = max(pv1_voltage, pv2_voltage)  ← BUG: elif branch uses wrong entity
```

---

## 4. Measurement Model

### Physical Meter — Empire CIU EV-KP

The prepaid meter is **physically separate from the inverter system** — it has no network connection and is NOT integrated into HA. All readings are entered manually.

| Meter Code | Reading | Notes |
|---|---|---|
| `1.8.0` | Lifetime total import (kWh) | → `input_number.prepaid_meter_lifetime_import` |
| `1.9.0` | Monthly import (kWh) | Reference/cross-check only |
| `98.2.1` | Yesterday import (kWh) | Reference/cross-check only |
| `C.51.0` | Current remaining balance (kWh) | → `input_number.prepaid_units` |

### Source of Truth Hierarchy

```
Priority 1 (AUTHORITATIVE — manual entry):
  input_number.prepaid_meter_lifetime_import
  └── Manually entered from physical meter display (code 1.8.0)
  └── ONLY updated when user reads physical meter

Priority 2 (OPERATIONAL — high-frequency):
  sensor.grid_energy_import_total
  └── Inverter 1 cumulative grid import
  └── Resets on power cycle — drift accumulates over time

Priority 3 (RECONCILIATION — manual correction):
  input_number.prepaid_alignment_offset
  └── Corrects accumulated drift between priorities 1 and 2
  └── Applied as: authoritative_usage = inverter_total + offset - baseline
```

### Authoritative Balance Formula

```
sensor.prepaid_units_used_authoritative =
    sensor.grid_energy_import_total
  + input_number.prepaid_alignment_offset
  - input_number.initial_prepaid_grid_import    (baseline at last meter reading)

sensor.prepaid_units_left_authoritative =
    input_number.prepaid_meter_lifetime_import
  - sensor.prepaid_units_used_authoritative
  (capped at prepaid_units input if positive)

sensor.prepaid_units_left_safe =
    IF drift_pct > 1%:
      input_number.prepaid_units    (manual override, from physical meter display)
    ELSE:
      sensor.prepaid_units_left_authoritative
```

### Drift Model

```
sensor.prepaid_grid_meter_drift =
    sensor.grid_energy_import_total - sensor.prepaid_meter_lifetime_import

sensor.prepaid_drift_percentage =
    (drift / prepaid_meter_lifetime_import) * 100

When drift_pct > 1%:
  → prepaid_units_left_safe switches to manual input
  → reconciliation suggestion and auto-realign offered

Auto-realign script (script.prepaid_realign_offset):
  → sets alignment_offset to match current actual readings
```

### Known Drift Pattern

Daily reconciliation is required because:
- Physical meter updates infrequently (daily or on-demand)
- Inverter records continuously but is subject to resets, reboots, and startup lag
- **Measurement mismatch**: Inverter measures AC-side; meter measures after wiring losses — this creates structural ±1-3% monthly variance even without resets
- Expected variance: **±1-3% monthly** (grid losses + meter type differences)

**Monitoring**: Check `sensor.prepaid_grid_meter_drift` and `sensor.prepaid_drift_percentage` regularly. If drift > 5%, use the "Realign Prepaid Offset" script button to correct.

**Auto-reconciliation (added 2026-04-22):** `prepaid_auto_reconcile` automation triggers on `input_number.prepaid_meter_lifetime_import` change. If drift % exceeds `input_number.prepaid_drift_threshold` (default 2%), calls `script.prepaid_realign_offset` automatically and notifies via `script.notify_power_event`.

**Balance confidence (added 2026-04-22):** `sensor.prepaid_balance_confidence` (0–100%) — graduated score: 100% at drift <0.5%, decays linearly to 50% at 2%, to 0% at 5%+. Additional -2%/day penalty for each day over 30 since last meter verification (`input_datetime.prepaid_last_meter_verification`), max penalty 30%.

**Drift history tracking (added 2026-04-23):** `script.prepaid_realign_offset` enhanced — captures drift kWh immediately before each realign into `input_number.prepaid_drift_at_last_realign`, stamps `input_datetime.prepaid_last_realign_time`, and calculates `sensor.prepaid_drift_rate_per_day` (kWh/day since last realign). Notification includes WORSENING/IMPROVING trend flag. `weekly_prepaid_meter_verification_reminder` bug fixed — no longer stamps `prepaid_last_meter_verification` on reminder fire (only realign click counts as verification).

**Prepaid top-up workflow (correct order):**
1. Enter `prepaid_meter_lifetime_import` (1.8.0) + `prepaid_units` (C.51.0) → click **Realign** (establishes ground truth, records drift)
2. Enter purchase details → click **Update Prepaid Units** (snapshots grid baseline on clean post-realign state)

**Edge case — meter reading taken AFTER the voucher was already applied** (e.g. missed/late entry, or a voucher that timed out on the meter and was re-keyed later, 2026-07-03 incident): step 2's "Update Prepaid Units" button ADDS the purchase kWh on top of the current `prepaid_units` balance — correct only if the balance you Realigned to in step 1 does NOT already include that purchase. If your fresh meter reading already reflects the purchase (post-application), do NOT click Update Prepaid Units as normal — it will double-count the kWh into the balance. Instead: Realign as normal (safe, only touches drift/offset), then manually set `input_number.initial_prepaid_grid_import` to the live `sensor.grid_energy_import_total` (mirrors what Update would have snapshotted), then add the purchase's units/cost/fixed-charge directly to `prepaid_total_units`/`prepaid_total_spent`/`prepaid_fixed_cost_paid` (and the month/year equivalents below) without touching `prepaid_units` again. Verify first via meter math: `balance_delta + consumption_since_last_reading` should equal the purchased kWh, confirming the voucher actually landed before backfilling.

**Prepaid diagnostic (added 2026-04-23):** `pyscript.prepaid_diagnostic` (mirrors `power_snapshot.py` pattern) — creates persistent_notification with full reconciliation state, drift trend, balance cross-check, and realign preview. Callable via `script.prepaid_diagnostic` dashboard button or Developer Tools → Services.

**`sensor.prepaid_net_position_this_month`**: Always available (no guard, all inputs use `| float(0)`). Returns 0 at month start before utility meters accumulate. Formula: `solar_savings_this_month - prepaid_spend_this_month`.

### Reliability Classification

| Tier | Sensors | Trust | Notes |
|---|---|---|---|
| AUTHORITATIVE | `prepaid_meter_lifetime_import`, `prepaid_units_left_safe` (when drift low) | High | Manual entry is ground truth |
| OPERATIONAL | `grid_energy_import_total`, `inverter_battery_soc`, `house_solar_power` | High | High frequency, reset risk |
| DERIVED/RELIABLE | `prepaid_units_used_authoritative`, `prepaid_drift_percentage`, `energy_independence` | High | Clean formulas, verified |
| ESTIMATED | `prepaid_estimated_days_remaining`, `prepaid_adaptive_burn_rate`, `battery_runtime` | Medium | Depends on rolling averages + thresholds |
| OPERATIONAL | `battery_night_survival` | Medium | Verified working 2026-06-19 — battery_energy_available + average_night_consumption both implemented |
| FIXED 2026-04-21 | `grid_charging_while_solar`, `grid_to_house_power`, `grid_used_by_house_today` | High | grid_to_house now subtracts battery charge; daily today sensors use inverter-native totals |

---

## 5. Entity Reference — Real-Time Sensors

### Aggregated Power (power_core.yaml)

```
sensor.house_grid_power          W   grid import (positive) / export (negative)
sensor.house_solar_power         W   total PV generation
sensor.house_load_power          W   total house consumption
sensor.house_battery_power       W   battery charge (negative) / discharge (positive)
sensor.inverter_battery_power    W   battery power (same as house_battery_power)
sensor.inverter_battery_soc      %   average of inv1 + inv2 SOC
sensor.inverter_pv_power         W   alias of house_solar_power
sensor.inverter_load_power       W   alias of house_load_power
sensor.inverter_grid_power       W   alias of house_grid_power
```

### UI-Created Template Numbers (core.config_entries — NOT in YAML)

These are template number entities created via Settings → Devices & Services → Template. They live in
`.storage/core.config_entries` and cannot be edited in YAML. If HA storage is restored from backup,
these may revert to their pre-fix state and need to be re-applied.

```
number.inverter_battery_capacity  Ah  average of inverter_1 and inverter_2 battery capacity
                                       Both inverters share the same battery bank (cluster config)
                                       so the average equals either individual reading.
                                       Template: {{ (states('number.inverter_1_battery_capacity')|int(0)
                                                   + states('number.inverter_2_battery_capacity')|int(0)) / 2 }}
                                       ⚠️ Must use |int(0) — sources go unavailable at startup/poll gaps.
                                       Entry ID: 01JKJES2XR88FXQ8TZHST4YA46
```

### Per-Inverter Sub-sensors (power_templates.yaml)

```
sensor.inverter_battery_voltage  V   (inv1_voltage via primary; inv2_voltage fallback)
sensor.inverter_battery_current  A
sensor.inverter_battery_capacity Wh  (48230 * SOC/100, rough estimate)
sensor.inverter_1_pv_voltage     V   max of pv1/pv2 strings (BUG: elif uses wrong entity)
sensor.inverter_2_pv_voltage     V   max of pv1/pv2 strings
sensor.inverter_grid_l1_current  A   grid line current
sensor.inverter_grid_l1_voltage  V   grid line voltage
sensor.inverter_load_l1_current  A
sensor.inverter_load_l1_voltage  V
sensor.inverter_1_pv1_power      W   string 1 power
sensor.inverter_1_pv2_power      W   string 2 power
sensor.inverter_2_pv1_power      W   string 3 power
sensor.inverter_2_pv2_power      W   string 4 power
```

### Temperature / Frequency (power_state.yaml)

```
sensor.inverter_ac_temperature   °C  max of both inverters
sensor.inverter_dc_temperature   °C  max of both inverters
sensor.inverter_grid_frequency   Hz  average of both inverters
sensor.inverter_load_frequency   Hz  average of both inverters
```

### Inverter Temperature Alert (added 2026-12-05 — lives in `context/away_mode.yaml`, NOT a
power package file; see CONTEXT_CONTRACT.md "Away Mode" and ALERTS_CONTRACT.md Section 7)

Power owns `sensor.inverter_{dc,ac}_temperature` (above); the alert pipeline reading them is a
context package file because `alerts_temperature.yaml` explicitly scopes inverter temperature out
("NOT included: Inverter temperatures — separate domain") and this was the first implementation.
Runs all year, independent of `away_mode` — on/off via `input_boolean.inverter_temp_alerts_enabled`.

| Entity | Threshold | Notes |
|---|---|---|
| `binary_sensor.inverter_temp_warning` | DC ≥ `input_number.inverter_dc_temp_warning` (98°C) or AC ≥ `input_number.inverter_ac_temp_warning` (75°C) | 10 min delay_on/off |
| `binary_sensor.inverter_temp_critical` | DC ≥ `input_number.inverter_dc_temp_critical` (105°C) or AC ≥ `input_number.inverter_ac_temp_critical` (82°C) | 10 min delay_on/off |

Routes via `script.notify_power_event`. Push carries an Open/Close Garage button (recommendation:
circulate air with the garage door while hot) — never opens the garage automatically; no position
sensor exists to confirm a safe partial state. Repeats every 30 min while critical. Thresholds set
from 60-day statistics (DC peaked 104°C, AC 82°C, under normal occupied-house conditions) — not
manufacturer limits.

### Inverter Health (power_state.yaml)

```
sensor.inverter_health                     operational/degraded/offline
sensor.inverter_1_device_since_last_update seconds since last Solarman poll (MISSING — watchman)
sensor.inverter_2_device_since_last_update seconds since last Solarman poll (MISSING — watchman)
sensor.update_ticker                       1-min time trigger (state = formatted time)
```

### Solar Real-Time (solar_clipping.yaml, solar_state.yaml, solar_core.yaml)

```
sensor.solar_unused_power         W   solar produced but not used/charged/exported
sensor.solar_unused_power_smoothed W  30s debounced version
sensor.solar_opportunity_level        high/medium/low/none (based on unused+export)
sensor.solar_efficiency_loss_percent %  forecast vs actual (curtailment indicator)
sensor.solar_export_potential     W   export headroom (if export were enabled)
sensor.solar_system_status            active/low_output/not_generating
sensor.solar_ramp_rate            kW/min  1-min trigger rate-of-change
sensor.solar_utilisation_percent  %   actual/forecast ratio
sensor.solar_generation_confidence    high/medium/low
sensor.solar_stability                rapidly_improving/improving/stable/declining/collapsing
sensor.solar_window_remaining_hours h  hours of useful solar remaining today
sensor.solar_surplus_runtime_hours h  hours flex loads can run on surplus
binary_sensor.solar_surplus_available    on when export_potential > threshold
```

**Note:** `solar_core.yaml` defines BOTH `sensor.solar_surplus_available` and `binary_sensor.solar_surplus_available` with the same `unique_id: solar_surplus_available` — this is a duplicate unique_id conflict that will cause HA to ignore one of them.

### Load Shedding (load_shedding.yaml)

```
sensor.load_shedding_status_card      human-readable countdown text
binary_sensor.load_shedding_active    on when area sensor state = 'on'
sensor.load_shedding_severity         error/ok (for alert routing)
sensor.load_shedding_minutes_remaining min  numeric countdown (0 = inactive/unknown)
```

**Source integration entities:**
```
sensor.load_shedding_stage_eskom
sensor.load_shedding_area_za_gt_jhb_weltevredenpark_pa5c
```

**BUG FIXED 2026-06-28:** `load_shedding_templates.yaml` (all three derived sensors above)
was still reading the stale `sensor.load_shedding_area_jhbcitypower3_11_weltevredenpark`
entity (state `None`, no attributes — a prior area-code/integration version), not the live
`sensor.load_shedding_area_za_gt_jhb_weltevredenpark_pa5c` this contract already documented
above (and which `load_shedding_automations.yaml` was already using correctly). `binary_sensor.
load_shedding_active` happened to still read "off" by coincidence (no shedding scheduled while
broken), which is why it went unnoticed. Found while wiring load-shedding awareness into
`inverter_p4_grid_charge_control` — see "P4 grid charge" below.

### Load Power (power_helpers.yaml)

```
sensor.house_kitchen_power         W  (group.house_kitchen_power_sensors — unknown state)
sensor.house_living_areas_power    W  (group.house_living_areas_power_sensors — unknown)
sensor.house_laundry_power         W  (group.house_laundry_power_sensors — unknown)
sensor.house_entertainment_power   W  (group.house_entertainment_power_sensors — unknown)
sensor.house_outdoor_power         W  (group.house_outdoor_power_sensors — unknown)
sensor.house_security_power        W  (group.house_security_power_sensors — defined in power_templates.yaml; member entities TBD)
sensor.house_known_power           W  sum of group.known_power_loads
sensor.house_flexible_power        W  sum of group.flexible_power_loads
sensor.house_critical_power        W  sum of group.critical_power_loads
sensor.house_unknown_power         W  house_load - known_power (unmonitored load)
sensor.load_visibility_score       %  known_power / house_load_power
sensor.flexible_load_percent       %  flexible_power / house_load_power
sensor.house_outdoor_power_throttled W  10s debounce version of outdoor
```

### Plug Device Change Log

| Date | Old Device / Entity | New Device / Entity | Reason |
|------|---------------------|---------------------|--------|
| 2026-05-25 | Water Cooler Plug (`switch.water_cooler_plug`) | LG Combo Washer Plug (`switch.lg_combo_washer_plug`) | Plug relocated to LG combo washer for energy tracking; higher consumption load. ZHA device renamed, all `water_cooler_plug_*` entities renamed to `lg_combo_washer_plug_*`. Config: added `sensor.lg_combo_washer_plug_power` to `known_power_loads`, `flexible_power_loads`, `house_laundry_power_sensors` in `power_templates.yaml`. UI: integral sensor source + utility meters + Energy Dashboard updated manually. |
| 2026-10-16 (Fri PM) | Iron Plug (`switch.iron_plug`) — iron only | Same plug, now **shared: Iron + Deebot T80S Omni dock** | Robot vacuum moved onto the iron's plug so its consumption is monitored (Deebot has no native power sensor — SMART_CLEANING_CONTRACT). Entity IDs unchanged (`sensor.iron_plug_power`, its integral/utility meters, Energy Dashboard) so history stays continuous; the plug total stays in `known_power_loads` / `house_living_areas_power_sensors`. Allocation (`power_state.yaml`, power-signature split, any weekday — iron also used on non-Mondays): iron element is a ~1250 W on/off cycle (statistics peaks 1196–1306 W), dock peaks ~950 W. Plug ≥ 1100 W → `sensor.iron_power` = min(plug, 1250), `sensor.vacuum_dock_power` = plug − iron; plug < 1100 W → all vacuum. Always sums to the plug total; neither sensor is in a group (no double-count). Observed dock draw ~25–350 W typical, ~950 W briefly (likely hot-air dry). Caveat: iron off-cycle reads as vacuum. Per-device kWh not integrated (UI integral/utility meters on the plug remain the combined total). |

---

## 6. Entity Reference — Energy & Prepaid

### Daily Energy Totals (power_core.yaml)

```
sensor.inverter_today_production          kWh  PV generated today
sensor.inverter_today_load_consumption    kWh  load consumed today
sensor.inverter_today_battery_charge      kWh  battery charged today
sensor.inverter_today_battery_discharge   kWh  battery discharged today
sensor.grid_energy_import_today           kWh  grid imported today
sensor.inverter_today_energy_export       kWh  exported today
sensor.inverter_today_energy_import       ❌ REMOVED 2026-08-21 (Issue 7) — orphaned registry
                                           stub only, no backing config. Use
                                           sensor.grid_energy_import_today instead.
```

### Lifetime Energy Totals (power_core.yaml)

```
sensor.grid_energy_import_total           kWh  cumulative grid import (operational truth)
sensor.inverter_total_energy_export       kWh
sensor.inverter_total_pv_generation       kWh
sensor.inverter_total_load_consumption    kWh
```

### Energy Flow Breakdown (energy_core.yaml)

```
sensor.solar_to_house_power      W   solar power going directly to load
sensor.solar_to_battery_power    W   solar power going to battery
sensor.solar_to_grid_power       W   solar power exported (grid offset)
sensor.battery_to_house_power    W   battery discharge to load
sensor.grid_to_house_power       W   grid power to load
sensor.grid_to_battery_power     W   grid power to battery (charging)
sensor.house_power_losses        W   inverter/wiring losses

sensor.solar_used_by_house_today     kWh  (integration)
sensor.grid_used_by_house_today      kWh  (integration)
sensor.battery_used_by_house_today   kWh  (integration)
sensor.house_power_losses_today      kWh  (integration)

sensor.solar_self_consumption    %   solar used locally / solar generated
sensor.energy_independence       %   non-grid energy / total consumed
sensor.grid_dependency           %   grid power / total load
sensor.solar_coverage            %   solar / (load + losses)
sensor.battery_contribution      %   battery_to_house / total
```

### Utility Meters (energy_helpers.yaml + prepaid_core.yaml)

```
sensor.house_energy_daily            kWh  total house energy daily reset
sensor.house_energy_monthly          kWh  total house energy monthly reset
sensor.house_grid_energy_daily       kWh  grid contribution daily
sensor.house_grid_energy_monthly     kWh  grid contribution monthly
sensor.house_solar_energy_daily      kWh  solar contribution daily
sensor.house_solar_energy_monthly    kWh  solar contribution monthly
sensor.house_load_energy_daily       kWh  total load daily
sensor.house_load_energy_monthly     kWh  total load monthly

sensor.prepaid_import_daily          kWh  grid import daily (prepaid tracking)
sensor.prepaid_import_monthly        kWh  grid import monthly
sensor.prepaid_import_yearly         kWh  grid import yearly
sensor.solar_production_monthly      kWh  solar monthly (utility_meter on inverter_today_production)
sensor.solar_clipping_today          kWh  unused/clipped solar today (integration)
sensor.solar_clipping_month          kWh  monthly (utility_meter on solar_clipping_today)
sensor.solar_export_potential_today  kWh  (integration, if export were enabled)
sensor.solar_export_potential_month  kWh  (utility_meter)
```

**Note:** `energy_helpers.yaml` references `sensor.house_grid_energy`, `sensor.house_solar_energy`, `sensor.house_load_energy` as utility meter sources — confirm these are provided by `power_core.yaml` aggregation sensors or energy_core.yaml.

### Prepaid Financial Model (prepaid_core.yaml, prepaid_strategy.yaml)

```
sensor.prepaid_units_left_authoritative  kWh  calculated balance
sensor.prepaid_units_left_safe           kWh  authoritative OR manual (if drift > 1%)
sensor.prepaid_units_used_authoritative  kWh  consumption since last meter reading
sensor.prepaid_units_used_since_last_update kWh  incremental since last update
sensor.prepaid_grid_meter_drift          kWh  absolute drift (inverter vs meter)
sensor.prepaid_drift_percentage          %    drift as % of lifetime import
sensor.prepaid_last_update_date              when prepaid_units was last entered
sensor.prepaid_estimated_days_remaining  days  at adaptive burn rate
sensor.prepaid_monthly_usage_true        kWh  "Prepaid Calendar Month Usage" — ✅ RENAMED 2026-07-08 (was mislabeled
                                                "Rolling 30-Day Grid Usage", flagged 2026-07-03; entity_id/unique_id left
                                                untouched to avoid orphaning dashboard bindings, only the friendly name
                                                and doc entry were wrong). Mirrors the prepaid_import_monthly utility
                                                meter's `last_period` attribute (last COMPLETED calendar month's total,
                                                frozen until next month boundary) or current running total if
                                                last_period is 0. This is genuinely calendar-month based, not rolling —
                                                the name now matches the behavior.
sensor.prepaid_rolling_30day_usage       kWh  NEW 2026-07-08 — the actual sliding 30-day window that was missing.
                                                `platform: statistics`, source sensor.grid_energy_import_total,
                                                `state_characteristic: change`, `max_age: days: 30` (change = newest
                                                minus oldest sample in the buffer — correct way to get a rolling delta
                                                off a total_increasing energy sensor). Kept as a separate entity from
                                                prepaid_monthly_usage_true above, deliberately — don't conflate rolling
                                                and calendar-month semantics in one sensor.

sensor.prepaid_energy_cost_per_kwh       R/kWh  last purchase cost
sensor.prepaid_true_cost_per_kwh         R/kWh  lifetime blended cost
sensor.prepaid_true_cost_per_kwh_monthly R/kWh  monthly blended cost
sensor.prepaid_spend_this_month          R      "(Estimate)" — prepaid_import_monthly (kWh) × prepaid_true_cost_per_kwh
                                                (LIFETIME blended rate). NOT a sum of real purchases this month — will
                                                diverge whenever this month's purchases are priced differently to the
                                                lifetime average. Kept for mid-month projection before topping up.
sensor.prepaid_actual_spend_this_month   R      (added 2026-07-03) REAL sum of purchases this calendar month =
                                                input_number.prepaid_month_spent + prepaid_month_fixed_paid. Use this
                                                over the estimate above for actual budget tracking. Long-term
                                                statistics backfilled 2026-07-09 for Dec 2024 - Jun 2026 (see below).
sensor.prepaid_month_energy_spend        R      (added 2026-07-09) = input_number.prepaid_month_spent alone — the
                                                energy-only half of the combined sensor above, split out so the
                                                dashboard can graph energy vs. fixed-charge trend separately, not
                                                just the combined bar. Same reset cadence
                                                (prepaid_month_counters_reset, 1st of month).
sensor.prepaid_month_fixed_charge        R      (added 2026-07-09) = input_number.prepaid_month_fixed_paid alone —
                                                the fixed/service-charge half. Same reset cadence as above.
sensor.prepaid_actual_spend_this_year    R      (added 2026-07-03) same as above, annual — prepaid_year_spent +
                                                prepaid_year_fixed_paid. Only accurate from 2026-07-03 onward (not
                                                backfilled — annual figure wasn't part of the 2026-07-09 backfill,
                                                only the 3 monthly sensors were).

# Historical spend backfill (2026-07-09, corrected 2026-07-09b) —
# sensor.prepaid_actual_spend_this_month, sensor.prepaid_month_energy_spend,
# sensor.prepaid_month_fixed_charge, sensor.prepaid_month_block1_kwh/_block2_kwh/
# _block3_kwh all have real long-term statistics for Dec 2024 - Jun 2026 (one
# point/month: state = that month's real total, sum = running cumulative),
# reconciled from City Power Discovery-app receipts + a personal Tymebank purchase
# spreadsheet (75 real data points — every purchase has an actual receipt, no
# estimates — two independent parallel purchase streams, no overlapping dates).
# July 2026 onward is live-tracked normally, not part of the backfill. IMPORTANT: recorder.import_statistics
# is NOT a callable HA service in this install (only recorder.purge/purge_entities/
# enable/disable/get_statistics are registered) — the backfill required a one-off
# pyscript script with allow_all_imports/hass_is_global TEMPORARILY set true
# (.storage/core.config_entries, pyscript entry), reverted immediately after (confirmed
# false/false post-revert). Editing .storage/* while HA is running does not persist —
# HA's in-memory copy overwrites the file on its next save (e.g. during a restart's
# shutdown phase); any future .storage edit of this kind must use ha core stop → edit →
# ha core start, not ha core restart.

# Month/year real-purchase counters (prepaid_helpers.yaml, added 2026-07-03)
# Reset by automation.prepaid_month_counters_reset (00:00:10, day==1; year counters
# only reset when day==1 AND month==1). Incremented per-purchase by
# script.update_prepaid_units alongside the never-reset lifetime prepaid_total_*.
input_number.prepaid_month_units/_spent/_fixed_paid/_discount   this calendar month
input_number.prepaid_year_units/_spent/_fixed_paid/_discount    this calendar year

sensor.prepaid_reconciliation_status         aligned/minor_drift/significant_drift/critical_drift
sensor.prepaid_reconciliation_suggestion     human text
sensor.prepaid_suggested_offset              kWh  suggested new alignment_offset
sensor.prepaid_balance_confidence            %    0-100% drift-decay + stale-penalty confidence score
sensor.prepaid_drift_rate_per_day            kWh/day  drift accumulation rate since last realign (+ = meter ahead)

# Drift history (updated by script.prepaid_realign_offset)
input_number.prepaid_drift_at_last_realign   kWh  drift captured immediately before last realign click
input_datetime.prepaid_last_realign_time          timestamp of last realign click

# Diagnostic tool
script.prepaid_diagnostic                    dashboard button → pyscript.prepaid_diagnostic → persistent_notification

# Strategy sensors (prepaid_strategy.yaml)
sensor.prepaid_solar_savings_today       R    solar value vs grid cost
sensor.solar_savings_this_month          R    solar value monthly (unique_id: solar_offset_this_month —
                                               ⚠️ RENAMED 2026-08-14 (BUG-PWR-DOCDRIFT01): doc previously
                                               listed this as sensor.prepaid_solar_savings_monthly, which
                                               does not exist (404) — corrected during
                                               private_docs/POWER_SYSTEM_AUDIT_2026.md's entity health sweep
sensor.prepaid_fixed_charge_impact       %    fixed charges as % of total spend
sensor.prepaid_topup_strategy                critical_buy_now/buy_today/delay_topup/prepare/optimal
sensor.prepaid_depletion_date                ISO date string (BUG: references missing entity)
sensor.prepaid_buy_score                 0-100  composite buy trigger score
sensor.prepaid_buy_decision                    buy_now/buy_soon/delay/hold (BUG: automation checks 'hold' but produces 'delay')
sensor.prepaid_optimal_topup_size            R value (hardcoded brackets: 200/300/400/500/600)
sensor.prepaid_net_position_this_month   R    month position vs budget
sensor.prepaid_adaptive_burn_rate        kWh/day  rolling average
sensor.prepaid_rolling_burn_rate         kWh/day  shorter window
sensor.prepaid_daily_burn_avg_3d         kWh/day  statistics sensor (3-day mean)
sensor.prepaid_current_tariff_block      1/2/3  (added 2026-07-09) City Power inclining-block
                                                position for this month's real purchases so far
                                                (input_number.prepaid_month_units vs
                                                prepaid_tariff_block1_threshold/_block2_threshold).
                                                Attributes: kwh_this_month, kwh_to_next_block,
                                                current_rate. Feeds tariff context into the
                                                prepaid_buy_decision_notify message below.
```

# City Power Inclining Block Tariff (added 2026-07-09)
Residential Prepaid High, FY2025/26 (joburg.org.za Consolidated-Tariffs-FY20252026.
FINAL.pdf) — Block 1 0-350kWh/month @ R2.6645/kWh, Block 2 350-500kWh @
R3.0564/kWh, Block 3 >500kWh @ R3.4826/kWh, Fixed R200/month (R70 service + R130
capacity — matches this dataset's empirical R200 flat rate exactly). Thresholds
unchanged from FY2024/25 (only per-block rates increased annually) — stored as
editable input_numbers, not hardcoded, since they change every fiscal year:
```
input_number.prepaid_tariff_block1_threshold/_block2_threshold   kWh (350/500)
input_number.prepaid_tariff_block1_rate/_block2_rate/_block3_rate  R/kWh
```
script.update_prepaid_units (prepaid_core.yaml) computes the block breakdown for
every real purchase entered (using input_number.prepaid_month_units BEFORE this
purchase as the starting point) — stored in
input_number.prepaid_last_topup_block1_kwh/_block2_kwh/_block3_kwh, and
accumulated into input_number.prepaid_month_block1_kwh/_block2_kwh/_block3_kwh
(reset by prepaid_month_counters_reset, same cadence as prepaid_month_units). The
"Prepaid Top-Up Recorded" notification lists the block breakdown for that
purchase and escalates to severity: warning if any kWh landed above Block 1.
Graphable wrappers (same pattern as prepaid_month_energy_spend):
sensor.prepaid_month_block1_kwh/_block2_kwh/_block3_kwh — "Monthly kWh by Tariff
Block" plotly card, lovelace.dashboard_operations view 11 section 2. Historical
long-term statistics backfilled Dec 2024 - Jun 2026 (2026-07-09) alongside the
spend sensors — see below.

**Gotcha (found 2026-07-09): modern `template:` platform does NOT support
`object_id`** — using it silently drops the entire sensor definition (only
visible in core logs: `'object_id' is an invalid option for 'template'`). To
control entity_id, adjust the `name:` field instead — HA's slugify inserts an
extra underscore for a space-before-digit (e.g. "Block 1" → `block_1`, not
`block1`), so name sensors "Block1" (no space) if a specific entity_id suffix is
needed. If an entity was already created under the wrong slugified id, a
`template.reload` alone will NOT rename it — the entity registry's entity_id
assignment is sticky per unique_id; the stale row must be removed from
`.storage/core.entity_registry` (core stopped) before the corrected name/config
can register under the intended entity_id.

### Battery (battery_runtime.yaml, battery_state.yaml)

```
sensor.ss_battery_capacity              Wh   program-aware target SOC × 48230
sensor.ss_soc_battery_time_left         s    seconds of runtime at current load
sensor.ss_soc_battery_time_left_friendly     human readable (Xh Ym)
sensor.battery_minutes_remaining_safe   min  conservative estimate
sensor.battery_runtime_status_card           text card for dashboard
sensor.battery_runtime_severity              critical/warning/information/normal
sensor.battery_runtime_confidence            high/medium/low/unavailable
binary_sensor.battery_runtime_unreliable     on when confidence = low/unavailable
sensor.battery_state_health                  strong/healthy/low/critical (% thresholds: 70/40/25)
```

---

## 7. Entity Reference — Strategy & Decision Layer

```
# Power health (power_state.yaml)
sensor.house_power_health     grid_stable/solar_powered/battery_resilient/battery_risk/critical
sensor.power_state            grid/solar/battery_safe/battery_risk/battery_critical
sensor.house_power_source     grid/solar/battery  (dominant source)
sensor.power_flow_state       solar_only/solar_and_battery/grid_only/battery_only/offgrid_critical

# Power strategy (power_strategy.yaml)
sensor.power_strategy         solar_surplus/solar_ok/battery_guard/battery_critical/grid_only/normal
sensor.power_strategy_status  human readable strategy text
sensor.power_strategy_severity critical/warning/opportunity/normal

# Energy orchestrator (energy_state.yaml) — rebuilt Session E1 2026-06-14
# 6-state priority ladder (first match wins, evaluated top-to-bottom):
#   loadshedding_critical  load shedding active AND SOC < emergency threshold (15%)
#   loadshedding           load shedding active OR (upcoming within pre_shed_hours_warning AND SOC < pre_shed_soc_threshold)
#   critical               battery_state_health == 'critical' OR SOC < critical_threshold (25%)
#   conserve               battery_state_health == 'low' OR SOC < conserve_threshold (50%)
#                          OR solar_weather_correlation == 'degraded' AND SOC < degraded_soc_threshold (60%)
#   surplus                solar_export_potential > surplus_threshold (1000W) AND battery strong/healthy
#   normal                 default
# Gated by: input_boolean.orchestrator_enabled — when OFF, always returns 'normal'
# Consumers: binary_sensor.water_refill_allowed (blocks on critical/loadshedding/loadshedding_critical)
#            lighting_energy_saving.yaml ✅ 2026-06-19 — auto_enable/disable automations wired
#            automation.energy_saving_mode_auto_enable: SOC < threshold OR orchestrator critical/loadshedding
#            automation.energy_saving_mode_auto_disable: clears when BOTH SOC > recovery AND orch normal/surplus
#            pool_pump_solar_control ✅ E3 2026-06-14 — orchestrator is now primary gate
sensor.energy_orchestrator_state        loadshedding_critical/loadshedding/critical/conserve/surplus/normal
sensor.orchestrator_decision_reason     human-readable string explaining why current state was chosen
#                                       e.g. "SOC 23% below critical threshold 25%" or "Load shedding active"
sensor.energy_economy_score             0-100
sensor.house_energy_resilience_hours    h  how long house can run on current energy
sensor.house_energy_resilience_status       text description
sensor.energy_loss_percent_today        %
sensor.energy_loss_root_cause               text diagnosis
sensor.power_loss_root_cause_live           live version
sensor.energy_loss_state                    ok/minor_loss/significant_loss/major_loss
sensor.battery_night_survival               % battery_energy_available / (average_night_consumption × 10h) × 100
                                              VERIFIED WORKING 2026-06-19 (was stale BROKEN label)
sensor.solar_sufficiency_tomorrow           based on solcast forecast
binary_sensor.grid_charging_while_solar     not a binary_sensor — see sensor below
sensor.grid_charging_while_solar            True when pv_power > 1000W AND grid_to_battery_power > 200W
                                              VERIFIED WORKING 2026-06-19 (was stale BROKEN label)
sensor.energy_model_integrity               ok/warning/error (consistency check)

# Grid risk (grid_risk.yaml)
sensor.grid_risk_level        unknown/critical/warning/moderate/safe
                              Classification logic (updated 2026-06-17):
                              Grid ON  branch: <30min=warning, <120min=moderate, else=safe
                                        Critical is suppressed when grid is available —
                                        runtime to SOC floor is not a genuine emergency.
                              Grid OFF branch: battery_runtime_severity==critical→critical,
                                        <180min→warning, <360min→moderate, else safe.
sensor.grid_risk_status       emoji + text status (🟢/🟡/🟠/🔴)
sensor.grid_dependency_eta    clock ETA (HH:MM) when battery reaches target SOC floor
sensor.grid_risk_severity     normal/critical/warning/information

# Grid state (grid_state.yaml)
sensor.grid_state_health      stable/risk/unstable/offline

# Battery state (battery_state.yaml)
sensor.battery_state_health   strong/healthy/low/critical

# Rolling averages & weather correlation (power_statistics.yaml — added 2026-04-22; upgraded P6 2026-06-14; fixed 2026-06-18)
# NOTE (2026-06-18): 7d/30d_mean rewritten as template sensors. Old implementation used platform:statistics
# on inverter_today_production with sampling_size:7 = mean of last 3.5 minutes of readings (wrong).
# New implementation: change statistic on inverter_total_production (lifetime, no resets) ÷ days.
# Both _mean sensors now INCLUDED in recorder. Intermediate _total sensors EXCLUDED.
sensor.inverter_production_7d_total   kWh  intermediate: change/7d on inverter_total_production (EXCLUDED recorder)
sensor.inverter_production_30d_total  kWh  intermediate: change/30d on inverter_total_production (EXCLUDED recorder)
sensor.inverter_production_7d_mean    kWh  7-day rolling mean of daily PV production (template: 7d_total/7)
sensor.inverter_production_30d_mean   kWh  30-day rolling mean of daily PV production (template: 30d_total/30)
sensor.inverter_production_7d_stdev   kWh  7-day std dev of daily production (CV signal for solar_weather_correlation).
                                           Fixed 2026-12-05 (Issue 45): samples sensor.solar_production_daily_final
                                           (written once at 21:00), not inverter_today_production directly.
sensor.house_load_24h_mean            W    24h rolling mean load power (used by P4 grid charge heuristic)
sensor.house_load_7d_mean             kWh  7-day mean of daily load consumption (seasonal comparison). Fixed
                                           2026-12-05 (Issue 45): samples sensor.house_load_daily_final (23:50),
                                           not inverter_today_load_consumption directly.
sensor.solar_vs_forecast_ratio_today  %    Today actual / Solcast forecast today. 10am guard: returns 100 before 10am.
                                           Distinct from solar_vs_forecast_ratio_7d (7d mean/forecast) and
                                           solar_vs_forecast_ratio in energy_helpers.yaml (no 10am guard).
sensor.solar_forecast_accuracy_7d     %    7-day statistics mean of solar_ratio_daily_final (one sample/day,
                                           written 21:00). Fixed 2026-12-05 (Issue 45, BUG-PWR-FCACC01):
                                           previously sampled solar_vs_forecast_ratio_today directly, which
                                           updates many times a day, so the "7-day mean" was really the mean
                                           of the last 7 updates. Primary ratio_7d input to solar_weather_correlation.
sensor.solar_vs_forecast_ratio_7d     %    Legacy: 7d_mean / today's Solcast forecast. Retained for
                                           backward compat — dashboards may reference it.
sensor.solar_weather_correlation           4-state: excellent / good / poor / degraded
                                           Classification (worst-match-wins):
                                             degraded:   ratio_7d < 65 OR (ratio_today < 50 AND hour ≥ 14) OR cv > 40
                                             poor:       ratio_7d < 80 OR (ratio_today < 65 AND hour ≥ 12) OR cv > 25
                                             excellent:  ratio_7d ≥ 95 AND ratio_today ≥ 90 AND cv < 15
                                             good:       default
                                           Consumers: energy_state.yaml checks (== 'degraded') → conserve branch.
                                           'ratio' attribute kept for energy_state.yaml decision_reason string.
                                           Backward compat: 'degraded' state preserved from 2-state (2026-04-22) version.
                                           ⚠️ NAME IS MISLEADING (flagged 2026-08-12, Issue 28): despite the name,
                                           this is entirely RETROSPECTIVE — it classifies how much actual production
                                           has already undershot Solcast (today + 7d), not a PROSPECTIVE combination
                                           of Solcast with a live weather forecast (OWM cloud cover/condition). No
                                           OWM signal feeds this at all. On a day that's overcast from sunrise, this
                                           can't say "degraded" until ratio_today has enough same-day data (hour ≥
                                           12 or ≥ 14 depending on threshold) — see Issue 28 for the live-weather
                                           prospective-fusion gap this leaves.
sensor.solar_season_efficiency_factor      Float multiplier (dimensionless). Season from sensor.season:
                                             summer 1.0, autumn 0.75, winter 0.55, spring 0.85 (JHB defaults)
                                           UI-adjustable via input_number.solar_factor_{summer|autumn|winter|spring}.
                                           Review after 3+ months: calibrate to actual winter/summer production ratio.
                                           Used by P4 logbook context (expected_daily = 30d_mean × season_factor).

# Solar real-time efficiency (solar_clipping.yaml — added P6 2026-06-14)
sensor.solar_production_vs_capacity   %    PV output / system rated capacity. Sustained >95% peak = clipping risk.
                                           Capacity from input_number.system_solar_capacity_w (default 10800W).

# Solar forecast daily ratio (solar_state.yaml — added P6 2026-06-14)
sensor.solar_vs_forecast_ratio_today  %    (See above — also defined in this section for cross-reference)

# All statistics/correlation sensors excluded from recorder (diagnostic — recalculated from history).
# Source entities: inverter_today_production, inverter_load_power, inverter_today_load_consumption,
#                  inverter_pv_power, solcast_pv_forecast_forecast_today, sensor.season

# Solar decision (solar_forecast.yaml)
sensor.solar_forecast_available_conservative  kWh  conservative day forecast
sensor.solar_max_power_safe                   W    (hardcoded: 8640 W)
sensor.solar_remaining_energy_safe_wh         Wh
sensor.solar_power_available_safe             W
sensor.solar_confidence                        high/medium/low
sensor.solar_usable_power_max                 W
sensor.solar_forecast_next_hour               W    this_hour + remaining/6
sensor.solar_power_available_conservative     W    next_hour * 0.7
sensor.solar_window_remaining_hours           h
```

---

## 8. Entity Reference — Input Helpers

### Prepaid Controls (prepaid_helpers.yaml)

```
input_number.prepaid_units                  current prepaid balance (kWh, from meter display)
input_number.prepaid_units_left             LEGACY — appears missing, referenced in strategy (BUG)
input_number.initial_prepaid_grid_import    grid import at time of last meter reading (baseline)
input_number.prepaid_meter_lifetime_import  physical meter reading (kWh, authoritative)
input_number.prepaid_daily_burn_average     expected daily usage (kWh)
input_number.prepaid_minimum_buffer_kwh     minimum balance buffer
input_number.prepaid_critical_days_remaining  alert threshold (days)
input_number.prepaid_warning_days_remaining   warning threshold (days)
input_number.prepaid_alignment_offset       manual reconciliation offset (kWh)
input_number.prepaid_last_topup_units       units in last purchase
input_number.prepaid_last_topup_cost        cost of last purchase (R)
input_number.prepaid_last_topup_fixed_deducted  fixed charge deducted from last topup
input_number.prepaid_last_topup_discount    discount received
input_number.prepaid_total_spent            running total spend this month (R)
input_number.prepaid_total_units            running total units purchased
input_number.prepaid_total_fixed_cost_paid  total fixed charges paid
input_number.prepaid_total_discount         total discounts received
input_number.grid_tariff_nominal            Eskom tariff (R/kWh) for comparison
input_datetime.prepaid_notify_start         quiet hours start for prepaid alerts
input_datetime.prepaid_notify_end           quiet hours end for prepaid alerts
```

### Grid Thresholds (power_helpers.yaml via power package)

```
input_number.grid_import_usage_low_warning_trigger    ← UI helper (Settings → Helpers)
input_number.grid_import_usage_medium_warning_trigger ← UI helper
input_number.grid_import_usage_high_warning_trigger   ← UI helper
input_number.inverter_battery_soc_warning_trigger
```

**Grid Import Daily Warning** (migrated 2026-06-18 from automations.yaml id 1742385109757):
```
automation.grid_import_daily_warning    power_automations.yaml
  Triggers: numeric_state above each threshold (low / medium / high)
  Fires: once per threshold crossing per day (sensor resets at midnight)
  Severity: information (low) / warning (medium) / warning (high)
  Route: script.notify_power_event — quiet hours respected
  Message: grid_kwh, SOC, solar_today, orchestrator_state, solar_weather_correlation
  Fix vs original: numeric_state triggers replace state-change+choose (original
    re-fired on every state update while within a band). Dead entity refs removed
    (inverter_solar_appliance_mode_helper, accuweather_hours_of_sun_day_0).
```

### Solar Controls (solar_helpers.yaml)

```
input_number.solar_surplus_threshold    W  threshold for surplus opportunity (default: 800)
input_number.solar_export_tariff        R/kWh  notional export value (default: 1.30)
```

### Solar Statistics + Season Factor Helpers (power_helpers.yaml — added P6 2026-06-14)

```
input_number.system_solar_capacity_w      W  10800  rated PV capacity — used by solar_production_vs_capacity
input_number.solar_factor_summer          ×   1.00  JHB summer production factor (Dec–Feb)
input_number.solar_factor_autumn          ×   0.75  JHB autumn production factor (Mar–May)
input_number.solar_factor_winter          ×   0.55  JHB winter production factor (Jun–Aug)
input_number.solar_factor_spring          ×   0.85  JHB spring production factor (Sep–Nov)
# Calibrate season factors after 3+ months of data by comparing actual winter/summer production.
# All factors are UI-adjustable from dashboard without editing YAML.
```

### Solar Available Surplus (power_state.yaml — added 2026-04-22)

Single shared metric for all optional-load decisions (pool pump, geyser, borehole, etc.).

```
sensor.solar_available_surplus    W   pv_power - load_power
```

**Why one sensor:** When any optional load is running, its draw is already inside `inverter_load_power`,
so surplus automatically decreases — no double-counting. Each appliance automation checks this sensor
against its own threshold:
- Pool pump: turn on >1200W, turn off <800W (hysteresis; ~700W pump + 500W buffer)
- Geyser: ~3000W threshold (pending)
- Borehole: threshold TBD (pending)

Does NOT subtract battery charging. In self-consumption mode battery charging is an outcome of surplus,
not a cost that reduces it. `solar_export_potential` (which does subtract battery charging) is NOT the
right metric — it reads near-zero while the battery fills all day.

### Pool Pump Control (power_helpers.yaml + power_state.yaml — added 2026-04-22)

The pool pump is solar-managed by `pool_pump_solar_control` in `power_automations.yaml`.
The enable gate (`input_boolean.load_control_pool_enabled`) is defined in `load_control.yaml`.
Switch entity: `switch.pool_pump_switch` (renamed from `switch.pool_pump_switch_1` 2026-04-22).

**Helpers:**
```
input_number.pool_minimum_run_minutes       min  min run time before turn-off allowed (default: 45)
input_number.pool_pre_shed_battery_threshold %   SOC threshold for pre-shed gate (default: 80)
input_number.pool_target_hours_summer       h    daily run target — summer (default: 5, max 8)
input_number.pool_target_hours_winter       h    daily run target — winter (default: 1.5)
input_number.pool_shoulder_pct_normal       %    spring/autumn target as % of summer (default: 75)
input_number.pool_shoulder_pct_good_solar   %    spring/autumn % on a good-solar day (default: 85)
input_number.pool_good_solar_forecast_kwh   kWh  Solcast today >= this = good-solar day (default: 25)
input_number.pool_good_solar_min_hours      h    target floor on a good-solar day, any season (default: 4)
input_number.pool_weather_pv_poor_ratio     %    live PV below this % of forecast-now = real cloud (default: 50)
input_datetime.pool_pump_last_on                 time-only — set by automation on pump start
input_boolean.pool_manual_run_active             ON while manual run in progress
input_select.pool_manual_run_duration            "30"/"60"/"90"/"120" minutes for manual run
```
**Pool target — 4 seasons + solar (reworked 2026-10-23):** pool is >85,000L, so a 2h run
does not turn the water over. `sensor.pool_target_run_hours_today` reads `sensor.season`
directly (no longer `season_bucket`):
- summer → `pool_target_hours_summer`
- spring / autumn → summer × `pool_shoulder_pct_normal`, or × `pool_shoulder_pct_good_solar`
  on a good-solar day; never below `pool_target_hours_winter`
- winter → `pool_target_hours_winter`
- good-solar day (`sensor.solcast_pv_forecast_forecast_today` >= `pool_good_solar_forecast_kwh`
  AND `binary_sensor.pool_weather_poor` off) → target floored at `pool_good_solar_min_hours`
  in every season
- `binary_sensor.pool_weather_poor` (15-min delay each way): ON when OWM condition is
  cloudy/rainy/pouring/lightning/lightning-rainy/fog/hail/snowy (vetoed when live PV > 60% of
  `solcast_pv_forecast_power_now`; skipped when OWM API limited/stale), OR live PV <
  `pool_weather_pv_poor_ratio` of forecast-now while forecast-now > 1000W and SOC < 97%.
  Attributes: `owm_condition`, `pv_vs_forecast_now_pct`.
- forecast unavailable → `float(0)` → normal day (fails safe to the lower target)

Defaults give: summer 5h · spring/autumn 3.75h (4.25h good day) · winter 1.5h (4h good day).
The target is a ceiling only; every Branch 5 gate still applies. Attributes: `season`,
`forecast_today_kwh`, `good_solar_day`, `weather_poor`, `reason`.

**Runtime sensors:**
```
sensor.pool_pump_run_hours_today          h (float)  UI Helper — History Stats (NOT in YAML)
                                                       history_stats fails in packages when source
                                                       entity is newly registered at load time.
                                                       Create via: Settings → Helpers → History Stats
                                                       Entity: switch.pool_pump_switch, State: on,
                                                       Type: Time, Start: midnight today, End: now
sensor.pool_pump_continuous_run_minutes   min         elapsed time since last pump start
sensor.pool_target_run_hours_today        h           season + solar-aware target (see note above)
sensor.pool_pump_control_status           string      human-readable reason why pump is/isn't running
```

**Grid-offline and last-sun-slot helpers (added 2026-05-25):**
```
input_number.grid_offline_soc_min_pool       %   min SOC to run pool during grid outage (default: 60)
input_number.grid_offline_soc_min_borehole   %   min SOC for borehole during grid outage (default: 50)
input_number.grid_offline_soc_min_geyser     %   min SOC for geyser non-critical window (default: 45)
input_number.geyser_grid_offline_critical_soc % min SOC for geyser even in critical window (default: 35)
input_number.last_sun_soc_target_summer      %   overnight charge target summer (default: 80)
input_number.last_sun_soc_target_winter      %   overnight charge target winter (default: 90)
~~input_number.last_sun_slot_start_hour~~    h   REPLACED 2026-11-02 (Issue 42) — see sensor.last_sun_slot_start_hour below
input_number.geyser_target_hours_summer      h   geyser daily solar target summer (default: 2.0)
input_number.geyser_target_hours_winter      h   geyser daily solar target winter (default: 3.5)
sensor.last_sun_soc_target                   %   bucket-aware (80% summer bucket / 90% winter bucket)
sensor.geyser_target_run_hours_today         h   bucket-aware geyser target
sensor.last_sun_slot_start_hour               h   seasonal 3-tier (added 2026-11-02, Issue 42):
                                                  14.0 winter / 14.75 spring-autumn (75% of the
                                                  winter→summer gap) / 15.0 summer. Reads
                                                  sensor.season directly (NOT season_bucket —
                                                  no spring/autumn blend there), same pattern as
                                                  sensor.geyser_morning_start_today (Issue 41).
                                                  Backed by input_number.last_sun_slot_start_hour_
                                                  summer/_winter + last_sun_slot_shoulder_pct.
```

**Season Bucket — spring grace period (added 2026-09-11):** `pool_target_run_hours_today`,
`last_sun_soc_target`, and `geyser_target_run_hours_today` above don't read `sensor.season`
directly any more — they read `sensor.season_bucket` (power_state.yaml), a binary
summer/winter rollup added because all three were splitting strictly on
`sensor.season == 'summer'`, which lumped spring AND autumn into the lower/"winter"
bucket. JHB spring (Sep–Nov) warms up fast, so spring now joins the summer bucket —
but only after a grace period at the start of spring (the first couple of weeks can
still be cool), since going straight to summer targets on day 1 of spring would be too
aggressive. Autumn is unchanged (stays in the winter bucket); only spring's
classification moved.
**Update 2026-10-23:** `pool_target_run_hours_today` no longer uses the bucket (own
4-season + solar logic above). **Bug fixed same day:** the grace period read
`states.sensor.season.last_changed`, which resets to HA start time on every restart, so
any restart in spring dropped back to the winter bucket for `season_spring_grace_days`.
Season integration is `type: meteorological` → spring always starts 1 Sep; grace now
counts days since 1 Sep. Revisit if the Season type changes.
```
input_number.season_spring_grace_days   d   days into spring before it joins the
                                             summer bucket (default: 15 = 0.5 month;
                                             counted from 1 Sep — meteorological)
sensor.season_bucket                    —   "summer" or "winter" — summer when
                                             sensor.season == summer, OR season ==
                                             spring and days-in-state >= grace period;
                                             winter otherwise (includes autumn, winter,
                                             and spring still inside its grace window)
```
Cross-domain note: `sensor.last_sun_soc_target` is also read by `water_templates.yaml`
(borehole last-sun-slot gating) — entity id and output range (a plain SOC %) are
unchanged, only its seasonal computation moved behind `season_bucket`, so no
WATER_CONTRACT.md update was needed.

**Cross-domain note (updated 2026-11-02, Issue 42):** `sensor.last_sun_slot_start_hour`
(the other half of the last-sun-slot gate, see Issue 42 above) is read by BOTH this
file's own pool-pump branches below AND `water_templates.yaml` (3 consumers) — it is a
genuinely shared power↔water interface, not power-internal. See SYSTEM_CONTRACT.md
Section 2 (Cross-Domain Dependency Matrix) and WATER_CONTRACT.md Issue 23/24.

**Control logic summary (updated E3 2026-06-14 — orchestrator as primary gate):**

`sensor.energy_orchestrator_state` is the primary gate for all pool pump decisions from E3 onwards. This is the reference pattern all appliance automations will follow — geyser and borehole control will adopt the same structure.

- Active window: 08:00–16:00. Gate: `input_boolean.load_control_pool_enabled = on`.
- **Turn on (Branch 5)**: `energy_orchestrator_state in ['surplus', 'normal']` + headroom > 1200W + daily target not reached + local gates below. Replaces raw battery_state_health / load_shedding_stage / upcoming-shed SOC checks.
- **Turn on local gates (preserved — not covered by orchestrator)**:
  - Grid-offline SOC floor: `grid_offline_soc_min_pool` (60%) — blocks when grid down and SOC too low
  - Last-sun-slot: blocks from `sensor.last_sun_slot_start_hour` (14:00 winter / 14:45 spring-autumn / 15:00 summer, Issue 42) when SOC < `last_sun_soc_target` (80%/90% by season bucket)
  - Winter morning hold: `pool_winter_start_hour` (10:00) — no pool before 10:00 in winter
- **Turn off (16:00 hard stop — Branch 0)**: unconditional — no minimum run time guard.
- **Turn off (Branch 2a — grid offline + low SOC)**: immediately shuts off if grid is offline AND SOC < `grid_offline_soc_min_pool` (60%). Bypasses minimum run time.
- **Turn off (Branch 2b — last sun slot)**: shuts off from `sensor.last_sun_slot_start_hour` (seasonal, Issue 42) when SOC < `last_sun_soc_target`. Bypasses minimum run time.
- **Turn off (Branch 2 — orchestrator hard block)**: `energy_orchestrator_state in [loadshedding, loadshedding_critical, critical]`. Enforces minimum run time EXCEPT `loadshedding_critical` (emergency — turns off immediately). Replaces raw load_shedding_stage + upcoming-shed checks. Notifies at severity: warning.
- **Turn off (Branch 3 — conserve / solar dropped)**: `energy_orchestrator_state == conserve` OR `solar_available_surplus < 800W` (hysteresis floor). Enforces minimum run time. Replaces raw battery_state_health low/critical + headroom checks.
- **Turn off (target met — Branch 4)**: daily run hours >= season target — enforces minimum run time.
- Minimum run time guards prevent short cycles (pump must run `pool_minimum_run_minutes` before most turn-offs). Does NOT apply to 16:00 hard stop, grid-offline, last-sun, or loadshedding_critical branches.
- Season logic (2026-10-23): 4-season + good-solar target — see "Pool target — 4 seasons + solar" above. Pool no longer reads `sensor.season_bucket`.
- **Manual run (added 2026-09-11 — mirrors geyser's manual run):** `script.pool_manual_run` (dashboard button "Run Pool Now", `appliance-control` view) sets `input_boolean.pool_manual_run_active` on, which triggers `automation.pool_manual_run` (power_automations.yaml). Turns the pump on immediately via `switch.turn_on`, waits up to `input_select.pool_manual_run_duration` (30/60/90/120 min) for the switch to go off on its own, then force-turns it off and clears the active flag. Runs independently of `load_control_pool_enabled` and every gate above — an explicit "run it anyway" request. Branch 5 (turn-on) additionally checks `pool_manual_run_active == off` so the scheduled solar logic doesn't fight a run already in progress, but none of `pool_pump_solar_control`'s turn-off branches (grid-offline protection, `loadshedding_critical`, daily target reached, etc.) are bypassed — if one of them turns the pump off early, `pool_manual_run`'s own wait just sees the switch go off and completes gracefully instead of timing out. **2026-10-26 (Issue 40, BUG-PWR-POOLMANUAL01):** the script now pre-flights (clears a stale flag, refuses with a reason if already running / automation disabled / switch unavailable) and verifies the pump reports ON within 90s, notifying the diagnosed cause if not; the automation aborts and clears the flag if the pump is not ON within 60s; `manual_run_stale_flag_watchdog` clears any pool/geyser flag left ON with no run in progress (restart/reload). Same pattern as `automation.geyser_manual_run` below, except pool has no verified turn-on wrapper (plain `switch.turn_on` with `continue_on_error: true`). **Turn-off is verified since 2026-12-05:** every pool turn-off goes through `script.pool_verified_turn_off`, and `pool_pump_after_hours_watchdog` turns off any after-hours run (Issue 43, BUG-PWR-POOLOFF01).
- `sensor.pool_pump_control_status` updated E3: reads orchestrator state as primary reason string (priority 1→11 ordered display).
- `sensor.solar_available_surplus` (power_state.yaml) is the canonical solar headroom sensor — Watts (pv_power − load_power). Note: `sensor.solar_surplus_available` (solar_core.yaml) is a boolean string True/False — NOT a Watts value. Use `solar_available_surplus` in all appliance automations.
- All notifications via `script.notify_power_event` (severity: information/warning, subsystem: energy).
- `mode: queued` — ensures Branch 1 (records `pool_pump_last_on`) is not dropped when Branch 5 turns on the pump.

**Design note — incident 2026-05-25 (Eskom outage):**
Grid failed ~01:00. Battery drained from 45% to 38% by dawn. Pool pump turned on at 07:25 drawing ~3.9kW from battery (grid still offline). BMS protection tripped at 07:45 (SOC crashed from ~36% to 12%), tripping the house. House off 07:50–09:45. Grid-offline gate (60% threshold) would have prevented the pool pump from starting at 38% SOC. Battery also showing possible health issue — 24% SOC drop in 5 minutes under load is not consistent with rated capacity.

**Replaced automations (removed 2026-04-22):**
```
1742227789739 — Pool Pump Turn Off Daily PM
1742294033785 — Pool Pump Turn on Early - Daily AM 9-1pm
1742294477609 — Pool Pump Turn on - Daily AM 11-1pm
1742295582190 — Pool Pump Turn on - Daily PM 1-4pm
```

### Energy Orchestrator Controls (power_helpers.yaml — added E1 2026-06-14)

Master switch:
```
input_boolean.orchestrator_enabled      default: true — when OFF, orchestrator returns 'normal' always
```

SOC threshold ladder (all UI-controllable, no hardcoded values in templates):
```
input_number.orchestrator_emergency_soc_threshold     %  15  — halt almost everything
input_number.orchestrator_critical_soc_threshold      %  25  — battery critical floor
input_number.orchestrator_conserve_soc_threshold      %  50  — shed non-essential loads
input_number.orchestrator_pre_shed_soc_threshold      %  80  — pre-load-shedding reserve gate
input_number.orchestrator_conserve_degraded_soc_threshold % 60 — SOC floor for degraded-solar conserve branch
```

Other thresholds:
```
input_number.orchestrator_surplus_export_threshold    W  1000 — solar surplus to enter surplus state
input_number.orchestrator_target_soc_by_sunset        %  100  — charge target by end of solar window; actively
                                                                 read by the 14:00-16:30 P4 grid-topup evaluator
                                                                 (power_automations.yaml ~L1195-1520) — NOT
                                                                 "future use" as previously documented here.
                                                                 No `initial:` (BUG-PWR-ORCHSOC01, see Issue 27) —
                                                                 restores its last real value across restarts.
input_number.orchestrator_load_first_soc_threshold    %  65   — crossover: battery-first → load-first (future use)
input_number.orchestrator_pre_shed_hours_warning      h  3    — warning window before upcoming shed
```

Pool winter scheduling:
```
input_number.pool_winter_start_hour                   h  10   — earliest hour to run pool pump in winter
```

### Force Charge (power_helpers.yaml + power_automations.yaml — added 2026-06-18)

Temporarily enables Grid charging on all P1–P6 programs to force battery to a target SOC without
manually changing inverter programme settings. Saves and fully restores previous settings on completion.

```
input_boolean.force_charge_active        ON while a force charge run is in progress; gates restore automation
input_number.force_charge_target_soc     target SOC % (50–100, step 5, default 100)
input_text.force_charge_saved_charging   JSON: saved P1–P6 charging options + SOC numbers from INV1

script.force_charge_batteries            Entry point. Fields: target_soc (optional, default reads input_number).
                                           1. Saves P1–P6 charging+SOC as JSON to force_charge_saved_charging
                                           2. Pauses inverter_programme_auto_enabled
                                           3. Sets Battery First on INV1+INV2
                                           4. Sets Grid on P1–P6 INV1; SOC targets = target_soc
                                           5. Calls force_inverter_sync (INV1→INV2)
                                           6. Notifies warning

script.force_charge_restore              Internal restore (called by monitor + cancel).
                                           Restores P1–P6 options + SOC numbers on INV1 with 2s inter-write
                                           delays (Sunsynk drops rapid register writes). Syncs INV2 before
                                           re-enabling programme_auto (prevents race with pattern automation).

script.force_charge_cancel               Dashboard cancel → calls force_charge_restore immediately.

automation.force_charge_monitor          Template trigger: SOC ≥ force_charge_target_soc AND force_charge_active=on
                                           → calls force_charge_restore automatically.

automation.force_charge_recovery_on_restart  Added 2026-08-09 (BUG-PWR-FORCECHARGE01).
                                           Triggers on homeassistant: event: start. If
                                           force_charge_active is still on (a restart landed
                                           mid-cycle), waits 30s then calls force_charge_restore
                                           directly instead of waiting on force_charge_monitor's
                                           SOC-reached trigger to eventually catch up. Always
                                           alerts (warning if the snapshot survived and restored
                                           cleanly, critical if it didn't) — see BUG-PWR-FORCECHARGE01
                                           below for why this was needed.
```

Design notes:
- `inverter_programme_auto_enabled` is paused during force charge so the pattern automation doesn't fight the override.
- Restore order: restore INV1 → sync INV2 → wait 10s → re-enable programme auto (prevents pattern automation racing the sync).
- All restore actions have `continue_on_error: true` — partial restore preferred over full stop.
- JSON in force_charge_saved_charging includes both charging select states AND SOC number values.

**BUG-PWR-FORCECHARGE01 [MEDIUM] ✅ FIXED 2026-08-09 — no recovery path if HA restarts
mid force-charge cycle**
Found while investigating the user's suspicion (raised during the Program 4 SOC review,
see Issue below) that inverter programme settings can revert after a restart.
`input_text.force_charge_saved_charging` reads `unknown` across every restart visible in
recorder history back to 07-31 — but it's also `unknown` *between* restarts, meaning
`force_charge_batteries` has apparently never actually been invoked in this house's
recorded history. So its restore-across-a-restart behaviour was genuinely untested, not
confirmed working — closer to "unknown reliability" than "known bug", but treated as one
regardless since the failure mode is real if it ever fires unluckily: if HA restarts while
`force_charge_active` is on and SOC hasn't yet reached `force_charge_target_soc`,
`force_charge_monitor`'s SOC-reached trigger does re-evaluate at startup but only fires
once SOC actually climbs to target — which could be hours away, or never on a poor solar
day — leaving `inverter_programme_auto_enabled` off and all 6 programs stuck on Grid
charging silently in the meantime, with nothing else watching for that state. **Fix:** new
`automation.force_charge_recovery_on_restart` calls `force_charge_restore` directly 30s
after every HA start if `force_charge_active` is still on, rather than waiting on the SOC
trigger — safe either way since `force_charge_restore`'s own guard (added in the
2026-06-19 grid-waste-incident fix) already unconditionally clears `force_charge_active`
and re-enables `inverter_programme_auto_enabled` before checking whether the snapshot is
usable, and no-ops the actual P1-P6 select restoration if it isn't. The new automation
always sends an alert either way (warning: restored cleanly / critical: snapshot lost,
check manually) so this class of event is never silent again. Deployed live:
`check_config` valid, `automation` domain reloaded, confirmed
`automation.force_charge_recovery_after_restart` state `on`. **Not yet live-verified**
against a real mid-cycle restart — none occurred with `force_charge_active` on during the
fix session.

### Inverter Sync (power_helpers.yaml + power_automations.yaml — E1 2026-06-14; expanded E5 2026-06-14)

All programme entities confirmed in scenes.yaml E5 pre-flight. Now fully implemented.

```
input_boolean.inverter_sync_status     ON = in sync; OFF = mismatch; written by inverter_sync_check

automation.inverter_sync_check         triggers on change to any of:
                                         select.inverter_1_energy_pattern
                                         select.inverter_1_program_1_charging through _6_charging
                                       90s delay → compares energy_pattern + all 6 charging selects
                                       sets sync status; notifies on mismatch with detail string

script.force_inverter_sync             copies INV1 → INV2:
                                         energy_pattern
                                         program_1_charging through _6_charging (select)
                                         program_1_soc through _6_soc (number)
                                       dashboard-callable for manual re-sync; called by E5-2 after pattern changes
```

### Inverter Programme Automation (power_helpers.yaml + power_automations.yaml — E5 2026-06-14)

**Controls inverter programme settings dynamically. Writes to physical inverter registers.**
Master gate: `input_boolean.inverter_programme_auto_enabled` — when OFF, makes no inverter changes.

**Helpers:**
```
input_boolean.inverter_programme_auto_enabled   default: true — master gate
input_boolean.use_legacy_solar_scenes           default: false — when ON, solar_forecast.yaml scene
                                                system resumes (rollback path for E5 automations)
input_number.orchestrator_p4_charge_trigger_soc %  70  — future use (pre-flight SOC gate for P4)
input_number.orchestrator_solar_gap_threshold  kWh  5.0 — P4 only enables if solar falls this far
                                                         short of target (updated from 2.0 on 2026-06-17 for 48 kWh bank)
input_number.battery_capacity_kwh              kWh 48.0 — 3× Greenrich AF1600 (48.23 kWh nominal — updated 2026-06-17)
input_number.p4_grid_charge_solar_gate_w       W   1500 — added 2026-06-23. Grid only enables if current
                                                         solar has dropped below this, even when the
                                                         forecast-shortfall math says it's needed.
input_number.p4_deadline_zone_start_hour       h   16.0 — added 2026-06-24. From this hour, abandons the
                                                         solar-aware/shortfall projection and forces Grid
                                                         on if soc_gap still exceeds the deadline threshold.
input_number.p4_deadline_gap_threshold         %   3   — added 2026-06-24. Gap to target below which the
                                                         deadline push doesn't bother forcing grid.
input_number.p4_max_grid_charge_rate_kw       kW   5.0 — added 2026-06-28. Observed achievable net
                                                         SOC-closing rate with Grid forced on continuously
                                                         (battery charge net of concurrent house load).
                                                         Used to detect when the remaining kWh shortfall
                                                         can no longer close in the time left — see
                                                         "Rate-urgency + load shedding" below.

# P4 window grid-import share tracking (added 2026-08-14 — see private_docs/
# POWER_SYSTEM_AUDIT_2026.md §3.3 for why this metric exists). Two new
# automations in power_automations.yaml: p4_window_capture_1400_snapshot
# (14:00) and p4_window_compute_daily_share (17:00, guarded against
# near-zero grid-import days). No `initial:` on either input_number —
# see BUG-PWR-ORCHSOC01 (Issue 27) for why.
input_number.p4_window_grid_import_at_1400    kWh  — grid_energy_import_today snapshot at 14:00
input_number.p4_window_share_of_day_percent   %    — computed daily at 17:00: P4-window kWh /
                                                       today's grid import so far * 100
sensor.p4_window_share_7d_mean                %    — platform:statistics 7d rolling mean of the
                                                       above (power_statistics.yaml), the noise-
                                                       smoothed trend figure — compare against the
                                                       audit's 2025 baseline (2.9%) / 2026 post-swap
                                                       average (35.5%) to see if it's normalizing
```

**Programme time slots (confirmed E5 pre-flight):**
```
P1: 01:00–05:00   P2: 05:00–09:00   P3: 09:00–14:00
P4: 14:00–17:00   P5: 17:00–21:00   P6: 21:00–01:00
```

**E5-2: automation.inverter_energy_pattern_control**
```
Triggers: time_pattern /30min + orchestrator state change + homeassistant start + time 16:30
  (was /5min — reduced E8 fix 2026-06-14: 5min polling caused notification floods when
   inverter reverted to own schedule between polls; 30min is sufficient re-enforcement cadence)
Gate: inverter_programme_auto_enabled ON AND orchestrator_enabled ON

Notification behaviour (E8 fix 2026-06-14):
  Notifications suppressed on periodic trigger (trigger.id == 'periodic').
  Battery First and Load First push notifications only fire on REAL TRANSITIONS
  (orchestrator_changed, homeassistant start, evening_return triggers).
  Logbook entries still written on periodic re-enforcement for auditability.

Branch 1 (highest priority):
  orchestrator in [loadshedding, loadshedding_critical, critical, conserve]
  AND energy_pattern != 'Battery First'
  → set Battery First; notify if trigger != periodic (warning for emergency states, info for conserve)
  → call force_inverter_sync after 5s

Branch 2 (morning below threshold, silent):
  trigger != evening_return AND hour < 10 AND SOC < load_first_soc_threshold (65%)
  AND energy_pattern != 'Battery First'
  → set Battery First; logbook only

Branch 3 (solar hours, threshold met):
  trigger != evening_return AND orchestrator in [normal, surplus]
  AND SOC >= load_first_soc_threshold AND 09:00–16:00
  AND energy_pattern != 'Load First'
  → set Load First; notify info
  → call force_inverter_sync after 5s

Branch 4 (evening return, 16:30 time trigger):
  trigger == evening_return AND energy_pattern != 'Battery First'
  → set Battery First; notify info
  → call force_inverter_sync after 5s

Default: logbook only (no change)
mode: single (max_exceeded: silent — 5min ticks don't queue)
```

**E5-3: automation.inverter_p4_grid_charge_control** (rate-urgency + load-shedding awareness added 2026-06-28)
```
Triggers: time 14:00/14:30/15:00/15:30/16:00/16:30 (evaluate) + time 17:00 (restore, unconditional)
          + numeric_state sensor.inverter_battery_soc above orchestrator_target_soc_by_sunset (target_reached, real-time)
Gate: inverter_programme_auto_enabled ON

BUG FIXED 2026-06-28: the 17:00 `restore` trigger above did not actually exist
in code prior to this date — Branch 2 referenced `trigger.id == 'restore'` but
no trigger ever emitted that id, so Branch 2 was dead code (added trigger now
present). Had no charging-behaviour impact in practice — the inverter's own
P4 program window (14:00-17:00 hardware schedule) already cuts grid import at
17:00 regardless of the HA select state (confirmed via recorder:
`inverter_grid_power` drops to near-zero at 17:05 even when the select stayed
"Grid") — but the select entity was misleadingly stuck on "Grid" all
evening/overnight until the next day's 14:00 evaluate.

Branch 0 — Target reached (real-time, added 2026-06-23):
  Fires the INSTANT SOC crosses target_soc_by_sunset while P4 = Grid.
  → Disable P4 Grid immediately on both inverters. Does not wait for the
    next 30-min evaluate checkpoint or the 17:00 restore.
  Reason: previously grid charging could continue well past target SOC until
  the next fixed checkpoint — user flagged heavy grid consumption from this gap.

Branch 1 — Evaluate (14:00–16:30, every 30 min):
  Calculates:
    soc_gap = target_soc_by_sunset - current_soc  (floor 0)
    kwh_needed = (soc_gap / 100) × battery_capacity_kwh
    solar_for_battery = solcast_remaining - (house_load_24h_mean_kW × hours_to_17)
    kwh_shortfall = kwh_needed - solar_for_battery
    solar_tapered = sensor.inverter_pv_power < input_number.p4_grid_charge_solar_gate_w (1500W default)

  Enable P4 Grid (both INV1 + INV2 directly) if:
    soc_gap > 5%  AND  kwh_shortfall > orchestrator_solar_gap_threshold
    AND solar_tapered  AND  P4 not already Grid
    — added 2026-06-23: solar_tapered gate. Previously enabled purely on the
    forecast-shortfall projection, which could fire at 14:00 while solar was
    still producing strongly (observed: grid importing 6.8kW while solar
    produced 4kW simultaneously). Now grid charging is delayed until current
    production has actually dropped below the gate, even if the forecast
    says the day overall won't be enough — trades a small risk of missing
    the sunset target for materially less grid usage.

  Hold off (added 2026-06-23) if:
    soc_gap > 5% AND kwh_shortfall > threshold AND NOT solar_tapered AND P4 != Grid
    → logbook only, re-evaluated at the next 30-min checkpoint.

  Disable P4 Grid if:
    P4 is currently Grid AND (soc_gap ≤ 5% OR shortfall ≤ threshold OR NOT solar_tapered)
    — `OR NOT solar_tapered` added 2026-06-23: NOT sticky. Even if Grid was
    enabled at one 30-min checkpoint, if solar recovers above the gate by the
    next checkpoint (typically true 14:00-15:00 when sun is normally still
    strong), it releases back to solar immediately rather than staying on
    Grid until the shortfall math alone says so. Re-toggles every 30 min
    based on current conditions, not a one-shot decision for the rest of
    the window.

  Sets both inverters directly (not via force_inverter_sync — P4 only change).

Branch 2 — Restore 17:00 (always):
  Set P4 = Disabled on both INV1 and INV2.
  P5 window begins; grid charging in P5 may be active per existing programme.

Note: sensor.house_load_24h_mean (W, 24h rolling mean) used for load estimate —
more stable than instantaneous load_power for multi-hour heuristic. This sensor
was silently broken (returned `unavailable`) from a YAML structural bug in
power_statistics.yaml until fixed 2026-06-23 — see Known Issues. While broken,
the load term defaulted to 0 via `|float(0)`, making solar_for_battery slightly
optimistic (shortfall computed smaller than true value).

Forecast ratio adjustment (added 2026-07-01): incident — 2026-07-01 was a bad
solar day (Solcast forecast 46 kWh, actual much lower), but SOC only reached 81%
vs 90% target. Root cause: `sensor.solcast_pv_forecast_forecast_remaining_today`
reflects forecasted production for the remaining hours — on an overcast day where
actual output is 30% of forecast, the remaining_forecast stays optimistic all
afternoon. This kept `solar_for_battery` high, `kwh_shortfall` below the 5 kWh
`gap_threshold`, and blocked both the enable condition AND `rate_urgent` (both gate
on `kwh_shortfall > gap_threshold`). Only the 16:00 deadline_zone fired, leaving
just 1 hour to close the gap. Fix: multiply remaining_forecast by
`sensor.solar_vs_forecast_ratio_today / 100` before the shortfall calculation.
By 14:00 the ratio reflects 7+ hours including peak solar window (11:00-14:00)
— a highly reliable signal. On bad days (ratio 30%) adjusted remaining goes from
13.5 → 4 kWh, making kwh_shortfall accurate and triggering grid at 14:00-15:00
instead of 16:00. Good days (ratio ~100%) are unaffected. The ratio sensor has a
10am guard (returns 100 before 10am), so no risk of premature scaling.
Variables added: `remaining_forecast_raw` (raw Solcast value), `ratio_today`
(ratio / 100), `remaining_forecast` (adjusted = raw × ratio). Logbook messages
updated to show "raw X kWh × ratio Y% = Z kWh" for auditability.

input_number.p4_grid_charge_solar_gate_w  W  1500 default (power_helpers.yaml)
  Lower = waits longer/closer to sunset before resorting to grid (more
  efficient, more risk of not closing the gap in time).

Deadline push (added 2026-06-24): incident — SOC plateaued ~78-80% on both
2026-06-23 and 2026-06-24, never reaching the 90% target. Root cause: P4
enabled Grid at 16:00 (SOC 72%), which itself pushed SOC to 78% by the 16:30
checkpoint — that jump made the shortfall recalculation (using the same live
SOC) dip just under threshold, so "Disable — solar on track" fired and
cancelled grid for good, with no evaluate trigger between 16:30 and the
unconditional 17:00 restore to catch the mistake. From
`input_number.p4_deadline_zone_start_hour` (16:00 default) onwards, the
automation stops trusting the solar-aware projection: if `soc_gap >
input_number.p4_deadline_gap_threshold` (3% default), it forces/keeps Grid on
regardless of `solar_tapered` or the shortfall calc. The "Disable — solar on
track" branch is guarded with `and not (deadline_zone and soc_gap >
deadline_gap_threshold)` so it can't undo the deadline push. Branch 0
(real-time target-reached disable, added 2026-06-23) still takes priority and
clears it immediately once SOC actually reaches target — the deadline push
only matters for genuinely closing a real gap in the time remaining.

Rate-urgency + load shedding (added 2026-06-28): SOC history for 06-24
through 06-27 (recorder) showed the window still consistently plateauing
76-85%, never reaching the 90% target, even after the deadline-push fix
above. Root cause: `solar_tapered` reacts to instantaneous solar watts, not
the accumulating kWh shortfall — on 06-26, solar sat above the 1500W gate
from 14:00 to past 15:30 while `kwh_shortfall` grew from 4.1→8.6 kWh (logbook:
"P4 hold — shortfall X kWh > threshold but solar still YW"), leaving only the
fixed 16:00 deadline_zone to close a hole that had already outgrown what the
inverter can physically charge in the time left.

Added `rate_urgent`: computed each evaluate as
`required_rate_kw = kwh_shortfall / hours_to_deadline` vs
`input_number.p4_max_grid_charge_rate_kw` (5.0 kW default — the observed net
SOC-closing rate from forcing Grid on continuously on 2026-06-25: SOC
66%→83%, +8.2 kWh of the 48.2 kWh bank, over 1.5h ≈ 5.5 kW net, well below the
raw 6-7kW grid import on `inverter_grid_power` since load draws from the same
import). If closing the shortfall by the effective deadline would need a
sustained rate above this, the "Deadline/rate-urgency push" branch fires
immediately regardless of `solar_tapered` or the fixed 16:00 hour — same
forcing action as the deadline push, just triggered earlier when the math
says waiting will make the target unreachable.

The effective deadline is no longer always 17:00: if
`binary_sensor.load_shedding_active` is on, the deadline becomes "now" (grid
already unavailable — no benefit to waiting). If the area sensor's `forecast`
attribute shows a shed starting before 17:00, the deadline pulls forward to
that start time (grid won't be chargeable during the outage either). Both
collapse `hours_to_deadline` toward 0, which drives `required_rate_kw` up and
trips `rate_urgent` — this is how "work around load shedding in the P4
window" is implemented: charge before the outage rather than waiting for a
deadline that assumed grid would still be there. The "Disable — solar on
track" branch is guarded against undoing this the same way it's guarded
against the deadline push (`not (rate_urgent and soc_gap > deadline_gap_threshold)`).

Functional check (E5 2026-06-14):
  energy_pattern changed Load First → Battery First immediately on reload (orchestrator=conserve).
  P4=Disabled (17:00 window already closed, correct).
```

**Solar scene legacy gate:**
`input_boolean.use_legacy_solar_scenes = off` (default) → solar_forecast.yaml automation is disabled.
Flip to `on` to restore the scene-based system (Low/Medium/High Solar Forecast scenes). E5 automations
continue to run but solar_forecast.yaml resumes overriding them every 3 hours.

**Confirmed select entity option strings (from scenes.yaml):**
```
select.inverter_1_energy_pattern:       "Battery First" | "Load First"
select.inverter_1_program_N_charging:   "Disabled" | "Grid" | "Generator" | "Both"
select.inverter_1_work_mode:            "Export First" | "Zero Export To Load" | "Zero Export To CT"
Service call: select.select_option with option: "<exact string>"
```

### Air Fryer Control + Unknown Draw Detection (power_helpers.yaml + power_automations.yaml — E7 2026-06-14)

**Appliance entity correction**: spec called these `switch.air_fryer_switch` / `sensor.air_fryer_power` — actual entities are:
```
switch.philips_airfryer_plug     ← controllable smart plug switch (~1.5–2 kW)
sensor.philips_airfryer_plug_power ← live power reading
input_boolean.load_control_airfryer_enabled ← default: true — auto-cut gate
```

**Load visibility sensors (power_templates.yaml — already existed, E7-2 was no-op):**
```
sensor.known_load_power          kW  sum of group.known_power_loads (all monitored appliances)
sensor.unknown_load_power        kW  inverter_load_power/1000 - known_load_power (floor 0)
sensor.load_visibility_score     %   100 - (unknown/total × 100); 100 when idle
sensor.active_high_loads_power   W   known appliances drawing > 500W
```

**Unknown draw detection helpers (power_helpers.yaml — added E7):**
```
input_boolean.tier4_warnings_enabled         default: true — gate for unknown_draw_warning automation
input_number.unknown_draw_warning_threshold  W  1500 — warning level (W; sensor.unknown_load_power is kW)
input_number.unknown_draw_critical_threshold W  3000 — critical level
input_number.unknown_draw_duration_trigger   min  3 — minutes sustained above threshold before alert
input_datetime.unknown_draw_last_alert           cooldown stamp (30 min between alerts)
```

**Automations (power_automations.yaml — added E7):**
```
automation.airfryer_critical_cut
  Trigger: group.inverter_grid → off  OR  sensor.inverter_battery_soc below orchestrator_critical_soc_threshold
  Condition: load_control_airfryer_enabled ON + switch ON + grid OFF
             + SOC < critical_threshold + SOC > 5%
  Action: turn off switch + notify warning "Grid offline + low battery — air fryer cut"
  Design rule: grid ON → air fryer always allowed regardless of orchestrator state.
               grid OFF + SOC genuinely low (6–20%) → cut immediately.
               SOC ≤ 5% is treated as a startup/BMS-init glitch and is IGNORED — BMS
               physically shuts down at 10% so any reading ≤5% is sensor noise during
               inverter restart or battery swap. Guard added 2026-06-17 after confirmed
               false cuts during battery swap (SOC showed 0% with inverters in bypass).
  No auto-restart: cooking appliance safety rule.

automation.airfryer_restore_on_recovery
  Trigger: group.inverter_grid → on FROM off
  Condition: load_control_airfryer_enabled ON
  Action: notify info "Grid restored — air fryer safe to restart manually"

automation.unknown_draw_warning
  Trigger: sensor.unknown_load_power above 0, sustained for duration_trigger minutes
  Condition: tier4_warnings_enabled ON + orchestrator in [conserve, critical, loadshedding*]
             + unknown_draw_W > warning_threshold + 30-min cooldown gate
  Branch 1 (critical): unknown_draw > critical_threshold AND orch critical/loadshedding_critical
             → script.notify_power_event severity: critical
  Branch 2 (warning): unknown_draw > warning_threshold → severity: warning
  NOTE: does NOT fire on surplus/normal days — unknown draw acceptable then.
  Unit conversion: unknown_load_power (kW) × 1000 compared to threshold (W).
```

**Honor tablet notifications**: no separate chime/TTS mechanism exists. Tablets (Honor 10 Dash, Honor X7 Dash) receive push notifications via `mobile_app_honor10_dash` / `mobile_app_honorx7_dash` which are members of all STD_* groups. `script.notify_power_event` at severity critical already reaches both tablets. Individual services available: `notify.honor_10_dash_mobile_app`, `notify.honor_x7_dash_mobile_app`.

### Geyser Scheduling (power_helpers.yaml + geyser_automations.yaml — E2 2026-06-14; upgraded E4, timing/minimum-check 2026-06-17)

**Holiday Away Mode (added 2026-12-05, `context/away_mode.yaml` — display name renamed same day;
entity stays `input_boolean.away_mode`):** while on, `geyser_turn_on`'s morning branch is gated
off (midday branches still fire — the condition allows `trigger.id in ['midday','midday_force_
check']`), and `geyser_morning_backstop` / `geyser_daily_minimum_check` / `geyser_sports_night_
scheduler` are all gated off too (sports-night clear-at-00:01 still runs). Net effect: geyser
heats on the midday solar window only, every day. `away_mode_activate` also force-off's the switch
outside 11:00–15:00 on entry.

**School/Family Holiday split (added 2026-12-05):** `geyser_sports_night_scheduler`'s Tue/Thu
17:00 auto-activate branch now additionally requires `input_boolean.holiday_mode` ("School
Holiday Mode") to be off — School Holiday means no automatic sports-night extension. The manual
`geyser_sports_night_override` trigger is unaffected by `holiday_mode` (only `away_mode` blocks
it) — a one-off sports night can still be started by hand during School Holiday. `holiday_mode`
and the new `input_boolean.family_holiday_mode` ("Family Holiday Mode", whole family incl. Ryan
home) do NOT change the morning extension logic below — both still extend it exactly as
`holiday_mode` always has.

Migrated E2 from automations.yaml. E4 retrofit: orchestrator gate, midday solar gate, at-temperature proxy, window time helpers, morning hard-off, emergency off. 2026-06-17: all hard-off times shifted earlier; adaptive evening start added; daily minimum check added; battery SOC thresholds recalibrated for 48 kWh bank.

Switch entity: `switch.geyser_heat_pump_switch` (~1.25 kW draw).

**Helpers (power_helpers.yaml):**
```
# Control booleans
input_boolean.geyser_sports_night              ← Tue/Thu auto-set 17:00; clears 00:01 daily
                                                  sports_night only extends evening hard-off
input_boolean.geyser_sports_night_override     ← added 2026-09-23 — manual, same-day trigger for an
                                                  ad-hoc sports night on any non-Tue/Thu night; turning
                                                  it on immediately sets geyser_sports_night on via
                                                  geyser_sports_night_scheduler; both clear together at
                                                  00:01. No `initial:` (BUG-PWR-GEYSER06 pattern).
input_boolean.geyser_morning_override          ← bypasses load_control_geyser_enabled for morning
                                                  Midday (12:00) auto-clear added 2026-06-29
                                                  (geyser_morning_override_midday_clear, geyser_automations.yaml)
input_boolean.geyser_manual_run_active         ← ON while manual run in progress
input_boolean.geyser_reached_temp_today        ← set when geyser_at_temperature → on; reset midnight
                                                  Used by geyser_daily_minimum_check (2026-06-17)
input_select.geyser_manual_run_duration        ← "30" or "60" minutes for manual run

# Window timing (added E4) — triggers are fixed at default values; see TRIGGER FLOOR NOTE
# E10 2026-08-29 (BUG-PWR-GEYSER04): weekday bucket is Mon–Fri only; Sat+Sun now
# share the weekend bucket (was Sun-only — Saturday used to get the weekday
# times, so an early-cutoff geyser left the tank cold for a ~10am Sat shower).
input_number.geyser_morning_start_weekday  h  4.5  WINTER weekday start only, via − winter offset (04:00).
                                                Was also the non-winter start (04:30) until 2026-10-27.
input_number.geyser_morning_start_weekday_summer h 5.0  summer Mon–Fri start (added 2026-10-27; trigger 05:00,
                                                shared with winter weekend — never two triggers at one time)
input_number.geyser_shoulder_start_pct     %  85   spring/autumn Mon–Fri start = winter + 85% of the winter→summer
                                                gap, rounded to 5 min → 04:50 (trigger 04:50; added 2026-10-27,
                                                same shoulder idea as pool_shoulder_pct_*)
input_number.geyser_morning_start_weekend  h  5.5  (Sat–Sun trigger 05:30 non-winter, 05:00 winter)
input_number.geyser_morning_end_weekday    h  7.5  (trigger 07:30 non-winter, 08:00 winter)
input_number.geyser_morning_end_weekend    h  9.5  (Sat–Sun trigger 09:30 non-winter, 10:30 winter)
input_number.geyser_winter_start_offset    min 30  (subtracts from weekday+weekend start, adds to weekday end, in winter)
input_number.geyser_weekend_end_winter_offset min 60  (adds to weekend end only, in winter — separate from
                                                        geyser_winter_start_offset since the requested weekend
                                                        winter delta, 1h, doesn't match that 30min value)

# Midday solar gate (added E4)
input_number.geyser_midday_surplus_threshold W 300  (geyser draws 1.25 kW; 300W = solar covers most)
input_number.geyser_last_heat_up_minutes    min  0  elapsed minutes from switch-on to at-temperature

# Daily minimum and adaptive evening (added 2026-06-17; fixed 2026-06-18; raised 2026-06-24)
input_number.geyser_adequate_daily_energy_by_midday  kWh 3.0   gate for evening early start.
                                                               IMPORTANT: condition compares DELTA
                                                               (midday_end − morning_end), not raw midday_end.
                                                               Raw midday_end includes morning run energy →
                                                               condition was always false on normal days.
                                                               Fixed 2026-06-18 (1.5→1.25 kWh, ~1h runtime).
                                                               Raised 2026-06-24: 1.25 kWh was less than half
                                                               a real reheat cost. geyser_last_heat_up_minutes
                                                               history (5 days, excl. resets): median 136 min,
                                                               mean 147 min → 1.25kW × ~2.3-2.45h = 2.8-3.1 kWh
                                                               per full heat-up. Now 3.0 kWh — biases toward
                                                               requiring midday (cheap/solar window) to do
                                                               nearly all of that work before deferring to the
                                                               likely grid-funded 18:30 evening fallback. Also
                                                               relevant given 200L tank capacity vs 3-person
                                                               shower blocks (morning + evening) already near
                                                               capacity — see geyser_heat_up_duration_capture.
input_number.geyser_thursday_high_usage_extra_kwh    kWh 1.5   added to the threshold above whenever
                                                               binary_sensor.staff_on_site is on (added
                                                               2026-07-03, Thu-only; widened to Mon+Thu
                                                               2026-07-13 BUG-PWR-GEYSER02; widened again
                                                               2026-09-23 from a hardcoded Mon/Thu weekday
                                                               list to binary_sensor.staff_on_site, which
                                                               presence_trust.yaml derives from maid_on_site
                                                               (Mon/Thu) OR gardener_on_site (Sat) — so this
                                                               now also applies on Saturdays). Extra daytime
                                                               hot-water/activity use draws the tank down more
                                                               than normal on these days, so the same midday
                                                               kWh delta means less actual heat left by
                                                               evening. Incident: 2026-07-02 midday delta 4.25
                                                               kWh read "Adequate" against the flat 3.0 kWh
                                                               threshold, early start (17:00) didn't fire,
                                                               18:30 fallback left tank not hot by ~20:00
                                                               showers. Effective boosted threshold: 4.5 kWh
                                                               (would have caught the 4.25 kWh incident).
                                                               Entity ID kept as-is despite the widened scope
                                                               (avoid a rename touching dashboard bindings).
input_number.geyser_min_daily_energy_kwh             kWh 2.0  trigger threshold for 20:00 backup check
input_number.geyser_energy_at_morning_end            kWh      snapshot of energy_day at morning hard-off
input_number.geyser_energy_at_midday_end             kWh      snapshot at 15:00 (midday hard-off)

# Midday forced minimum (added 2026-06-20) — see "Midday forced minimum" note below
input_number.geyser_midday_forced_minutes_winter           min  60  winter, normal weekday
input_number.geyser_midday_forced_minutes_winter_extended  min  90  winter, staff_on_site OR weekend
input_number.geyser_midday_forced_minutes_summer           min  30  any non-winter day

# Morning extension (added 2026-06-21, reworked 2026-07-06) — see "Morning extension" note below
input_boolean.geyser_morning_extend_enabled    master toggle, default on
input_boolean.geyser_morning_extend_override   manual same-day trigger, default off — reset 00:01
input_number.geyser_morning_extend_max_hour    h    9.0   safety cap, cold/poor-solar trigger, staff_on_site off
input_number.geyser_morning_extend_maidday_hour h   10.0  safety cap, cold/poor-solar trigger, binary_sensor.staff_on_site
                                                               on (Mon/Thu maid or Sat gardener — widened from a
                                                               hardcoded Mon/Thu check 2026-09-23; entity ID kept
                                                               as-is)
input_number.geyser_holiday_extend_max_hour    h    13.0  safety cap, holiday_mode OR manual override trigger
input_number.geyser_cold_ambient_threshold_c   °C   14  default
input_boolean.geyser_morning_extended_today    internal flag — reset 00:01
input_boolean.holiday_mode                     (presence_trust.yaml) — alternate extension trigger
```

**Derived sensors (power_state.yaml):**
```
sensor.geyser_morning_start_today    h  today's morning-window start (attr start_time, season) — single source
                                     for the window maths in control_status / morning_backstop / emergency-off
                                     (added 2026-10-27; turn-on itself is still fixed triggers)
sensor.geyser_control_status         13-state priority display. Evening window 17:00 winter / 17:30 other →
                                     hard-off 21:00/20:30 (sports 22:00/21:30) — fixed 2026-10-27 (Issue 41),
                                     was 19:30/20:00 → 22:00/21:30, showing "Outside active windows" while heating
binary_sensor.geyser_at_temperature  ON after 5 min sustained geyser_heat_pump_power < 50W while switch on
sensor.geyser_daily_status           reached_temp / heating / low_energy / no_run  (added 2026-06-17)
                                     Attributes: energy_today_kwh, morning/midday/evening_kwh,
                                     reached_temp_today, at_temperature_now, min_energy_kwh,
                                     midday_adequacy (added 2026-07-01):
                                       Before 15:00: "In progress — X.X kWh (need Y.Y)"
                                       After 15:00, adequate: "Adequate (X.XX / Y.Y kWh) — 18:30 fallback"
                                       Reached temp 11:00–15:00 (not staff day): "Adequate — reached temp at midday (X kWh) — 18:30 fallback" (shown as soon as it happens)
                                       After 15:00, low: "Low (X.XX / Y.Y kWh) — early start 17:00/17:30"
                                       (labels were swapped until 2026-10-27 — Issue 41)
                                       Season-aware: winter early = 17:00, non-winter = 17:30.
                                       Threshold: input_number.geyser_adequate_daily_energy_by_midday (3.0 kWh).
```

**Full evening schedule (updated 2026-06-24):**
```
Evening turn-on — ADAPTIVE + SEASON-AWARE (updated 2026-06-24):
  Condition: (midday_end − morning_end) < adequate_threshold (3.0 kWh)
    BUG FIX 2026-06-18: was comparing raw midday_end (cumulative daily) → morning run alone
    exceeded threshold → 17:00/17:30 never fired. Now compares midday-window DELTA only.
    THRESHOLD RAISED 2026-06-24: 1.25→3.0 kWh — grounded in real heat-up cost (see helper note above).

  (2026-10-27, Issue 41) Both early branches also require geyser_midday_reached_temp_today OFF —
  a tank that reached temp during 11:00–15:00 had a good midday even on low kWh (a hot tank draws
  little). Ignored on staff_on_site days (afternoon use drains it — 2026-07-02 incident).
  17:00 (evening_early_winter)  WINTER only: if NOT at_temperature AND midday delta < threshold
                                → extra time needed: showers at 19:30 require 2.5h heat-up
  17:30 (evening_early)         NON-WINTER: if NOT at_temperature AND midday delta < threshold
                                → start early, accept 17:30–18:30 cooking-peak overlap
  18:30 (evening_late)          ALL seasons: if NOT at_temperature AND switch off — fallback
                                → fires if 17:00/17:30 branch didn't run (adequate midday)

Evening hard-off:
  Normal winter     : 21:00 (9pm)
  Normal non-winter : 20:30 (8:30pm)
  Sports winter     : 22:00 (10pm)   ← sports_night extends by 1h
  Sports non-winter : 21:30 (9:30pm) ← sports_night extends by 1h
```

**Full schedule (all windows):**
```
Morning  Mon–Fri winter    : 04:00 on / 08:00 off
         Mon–Fri spring/autumn: 04:50 on / 07:30 off   (was 04:30 — 2026-10-27, Issue 41)
         Mon–Fri summer    : 05:00 on / 07:30 off      (was 04:30 — 2026-10-27, Issue 41)
         Sat–Sun winter    : 05:00 on / 10:30 off
         Sat–Sun non-winter: 05:30 on / 09:30 off
Midday   (solar-gated)     : 11:00/12:00/13:00/14:00 on → 15:00 off
Evening  (adaptive)        : 17:00 winter / 17:30 non-winter (poor midday, not reached temp at midday)
                             / 18:30 fallback → hard-off varies by season/sports
```

**Automations (geyser_automations.yaml):**
```
automation.geyser_turn_on  (6 branches — morning ×3, midday, evening_early_winter, evening_early, evening_late)
  Morning          : NON-NEGOTIABLE — only blocked at loadshedding_critical
                     geyser_morning_override bypasses load_control_geyser_enabled
  Midday           : SOLAR-GATED — orchestrator [surplus, normal], solar > 300W, NOT at temp, before 15:00
  Evening early winter (17:00): winter only — fires if NOT at_temp AND midday delta < 3.0 kWh
                     (4.5 kWh when staff_on_site — Mon/Thu maid or Sat gardener, high-usage bump,
                     added 2026-07-03, widened from Mon/Thu-only 2026-09-23)
  Evening early (17:30): non-winter — fires if NOT at_temp AND midday delta < 3.0 kWh
                     (4.5 kWh when staff_on_site — same bump applies regardless of season)
  Evening late (18:30) : fires if NOT at_temperature AND switch off (all-seasons fallback)

automation.geyser_turn_off  (7 branches + default, mode: queued)
  AM protection    : 05:30/06:30/07:30/08:30 — grid off + SOC < prog2_soc + shedding (safety floor)
  Morning hard-off : weekday (Mon–Fri) 07:30 non-winter / 08:00 winter; weekend (Sat–Sun) 09:30 non-winter / 10:30 winter
  Midday hard-off  : 15:00 unconditional
  Evening winter   : 21:00 — winter + sports_night off
  Evening standard : 20:30 — non-winter + sports_night off
  Sports night win : 22:00 — winter + sports_night on
  Sports night std : 21:30 — non-winter + sports_night on
  Emergency off    : orchestrator → loadshedding_critical (outside morning window only)

automation.geyser_reached_temp_tracker  (added 2026-06-17)
  Trigger: geyser_at_temperature → on → set geyser_reached_temp_today ON
  Trigger: 00:01 daily → reset geyser_reached_temp_today OFF

automation.geyser_period_energy_snapshot  (added 2026-06-17; alerts added 2026-06-18)
  Captures geyser_heat_pump_energy_day into:
    geyser_energy_at_morning_end at morning hard-off (08:00 winter / 07:30 non-winter)
    geyser_energy_at_midday_end at 15:00
  Feeds per-period breakdown in sensor.geyser_daily_status
  Morning alert (added 2026-06-18): if morning_kwh < 0.5 AND NOT reached_temp_today
    → severity: warning "Geyser morning run produced almost nothing (X kWh)"
    → tells user tank is cold and evening early start will fire
  Midday alert (added 2026-06-18, escalated to critical + auto-trigger 2026-06-20,
  split by BUG-PWR-GEYSER05 2026-09-15 — see Issue 35): if midday_delta <
  adequate_threshold AND NOT at_temp_now, branches on whether the geyser reached
  temperature at any point DURING the midday window (geyser_midday_reached_temp_today):
    → reached temp during midday, since cooled from use: severity information,
      "Geyser — midday reheat after good solar, topping up" + forced 60-min run
    → never reached temp all midday (genuine shortfall): severity critical,
      "🔴 Geyser — poor midday, forcing 60-min run" + forced 60-min run
    → midday_delta = midday_end − morning_end (midday-window energy only)

automation.geyser_daily_minimum_check  (added 2026-06-17)
  Trigger: 20:00 daily
  If NOT reached_temp AND energy_day < min_daily_energy_kwh AND switch off → turn on + notify warning
  If NOT reached_temp AND switch already on → notify info (still heating, runs to hard-off)
  If reached_temp → logbook only (all good)

automation.geyser_heat_up_duration_capture  (added 2026-06-15 — unchanged)
automation.geyser_sports_night_scheduler    (ON: Tue + Thu 17:00 AND holiday_mode off AND away_mode off
                                             [2026-12-05: School Holiday skips the auto-activate],
                                             OR geyser_sports_night_override → on while away_mode off
                                             [manual, added 2026-09-23]. OFF: both cleared 00:01 daily)
automation.geyser_manual_run               (timed 30/60 min run via script.geyser_manual_run)
```

**Orchestrator gate policy:**
- Morning + evening windows: blocked ONLY at `loadshedding_critical`.
- Midday: blocked when orchestrator NOT in `[surplus, normal]`. Forced-minimum branch (below) ignores this gate — only blocked at `loadshedding_critical`, same as morning/evening.
- Emergency off: fires on `loadshedding_critical` OUTSIDE morning window.
- 20:00 minimum check: NOT blocked by orchestrator (hot water essential) — only skips on `loadshedding_critical`.

**Midday forced minimum (added 2026-06-20):** Incident — poor-solar winter day (2026-06-20) left the tank cold; manual run needed at ~15:30. Branch 2 (solar-gated) can go all midday without firing on bad-solar days. Branch 2b backstops this: fixed triggers at 13:30/14:00/14:30 force the geyser on (bypassing the solar gate) if, by the time needed to guarantee the required runtime before the 15:00 hard-off, the switch is still off and not at temperature.

Required minutes (`input_number.geyser_midday_forced_minutes_*`, power_helpers.yaml):
```
geyser_midday_forced_minutes_winter            min  60  default — winter, normal weekday
geyser_midday_forced_minutes_winter_extended   min  90  default — winter AND (staff_on_site OR weekend)
geyser_midday_forced_minutes_summer            min  30  default — any non-winter day (raise to 60 via UI if needed)
```
Force-on time = 15:00 − required minutes (90→13:30, 60→14:00, 30→14:30), matched against the fixed trigger slots with ±15 min tolerance (TRIGGER FLOOR pattern). Uses `binary_sensor.staff_on_site` (derived, never the manual `input_boolean`) and `now().weekday() >= 5` for weekend. Notifies severity: warning (explicitly flags solar gate was bypassed).

**Sticky-flag bug fix (same day, 2026-06-20):** `geyser_period_energy_snapshot`'s midday alert and `geyser_daily_minimum_check`'s 20:00 "all good" branch both used to gate on `input_boolean.geyser_reached_temp_today`, which only resets at midnight. A geyser that reached temperature once overnight/early-morning stayed flagged on for the rest of the day even after the tank cooled from daytime use — silently suppressing both checks (root cause of a missing midday notification despite the tank being cold by 15:30). Both now use `binary_sensor.geyser_at_temperature` (real-time) for the actual decision; the sticky flag is kept only in log/notification text for context.

**Midday safety-net auto-trigger (added 2026-06-20, split by BUG-PWR-GEYSER05 2026-09-15 — see Issue 35):** The midday alert in `geyser_period_energy_snapshot` (15:00) auto-triggers a forced 60-minute run — via the existing manual-run mechanism (`input_select.geyser_manual_run_duration` = "60" + `input_boolean.geyser_manual_run_active` → on) — whenever the tank is not at temperature and the midday delta is below threshold. This is a backstop for the case where Branch 2b (forced minimum, above) doesn't end up running the geyser, or the tank cooled again from use after Branch 2b/solar-gated Branch 2 already ran it. Gated by: switch off, `load_control_geyser_enabled` on, `geyser_manual_run_active` off, orchestrator not `loadshedding_critical`. Severity/title depend on `geyser_midday_reached_temp_today` (whether the geyser reached temperature at any point during 11:00-15:00, not just at the 15:00 instant): `critical` "🔴 poor midday" only if it never reached temp all window (genuine shortfall — was the only case before 2026-09-15); `information` "midday reheat after good solar" if it did reach temp mid-window and simply got used again before 15:00 (a fast reach-temp already proves solar was adequate — see Issue 35's real incident for why conflating these two was a false-alarm bug). `geyser_midday_reached_temp_today` has **no `initial:`** as of 2026-09-22 (BUG-PWR-GEYSER06 — see Issue 36): it used to have `initial: false`, which forced a reset on every HA Core restart (not just the intended 00:01 automation reset) and could silently reproduce Issue 35's exact bug if a restart landed mid-window. Each branch also now logs its own `logbook.log` message (previously shared via a YAML anchor that always logged the "reheat after good midday" text regardless of which branch fired — see Issue 36).

**Morning extension (added 2026-06-21, reworked 2026-07-06):** Incident — cold (11°C), heavily overcast winter day (`solar_weather_correlation` degraded), more than one person home all day — the morning run alone wasn't enough; tank cold again by 11am showers. `geyser_turn_off` Branch 1 checks, at the normal morning hard-off, whether the geyser is STILL ACTUALLY HEATING (`binary_sensor.geyser_at_temperature == 'off'`, i.e. power draw still ≥ 50W) AND any of: (a) the cold trigger — `sensor.season == 'winter'` AND `state_attr('weather.openweathermap','temperature') < input_number.geyser_cold_ambient_threshold_c` (14°C default) AND `sensor.solar_weather_correlation in ['poor','degraded']` AND **more than one** family member in a home AP zone (inline count over `sensor.{ryan,vicky,luke,tayla}_ap_location`, not the universal-quantifier `binary_sensor.all_family_home` — a single person home alone doesn't need the extra capacity); (b) `input_boolean.holiday_mode == 'on'`; (c) `input_boolean.geyser_morning_extend_override == 'on'` (manual, same-day equivalent of holiday_mode for this logic only — doesn't touch security escalation or bedtime scheduling). If so (and `input_boolean.geyser_morning_extend_enabled` is on), it skips the turn-off and sets `input_boolean.geyser_morning_extended_today`.

2026-07-06 rework: the actual turn-off is no longer a fixed timer — Branch 1b now turns the geyser off as soon as it actually stops heating (`binary_sensor.geyser_at_temperature` → `on`), triggered directly off that state change. Three safety-cap time triggers are fallbacks only, in case the sensor never trips (e.g. an element fault) — hitting one fires a **warning**-severity notification instead of the normal information one, since it likely means something's wrong rather than just a slow reheat:
- **09:00** (`geyser_morning_extend_max_hour`) — cold/poor-solar trigger, normal day. Covers a later morning gym-then-shower slot or a longer winter shower without running all the way to 11:00; the dynamic stop-on-heating-complete mechanism already prevents wasting grid power once the tank is actually hot, so this is purely how late the fallback can run.
- **10:00** (`geyser_morning_extend_maidday_hour`) — cold/poor-solar trigger, when `binary_sensor.staff_on_site` is on (Mon/Thu maid or Sat gardener, `presence_trust.yaml` schedule — widened from a hardcoded Mon/Thu weekday check 2026-09-23) — extra household hot-water demand those days can need the extra hour.
- **13:00** (`geyser_holiday_extend_max_hour`) — holiday_mode or manual override. Later because there's no wake-up/school run — mornings behave more like a lazy weekend, where a shower could land mid-morning or even early afternoon; the incident that prompted this path (2026-07-06) was a cold bath ~10am on a holiday morning.

**Weekend interaction (added 2026-08-29, BUG-PWR-GEYSER04):** since the weekend hard-off is now later than the `geyser_morning_extend_max_hour` (9:00) and `_maidday_hour` (10:00) safety caps, a weekend cold/poor-solar extension effectively has no time-based fallback for the plain (non-holiday) case — both caps have already passed by the time the normal weekend hard-off (winter 10:30 / non-winter 9:30) would even set `geyser_morning_extended_today`. This still holds after the 2026-09-23 `staff_on_site` widening: on a Saturday with the gardener on site, `_maidday_hour` (10:00) is now the "correct" cap to apply, but it too has already passed by 10:00 when the Sat hard-off itself doesn't fire until 09:30/10:30 — so in practice a Sat extension is capped the same way a plain weekday-off-day one would be, just via the state-based trigger below rather than either fixed cap actually firing in time. Not unsafe: `extended_stopped_heating` (the state-based trigger) still terminates it the moment the tank actually reaches temperature, regardless of these fixed caps. Just means both fixed caps are effectively weekday-only in practice.

`geyser_morning_extended_today` and `geyser_morning_extend_override` both reset at 00:01 alongside `geyser_reached_temp_today`. The extended window is NOT treated as "sacred" by the orchestrator-emergency branch (Branch 7) — a `loadshedding_critical` event during the extension still cuts power, unlike the true morning window. Note: `input_boolean.holiday_mode` is a shared, multi-domain toggle (already used by `security_logic.yaml` for threat escalation and `lighting_bedtime.yaml` for bedtime scheduling) — turning it on for a holiday affects those too. `geyser_morning_extend_override` was added so a single day's extension doesn't require flipping that shared toggle.

**Earlier opportunistic midday trigger (added 2026-06-21):** Added an 11:00 trigger to `geyser_turn_on`'s midday triggers (alongside existing 12:00/13:00/14:00), reusing Branch 2's solar-gate logic unchanged — on bad winter days the Solcast peak can land ~10-11am rather than midday, so this catches a brief surplus window that the original 12:00 start would miss.

**Canonical entity — solar surplus:**
`sensor.solar_available_surplus` (Watts, power_state.yaml) — used for midday solar gate.
Do NOT use `sensor.solar_surplus_available` (solar_core.yaml — returns `"True"`/`"False"` string, useless for thresholds).

**Trigger floor limitation:**
HA time triggers cannot read input_number at runtime. Triggers are fixed at values matching helper defaults. Adjusting a helper within ±15 min of its trigger time works. Larger adjustments also require updating the matching trigger line in geyser_automations.yaml.

**Missing solar helpers** (referenced in solar_forecast.yaml but not in solar_helpers.yaml):
```
input_number.low_solar_forecast_trigger     kWh threshold for Low solar scene
input_number.high_solar_forecast_trigger    kWh threshold for High solar scene
input_select.inverter_solar_mode_helper     Low/Medium/High solar mode selector
```

### Inverter Program Awareness (battery_runtime.yaml reads)

```
sensor.inverter_1_program_1_charge_power_percent   %  (or similar Solarman register)
sensor.inverter_1_program_2_charge_power_percent   %
... (program-specific target SOC — read by battery_runtime.yaml)
```

### Energy Simulator (pyscript/energy_simulator.py + power_helpers.yaml — E8 2026-06-14)

Read-only scenario simulator — evaluates orchestrator and appliance decisions using simulated inputs without touching any live entity. Output goes to `persistent_notification.energy_simulator` and fires `event.energy_simulator_result`.

**Safety gate:** `input_boolean.simulator_active` must be ON to run. Defaults to OFF.

**Helpers (power_helpers.yaml):**
```
input_boolean.simulator_active              default: false — safety gate
input_select.simulator_scenario             8 presets + "Custom"
input_number.simulator_soc_override         % (0–100, step 5) — used in Custom mode
input_number.simulator_solar_override       W (0–15000, step 100)
input_number.simulator_load_override        W (0–8000, step 100)
input_number.simulator_hour_override        h (0–23, step 1)
input_number.simulator_shed_stage_override  0–6
```

**Scenario presets:**
| Scenario | SOC | Solar | Load | Hour | Shed |
|---|---|---|---|---|---|
| Normal sunny day | 75% | 5000W | 2000W | 12:00 | 0 |
| Poor solar — rain | 45% | 800W | 2500W | 13:00 | 0 |
| Load shedding stage 2 | 65% | 3000W | 2000W | 14:00 | 2 |
| Load shedding stage 4 | 40% | 1000W | 2500W | 16:00 | 4 |
| Critical battery morning | 18% | 0W | 1800W | 05:00 | 0 |
| Tennis night — low solar | 55% | 0W | 2000W | 21:00 | 0 |
| Post battery upgrade — surplus | 85% | 8000W | 2500W | 11:00 | 0 |
| Custom | simulator_*_override inputs | | | | |

**What it simulates:**
- Orchestrator 6-state priority logic (mirrors energy_state.yaml)
- Geyser: which window is active at sim_hour, orchestrator gate, midday solar gate
- Pool: solar surplus headroom, window gate, winter morning hold, last-sun-slot
- Borehole: water_refill_allowed equivalent (grid + SOC + orchestrator + solar window)
- Air fryer: grid-off + SOC-low cut condition
- Inverter programme: Battery/Load First crossover, P4 grid charge evaluation

**Live threshold reads:** All `input_number.orchestrator_*` thresholds are read at runtime — changing a threshold immediately affects simulation output without editing the pyscript.

**Call via:** `Developer Tools → Services → pyscript.energy_simulator`

---

## 9. Data Flow Maps

### Prepaid Balance Update Flow

```
User reads physical meter → enters value into:
  input_number.prepaid_meter_lifetime_import
  input_number.prepaid_units (display balance)
  input_number.initial_prepaid_grid_import (grid import at reading time)
                    │
                    ▼
  sensor.prepaid_units_used_authoritative =
    grid_energy_import_total + alignment_offset - initial_prepaid_grid_import
                    │
                    ▼
  sensor.prepaid_units_left_authoritative =
    prepaid_meter_lifetime_import - prepaid_units_used_authoritative
                    │
                    ▼
  sensor.prepaid_drift_percentage =
    (grid_import_total - prepaid_meter_lifetime_import) / prepaid_meter_lifetime_import × 100
                    │
                  drift > 1%?
                  /         \
           YES               NO
            │                 │
            ▼                 ▼
  prepaid_units_left_safe  prepaid_units_left_safe
    = prepaid_units           = authoritative
    (manual fallback)
```

### Buy Score Calculation Flow

```
Inputs:
  prepaid_estimated_days_remaining
  prepaid_units_left_safe
  solar_forecast_available_conservative
  current time, time of month

  → prepaid_topup_strategy  (critical/buy_today/delay/prepare/optimal)
  → prepaid_buy_score       (0-100 composite)
  → prepaid_buy_decision    (buy_now/buy_soon/delay/hold)

When buy_score crosses threshold →
  prepaid_buy_decision_notify automation → script.notify_power_event
  BUG: condition checks 'hold' but sensor produces 'delay'
```

### Solar Mode Automation Flow (solar_forecast.yaml)

```
Every 3 hours (time_pattern trigger) →
  Read sensor.solar_forecast_available_conservative
  Compare vs input_number.low_solar_forecast_trigger / high_solar_forecast_trigger
    < low_trigger  → activate scene.inverter_solar_mode_low
    < high_trigger → activate scene.inverter_solar_mode_medium
    ≥ high_trigger → activate scene.inverter_solar_mode_high
  Sets input_select.inverter_solar_mode_helper

NOTE: low/high_solar_forecast_trigger helpers NOT defined in solar_helpers.yaml (they must
exist elsewhere or are missing — watchman would flag them)
```

### Energy Accounting

```
House Load = Solar to House + Battery to House + Grid to House
Solar Total = Solar to House + Solar to Battery + Solar to Grid + Unused Solar
Battery Charge = Solar to Battery + Grid to Battery
battery_charge_split_error = battery_charge_energy_today - (solar_to_batt + grid_to_batt)
```

---

## 10. Cross-Domain Interface

### Power Domain → Outputs Consumed by Other Domains

| Entity | Consumer Domain | Consuming Entity/File |
|---|---|---|
| `sensor.inverter_battery_soc` | Water | `binary_sensor.water_refill_allowed` |
| `sensor.house_power_health` | Alerts | `packages/alerts/alerts_power.yaml` |
| `sensor.power_state` | Lighting | energy save mode automation |
| `sensor.energy_orchestrator_state` | Lighting | load scheduling automations |
| `binary_sensor.load_shedding_active` | Alerts | power alerts |
| `sensor.load_shedding_minutes_remaining` | Automations | water refill safety |
| `group.inverter_grid` | Legacy automations.yaml | grid_status_monitoring |
| `group.flexible_power_loads` | Alerts | `alerts_power.yaml` |

### Power Domain ← Inputs Consumed from Other Domains

| External Entity | Source Domain | Used In |
|---|---|---|
| `sensor.solcast_pv_forecast_forecast_today` | Solcast (custom_component) | `solar_forecast.yaml` |
| `sensor.load_shedding_stage_eskom` | Load Shedding integration | `load_shedding.yaml` |
| `sensor.load_shedding_area_za_gt_jhb_weltevredenpark_pa5c` | Load Shedding | `load_shedding_automations.yaml`, `prepaid_strategy.yaml` |
| `binary_sensor.anyone_connected_home` | Presence | `energy_orchestrator_state` |
| `binary_sensor.night_confirmed` | Context | `battery_runtime.yaml`, `grid_risk.yaml` |

### Legacy automations.yaml Power Automations

**✅ Resolved 2026-06-18 — `automations.yaml` reduced to 0 active automations.**

All legacy power automations were migrated or deleted in the 2026-06-18 session:

| Automation ID | Purpose | Outcome |
|---|---|---|
| `grid_status_monitoring` | Grid disconnect/reconnect notifications | **Deleted** — wrong entity (`sensor.inverter_power`); superseded by package sensors |
| `inverter_pwer_monitoring` | Load/battery overload alerts | **Deleted** — same wrong entity; superseded |
| Load Shedding Inverter Scene Switcher | Changes inverter scene based on LS level | **Deleted** — `select` actions were `enabled:false`, scene targets never existed; superseded by `automation.inverter_energy_pattern_control` (E5-2) |
| Grid Import Warning per day | Daily grid kWh threshold alerts | **Migrated** → `automation.grid_import_daily_warning` in `power_automations.yaml` (dead entity refs cleaned) |

---

## 11. Known Issues

Issues ordered by risk/impact. **P1 = breaks functionality. P2 = incorrect data. P3 = performance/cleanup.**

---

### Issue 0 — ✅ RESOLVED 2026-06-23: `power_statistics.yaml` duplicate `template:` key silently dropped 6 sensors
**Priority:** P1 — silently broke functionality with no config-check error  
**File:** `packages/power/power_statistics.yaml`  
**Symptom:** Dashboard "Solar Performance Stats" card showed `Unavailable` for 7-Day Accuracy %, 7d Mean Production, 30d Mean Production, 7d Std Dev. Initially misdiagnosed as a post-restart warm-up delay (entities had `restored: true` and a stale `last_changed` timestamp matching a recent reload) — turned out to be permanent, not transient.  
**Root cause:** The file had **two top-level `template:` keys**. PyYAML (and HA's loader) silently keeps only the **last** value for a duplicate mapping key — the entire first `template:` block was dropped from the loaded config on every reload, with no validation error since the YAML was syntactically valid. Casualties: `sensor.inverter_production_7d_mean` / `30d_mean` (defined in the dropped block), plus four `platform: statistics` sensors (`inverter_production_7d_stdev`, `house_load_24h_mean`, `house_load_7d_mean`, `solar_forecast_accuracy_7d`) that were **also** incorrectly nested inside that same dropped `template:` list using `platform:` keys — invalid under the `template:` integration schema (that syntax belongs to the legacy `sensor:` platform-list, used correctly elsewhere in the same file).  
**Downstream impact:** `sensor.solar_weather_correlation`'s 7-day trend inputs (`ratio_7d`, `stdev`, `cv`) all silently defaulted to neutral values (100/0/0) via Jinja `|float()` fallbacks — it could only ever reach `degraded` via the same-day `ratio_today` branch, never via sustained 7-day under-performance, for as long as this was broken. `house_load_24h_mean` being unavailable also fed directly into the P4 grid-charge shortfall calc (`inverter_p4_grid_charge_control`), defaulting load to 0 and making the shortfall estimate slightly optimistic. Unknown exact duration — file's changelog comments suggest the split happened across the 2026-06-14 P6 session and the 2026-06-18 daily-snapshot edit.  
**Fix:** Restructured into ONE `sensor:` list (6 `platform: statistics` sensors) and ONE `template:` list (5 derived template sensors) — no behavioural change, just makes the config load as originally written. Verified via `yaml.safe_load()` that all 11 sensors now parse into the correct top-level key.  
**Lesson:** A second `!include`'d file defining the same top-level key as an earlier one in the same package is fine (HA merges those at the package level) — but **within a single file**, a repeated top-level key is a silent data-loss bug, not a merge. `python3 -c "import yaml; yaml.safe_load(open(f))"` validates syntax but will NOT catch this — checking `len(d['template'])` / `len(d['sensor'])` against the expected sensor count would have caught it.  
**Deploy gotcha #1 (2026-06-23/24):** `platform: statistics` sensors (legacy `sensor:` syntax) are **not** in HA's hot-reloadable set (unlike `automation:`/`script:`/`template:`/`input_*:`) — they seed from recorder history at startup only, so a "Check Configuration" + partial reload left `7d_mean`/`30d_mean` stuck `unavailable` (with `restored: true` and a frozen `last_changed`) for over a day even though the fix was already on disk and validated. Needed a full HA restart to actually take effect.  
**Deploy gotcha #2 (2026-06-24, user-fixed):** after the restart, the corrected `inverter_production_7d_mean`/`30d_mean` came back registered as `_2` duplicates (e.g. `sensor.inverter_production_7d_mean_2`) instead of reclaiming their original `entity_id`. Cause: moving a `unique_id` between platform sections (legacy `sensor:` ↔ `template:`) while the entity registry still has a row for that `unique_id` tied to the old platform can make HA register it as a new entity rather than reclaiming the old `entity_id`. Fixed by removing the orphaned registry entries (Settings → Devices & Services → Entities → search, delete the stale non-`_2` rows) so the correct entities reclaimed their proper names.

---

### Issue 0b — ✅ RESOLVED 2026-06-24: `battery_runtime_status_card` showed "Battery charging – target unknown%"
**Priority:** P2 — wrong dashboard text, no functional impact  
**File:** `packages/power/battery_runtime.yaml`  
**Symptom:** Dashboard tile read "Battery charging – target unknown%" whenever the battery was charging.  
**Root cause:** The "charging" branch read `{{ charge_eta }}%`, where `charge_eta = states('sensor.markdown_ss_battery_charge_time_left')` — an entity that doesn't exist, so it always resolved to `unknown`. The correct value, `target_soc` (= `sensor.ss_battery_capacity`, the program-aware target SOC — e.g. reads 90% during the P4 window if that's what's configured), was already computed one line above and used correctly in the *other* branch of the same template — just never wired into this one. Classic copy-paste/wrong-variable bug.  
**Fix:** Changed to `{{ target_soc }}%`. Removed the now-dead `charge_eta` variable (its only consumer was this bug).

---

### Issue 1 — ✅ RESOLVED 2026-06-19: `battery_night_survival` stale BROKEN label
**Priority:** P1 — was believed unavailable  
**File:** `packages/power/energy_state.yaml`  
**Resolution:** Both dependency sensors ARE implemented in energy_state.yaml: `sensor.battery_energy_available` (SOC% − shutdown%) × 48,230 Wh and `sensor.average_night_consumption` (platform:statistics mean 24h on inverter_load_power, sampling_size removed). Bug label was stale — sensors implemented in Session A 2026-04-21 and sampling_size bug fixed subsequently. Sensor is operational.

---

### Issue 2 — ✅ RESOLVED 2026-04-21: `grid_charging_while_solar` + `grid_to_house_power` mis-classified grid import
**Priority:** P1 — Sensor misfired; live and daily grid→house sensors overcounted  
**File:** `packages/power/energy_state.yaml`, `packages/power/energy_core.yaml`  
**Root cause (2026-04-16 fix):** entity name errors fixed. Root cause (2026-04-21 fix): `grid_to_house_power` assigned ALL grid import to house instead of subtracting battery charge; `grid_charging_while_solar` fired on any `grid > 250` regardless of whether grid was actually charging the battery; `grid_used_by_house_today` returned raw `grid_energy_import_today` including battery charging kWh; `solar_to_battery_energy_today` and `grid_to_battery_energy_today` were missing (commented-out), making `solar_used_by_house_today` overcount and `house_power_losses_today` inflate by the battery charge amount.  
**Fix applied 2026-04-21:**  
- `grid_to_house_power` → `max(0, grid - grid_to_battery_power)` (subtracts battery charge component)  
- `grid_charging_while_solar` detection → `solar > 1000 and grid_to_battery_power > 200` (requires actual battery charging)  
- Added `sensor.solar_to_battery_energy_today` and `sensor.grid_to_battery_energy_today` using inverter-native today totals (restart-safe)  
- `grid_used_by_house_today` → `grid_energy_import_today - grid_to_battery_energy_today`  
- Notification for grid_charging_while_solar now includes solar/grid/load/SOC values

---

### Issue 3 — ✅ RESOLVED 2026-04-16: `prepaid_depletion_date` References Legacy Entity
**Priority:** P1 — Sensor always unavailable  
**File:** `packages/power/prepaid_strategy.yaml:140`  
**Root cause:** Referenced `sensor.prepaid_units_left` (removed entity) and `input_number.prepaid_units_left` (orphan helper).  
**Fix applied:** `sensor.prepaid_units_left` → `sensor.prepaid_units_left_safe` in depletion date template; `input_number.prepaid_units_left` removed from `prepaid_helpers.yaml`.

---

### Issue 4 — ✅ RESOLVED 2026-04-16: `prepaid_buy_decision_notify` Condition Never Matches
**Priority:** P1 — Buy notification automation never fires  
**File:** `packages/power/prepaid_strategy.yaml` (automation block)  
**Root cause:** Condition checked `trigger.to_state.state in ['buy_now','plan_topup','hold']` — `'hold'` is not a valid sensor state.  
**Fix applied:** Condition updated to `trigger.to_state.state in ['buy_now', 'buy_soon']` — fires only on actionable buy states.

---

### Issue 5 — ✅ RESOLVED 2026-04-16: Duplicate unique_id in `solar_core.yaml`
**Priority:** P2 — One of the two sensors silently ignored by HA  
**File:** `packages/power/solar_core.yaml`  
**Root cause:** Both `sensor.solar_surplus_available` and `binary_sensor.solar_surplus_available` shared `unique_id: solar_surplus_available`.  
**Fix applied:** Sensor unique_id changed to `solar_surplus_available_power`; binary_sensor retains `solar_surplus_available`. Both entities now register correctly.

---

### Issue 6 — ✅ RESOLVED 2026-04-16: `inverter_1_pv_voltage` Uses Wrong Entity in elif Branch
**Priority:** P2 — Falls through to wrong value when inv1_pv1_voltage is unavailable  
**File:** `packages/power/power_helpers.yaml` (contract incorrectly listed power_templates.yaml)  
**Root cause:** elif branch referenced `states('sensor.inverter_pv1_voltage')` — the combined cross-inverter sensor instead of the inv1-specific entity.  
**Fix applied:** `sensor.inverter_pv1_voltage` → `sensor.inverter_1_pv1_voltage` in the elif fallback branch.

---

### Issue 7 — ✅ RESOLVED 2026-08-21: `sensor.inverter_today_energy_import` removed (dead code, not fixed)
**Priority:** was P2 — Structural data quality issue
**File:** `packages/power/power_core.yaml`
**Root cause:** Slave inverter (inv2) doesn't reliably report grid import. Workaround multiplied inv1's value by 2 — wrong if inv2 was genuinely reporting zero, ≈2× overcounting if inv2 came back online.
**Resolution:** Not fixed with detection logic as originally proposed — instead confirmed and removed as dead code. Grepped the whole repo: zero consumers anywhere. This contract's own "Status" note claimed `energy_core.yaml → solar_used_by_house_today` still used it; re-verified live and that sensor actually reads `sensor.inverter_today_production` / `sensor.inverter_today_energy_export` / `sensor.solar_to_battery_energy_today` — never referenced `inverter_today_energy_import` at all. The block was deleted outright. The real authoritative daily grid-import figure is `sensor.grid_energy_import_today` — a **UI-defined `utility_meter` helper** (Settings → Helpers, not YAML) wrapping an `integration` sensor off inverter 1's grid power — already the sole source used by `energy_core.yaml`, `energy_state.yaml`, and `power_automations.yaml`.

**Addendum 2026-09-03:** the "zero consumers anywhere" grep was scoped to `packages/` (git-tracked) and missed one — the "Energy Balance" `custom:plotly-graph` card in the Debug dashboard (`.storage/lovelace.operations_debug`, gitignored, invisible to a repo grep) was still pointed at `sensor.inverter_today_energy_import`. Since the entity's backing YAML was gone but its `core.entity_registry` stub wasn't (HA doesn't auto-purge orphaned registry entries), the card silently rendered "Grid Import (undefinedkWh)" for two weeks — found and repointed to `sensor.grid_energy_import_today` during a dashboard-bug session (see PROJECT_STATE.md 2026-09-03 entry). Lesson for future "confirmed zero consumers" claims on any entity: also grep `.storage/lovelace*` dashboard files, not just `packages/`.

---

### Issue 8 — ✅ CONFIRMED 2026-08-21: `group.house_security_power_sensors` has a real member (not empty)
**Priority:** P3 — was ⚠️ Group defined but may have no member entities
**File:** `packages/power/power_templates.yaml`
**Status:** Confirmed via direct read: `group.house_security_power_sensors` has exactly one member,
`sensor.electric_fence_plug_power` — so `sensor.house_security_power` is NOT stuck at 0. The
"may still return 0" uncertainty from the 2026-06-19 pass is resolved.
**Remaining action (unchanged, downgraded to nice-to-have):** Only the electric fence is
smart-metered; NVR/IP cameras/alarm panel still aren't, so the sensor undercounts total security
load. Populate further only if that visibility is actually wanted — not a defect as-is.

---

### Issue 9 — ✅ RESOLVED 2026-06-19: Missing solar forecast helper entities added
**Priority:** P2 — `solar_forecast_update_inverter_mode_daily` automation uses undefined thresholds  
**File:** `packages/power/solar_helpers.yaml`  
**Resolution:** `input_number.low_solar_forecast_trigger` (default 10 kWh),
`input_number.high_solar_forecast_trigger` (default 25 kWh), and
`input_select.inverter_solar_mode_helper` (options: Low/Medium/High, default Medium) added to
`solar_helpers.yaml`. Watchman noise cleared. The `solar_forecast.yaml` inverter mode automation
remains gated off by `input_boolean.use_legacy_solar_scenes = off` (default) — helpers are defined
but the automation is dormant unless the legacy scenes gate is enabled.

---

### Issue 10 — ✅ RESOLVED 2026-06-19: Wrong Solcast entity name
**Priority:** P2 — Solar forecast sensors always unavailable  
**File:** `packages/power/solar_forecast.yaml`  
**Resolution:** `solar_forecast.yaml` now uses `sensor.solcast_pv_forecast_forecast_today` throughout
(verified at lines 37, 147, 174, 189, 203, 230, 243, 251, 277, 290). All references corrected.

---

### Issue 11 — ✅ RESOLVED 2026-06-18: `automations.yaml` wrong entity — moot (automations deleted)
**Priority:** P2 — Grid disconnect notifications silently broken  
**Resolution:** `automations.yaml` was fully cleaned out in the 2026-06-18 session (all 7 active
automations migrated or deleted — see PROJECT_STATE session log). `grid_status_monitoring` and
`inverter_pwer_monitoring` (which referenced `sensor.inverter_power`) were among the deleted
automations. The file now contains 0 active automations. This issue is moot.

---

### Issue 12 — ✅ RESOLVED 2026-04-21: `load_shedding_minutes_remaining` unique_id typo corrected
**Priority:** P3 — Functional but cannot be referenced by unique_id  
**File:** `packages/load_shedding/load_shedding_templates.yaml` (content migrated from `load_shedding.yaml`)  
**Resolution:** `unique_id` corrected from `load_hedding_inutes_emaining` to `load_shedding_minutes_remaining`
on 2026-04-21. Comment in file at line 117–118 confirms the correction. Entity now registered under
the correct unique_id.

---

### Issue 13 — ✅ RESOLVED 2026-06-19: `grid_risk.yaml` wrong entity corrected
**Priority:** P2 — grid_risk sensors degrade silently when reading wrong/missing entity  
**File:** `packages/power/grid_risk.yaml`  
**Resolution:** `grid_risk.yaml` now uses `sensor.inverter_load_power` (verified at line 79).
No references to `sensor.inverter_power` remain in the file.

---

### Issue 15 — ✅ RESOLVED 2026-04-16: `sensor.prepaid_total_spent`
**Priority:** P3 — Dashboard shows unavailable  
**Root cause:** Dashboard referenced `sensor.prepaid_total_spent` which doesn't exist. The correct entity is `input_number.prepaid_total_spent` (defined in prepaid_helpers.yaml).  
**Fix applied:** Two dashboard references in `lovelace.dashboard_operations` (Energy Spend + Spend traces in plotly-graph cards) updated to `input_number.prepaid_total_spent`.

---

### Issue 16 — ✅ RESOLVED 2026-05-27: Load groups wiped by pyscript at startup
**Priority:** P3 — Power templates that sum group states show unknown  
**File:** `pyscript/sync_power_groups.py`, `packages/power/power_templates.yaml`  
**Root cause:** `group.flexible_power_loads` and `group.critical_power_loads` are defined in YAML (power_templates.yaml) but pyscript wiped them to empty `[]` on every startup. YAML-defined members were correct; pyscript overwrote them. `group.known_power_loads` "unknown" state is expected — HA groups of numeric sensors always report "unknown" state, but `expand()` in templates still iterates members correctly.  
**Fix applied 2026-05-27:** Removed the two wipe lines from pyscript. pyscript now only maintains `group.real_power_loads` (auto-detected). YAML owns `flexible_power_loads` and `critical_power_loads` — members survive restarts.

---

### Issue 17 — ✅ RESOLVED 2026-08-21: `power_helpers.yaml` violates layering convention
**Priority:** was P3 — Maintenance clarity
**Root cause:** File contained both `group:` definitions (helpers layer role) and `template: sensor:` blocks (templates layer role). Violated the `*_helpers.yaml` → only helpers rule from CODING_STANDARDS.md.
**Resolution:** Moved the `group:` block (11 inverter comparison groups: `inverter_battery_soc_group`,
`inverter_battery_state`, `inverter_battery_temperature`, `inverter_grid_frequency`,
`inverter_load_frequency`, `inverter_output_frequency`, `inverter_dc_temperature`,
`inverter_ac_temperature`, `inverter_device_alarm`, `inverter_device_fault`, `inverter_device_state`)
and the `template: sensor:` block (~30 combined-inverter sensors — battery current/voltage/capacity,
grid/load/output L1 current/voltage, PV power/current/voltage per inverter — plus 1 throttled
`house_outdoor_power` trigger-sensor) into `power_templates.yaml`, merged into that file's existing
single `group:`/`template:` top-level keys rather than adding new ones (verified via YAML parse:
20 groups, 37 sensors, zero duplicate `unique_id`s — the exact bug class that caused BUG-P15 and
Issue 0 was checked for and avoided). `power_helpers.yaml` now contains only
`input_boolean`/`input_select`/`input_number`/`input_datetime`, matching the file-role convention.
No entity IDs or `unique_id`s changed — file-location move only.
**Fix (non-urgent):** Split into `power_groups.yaml` (group definitions) + merge templates into `power_templates.yaml`. Do not do this unless refactoring — splitting risks breaking references.

---

### Issue 18 — ✅ RESOLVED 2026-07-06: power critical/Telegram notifications silently failing + power warning-tier alerts had zero delivery
**Priority:** P1 — critical alerts (incl. prepaid-critical) were not reaching any phone
**Files:** `packages/notifications/notify_power_event.yaml`, `packages/alerts/alerts_power.yaml`

**Bug 1 — critical branch silently broken:** `notify_power_event.yaml`'s critical branch
still called `notify.send_message` with a nested `data: {push, channel, ttl, priority}`
block — the "extra keys not allowed @ data['data']" bug fixed everywhere else on
2026-07-01 (security/water/system/lighting), but power was missed. `continue_on_error: true`
swallowed the HTTP 400 silently. Real impact: `power_battery_soc_critical_alert`
(power_automations.yaml) and both prepaid-critical automations
(`prepaid_critical_night_protection_alert` in prepaid_core.yaml,
`prepaid_buy_decision_notify` in prepaid_strategy.yaml) had been failing to reach any phone
for critical severity. **Fix:** converted to the legacy per-device `notify.mobile_app_*`
pattern already proven in `notify_security_events.yaml`.

**Bug 2 — Telegram inline_keyboard also rejected:** discovered live while testing Bug 1's
fix — the Telegram mirror for critical severity called `notify.send_message` targeting
`notify.telegram_bot_5527` with `inline_keyboard` at top level of `data:`, the same
rejection SECURITY_CONTRACT.md's BUG-S61 already fixed for security, just never applied to
power. Confirmed firing live on both prepaid-critical automations via `ha core logs`. Mobile
push was unaffected (runs before this step); only the Telegram Acknowledge button/message
was silently missing. **Fix:** switched to `telegram_bot.send_message` directly.

**Bug 3 — `alert.power_alert` (STD_Alerts) zero delivery for warning tiers:** `notify.STD_Alerts`
has been broken since 2026-06-28 (see NOTIFICATIONS_CONTRACT.md §7). `alert.power_alert`'s
own entity_id anchor is `binary_sensor.power_grid_offline_alert_active` ONLY — so
`sensor.power_alert_context`'s warning-tier scenarios (evening/night risk while grid is
down but SOC still OK) never got a phone push at all, and battery-low-while-grid-up (a
distinct warning scenario the context sensor computes) could never even reach the alert
entity, since it isn't anchored on that binary sensor either (architectural gap, related to
the still-open "Entity Reference" note re: `power_alert_context.devices` — see historical
Issue tracking). Only the specific SOC-critical/low-solar combination had separate coverage
via `power_battery_soc_critical_alert`. **Fix:** new automation `Route Power Alert`
(`alerts_power.yaml`) triggers on grid-offline OR battery-low binary sensors going `on`, or
the context sensor reaching `critical`, and calls `script.notify_power_event` directly —
same pattern already proven for the temperature domain.

**Live incident during rollout (self-contained, fixed same session):** the first version of
`Route Power Alert` (and 12 sibling automations added for other domains — see
ALERTS_CONTRACT.md BUG-A10) used bare `to: "on"`/`to: "critical"` triggers with no
`from`/`not_from` guard. Reloading `template:` to activate them caused a wave of false
CRITICAL pushes — fixed same session with `from: "off"` / `not_from: ["unknown",
"unavailable"]` guards. Separately, the SAME reload also caused pre-existing
`prepaid_buy_decision_notify` and `prepaid_critical_night_protection_alert` to fire falsely
despite already having `not_from`/`not_to` guards — the real mechanism there is a
`template:` reload causing interdependent sensors to transiently read a default (e.g.
`| float(0)`) from an upstream sensor that hasn't recomputed yet, a valid-looking-but-wrong
value that `not_from` guards can't catch. **NOT fixed** (pre-existing, out of scope this
session) — would need an audit of both automations' upstream sensor chains for reload-safe
defaults. Operational takeaway: don't reload `template:` unless a `template:` sensor
actually changed.

---

### Issue 19 — ✅ RESOLVED 2026-07-09: prepaid alerts false-firing on HA restart/reload
(closes the "NOT fixed" gap left open by Issue 18 above)
**Priority:** P2 — false CRITICAL/warning pushes on every restart, not a real drop
**Files:** `packages/power/prepaid_core.yaml`, `packages/power/prepaid_strategy.yaml`

Same root cause identified but deferred in Issue 18: a `template:` reload (or full HA
restart) causes interdependent sensors to transiently read a default (e.g. `| float(0)`)
from an upstream sensor that hasn't recomputed/reconnected yet — a valid-looking-but-wrong
value that `not_from`/`not_to` unknown/unavailable guards can't catch, since it's never
literally `unknown`.

**Fix:** Added `for: "00:01:00"` to the numeric_state/state triggers of all 5 affected
automations (`prepaid_low_units_warning`, `prepaid_critical_units_alert`,
`prepaid_critical_night_protection_alert`, `prepaid_strategic_top_up_suggestion` in
prepaid_core.yaml; `prepaid_buy_decision_notify` in prepaid_strategy.yaml) — requiring the
bad-looking reading to persist briefly filters the transient default-value blip without
meaningfully delaying a real critical drop. Also added
`is_state('input_boolean.system_startup','off')` to each (see INFRA_CONTRACT.md) to
separately cover the ~2min HA-restart window itself (`sensor.grid_energy_import_total`/
solarman reconnecting), which the 1min `for:` alone doesn't bridge.

**Scope note:** this fix covers only these 5 known-affected automations, not the general
class — Issue 18's operational takeaway ("don't reload `template:` unless a `template:`
sensor actually changed") still applies elsewhere. Same fix session also closed
NETWORK_CONTRACT.md BUG-NET05 and SECURITY_CONTRACT.md BUG-S62 (same root cause, different
domains) — see PROJECT_STATE.md 2026-07-09c.

---

### Issue 20 — ✅ RESOLVED 2026-07-10: three log-review bugs (geyser dropped triggers, invalid state_class, unguarded state passthrough)
**Priority:** P3 — log noise + one real dropped-action risk, not observed as a live incident
**Files:** `packages/power/geyser_automations.yaml`, `packages/power/power_statistics.yaml`, `packages/power/power_templates.yaml`

Found during a general `ha core logs` review session (unrelated to any specific bug report).

**20a — `geyser_turn_on` `mode: single` dropped same-second trigger collisions.**
The automation defines several `trigger: time` entries sharing the exact same wall-clock
`at:` value, disambiguated only by `trigger.id` + a template condition on season/weekday
(`morning_winter_weekday` / `morning_winter_saturday` both at `04:00:00`, `morning_
standard_weekday` / `morning_standard_saturday` both at `04:30:00`) — plus, more
importantly, `midday` and `midday_force_check` both fire at `14:00:00` daily, but
`midday_force_check` runs genuinely different bypass logic (force the tank to heat even
when the solar gate hasn't cleared). With `mode: single`, when both same-time triggers
fire, whichever loses the race is dropped via "Already running" — observed live in
`ha core logs` at `04:00:00.398` on 2026-07-10. On a winter Saturday, or at 14:00 on any
day the force-check should fire, this could silently drop the geyser's intended turn-on.
**Fix:** changed to `mode: queued`, matching the existing precedent in the same file
(`geyser_period_energy_snapshot`, `geyser_daily_minimum_check`) for automations with
legitimately-overlapping triggers — nothing gets dropped, each trigger's branch still only
executes if its own condition matches.

**20b — `sensor.inverter_production_7d_mean`/`_30d_mean` had an invalid device_class/
state_class pairing.** Both declared `device_class: energy` with `state_class:
measurement` — HA's device class registry requires `total`/`total_increasing`/`None` for
`energy`, since these sensors are derived daily averages (kWh/day), not cumulative totals.
Recorder logged a WARNING on every state write. Confirmed via `.storage/energy` and the
lovelace dashboard search that neither sensor feeds the Energy dashboard (only used on a
custom mushroom-card), so no functional dependency on `device_class: energy`.
**Fix:** removed `device_class: energy` from both, keeping `state_class: measurement`
(the semantically correct pairing for an average) and `unit_of_measurement: kWh`.

**20c — `sensor.house_power` propagated `sensor.inverter_load_power`'s raw state,
including "unavailable," with no numeric guard.** `template.validators` logged an ERROR
("Received invalid sensor state: unavailable for entity sensor.house_power, expected a
number") whenever the solarman source briefly went `unavailable` (e.g. post-restart
reconnect). The sibling sensor immediately above it in the same file, `Battery SOC`,
already guards with `| float(0)`. **Fix:** added the same `| float(0)` guard to House
Power's state template.

### Issue 21 — ✅ FIXED 2026-07-13: BUG-PWR-GEYSER01 — geyser ran ~2h15m past scheduled
### hard-off, Tuya Cloud command silently dropped, no error surfaced anywhere
**Priority:** P1 — real live incident (not just log noise), safety/energy-waste impact
**Files:** `packages/power/geyser_automations.yaml`
**Reported by:** user, "geyser was still on by 11pm" Saturday 2026-07-11

**What happened.** `geyser_turn_off`'s winter evening hard-off branch fired exactly as
designed at **21:00:00** on 2026-07-11 (Saturday, winter, sports_night off — all
conditions correct) and issued `switch.turn_off` on `switch.geyser_heat_pump_switch`.
Confirmed directly from the recorder DB (`home-assistant_v2.db` events table — no
`home-assistant.log` was available for this window, current log rotated out): the
`switch.turn_off` service call is recorded at 21:00:00, and the automation entity's
`last_triggered` updated at the same moment. **The physical switch never responded.**
It stayed reported "on" through the 21:30 and 22:00 default-branch logbook checks
(`Geyser: on` both times), and its paired power sensor
(`sensor.geyser_heat_pump_power`) recorded **zero updates for ~3 hours** (18:56 →
22:10), frozen rather than marked `unavailable`. Around 22:10–22:40 the device
suddenly resumed reporting and climbed to ~1090W — a real reheat cycle, meaning it had
never actually stopped being able to run, it just wasn't listening to HA. The user
manually forced it off via the dashboard at **23:14:51**, which worked immediately
(switch state confirmed off 2 seconds later).

**Root cause.** Not an automation logic bug — `geyser_turn_off` behaved correctly.
`switch.geyser_heat_pump_switch` is on the **Tuya Cloud** integration (`platform:
tuya` — see INFRA_CONTRACT.md, whose `localtuya` attribution for all Tuya devices in
this house was also stale/wrong as of this same session; confirmed via
`.storage/core.entity_registry` that `localtuya` has zero registered entities). Being
a cloud-polled integration rather than local push, a Tuya API stall can leave HA's
cached entity state at its last-known value — including "on" — for hours, with no
`unavailable` transition to flag the failure, because the integration doesn't
proactively invalidate on a missed round-trip. The command was accepted by HA and
handed to the integration; it just never reached the device.

**Fix — `script.geyser_verified_turn_off`** (added to `geyser_automations.yaml`,
E5 2026-07-13). All 10 `switch.turn_off` call sites in the file (AM battery
protection, morning hard-off ×2 (normal + extended), midday hard-off, evening
hard-off ×4 (winter/standard × normal/sports), orchestrator emergency off, manual-run
completion) now route through this script instead of calling `switch.turn_off`
directly: issue the command → wait up to 5 min for confirmed `off` → if not, retry
once → wait up to 5 min again → if still on, log a warning and fire a **critical**
`notify_power_event` naming the likely cause and telling the user to check the Tuya
app / physical switch directly. Timeouts are fixed (not helper-configurable) — no
tuning need identified. **Known cosmetic limitation, accepted as a tradeoff:** each
branch's own "Turned OFF" logbook/notify still fires immediately after the script
returns regardless of outcome (it always meant "command issued," not "confirmed" —
that didn't change); on a failure the critical alert fires first and is the
authoritative signal, so this is not considered worth touching every branch's
messaging to suppress.

**UPDATE 2026-07-13, same day — turn-on scope reversed at user's request.** Originally
scoped out on the reasoning above (turn-on self-heals via midday-forced-minimum/20:00-
check/evening-early-late fallbacks re-attempting later the same day). That reasoning
holds for midday and evening, but **not for the morning window** — there is no later
same-day fallback for a dropped morning turn-on; the result is cold showers with zero
automated recovery until the next scheduled window hours later. User flagged this
directly ("add to turn on because if miss morning window then cold for showers") after
a same-day, unrelated cold-geyser report (see Issue 22) prompted the question. Added
`script.geyser_verified_turn_on`, an exact mirror of `geyser_verified_turn_off` (same
5-min-wait/retry/5-min-wait/critical-alert shape). All 7 `switch.turn_on` call sites
(morning, midday solar-gated, midday forced minimum, evening early, evening standard,
manual-run start, 20:00 daily-minimum-check forced run) now route through it — E7 in
the file's own History block. Deployed live: YAML validated, `ha core check` passed,
Automations + Scripts reloaded via Supervisor API, confirmed `script.geyser_verified_turn_on`
live via REST API with correct `mode: queued` / `max: 5` attributes.

### Issue 22 — ✅ FIXED 2026-07-13: BUG-PWR-GEYSER02 — evening maid-day threshold boost
### was Thursday-only, should be Mon+Thu like every other maid-day check in this file
**Priority:** P2 — real logic bug, but not what caused the specific incident that surfaced it
**Files:** `packages/power/geyser_automations.yaml`, `packages/power/power_state.yaml`
**Reported by:** user, "geyser was at low temp at 8pm... thought we fixed this... turns on
earlier on monday/thursday night after maid has been here" (2026-07-13, Monday)

**What the user reported.** Cold geyser Monday evening, manually turned on, with an
expectation (from a prior session) that maid days — Monday **and** Thursday — get earlier
evening heating to cover the extra hot-water demand.

**Investigated via recorder DB** (same method as BUG-PWR-GEYSER01, since the current
`home-assistant.log` doesn't cover arbitrary history): the user's manual `switch.turn_on`
actually fired at **18:07:43**, not 8pm — corroborated by the physical timer photo they
sent, showing its own clock at 18:13. Today's (2026-07-13, Monday) midday run was strong —
5.04 kWh delta, tank confirmed at temperature at 15:00 midday hard-off. The tank simply
cooled during the ~3h standby gap before the already-scheduled 18:30 standard evening
fallback — the user's manual toggle landed about 20 minutes ahead of what the automation
was already going to do on its own. **This specific incident was not caused by a bug** —
normal winter standby loss, automation was on schedule.

**But investigating it surfaced a real, separate bug matching the user's stated
expectation.** Branch 3 (`geyser_turn_on`, evening early start) boosts the
midday-adequacy threshold on high-usage days so a maid day's extra draw doesn't get
misread as "midday did enough" — but the condition checked `now().weekday() == 3`
(Thursday only). Everywhere else in this same file "maid day" is defined as
`now().weekday() in [0, 3]` (Monday **and** Thursday — see the morning-extension logic,
Branch 1). The Thursday-only version was inconsistent with the file's own established
definition, and matches exactly what the user described expecting. Duplicated in three
places in `geyser_automations.yaml` (Branch 3's condition + its logbook message + its
notify message) and once more in `power_state.yaml`'s `sensor.geyser_daily_status`
`midday_adequacy` attribute (dashboard-facing status text). **Fix:** all four spots
changed to `now().weekday() in [0, 3]`; user-facing text changed from "Thursday
high-usage day" to "maid day high-usage". Did not rename the underlying helper
(`input_number.geyser_thursday_high_usage_extra_kwh`) to avoid touching any dashboard
entity-id bindings — only its `name:` friendly-name label was corrected (now "Geyser
Maid-Day High-Usage Extra Energy") with a comment explaining the intentional entity-id/
label mismatch.

**Note:** with today's actual midday delta (5.04 kWh) even the corrected, boosted
threshold (3.0 + 1.5 = 4.5 kWh) was cleared — confirmed live post-fix via
`sensor.geyser_daily_status.midday_adequacy`, which now reads `Adequate (5.04 / 4.5 kWh)
— early start 17:00 [maid day, high-usage]`. So this bug would not have changed
tonight's outcome even if it had been in place all along; it will matter on a future
Monday where midday solar is more marginal (delta lands between 3.0 and 4.5 kWh).

Deployed live: YAML syntax validated, `ha core check` passed, Automations + Template
Entities + Helpers reloaded via the Supervisor API; confirmed post-reload via the REST
API that both the helper's friendly name and the sensor's live `midday_adequacy` text
reflect the fix.

---

### Issue 23 — ✅ FIXED 2026-07-17: BUG-PWR-BATTERY01 — `float(0)` fallback made an
`unavailable` battery sensor read as "0% — always below threshold"
**File:** `packages/alerts/alerts_power.yaml`
**Priority:** P1 — guaranteed false CRITICAL push on any Solarman hiccup or reload
*(2026-09-25 note: the sensor this issue names, `sensor.inverter_1_battery`, was later replaced by the published aggregate `sensor.inverter_battery_soc` — see Issue 37. The `has_value()` guard now wraps the aggregate.)*
**Reported by:** user, got a "[GRID] Power Alert — Power Event → Battery Low · unavailable%
Duration: 0 min" push right after a "Reload Helpers"

**Root cause:** `Power Battery Low Alert Active` compared
`states('sensor.inverter_1_battery') | float(0) < input_number.inverter_battery_soc_warning_trigger`.
When `sensor.inverter_1_battery` goes `unavailable` (Solarman reconnect, or a brief blip during
any template/automation/helper reload), `float(0)` silently substitutes **0%** — which is always
below the 30% warning threshold, so the binary sensor read `on` regardless of the battery's real
state. The push message showed the literal state text "unavailable%" (from the raw string
interpolation) while the numeric comparison driving the alert used the phantom 0% — confirmed
live: `sensor.inverter_1_battery` was genuinely `unavailable` at the time, `float(0)` made the
comparison `True`.

**Fix:** added a `has_value('sensor.inverter_1_battery')` guard before the numeric comparison —
same pattern as the BUG-NET01/02 availability fixes in NETWORK_CONTRACT.md. An unavailable sensor
no longer contributes a phantom reading either way.

**Deployed live:** `template.reload` via Supervisor API; verified post-reload with the sensor
still genuinely `unavailable` — `binary_sensor.power_battery_low_alert_active` correctly read
`off` instead of the previous false `on`.

---

### Issue 24 — NEW FEATURE 2026-07-17: `load_control.yaml` disabled-too-long reminder alert
**File:** `packages/power/load_control.yaml`
**Reported by:** user — root-caused a missed geyser midday alert to `load_control_geyser_enabled`
being manually left `off` 09:32→14:55 (~5.3h) with zero proactive alerting; the only signal for
that whole window was the existing `load_control_geyser_turn_off_on_disable` information-tier
"just disabled" push, and the first thing to actually catch it was the geyser package's own
15:00 midday-close check — by which point the tank had been cold most of the day and the user
had already manually re-enabled it and started a run by hand.

**Root cause (design gap, not a bug):** none of the three `load_control_*_enabled` toggles had
any check for "has this been off a long time" — disabling auto-control is treated as a quiet,
intentional action (info severity, once, at disable time) with no re-escalation while it stays
off. Geyser's own 15:00/20:00 checks are schedule-shaped and specific to "tank not at
temperature" — they don't generalize to pool or borehole, and for geyser they're reactive
(they catch the symptom at a fixed checkpoint, not the cause as soon as it's been off too long).

**Fix — new shared helper + automation, both in `load_control.yaml`:**
- `input_number.load_control_disabled_alert_hours` — shared threshold across all three devices,
  dashboard-tunable, min 1 / max 6 / step 0.5, default **2.5h**.
- `automation.load_control_disabled_too_long_alert` (entity_id auto-generated from alias:
  `automation.load_control_disabled_too_long_reminder`) — three `state` triggers, one per
  `load_control_*_enabled` toggle, each firing once the toggle has been continuously `off` for
  the templated threshold duration (`for: hours: "{{ states('input_number....') | float(2.5) }}"`).
  Single-shot per off-streak — re-enabling and disabling again resets it, it does not repeat.
  Delivers via `script.notify_power_event` directly (same pattern as the three existing
  `load_control_*_turn_off_on_disable` automations in this file — not routed through the
  `packages/alerts/` pipeline). Severity: **geyser → critical, pool → warning, borehole →
  critical** (geyser/borehole treated as safety-relevant — hot water and water-supply lockout;
  pool stays at the same tier as its "just disabled" notice).

Applied retroactively to the incident that prompted this: with the 2.5h default, today's 09:32
disable would have pushed a warning/critical around 12:02 — nearly 3h before the old 15:00
checkpoint, and before the user's own manual intervention at ~12:55.

**Dashboard (`.storage/lovelace.dashboard_operations`, not git-tracked):**
- Added `input_number.load_control_disabled_alert_hours` to the existing shared "Appliance
  Controls" entities card on the Power view (`power-details`) — the card that already lists all
  three `load_control_*_enabled` toggles together, as opposed to duplicating it into each
  device's own per-device card on the separate "Appliance Control" view (`appliance-control`).
- Same session, separate but adjacent dashboard cleanup on the `appliance-control` view: folded
  the long tails of per-device tuning sliders (15 geyser entities from Midday Surplus Threshold
  down; 9 pool entities from Pool Minimum Run Minutes down) into a closed-by-default
  `custom:fold-entity-row` section titled "Detailed Thresholds & Timing" in each of the "Geyser
  Controls" / "Pool Controls" cards — reduces scroll length and stops sliders being accidentally
  dragged while scrolling on mobile. Borehole's card has no slider entities, left untouched.
- Also fixed a display bug found while reviewing the geyser view: the "🌡️ Temperature" markdown
  tile's template only branched on `binary_sensor.geyser_at_temperature` (on/off), so it showed
  "⏳ Heating · 0 W" any time the tank wasn't at temperature — including when the switch was off
  and the geyser was idle outside an active window (not actually heating). Added a third branch
  checking `switch.geyser_heat_pump_switch` so idle-off now reads "💤 Not at temperature · idle
  (switch off)" instead of falsely claiming active heating.
- All three `.storage/lovelace.dashboard_operations` edits backed up before writing
  (timestamped `.bak.*` files alongside the live one — not git-tracked, `.storage` is gitignored,
  see file listing if ever needed).

**Deployed live:** `packages/power/load_control.yaml` change confirmed via `check_config` (valid)
before commit; automation confirmed present and `on` (`automation.load_control_disabled_too_long_reminder`,
never yet triggered) via Supervisor API post-restart. `.storage/lovelace.dashboard_operations`
edits require the same full HA restart per CODING_STANDARDS.md (not git-tracked) — restart
completed same session, confirmed Core API back online afterward.

**Note on attribution:** like the concurrent-session note elsewhere in this file's OPEN TODO
entries, this `load_control.yaml` change landed inside another session's commit (`88433c8d`,
titled about presence/lighting fixes) via what appears to be a shared `git add .`-style backup
sweep rather than its own commit — content is correct and unaffected, just not reflected in that
commit's message. Flagging here so the git history isn't confusing later.

### Issue 25 — ✅ FIXED 2026-07-27: BUG-PWR-GEYSER03 — morning turn-on silently skipped (colliding duplicate triggers)
**File:** `packages/power/geyser_automations.yaml` (`geyser_turn_on` + new `geyser_morning_backstop`),
`packages/power/power_state.yaml` (`sensor.geyser_daily_status` attributes),
`.storage/lovelace.dashboard_operations` (Temperature tile).
**Reported by:** user — "geyser wasn't turned on this morning, no alert, cold by ~6am."

**Investigation (recorder DB, `home-assistant_v2.db`):** Monday 2026-07-27, winter. Geyser was off
from 21:00 the previous night. Logbook shows the morning automation ran at 04:00 but hit its
**default** branch (`No turn-on at 04:00. Orchestrator: normal`), not Branch 1 — despite every
Branch 1 condition being satisfied at 04:00 (season `winter`, Monday, switch `off`, orchestrator
`normal`, `load_control_geyser_enabled` `on`). Switch first went ON at **06:16 (manual)**, giving
only 1.67 kWh by the 08:00 hard-off. Midday then ran normally (5.63 kWh, reached temp 14:21).

**Root cause — two time triggers at the identical second.** `geyser_turn_on` had `morning_winter_weekday`
**and** `morning_winter_saturday` both `at: "04:00:00"` (and the same for 04:30). On any given day
only one branch clause can match; the design relied on BOTH coincident triggers being delivered so
the non-matching one falls harmlessly to `default`. HA does not guarantee both simultaneous
point-triggers fire — comparing the recorder across 07-20…07-24 shows two runs at 04:00 every
weekday (one "Turned ON", one "No turn-on"); on 07-27 **only one** fired, and it was the Saturday
trigger (→ default, no-op). The weekday run that would have turned it on never happened. The
verified-turn-on retry (BUG-PWR-GEYSER01) cannot help — it only retries the switch *command*, and
only if a branch calls it; here no branch ran. No alert because the morning window's only failure
check is the 08:00 "< 0.5 kWh & not at temp" snapshot, suppressed by the 1.67 kWh manual rescue.

**Fix 1 (dedupe triggers):** collapsed the four Mon–Sat morning triggers to two — `morning_winter_monsat`
(04:00) and `morning_standard_monsat` (04:30) — and changed Branch 1's condition to `dow <= 5`
(is_mon_sat), mirroring the turn-off side. One trigger per time slot ⇒ the matching branch is the
only run ⇒ deterministic. Sunday triggers unchanged.

**Fix 1b (self-heal backstop):** new `automation.geyser_morning_backstop` (entity_id
`automation.geyser_morning_backstop_self_heal_missed_turn_on`). Fires ~15 min after each possible
start (04:15/04:45/05:15/05:45); if inside the season/day-aware morning window with the switch
still off, not at temp, gating OK and not loadshedding_critical, it turns the geyser on via the
verified wrapper and raises a **warning**. No-op on normal days (switch already on by then). This
would have caught 07-27 at 04:15.

**Fix 2 (dashboard — "Today's Cycles" stale prior-day data):** `geyser_energy_at_morning_end` /
`_at_midday_end` are only written at the 08:00/15:00 window closes and were never reset at midnight,
so from 00:00→08:00 the card showed *yesterday's* midday/evening kWh against a freshly-reset
`energy_day` meter. (a) Added a midnight reset of both input_numbers to the existing 00:01 block in
`geyser_reached_temp_tracker`; (b) made `sensor.geyser_daily_status`'s `morning_kwh`/`midday_kwh`/
`evening_kwh` attributes time-aware (live from the meter while a window is open, snapshot after it
closes) so no bucket ever displays a stale prior-day figure. Verified live post-reload: morning
1.67 / midday 5.63 / evening 0.0.

**Fix 3 (Temperature tile wording — `.storage`, needs restart):** the Issue-24 tile said "Not at
temperature · idle (switch off)" whenever the switch was off — misleading, since `geyser_at_temperature`
is only *defined* while the switch is on (power < 50W AND switch on; there is no real thermometer).
Added a branch: switch off but `geyser_reached_temp_today` on ⇒ "🔥 Hot · reached temp earlier today
(switch off)"; otherwise "💤 Not heated yet · idle (switch off)". Backed up before editing
(`.bak.20260727_154658`); requires full HA restart per CODING_STANDARDS (not yet applied at time of
writing).

**Deployed:** `ha core check` passed; automations + template entities reloaded via Supervisor API
(HTTP 200), backstop confirmed `on`. `.storage` tile change staged pending restart. Related prior
context: Issue 20 (2026-07-10) also touched "geyser dropped triggers" — this is the structural fix
for the duplicate-trigger class of that problem.

### Issue 26 — ✅ MITIGATED 2026-08-04: BUG-INFRA-TUYA01 — 4 false "turn-on failed" critical
### alerts overnight while the geyser was actually on and heating; Tuya feedback channel, not command
**Priority:** P1 — 4 false critical alerts, root cause is upstream of this file (see INFRA_CONTRACT.md)
**Files:** `packages/power/geyser_automations.yaml` (E8), `packages/core/tuya_health.yaml` (new)
**Reported by:** user, 4 critical push notifications 04:10–~06:50 SAST 2026-08-04 saying the
geyser turn-on failed and it was NOT heating, while the Tuya app showed it on and drawing power

**What happened.** Not a bug in this file — `geyser_turn_on`, the morning backstop, and
`script.geyser_verified_turn_on` (BUG-PWR-GEYSER01) all behaved exactly as designed.
The root cause is upstream: the Tuya integration's MQTT state-feedback channel died at
02:25:03 SAST (uncaught exception on reconnect, Tuya cloud `API_QPS_LIMIT_OR_DEGRADE`)
and froze `switch.geyser_heat_pump_switch`'s HA-visible state at `off`, while
`switch.turn_on` commands kept reaching the physical device fine over the separate REST
path. Every morning attempt (04:00 window + 04:15/04:45/05:15/05:45 backstop) genuinely
turned the geyser on; `geyser_verified_turn_on` just could never see the confirming
state change, so it retried, timed out, and raised a false critical alert each time.
Full incident writeup, root cause, and recorder-DB evidence: **INFRA_CONTRACT.md
BUG-INFRA-TUYA01.**

**Fix (E8, same day).** `geyser_verified_turn_on`/`_off`'s final-failure branches now
check the new `sensor.tuya_cloud_health` (`packages/core/tuya_health.yaml`) before
declaring a genuine fault. If feedback is already known delayed/stale at that point,
the alert downgrades from **critical to warning** and is reworded to say the command
likely succeeded and HA just can't confirm it — instead of accusing a dropped command,
which is what a stale-feedback failure otherwise looks identical to on the surface.
`tuya_health.yaml` also adds a standalone watchdog (`sensor.tuya_last_activity_age` /
`sensor.tuya_cloud_health`, 4h+ trigger) that auto-reloads the Tuya config entry and
verifies recovery, with a manual "🔄 Retry Reload" notification button as a fallback —
so this class of failure is now caught and usually self-healed within minutes of going
stale, rather than only surfacing hours later as a misleading geyser alert.

**Deployed:** YAML validated, `check_config` passed, `template`/`automation`/`script`
domains reloaded via Supervisor API, all new entities confirmed live
(`sensor.tuya_cloud_health` = `healthy`, `automation.tuya_cloud_state_feedback_stale` =
`on`, etc.).

**E9 follow-up (2026-08-05) — closed the "warned but nothing happened" gap.** The very
next morning showed E8's remaining weakness live: a turn-off correctly detected stale
feedback and sent the reworded warning at 08:10, but the actual fix didn't happen until
the separate `tuya_cloud_stale_alert` watchdog reached its own 4h trigger 36 minutes
later at 08:46 — a real gap where the user had a warning but no way to act on it (the
alert routes through `script.notify_power_event`, which has no `actions`/button field
at all, unlike `script.notify_system_event`). Fix: `geyser_verified_turn_on`/`_off`'s
stale-feedback branches now call `script.tuya_reload_and_verify` directly instead of
just alerting — self-heals immediately rather than waiting on the scheduled watchdog.
The shared script's own notification (info on success, warning + "🔄 Retry Reload" on
failure) is now the only message for the event; the branches no longer send a separate
`notify_power_event` in the stale case. Deployed: YAML validated, `check_config`
passed, `script` domain reloaded, confirmed live.

**E10 follow-up (2026-08-06) — reload can't fix an expired token, and E9's
assumption was silently wrong for a full morning.** User: geyser never turned on
2026-08-06, despite a Tuya reauth the night before. Live investigation (Supervisor
API history/logbook, not re-derived from docs) found `sensor.tuya_cloud_health`
stale twice overnight — the second window (~02:57–06:57 SAST) covered the entire
morning turn-on sequence (5 attempts: 04:00 + 04:15/04:45/05:15/05:45 backstop).
Every attempt hit E9's stale branch and silently reloaded instead of alerting —
each "✅ reload succeeded" was a false positive (a config-entry reload can't fix a
genuinely expired OAuth token, only a real reauth can), confirmed via
`sensor.geyser_heat_pump_power` staying flat 0.0W throughout. **Zero critical
alerts reached the user across 5 real failures.** User discovered and fixed it
themselves with a manual run + Tuya QR reauth at ~08:07 SAST (matches the Tuya
config entry's `modified_at` exactly — the "reauth last night" the user believed
they'd done evidently didn't take effect on the HA side).

**Fix:** `geyser_verified_turn_on`/`_off` (`geyser_automations.yaml`) now baseline
`sensor.inverter_load_power` (Solarman-sourced, no Tuya dependency) before issuing
the command, and cross-check real evidence — the geyser's own power sensor if
available, else a >700W house-load jump/drop — before trusting a stale-feedback
"probably fine" verdict. Only real evidence suppresses the alert; otherwise it now
sends the critical alert (reworded to suggest re-authenticating) and still reloads.
Threshold verified against 3 real ramp-up curves — geyser crosses 700W within
1.5–4.5 min every time, well inside the ~10-min check point. Deployed live:
`check_config` valid, `script` domain reloaded.

**E11 (2026-08-06/07) — found the real cause via UI script traces: an uncaught
exception, not a gap in E10's logic.** The midday attempts flagged above
(11:00/11:30/12:00/14:00 SAST, ~6.4kW PV) all completed in under 1 second with
zero alert — too fast for E10's retry logic to have run at all. Pulled actual
script traces (no REST endpoint for this — used a throwaway Python venv +
`websocket-client` against `ws://supervisor/core/websocket`, `trace/list` +
`trace/get`) and found `switch.turn_on` was throwing an **uncaught exception**,
`network error:(-9999999) sign invalid`, on the very first action — crashing
the whole script instantly, before E10's retry/evidence/alert logic ever ran.
Confirmed 4 such silent crashes over 2 days (3 turn-on, 1 turn-off the evening
before). **Fix:** added `continue_on_error: true` to all 4
`switch.turn_on`/`switch.turn_off` calls (initial + retry, both scripts) — a
hard API error now flows into the same alert path as a normal no-op failure.
Deployed live: `check_config` valid, `script` domain reloaded.

**Scope is house-wide, confirmed via user-supplied HA Logs screenshot — not a
geyser-script issue.** "sign invalid" has been occurring since **2026-08-05
04:00:00, 34+ hours**, and also hits `automation.pool_pump_solar_control`
(`switch.pool_pump_switch`, 14 occurrences) — a completely different Tuya
device and automation. This is a Tuya Cloud command-signing fault at the
integration level, not a design gap in these geyser scripts specifically.
`pool_pump_solar_control` has not yet been given the same `continue_on_error`
fix — flagged for follow-up.

**Positive data point:** the evening of 2026-08-06 ran with zero errors — on
by 16:18 SAST, at-temp by 19:06 SAST, off cleanly at 22:00 SAST, 4.46 kWh
delivered — confirming the fault is intermittent, not a permanent break.

**Still open:** root cause of "sign invalid" itself — untested candidates are
host clock/NTP drift against Tuya's signing tolerance, or the auto-reload
watchdog's own reload frequency corrupting signing state (possibly tied to the
user's recalled, still-unlocated "6 second reload" mechanism).
`continue_on_error` restores visibility only; it doesn't fix the underlying
cause. See INFRA_CONTRACT.md BUG-INFRA-TUYA01 (E10/E11) for full detail.

**E12 (2026-08-09) — both root-cause candidates checked and ruled out;
`pool_pump_solar_control` given the same `continue_on_error` treatment as
geyser.** Supervisor's `/host/info` confirms `dt_synchronized: true,
use_ntp: true` — host clock is NTP-synced, ruling out drift. The only
scheduled Tuya reload (`tuya_cloud_stale_alert`) only fires after 4h+ of
stale feedback, nowhere near a "6 second" cadence, ruling out our own
reload frequency as self-inflicted. Root cause is therefore most likely
upstream in HA core's bundled `tuya` integration itself (this house runs
the built-in integration, not a custom component, confirmed via
`custom_components/` — only `localtuya` lives there, unused). HA core
2026.8.1 is available (installed: 2026.8.0); not confirmed whether it
touches Tuya signing. **Fix applied:** `continue_on_error: true` added to
all 7 `switch.turn_on`/`switch.turn_off` call sites in
`pool_pump_solar_control` (`power_automations.yaml`) — same scope as the
geyser fix (stops a silent script crash from swallowing the alert), not a
full verified-turn-on rebuild, since the automation has no separate
verification script to extend evidence-checking into. Deployed live:
`check_config` valid, `automation` domain reloaded, confirmed
`automation.pool_pump_solar_aware_daily_control` state `on` post-reload.
Full writeup: INFRA_CONTRACT.md BUG-INFRA-TUYA01 (E12).

### Issue 27 — ✅ FIXED 2026-08-12: BUG-PWR-ORCHSOC01 — `orchestrator_target_soc_by_sunset`
### reset to 90 on every HA Core restart, silently overriding the user's 100 setting
**Priority:** P2 — not a false alert, but quietly degraded the P4 grid-topup target back to
90% after most restarts, requiring the user to keep noticing and manually resetting it to 100
**Files:** `packages/power/power_helpers.yaml`
**Reported by:** user, "why do I keep having to reset target SOC to 100 as keeps defaulting
back to 90?" 2026-08-12

**What happened.** Initially investigated as a possible regression of the Program 4 SOC test
(Issue tracked in PROJECT_STATE.md "REVIEW 2026-08-11") — but `number.inverter_1/2_program_4_soc`
were confirmed rock-solid at 100 the whole time (recorder DB checked back to 2026-08-04
16:09:37 SAST, the original test change: zero drift, every restart re-polls 100 live from the
inverter via Solarman). The real culprit was a different, similarly-named entity:
`input_number.orchestrator_target_soc_by_sunset` (feeds the 14:00–16:30 P4 grid-topup
evaluator, power_automations.yaml ~L1195–1520 — actively used, not "future use" as this doc
previously said at §8). Its recorder history showed it flipping to 90 at almost the exact
timestamp of every HA Core restart, even after being manually set to 100 hours earlier —
in one case reverting the same evening it was set (08-10 19:27 → 100, 08-10 20:57 restart →
90). Root cause: the entity was defined in YAML with `initial: 90` — a well-known HA
`input_number` gotcha where `initial:` is re-applied on every restart/reload, overriding
whatever value was last set, instead of restoring it via the normal restore-state mechanism.
No automation in this repo ever writes to this entity (grepped — read-only everywhere it's
referenced), so the only two things that ever touched it were the user (manually, via
dashboard slider) and this restart-reset behaviour.

**Fix:** removed the `initial: 90` line from `power_helpers.yaml` entirely — with no
`initial:`, HA's normal `RestoreEntity` behaviour takes over and the helper now restores its
actual last value across restarts, like every other helper in this file that doesn't set
`initial:`.

**Deployed:** `check_config` valid on the YAML edit. `input_number.reload` ("Reload Helpers")
was tried first per CODING_STANDARDS.md's normal reload table, but tested ineffective live —
verified with a control entity (`orchestrator_pre_shed_soc_threshold`) whose `last_updated`
also didn't move across two separate reload calls, confirming the reload service wasn't
picking up the package-included YAML at all, not just this one entity. Fell back to a full
HA Core restart (confirmed with user first) — confirmed live afterward: entity attribute
`initial` now reads `null` (was `90.0`), state restored to `100` (its real last value) instead
of resetting to 90. `number.inverter_1/2_program_4_soc` re-checked post-restart, unaffected,
still 100.

**Still open / worth a follow-up sweep:** no other `input_number` in this package was audited
for the same `initial:` pattern — only this one was fixed since it's the one with confirmed
symptoms. If another helper is ever reported "reverting" after a restart, check for `initial:`
in its YAML definition first.

### Issue 28 — ⏳ MITIGATED, MONITORING 2026-08-12: BUG-PWR-FORECASTBIAS01 — Solcast
### forecast systematically over-predicts actual solar by ~38% on average, feeding several
### undamped planning sensors
**Priority:** P2 — not a false alert, but degrades planning accuracy across P4 charge-by-
sunset, prepaid top-up timing, and the grid-outage resilience estimate
**Files:** `packages/power/energy_state.yaml`, `packages/power/prepaid_strategy.yaml`,
Solcast integration config (`select.solcast_pv_forecast_use_forecast_field`)
**Reported by:** user, "seems far too high as was over 4kw today when bad weather" — noted
while reviewing why `orchestrator_target_soc_by_sunset` planning felt unreliable, then
separately: "should we not be combining Solcast with weather forecast... I thought we
already were?"

**Quantified the bias.** Pulled 91 days of paired morning-forecast vs actual-daily-total
data from the recorder DB (`sensor.solcast_pv_forecast_forecast_today` sampled ~06:00-08:00
SAST vs the day's final `sensor.inverter_today_production`), spanning mid-May through
2026-08-12, all seasons in range:
- Mean ratio (actual ÷ forecast): **62%**. Median: 64%.
- Only **1 of 91 days** landed "close" (85-115% of forecast).
- **79 of 91 days (87%)** came in under 70% of forecast.
- **Zero days** where actual exceeded forecast — one-directional, not noise around a
  correct mean.

Today (2026-08-12) specifically: forecast 40.5 kWh, actual ~12.3 kWh (30% ratio) — one of
the worst days in the sample, but not an outlier in *direction*, only in degree. Peak PV
power did briefly hit 8,533 W (11:33 SAST, a ~20s cloud-edge spike) against Solcast's
8,521 W peak-power forecast — a near-exact hit on instantaneous peak while the day's energy
*total* missed by 70%, because the clear break didn't sustain. This is what the user saw as
"over 4kW despite bad weather" on a live dashboard/app — several such brief 4-5kW pokes
happened through the day (11:22, 11:24, 12:30) between long stretches of 150-3000W.

**This is not weather-forecast fusion — there isn't any, despite the name.**
`sensor.solar_weather_correlation` sounds like it combines Solcast with a live weather
signal, but it's purely retrospective: it classifies how much actual production has
*already* undershot Solcast (today's ratio + 7d mean + coefficient of variation), with no
`weather.openweathermap` cloud-cover/condition input at all. On a day that's overcast from
sunrise, nothing here can say "expect a bad day" before enough same-day production data has
accumulated (`ratio_today` only engages after 10am, and the `degraded`/`poor` thresholds
need hour ≥ 12-14 to fire off same-day data alone). A genuine prospective fusion — e.g.
derating the morning forecast using OWM's cloud-cover % or condition string before sunrise —
does not exist in this repo. Flagged, not built this session (needs its own scoped design:
which OWM attribute, what threshold, applied where).

**Fix applied — two complementary layers, since the P4 evaluator's existing `ratio_today`
correction (§7, `inverter_p4_grid_charge_control` E5-3, "Forecast ratio adjustment", added
2026-07-01) only protects that one automation:**

1. **`select.solcast_pv_forecast_use_forecast_field`** switched from `estimate` (P50) to
   `estimate10` (Solcast's own conservative/10th-percentile estimate) — live-tested:
   `sensor.solcast_pv_forecast_forecast_today` dropped from 37.8 kWh to 26.1 kWh immediately
   on switching (~31% reduction) for the same underlying weather data. This is an
   integration-level change, so it derates every consumer of the raw Solcast entities at
   the source, not just the two sensors below.
2. **`sensor.house_energy_resilience_hours`** (`energy_state.yaml`) and
   **`sensor.prepaid_topup_strategy`** (`prepaid_strategy.yaml`) — the two decision sensors
   found reading the raw, undamped `forecast_remaining_today` directly (a real safety-signal
   and a real money-decision respectively) — now scale it by the same live `ratio_today`
   (`sensor.solar_vs_forecast_ratio_today`) correction the P4 evaluator already uses,
   neutral (×1) before 10am via that sensor's own guard. Deployed live: `check_config`
   valid, `template` domain reloaded, both sensors confirmed picking up the new logic
   (`last_updated` moved on reload). Effect wasn't visible in tonight's numbers since
   `forecast_remaining_today` was already 0 (post-sunset) at deploy time — first real test
   is tomorrow's daylight hours.

**Not touched:** `sensor.solar_vs_forecast_ratio` (energy_helpers.yaml, legacy duplicate
without the 10am guard) — informational only, no decision consumer found.

**Monitoring plan:** watch `estimate10` vs actual over the next several days — if it still
runs meaningfully high, the persistence/magnitude of the original bias (consistent across 3
months and every season sampled) points to a Solcast site-calibration issue (array
capacity/tilt/azimuth/shading as configured in the Solcast rooftop site) rather than
something a percentile-field switch alone fixes. See PROJECT_STATE.md for the open review
item.

**Site-calibration check (2026-08-21):** pulled the live Solcast site config
(`solcast_solar/solcast-sites.json`, "Home Biesie", resource `a900-21df-4d5b-a523`) and
found it miscalibrated against the install docs: capacity 10.2 kW AC / 10.8 kW DC,
**azimuth 41°**, tilt 26°, loss_factor 0.9. Azimuth 41° didn't match the documented
north-facing roof; tilt had no documented source at all; capacity_dc didn't account for a
known broken panel. Also relevant: the property had trees felled ~mid-August 2026,
improving actual irradiance/shading from that point — not reflected in Solcast's site
config at all (no shading model), and it complicates reading `estimate10`-vs-actual trend
data across the felling date as one continuous baseline.

**✅ APPLIED 2026-08-21** (site geometry lives on the Solcast Rooftop portal, solcast.com
— not this repo; confirmed live via the portal's Site Summary panel): azimuth 41°→**0°**
(true north — matches the 2021 install/test report's "north facing" description);
capacity_dc 10.8kW→**9.89kW** (24 panels − 1 broken = 23 × 430W nameplate, see
PROJECT_STATE.md Hardware Summary "Solar PV Array" for the full panel/inverter/battery
spec); tilt 26°→**18.4°** (no pitch documented in the install PDFs; user phone-measured
with the iOS Measure app's Level tool — two readings didn't mirror cleanly, -5°/-18° —
then matched against PVWatts' standard roof-pitch conversion table and confirmed 4/12
pitch = 18.4°). AC capacity (10.2kW) left unchanged — no evidence it was wrong.

**Monitoring plan (user decision 2026-08-21): keep `estimate10` as-is for now, watch
whether the geometry corrections alone move the actual-vs-forecast ratio before deciding
whether to revert the percentile field.** Re-run the same 91-day-style
actual-vs-forecast comparison (`sensor.solcast_pv_forecast_forecast_today` vs. day-final
`sensor.inverter_today_production`) after ~1-2 weeks of data on the corrected geometry —
long enough to see the new bias direction/magnitude, but exclude pre-2026-08-21 days from
that comparison since they're on the old (wrong) site config. Also keep excluding
pre-tree-felling days (~before 2026-08-15) per the earlier note, so the comparison isn't
mixing three different physical baselines (pre-felling+old-geometry,
post-felling+old-geometry, post-felling+corrected-geometry) into one ratio.

### Issue 29 — ✅ FIXED 2026-08-14: BUG-PWR-DOCDRIFT01 — stale entity reference in
Entity Reference table

Found during the entity/data health sweep for `private_docs/POWER_SYSTEM_AUDIT_2026.md`
(a 2-year power/solar/battery/prepaid audit — see that doc for full context, not synced
publicly). Section 6's Entity Reference table listed `sensor.prepaid_solar_savings_monthly`
as the "solar value monthly" sensor. That entity returns 404 — it does not exist. The real
entity is `sensor.solar_savings_this_month` (`unique_id: solar_offset_this_month`, defined
in `prepaid_strategy.yaml`, confirmed live). No functional bug — the real sensor works
fine, only the doc pointed at the wrong name. Fixed directly in Section 6.

Swept ~40 other core power/solar/battery/prepaid/orchestrator entities in the same pass —
everything else returned real values, no other stale references or `unknown`/`unavailable`
states found.

### Issue 30 — ✅ FIXED 2026-08-18: BUG-PWR-DOCDRIFT02 — per-inverter battery SOC
entity names wrong in Section 3's register map

Found while verifying a user claim about per-inverter battery SOC asymmetry (tree-felling
monitoring, `private_docs/POWER_SYSTEM_AUDIT_2026.md` §3.5). Section 3's Inverter Register
Map listed `sensor.inverter_1_battery_soc` / `sensor.inverter_2_battery_soc` — both 404, do
not exist. The real entities are `sensor.inverter_1_battery` / `sensor.inverter_2_battery`
(no `_soc` suffix), confirmed live (both reading 82% at check time, identical minute-by-
minute all day — no side-to-side asymmetry found in the data, contrary to what prompted the
check; may refer to something this granularity doesn't capture, e.g. per-string or
per-physical-battery-unit, not per-inverter). No functional bug — fixed directly in
Section 3.

### Issue 31 — ✅ FIXED 2026-08-29: BUG-PWR-GEYSER04 — Saturday used the weekday morning schedule, tank cold by a 10am shower
**Files:** `packages/power/geyser_automations.yaml` (`geyser_turn_on`, `geyser_turn_off`,
`geyser_morning_backstop`, `geyser_period_energy_snapshot`), `packages/power/power_state.yaml`
(`sensor.geyser_control_status`, `sensor.geyser_daily_status`), `packages/power/power_helpers.yaml`.
**Reported by:** user — "geyser was cold when showered at 10 [Sat 29 Aug]."

**Investigation (live Supervisor API, `sensor.season` = winter, day = Saturday):** history for
`switch.geyser_heat_pump_switch` / `binary_sensor.geyser_at_temperature` showed the geyser turned
on 04:15 (`geyser_morning_backstop` self-healed a missed 04:00 trigger — 15 min late, not the root
cause), reached temperature 05:46, then was hard-turned-off at **08:00** by `geyser_turn_off`
Branch 1 — the winter weekday morning hard-off. Since the tank was already at temperature (not
"still heating"), the still-heating extension never engaged. Nothing runs again until the
solar-gated 11:00 midday window. Two hours of unmanaged cooling later, the 10am shower was cold.

**Root cause:** the morning window's day-of-week bucketing used `is_mon_sat` (`dow <= 5`) /
`is_sunday` (`dow == 6`) — Saturday shared the *weekday* start/end times (04:00 on / 08:00 winter
off), identical to a Tuesday, even though dedicated `geyser_morning_start_weekend` /
`geyser_morning_end_weekend` helpers already existed and were wired only to Sunday. Confirmed as
an inconsistency, not intent: the midday forced-minimum branch in the same file already treats
Saturday as weekend (`now().weekday() >= 5`) for its 90-minute extended runtime — only the morning
window logic missed that.

**Fix 1 (weekday bucket → Mon–Fri, weekend bucket → Sat–Sun):** replaced `is_mon_sat`/`is_sunday`
with `is_weekday` (`dow <= 4`) / `is_weekend` (`dow >= 5`) everywhere a day-of-week check gates the
geyser morning window: `geyser_turn_on` Branch 1 (and its 4 trigger ids, renamed
`morning_{winter,standard}_{weekday,weekend}`), `geyser_turn_off` Branch 1 (trigger ids renamed
`morning_end_{standard,winter}_{weekday,weekend}`, weekend clock times changed — see Fix 2),
`geyser_morning_backstop`'s window-bounds check, the orchestrator emergency-off morning-window
check, and the two duplicate copies of the window-bounds formula in `power_state.yaml`
(`sensor.geyser_control_status` and `sensor.geyser_daily_status`'s `morning_kwh`). Saturday and
Sunday now both get the weekend start time (05:00 winter / 05:30 non-winter — unchanged from the
old Sunday-only values).

**Fix 2 (weekend hard-off pushed later, user request):** requested so the window stays open
through a ~10am weekend shower *even once the tank is already at temperature*, rather than relying
on the still-heating-only extension logic (which wouldn't have helped here — the tank *was* at
temp at 08:00). `geyser_morning_end_weekend` raised from 8.5h to 9.5h (09:30 non-winter). For
winter, the requested delta (09:30 → 10:30, i.e. 1h) doesn't match the existing 30min
`geyser_winter_start_offset` used everywhere else, so added a new, weekend-end-only
`geyser_weekend_end_winter_offset` helper (60min default) instead of overloading that one's
meaning. Weekend winter hard-off: **10:30** (was 09:00). Weekday times unchanged
(07:30 non-winter / 08:00 winter).

**Fix 3 (energy-snapshot timing, found during the fix — not user-reported):**
`geyser_period_energy_snapshot` captured `geyser_energy_at_morning_end` at a fixed 08:00/08:30
regardless of day. With the weekend hard-off now at 09:30/10:30, leaving this fixed would snapshot
morning energy *while the geyser was still running* on weekends, understating true morning energy
and correspondingly inflating the midday delta used by Branch 3's evening-early-start gate — could
silently suppress a needed evening top-up on a poor-solar weekend. Made this automation
weekday/weekend + season aware too, firing at the same four times as the real hard-off triggers.

**Deployed:** `check_config` via Supervisor API returned `valid`. Reload Helpers, Reload
Automations, and Reload Template Entities all done via Supervisor API (200s, no errors). Live
verification: `geyser_weekend_end_winter_offset` created correctly (60min); `automation.geyser_
turn_on_morning_midday_evening`, `..._turn_off_am_protection_evening_sports_night`, `..._morning_
backstop_self_heal_missed_turn_on`, and `..._period_energy_snapshot_morning_midday` all reloaded
and confirmed `on`. **Caveat found live:** Reload Helpers updates a YAML `input_number`'s min/max/
step/name but does **not** reset its current value to a changed `initial` for an already-existing
entity (confirmed: `geyser_morning_end_weekend`'s min/max picked up 7.0/10.5 immediately, but its
value stayed at the old 9.0 until an explicit `input_number.set_value` call) — pushed it to 9.5
manually post-reload. Anyone changing an existing `input_number`'s `initial` in this codebase
should expect the same and set the live value explicitly, not assume Reload Helpers alone applies
it.

### Issue 32 — ✅ FIXED 2026-09-25 (found 2026-08-29): `sensor.geyser_control_status`'s hardcoded midday window (12:00–15:00) predates the 11:00 midday trigger
**File:** `packages/power/power_state.yaml` (`sensor.geyser_control_status`, `in_midday` variable).
**Found by:** live spot-check while verifying the BUG-PWR-GEYSER04 fix above (unrelated to it —
noted here rather than folded into that entry, per the "record deferred findings" rule).

At the time of checking (11:41 SAST), `switch.geyser_heat_pump_switch` was genuinely `on` (the
midday solar branch had fired at 11:00 — added 2026-06-21, see "Earlier opportunistic midday
trigger" note above), but `sensor.geyser_control_status` read **"Outside active windows"** instead
of "Running — midday solar". Root cause: this sensor's `in_midday` template is hardcoded
`12 <= now_h < 15`, never updated when the real `geyser_turn_on` midday window gained its earlier
11:00 trigger. Any midday run between 11:00–12:00 shows as "Outside active windows" on the
dashboard. **Fixed 2026-09-25:** `in_midday` changed to `11 <= now_h < 15` in `power_state.yaml`
(`sensor.geyser_control_status`) to match `geyser_turn_on`'s actual trigger list; template reloaded.

---

### Issue 33 — ✅ FIXED 2026-09-08: BUG-PWR-FORCECHARGE02 — Force Charge never restored `energy_pattern`

**Files:** `packages/power/power_automations.yaml` (`script.force_charge_batteries`, `script.force_charge_restore`).
**Found by:** user asked for a live end-to-end test of Force Charge (added 2026-06-18 — never
actually invoked in this house's history until this session). First live run confirmed exactly
the failure mode the user recalled ("battled last time"): `force_charge_batteries` step 3 sets
**Battery First** on both inverters, but the snapshot (step 1) and `force_charge_restore` never
captured or restored `select.inverter_1/2_energy_pattern` — only the P1–P6 charging selects and
SOC numbers. After a full force-charge cycle (target = current SOC, so it round-tripped in
seconds), both inverters were left stuck on Battery First indefinitely, with correction
dependent entirely on `automation.inverter_energy_pattern_control` happening to overwrite it
later on its own, unrelated logic (not guaranteed — e.g. it holds Battery First deliberately at
night or under `conserve`/`loadshedding` orchestrator states).
**Fix:** `force_charge_batteries`'s snapshot JSON now includes `"pattern": states('select.
inverter_1_energy_pattern')`; `force_charge_restore` restores it on INV1 (with a `.get()`
fallback to current state for any pre-fix snapshot missing the key) before the existing
`force_inverter_sync` call propagates it to INV2. Live-tested twice 2026-09-08 (`script.reload`,
`check_config` clean) — second run confirmed `energy_pattern` correctly back to "Load First" on
both inverters within seconds of restore completing.

### Issue 34 — ✅ FIXED (multi-stage watchdog) 2026-09-08/09: BUG-PWR-FORCECHARGE03 — SOC number writes can silently fail to land on hardware, then self-correct back to the stale value minutes later, poisoning the next snapshot

**Files:** `packages/power/power_automations.yaml` (`script.force_charge_restore`,
`automation.force_charge_restore_verify` [new], `automation.inverter_sync_check` [extended],
and by extension anything else that writes `number.inverter_1/2_program_N_soc` — e.g.
`inverter_p4_grid_charge_control` or `force_charge_batteries` itself, not directly fixed here).
**Found by:** the same live test session as Issue 33 above, via a full before/after diff of all
12 P1–P6 charging+SOC values across both inverters plus `/api/logbook` and `/api/history/period`
timeline reconstruction (not caught by simpler methods — the drifted entities showed the
*correct* restored value for minutes before silently reverting).

**Confirmed sequence, TWO separate incidents in one test session (recorder-verified):**
1. Test 1 (target = current SOC): `force_charge_restore` correctly wrote
   `number.inverter_1_program_2_soc` back to its true baseline (30) at 13:02:06 SAST. Held
   correctly for 3m41s, then at 13:05:47 — with **no automation, script, or user action
   running** (confirmed via logbook: the only event in that window was this session's own
   `script.reload`, which does not write entity values) — silently reverted to **82** (the
   stale value from the *original* test-1 override, before it was ever restored). Test 2's own
   snapshot then captured 82 as if it were the true baseline, permanently losing the real value
   until this session's manual diff caught and corrected it.
2. **A second, independent instance in the same session, initially missed:** Test 2's restore
   correctly wrote `number.inverter_1/2_program_4_soc` back to 100 and `_program_5_soc` back to
   60 on **both inverters** at 13:07:2x–13:07:49. This session's manual verification diff ran at
   ~13:10 and reported these as correct (only P2 was flagged). But at 13:14:12–13:15:32 —
   **7–8 minutes after the correct restore, ~4 minutes after the verification diff itself** —
   all four entities (P4+P5, both inverters) silently reverted to **83** (the target value from
   the override, before restore). This went completely undetected — no automation covered SOC
   numbers at all (see below) — until the next day (2026-09-09) while live-testing the fix for
   incident 1 above, discovered via a fresh baseline capture and `/api/history/period` lookback.
   **P4/P5 were live at the wrong SOC target for 18+ hours** before being caught. Corrected live
   2026-09-09.

**Root cause (assessed, not proven at the register level):** the Solarman `number` write
(`number.set_value`) applies optimistically to the HA entity state on command; nothing in this
config subsequently confirms the physical inverter register actually accepted it. Any
subsequent Solarman poll of that register then overwrites HA's optimistic value with whatever
the hardware actually holds — visibly, minutes after the "successful" write. Consistent with
(though not proof of) the same underlying "Sunsynk drops rapid register writes" quirk already
documented for `force_charge_restore`'s 2s inter-write spacing — just manifesting as a
*delayed* correction rather than an immediate rejection. **The delay is not a fixed constant** —
3m41s for incident 1, ~7–8 minutes for incident 2, both within the same test session — which is
why the fix below checks repeatedly across a window rather than once after a fixed wait.

**Why existing safeguards didn't catch it:** `automation.inverter_sync_check`
(`input_boolean.inverter_sync_status`) already waited 90s after a change before comparing
INV1 vs INV2 — itself evidence the system's original design already knew these writes are not
instantaneous — but it only compared `energy_pattern` and the 6 **charging selects**, never the
6 **SOC numbers** (now fixed, see below). This exact class of drift had zero coverage from any
existing automation, on any package, until this session's manual diffs caught it — and even a
manual diff isn't reliable against it, since incident 2 above shows a diff taken minutes too
early gives a false "all clear". It plausibly affects `inverter_p4_grid_charge_control`'s and
`inverter_energy_pattern_control`'s own SOC writes too, not just Force Charge — not confirmed,
but nothing distinguishes Force Charge's write path from theirs, and neither automation's own
writes get any verification pass from this fix (out of scope — see "Not covered" below).

**Live impact / correction:** `number.inverter_1/2_program_2_soc` corrected to 30 on
2026-09-08 13:13 SAST; `number.inverter_1/2_program_4_soc` corrected to 100 and
`number.inverter_1/2_program_5_soc` corrected to 60 on 2026-09-09 07:23 SAST, both confirmed
holding across multiple subsequent checks. No other P1–P6 fields were affected in either
incident.

**Fix (deployed 2026-09-08/09, per user direction):** new `automation.force_charge_restore_verify`
triggers when `force_charge_restore` finishes and re-checks all 13 restored INV1 fields at 3
checkpoints spread across `input_number.force_charge_verify_window_minutes` (default 20 min →
checkpoints at ~4/10/20 min, chosen to safely straddle both the 3m41s and ~7-8min delays actually
observed). At each checkpoint, any field that drifted from the saved snapshot gets **only that
specific field reapplied** (not a full snapshot rewrite — per user direction: "found in past
writing smaller changes to inverter_1 as opposed to full program works better"), waits 15s,
re-checks, and re-syncs INV2 if anything changed. Only the **final** checkpoint sends a critical
alert (naming the exact entity/expected/actual) if a reapplied value still won't hold — earlier
checkpoints silently self-heal so a transient drift caught early doesn't page anyone.
Separately, `automation.inverter_sync_check` now also compares the 6 SOC numbers between INV1
and INV2 (previously only charging selects + pattern), for general-purpose INV1↔INV2 drift
coverage independent of Force Charge — though note this alone still can't catch this specific
failure mode, since INV1 and INV2 end up matching each other, just both wrong; only
`force_charge_restore_verify`'s comparison against the saved snapshot catches that.
Config-validated (`check_config` clean) and reloaded live both times (`input_number.reload`,
`automation.reload`) — no restart required.

**Live-tested end-to-end 2026-09-09.** A real silent-hardware-revert can't be triggered on
demand, so after running a genuine 3rd force-charge cycle (verify window temporarily lowered to
5 min for a fast test), a synthetic mismatch was injected manually right after restore
(`number.inverter_1_program_3_soc` set to 77, true value 60) to exercise the watchdog's
detect/reapply/resync path under controlled conditions. Confirmed via recorder + logbook
timestamps: checkpoint 1 fired exactly on schedule (60s after trigger — the 20% mark), detected
the mismatch, reapplied only that one field, rechecked 15s later, confirmed corrected, and
re-synced INV2 (INV2's P3 SOC updated within 2s of the sync call). No false alert fired
(checkpoint 1 isn't the final checkpoint). `inverter_sync_check`'s SOC-number extension also
correctly triggered off the same change. Verify window reset to the 20 min production default
afterward; a final full 26-value diff against a clean baseline came back exactly matching. The
final-checkpoint alert branch was not live-fired (would require a persistent failure that
survives a reapply, which isn't safely reproducible on demand without repeatedly fighting a live
register write) — verified by code review only, using the same comparison logic already proven
correct in the reapply path above, just gated by `is_final`.

**Not covered by this fix (acknowledged scope limit):** `inverter_p4_grid_charge_control` and
`inverter_energy_pattern_control` write these same registers during their own normal operation
and get no verification pass at all — if they suffer the same silent-write-drop, it's currently
undetected. Extending verification to their writes too, if this pattern recurs, is a candidate
follow-up but wasn't part of this session's scope.

### Issue 35 — ✅ FIXED 2026-09-15: BUG-PWR-GEYSER05 — "poor midday" critical alert fired despite good solar; geyser had already reached temperature and was reheating from normal hot-water use
**Files:** `packages/power/geyser_automations.yaml` (`geyser_reached_temp_tracker`,
`geyser_period_energy_snapshot`), `packages/power/power_helpers.yaml` (new
`geyser_midday_reached_temp_today` helper).
**Reported by:** user — "why was there a bad run at lunch today when was good solar."

**Investigation (recorder DB, `home-assistant_v2.db`, 2026-09-15, season = spring):**
`switch.geyser_heat_pump_switch` turned on at 12:00 (Branch 2, solar-gated — SOC 100%, sunny).
`binary_sensor.geyser_at_temperature` → `on` at 13:08, a 68-minute heat-up — fast, proving solar
was ample. Tank stayed hot and mostly idle until 14:53, when it dropped back to `off` (a normal
reheat from hot-water use, not a solar problem — PV power stayed strong, 661W–2232W, through this
whole window). At 15:00 the midday hard-off (`geyser_turn_off` Branch 2, which — unlike the
morning window — has no "still heating → extend" exception) cut power 7 minutes into that reheat.
`geyser_period_energy_snapshot`'s midday branch then computed `midday_delta` = 1.35 kWh against
the 3.0 kWh `geyser_adequate_daily_energy_by_midday` threshold, saw `at_temp_now == False`, and
fired a **critical** "🔴 poor midday, forcing 60-min run" alert blaming the solar window — even
though the geyser had already reached full temperature earlier that same window. The forced
60-min top-up itself re-reached temperature in 7 minutes at 15:12, confirming solar/energy was
never the constraint.

**Root cause:** `midday_delta` (net kWh since morning-end) and `at_temp_now` (state at the instant
of the 15:00 check) can't distinguish "solar was inadequate all window" from "tank reached temp
fine mid-window, then hot-water use dropped it again right before the fixed cutoff." Both produce
the same low-delta/not-at-temp-now signature, but only the first is actually a solar problem — the
second is expected daily cycling. The existing `reached_temp_sticky` flag
(`input_boolean.geyser_reached_temp_today`) couldn't fix this either: it's day-wide (also set by a
morning-only reach) and was already rejected for a similar reason as the *condition* itself back
in the 2026-06-20 fix (see the "REAL-TIME check" comment at that call site) — using it here would
just reintroduce the opposite failure mode (masking a genuinely cold tank because of an unrelated
morning reach).

**Fix:** added a window-scoped signal instead of reusing the day-wide one. New
`input_boolean.geyser_midday_reached_temp_today` (`power_helpers.yaml`), set by
`geyser_reached_temp_tracker` only when a reach-temp event happens inside the midday window itself
(`condition: time`, `after: "11:00:00"`, `before: "15:00:00"`), reset at 00:01 alongside its
day-wide sibling. `geyser_period_energy_snapshot`'s midday branch now branches on it:
- **`midday_reached_temp` true** (this incident's case) → severity downgraded to `information`,
  title/message rewritten to state plainly that solar was fine and this is a post-heat reheat from
  usage ("Geyser — midday reheat after good solar, topping up"). The 60-min top-up still fires
  (harmless, keeps hot water available for evening) — only the diagnosis changes, not the safety
  behavior.
- **`midday_reached_temp` false** (never got hot all window) → unchanged: `critical` "🔴 poor
  midday" alert, same forced 60-min run. This is the genuine-shortfall case the 2026-06-20 fix was
  built for and still needs the loud alert.
Both branches share the same forced-run condition/action blocks via YAML anchors
(`&safety_net_run_conditions` / `&safety_net_run_actions`) to avoid duplicating the manual-run
trigger logic. Also added `heat_up_minutes` (reusing existing `input_number.
geyser_last_heat_up_minutes`, already captured by `geyser_heat_up_duration_capture`) to both the
logbook line and the reheat-case notification for at-a-glance context on how fast the midday
run actually was.

**Deployed:** `check_config` via Supervisor API returned `valid`. Reload Helpers
(`input_boolean`, `input_number`) and Reload Automations done via Supervisor API — all returned
`[]` (no errors). Live verification: `input_boolean.geyser_midday_reached_temp_today` exists
(state `off`, correct — resets at midnight, today's midday window already closed before this
fix landed); `automation.geyser_track_at_temperature_daily_reset` and `..._period_energy_
snapshot_morning_midday` both reloaded and confirmed `on`. Next midday window this fires in
(tomorrow, or any day the geyser reaches temperature between 11:00-15:00) will exercise the new
branch live.

---

### Issue 36 — ✅ FIXED 2026-09-22: BUG-PWR-GEYSER06 — Issue 35's own fix silently regressed: a mid-window HA restart wiped the new flag via `initial:`, plus a YAML-anchor bug mislabeled the logbook line regardless
**Files:** `packages/power/power_helpers.yaml` (`geyser_midday_reached_temp_today`),
`packages/power/geyser_automations.yaml` (`geyser_period_energy_snapshot` midday branch).
**Reported by:** user — got a "bad midday geyser run" alert, suspected (correctly) it was just
normal hot-water use draining the tank again, not poor solar.

**Investigation (live Supervisor API — states/history/logbook, 2026-09-22):** Geyser turned on
11:00 (Branch 2, solar-gated), `binary_sensor.geyser_at_temperature` → `on` at 12:16 (76-min
heat-up — solar was fine), correctly set `input_boolean.geyser_midday_reached_temp_today` → `on`
at that moment (confirmed via `/api/history/period`). Tank then dropped back to `off` at 14:51
from normal hot-water use — a routine reheat, exactly Issue 35's "expected daily cycling" case.
But `/api/history/period` on `geyser_midday_reached_temp_today` itself showed it flip `on`→`off`
again at **14:56**, four minutes before the 15:00 check — at the same millisecond several
unrelated entities re-asserted their existing state (a restart signature), almost certainly the
pending HA Core restart from that morning's separate gas-logging session (PROJECT_STATE.md TODO:
"Dashboard change requires a full HA restart — not yet restarted as of this entry"). At 15:00,
`geyser_period_energy_snapshot` read `midday_reached_temp` as `false` and fired the **critical**
"🔴 poor midday" alert — Issue 35's exact failure mode, reproduced through a different path than
the one Issue 35 fixed.

**Root cause 1 — restart wipe:** `geyser_midday_reached_temp_today` was defined with `initial:
false` (power_helpers.yaml). In HA, `initial:` on an `input_boolean` forces a hard reset to that
value on **every Core restart**, bypassing normal state restore — unlike its day-wide sibling
`geyser_reached_temp_today`, which has no `initial:` and correctly restored `on` through the same
restart (confirmed side-by-side in the same history query: `geyser_reached_temp_today` kept its
value at 14:56, `geyser_midday_reached_temp_today` didn't). The flag was only ever meant to reset
at 00:01 via `geyser_reached_temp_tracker`'s own `midnight_reset` branch — `initial:` was an
unintended second reset path that fires on any restart, mid-window or not.

**Root cause 2 (independent, latent since Issue 35) — anchor-shared logbook message:** Issue 35's
fix shared the forced-60-min-run actions between both branches via
`&safety_net_run_actions`/`*safety_net_run_actions` — but that anchor also bundled a hardcoded
`logbook.log` line ("reheat after a good midday...") inside it, reused verbatim by the "poor
midday, never reached temp" branch too. So even without root cause 1, the internal logbook record
always claimed "reheat after a good midday" regardless of which branch actually fired — harmless
to the pushed notification (each branch's `notify_power_event` title/message were correct and
separate) but misleading for anyone reading the logbook/trace to diagnose an incident, including
this one.

**Fix:** (1) Removed `initial: false` from `geyser_midday_reached_temp_today` — matches
`geyser_reached_temp_today`'s pattern; the automation's 00:01 reset remains the only intended
reset. (2) Split the shared anchor: `&safety_net_run_actions` now holds only the mechanical
actions (set duration, turn on `geyser_manual_run_active`); each branch logs its own
`logbook.log` in a separate `if: *safety_net_run_conditions` block outside the anchor, gated on
the same conditions so it still only logs when the run actually starts.

**Deployed:** `check_config` via Supervisor API returned `valid`. Reload Automations and Reload
Helpers (`input_boolean`) via Supervisor API both returned `[]` (no errors). Confirmed
`geyser_midday_reached_temp_today`'s current runtime value (`off`, today's window already closed)
was undisturbed by the helper-config reload — the `initial:` removal only changes behavior on the
*next* restart, not retroactively. No restart required for either fix.

**Correction (2026-09-23):** the "from normal hot-water use" framing above (and in Issue 35) is
overstated. Re-checked `sensor.geyser_heat_pump_power` around the 14:51-14:56 window — the power
curve is a genuine, sustained ~8-min compressor spin-up (165→135→841→991→1090→1090→1322 W, same
shape as a confirmed-real run), so the reheat itself was real, not a restart-induced sensor
artifact. But *why* the tank cooled enough to trigger it is not actually verifiable: this circuit
has no flow/usage sensor, so a tap draw and standing thermal loss produce an identical signature.
Treat "hot-water use" in this doc and in Issue 35 as the automation's own (unverified) canned
wording, not a confirmed cause. `geyser_automations.yaml` E11 (2026-09-23) softened the live
notify/logbook messages to say "cooled and reheated, cause unconfirmed" instead.


### Issue 37 — ✅ FIXED 2026-09-25: `alerts_power.yaml` (and `grid_risk.yaml`) read the per-inverter SOC sensor instead of the published aggregate (SYSTEM_CONTRACT IV-04)
**Files:** `packages/alerts/alerts_power.yaml`, `packages/power/grid_risk.yaml`
`Power Battery Low Alert Active`, the `Power Alert Context` trigger list + state, its `devices`
attribute and the notification message all read `sensor.inverter_1_battery` (slave-only, per
inverter) instead of `sensor.inverter_battery_soc` (`power_core.yaml`, average of both inverters
with single-inverter fallback). It would silently have monitored the wrong battery bank had the
master/slave role assignment ever changed. `grid_risk.yaml`'s `grid_risk_severity` had the same
read (not previously listed). **Fixed:** all live references now use `sensor.inverter_battery_soc`
(the `has_value()` guard from Issue 23 is kept, now on the aggregate); a commented-out legacy block
in `alerts_power.yaml` was left untouched. `check_config` valid, template reload clean,
`sensor.power_alert_context`/`sensor.grid_risk_severity` verified `normal` live.
`alerts_summary.yaml`/`alerts_system_health.yaml` still watch `sensor.inverter_1_battery`
deliberately — those are per-device availability monitors, not SOC decisions.

### Issue 38 — ✅ AUDITED 2026-09-25: repo-wide `initial:` reset-on-restart sweep (CODING_STANDARDS Rule 5b) + shadowed solar helpers
**Files:** `power_helpers.yaml`, `prepaid_helpers.yaml`, `solar_helpers.yaml` (this domain); full
cross-domain list in PROJECT_STATE.md's 2026-09-25 entry.
All 278 legacy-YAML helpers carrying `initial:` were classified (static walk of every package,
`automations.yaml`, `scripts.yaml`, `scenes.yaml`, pyscript for writers, plus live value vs `initial:`
and recorder before/after values across the last 8 restarts). **Removed `initial:` (state carried
across days / written by automations):** `energy_saving_mode`, `force_charge_active`,
`force_charge_target_soc`, `geyser_morning_extend_override`, `geyser_morning_extended_today`,
`inverter_programme_auto_enabled`, `geyser_last_heat_up_minutes` (recorder proved it reset
170→0 on a real restart), `prepaid_drift_at_last_realign`. **Kept `initial:`** on genuine settings —
all thresholds/targets/tariffs, `orchestrator_enabled`, `load_control_airfryer_enabled`, the
`simulator_*` overrides (pyscript `energy_simulator.py`), and the 48 kWh SOC thresholds
(`apply_48kwh_thresholds.py` was a one-shot; the YAML values already equal the live ones).
Helper reload confirmed no live value changed.
**Separate finding (not fixed, harmless):** `input_number.high_solar_forecast_trigger`,
`input_number.low_solar_forecast_trigger` and `input_select.inverter_solar_mode_helper` are
**shadowed by older UI-created helpers** with the same entity_id (unique_ids
`high_solar_forecast_helper`, `low_solar_forecast_helper`, `inverter_scene_state_helper`). The
`solar_helpers.yaml` definitions therefore exist only as orphan `_2` entities
(`..._trigger_2`, `inverter_solar_mode_helper_2`); nothing references them. Every automation reads
the UI helpers (live: 35 / 28 kWh, "High Solar"), so `initial: 25 / 10 / Medium` in that file is
dead config and misleading. Cleanup (delete the 3 YAML blocks + orphan registry entries) is
optional and unscheduled.

### Issue 39 — ✅ FIXED 2026-10-23: BUG-PWR-SEASONBUCKET01 — `season_bucket`'s spring grace
period reset on every HA restart, re-dropping pool/geyser/last-sun targets to the winter bucket
**Files:** `power_state.yaml` (`sensor.season_bucket`).
**Found by:** Claude Code, while reworking `pool_target_run_hours_today` into its own 4-season +
solar logic (same session) — not user-reported.

**Root cause:** the spring-grace calculation read `states.sensor.season.last_changed`, meaning
"days since the Season integration's `sensor.season` entity last changed state." That attribute
resets to HA's own startup time on **every Core restart**, regardless of how long `sensor.season`
has actually held its current state. Any restart that happened to land during spring's grace
window (first `season_spring_grace_days`, default 15, after `sensor.season` → `spring`) made
`season_bucket` read as freshly-entered spring again, dropping `pool_target_run_hours_today`
(pre-rework), `sensor.last_sun_soc_target`, and `sensor.geyser_target_run_hours_today` back to the
winter bucket for another full grace period — silently, with no error, no alert, and no record
other than the targets being lower than expected that day.

**Fix:** the Season integration's config entry (`core.config_entries`) confirmed `type:
meteorological` (Southern Hemisphere), under which spring always starts 1 September — so the
grace calculation now counts days since 1 Sep directly (`now() - now().replace(month=9, day=1,
...)`) instead of off `last_changed`. Immune to restarts; revisit only if the Season integration's
type is ever changed away from `meteorological`.
**Deployed:** `ha core check` passed; HA Core restarted (same session, for the unrelated new
`input_number` helpers); live-confirmed `sensor.season_bucket` = `summer` post-restart while
`sensor.season` = `spring`, 2026-10-23 is >15 days past 1 Sep.
**Note:** `pool_target_run_hours_today` stopped reading `season_bucket` entirely in the same
session (see "Pool target — 4 seasons + solar", Section 8 above) — this fix's practical scope is
now `last_sun_soc_target` and `geyser_target_run_hours_today`, which still read `season_bucket`.

### Issue 40 — ✅ FIXED 2026-10-26: BUG-PWR-POOLMANUAL01 — stuck `pool_manual_run_active` flag silently blocked all solar pool runs for 3 days and made "Run Pool Now" a no-op
**Files:** `power_automations.yaml` (`automation.pool_manual_run`, `script.pool_manual_run`, new
`automation.manual_run_stale_flag_watchdog`), `power_state.yaml` (`sensor.pool_pump_control_status`).
**Found by:** user ("why hasn't the pool run today?") 2026-10-26.
(Entry inserted 2026-10-27 — the 2026-10-26 insert silently missed its anchor; only the inline
references above landed that day.)

**Symptom:** 0.0h pool runtime 24–26 Oct on clear days (25 Oct only by hand); status sensor said
"Waiting for solar surplus" with 3.9 kW surplus, orchestrator `normal`, 4.25h target.

**Root cause:** "Run Pool Now" pressed 2026-10-23 10:49 SAST → `pool_manual_run` turned the pump on
and entered its `wait_for_trigger`. That day's automation reloads / HA restart killed the run
mid-wait, so its final `input_boolean.turn_off` never ran; the flag was restored ON at each restart.
(1) Branch 5 of `pool_pump_solar_control` requires the flag off → no solar turn-on; (2)
`pool_manual_run` triggers only on off→on, so re-pressing (23 Oct 14:07, 26 Oct 14:18) did nothing;
(3) the status sensor didn't read the flag. Geyser's manual run has the identical shape.

**Fix:** `automation.manual_run_stale_flag_watchdog` (entity
`automation.manual_run_stale_flag_watchdog_pool_geyser`; HA start / `automation_reloaded` / 5-min)
clears a pool or geyser flag ON with its manual-run automation `current == 0` (age > 2 min on the
periodic path) + warning. `script.pool_manual_run` pre-flights (stale flag cleared; refuses with a
notified reason if already running / automation disabled / switch unavailable) and verifies the
pump is ON within 90s, else warns with the diagnosed cause (switch went unavailable · automation
never triggered · Tuya command not delivered, BUG-INFRA-TUYA01) and clears any orphan flag.
`automation.pool_manual_run` aborts + clears the flag if the pump isn't ON within 60s.
`sensor.pool_pump_control_status` gained priority-0 manual-run / stuck-flag states.
**Deployed:** config valid; automations/scripts/templates reloaded. Flag cleared 14:19, pump on 14:20.
Failure-diagnosis path not yet exercised by a real failed start.

### Issue 41 — ✅ FIXED 2026-10-27: geyser evening early start fired every day on a hot tank; status display bugs; seasonal weekday start
**Files:** `geyser_automations.yaml` (`geyser_turn_on` Branch 3 + morning triggers, `geyser_morning_backstop`
triggers, `geyser_period_energy_snapshot` log text), `power_state.yaml` (`geyser_control_status`,
`geyser_daily_status.midday_adequacy`, new `sensor.geyser_morning_start_today`), `power_helpers.yaml`
(2 new helpers). **Found by:** sanity check after Issue 40 + user requests, 2026-10-27.

**Findings (14–27 Oct):** the 17:30 early start fired **every day**; on most days the tank was at
temp again within 5–30 min — already nearly full. Branch 3 judged midday only by kWh delta (< 3.0),
but a tank that reaches temp at midday then draws little (27 Oct: hot 11:56, 1.3 kWh).
`geyser_midday_reached_temp_today` (Issue 35) existed but only fed the 15:00 alert. Display:
`midday_adequacy` labels swapped (Low said "18:30 fallback", Adequate said "early start");
`geyser_control_status` evening window 19:30/20:00→22:00/21:30 (stale since 2026-06-17), so
17:30–20:00 heating read "Outside active windows".

**Fix:** Branch 3 also requires `geyser_midday_reached_temp_today` off (unless `staff_on_site`); the
15:00 safety net still tops up a tank that cooled by 15:00 and 18:30 covers later cooling.
`midday_adequacy` labels corrected + reach-temp case shown live. Status evening window =
17:00/17:30 → 21:00/20:30 (sports 22:00/21:30).
**Seasonal weekday start (user request):** summer Mon–Fri 04:30 → **05:00**, spring/autumn → **04:50**
(85% of the 04:00→05:00 winter→summer gap), winter 04:00 + weekends unchanged. 04:30 trigger
removed, 04:50 added; the existing 05:00 trigger (renamed `morning_0500`) serves winter weekend AND
summer weekday (no coincident triggers — 2026-07-27 incident). Backstop 04:45 → 05:05. Basis:
weekday heat-up from 04:30 took 36–102 min (median ~60). All 8 season × weekday/weekend cases
render-verified to match exactly one trigger. **Not yet live-exercised:** first 04:50 start
(28 Oct); a non-staff day skipping 17:30 after a midday reach.

---

### Issue 42 — ✅ FIXED 2026-11-02: `last_sun_slot_start_hour` flat 14:00 all year — made seasonal 3-tier, shared with water (WATER_CONTRACT Issue 24)

**Priority: LOW | Status: deployed, Reload Template Entities + Automations + Helpers required**

**Context:** user asked water to push fills further on good-solar days (see WATER_CONTRACT
Issue 24) and, while discussing the shared 14:00 last-sun-slot cutoff (pool pump's Branch 2b
shutdown, `power_automations.yaml`, and water's permission gate both read the same flat
`input_number.last_sun_slot_start_hour`), observed that full summer's longer days make a flat
14:00 cutoff for both systems cut the window short.

**Fix:** Replaced the single flat helper with the same 3-tier seasonal pattern already used by
`sensor.geyser_morning_start_today` (Issue 41, directly adjacent above) — `sensor.season` read
directly (not `season_bucket`, which has no spring/autumn blend): winter and summer are explicit
anchors, spring/autumn blend at a tunable shoulder % of the winter→summer gap. New
`input_number.last_sun_slot_start_hour_summer` (15), `_winter` (14, unchanged), and
`last_sun_slot_shoulder_pct` (75 — user explicitly chose 75% here, not the geyser's 85%) replace
the deleted flat `last_sun_slot_start_hour`. New `sensor.last_sun_slot_start_hour`
(`power_state.yaml`, carries a `start_time` HH:MM attribute for display) is the new single
source both domains read: `power_automations.yaml`'s two pool-pump branches and
`power_state.yaml`'s `pool_pump_control_status` template, plus `water_templates.yaml`'s three
consumers (`water_refill_allowed`'s `last_sun_blocked` attribute, and the new blocked-reason
branch from WATER_CONTRACT Issue 23). `sensor.last_sun_soc_target` (the SOC-target half of the
last-sun-slot gate) is unchanged — still the older 2-bucket `season_bucket` pattern, not part of
this change.

**Net effect:** winter unchanged at 14:00; spring/autumn now cuts off at 14:45 (was 14:00);
summer now cuts off at 15:00 (was 14:00) — for both the pool pump's Branch 2b shutdown and
water's refill permission gate, since both read the same new sensor.

**Not yet live-verified:** `ha core check` passed and all 3 touched power files parse, but the
seasonal blend has not been observed live through an actual 14:00-15:00 transition on each
season. Pending: next summer-day last-sun transition (confirm pool + water both now run until
15:00, not 14:00); next spring/autumn day (confirm 14:45, not 14:00 or 15:00).

**Files:** `power_helpers.yaml`, `power_state.yaml`, `power_automations.yaml`
(`water_templates.yaml` is the water-side half — see WATER_CONTRACT Issue 23/24).

---

### Issue 44 — OPEN 2026-12-05: BUG-PWR-OVERLOAD01 — no load shedding on grid loss; inverters tripped twice

**Priority: HIGH | Status: not built**

2026-12-01, grid down (30/11 23:10 → 01/12 12:10): both inverters went to Fault ~11:45 (~8 kW load)
and ~12:04 (11.7 kW). `power_excess_load_alert_active` only alerts, and watches
`group.flexible_power_loads` only (excludes geyser, borehole, aircons; no total-load threshold).

---

**Update 2026-12-05:** shedding built in `power/overload_shedding.yaml` (grid off + load above
`overload_shed_limit_w` 9 kW, warning + manual shed button from `overload_warn_limit_w` 7 kW: air fryer, pool, geyser, borehole unless tank at minimum safety depth, Luke
aircon to fan, office aircon to fan; held off until grid back 5 min; warning only with grid on).
Not yet tested in a real outage.

### Issue 45 — ✅ FIXED 2026-12-05: BUG-PWR-FCACC01 — `solar_forecast_accuracy_7d` is not a 7-day figure

`statistics` mean with `sampling_size: 7` over `solar_vs_forecast_ratio_today`, which updates many
times a day and compares production so far with the full-day forecast. Earlier readings (e.g. 86.8%,
55.5%) are not meaningful. Feeds `solar_weather_correlation`.

**Fix:** the mean now samples `sensor.solar_ratio_daily_final` (written once at 21:00). It rebuilds over
7 days; until the first sample, consumers default to 100. `inverter_production_7d_stdev` and
`house_load_7d_mean` had the same flaw, fixed the same day: they sample `solar_production_daily_final`
(21:00) and `house_load_daily_final` (23:50).

---

### Issue 43 — ✅ FIXED 2026-12-05: BUG-PWR-POOLOFF01 — 16:00 pool turn-off never reached the plug; pump ran until 21:43

**Priority: HIGH | Status: deployed, Reload Scripts + Automations done 2026-12-05**

**Incident (2026-12-03/04):**
- Thu 3 Dec ~12:45 → Fri 4 Dec ~13:00: fibre internet outage. `switch.pool_pump_switch` (Tuya Cloud)
  was `unavailable` 3 Dec 12:47 → 4 Dec 12:58. Branch 5 needs the switch to read `off`, so no solar
  run could start (09:55–12:00 on 4 Dec had ~6 kW headroom, orchestrator normal). Nothing alerted:
  `sensor.tuya_last_activity_age` skips unavailable entities and reads 0 → `tuya_cloud_health` =
  healthy when *every* Tuya entity is unavailable.
- 4 Dec 13:09 HA restart; switch back `off`. First re-evaluation was the 14:00 tick → pump ON
  (headroom 6.2 kW, SOC 65%). This is why the start was late.
- 4 Dec 16:00 Branch 0 called `switch.turn_off` and sent "Pool pump off — solar window closed
  (119/300 min)". **The command was never delivered.** The switch kept reporting `on` and
  `sensor.pool_pump_power` read ~1.1 kW continuously until a manual turn-off at 21:43:59
  (~5.7 h, ~6.4 kWh off-solar). `continue_on_error: true` hid any error. Nothing re-checked, and
  no pool logic runs between 16:00 and 08:00.

**Fix (power_automations.yaml, load_control.yaml):**
1. `script.pool_verified_turn_off` (reason field): turn_off → wait 2 min for switch `off` AND
   power < 150 W → retry → wait 2 min → `script.tuya_reload_and_verify` + third attempt → wait
   2 min → critical alert. All 6 turn-off branches of `pool_pump_solar_control`, the end of
   `pool_manual_run`, and `load_control_pool_turn_off_on_disable` now route through it (via
   non-blocking `script.turn_on` from the queued solar automation).
2. `automation.pool_pump_after_hours_watchdog`: from 16:05 to 07:55, every 15 min (plus on
   switch on / power > 150 W for 5 min), if the pump is running with
   `load_control_pool_enabled` ON and no manual run → warning + verified turn-off. It also
   catches the plug powering back on after an outage. Deliberate evening runs must use
   "Run Pool Now".
3. `automation.pool_pump_switch_unavailable_alert`: warns after 30 min unavailable, and sends an
   info message when the switch is back (only if it was out > 30 min).
4. `pool_pump_solar_control` new trigger `switch_recovered` (unavailable → off for 2 min) runs
   the evaluation as soon as the plug returns, so it doesn't wait for the next hourly tick. The
   default "no change" notification is suppressed for this trigger.

**Follow-up (same day):** `tuya_cloud_health` reported healthy during the total outage.
Fixed as INFRA_CONTRACT BUG-INFRA-TUYA02 (new `offline` state + `tuya_cloud_offline_alert`).
The pool switch alert stays quiet when the whole of Tuya is offline, so you don't get duplicates.
`automation.geyser_switch_unavailable_alert` (geyser_automations.yaml) was added the same day,
mirroring the pool alert: warn after 30 min unavailable, including the last known state (on → may
keep heating; off → may go cold), and send an info message on return. It also stays quiet during a
whole-Tuya outage.

## 12. Error Signatures (Watchman-Confirmed)

These entities appear in watchman_report.txt as missing or unavailable. Map these to the issues above.

### Missing Entities (will produce errors in HA logs)

| Entity | Status | References | Issue |
|---|---|---|---|
| `sensor.battery_energy_available` | ✅ implemented | energy_state.yaml | Issue 1 — RESOLVED 2026-06-19; SOC×capacity formula verified working |
| `sensor.average_night_consumption` | ✅ implemented | energy_state.yaml | Issue 1 — RESOLVED 2026-06-19; sampling_size removed, platform:statistics on inverter_load_power |
| `sensor.grid_power` | ✅ FIXED 2026-04-16 | replaced with sensor.house_grid_power | Issue 2 |
| `sensor.battery_charge_power` | ✅ FIXED 2026-04-16 | replaced with sensor.grid_to_battery_power | Issue 2 |
| `sensor.prepaid_units_left` | ✅ FIXED 2026-04-16 | replaced with sensor.prepaid_units_left_safe | Issue 3 |
| `group.security_power_sensors` | ✅ Not a real gap, doc-drift correction 2026-08-21 | — | Naming confusion, not a missing entity — the real group is `group.house_security_power_sensors`, already correctly used in `power_templates.yaml` and confirmed to have a real member (`sensor.electric_fence_plug_power`) by Issue 8 and by the Sprint 2 checklist ("group is `house_security_power_sensors`; template uses it correctly", verified 2026-06-14). This row's "missing" status and line reference were stale. |
| `sensor.solcast_forecast_forecast_today` | ✅ fixed | solar_forecast.yaml | Issue 10 — RESOLVED 2026-06-19; now uses `solcast_pv_forecast_forecast_today` |
| `sensor.inverter_1_device_since_last_update` | missing | power_state.yaml:279 | Solarman entity name change |
| `sensor.inverter_2_device_since_last_update` | missing | power_state.yaml (similar) | Solarman entity name change |
| `sensor.prepaid_total_spent` | ✅ FIXED 2026-04-16 | dashboard now references input_number.prepaid_total_spent | Issue 15 |
| `sensor.inverter_2_pv3_voltage` | missing | dashboard | PV3/4 strings don't exist on inv2 |
| `sensor.inverter_2_pv4_voltage` | missing | dashboard | PV3/4 strings don't exist on inv2 |

### Unknown State Entities (group state not resolved)

| Entity | Status | Root Cause |
|---|---|---|
| `group.known_power_loads` | unknown (expected) | HA groups of numeric sensors always report "unknown" state; expand() still works correctly |
| `group.flexible_power_loads` | ✅ FIXED 2026-05-27 | pyscript was wiping to [] on startup; fix in sync_power_groups.py — YAML members now survive |
| `group.critical_power_loads` | ✅ FIXED 2026-05-27 | pyscript was wiping to [] on startup; fix in sync_power_groups.py — YAML members now survive |
| `group.inverter_battery_state` | unknown | solarman group entity issue |
| `group.house_kitchen_power_sensors` | unknown | no entities in group? |
| `group.house_living_areas_power_sensors` | unknown | no entities in group? |
| `group.house_laundry_power_sensors` | unknown | no entities in group? |
| `group.house_entertainment_power_sensors` | unknown | no entities in group? |
| `group.house_outdoor_power_sensors` | unknown | no entities in group? |

### Dashboard-Only Missing Entities (not referenced in package files)

| Entity | Dashboard | Notes |
|---|---|---|
| `counter.power_critical_suppres` | dashboard_home | probably a typo; power alert suppression counter |
| `input_datetime.last_power_crit` | dashboard_home | power critical last-seen tracker |
| `number.inverter_1_program_1_ch` | dashboard_operations | Solarman program register may be named differently |
| `sensor.house_outdoor_power_fil` | dashboard_overview | probably `sensor.house_outdoor_power_throttled` with truncated name |

### Legacy automations.yaml Missing Entities

```
sensor.ssa_battery_soc_time_left     # legacy sensor, replaced by ss_soc_battery_time_left
sensor.ss_essential_power            # never implemented
sensor.ss_battery_power              # replaced by inverter_battery_power
sensor.markdown_ssa_battery_charge_time_left  # legacy markdown sensor
sensor.markdown_ssa_battery_discharge_time    # legacy markdown sensor
sensor.ssa_battery_capacity_shedding          # legacy
sensor.markdown_ssa_battery_discharge_time    # legacy
```

These are all from `automations.yaml:770` — a single legacy automation referencing many replaced sensors. Low priority to fix as long as the package-file equivalents work.

---

## 13. Optimization Recommendations

### Recommendation 1 — ✅ DONE, doc-drift correction 2026-08-21 (was: Fix broken strategy sensors first (Issues 1-4))
Issues 1, 2, 3, and 4 — the exact set this recommendation named — are all marked
✅ RESOLVED in Section 11 above (2026-06-19/04-21/04-16/04-16 respectively). Nothing
left to action.

### Recommendation 2 — ✅ DONE, doc-drift correction 2026-08-21 (was: Add Confidence Scoring to Prepaid Balance)
`sensor.prepaid_balance_confidence` (`prepaid_core.yaml`, `unique_id: prepaid_balance_confidence`)
exists live and matches this recommendation exactly — confirmed 2026-08-21. Not dated
elsewhere in this contract, so unclear exactly when it landed; flagging so a future
session backfills the implementation date if known.

### Recommendation 3 — ✅ SUPERSEDED BY A DIFFERENT DESIGN, doc-drift correction 2026-08-21 (was: Implement Buy Score v2 with Net Position)
Section 14's Implementation Checklist (Sprint 4, verified 2026-06-15) already marks
"Build Buy Score v2" done — but this recommendation and that checklist item, describing
what sounds like the same initiative, actually diverged: `sensor.prepaid_buy_score`
(`prepaid_strategy.yaml`) is genuinely a multi-factor v2 formula, confirmed live, but its
four factors are `prepaid_estimated_days_remaining`, `solcast_pv_forecast_forecast_remaining_today`,
`prepaid_adaptive_burn_rate`, and `prepaid_fixed_cost_remaining` — **not**
`prepaid_net_position_this_month`, which this recommendation specifically asked to be
incorporated (grep-confirmed zero references to it in the buy-score formula). Also,
`prepaid_net_position_this_month` itself is not unavailable as this recommendation
claimed — both its dependencies (`sensor.solar_savings_this_month`,
`sensor.prepaid_spend_this_month`) exist and it resolves normally. So: Buy Score v2
shipped, just via a different 4-factor design that deliberately doesn't use net position
— treating this as superseded rather than open, since re-litigating which factor set is
better wasn't asked for here. If net-position-as-a-factor is still wanted, it'd be a new
ask against the current formula, not a gap in it.

### Recommendation 4 — ✅ MOOT, doc-drift correction 2026-08-21 (was: Replace `inverter_today_energy_import` Workaround)
Overtaken by events — see Issue 7 above (resolved same day). `sensor.inverter_today_energy_import`
and its `* 2` doubling workaround were deleted outright as dead code (zero consumers
repo-wide, confirmed live 2026-08-21), not fixed with the conditional this recommendation
proposed. There's nothing left to replace. The real authoritative daily grid-import figure
is `sensor.grid_energy_import_today` (a UI-defined `utility_meter` helper), unaffected by
Inverter 2's Solarman polling reliability either way. No watchdog needed for a sensor that
no longer exists.

### Recommendation 5 — ✅ DONE (superseded, not migrated verbatim), doc-drift correction 2026-08-21 (was: Migrate legacy grid automations)
`grid_status_monitoring` and `inverter_pwer_monitoring` no longer exist in
`automations.yaml` (grep-confirmed zero matches). `power_automations.yaml`'s own header
comment documents why: both were superseded by the modern alert pipeline —
`grid_status_monitoring` → `alert.power_alert` (escalating repeats), `inverter_pwer_monitoring`
→ `binary_sensor.power_excess_load_alert_active` — rather than migrated line-for-line.
Functionally equivalent (better, even — routes through the central notify script this
recommendation asked for), just not literally "migrated". Nothing left to action.

### Recommendation 6 — ✅ DONE, doc-drift correction 2026-08-21 (was: Auto-reconciliation trigger)
`automation.prepaid_auto_reconcile` (`prepaid_core.yaml`) exists live and does exactly
this: triggers on a new `input_number.prepaid_meter_lifetime_import` reading, checks
drift against `input_number.prepaid_drift_threshold`, and calls
`script.prepaid_realign_offset` + `script.notify_power_event` automatically. Not dated
elsewhere in this contract; flagging so a future session backfills the date if known.

### Recommendation 7 — pyscript load group health check
Add a binary_sensor that checks if `group.known_power_loads` has any members. If it's empty (unknown), trigger the pyscript to re-sync. Current state: if pyscript fails silently at startup, all load visibility sensors return 0/unknown indefinitely.

---

## 14. Implementation Checklist

### Sprint 1 — Fix Silent Failures ✅ ALL DONE (verified 2026-06-14)

- [x] Fix `battery_night_survival` — ✅ uses `sensor.battery_energy_available` + `sensor.average_night_consumption` (energy_state.yaml:292)
- [x] Fix `grid_charging_while_solar` — ✅ uses `sensor.house_grid_power` + `sensor.grid_to_battery_power` (energy_state.yaml:318)
- [x] Fix `prepaid_depletion_date` — ✅ uses `sensor.prepaid_units_left_safe` (prepaid_strategy.yaml:141)
- [x] Fix `prepaid_buy_decision_notify` — ✅ condition checks `['buy_now', 'buy_soon']`; 'hold' state never existed
- [x] Fix duplicate unique_id `solar_surplus_available` — ✅ sensor renamed to `solar_surplus_available_power` (solar_core.yaml:47)

### Sprint 2 — Fix Wrong Entities ✅ ALL DONE (verified 2026-06-14)

- [x] Fix `inverter_1_pv_voltage` elif branch — ✅ already uses `sensor.inverter_1_pv1_voltage` (power_helpers.yaml:1023)
- [x] `inverter_today_energy_import * 2` — ✅ acknowledged workaround for Solarman Slave quirk; direct grid meter integration deferred (PROJECT_STATE)
- [x] `group.security_power_sensors` — ✅ group is `house_security_power_sensors`; template uses it correctly (power_templates.yaml:187)
- [x] Solar helpers — ✅ `low_solar_forecast_trigger`, `high_solar_forecast_trigger`, `input_select.inverter_solar_mode_helper` all defined and wired (solar_forecast.yaml)
- [x] Fix Solcast entity — ✅ all automation triggers/actions use `solcast_pv_forecast_forecast_today`; stale template reference at solar_forecast.yaml:37 fixed 2026-06-14 → `sensor.solar_forecast_available_conservative` now reads correct entity
- [x] `sensor.inverter_1_device_since_last_update` — ✅ renamed to `sensor.inverter_device_1_since_last_update` (2026-04-21, power_state.yaml:315)
- [x] `load_shedding_minutes_remaining` typo — ✅ unique_id corrected 2026-04-21 (load_shedding_templates.yaml:121)
- [x] `grid_risk.yaml inverter_power` audit — ✅ no stale `sensor.inverter_power` references found

### Sprint 3 — Legacy Cleanup ✅ ALL DONE (verified 2026-06-14)

- [x] Migrate `grid_status_monitoring` — ✅ not in automations.yaml (migrated/removed)
- [x] Migrate `inverter_pwer_monitoring` — ✅ not in automations.yaml
- [x] Update dashboard references to `input_number.prepaid_total_spent` — ✅ fixed 2026-06-14: two plotly graph cards (Prepaid Usage & Cost + Solar Savings vs Cost) were still referencing non-existent `sensor.prepaid_total_spent`; corrected to `input_number.prepaid_total_spent`
- [x] Remove stale `ssa_*` sensor references from automations.yaml — ✅ none found

### Sprint 4 — Strategy Improvements (4/5 done — verified 2026-06-15)

- [x] Implement `sensor.prepaid_balance_confidence` — ✅ implemented (prepaid_core.yaml:370)
- [x] Implement `sensor.prepaid_net_position_this_month` — ✅ implemented (prepaid_strategy.yaml:230)
- [x] Build Buy Score v2 — ✅ `sensor.prepaid_buy_score` implemented with multi-factor scoring (days, solar, burn_rate, fixed_remaining); `sensor.prepaid_buy_decision` downstream (prepaid_strategy.yaml:149)
- [x] Add auto-reconciliation trigger — ✅ `automation.prepaid_auto_reconcile` (prepaid_core.yaml:524): triggers on `prepaid_meter_lifetime_import` change; gates on `prepaid_drift_percentage > prepaid_drift_threshold`; calls `script.prepaid_realign_offset` + notify
- [ ] Add pyscript load group health check + restart trigger — ⬜ OPEN: `sync_power_groups.py` only maintains `real_power_loads` on startup; no health check or restart trigger implemented

### Sprint 5 — Geyser Solar Control ✅ IMPLEMENTED E2+E4 2026-06-14

**Context:** Added 2026-05-25. Helpers and template sensors were already in place. Automation
implemented in E2 (migration) and upgraded in E4 (orchestrator gate + midday solar gate).
See Geyser Scheduling section in Section 8 for full documentation.

**Helpers already added:**
```
input_number.grid_offline_soc_min_geyser        %   non-critical window min (default: 45)
input_number.geyser_grid_offline_critical_soc   %   critical window min (default: 35)
input_number.geyser_target_hours_summer         h   daily solar target summer (default: 2.0)
input_number.geyser_target_hours_winter         h   daily solar target winter (default: 3.5)
sensor.geyser_target_run_hours_today            h   bucket-aware target (sensor.season_bucket,
                                                     added 2026-09-11 — see Pool Pump Control
                                                     section's Season Bucket note in Section 8)
```

**UI helper needed (before implementing):**
```
sensor.geyser_run_hours_today — History Stats helper (same pattern as pool pump):
  Settings → Helpers → History Stats
  Entity: switch.geyser_heat_pump_switch, State: on, Type: Time
  Start: {{ now().replace(hour=0,minute=0,second=0,microsecond=0) }}, End: {{ now() }}
```

**Proposed control windows:**
- Morning critical (06:00–09:00): pre-heat for morning showers — run if grid ON OR SOC >= 35%
- Solar daytime (09:00–17:00): run on solar surplus >3000W (geyser ~2kW), all gates applied
- Evening critical (17:00–20:30): pre-heat for evening showers — run if grid ON OR SOC >= 35%
- Hard stop 20:30: unconditional off

**Non-critical window gates (solar daytime only):**
1. Grid offline AND SOC < 45% → block
2. Last sun slot (14:00+) AND SOC < last_sun_soc_target → block (battery charging priority)
3. Solar headroom < 3000W → block
4. Daily solar target already met → block (critical windows exempt from this)

**Design questions that need review before implementing:**
- Morning window: if grid is offline at 06:00 and SOC is e.g. 35% (borderline), do we run geyser?
  The 2kW heat pump for 2h = 4kWh from battery. At 35% SOC (11kWh available) that's 36% of battery.
  Probably correct NOT to run if SOC < 45% even in morning window — but this conflicts with shower need.
- Evening window: if Eskom is still out at 17:00, SOC might be higher (solar charged). Easier to gate.
- Integration with geyser schedule inverter programs — the inverter may already control geyser via
  Prog2/Prog3 time programs. Need to confirm whether switch.geyser_heat_pump_switch overrides those
  or conflicts with them. May need to disable inverter timer program first.
- Minimum run time: geyser heat pump takes ~15 min to reach operating temperature — add min_run_minutes?
- Geyser temperature sensor: if available, could replace time-based with temperature-based target.

---

## Locked Design Decisions

These decisions are intentional and must NOT be changed without explicit review:

| Decision | Rationale |
|---|---|
| Battery SOC = average of both inverters | Both inverters share the same battery bank; avg is the correct representation |
| Inverter 1 = grid side, Inverter 2 = PV/load side | Physical wiring — do not swap |
| Prepaid balance uses usage-based model (not top-up based) | Top-up based double-counted purchases; usage model is accurate |
| `prepaid_units_left_safe` switches to manual when drift > 1% | Manual meter reading is authoritative; inverter cumulative drifts and resets |
| `solar_max_power_safe` hardcoded at 8640 W (not 10.8 kW) | Safety margin; actual achievable peak is below nameplate capacity |
| Energy flow sensors use `max(0, x)` clamps | Prevents negative flow values from contaminating integration sensors |
| Battery capacity = 48,230 Wh (3 × 314Ah × 51.2V) | Calculated from label specs; used in battery_runtime.yaml + energy_state.yaml |
| `inverter_battery_power` positive = discharge, negative = charge | Consistent with Solarman sign convention — do not invert |
| `house_grid_power` positive = import, negative = export | Standard HA convention |
| Load groups populated by pyscript, not static YAML | Labels-based dynamic grouping allows easy device reclassification |
| `sensor.prepaid_units_left_safe` is the ONLY entity safe to display | Authoritative and manual both feed into it; never display raw inverter grid totals directly |

---

---

## 15. Package Architecture & Dependency Analysis

> Source: `POWER_DEPENDENCY_ANALYSIS.md` — incorporated 2026-04-13.

### Key Architecture Finding

The power package is a **tightly coupled DAG** (directed acyclic graph — no circular dependencies). `power_core` is the single linchpin: every other subsystem has a direct or transitive dependency on it. `load_shedding` is the only fully independent subsystem.

### Subsystem Dependency Matrix

| Subsystem | Consumes From | Produces For |
|---|---|---|
| **power_core** | Hardware only (`inverter_1_*`, `inverter_2_*` via solarman) | Everything else — 50+ aggregated entities |
| **power_helpers** | power_core | power_state, energy_helpers, power_strategy (group.inverter_grid + load groups) |
| **power_templates** | power_core (inverter_load_power), itself (load groups) | energy_helpers (known/flexible/critical load power), dashboards |
| **power_state** | power_core (SOC, grid status), battery_runtime (confidence, minutes_safe), solar_state (system_status, confidence, stability, power_available_conservative) | house_power_health, power_state, power_flow_state → automations |
| **power_strategy** | power_core (inverter sensors), solar_clipping (solar_export_potential), power_helpers (group.inverter_grid) | power_strategy, power_strategy_severity → automations, conditions |
| **battery_runtime** | power_core (SOC, battery_power), power_helpers (group.inverter_grid), hardware (program registers) | battery_runtime_severity, battery_minutes_remaining_safe → power_state, grid_risk, energy_state |
| **battery_state** | power_core (inverter_battery_soc) | battery_state_health → dashboards |
| **energy_core** | power_core (inverter power + today totals) | solar_to_house/battery/grid power flow, solar_used_by_house_today → solar_state |
| **energy_helpers** | power_core (today totals), power_templates (load groups) | utility meters, energy_today series → dashboards |
| **energy_state** | power_core, battery_runtime (minutes_safe), solar_clipping (export_potential), power_templates (groups), solcast | energy_orchestrator_state, economy score, resilience hours → automations |
| **grid_risk** | battery_runtime (minutes_safe, severity, ss_soc_time_left), power_core (inverter sensors) | grid_risk_level, grid_risk_severity → grid_state |
| **grid_state** | power_helpers (group.inverter_grid), grid_risk (grid_risk_severity) | grid_state_health → dashboards |
| **solar_core** | power_core (inverter sensors) | solar_export_potential → energy_state, power_strategy |
| **solar_clipping** | power_core (solar, load, battery), solar_core (export_potential) | solar_unused_power, solar_opportunity_level → dashboards, automations |
| **solar_state** | power_core (inverter sensors), energy_core (solar_used_by_house_today) | solar_system_status, solar_generation_confidence, solar_stability → power_state |
| **solar_forecast** | solcast (external), load_shedding (external) | solar_forecast_available_conservative, inverter mode automation |
| **solar_helpers** | (none) | threshold helpers for solar_forecast automation |
| **prepaid_core** | energy_core (grid_energy_import_total), energy_helpers (solar_production_monthly), solcast (forecast_remaining) | prepaid balance sensors, drift model → prepaid_strategy |
| **prepaid_helpers** | (none) | input_number helpers for prepaid_core |
| **prepaid_strategy** | prepaid_core (balance, burn_rate), load_shedding (via state) | buy_score, buy_decision, depletion_date → dashboards, notifications |
| **load_shedding** | **External only** (load_shedding custom component) | load_shedding_active, countdown → solar_forecast, alerts |
| **power_contract** | (documentation only) | (none) |

### Dependency Graph

```
HARDWARE (solarman: inverter_1_*, inverter_2_*)
    │
    ▼
┌─────────────┐
│ power_core  │ ← linchpin — consumed by ALL subsystems
└──────┬──────┘
       │
   ┌───┴──────────────────────────────────┐
   │                                      │
┌──▼──────────┐                    ┌──────▼──────┐
│power_helpers│                    │battery_*    │
│(groups)     │                    │(runtime/    │
└──┬──────────┘                    │ state)      │
   │                               └──────┬──────┘
   │              ┌────────────────────────┘
   │              │
┌──▼──────────────▼──┐     ┌─────────────────┐
│ power_state        │     │ grid_risk        │
│ (health/flow)      │     │                 │
└──────┬─────────────┘     └────────┬────────┘
       │                            │
       │                    ┌───────▼────────┐
       │                    │ grid_state     │
       │                    └────────────────┘
       │
┌──────▼─────────┐   ┌──────────────────┐   ┌──────────────┐
│ power_strategy │   │ energy_*         │   │ solar_*      │
│ (decision)     │   │ (core/state/     │   │ (core/state/ │
└────────────────┘   │  helpers)        │   │  clipping/   │
                     └──────────────────┘   │  forecast)   │
                                            └──────────────┘
       │                    │                      │
       └────────────────────┴──────────────────────┘
                            │
              ┌─────────────▼──────────┐
              │  prepaid_*             │
              │  (core/strategy/       │
              │   helpers)             │
              └────────────────────────┘
                            │
              ┌─────────────▼──────────┐   ┌────────────────┐
              │  AUTOMATIONS / SCENES  │   │ load_shedding  │
              │  DASHBOARDS / ALERTS   │   │ (independent)  │
              └────────────────────────┘   └────────────────┘

External inputs:
  solcast → solar_forecast, solar_state, energy_state, prepaid_core
  load_shedding custom component → load_shedding.yaml → solar_forecast, alerts
  hardware registers (program SOC/time) → battery_runtime
```

### Modification Safety Matrix

Before modifying any of these files, audit the listed dependents:

| File to modify | Must audit before touching |
|---|---|
| `power_core.yaml` | ALL 21 other files — it is the foundation |
| `battery_runtime.yaml` | `power_state.yaml`, `grid_risk.yaml`, `energy_state.yaml` |
| `solar_state.yaml` | `power_state.yaml`, `energy_state.yaml`, `power_strategy.yaml` |
| `energy_core.yaml` | `solar_state.yaml` (consumes solar_used_by_house_today), `prepaid_core.yaml` |
| `solar_clipping.yaml` | `energy_state.yaml`, `power_strategy.yaml` |
| `power_helpers.yaml` | `power_state.yaml`, `energy_helpers.yaml`, `power_strategy.yaml`, `grid_state.yaml` |

### Safe Split / Restructure Candidates

| File | Status | Notes |
|---|---|---|
| `load_shedding.yaml` | ✅ Can be extracted | Zero internal dependencies. Candidate for own `eskom/` package |
| `power_contract.yaml` | ✅ Can be removed | Documentation only — no entities. Merge comments elsewhere |
| `grid_state.yaml` | ⚠️ Can be merged | Only depends on grid_risk + power_helpers; could merge with grid_risk.yaml |
| All others | ❌ Do not split | Tight coupling; splitting will break entity references |

---

*Last updated: 2026-12-05 — Issue 44 (BUG-PWR-OVERLOAD01): grid-off overload shedding built
(`overload_shedding.yaml`, new file). Issue 45 (BUG-PWR-FCACC01): `solar_forecast_accuracy_7d` +
`inverter_production_7d_stdev` + `house_load_7d_mean` fixed to sample once/day instead of once/update.*
*Last updated: 2026-06-14 (Session F — dashboard pass)*  

---

## 16. Dashboard Architecture (Session F — 2026-06-14)

All power dashboards are in HA storage mode (`lovelace: mode: storage`). Files live in `/config/.storage/lovelace.*`. Edit via JSON while HA is stopped (stop → edit → start); the WebSocket API is the preferred method but requires a browser-based LLAT.

### Dashboard File Map

| Storage File | Dashboard | URL | Views |
|---|---|---|---|
| `lovelace.dashboard_operations` | Operations | /dashboard-operations | Power, Power Control, Appliance Control, Geyser Control, Inverter Control, Prepaid, Security, Presence, Lights, Water, Network, Media, Weather, Office, Mobile |
| `lovelace.operations_debug` | Debug | /operations-debug | Energy (power-history), Water debug, Energy Cost, Presence debug, Security debug |
| `lovelace.dashboard_overview` | Overview | /dashboard-overview | Home overview (power flow, water, presence, alerts) |
| `lovelace.dashboard_system` | System | /dashboard-system | System health, alerts |

### Power-Relevant Views

| View | Path | Purpose | Last Updated |
|---|---|---|---|
| Power Control | /dashboard-operations#power-control | Orchestrator brain, geyser+pool+borehole controls, inverter sync, forecast, load shedding | F 2026-06-14 |
| Appliance Control | /dashboard-operations#appliance-control | Pool pump detail (mushroom + 4-card grid + controls) | F 2026-06-14 |
| Geyser Control | /dashboard-operations#geyser-control | Geyser status, 4-card grid, controls with sliders, 48h logbook | F 2026-06-14 |
| Inverter Control | /dashboard-operations#inverter-control | Inv1 programme, Inv2 sync, load shedding scenes, orchestrator context, diagnostics, solar stats, season calibration | F 2026-06-14 |
| Energy / Power History | /operations-debug#power-history | Load vs SOC apexchart, solar vs weather charts, solar performance H1-H4, simulator panel, orchestrator debug | F 2026-06-14 |

### Entity Name Corrections (spec vs actual)

| Spec Name | Actual Entity | Notes |
|---|---|---|
| `sensor.house_known_load_power` | `sensor.known_load_power` | In power_templates.yaml |
| `sensor.house_unknown_load_power` | `sensor.unknown_load_power` | In power_templates.yaml |
| `sensor.house_load_visibility_percent` | `sensor.load_visibility_score` | In power_templates.yaml |
| `sensor.water_tank_level_percent` | `sensor.water_tank_level` | In water package |
| `sensor.load_shedding_area_jhbcitypower3_11_weltevredenpark` | `sensor.load_shedding_area_za_gt_jhb_weltevredenpark_pa5c` | load_shedding integration entity ID. BUG FIXED 2026-06-28: `load_shedding_templates.yaml` was still hardcoded to the old name (3 templates) — this row documented the rename but the code never caught up. See "Load Shedding" section above. |
| `sensor.load_shedding_next_start` | `sensor.load_shedding_minutes_remaining` | No next_start entity in this integration version |

### Navbar

All power-related views use `custom:navbar-card` (footer position) with routes: Home → /dashboard-overview, Operations → /dashboard-operations, Debug → /operations-debug, System → /dashboard-system, Alerts → /dashboard-system/alerts.

### `custom:plotly-graph` Card Gotchas (found 2026-09-03, Debug dashboard energy-bug session)

Three real bugs found across the Debug dashboard's (`lovelace.operations_debug`) energy
cards, all traced to misunderstanding this vendored card's (`www/community/lovelace-plotly-
graph-card`) own semantics — not HA config bugs. Documented here since none of it is
obvious from the card's config surface and it cost several restart cycles to root-cause
each one:

1. **`statistic: "sum"` is NOT a period delta — it's the raw cumulative long-term-
   statistics `sum` column.** Pointing it at a sensor that resets (daily `_today` counters,
   or a lifetime `total_increasing` integral sensor) with `period: month`/`period: day`
   does not give you that period's total — it gives the running cumulative value at that
   bucket, which only ever grows and looks like it "adds delta per month" (user-reported
   symptom that started this session). Correct pattern: point at a sensor that itself
   resets on the cadence you want (a `utility_meter` with matching `cycle`, or a native
   `_today`/`_day`-suffixed sensor) and use `statistic: "state"` instead — its raw state
   at any point already **is** that period's total. Every UI-created appliance/pump plug
   already has both `_energy_day` and `_energy_month` utility_meter siblings in
   `core.entity_registry` (check there — Rule 4 applies to dashboards too, not just YAML)
   — don't recreate them, just point the card at the right one.
2. **A static `layout.xaxis.range` in card config permanently overrides live pan/zoom,
   every single render — `uirevision` does NOT help.** The card's own layout-merge
   function does `merge({}, config.layout, {xaxis:{range: visible_range}}, <runtime>,
   config.layout)` — `config.layout` is merged in **twice, and last**, so any explicit
   `xaxis.range` you declare always wins over whatever range the user just clicked/panned
   to, on every refresh tick. Symptom: zoom buttons (60d/90d/etc) work for a moment then
   snap back. `uirevision` only prevents Plotly from resetting an attribute the app
   *omits*; it does nothing when the app deliberately re-supplies a value every render,
   which is what a `$fn`-computed range does (it's re-evaluated fresh each time, not
   cached). Fix: don't put `xaxis.range` in `layout` at all — the card's own
   `hours_to_show`-derived `visible_range` already drives the correct default AND tracks
   later interaction correctly, unopposed. Trade-off: without an explicit range, the
   initial-load default view is however wide `hours_to_show` is (see next point), not a
   fixed 7d — no config-level way found yet to get both.
3. **`hours_to_show` controls both the data-fetch window AND the default view — and if
   `defaults.yaxes.fixedrange: true` is set, the y-axis autoranges once against the full
   fetched dataset and then locks.** Widening `hours_to_show` to support a 60d/90d zoom
   button (needs that much data fetched) also means the y-axis, computed once at initial
   load against the *entire* fetched range, can lock to a much higher max than whatever's
   visible in a zoomed-in 7-day default — extra dead headroom that never rescales because
   `fixedrange` also blocks the auto-refit that would otherwise happen on a relayout.
   Fix: override `fixedrange: false` on the specific `layout.yaxis` (the `defaults.yaxes`
   block sets it true broadly) so it re-fits after each zoom instead of freezing.

### Known P6 Statistics Sensor Issue — historical, registry issue only (resolved by 2026-06 restart)

Three statistics sensors defined in `power_statistics.yaml` did NOT appear in the HA entity registry after two restarts:
- `sensor.inverter_production_7d_stdev`
- `sensor.house_load_7d_mean`
- `sensor.solar_forecast_accuracy_7d`

The YAML parsed correctly; cause was never conclusively identified, resolved itself by a later restart.
**Unrelated to Issue 45 (2026-12-05):** that issue was these same three sensors existing and running, but
sampling the wrong source entity (one that updates many times a day instead of once) — fixed by repointing
them at new once-daily `*_daily_final` sensors, see File Inventory above.
*Updated by: Deep audit — all 22 power package files read, POWER_DEPENDENCY_ANALYSIS.md incorporated, watchman cross-referenced, legacy automations checked*
*Last updated: 2026-09-03 — Debug dashboard energy-bug session (dashboard-only, no package
YAML changed): 3 `custom:plotly-graph` cards fixed (cumulative-not-periodic energy figures
from `statistic:"sum"` on resetting sensors; Energy Balance card's Grid Import series
pointed at the orphaned `inverter_today_energy_import` stub — see Issue 7 addendum below
and its two corrected same-fact references above in Sections 3/6); zoom-button
snap-back and y-axis over-scale bugs root-caused and fixed on 4 cards; 14d/60d/90d range
buttons added across 4 cards. New "`custom:plotly-graph` Card Gotchas" subsection added
above capturing the three underlying card-behavior bugs for future sessions.*
*Last updated: 2026-11-02 — Issue 42: `last_sun_slot_start_hour` flat 14:00 all year replaced
with a seasonal 3-tier sensor (14:00 winter / 14:45 spring-autumn / 15:00 summer), same pattern
as Issue 41's geyser morning-start sensor; shared with water (WATER_CONTRACT Issue 23/24) —
pool pump's Branch 2b + `pool_pump_control_status` and water's 3 consumers all moved to the new
sensor. Entity Reference, cross-domain note, and both pool-pump prose lines reconciled.*
*Last updated: 2026-12-05 — Issue 43 (BUG-PWR-POOLOFF01): verified pool turn-off script, after-hours watchdog, switch-unavailable alert, switch_recovered trigger.*
*Last updated: 2026-10-27 — Issue 41: geyser 17:30 early start skipped when tank reached temp at midday (not staff days); status/midday_adequacy display fixes; weekday start 3-tier (summer 05:00 / spring+autumn 04:50 / winter 04:00) via new sensor.geyser_morning_start_today + 2 helpers. Issue 40 entry inserted (missed its anchor on 2026-10-26).*
*Last updated: 2026-10-26 — Issue 40 (BUG-PWR-POOLMANUAL01) closed: stuck pool manual-run flag (killed mid-run by a reload) blocked solar pool runs 23–26 Oct; stale-flag watchdog (pool+geyser), Run Pool Now pre-flight + start verification with cause diagnosis, status sensor shows manual-run states.*
*Last updated: 2026-10-23 — Pool target reworked to 4-season + solar/weather-aware logic
(own `pool_shoulder_pct_normal`/`_good_solar`, `pool_good_solar_forecast_kwh`/`_min_hours`,
`binary_sensor.pool_weather_poor`); pool no longer reads `sensor.season_bucket`. Issue 39
(BUG-PWR-SEASONBUCKET01) closed: `season_bucket`'s spring-grace calc now counts days since
1 Sep instead of `sensor.season.last_changed`, which reset on every HA restart.*
*Last updated: 2026-09-25 — Issue 32 closed (`in_midday` window 11–15); Issue 37 (alerts_power/grid_risk aggregate SOC, SYSTEM_CONTRACT IV-04) fixed; Issue 38 (repo-wide `initial:` audit, 8 power helpers de-seeded, 3 shadowed solar helpers documented).*
*Last updated: 2026-08-21 — Issue 7 closed (sensor.inverter_today_energy_import removed as
confirmed dead code, not fixed with detection logic); Issue 8 confirmed (group has 1 real
member, not empty); Issue 17 closed (power_helpers.yaml layering violation — group:/template:
blocks moved to power_templates.yaml); Issue 28 updated with Solcast site-geometry finding
(azimuth 41° vs described north-facing roof) + tree-felling note. See PROJECT_STATE.md
2026-08-21 session entry for full detail.*
*Last updated: 2026-07-17 — Issue 23 (BUG-PWR-BATTERY01) closed: `has_value()` guard added to
`Power Battery Low Alert Active` so an unavailable battery sensor no longer reads as a phantom 0%.*
*Last updated: 2026-06-19 — Issues 10/11/12/13 closed (code verified); Issue 8 corrected (group renamed house_security_power_sensors); watchman table updated; legacy automations table updated (all deleted/migrated 2026-06-18)*
