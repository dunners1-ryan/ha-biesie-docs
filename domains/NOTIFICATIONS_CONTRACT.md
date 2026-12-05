##########################################################
# NOTIFICATIONS CONTRACT
# HABiesie — Notifications Domain
# Generated: 2026-04-13
# Last updated: 2026-11-23 — BUG-N19: all 6 scripts' `information`/escalation branches
# converted from `notify.send_message` (message+title only, can't carry `clickAction`) to
# the per-device `notify.mobile_app_*` pattern so every push — not just warning/critical —
# opens its domain screen; `notify_security_event`'s info branch already used this pattern
# (S17c, for the image attachment) so security was the only domain that reliably did this
# already, which is what the user's "most alerts go to security" report was actually
# seeing. Also added `click_url` overrides to 4 `notify_system_event` callers that didn't
# exist yet at BUG-A24 time: gas_automations.yaml, watercooler_automations.yaml,
# vacuum.yaml + vacuum_consumables_automations.yaml, load_shedding_automations.yaml. See
# Section 5 "Update 2026-11-23" and Section 10 BUG-N19; ALERTS_CONTRACT.md BUG-A28;
# PROJECT_STATE.md 2026-11-23.
# Last updated: 2026-10-03 — notify_security_event gained `access_controls` (gate/garage
# Open/Close buttons from live state, phone + Telegram; see Extended Fields). Previously
# 2026-09-11 — all 6 notify_*_event scripts gained `click_url` (variable
# `link`, per-domain default) and now send `clickAction: "{{ link }}"` in every
# notify.mobile_app_* call's nested data: block (warning/critical everywhere, plus
# security/system's info branch — the only two that also use the legacy per-device
# pattern on info) so tapping an alert opens the relevant dashboard view instead of
# just the app. notify_system_event callers (media/network/temperature/batteries/
# device-batteries/device-power/system-health) pass their own click_url override;
# garden has no dedicated view yet and falls back to the Alerts page. See Section 3
# "All 6 scripts — Alert Click-Through" and ALERTS_CONTRACT.md BUG-A24. Same session
# also found and fixed 7 broken dashboard navigation_path values (9 occurrences) while
# auditing this, and fixed a real actions:-nested-inside-push: bug on
# notify_presence_events.yaml's iPhone warning branch (unrelated to click-through,
# found in passing).
# Last updated: 2026-09-25 — `power_notifications.yaml` empty stub deleted (12 files live).
# Previous: 2026-08-21 (deep drift sweep) — Files Audited table had 3 filename
# mismatches (notify_security_event/notify_presence_event/notify_lighting_event → live
# names all differ by plural/naming) and was missing power_notifications.yaml entirely
# (a 0-byte empty stub, flagged not deleted). BUG-N18 still listed alerts_network.yaml as
# open — it was fixed the same day as water (2026-08-18), the live YAML's own comment
# said so, just never made it back here. Section 6's entire "Priority 1" bypass table
# (presence_notifications.yaml, alerts_temperature.yaml, alerts_device_power.yaml)
# described violations already fixed by BUG-N05/BUG-A03/BUG-A04 — corrected, all 3
# re-verified live. Section 8 ("Water Notifications — Dead Trigger") described
# water_tank_full_notification as triggering on a sensor.water_state value that can
# never fire — live code (and WATER_CONTRACT.md Issue 2, corrected same day) shows it
# already triggers on binary_sensor.water_tank_full_depth instead — corrected, with
# Section 9's matching cross-domain-dependency row fixed too. No code changes — doc-only.
# Last updated: 2026-08-18 — notify_power_event.yaml / notify_water_events.yaml /
# notify_presence_events.yaml gained the same actions:/telegram_action: passthrough
# notify_security_event already had (notify_system_event already had actions:,
# gained telegram_action:); all four Telegram sections switched from
# notify.send_message (can't carry inline_keyboard) to native telegram_bot.send_message.
# Built to support ALERTS_CONTRACT.md BUG-A19 (Cancel Alert button rolled out to every
# critical alert domain's repeat-reminder stream — previously only doors/gates had one).
# See Section 3 "script.notify_power_event / notify_water_event / notify_presence_event
# — Extended Fields".
# Last updated: 2026-08-09 — three bugs found/fixed same session: BUG-N15
# (`omit` sentinel broke on the 2026.7.4→2026.8.0 upgrade, killing WARNING/
# CRITICAL action buttons + non-critical Telegram — replaced with `[]`),
# BUG-N16 (`notify.STD_Alerts` group fixed for mobile, telegram dropped —
# genuinely unreachable via `platform: group`), BUG-N17 (Vicky's Companion
# App had silently re-registered under a new device_id 2026-07-18, breaking
# delivery for 3+ weeks with no error; re-registered again same day after a
# delete+reconnect, final clean name confirmed live). See Section 10.
# Last updated: 2026-07-13 (BUG-NET08) — STD_Alerts repeat-reminder gap
# closed for all 16 domains still on the dead group (the 2026-07-06 fix
# below only ever covered the initial hit). See ALERTS_CONTRACT.md 2026-07-13
# entry and §7 "FIXED 2026-07-06" note below for detail — that note's "Every
# one of these automations MUST include from:off/not_from guards" caveat is
# now paired with a `for: 20s` debounce too (a reload can produce a
# valid-but-wrong value without ever touching unknown/unavailable, which
# from:off/not_from alone doesn't catch).
# Last updated: 2026-07-13 — Vicky onboarded as a 5th per-device notify
# target in notify_security_events.yaml + notify_power_event.yaml +
# notify_water_events.yaml (warning/critical branches only, info branch
# excluded). See Section 4A "Per-Person Onboarding".
# Last updated: 2026-07-07 — notify_system_event.yaml gained optional
# `actions:` field passthrough (warning/critical only), restoring the garden
# TURN_OFF_POND_PUMP mobile action button (BUG-A12, see ALERTS_CONTRACT.md).
# Last updated: 2026-07-06 — severity/sound classification overhaul: universal
# warning-tier sound (all 6 scripts), power+presence critical silently-broken
# data.data bug fixed, power Telegram inline_keyboard bug fixed, arrivals/
# departures promoted to warning, STD_Alerts pipeline fixed for 13 domains via
# routing automations (see ALERTS_CONTRACT.md). See PROJECT_STATE.md 2026-07-06.
# Covers: packages/notifications/ (12 files)
##########################################################

## 1. DOMAIN SCOPE

The notifications domain provides centralized, severity-driven notification routing
with platform-independent script layer. It owns:
- Domain-specific notification scripts (notify_*_event.yaml)
- Severity routing and quiet hours enforcement
- Multi-platform delivery (mobile apps + Telegram)
- Master control toggles

### Files Audited

| File | Role |
|------|------|
| `notifications_control.yaml` | Master notify script, severity routing |
| `notifications_quiet_hours.yaml` | Quiet hours logic & time windows |
| `notifications_helpers.yaml` | Input helpers for control |
| `notify_power_event.yaml` | Solar, battery, grid events |
| `notify_water_events.yaml` | Tank, pump, refill events |
| `notify_security_events.yaml` | Camera, alarm, intrusion events |
| `notify_presence_events.yaml` | Arrival, departure, occupancy events |
| `notify_system_event.yaml` | HA system & core notifications |
| `notify_light_events.yaml` | Scene activation, presence-aware lighting |
| `admin_notifications.yaml` | Admin-only notifications |
| `presence_notifications.yaml` | Per-person unknown AP alerts (legacy/supplementary) |
| `water_notifications.yaml` | Water-specific notification automations |
| ~~`power_notifications.yaml`~~ | **Deleted 2026-09-25.** Was a 0-byte empty stub (unchanged since 2026-02-03), not a live script — nothing referenced it. `notify_power_event.yaml` (`script.notify_power_event`) is the real, live power notification handler and was never affected; 12 files now live in `packages/notifications/`. Original note: flagged for a delete-or-populate decision, not actioned (out of scope for a doc-drift pass). |

*(Doc-drift correction 2026-08-21: 3 filenames in this table didn't match the live files —
`notify_security_event.yaml` → `notify_security_events.yaml`, `notify_presence_event.yaml`
→ `notify_presence_events.yaml`, `notify_lighting_event.yaml` → `notify_light_events.yaml`
— corrected. `power_notifications.yaml`, the 13th file in `packages/notifications/`, was
missing from this table entirely — added.)*

---

## 2. NOTIFICATION ARCHITECTURE

### Canonical Pipeline

```
Domain State Change
  → binary_sensor (alert active)
  → *_alert_context sensor (severity + devices list)
  → alert.* entity (repeat management)
  → alert fires → automation triggers
  → script.notify_*_event (severity routing)
  → Delivery: notify.STD_* + telegram_bot_5527
```

### Severity Levels

| Severity | Quiet Hours | HA Mobile | Telegram | Sound/Channel (2026-07-06) |
|----------|-------------|-----------|----------|------|
| information | suppressed | ✅ | ✅ | default (no distinct sound) |
| warning | bypass | ✅ | ✅ | iOS `interruption-level: time-sensitive`; Android `channel: security_warning` — ONE shared warning sound reused across every domain (power/water/presence/system/lighting/security), no new on-device setup |
| critical | bypass | ✅ | ✅ | iOS `interruption-level: critical`; all `channel: alarm`, `ttl: 0`, `priority: high` |

**2026-07-06 — universal warning-tier sound:** previously only `notify_security_events.yaml` had the warning-tier sound (S17c, 2026-07-03). Extended the identical treatment to `notify_power_event.yaml`, `notify_water_events.yaml`, `notify_presence_events.yaml`, `notify_system_event.yaml`, `notify_light_events.yaml` — all 6 scripts now use the legacy per-device `notify.mobile_app_*` pattern for both warning and critical. The `security_warning` Android channel name is reused verbatim across all domains by design — one shared warning sound, not per-category sounds, per user's explicit choice. *(Updated 2026-11-23 — info branches were on plain `notify.send_message` at the time of this note, which can't carry `push`/`channel` data OR `clickAction`; as of BUG-N19 all 6 scripts' info branches now also use the per-device pattern, purely to carry `clickAction` — still no push/channel/sound added at info tier by design, see Section 3 conformance table.)*

**2026-07-06 — arrivals/departures promoted to warning:** `security_automations.yaml`'s 4 arrival/departure notification call sites (Arrival Stage 1/2, Departure Stage 1/2) changed from `severity: "information"` to `"warning"` — always audible, no quiet-hours exception. The "Dogs home alone?" departure prompt stays `critical`, unchanged.

**Exception — `dogs_inside_prompt: true` in `notify_security_event`:**
When `dogs_inside_prompt: true` is passed, Telegram is suppressed for ALL severity levels
(the prompt is a phone-action notification — action buttons don't work on Telegram). The
information severity quiet-hours check is also bypassed so the dogs prompt fires even during
sleep hours (departure can happen at any time). Added 2026-06-14.

---

## 3. NOTIFICATION SCRIPTS — CONFORMANCE TABLE

| Feature | power | water | security | presence | system | lighting |
|---------|-------|-------|----------|----------|--------|----------|
| `continue_on_error` on mobile | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `continue_on_error` on Telegram | ✅ | ✅ *(fixed)* | ✅ | ✅ | ✅ | ✅ |
| Severity normalization | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quiet hours respected | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Telegram mirroring | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Markdown escaping on Telegram | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* |
| Escaped vars default-guarded | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* | ✅ *(fixed)* |
| Logbook entry | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ |
| Escalation on quiet hours | ❌ | ✅ (unique) | ❌ | ❌ | ❌ | ❌ |
| `clickAction` on info/escalation branch | ✅ *(fixed 2026-11-23)* | ✅ *(fixed 2026-11-23)* | ✅ (already, S17c) | ✅ *(fixed 2026-11-23)* | ✅ *(fixed 2026-11-23)* | ✅ *(fixed 2026-11-23)* |

### Notes

**All scripts — Escape chain reduced to old Markdown only** *(Revised 2026-04-30)*
The Telegram bot integration is configured globally with `parse_mode: markdown` (old Markdown, not MarkdownV2).
Old Markdown only treats `*`, `_`, and `` ` `` as special. The 18-character MarkdownV2 escape chain applied
2026-04-13 caused characters like `\.`, `\(`, `\+` to appear literally in Telegram messages, since old Markdown
does not recognise backslash as an escape for those characters. Reduced to 4-character chain:
`\\`, `\*`, `\_`, `` \` ``. See BUG-N09 (history below).

**All scripts — `escaped_title` / `escaped_message` default guards** *(Fixed 2026-04-13)*
All 6 domain notification scripts (`notify_power_event.yaml`, `notify_water_events.yaml`,
`notify_security_events.yaml`, `notify_presence_events.yaml`, `notify_system_event.yaml`,
`notify_light_events.yaml`) lacked `| default('')` at the start of the escape chain for
`escaped_title` and `escaped_message`. If any caller omitted the `title` or `message` field,
HA threw a TemplateError warning on every render. Fixed by adding `| default('')` immediately
after each variable reference — `{{ title | default('') | replace(...) }}` pattern now
uniform across all scripts. See BUG-N08 (resolved).

**notify_water_events.yaml — Missing `continue_on_error` on Telegram**
The Telegram notify call (approximately line 146) lacks `continue_on_error: true`. All other
scripts have this flag. During HA startup the Telegram service may not be initialized, causing
the water notification script to fail silently or error if called at boot.

**notify_water_events.yaml — Wrong counter entity reference**
The weekly borehole fault summary references `counter.water_borehole_faults_week`.
The correct entity name is `counter.water_borehole_faults_this_week`. This causes the
weekly summary to report an unknown or 0 fault count regardless of actual faults.

**notify_water_events.yaml — Raw sensor reference**
The script references `sensor.water_tank_level_sensor_liquid_level` (raw Tuya sensor,
not validated). The validated/normalized sensor should be used instead — consistent with
patterns in the water package.

**notify_water_events.yaml — Unique escalation pattern**
This script escalates information-severity notifications to warning when quiet hours
are active. This is intentional and documented behavior, but is inconsistent with all
other scripts. If adopted as a pattern, it should be documented in CODING_STANDARDS.md.

---

## 3A. PER-PERSON ONBOARDING

**Added 2026-07-13.** This repo has no per-person notification-preference infrastructure
(no `input_boolean.<person>_notify_<domain>` toggles, no dashboard-editable routing) — every
domain script hardcodes a static list of per-device targets directly inside each severity
branch. Onboarding a new household member's device means editing that static list in whichever
domain script(s) they should receive, in whichever severity branch(es) they should receive.
This was a deliberate choice (user picked "hardcode into chosen scripts" over building a
reusable toggle system) — faster, matches the existing convention, smaller blast radius.

**Vicky Dunnington** — onboarded 2026-07-13:
- Targets: `notify.mobile_app_iphone13promax_vicky` (legacy per-device service — confirmed live
  via `GET /api/services`, matching the pattern both chosen scripts already use for
  warning/critical). **Do not trust this name without re-checking `GET /api/services` first** —
  her Companion App registration has churned twice (BUG-N17): re-registered under a new
  device_id 2026-07-18 (silently broke delivery for 3+ weeks, undetected because a dead push
  token doesn't raise `ServiceNotFound`), then deleted + freshly re-added 2026-08-09, which
  landed back on this exact clean name. Current as of 2026-08-09 — confirmed live, delivery
  tested successfully.
- Domains: **Security** (`notify_security_events.yaml`), **Power** (`notify_power_event.yaml`),
  **Water** (`notify_water_events.yaml`, added same session, same pattern). NOT wired into
  Presence, System, or Lighting.
- Severity: **warning + critical only** — added as a 5th per-device call in both branches of
  each script, immediately after the existing `honorx7_dash` call. Deliberately NOT added to
  the information branch in any of the three (explicit user request — avoid spamming her with
  low-signal events she doesn't have context for). Note: `notify_water_events.yaml` also has a
  quiet-hours escalation branch (info→warning escalation, unique to water per Section 3 notes)
  that Vicky is NOT part of — she only receives the two `sev == 'warning'` / `sev == 'critical'`
  branches, same as the other two domains.
- Live-verified: real test warning fired through `script.notify_security_event` (Security);
  logbook confirmed `notify.vicky_iphone13_mobile_app`'s state updated immediately after with
  no errors for that context. Power and Water additions used the identical, already-proven
  call shape (copy of the existing `honorx7_dash` block with the device swapped) — not
  independently live-fired.

**To onboard another domain for Vicky, or another person entirely:** find the
`notify.mobile_app_<device>` warning/critical `choose:` branches in the target
`notify_<domain>_event.yaml` script(s), and add a new per-device call block immediately after
the last existing one — same shape as the other 4, with `continue_on_error: true`. Skip the
information branch unless explicitly asked to include it. Confirm the legacy service name
exists first via `GET /api/services` (mobile_app device names don't always slugify the way you'd
guess — e.g. `iPhone13promax_Vicky` → `mobile_app_iphone13promax_vicky`).

---

## 4. GLOBAL CONTROL HELPERS

### Defined in YAML (`notifications_helpers.yaml`)

```
input_boolean.notifications_enabled       # Master on/off toggle
input_boolean.notifications_quiet_hours   # Quiet hours override flag (set by time automations)
input_boolean.telegram_notifications_enabled
input_boolean.mobile_notifications_enabled
```

### `input_boolean.notifications_enabled` — YAML-only (fully resolved 2026-04-21)

`input_boolean.notifications_enabled` is defined in `notifications_helpers.yaml` (added 2026-04-15, BUG-N03).
The legacy UI-created storage entry was removed from `.storage/input_boolean` on 2026-04-21.
Entity is now fully reproducible from YAML alone — no storage dependency.

---

## 5. QUIET HOURS COVERAGE

### Definition

Quiet hours: 22:00–06:00, managed by time-based automations in
`notifications_quiet_hours.yaml` setting `input_boolean.notifications_quiet_hours`.

### Coverage by Script

| Script | Quiet Hours Check | Behaviour |
|--------|------------------|-----------|
| notify_power_event.yaml | ✅ | information suppressed |
| notify_water_events.yaml | ✅ | information escalated to warning |
| notify_security_event.yaml | ✅ | information suppressed (exception: dogs_inside_prompt bypasses quiet hours + Telegram) |
| notify_presence_event.yaml | ✅ | information suppressed |
| notify_system_event.yaml | ✅ | information suppressed |
| notify_lighting_event.yaml | ✅ | information suppressed |
| presence_notifications.yaml | ✅ routes via script.notify_presence_event | information suppressed (fixed 2026-04-15) |
| water_notifications.yaml | ❌ BYPASS | always sends |
| alerts_temperature.yaml | ✅ routes via script.notify_system_event | quiet hours respected (fixed 2026-04-15) |
| alerts_device_power.yaml | ✅ alert entity only (route automation removed) | no bypass (verified 2026-04-15) |

Warning and Critical notifications bypass quiet hours in all scripts (correct behavior).

### script.notify_security_event — Extended Fields (2026-06-14; actions/telegram_action added 2026-07-17)

Standard fields: `severity`, `title`, `message`, `image`, `source`, `gate_control`

**`access_controls` (list, optional) — added 2026-10-03 (SECURITY_CONTRACT.md "Access Control"):**
Entries `gate` (Open Main Gate / Open Pedestrian Gate when the gate is closed — each only if its own toggle is on — Close Gate when open),
`gate_close` (Close Gate, only while open), `garage` (Open/Close Garage by state),
`garage_close` (Close Garage, only while open). The script builds the buttons from live
`binary_sensor.main_gate_sensor` / `binary_sensor.garage_door_sensor` state at send time and
only when `input_boolean.security_gate_alert_control_enabled` / `security_garage_alert_control_enabled`
is on (gate / pedestrian / garage — `security_pedestrian_alert_control_enabled` added 2026-10-03). Honor tablets (`honor10_dash`, `honorx7_dash`, `ap_0223_1001`) get the same buttons on warning/critical. Appended AFTER the caller's own `actions` (Android shows 3 max); iOS buttons carry
`authenticationRequired: true`. Mirrored as extra Telegram inline rows (`🚪 Open Gate:/open_gate`,
etc.). `gate_control: true` = `["gate"]` — its old "Reply OPEN to open gate" Telegram text
(no handler ever existed) was removed. Taps handled by
`automation.security_access_control_from_notification`. Only warning/critical phone pushes
carry buttons.

**`dogs_inside_prompt` (bool, default false) — added 2026-06-14:**
Marks the notification as the dogs-home-alone prompt: bypasses quiet hours at every severity
(departure can happen at any time) and suppresses the Telegram mirror entirely (phone-action-only
by design). **Correction 2026-07-17 (see SECURITY_CONTRACT.md BUG-S68):** this doc previously
claimed `dogs_inside_prompt: true` alone "replaces gate action buttons with DOGS_INSIDE_ON /
IGNORE" — that was never actually true. The script had no mechanism to attach a mobile action
button at all until the `actions` field below was added; the prompt was push-text-only with no
tappable button for its entire life prior to 2026-07-17. The buttons now exist because the
departure automation explicitly passes `actions:` (see below), not because of `dogs_inside_prompt`
itself.
Used by Stage 1 departure sequence — fires after "🚗 Departure — vehicle leaving" notification
when `dogs_inside = off AND NOT guest_mode AND NOT entertaining_mode AND NOT low_trust_present
AND home_count <= 1`.
Handlers (security_automations.yaml): `automation.dogs_inside_from_notification` (`DOGS_INSIDE_ON`
→ turns on `input_boolean.dogs_inside`) and `automation.dogs_inside_off_from_notification`
(`DOGS_INSIDE_OFF` → turns it off) — added as a pair 2026-07-17 so the prompt is a genuine
two-way toggle instead of ON-only.

**`actions` (list, optional) — added 2026-07-17:**
Passthrough list of mobile action buttons, e.g. `[{"action": "SOME_ACTION", "title": "Button
Label"}]`. Same pattern as `notify_system_event`'s `actions` field below (BUG-A12) — applied to
the nested `data:` block of every per-device `notify.mobile_app_*` call on the **warning and
critical branches only**; omitted → resolves to `omit` (no key sent), fully backward-compatible.
Used by: the departure dogs-inside prompt (`DOGS_INSIDE_ON` / `DOGS_INSIDE_OFF`, severity
critical) and the gate "Cancel Alert" button (`CANCEL_GATE_ALERT`, `alerts_doors.yaml` — see
ALERTS_CONTRACT.md BUG-A13).

**`telegram_action` (dict, optional) — added 2026-07-17:**
Single extra Telegram inline-keyboard button, e.g. `{"action": "some_action", "title": "Button
Label"}` → rendered as `"Button Label:/some_action"`. Appended to the existing critical-severity
`inline_keyboard` (alongside the standing `Acknowledge:/ack_security_alert` entry) or, for
non-critical severities, becomes the notification's only inline button. Not applied when
`dogs_inside_prompt: true` (Telegram is suppressed for that prompt regardless). Used by the gate
"Cancel Alert" button (BUG-A13).

### script.notify_system_event — Extended Fields (2026-07-07)

Standard fields: `severity`, `title`, `message`

**`actions` (list, optional) — added 2026-07-07:**
Passthrough list of mobile action buttons, e.g.
`[{"action": "SOME_ACTION", "title": "Button Label"}]`. Applied to the nested
`data:` block of every per-device `notify.mobile_app_*` call on the
**warning and critical branches only**. Not supported on the information
branch — that branch uses `notify.send_message`, which structurally rejects
any extra `data` key (same class of bug as BUG-N13/N14; confirmed live
2026-07-03). When omitted, resolves to `omit` (no `actions` key sent at all)
— fully backward-compatible with every existing caller.

Added to close BUG-A12 (ALERTS_CONTRACT.md) — `alerts_garden.yaml`'s pond-pump
warning now passes `actions: [{action: "TURN_OFF_POND_PUMP", title: "Turn Off Pump"}]`.
Any future caller needing a mobile action button on a system-domain warning/
critical push can reuse this field rather than bypassing the script.

**`telegram_action` (dict, optional) — added 2026-08-18 (BUG-A19):**
Same shape and behavior as `notify_security_event`'s field above — single extra
Telegram inline-keyboard button, e.g. `{"action": "some_action", "title": "Button
Label"}` → `"Button Label:/some_action"`. Required switching the Telegram section
from `notify.send_message` (message+title only, can't carry `inline_keyboard` —
see Section 6/BUG-N14 for the same class of bug) to native `telegram_bot.send_message`,
gated on `sev in ['warning', 'critical']` (information keeps using `notify.send_message`,
unaffected). Used by every domain's Cancel Alert button that calls this script — see
ALERTS_CONTRACT.md BUG-A19.

### script.notify_power_event / notify_water_event / notify_presence_event — Extended Fields (2026-08-18, BUG-A19)

Standard fields: `severity`, `title`, `message` (+ `subsystem` on power/water).

**`actions` (list, optional):** Same passthrough pattern as `notify_system_event` above —
applied to the nested `data:` block of every per-device `notify.mobile_app_*` call on the
**warning and critical branches only**. `notify_power_event`/`notify_water_event` didn't
carry any mobile action buttons before this; `notify_presence_event` didn't either.

**`telegram_action` (dict, optional):** Same shape as `notify_security_event`'s field above.
`notify_power_event` already had a critical-only Telegram inline_keyboard (the standing
`Acknowledge:/ack_power_alert` button, native `telegram_bot.send_message`) — `telegram_action`
appends to it, and the previously button-less non-critical branch was converted from
`notify.send_message` to `telegram_bot.send_message` so it can carry one too.
`notify_water_event`/`notify_presence_event` had no Telegram button at all before this — both
Telegram sections converted from `notify.send_message` to native `telegram_bot.send_message`
for the same reason (can't carry `inline_keyboard` otherwise).

Built to give every domain's repeat-reminder automation a working "Cancel Alert" button —
see ALERTS_CONTRACT.md BUG-A19 for the full per-domain rollout (Power, Water ×3 streams,
Presence, plus the `notify_system_event`/`notify_security_event` callers: Temperature ×4,
Device Power, Media, Network ×4, Security, Batteries, Garden).

### All 6 scripts — Alert Click-Through (`click_url` → `clickAction`, added 2026-09-11)

**Problem:** no mobile push in this repo carried a `clickAction` — tapping any HA
notification (security, power, water, lighting, presence, or any `notify_system_event`
caller) just opened the app to whatever screen it last had open, never the relevant
control page. User request: security-camera alerts should open Security, power alerts
should open Power Control, etc.

**Fields added to all 6 `notify_*_event` scripts** (`security`, `power`, `water`,
`lighting`, `presence`, `system`):
- `click_url` (string, optional) — full URL. When omitted, resolves to a per-script
  default via `link: "{{ click_url | default('<default>') }}"` in the top `variables:`
  block.
- `clickAction: "{{ link }}"` is now the first key in the nested `data:` block of
  **every** `notify.mobile_app_*` call (all severities that use the legacy per-device
  pattern — i.e. everywhere `actions`/`push`/`channel` already lived). The `information`
  branches that still use `notify.send_message` are untouched — that service structurally
  rejects any extra `data` key (same class of bug as BUG-N13/N14), so those pushes have
  no click-through and fall back to opening the app normally.
- `clickAction` is an Apple/Android Companion App key, not an HA one — both platforms
  read it from `data.data.clickAction` on a legacy `notify.mobile_app_*` call. Telegram
  is unaffected (no Telegram-side change this session).

**Per-script default `click_url`** (all built on `external_url` —
`https://ha.dunners.tech`, same domain the existing security-image attachment URLs
already use, specifically because it must resolve both on home Wi-Fi and off it; see
`notify_security_events.yaml` `img:` variable):

| Script | Default click-through |
|---|---|
| `notify_security_event` | `/dashboard-operations/security-control` |
| `notify_power_event` | `/dashboard-operations/power-control` |
| `notify_water_event` | `/dashboard-operations/water-control` |
| `notify_lighting_event` | `/dashboard-operations/light-control` |
| `notify_presence_event` | `/dashboard-operations/presence-control` |
| `notify_system_event` | `/dashboard-system/alerts` (fallback — see below) |

**`notify_system_event` is shared by 7+ unrelated domains** (garden, media, network,
dash-tablet batteries, device-battery fleet, device power, temperature, system health) —
one static default can't be right for all of them, so callers pass their own
`click_url` where a better page exists. Wired this session:

| Caller | `click_url` passed |
|---|---|
| `alerts_media.yaml` (both calls) | Media Control (`/dashboard-operations/media-control`) |
| `alerts_network.yaml` (all 8 calls — Device Down/WAN Down/WAN Degraded/Device Restart ×2 severities) | Network Control (`/dashboard-operations/network-control`) |
| `alerts_temperature.yaml` — WAN/LAN Temp (4 calls) | Network Control (same router/gateway hardware) |
| `alerts_temperature.yaml` — Device/Storage Temp (4 calls) | Media Control — `device_temp`/`storage_temp` groups are the `guardians` media server + its drives, not HA/Pi hardware |
| `alerts_batteries.yaml` (dash tablets, both calls) | Batteries (`/dashboard-operations/battery-monitor`) |
| `alerts_device_batteries.yaml` (fleet, both calls) | Batteries (same view, different device set — see the file's own header) |
| `alerts_device_power.yaml` (both calls) | HA System (`/dashboard-system/ha-system`) — currently only monitors `binary_sensor.rpi_power_status` |
| `alerts_system_health.yaml` (both calls) | HA System (`/dashboard-system/ha-system`) |
| `gas_automations.yaml` (7 calls) | Gas Bottles (`/dashboard-operations/gas-control`) — added 2026-11-23 |
| `watercooler_automations.yaml` (8 calls) | Water Cooler (`/dashboard-operations/watercooler-control`) — added 2026-11-23 |
| `vacuum.yaml` (7) + `vacuum_consumables_automations.yaml` (1) | Vacuum (`/dashboard-operations/vacuum`) — added 2026-11-23 |
| `load_shedding_automations.yaml` (3 script calls) | Power Control (`/dashboard-operations/power-control`) — added 2026-11-23 |
| `alerts_garden.yaml` (all 3 calls) | *not overridden* — no dedicated Garden dashboard view exists; falls back to the Alerts page. Revisit if/when one is added. |
| `camera_health` (via `notify_security_event` directly, not `notify_system_event`) | already correct — Security Control |

**Re-verified 2026-12-05:** all script defaults and `click_url` overrides resolve to real views; every
`notify.mobile_app_*` branch carries `clickAction`. Added overrides: Tuya health + GitHub backup → HA System;
weather → Weather Control (`/operations-debug/weather-control`); staff-override → Presence; snapshot
retention → Security; Away Mode → Home. Fixed the battery-runtime URI action (`/dashboard-home/solar`,
no such dashboard → Power Control). Garden still falls back to the Alerts page. Not tested by tapping a push.

**HA public/internal dashboard access — checked, no mismatch found:** all dashboards
in `lovelace_dashboards` (`dashboard_overview`, `dashboard_operations`, `dashboard_system`,
`operations_debug`, `map`) have `require_admin: false` and no per-view `visible:`
restriction, so every non-admin household user (Vicky, Luke, Tayla — `system-users` group
in `core.auth`) can open every click-through target, including the `system`/`alerts`
fallback and `ha-system`. `trusted_networks` auth bypass is present in `configuration.yaml`
but commented out (inactive) — both `external_url` (`https://ha.dunners.tech`, used here)
and `internal_url` (`http://ha.dunners.tech:8123`) still require a normal HA login either
way, so there's no "public vs. internal" exposure gap to correct.

Deployed live via `script.reload` + `automation.reload` (WebSocket `lovelace/config/save`
not needed here — no dashboard files touched by this change) — `ha core check` clean,
both reloads returned `200 []`. Not yet exercised with a real push (would notify Ryan's/
Vicky's phones) — send one real warning/critical alert per domain and confirm the tap
opens the intended view before considering this fully verified.

**Update 2026-11-23 — BUG-N19: `information`/escalation branches had no click-through at
all, and 4 newer `notify_system_event` callers had no override.** User reported "most
alerts go to security as opposed to water/others" — audit found no water (or other
domain) call actually routes to Security; the real causes were narrower:
1. **Gas (`gas_automations.yaml`, 7 calls), Water Cooler (`watercooler_automations.yaml`,
   8), Vacuum (`vacuum.yaml` 7 + `vacuum_consumables_automations.yaml` 1), and Load
   Shedding (`load_shedding_automations.yaml`, 3)** all call `script.notify_system_event`
   with no `click_url` — none of these subsystems existed yet when BUG-A24 wired the
   per-caller override table above, so they fell back to the System → Alerts page. Added:
   Gas → Gas Bottles, Water Cooler → Water Cooler, Vacuum → Vacuum, Load Shedding → Power
   Control.
2. **The actual "looks like everything goes to Security" cause:** `notify_power_event`,
   `notify_water_events`, `notify_presence_events`, `notify_system_event`, and
   `notify_light_events` all used plain `notify.send_message` on their `information` and
   quiet-hours-escalation branches — that service's schema is message+title only (same
   limitation as BUG-N13/N14/N15), so it structurally cannot carry `data.clickAction`.
   Every info-tier push, including every "Cancel From Notification" confirmation (sent at
   `information` severity), opened the app to whatever screen it last had open.
   `notify_security_event` was the only script that already used the per-device
   `notify.mobile_app_*` pattern on its info branch (added for the image attachment,
   S17c/2026-07-03, not for click-through) — so security pushes were the only ones that
   consistently landed somewhere relevant. Converted all 5 scripts' info and escalation
   branches to the same per-device pattern (`iphone16promax_ryan`, `ap_0223_1001`,
   `honor10_dash`, `honorx7_dash`, each `continue_on_error: true`) with
   `data.clickAction: "{{ link }}"` — matching warning/critical. No push/channel/sound
   fields were added to these branches (still info-tier, silent by design) — only the tap
   target changed. See Section 3 conformance table (new "clickAction on info tier" row)
   and PROJECT_STATE.md 2026-11-23 for the full file list. `ha core check` passed;
   `script.reload` + `automation.reload` done. Not yet exercised with a real info-tier
   push on a phone.

---

## 6. DIRECT NOTIFY BYPASS VIOLATIONS

All the following locations bypass the canonical notification pipeline (script → severity routing
→ quiet hours). They call notify platforms directly, skipping quiet hours, Telegram mirroring,
logbook, and escalation rules.

**Update 2026-11-23 — audited every remaining bypass for click-through impact (BUG-N19
follow-on check, not a new violation):** `lighting_bar_presence.yaml`, `power_automations.yaml`,
`solar_forecast.yaml`, `water_reporting.yaml`, and `load_shedding_automations.yaml`'s own
direct `notify.send_message` calls all target `notify.telegram_bot_5527` only — no mobile
push, so `clickAction` doesn't apply to any of them and none needed touching. See Section 5
"All 6 scripts — Alert Click-Through" for the fix to the six scripts' own info branches.

### Priority 1 — High Volume / Always-On Bypasses — ✅ ALL THREE FIXED, doc-drift correction 2026-08-21

All three rows below described violations that are already fixed (BUG-N05, BUG-A03,
BUG-A04 respectively — the last two already correctly marked Fixed in ALERTS_CONTRACT.md,
re-verified there 2026-08-21 same session). Re-verified live here too:
`presence_notifications.yaml`'s 4 automations all call `script.notify_presence_event`
(not `notify.send_message`/`notify.STD_Information`); `alerts_temperature.yaml`'s routing
automations all call `script.notify_system_event` (zero `notify.STD_*` matches);
`alerts_device_power.yaml` likewise has zero direct `notify.STD_*` calls, only
`script.notify_system_event`, with an inline comment documenting the BUG-A04 fix history.
Kept below struck through for history — nothing currently in Priority 1.

| File | Line(s) | Violation (historical) | Impact (historical) |
|------|---------|-----------|--------|
| ~~`presence_notifications.yaml`~~ | — | ~~4 automations called `notify.send_message → notify.STD_Information` directly~~ | ✅ Fixed (BUG-N05) |
| ~~`alerts/alerts_temperature.yaml`~~ | — | ~~4 routing automations (WAN/LAN/Device/Storage) called `notify.STD_*` directly~~ | ✅ Fixed (BUG-A03) |
| ~~`alerts/alerts_device_power.yaml`~~ | — | ~~Route automation called `notify.STD_Critical/Warning` directly AND `alert.device_power_fault` also fired to `STD_Alerts`~~ | ✅ Fixed (BUG-A04) |

### Priority 2 — Functional But Non-Standard

All Priority 2 files now have `continue_on_error: true` on direct Telegram calls (fixed 2026-04-14).
Root cause of `ServiceNotFound: notify.telegram_bot_5527` errors on restart: `solar_forecast.yaml`
fires at `hours: /3` (hitting midnight after restart) before Telegram service is registered.

| File | Line(s) | Violation | `continue_on_error` | Impact |
|------|---------|-----------|---------------------|--------|
| `water/water_reporting.yaml` | ~50 | Weekly summary calls notify directly | ✅ fixed | No quiet hours suppression |
| `water/water_tank_refill_control.yaml` | ~221, ~343 | Emergency pump notifications call notify directly | ✅ fixed | Acceptable for safety-critical path |
| `backup/github.yaml` | ~63, ~71 | Backup status notifications call notify directly | ✅ fixed | Low priority, admin-only |
| `lighting/lighting_bar_presence.yaml` | ~76, ~112 | Bar presence events call notify directly | ✅ fixed | Low priority, presence-adjacent |
| `power/solar_forecast.yaml` | ~175, ~229, ~276 | Solar mode change sends Telegram directly (not via script) | ✅ fixed | Fires at midnight on restart — was primary source of ServiceNotFound errors |

### Migration Priority — ✅ all 3 original items done, doc-drift correction 2026-08-21

1. ~~**`alerts_temperature.yaml`** — 8 direct notify calls, no quiet hours, high frequency alerts~~ — done, routes through `script.notify_system_event` (BUG-A03)
2. ~~**`presence_notifications.yaml`** — 4 per-person automations, should route through `script.notify_presence_event`~~ — done, exactly that (BUG-N05)
3. ~~**`alerts_device_power.yaml`** — resolve dual delivery before migrating to script~~ — done (BUG-A04)

BUG-N18 (Section 10) — redundant `notifiers: [STD_Alerts]` double-delivery across 13 files —
✅ fully fixed 2026-09-17.
4. **`water_reporting.yaml`** — weekly summary, lower urgency
5. Remaining files — low priority

---

## 7. PLATFORM DELIVERY TARGETS

### Defined Notify Platforms

```
notify.STD_Alerts         # Group: mobile targets FIXED 2026-08-09 (BUG-N16), telegram dropped
notify.telegram_bot_5527  # Telegram entity (NOT a bare service — see below)
notify.mobile_app_iphone16promax_ryan, notify.mobile_app_ap_0223_1001,
notify.mobile_app_honor10_dash, notify.mobile_app_honorx7_dash  # Individual mobile devices —
                           # legacy bare services, confirmed live via GET /api/services 2026-08-09
```

**BUG FIXED 2026-06-28 (two-pass — first attempt was wrong):** all four `notify.STD_*`
groups (configuration.yaml) originally referenced legacy mobile_app service names
(`mobile_app_iphone16promax_ryan`, `mobile_app_ap_0223_1001`, `mobile_app_honor10_dash`,
`mobile_app_honorx7_dash`). First fix attempt just renamed the group members to the
current entity slugs (e.g. `ryan_iphone16_mobile_app`) — **this did not work** — the
legacy `platform: group` mechanism calls member services by name internally, and `notify.telegram_bot_5527`
as a bare service throws `ServiceNotFound`. The `platform: group` mechanism cannot work
with entity-based targets regardless of what name is used.

**Real fix:** all 19 `notify.STD_Information` / `notify.STD_Warning` / `notify.STD_Critical`
call sites, across `notify_power_event.yaml`, `notify_water_events.yaml`,
`notify_system_event.yaml`, `notify_light_events.yaml`, `notify_presence_events.yaml`,
`notify_security_events.yaml`, were converted to call `notify.send_message` directly with
an explicit `target.entity_id` list of all 4 device entities. The three now-unused
`STD_Information`/`STD_Warning`/`STD_Critical` group definitions were removed from
configuration.yaml. `packages/admin/tablets.yaml` had the same dead-name bug — fixed to
`notify.send_message` + `target.entity_id`.

**CORRECTION 2026-07-01 — nested data: silently dropped ALL notifications + legacy services ARE still valid:**
`notify.send_message` schema (verified via `GET /api/services`) has exactly two fields: `message` and `title` only.
Any extra field in `data:` — including a nested `data: { image, actions, push, channel, ttl }` block — returns
HTTP 400 Bad Request. The 2026-06-28 PART 5 fix correctly replaced STD_* groups but preserved the nested `data:`
block in every critical branch, so ALL notifications continued to silently fail via `continue_on_error: true`.
Confirmed via recorder: 2026-06-30 camera pipeline ran correctly, but zero push notifications reached any phone.
**ALSO CORRECTED:** `notify.mobile_app_iphone16promax_ryan` / `notify.mobile_app_ap_0223_1001` /
`notify.mobile_app_honor10_dash` / `notify.mobile_app_honorx7_dash` ARE still registered as bare services
(confirmed `GET /api/services` 2026-07-01) with a `data:` field in their schema — the PART 5 claim that
"legacy services no longer exist" was wrong. These legacy services are now the ONLY way to pass `data: { push: { interruption-level: critical } }` for iOS DND bypass and Android alarm channel.
**Two-tier fix applied 2026-07-01:** information + warning → `notify.send_message` (schema-valid);
critical → 4 separate `notify.mobile_app_*` calls with `data: { push.interruption-level: critical, channel: alarm, ttl: 0, priority: high }`.

**FIXED 2026-07-06 (option (b) below, chosen and implemented):** `notify.STD_Alerts` itself
is STILL left broken-but-defined in `configuration.yaml` (harmless either way, same as the
temperature domain already did) — but all 13 domains that had ZERO delivery because of it
now have a parallel routing automation added directly in their `packages/alerts/<domain>.yaml`
file: `alerts_network.yaml` (4 subtypes), `alerts_device_power.yaml`, `alerts_media.yaml`,
`alerts_system_health.yaml`, `alerts_water.yaml` (tank-low + both borehole fault tiers),
`alerts_presence.yaml`, `alerts_garden.yaml`, `alerts_batteries.yaml`, `alerts_doors.yaml`
(sustained-open escalation only — the transient gate-open/close pings already worked),
`alerts_power.yaml` (grid-offline/battery-low warning tiers — the SOC-critical case already
had separate coverage via `power_battery_soc_critical_alert`). Each new automation triggers
on the domain's underlying binary_sensor/severity-sensor and calls the working
`script.notify_*_event` directly — same pattern the temperature domain already proved
(`alerts_temperature.yaml`, Route WAN/LAN/Device/Storage Temp Alert). **Every one of these
automations MUST include `from: "off"` (binary_sensor triggers) / `not_from: ["unknown",
"unavailable"]` (severity-sensor triggers)** — omitting this caused a real incident during
the 2026-07-06 rollout: reloading `template:` briefly puts every template entity through
unknown/unavailable while it recomputes, and an unguarded `to: "on"`/`to: "critical"`
trigger fires on that transient, producing false CRITICAL pushes. See PROJECT_STATE.md
2026-07-06 for the live incident and fix; see ALERTS_CONTRACT.md for the full per-domain
bug entries (BUG-A10 through BUG-A13 area).

**Deliberately left unfixed:** `alert.security_alert`'s repeat reminders (5/15/30/60min)
and `alert.camera_health`'s repeat reminders (60/240min) — see ALERTS_CONTRACT.md for why
(duplicate-delivery risk for security; camera_health's `notifiers: [STD_Warning]` was
instead removed outright since that group doesn't exist at all, stopping a hard error,
rather than reintroduced with a notifier).

**Option (a) (HA "Notify Group" UI helper) was considered and NOT used** — the
automation-based fix above is git-trackable, consistent with every other fix already made
in this codebase, and doesn't depend on unverified `alert:`-to-group-entity compatibility.

**`notify.STD_Alerts` itself FIXED 2026-08-09 (BUG-N16)** — mobile targets corrected to the
verified-working `mobile_app_<device>` legacy service names (a different slug than what was
tried in 2026-06-28); `telegram_bot_5527` dropped, genuinely unreachable via this mechanism
(entity-only, no bare service). The 16 `alert:` defs listed above now reach phones through
this group; migrating them to the `notify_*_event` scripts (for the Telegram mirror they still
lack) remains the real long-term fix, not yet done. See Section 10 BUG-N16.

### Canonical Call Patterns

**Information / Warning — `notify.send_message` with entity target (schema-valid, no data: support):**
```yaml
- action: notify.send_message
  continue_on_error: true
  target:
    entity_id:
      - notify.ryan_iphone16_mobile_app
      - notify.ap_0223_1001
      - notify.honor_10_dash_mobile_app
      - notify.honor_x7_dash_mobile_app
  data:
    title: "..."
    message: "..."
    # ⚠️ NO other fields — schema rejects anything except message and title (HTTP 400)
```

**Critical — legacy per-device services (supports data: for alarm channel + iOS DND bypass):**
```yaml
- action: notify.mobile_app_iphone16promax_ryan    # iOS — use push.interruption-level: critical
  continue_on_error: true
  data:
    title: "..."
    message: "..."
    data:
      push:
        interruption-level: critical
      channel: alarm
      ttl: 0
      priority: high
- action: notify.mobile_app_ap_0223_1001            # Android — no push: needed
  continue_on_error: true
  data:
    title: "..."
    message: "..."
    data:
      channel: alarm
      ttl: 0
      priority: high
- action: notify.mobile_app_honor10_dash
  continue_on_error: true
  data:
    title: "..."
    message: "..."
    data:
      channel: alarm
      ttl: 0
      priority: high
- action: notify.mobile_app_honorx7_dash
  continue_on_error: true
  data:
    title: "..."
    message: "..."
    data:
      channel: alarm
      ttl: 0
      priority: high
```

**Telegram (scripts):**
```yaml
- action: notify.send_message
  continue_on_error: true
  target:
    entity_id: notify.telegram_bot_5527
  data:
    title: "..."
    message: "..."
    inline_keyboard:        # Telegram-specific; accepted by Telegram's send_message schema
      - "Label:/command"
```

**DEPRECATED — do not use:**
```yaml
# ❌ platform: group mechanism calls member names as bare services internally — broken for entity targets
action: notify.STD_Information   # ❌ group removed from configuration.yaml 2026-06-28
action: notify.STD_Warning       # ❌ group removed
action: notify.STD_Critical      # ❌ group removed

# ❌ Telegram as bare service — registers entity-only, no bare notify.telegram_bot_5527 service
action: notify.telegram_bot_5527

# ❌ Pre-2024 service syntax
service: notify.telegram_bot_5527
```

**CONFIRMED REMOVED 2026-06-28 — companion-app commands (e.g. screen brightness) via notify:**
```yaml
# ❌ ALL of these fail with 400 "extra keys not allowed @ data['data']" / "@ data['command']"
action: notify.send_message
target:
  entity_id: notify.honor_10_dash_mobile_app
data:
  message: "command_screen_brightness_level"
  data:
    command: 20          # ❌ nested data — rejected

data:
  message: "command_screen_brightness_level"
  command: 20             # ❌ flat field — rejected
```
Verified directly against the live HA REST API (`GET /api/services` → `notify.send_message`
schema has exactly two fields: `message`, `title` — no `data` field at all) and reproduced
independently via Developer Tools → Actions. No replacement controllable entity exists for
screen brightness — every mobile_app entity on both tablet devices is a read-only
`sensor.`/`binary_sensor.` (checked all 40+ entities per device). This is what disabled
`packages/admin/tablets.yaml`'s 4 brightness automations (`tablets_brightness_night_dim`,
`_morning_restore`, `_away_dim`, `_return_restore`) on 2026-06-28 — not fixable from config
until mobile_app exposes a controllable brightness entity or restores command support.

---

## 8. WATER NOTIFICATIONS AUTOMATION — ✅ FIXED, doc-drift correction 2026-08-21

**This section described a stale, already-fixed state.** WATER_CONTRACT.md's Issue 2 was
independently re-verified and corrected the same day, same session, as this file: the
automation's own inline comment now reads `sensor.water_state never reaches "full" — that
state does not exist`, and its trigger is `binary_sensor.water_tank_full_depth` (`from: "off"
to: "on"`, fires at depth ≥ 1.95m) — not `sensor.water_state`. Confirmed live 2026-08-21 at
`water_notifications.yaml:62-72`. Not clear when the code fix landed, but the doc is now
correct in both contracts.

**Original (stale) claim, kept for history:** `water_notifications.yaml` contains automation
`water_tank_full_notification` which triggers on `sensor.water_state → "full"`. Per the Water
Domain Contract, `sensor.water_state` never produces the state `"full"`. This automation has
never fired and cannot fire without a water state machine fix.

**Related:** `water_refill_never_reached_full` triggers on `binary_sensor.water_tank_refilling`
for 3 hours — this is structurally sound as an escalation monitor, and (per the same
inline-comment fix above) now also correctly checks `binary_sensor.water_tank_full_depth`
instead of the never-true `sensor.water_state == 'full'` condition it originally had —
see WATER_CONTRACT.md Issue 12.

---

## 9. CROSS-DOMAIN DEPENDENCIES

| Dependency | Consumer | Provider | Status |
|------------|----------|----------|--------|
| `input_boolean.notifications_enabled` | water_notifications.yaml | notifications_helpers.yaml | ✅ YAML-only (storage removed 2026-04-21) |
| `input_boolean.notifications_quiet_hours` | All scripts | notifications_quiet_hours.yaml | ✅ |
| `binary_sensor.water_tank_full_depth` | water_notifications.yaml | water package | ✅ Fixed — doc-drift correction 2026-08-21, this row used to say `sensor.water_state` ("Dead — state 'full' never produced"); live trigger is this binary sensor, see Section 8 |
| `binary_sensor.water_tank_refilling` | water_notifications.yaml | water package | ✅ |
| `binary_sensor.ryan_unknown_ap` etc. | presence_notifications.yaml | presence package | ✅ |
| `alert.power_alert` | alerts_power.yaml | alert entity | ✅ |

---

## 10. BUGS

### BUG-N19 [MEDIUM] ~~`information`/escalation branches on 5 of 6 scripts had no `clickAction` at all; 4 newer `notify_system_event` callers had no `click_url` override~~ ✅ FIXED 2026-11-23

User reported "most alerts go to security as opposed to water/others" when tapping a
push. Audit found no domain actually mis-routes to Security — every water/power/etc.
call already targets its own script. Two real gaps instead:

1. `notify_power_event.yaml`, `notify_water_events.yaml`, `notify_presence_events.yaml`,
   `notify_system_event.yaml`, `notify_light_events.yaml` all used `notify.send_message`
   (message+title schema only, same limitation as BUG-N13/N14/N15) on their
   `information` and quiet-hours-escalation branches — structurally unable to carry
   `data.clickAction`. Every info-tier push, including "Cancel From Notification"
   confirmations (sent at `information` severity), opened whatever screen the app last
   had open. `notify_security_event`'s info branch was the sole exception — it already
   used the per-device `notify.mobile_app_*` pattern (added S17c/2026-07-03 for the
   image attachment, not for click-through) — so security pushes were the only ones
   that consistently landed on a relevant screen, which is what the user was seeing.
2. Gas (`gas_automations.yaml`), Water Cooler (`watercooler_automations.yaml`), Vacuum
   (`vacuum.yaml` + `vacuum_consumables_automations.yaml`), and Load Shedding
   (`load_shedding_automations.yaml`) all call `script.notify_system_event` with no
   `click_url` — none of these subsystems existed when BUG-A24 (2026-09-11) wired the
   per-caller override table, so they fell back to the System → Alerts page.

**Fix:** converted all 5 scripts' info/escalation branches to the per-device
`notify.mobile_app_*` pattern with `data.clickAction: "{{ link }}"` (no push/channel/
sound added — still silent at info tier by design). Added `click_url` overrides for
the 4 newer callers (Gas → Gas Bottles, Water Cooler → Water Cooler, Vacuum → Vacuum,
Load Shedding → Power Control). Audited every remaining direct `notify.send_message`
call outside the 6 scripts — all Telegram-only, no click-through applicable, none
touched. See Section 3 conformance table, Section 5 "Update 2026-11-23", and
ALERTS_CONTRACT.md BUG-A28 (same fix, cross-referenced from that contract since it's
the click-through topic's home).

Files: `notify_power_event.yaml`, `notify_water_events.yaml`,
`notify_presence_events.yaml`, `notify_system_event.yaml`, `notify_light_events.yaml`,
`gas_automations.yaml`, `watercooler_automations.yaml`, `vacuum.yaml`,
`vacuum_consumables_automations.yaml`, `load_shedding_automations.yaml`.

### BUG-N15 [HIGH] ~~`omit` sentinel undefined in `notify_security_events.yaml` / `notify_system_event.yaml` — WARNING/CRITICAL action buttons + non-critical Telegram broken~~ ✅ FIXED 2026-08-09

**Files:** `packages/notifications/notify_security_events.yaml`, `packages/notifications/notify_system_event.yaml`
**Found via:** live `ha core logs` review (user: "check logs for updated issues").
**Description:** The documented `actions: "{{ mobile_actions if mobile_actions else omit }}"`
pattern (Section 3, `actions`/`telegram_action` fields — working since 2026-07-03/07-06) started
throwing `Template variable warning: 'omit' is undefined` on every WARNING/CRITICAL security or
system event, starting the evening of 2026-08-08 — hours after this HA instance upgraded
2026.7.4 → 2026.8.0 (confirmed via the last successful `Automatic backup 2026.7.4` label vs.
current `2026.8.0`). Downstream: the malformed rendered value cascaded into
`telegram_bot.send_message`'s `inline_keyboard` field ("Can't parse inlinekeyboardbutton: text
buttons are unallowed in the inline keyboard") on every non-critical Telegram mirror, and into
the `actions` field of every `notify.mobile_app_*` push. Root cause not fully isolated (likely a
2026.8.0 template-engine regression in how `omit` resolves inside `choose:`-nested `data:`
blocks) — no upstream fix confirmed in 2026.8.1's changelog as of this writing.
**Fix:** replaced `else omit` with `else []` (empty list) at all 19 call sites — functionally
identical outcome (no `actions`/`inline_keyboard` key sent when there's nothing to send) without
depending on the broken sentinel. `check_config` valid, `script` domain reloaded.
**Still open:** why `omit` broke is unconfirmed — if it turns out to be a real 2026.8.x core
regression, worth filing upstream. Not chased further since the workaround is permanent and
low-risk.

### BUG-N16 [MEDIUM] ~~`notify.STD_Alerts` group still dead — Section 7's 2026-07-06 fix only covered STD_Information/Warning/Critical, not this one~~ ✅ FIXED 2026-08-09

**File:** `configuration.yaml`
**Description:** `notify.STD_Alerts` (feeds `notifiers: [STD_Alerts]` on 16 `alert:` definitions
across `packages/alerts/*.yaml`) was left "known broken, not yet fixed" since 2026-06-28 —
confirmed live via hourly `ServiceNotFound` errors for `notify.ryan_iphone16_mobile_app`,
`notify.ap_0223_1001`, `notify.honor_10_dash_mobile_app`, `notify.honor_x7_dash_mobile_app`,
`notify.telegram_bot_5527`. The 2026-06-28 comment claimed mobile_app "no longer registers ANY
bare `notify.<x>` service" post-migration — **re-verified 2026-08-09 via live `GET
/api/services` and this was only half right.** mobile_app still registers legacy bare services,
just under `mobile_app_<device>` (e.g. `mobile_app_iphone16promax_ryan`), not `<device>_mobile_app`
— a different slug than the group was using, and different from the entity_id
(`notify.ryan_iphone16_mobile_app`) the send_message-based fixes elsewhere in this file use.
Confirmed live: it's exactly what `notify_security_events.yaml` et al. call successfully every
day.
**Fix:** `STD_Alerts` services list corrected to the 4 verified-working
`mobile_app_iphone16promax_ryan` / `mobile_app_ap_0223_1001` / `mobile_app_honor10_dash` /
`mobile_app_honorx7_dash` names. `telegram_bot_5527` dropped from the group entirely — it's
genuinely entity-only (`platform: telegram_bot`, no bare service), so there is still no way to
reach it through the legacy `platform: group` mechanism. The 16 `alert:` defs using `STD_Alerts`
now reach phones but still have no Telegram mirror — migrating them to the `notify_*_event`
scripts (Section 7's originally-suggested option) remains the real long-term fix. Required a
full core restart (notify groups can't hot-reload). Live-tested post-restart: `ServiceNotFound`
gone, replaced by ordinary delivery attempts.

### BUG-N17 [HIGH] ~~Vicky missing every warning/critical push for 3+ weeks — dead mobile_app registration~~ ✅ FIXED 2026-08-09

**Files:** `notify_security_events.yaml`, `notify_water_events.yaml`, `notify_power_event.yaml` (6 call sites)
**Description:** Vicky's Companion App re-registered under a new device_id on 2026-07-18
(confirmed via `core.entity_registry` `created_at` timestamps and distinct push tokens in
`core.config_entries`), producing a second HA registration, `iphone13promax_vicky1`, alongside
the original `iphone13promax_vicky`. All 6 call sites across the three scripts (see Section 3A)
kept targeting the original — its `device_tracker` had gone completely stale (`state: None`)
while `vicky1` was reporting normally. Every warning/critical security/water/power notification
to her silently failed for 3+ weeks; nothing alerted because the delivery attempt itself doesn't
raise (dead push token, not `ServiceNotFound`).
**Interim fix (2026-08-09):** retargeted all 6 call sites to `mobile_app_iphone13promax_vicky1`.
**Final fix (same day, after user had Vicky delete + reconnect the app):** deleted both the dead
original config entry and, once she reconnected, the fresh registration landed clean —
`iphone13promax_vicky` (no suffix) — **on the service name itself**, confirmed via live
`GET /api/services`. Two entities (`device_tracker.iphone13promax_vicky1`,
`notify.iphone13promax_vicky1`) briefly snagged a leftover naming collision from the deletion
race and kept the `1` suffix after the rest of the entity set landed clean; renamed both via
`config/entity_registry/update` once confirmed the clean names were free. All 6 YAML call sites
updated to the final clean `mobile_app_iphone13promax_vicky` and live-tested — delivery
confirmed with no errors. Section 3A per-person onboarding note updated to match.

### BUG-N18 [MEDIUM] `alert:` entities with `notifiers: STD_Alerts` double-deliver alongside their `route_*` workaround automations — BUG-N16 follow-on — ✅ FULLY FIXED 2026-09-17

**Files, all ✅ fixed:** `alerts/alerts_water.yaml` (2026-08-18); `alerts/alerts_network.yaml`
(2026-08-18); `alerts/alerts_temperature.yaml` (wan/lan/device/storage temp — 4 alert blocks),
`alerts/alerts_doors.yaml`, `alerts/alerts_presence.yaml`, `alerts/alerts_device_power.yaml`,
`alerts/alerts_power.yaml`, `alerts/alerts_media.yaml`, `alerts/alerts_batteries.yaml`,
`alerts/alerts_garden.yaml` (all 8, 2026-09-17). Also found and fixed the same session, **not
part of the original 9-file tracking list** — the true scope was 13 files, not 9:
`alerts/alerts_system_health.yaml` (`critical_sensor_health`), `alerts/alerts_device_batteries.yaml`
(`device_battery_alert`), `utilities/gas_automations.yaml` (`gas_alert`),
`utilities/vacuum_consumables_automations.yaml`, `utilities/watercooler_automations.yaml`.
**Found via:** a live, evidenced notification-storm incident (see `PROJECT_STATE.md` 2026-09-17)
— concurrent Claude Code sessions' `template.reload` calls against the shared live instance
repeatedly tore down and rebuilt every template entity, which the `alert:` component's own
`notifiers:` path (having no debounce option at all, unlike the guarded `route_*` automations)
read as a genuine off→on cycle every time — firing `done_message` then the fault message again,
visible as "Critical Sensors Restored" / "Gas alert cleared" / etc. immediately followed by the
fault re-firing. **Verified before removing each `notifiers:` block:** confirmed a working
`route_*_alert` (or equivalent) automation exists, is enabled, and calls `script.notify_*_event`
directly — so nothing went silent. Config-checked and confirmed live post-restart. New standing
rule added: `CODING_STANDARDS.md` → Template Safety Rules → "`alert:` entities: exactly ONE
delivery channel, never two" + Rule 3b (`not_from`/`not_to` on multi-value sensor triggers, the
companion automation-level fix applied the same session — see that file for the 14 automations
fixed alongside these 13 `alert:` blocks).
**Description:** While `notify.STD_Alerts` was dead (2026-06-28 → 2026-08-09), every domain
built a `route_*` automation calling `script.notify_*_event` directly as the real delivery path,
leaving the original `alert:` entity's own `notifiers: [STD_Alerts]` in place (harmless at the
time — it just errored silently). BUG-N16 fixed `STD_Alerts` mobile delivery on 2026-08-09, but
nobody went back to remove the now-redundant `notifiers:` lines — so every one of these domains
has, since 2026-08-09, been sending **two** near-simultaneous pushes (different wording, often
different severity framing) for the same single event: one from the `route_*` automation, one
from the `alert:` entity's own now-working `STD_Alerts` delivery.
**Found:** investigating the 2026-08-18 09:11 borehole no-rise fault — `sensor.water_alert_context`
hit `critical` at 09:11:01 (firing `route_water_tank_alert`) while `alert.water_alert` itself
turned `on` at 09:11:31 and pushed via its own `STD_Alerts` notifier ~30s later, plus a third,
separately-triggered push from `water_borehole_first_fault_notification` (fault-count = 1) at
09:11:01 — three pushes for one 70-second event. See `WATER_CONTRACT.md` Issue 19.
**Fix (water only, 2026-08-18):** removed `notifiers: STD_Alerts` from `water_alert`,
`water_borehole_fault`, `water_borehole_critical_fault` — matches the `alerts_security.yaml`
`security_alert` precedent (BUG-A10), which already keeps the `alert:` entity for
dashboard/ack/`repeat:` visibility only and treats the route automation as the sole delivery
path. **⚠️ Required full HA restart** (`alert:` entity change).
**Not fixed:** the other 8 files listed above carry the identical pattern and are — as of
2026-08-09 — almost certainly double-delivering the same way water was, one restart-batch of
work for a future session. Section 6's Priority 1 table already flagged
`alerts_device_power.yaml`'s "Dual delivery on every fault" for this reason before BUG-N16 even
landed; this entry generalizes that finding to every other affected domain now that the group
itself works again.

### BUG-N13 [HIGH] ~~notify_power_event.yaml + notify_presence_events.yaml critical branches silently failing~~ ✅ FIXED 2026-07-06

**Files:** `packages/notifications/notify_power_event.yaml`, `packages/notifications/notify_presence_events.yaml`
**Description:** Both scripts' critical branches still called `notify.send_message` with a
nested `data: {push, channel, ttl, priority}` block — the exact "extra keys not allowed
@ data['data']" bug fixed everywhere else on 2026-07-01 (security/water/system/lighting all
moved off this pattern), but power and presence were missed. `continue_on_error: true`
swallowed the HTTP 400 silently. Real-world impact: `power_battery_soc_critical_alert`
(power_automations.yaml) and both prepaid-critical automations (prepaid_core.yaml,
prepaid_strategy.yaml) had been failing to reach any phone for critical severity.
**Fix applied:** Converted both critical branches to the legacy per-device
`notify.mobile_app_*` pattern already proven in `notify_security_events.yaml`.

---

### BUG-N14 [HIGH] ~~notify_power_event.yaml Telegram critical branch — inline_keyboard rejected~~ ✅ FIXED 2026-07-06

**File:** `packages/notifications/notify_power_event.yaml`
**Description:** The Telegram mirror for critical severity called `notify.send_message`
targeting `notify.telegram_bot_5527` with `inline_keyboard` at top level of `data:` — the
same rejection as the security Telegram crash already fixed in S17c
(`extra keys not allowed @ data['inline_keyboard']`), just never applied to power. Live-
reproduced while testing BUG-N13's fix; confirmed firing on real prepaid-critical
automations (`Prepaid Critical Night Protection`, `Prepaid Buy Decision Notification`) via
`ha core logs`. The mobile push itself was unaffected (runs before this step) — only the
Telegram Acknowledge button/message was silently missing.
**Fix applied:** Switched to `telegram_bot.send_message` directly, same as security's S17c fix.

---

### BUG-N01 [MEDIUM] ~~Missing `continue_on_error` on Telegram in notify_water_events.yaml~~ ✅ FIXED 2026-04-14

**File:** `packages/notifications/notify_water_events.yaml`  
**Description:** The Telegram notify call lacked `continue_on_error: true`. All other
notification scripts have this flag. During HA boot the Telegram service initializes after
automations, causing error on any water event triggered at startup.  
**Fix applied:** Added `continue_on_error: true` to the `notify.send_message` Telegram call.
Also fixed in same pass: `sev` variable was missing `| default('information')` guard (unlike all other scripts).

---

### ~~BUG-N02~~ [MEDIUM] Wrong counter entity in weekly water summary
**Status:** ✅ Doc-drift correction 2026-07-08 — already correct in live code, no code change needed; also corrects a wrong file name in this entry.

**File:** `packages/notifications/water_notifications.yaml:154` (this entry previously
named `notify_water_events.yaml`, a different file that has no such reference at all).
**Was claimed:** References `counter.water_borehole_faults_week` but correct entity is
`counter.water_borehole_faults_this_week`. Weekly borehole fault count always reports
unknown or zero.
**Re-verified live 2026-07-08:** `water_notifications.yaml:154` already reads
`states('counter.water_borehole_faults_this_week')` — correct. Grep-confirmed zero
occurrences of the wrong name anywhere in `packages/`. Same claim also lived in
WATER_CONTRACT.md Issue 8 — corrected there too, same session (see PRESENCE_CONTRACT.md
BUG-P17 session for the pattern of drift this was found alongside).

---

### BUG-N03 [HIGH] ~~`input_boolean.notifications_enabled` defined only via UI — not in YAML~~ ✅ FIXED 2026-04-15

**File:** None (UI-created)  
**Description:** `input_boolean.notifications_enabled` is gated in `water_notifications.yaml`
but is not defined in any YAML package. If the HA instance is restored from config backup
without entity registry, this entity is lost.  
**Fix:** Add to `notifications_helpers.yaml`:
```yaml
input_boolean:
  notifications_enabled:
    name: Notifications Enabled
    initial: true
    icon: mdi:bell
```

---

### BUG-N04 [HIGH] ~~Temperature alert routing bypasses notification pipeline entirely~~ ✅ FIXED 2026-04-15

**File:** `packages/alerts/alerts_temperature.yaml`  
**Description:** 4 routing automations (WAN Temp, LAN Temp, Device Temp, Storage Temp)
call `notify.STD_*` directly. No quiet hours, no Telegram delivery, no logbook entry.
High-frequency alert type with no suppression.  
**Fix:** Replace direct notify calls with `script.notify_system_event` or create
`script.notify_temperature_event` following canonical script pattern.

---

### BUG-N05 [MEDIUM] ~~Presence unknown AP alerts bypass notification pipeline~~ ✅ FIXED 2026-04-15

**File:** `packages/notifications/presence_notifications.yaml`  
**Description:** 4 per-person unknown AP alert automations call `notify.send_message →
notify.STD_Information` directly. No quiet hours check. No Telegram. If sent at night
these wake all household members.  
**Fix:** Route through `script.notify_presence_event` with severity `information` to
respect quiet hours.

---

### BUG-N06 [MEDIUM] ~~Device power fault sends dual notification~~ ✅ RESOLVED (verified clean 2026-04-15 — route_device_power_alert already removed in prior session)

**File:** `packages/alerts/alerts_device_power.yaml`  
**Description:** The `route_device_power_alert` automation calls `notify.STD_Critical/Warning`
directly AND `alert.device_power_fault` also fires to `STD_Alerts`. Every device power
fault sends two notifications to mobile apps.  
**Fix:** Remove direct notify calls from `route_device_power_alert` and rely solely on
`alert.device_power_fault` delivery, or remove the alert entity and standardize on the
script path.

---

### BUG-N09 [HIGH] ~~All 6 scripts: incorrect MarkdownV2 escape chain applied to old Markdown bot~~ ✅ REVISED 2026-04-30

**Files:** All 6 `notify_*_event.yaml` scripts  
**History:** 2026-04-13 fix added `.` and `!` to complete an 18-character MarkdownV2 escape chain.
But the Telegram bot config entry (`core.config_entries`) has `options.parse_mode: markdown` (old Markdown),
not `markdownv2`. Old Markdown does not recognise `\.`, `\(`, `\+` etc. as escape sequences —
they rendered literally, producing visible backslashes in all Telegram messages.  
**Fix 2026-04-30:** Reduced all 6 escape chains to 4 characters only: `\\` (backslash), `\*` (bold prevention),
`\_` (italic prevention), `` \` `` (code prevention). These are the only special characters in old Telegram
Markdown. Do NOT expand this chain unless the bot integration is changed to `parse_mode: markdownv2`.

---

### BUG-N08 [LOW] ~~All 6 scripts: missing `| default('')` on escaped Telegram variables~~ ✅ FIXED 2026-04-13

**Files:** All 6 `notify_*_event.yaml` scripts  
**Description:** `escaped_title` and `escaped_message` variable blocks referenced `title` and
`message` directly without a default guard. Any caller that omits the `title` or `message`
argument causes HA to throw `TemplateError: 'title' is undefined` on every render of the
Telegram mirror step (approximately 20–30 occurrences per log cycle).  
**Fix applied:** Added `| default('')` as the first filter in both escape chains in all 6 scripts:
```yaml
escaped_title: >
  {{ title | default('') | replace('\\', '\\\\') | ... }}
escaped_message: >
  {{ message | default('') | replace('\\', '\\\\') | ... }}
```

---

### BUG-N10 [MEDIUM] ~~Missing `from:` guards on state triggers — spurious fires on HA restart~~ ✅ FIXED 2026-04-13

**Files:** `presence_notifications.yaml`, `admin_notifications.yaml`, `water_notifications.yaml`  
**Description:** 6 automations in notification package files had state triggers with only `to:` but
no `from:` guard. On HA restart or template reload, entities transition from `unknown`/`unavailable`
to their real state, which looks like a real state change. All 6 automations would fire on every restart:
- `presence_notifications.yaml`: Ryan/Vicky/Luke/Tayla unknown AP automations (`to: "on"` on binary_sensor)
- `admin_notifications.yaml`: Unknown UniFi AP Detected (`to: "on"` with `for: 2min`)
- `water_notifications.yaml`: `water_tank_full_notification` (`to: "full"`) and `water_refill_never_reached_full` (`to: "on"` with `for: 3h`)

**Fix applied:**
- Binary sensors / input_booleans: added `from: "off"` — prevents trigger from unknown/unavailable→on
- `water_tank_full_notification`: added `not_from: [unknown, unavailable]` (state sensor, not boolean)
- `water_refill_never_reached_full`: added `from: "off"` to binary_sensor trigger

**Also fixed** in same pass (outside notifications package):
- `lighting_bar_presence.yaml`: `bar_occupied` trigger → `from: "off"`
- `lighting_arrival_night.yaml`: `arrival_detected` trigger → `from: "off"`
- `lighting_morning.yaml`: `bedrooms_occupied` trigger → `from: "off"`
- `energy_state.yaml`: `grid_charging_while_solar` trigger → `not_from: [unknown, unavailable]`

---

### BUG-N11 [LOW] ~~`notify_power_event.yaml`: `title` undefined warning on every render~~ ✅ FIXED 2026-04-22

**File:** `packages/notifications/notify_power_event.yaml`  
**Description:** All three severity branches (information / warning / critical) rendered the
title field as `[{{ subsystem | default('system') | upper }}] {{ title }}` with no default
guard on `title`. Any caller that omits the `title` argument (e.g. callers that only pass
`message` and `sev`) caused HA to log `TemplateError: 'title' is undefined` on each render.  
**Note:** `notify_water_events.yaml` already had `{{ title | default('Notification') }}` — this
was inconsistent.  
**Fix applied:** Added `| default('Notification')` to all 3 `{{ title }}` occurrences in
`notify_power_event.yaml` (lines 86, 104, 122). Now consistent with `notify_water_events.yaml`.

---

### ~~BUG-N07~~ [LOW] ✅ Doc-drift correction 2026-07-10 — Water tank full notification can never fire

**File:** `packages/notifications/water_notifications.yaml`  
**Status:** Already fixed in live code, no code change needed. `water_tank_full_notification`'s
trigger already reads `binary_sensor.water_tank_full_depth` (`from: "off"` → `to: "on"`), not
the dead `sensor.water_state == "full"` path. This entry was stale.  
**Was:** Automation `water_tank_full_notification` triggered on
`sensor.water_state → "full"`. Per Water Domain Contract, this state is never produced.
Automation was dead code.  
**Fix:** Change trigger state to `"idle"` after verifying with water state machine, or
remove automation and replace with a `done_message` on the water alert entity.

---

## 11. DESIGN RULES (MUST NOT VIOLATE)

1. **All notification calls MUST use `continue_on_error: true`** — startup race condition
   protection. Mandatory on every notify action.

2. **All domain notifications MUST route through the canonical script** — domain automations
   must not call `notify.STD_*` or `notify.send_message` directly. Use `script.notify_*_event`.

3. **Quiet hours suppression MUST be handled by the notification script** — not by the
   caller. Scripts already implement this. Callers that bypass scripts bypass quiet hours.

4. **`input_boolean.notifications_enabled` MUST be defined in YAML** — any helper gated
   by domain automations must exist in a YAML package file, not as a UI-created entity.

5. **Telegram calls MUST use `notify.send_message` with `target: entity_id` structure** —
   not legacy `action: notify.telegram_bot_5527` syntax.

6. **Notification scripts are the boundary for Markdown escaping** — callers pass raw
   strings; scripts escape before Telegram delivery.

7. **All state triggers MUST include `from:` / `not_from:` guards** — `to:` alone fires on
   HA restart when entities restore from `unknown`/`unavailable`. Rule: binary sensors and
   input_booleans use `from: "off"`; state/template sensors use `not_from: [unknown, unavailable]`.

---

## 12. RELATED CONTRACTS

- `ALERTS_CONTRACT.md` — alert pipeline, binary sensor → context sensor → alert entity
- `WATER_CONTRACT.md` — water state machine (governs water_notifications dead trigger)
- `PRESENCE_CONTRACT.md` — presence/trust model (governs presence_notifications routing)
- `POWER_CONTRACT.md` — power alert pipeline feeding notify_power_event
