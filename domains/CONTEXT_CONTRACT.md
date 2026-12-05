##########################################################
# HABiesie — CONTEXT CONTRACT
# Domain Audit: Global Context / Shared State
# Generated: 2026-04-16
# Updated:   2026-04-30 — BUG-CTX01/02/03 fixed
# Updated:   2026-08-21 (deep drift sweep) — Section 3's home_context note still
#            described the pre-BUG-CTX03 security_mode dependency as current, contradicting
#            BUG-CTX03's own fix a few sections down — corrected. Section 5 (Published
#            Outputs) still listed guest_mode/holiday_mode/entertaining_mode as context/-
#            published, but all three live in presence/presence_trust.yaml (moved
#            2026-04-30, same session as BUG-CTX01) — removed those 3 rows, cross-referenced
#            PRESENCE_CONTRACT.md. All entity names in Sections 3/5 re-verified live. No code
#            changes — doc-only, this was otherwise an accurate, well-maintained contract.
# Source: packages/context/context_global.yaml
#         packages/context/context_night.yaml
##########################################################

---

## Section 1: Domain Responsibility

The Context domain is the **shared state hub** of the system. It owns:
- Night mode detection (sun elevation → confidence → binary_sensor)
- Global home context (away / night / late_night / home)
- Helper aliases for security and nobody-home state

It is an **infrastructure layer** domain — its outputs are consumed by almost
every other domain (security, lighting, presence, alerts) but it consumes very
little from others.

**Trust model was moved (2026-04-30):** `context_presence.yaml` content migrated to
`packages/presence/presence_trust.yaml` (BUG-CTX01 fix). Context/ no longer owns
trust model entities. See PRESENCE_CONTRACT.md for trust model reference.

---

## Section 2: File Inventory

| File | Contents |
|------|----------|
| `context/context_global.yaml` | `sensor.home_context`, `binary_sensor.security_night_mode`, `binary_sensor.security_nobody_home` |
| `context/context_night.yaml` | Night confidence ladder, night binary sensors, `binary_sensor.night_confirmed` |
| ~~`context/context_presence.yaml`~~ | **DELETED 2026-04-30** — content moved to `packages/presence/presence_trust.yaml` (BUG-CTX01) |
| ~~`context/context_schedules.yaml`~~ | **DELETED 2026-04-28** — `bedtime_mode` moved to `lighting_helpers.yaml` (BUG-CTX02) |

---

## Section 3: Entity Reference

### Night Detection (context_night.yaml)

```
binary_sensor.nighttime               — sun below horizon (simple)
binary_sensor.night_early             — sun elevation < 2° (early dusk)
binary_sensor.civil_night             — sun elevation < −6°
binary_sensor.nautical_night          — sun elevation < −12°
binary_sensor.astronomical_night      — sun elevation < −18°
binary_sensor.night_occupied          — civil_night AND any_room_occupied
binary_sensor.night_confirmed         — night_confidence >= 60 (canonical gate)
binary_sensor.quiet_arrival_mode      — night_confirmed AND bedrooms_occupied
sensor.night_confidence               — 0/40/60/80/100 based on sun elevation
```

**Canonical night entity for automations:** `binary_sensor.night_confirmed`
Never use `binary_sensor.nighttime` or `binary_sensor.civil_night` directly in
automation conditions — use `night_confirmed` which is already gated on confidence ≥ 60.

### Global Context (context_global.yaml)

```
sensor.home_context           — away / night / late_night / home
binary_sensor.security_night_mode    — alias of binary_sensor.night_confirmed
binary_sensor.security_nobody_home   — anyone_connected_home=off AND staff_on_site=off
```

**✅ FIXED — doc-drift correction 2026-08-21:** this note used to say `sensor.home_context`
still depends on `sensor.security_mode` (a layering inversion) — stale, contradicts
BUG-CTX03 (Section 6) which already documents this fixed 2026-04-30. Confirmed live:
`home_context` in `context_global.yaml` reads only `binary_sensor.security_nobody_home`
and `binary_sensor.night_confirmed` (both self-contained in `context/`); the old
`security_mode`/`security_trust_mode`-based block is commented out, kept for history only.

### Trust Model — moved to `packages/presence/presence_trust.yaml` (2026-04-30)

Trust model entities (input booleans, datetimes, derived binary sensors, maid/gardener
schedule automations) now live in `presence/presence_trust.yaml`.
See PRESENCE_CONTRACT.md for the full entity reference.

**Key rule unchanged:** always use `binary_sensor.staff_on_site` and
`binary_sensor.low_trust_present` in automations — never the input_booleans.

### Bedtime mode — moved to `packages/lighting/lighting_helpers.yaml` (2026-04-28)

```
input_boolean.bedtime_mode    — set by kids/full bedtime automations, cleared by morning
# input_datetime.bedtime_time — deleted (unused)
```

---

## Section 4: Critical Rules

### RULE 1 — Trust model — always use the derived sensor, never the input_boolean

```
✅ ALWAYS USE:   binary_sensor.staff_on_site
                 binary_sensor.low_trust_present
❌ NEVER USE:    input_boolean.staff_on_site      (never auto-set)
                 input_boolean.low_trust_present   (never auto-set)
```

The derived binary sensors incorporate the `staff_on_site_override` flag.
The input_booleans are exposed in the UI for visibility but are never set
by automations — they are effectively display-only legacy entities.

### RULE 2 — Night gating — always use night_confirmed

```
✅ ALWAYS USE:   binary_sensor.night_confirmed     (confidence >= 60)
❌ AVOID:        binary_sensor.nighttime            (sun.below_horizon — immediate)
                 binary_sensor.civil_night          (no confidence gating)
```

### RULE 3 — Never set bedtime_mode from automations

`input_boolean.bedtime_mode` is a UI-only helper. No automation logic should
gate on it — use `binary_sensor.night_confirmed` + occupancy sensors instead.

---

## Section 5: Published Outputs (Consumed by Other Domains)

| Entity | Consumed By |
|--------|-------------|
| `binary_sensor.night_confirmed` | security, lighting, alerts_doors |
| `binary_sensor.security_night_mode` | security (alias) |
| `binary_sensor.security_nobody_home` | lighting_security, dashboard |
| `binary_sensor.staff_on_site` | security, context_global |
| `binary_sensor.low_trust_present` | security, lighting_departure, alerts_doors |
| `sensor.home_context` | dashboard, lighting (future) |
| `sensor.night_confidence` | informational/dashboard |

**Doc-drift correction 2026-08-21:** this table used to also list `input_boolean.guest_mode`,
`input_boolean.holiday_mode`, and `input_boolean.entertaining_mode` as context/-published
outputs. All three are actually defined in `presence/presence_trust.yaml` (confirmed live),
not `context/` — consistent with Section 1's note that the 2026-04-30 trust-model move took
context/ out of that business, this table just never got updated to match. Removed the three
rows here; see PRESENCE_CONTRACT.md for their reference. Both `holiday_mode` and
`entertaining_mode` are also actively read by `sensor.security_correlation`
(`security/security_logic.yaml`) — see SECURITY_CONTRACT.md ISSUE 14 (2026-08-21).

---

## Section 6: Known Bugs

### ~~BUG-CTX01~~ ✅ FIXED 2026-04-30 — Trust model in wrong package
Created `packages/presence/presence_trust.yaml` with all trust model content.
Deleted `packages/context/context_presence.yaml`. Entity IDs unchanged — all consumers
reference by entity_id. ha core check passed. Reload: Helpers + Templates + Automations.

### ~~BUG-CTX02~~ ✅ FIXED 2026-04-28 — `context_schedules.yaml` was an orphaned stub
`input_boolean.bedtime_mode` moved to `packages/lighting/lighting_helpers.yaml`.
`input_datetime.bedtime_time` deleted (unused). `context_schedules.yaml` deleted.

### ~~BUG-CTX03~~ ✅ FIXED 2026-04-30 — `context_global.yaml` imported from security/
`sensor.home_context` now derives from `binary_sensor.security_nobody_home` (self-contained
in context_global.yaml) and `binary_sensor.night_confirmed` (context_night.yaml) directly.
No longer reads `sensor.security_mode` or `sensor.security_trust_mode` from security/.
`trust` attribute simplified: `low_trust` / `normal` via `binary_sensor.low_trust_present`.

---

## Section 7: Architecture Notes

- The context/ package has no automation triggers of its own beyond the maid/gardener
  schedules. It is a pure state-publishing package.
- `binary_sensor.night_confirmed` is used by at least 4 other packages. Never remove it.
- `binary_sensor.security_night_mode` is a thin alias over `night_confirmed` — it exists
  so that security automations can say "night mode" without importing from context/.
- `staff_on_site_override` is the only way to force-clear low trust during a working day
  (e.g. Ryan is home with the maid and wants full trust). Dashboard toggle.

---

*Last updated: 2026-04-16*
*Source: packages/context/*.yaml*

## Away Mode (added 2026-12-05)

**Three holiday switches (2026-12-05):**

| Switch | Meaning | Effect |
|---|---|---|
| `input_boolean.holiday_mode` "School Holiday Mode" | kids + wife home, Ryan working | geyser morning extension, holiday bedtime, security escalation, no scheduled Tue/Thu sports night (manual override works). Aircons unaffected |
| `input_boolean.family_holiday_mode` "Family Holiday Mode" | whole family home | turns School on, plus no office pre-cool and no timed weekday morning wake. Turning it off leaves School on |
| `input_boolean.away_mode` "Holiday Away Mode" | house empty | see below; forces both others off. Only this pauses Luke's aircon automations |

All three entity IDs predate or keep their original names — only display names changed/were added
2026-12-05. `holiday_mode` and `family_holiday_mode` live in `presence/presence_trust.yaml` (see
PRESENCE_CONTRACT.md Trust Model for their full effects and the link automation between them);
`away_mode` and everything below is owned by this file, `packages/context/away_mode.yaml` (489
lines); its header comment lists every other file that gates on it — power/geyser (midday-only),
integrations/aircon (paused), presence/presence_trust (maid/gardener by date), security/
security_logic (gardener-only visit doesn't excuse indoor motion), alerts/alerts_doors (open door
= high alert). Staff trust while away is by booked date (`input_datetime.away_*_visit_*`), not
weekday — see PRESENCE_CONTRACT.md Trust Model.

Also in this file, but **not gated on `away_mode`** — runs all year regardless of the master
switch: `input_boolean.inverter_temp_alerts_enabled` + `binary_sensor.inverter_temp_{warning,
critical}` (DC/AC inverter temperature, 10 min hold) — see POWER_CONTRACT.md Inverter section
and ALERTS_CONTRACT.md Section 7 for why it lives here instead of `alerts_temperature.yaml`
(which explicitly disclaims inverter temps as a separate domain).

Home dashboard carries 3 expanders for this file: "Holiday Away Mode", "Holiday Away Schedule &
Visits", "Inverter Temperature" (positions moved by user since first added — no longer necessarily
above "Home Light & Device Control").
