# HABiesie — Security Domain Living Contract
> **Authoritative reference.** Produced by deep audit 2026-04-13.  
> Update after every structural change to the security package.  
> Read alongside `PROJECT_STATE.md` when working on security.
>
> **2026-08-21 deep drift sweep:** File Inventory (Section 2) was missing 2 of 9 live
> files (`security_alarm.yaml`, `security_history_cleanup.yaml`) — added. Entity
> Reference (Section 3) still listed `sensor.security_intruder_level`, which has been
> removed from live code — corrected. Six issues/recommendations found already fixed but
> never marked done (ISSUE 1, 11, 13; 8.3, 8.4; Sprint checklist Issues 7/8/11/13), one
> found worse than documented (ISSUE 10 — www/ snapshot count grew from 1,871 to 31,812),
> one downgraded from "not consumed" to "consumed but not escalated" (ISSUE 14). A stale
> header comment in `security_automations.yaml` claiming `holiday_mode`/`entertaining_mode`
> "do nothing" (both are actually wired into `sensor.security_correlation`) was also fixed
> in the live YAML. No functional/behavioural code changes — doc-and-comment drift only.

---

## Section 1: System Overview

### Intended Design

A layered event engine that detects movement, classifies it by threat level, captures
evidence (snapshots), and routes notifications. All security state flows through a small
set of locked sensor names that dashboards and automations depend on.

```
NVR motion signal
      │
binary_sensor.camXX_motiondetection   ← raw Hikvision/go2rtc signal
      │   (may fire multiple times per event)
      ▼
binary_sensor.camXX_motion_valid      ← debounced, 15–30s delay_off
(cameras_processing.yaml)
      │
      ▼
binary_sensor.security_{zone}_motion  ← zone aggregation: perimeter / grounds / inside
(security_zones.yaml)
      │
      ├──▶ sensor.security_trigger_camera      ← best active camera (priority list)
      │    (security_logic.yaml)
      │
      ├──▶ sensor.security_movement_confidence ← high/medium/low/none
      │    (security_logic.yaml)
      │
      ├──▶ sensor.security_movement_path       ← current zone (single value)
      │    (security_logic.yaml)
      │
      ├──▶ sensor.security_correlation         ← final event classification
      │    (security_logic.yaml)
      │
      ├──▶ sensor.security_threat_score        ← 0–100
      │    (security_logic.yaml)
      │
      └──▶ sensor.security_threat_level        ← low/elevated/warning/critical
           (security_logic.yaml)
                  │
                  ▼
    automation triggers (security_automations.yaml)
                  │
          ┌───────┴────────┐
          ▼                ▼
   camera.snapshot    script.notify_security_event
   → /config/www/     (notifications/notify_security_events.yaml)
   → input_text.*
```

### Hardware Summary — Camera Fleet (verified 2026-05-17 — 7 NVR + 5 IP)

#### Active NVR cameras (Hikvision DS-7116HGHI-F1 analog, no AI, motion-only)

No AI detection, no per-object classification. Motion signal is pixel-diff only.
go2rtc timeout instability. Being progressively replaced by AcuSense IP cameras.

| Entity | Friendly | Zone |
|--------|----------|------|
| `cam04_car_port_front` | Carport / front-left | grounds_front |
| `cam05_inside_garage` | Garage interior | **inside_garage** (renamed from cam05_front_driveway 2026-05-17) |
| `cam07_front_kitchen` | Side entry / kitchen window | grounds_front |
| `cam09_back_bedroom` | Back / bedroom side | grounds_rear |
| `cam12_back_pond` | Back pond | grounds_rear |
| `cam14_lounge` | Lounge (TV Room) | **inside_main** |
| `cam15_passage` | Bedroom passage | **inside_bedrooms** |

**NVR placeholder slots — removed 2026-05-17:** The 16-channel DVR previously had unused channels appearing in HA as `cam02-future`, `cam03-future`, `cam11-future`, `cam13-future`, `cam16-future` (NO VIDEO devices). These were removed 2026-05-17. NVR roadmap: the NVR itself will eventually be retired in favor of an all-IP camera fleet. No additional analog cameras will be added to this NVR — any new cameras going forward will be IP (ipcam06+).

**Deprecated / removed (DO NOT reintroduce):**

| Entity | Replaced by | Removed |
|--------|-------------|---------|
| `cam01_street_driveway` | ipcam01 + ipcam02 | Deprecated 2026-05-07; entities purged 2026-05-17 |
| `cam06_front_entrance` | ipcam03 (single turret over garage approach) | Physically uninstalled 2026-05-08; entities purged 2026-05-17 |
| `cam10_pool_bar` | ipcam04 | Deprecated 2026-05-07; entities purged 2026-05-17 |

#### Garage zone: camera vs driveway

- **`cam05_inside_garage`** — garage interior camera, mounted inside the garage since 2026-05-07. Watches garage interior activity. Feeds `security_inside_garage_motion`.
- **`ipcam03_driveway`** — driveway approach camera (AI). Watches the driveway between the gate and the garage. Feeds `security_grounds_motion` via `grounds_front`.
- These are distinct signals. cam05 was incorrectly in `grounds_front` 2026-05-08→2026-05-17 as a workaround for the old single-zone inside model. With S2 zone arming gates, the workaround is gone.
- NVR entity `cam05_front_driveway_motiondetection` keeps its hardware name (integration-provided). Our template sensor reads it as `cam05_inside_garage_motion_valid`.
- **UI cosmetic:** Device area in HA still reads "Driveway" — worth updating via Settings → Devices when convenient.

#### Hikvision AcuSense IP Cameras (new fleet — from 2026-05-07)

Full AI detection: person/vehicle classification, region entrance/exit, line crossing, field intrusion.
Entity prefix pattern: `ipcamXX` for all IP cameras (ipcam01–ipcam05) — standardised 2026-05-08.

| Camera | Entity prefix | Zone | Status | Location |
|--------|---------------|------|--------|----------|
| IPCam03_Driveway | `ipcam03_driveway` | Grounds Front | **Active** | Driveway inside gate. regionentrance/exiting switches ON. |
| IPCam04_Pool_Bar | `ipcam04_pool_bar` | Grounds Rear | **Active** | Pool / bar area |
| IPCam02_Street_Driveway_Down | `ipcam02_street_driveway_down` | Perimeter Front | **Active 2026-05-08** | Street level — lower approach. Limited sensors while initialising. |
| IPCam05_Back_Boundary | `ipcam05_back_boundary` | Perimeter Rear | **Active 2026-05-08** | Rear boundary — first active rear perimeter sensor |
| IPCam01_Street_Driveway_Up | `ipcam01_street_driveway_up` | Perimeter Front | **Active 2026-05-08** | Street level — upper approach. regionentrance switch ON. |

#### ipcam01 Smart Event Zone Configuration (verified 2026-05-20)

Accessed via http://10.10.1.11. Current state (observed from camera web UI):

| Rule | Current config | Issue | Recommendation |
|------|---------------|-------|----------------|
| Region Entrance Detection | Enabled, Rule 1. Human+Vehicle. Zone covers right side (gate area). Target Validity: Higher | Zone is large enough that any vehicle near gate triggers entrance. | Acceptable — keep as visitor approach signal |
| Region Exiting Detection | Enabled, Rule 1. Human+Vehicle. **Same zone position as entrance.** | Identical zone → same vehicle triggers both entrance AND exiting | **Disable or move zone** to cover only vehicles retreating FROM gate back down the street. If not needed, disable (currently unused in HA arrival/departure logic) |
| Line Crossing | Enabled, Rule 1. Human+Vehicle. **Direction: A↔B (bidirectional)** | Fires for movement in either direction — no directional signal | Change to **A→B** where B is the gate side. Only fires for objects approaching gate from street. |
| Intrusion (Field) | Enabled, Human+Vehicle, Threshold 2s | Fine for general grounds motion | No change |

#### ipcam03 Smart Event Zone Configuration (verified 2026-05-20)

Accessed via http://10.10.1.12. **Root cause of BUG-S29 identified here.**

| Rule | Current config | Issue | Recommendation |
|------|---------------|-------|----------------|
| Intrusion (Field) | Enabled, **Human only (Vehicle unchecked)**, Threshold 2s | Misses vehicle-only events (car with tinted windows or no visible driver) | **Add Vehicle** to detection targets |
| Line Crossing | Enabled, Human+Vehicle. **Direction: A↔B (bidirectional)** | Fires in both directions → HA `linedetection` fires for both arrival and departure | Change to **A→B** (one direction). Recommend: A = garage side → B = gate side = departure direction; or use two separate rules if hikvision_next exposes them separately |
| Region Entrance | Enabled, Human+Vehicle. **Red zone positioned mid-driveway** | Zone overlaps with Region Exiting zone → a car traversing the driveway in either direction crosses BOTH zones | **Reposition to gate-mouth only** — narrow strip at the top of frame right where the gate opens. Only a car coming THROUGH the gate enters this zone |
| Region Exiting | Enabled, Human+Vehicle. **Red zone overlaps entrance zone position** | Same overlap problem | **Reposition to mid-driveway** — between garage and gate mouth, lower 40% of frame. Only a departing car reversing from garage toward gate crosses this zone. Must NOT overlap entrance zone |

**Target geometry (no-overlap zones):**
```
ipcam03 field of view (gate at top, garage at bottom):
┌─────────────────────────────┐
│  [GATE MOUTH]               │
│  ┌──────────┐               │  ← Region Entrance: narrow strip at gate opening
│  │ ENTRANCE │               │     Arriving car crosses this once coming through gate
│  └──────────┘               │     Departing car is already past this, won't re-enter
│                             │
│     [DRIVEWAY]              │
│  ┌──────────────────────┐   │  ← Region Exiting: mid-driveway strip
│  │     EXITING          │   │     Departing car crosses this as it reverses toward gate
│  └──────────────────────┘   │     Arriving car drives forward, doesn't double back
│                             │
│  [GARAGE / HOUSE END]       │
└─────────────────────────────┘
```

**CRITICAL: the two zones must not overlap.** With the current config they cover the same area, causing both `regionentrance` and `regionexiting` to fire for any vehicle movement (BUG-S29). This is what caused arrival/departure confusion in notifications.

**HA-side implementation:** `security_gate_vehicle_stage1` merged automation. S9 used 90s AP settle delay; **S9b (2026-05-20) reduced to 5s** now zones are fixed — direction now comes from trigger entity (entrance vs exit) which is reliable with non-overlapping zones. AP state used only as fallback if both sensors somehow fire simultaneously.

**Updated ipcam03 config (user applied 2026-05-20):**

| Rule | Change made | Notes |
|------|------------|-------|
| Region Entrance | Repositioned to gate-mouth area (upper-right of frame, small zone) | ✅ No longer overlapping with exit zone |
| Region Exiting | Repositioned to lower driveway near garage end (larger zone) | ✅ Separate from entrance zone |
| Line Crossing | Kept A↔B — positioned between the two zones | General motion between zones; A↔B correct since hikvision_next fires single entity regardless of direction |
| Intrusion (Field) | Human only, threshold reduced 2s→1s | Vehicle NOT added — entrance/exit already cover vehicles; intrusion = person loitering |

**Updated ipcam01 config (user applied 2026-05-20):**

| Rule | Change made |
|------|------------|
| Region Exiting | Disabled |
| Line Crossing | Changed A↔B → A→B (approach direction only) |

#### Street-Down Camera (ipcam02 / pending ipcam06+) — Smart Event Zone Recommendations

Generic recommendations for any street-facing camera covering the lower driveway approach (same position as ipcam02 but applicable to any replacement). These match the ipcam01 pattern adjusted for the different viewing angle:

| Rule | Recommendation | Rationale |
|------|---------------|-----------|
| Intrusion (Field) | Human only, Threshold 2-3s. Zone: full gate approach area on street | Detects loitering person at gate. Vehicle-only detections not needed — entrance handles that |
| Line Crossing | A→B where B = gate side. Human+Vehicle. | Approach-to-gate direction only; bidirectional creates noise with no HA benefit |
| Region Entrance | Small zone at gate approach point (pavement in front of gate). Human+Vehicle. | Visitor/arrival approach signal. Zone should be narrow enough that only someone standing at the gate triggers it, not passing street traffic |
| Region Exiting | **Disable.** | Unused in HA. A "region exit" on a street camera = someone moving away from the gate. Not a useful signal for arrival/departure logic. Generates noise. |

**HA note (ipcam02):** Partially active — `scenechangedetection` works and is included in `ipcam02_street_driveway_down_motion_valid` as a fallback (2026-05-27). AcuSense sensors (fielddetection/linedetection/regionentrance) still not discovered by hikvision_next (BUG-S28). Full camera restart + Smart Event reconfigure + HA re-add attempted 2026-05-28 — still only scenechangedetection. These recommendations apply once AcuSense discovery is resolved.

**Design note (2026-06-29) — perimeter-front cameras structurally cannot alert on departure:** User asked why a 7:05am departure produced no notification from ipcam01/ipcam02. Investigated via recorder DB — confirmed no camera (ipcam01/02/03 or NVR) fired any signal during either gate-open window that morning, so the immediate cause was the cameras genuinely seeing nothing (network/AcuSense flake, or pedestrian/pickup that never crossed a configured zone). But independent of that: ipcam01's Region Exiting is disabled and its Line Crossing is approach-direction-only (table above), and ipcam02's Region Exiting is likewise unused — both by deliberate design (BUG-S29 fix, 2026-05-20). **Perimeter-front cameras will never alert on a departure, even when working correctly** — they only ever signal someone/something approaching the gate from the street. Departure notifications ("🚗 Departure — vehicle leaving") are wired to `binary_sensor.ipcam03_driveway_exit_valid` (the driveway camera, inside the gate — `security_automations.yaml` `security_gate_vehicle_stage1`), not to the perimeter-front cameras. If departure-side perimeter coverage is wanted in future, it requires a new zone/rule on ipcam01/02 facing away from the gate — current config explicitly avoids this (see Region Exiting "Disable" rationale above).

#### Hikvision AcuSense — HA Entity Limitations

**Human vs vehicle separation:** AcuSense cameras DO classify at hardware level. However hikvision_next maps one HA entity per event TYPE, not per detection target. Multiple rules for the same event type (e.g., Rule 1 = Human, Rule 2 = Vehicle, both Region Entrance) still produce one `*_regionentrance` entity in HA.

**Current workaround using different event types:**
- `fielddetection` (Intrusion) → Human only → person loitering in zone
- `regionentrance` / `regionexiting` → Human + Vehicle → arrival/departure
- `linedetection` → Human + Vehicle → general crossing

This gives partial separation: `fielddetection` = person-specific signal; `regionentrance` = any vehicle or person.

**Line crossing direction:** A↔B and A→B both produce the same HA `linedetection` entity — no directional value in HA. Use A→B to reduce false triggers at the camera level (fewer events sent to HA), but don't rely on it for HA directional logic.

**Available sensors per IP camera** (confirmed from entity registry):

| Sensor type | Entity suffix pattern | ipcam01 (street up) | ipcam02 (street down) | ipcam03 (driveway) | ipcam04 (pool bar) | ipcam05 (rear boundary) |
|-------------|----------------------|---------------------|----------------------|---------------------|---------------------|--------------------------|
| `motiondetection` | `binary_sensor.*_motiondetection` | ⚠️ disabled¹ | ⚠️ disabled¹ | ⚠️ disabled¹ | ⚠️ disabled¹ | ⚠️ disabled¹ |
| `regionentrance` | `binary_sensor.*_regionentrance` | ✅ switch ON | ✅ active | ✅ switch ON | switch off | switch off |
| `regionexiting` | `binary_sensor.*_regionexiting` | — | — | ✅ switch ON | switch off | — |
| `linedetection` | `binary_sensor.*_linedetection` | ✅ active | ✅ active | ✅ active | ✅ active | ✅ active |
| `fielddetection` | `binary_sensor.*_fielddetection` | ✅ active | ✅ active | ✅ active | ✅ active | ✅ active |
| `scenechangedetection` | `binary_sensor.*_scenechangedetection` | — | ✅ active | present | — | — |
| `tamperdetection` | `binary_sensor.*_tamperdetection` | — | — | present | — | — |

¹ `motiondetection` entity exists but "Notify Surveillance Center" is unchecked in camera UI — it will not fire. All cameras now use Smart Events (fielddetection + linedetection + regionentrance) as primary motion signal.

**Entrance/exit debounce sensors (wired in cameras_processing.yaml 2026-05-08):**
- `binary_sensor.ipcam03_driveway_entrance_valid` — vehicle/person confirmed in driveway intrusion zone (fielddetection). **S11c 2026-05-22:** changed from regionentrance → fielddetection. regionentrance disabled in camera UI. No longer a Stage 1 trigger (replaced by main_gate_sensor). Still feeds confirmed_human in threat_level sensor.
- `binary_sensor.ipcam03_driveway_exit_valid` — departure from property
- `binary_sensor.ipcam01_street_driveway_up_entrance_valid` — person/vehicle approaching gate from street (primary)
- `binary_sensor.ipcam02_street_driveway_down_entrance_valid` — secondary street approach (may be inactive until ipcam02 initialises)
- `binary_sensor.security_gate_loitering` — **added 2026-07-02 (S17).** Sustained (7s+, `delay_on`) presence on ipcam01 regionentrance, distinct from a quick pass-through. Used only when `staff` (low_trust_present) is on, to tell a person genuinely waiting at the gate from staff walking straight through during their scheduled window. See RUNG 5 below.

### Visitor vs Arrival Logic (updated 2026-05-08)

The gate is a closed structure — `ipcam03_driveway` can only detect motion AFTER the gate is opened.

| Scenario | Sensor(s) active | Classification |
|----------|-----------------|----------------|
| Someone on street approaching gate | ipcam01/02 motion or entrance | **Visitor** (if gate closed) |
| Gate opens + driveway activity | gate_sensor=on + ipcam03 entrance/motion | **Arrival** (family entering) |
| ipcam03 fires with gate closed | ipcam03 motion, gate=off | Potential intruder (not a visitor) |
| Vehicle on street, no driveway | ipcam01/02 only | Vehicle Approaching (perimeter) |
| Vehicle in driveway | ipcam03 motion or entrance | Vehicle In Driveway (inside boundary) |

---

## AcuSense Optimisation Roadmap

The new IP cameras (Hikvision AcuSense) provide far more reliable motion signals than the
NVR analog cameras. All 5 ipcams are now fully migrated to Smart Events.

### Phase 1 — Wired (done 2026-05-07)
- `motiondetection` as initial primary trigger for debounce sensors
- Full snapshot capture pipeline wired in
- `ipcam01` and `ipcam02` active

### Phase 2 — Entrance/exit debounce added (done 2026-05-08)
Added `regionentrance`/`regionexiting` debounce sensors to `cameras_processing.yaml` for:
- `ipcam03_driveway_entrance_valid` + `ipcam03_driveway_exit_valid` (switches confirmed ON)
- `ipcam01_street_driveway_up_entrance_valid` (switch ON)
- `ipcam02_street_driveway_down_entrance_valid` (active 2026-05-10)

Visitor trigger uses entrance_valid as primary; arrival uses ipcam03_entrance_valid for confirmation.

### Phase 3 — Wire ipcam01/ipcam02/ipcam05 (done 2026-05-08)
IPCam01 (street up), IPCam02 (street down), IPCam05 (rear boundary) wired in:
1. Debounce sensors in `cameras_processing.yaml` with `ipcam` prefix
2. Groups updated in `cameras_core.yaml`
3. `security_zones.yaml` perimeter_front uses `ipcam01 OR ipcam02`; perimeter_rear uses `ipcam05`
4. Confidence scoring and trigger camera priority updated in `security_logic.yaml`
5. All entity names standardised to `ipcam01–ipcam05` prefix (renamed from mixed `camip`/`ipcam` 2026-05-08)

### Phase 3b — Smart Events migration (done 2026-05-10)
All 5 ipcams migrated to Smart Events — `motiondetection` "Notify Surveillance Center" disabled
in camera UI for each camera. `motion_valid` debounce sensors in `cameras_processing.yaml` now use:
- `fielddetection` (Intrusion zone — AI-filtered person/vehicle, configurable dwell threshold)
- `linedetection` (Line Crossing — directional trigger)
- `regionentrance` (Region Entrance — where applicable)

This eliminates false triggers from pixel-diff motion (rain, headlights, pool water, small animals).
Each camera's Intrusion zone/Line Crossing was configured in iVMS before disabling motiondetection.
Order of migration: ipcam05 → ipcam04 → ipcam03 → ipcam02 → ipcam01.

### Phase 4 — Per-camera region configuration (Hikvision app)
Configure regions/lines on each camera via Hikvision iVMS or web UI:
- **IPCam03 (driveway)**: Region entrance covering driveway entry point
- **IPCam04 (pool bar)**: Region entrance covering pool area gate/entry
- **IPCam01/02 (street)**: Line detection on pavement (direction: towards gate)
- **IPCam05 (rear boundary)**: Field detection covering rear wall/fence

### Phase 5 — Confidence scoring rethink
Once `regionentrance` is primary:
- Any single AcuSense camera = minimum `medium` confidence (person/vehicle verified at hardware)
- Multiple AcuSense cameras = `high` confidence
- NVR-only camera alone = `low` confidence (retain for backward compat)
- Allows removing the `nobody_home` dependency from intruder classification for AcuSense cameras

---

## Away Mode Interaction (added 2026-12-05 — see CONTEXT_CONTRACT.md "Away Mode")

`security_logic.yaml`'s classification ladder gained one variable, `gardener_only_indoor` (true
when `away_mode` is on, gardener is on site, and neither maid nor the visitor toggle is):
- RUNG 4 (service_person for grounds/inside motion while staff on site) now excludes this case —
  a gardener-only visit does NOT explain motion in the main house or bedroom passage.
- RUNG 8 (critical_intrusion, armed inside zone) and RUNG 8b (holiday escalation) both treat
  `gardener_only_indoor` as equivalent to "no staff" / holiday, so indoor motion during a
  gardener-only visit still escalates to critical.
`security_automations.yaml`'s critical_intrusion push (RUNG 8/8b) now appends a line checking
whether any outdoor IP camera (`ipcam01`–`ipcam05`) was on, or active in the last 5 min, at push
time — "Outdoor IP cameras ALSO saw movement" / "No outdoor IP camera saw anything in 5 min —
check the picture." Per-user design intent: the outdoor-intrusion classifier (RUNG 7) already
requires `grounds_ai` (an AI camera, not NVR-only) before calling `intruder` — this is informational
corroboration text on the separate indoor-breach path, not a new gate.

## Section 2: File Inventory

### Package Files (`packages/security/`)

| File | Purpose |
|------|---------|
| `cameras_core.yaml` | Group definitions: security_perimeter_cameras, security_grounds_front_cameras, security_grounds_rear_cameras, security_inside_house_cameras |
| `cameras_processing.yaml` | Debounce sensors (`camXX_motion_valid`), camera correlation binary sensors, per-camera last event timestamp sensors, trigger-based last_seen_seconds sensors (1-minute update), EZVIZ doorbell integration |
| `security_helpers.yaml` | All input helpers (2026-10-03: + `security_gate_alert_control_enabled` / `security_garage_alert_control_enabled`, see Section 3 "Access Control"): 4 input_boolean, 3 input_number, 5 input_datetime (5th = `security_alerts_morning_reset`, 2026-09-20), 22 input_text (per-camera images + history × 10 cams, plus event tracking) |
| `security_core.yaml` | Binary sensors for boundary_permissive_window, visibility/weather conditions, lighting state; Sensors for security_mode, trust_mode, lighting_intent. **2026-09-17 (see LIGHTING_CONTRACT.md BUG-L25):** `security_visibility_poor`/`security_weather_low_light` gained 10min `delay_on`/`delay_off` — previously an unsmoothed re-read of `weather.openweathermap`'s condition string, flapping on/off every ~10min poll near a condition boundary. **Also 2026-09-17 (BUG-S81):** new `binary_sensor.security_weather_corroborated_clear` — PV-output-vs-Solcast-forecast veto on those same two sensors, added after OpenWeatherMap was live-caught reporting 95% cloud cover during confirmed sun. **Same-session follow-up (BUG-S82):** that new sensor gained its own 2min `delay_on`/`delay_off` after raw PV-power jitter made it flap every 15-90s, reintroducing the exact flapping defect BUG-L25 fixed elsewhere, one layer downstream. **2026-11-18 (BUG-S88):** new `binary_sensor.security_weather_corroborated_dark` — the positive mirror of corroborated_clear (PV far below forecast = genuinely dark), OR'd into `security_lighting_required`/`_allowed` and read directly by `lighting_boundary.yaml`. |
| `security_logic.yaml` | Core logic sensors: event classification, trigger camera selection, correlation engine, movement confidence/path, intruder level, threat score and threat level **+ 2026-09-20 (BUG-S85):** `binary_sensor.security_lounge_family_session`, classifier `camera` attribute, `grounds_ai` in RUNG 7. |
| `security_zones.yaml` | Zone aggregation binary sensors: perimeter front/rear/combined, grounds, external, inside house |
| `security_automations.yaml` | All automations: snapshot capture (×2 overlapping), movement path tracking, event lifecycle start/end, event router, visitor detection, arrival detection, grounds/rear/house motion, rear perimeter, gate open action, visitor-alert Cancel Alert pattern (BUG-S77, 2026-08-31) **+ 2026-09-20 (BUG-S85):** `security_alerts_mute_morning_reset`; router MUTED branch, per-camera image, staff-aware visitor severity. |
| `security_alarm.yaml` | Interface stub for the IDS Hyyp alarm panel integration — documents the expected entity interface, migration target for IDS automations once the integration is wired to HA. Not yet live (IMP-IDS01) — no IDS automations exist anywhere in the repo yet. |
| `security_snapshot_retention.yaml` | **Added 2026-09-25 (ISSUE 10):** `shell_command.purge_www_snapshots` + `automation.security_snapshot_retention_purge` (daily 03:30, 14-day retention, skips helper-referenced files). Backing script: `scripts/purge_www_snapshots.sh` |
| `security_history_cleanup.yaml` | `script.security_history_cleanup` — one-shot manual utility to purge stale bare-filename/`security_`-prefixed camera history `input_text` entries left over from a pre-2026-05-17 automation format. Run manually via Developer Tools; safe to delete once no longer needed. |

| `security_access_control.yaml` | **Added 2026-10-03 (Access Control):** `script.security_access_operate` (the only thing that pulses the gate/garage relays — state-aware, 2 s debounce + follow-up tap rule, relay-release fallback), `script.security_access_verify` (sensor confirmation → warning push), `script.security_manual_gate_pedestrian`, template `cover.main_gate` / `cover.garage_door`, `automation.security_access_control_from_notification`. See Section 3 "Access Control". |

*(11 files live as of 2026-10-03 with `security_access_control.yaml`; 10 as of 2026-09-25 with `security_snapshot_retention.yaml`.)*

*(Added 2026-08-21: both files existed already but were missing from this table —
9 files live in `packages/security/`, this table previously listed only 7. Also note
`CLAUDE.md`'s package summary table says "security/ (7 files)" — same stale count,
not fixed here since that file is out of scope for this contract, flagging for
awareness.)*

### No legacy automations in `automations.yaml`

Grep of `automations.yaml` for security/cam/motion returns **zero matches**. All security
automations are correctly in the package files.

### UI-Created Helpers (from Watchman / entity registry)

No security-domain helpers were found to be UI-created. All are YAML-defined in
`security_helpers.yaml` and `context/context_presence.yaml`.

### Cross-domain helpers that security depends on (defined elsewhere)

| Entity | Defined in | Status |
|--------|-----------|--------|
| `input_boolean.guest_mode` | `packages/context/context_presence.yaml` | OK |
| `input_boolean.low_trust_present` | `packages/context/context_presence.yaml` (as input_boolean) + template binary_sensor | OK |
| `input_boolean.staff_on_site` | `packages/context/context_presence.yaml` | OK (but also a derived binary_sensor) |
| `input_boolean.entertaining_mode` | `packages/context/context_presence.yaml` | OK |
| `input_boolean.holiday_mode` | `packages/context/context_presence.yaml` | OK |
| `input_datetime.low_trust_start` | `packages/context/context_presence.yaml` | **N/A** — superseded 2026-05-17 (S1.3), `boundary_permissive_window` no longer references it at all; not merely restored, design changed. See ISSUE 3. |
| `input_datetime.low_trust_end` | `packages/context/context_presence.yaml` | **N/A** — same as above |
| `input_boolean.arrival_detected` | `packages/presence/presence_helpers.yaml` | OK |
| `binary_sensor.night_confirmed` | `packages/context/context_night.yaml` | OK |
| `binary_sensor.night_early` | `packages/context/context_night.yaml` | OK |
| `binary_sensor.security_night_mode` | `packages/context/context_global.yaml` | OK (= night_confirmed alias) |
| `binary_sensor.anyone_connected_home` | `packages/presence/presence_core.yaml` | OK |
| `binary_sensor.main_gate_sensor` | Hardware / ZHA | OK |
| `weather.home` | OpenWeatherMap integration | **MISSING per Watchman** |
| `input_boolean.openweathermap_api_limited` | context package | OK |
| `sensor.weather_api_health` | context package | OK |

---

## Section 3: Entity Reference (Complete)

### Core Output Sensors (LOCKED — DO NOT RENAME)

| Entity | Type | File | Output States | Consumers |
|--------|------|------|---------------|-----------|
| `sensor.security_trigger_camera` | template sensor | security_logic.yaml | `camera.camXX_...` or `none` | security_automations.yaml, notify script |
| `sensor.security_event_classification` | **trigger-based** template sensor (BUG-S76, 2026-08-23 — was legacy `state:`+`attributes:` template) | security_logic.yaml | idle, arrival, departure, family_movement, service_person, **perimeter_front**, visitor, **gate_activity**, perimeter_threat, **grounds_low_confidence** (BUG-S52, 2026-06-28), intruder, critical_intrusion | security_event_router automation (S3) |
| `binary_sensor.security_inside_garage_motion` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.security_inside_main_motion` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.security_inside_bedrooms_motion` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.inside_garage_armed` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.inside_main_armed` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.inside_bedrooms_armed` | template sensor | security_zones.yaml | on/off | security_event_classification |
| `binary_sensor.family_arriving` | template sensor | presence_confidence.yaml | on/off | security_event_classification |
| `binary_sensor.family_departing` | template sensor | presence_confidence.yaml | on/off | security_event_classification |
| `binary_sensor.all_family_home` | template sensor | presence_confidence.yaml | on/off | security_event_classification |
| `sensor.security_threat_level` | template sensor | security_logic.yaml | low, elevated, warning, critical | security_event_router, lighting reset, security_event_end |
| `sensor.security_threat_score` | template sensor | security_logic.yaml | 0–100 | security_threat_level |
| `sensor.security_movement_confidence` | template sensor | security_logic.yaml | none, low, medium, high | security_grounds_motion condition, security_correlation |
| `sensor.security_movement_path` | template sensor | security_logic.yaml | street, driveway, front_door, side_entry, rear_left, rear_center, rear_right, none | lighting_security.yaml, security_event_router |
| `sensor.security_correlation` | template sensor, `unique_id: security_correlation` (fixed 2026-04-15, ISSUE 12) | security_logic.yaml | family_arrival, visitor, service_visit, intruder, house_intrusion, intruder_high, ignore, none | security_grounds_motion, security_rear_grounds_motion, security_house_motion, `binary_sensor.security_intruder_active` |
| ~~`sensor.security_intruder_level`~~ | **REMOVED** (2026-08-21 doc-drift correction — sensor does not exist in `security_logic.yaml` or anywhere else live; no consumers found repo-wide either. Was already redundant to `sensor.security_threat_level` per ISSUE 13 — the "remove if unused" branch of that issue's fix was evidently taken at some point without a matching doc update.) | — | — | — |
| `sensor.security_mode` | template sensor | security_core.yaml | away, night, home | notify_security_events.yaml |
| `sensor.security_trust_mode` | template sensor | security_core.yaml | scheduled_staff, detected_staff, normal | UI only |
| `sensor.security_lighting_intent` | template sensor | security_core.yaml | ignore, full, area, perimeter | lighting_security.yaml |
| `sensor.security_last_active_camera` | template sensor | cameras_processing.yaml | ipcam02_street_down, ipcam01_street_up, ipcam03_driveway, ipcam04_pool_bar, ipcam05_rear_boundary, cam04_carport, cam05_garage, cam07_kitchen, cam12_pond | UI |

### Debounce Motion Sensors (per-camera)

| Entity | Type | File | Delay Off | Note |
|--------|------|------|-----------|------|
| `binary_sensor.cam04_car_port_front_motion_valid` | template BS | cameras_processing.yaml | 20s | |
| `binary_sensor.cam05_inside_garage_motion_valid` | template BS | cameras_processing.yaml | 25s | Renamed 2026-05-17 from cam05_front_driveway_motion_valid |
| `binary_sensor.cam07_front_kitchen_motion_valid` | template BS | cameras_processing.yaml | 25s | |
| `binary_sensor.cam09_back_bedroom_motion_valid` | template BS | cameras_processing.yaml | 25s | |
| `binary_sensor.cam12_back_pond_motion_valid` | template BS | cameras_processing.yaml | 30s | |
| `binary_sensor.cam14_lounge_motion_valid` | template BS | cameras_processing.yaml | 15s | |
| `binary_sensor.cam15_passage_motion_valid` | template BS | cameras_processing.yaml | 15s | |
| `binary_sensor.cam01_street_driveway_motion_valid` | ~~template BS~~ | cameras_processing.yaml | — | **DEPRECATED 2026-05-07 — commented out; entity registry orphan** |
| `binary_sensor.cam06_front_entrance_motion_valid` | ~~template BS~~ | cameras_processing.yaml | — | **DEPRECATED 2026-05-08 — commented out; entity registry orphan** |
| `binary_sensor.cam10_pool_bar_motion_valid` | ~~template BS~~ | cameras_processing.yaml | — | **DEPRECATED 2026-05-07 — commented out; entity registry orphan** |

### Zone Aggregation Sensors

| Entity | Type | File | Sources | Note |
|--------|------|------|---------|------|
| `binary_sensor.security_perimeter_front_motion` | template BS | security_zones.yaml | ipcam01 OR ipcam02 | Updated 2026-05-08 |
| `binary_sensor.security_perimeter_rear_motion` | template BS | security_zones.yaml | ipcam05_back_boundary | **Fixed 2026-05-08** — was ALWAYS OFF (cam03 never existed) |
| `binary_sensor.security_perimeter_motion` | template BS | security_zones.yaml | perimeter_front OR perimeter_rear | Covers all 3 street/boundary cameras |
| `binary_sensor.security_grounds_motion` | template BS | security_zones.yaml | expand(grounds_front + grounds_rear groups) | grounds_front: cam04/cam07/ipcam03; grounds_rear: cam09/ipcam04/cam12. cam05 removed 2026-05-17 — inside_garage only. |
| `binary_sensor.security_external_motion` | template BS | security_zones.yaml | perimeter OR grounds | |
| `binary_sensor.security_inside_garage_motion` | template BS | security_zones.yaml | cam05_inside_garage_motion_valid | **Added S2 2026-05-17.** Raw (no arming gate). cam05 = garage interior camera. DSC garage zone sensor hooks in S6+. |
| `binary_sensor.security_inside_main_motion` | template BS | security_zones.yaml | cam14_lounge_motion_valid | **Added S2 2026-05-17.** Raw. DSC: lounge/entrance/sunroom/kitchen zone sensors. |
| `binary_sensor.security_inside_bedrooms_motion` | template BS | security_zones.yaml | cam15_passage_motion_valid | **Added S2 2026-05-17.** Raw. DSC: bedroom zone sensors. |
| `binary_sensor.security_inside_house_motion` | template BS | security_zones.yaml | garage OR main OR bedrooms | **Updated S2:** now raw union of three zone sensors. Backward-compatible. Arming gate moved out to classifier. `inside_cameras_armed` / `_passage_armed` booleans remain for snapshot automation logic only. |
| `binary_sensor.inside_garage_armed` | template BS | security_zones.yaml | `inside_garage_armed_manual` | **Added S2.** DSC-ready stub. |
| `binary_sensor.inside_main_armed` | template BS | security_zones.yaml | `inside_main_armed_manual` | **Added S2.** DSC-ready stub. |
| `binary_sensor.inside_bedrooms_armed` | template BS | security_zones.yaml | `inside_bedrooms_armed_manual` | **Added S2. DESIGNED OFF in stay-mode** — bathroom trips suppressed at night. |

### Per-Camera Timestamp Sensors

| Entity | Unique ID | Note |
|--------|-----------|------|
| `sensor.cam04_carport_last_event` | cam04_last_event | Timestamp device_class |
| `sensor.cam05_garage_last_event` | cam05_last_event | Timestamp device_class |
| `sensor.cam07_kitchen_side_last_event` | cam07_last_event | Timestamp device_class |
| `sensor.cam09_rear_bedroom_last_event` | cam09_last_event | Timestamp device_class |
| `sensor.cam12_back_pond_last_event` | cam12_last_event | Timestamp device_class |
| `sensor.cam01_street_last_event` | cam01_last_event | **ORPHAN** — cam01 deprecated; entity registry only |
| `sensor.cam06_entrance_last_event` | cam06_last_event | **ORPHAN** — cam06 removed 2026-05-08 |
| `sensor.cam10_pool_bar_last_event` | cam10_last_event | **ORPHAN** — cam10 deprecated |

**Note: No cam14, cam15 last event sensors defined.**

### Last-Seen Age Sensors (trigger-based, 1-min update)

| Entity | Note |
|--------|------|
| `sensor.cam04_last_seen_seconds` | |
| `sensor.cam05_last_seen_seconds` | |
| `sensor.cam07_last_seen_seconds` | |
| `sensor.cam09_last_seen_seconds` | |
| `sensor.cam12_last_seen_seconds` | |
| `sensor.cam14_last_seen_seconds` | |
| `sensor.cam15_last_seen_seconds` | |
| `sensor.cam01_last_seen_seconds` | **ORPHAN** — cam01 deprecated; entity registry only |
| `sensor.cam06_last_seen_seconds` | **ORPHAN** — cam06 removed |
| `sensor.cam10_last_seen_seconds` | **ORPHAN** — cam10 deprecated |

### Input Helpers (security_helpers.yaml)

| Entity | Type | Max | Purpose |
|--------|------|-----|---------|
| `input_boolean.security_system_enabled` | boolean | — | Master on/off switch |
| `input_boolean.unknown_entry_event` | boolean | — | Unknown entry flag |
| `input_boolean.security_event_active` | boolean | — | Active event flag (write-back from automations) |
| `input_boolean.security_alert_active` | boolean | — | Alert active flag (consumed by alerts domain) |
| `input_boolean.security_visitor_alerts_suppressed` | boolean | — | **Added 2026-08-31 (BUG-S77), dashboard entry added 2026-09-02** (BUG-S77 shipped the helper but never wired it into any dashboard — found missing when user asked where it was). Manual dashboard mute, `visitor` router branch only — arrival/departure/intruder/perimeter_threat unaffected. Lives in the Operations → Security dashboard's "Camera System Control" entities card. |
| `input_boolean.visitor_alert_snoozed` | boolean | — | **Added 2026-08-31 (BUG-S77).** Per-cycle mute set by the "Cancel Alert" action button on a Visitor-at-gate push/Telegram message; auto-clears via `security_visitor_alert_snooze_reset` (10min gate-quiet OR `staff_on_site` off). Not meant to be toggled by hand. `initial:` removed 2026-09-25 (Rule 5b audit) so an active snooze survives a restart. |
| `counter.security_grounds_low_confidence_count` | counter | — | **Added 2026-07-17 (IMPROVEMENT-S67).** Consecutive `grounds_low_confidence` firings; reset by `security_reset_grounds_low_confidence_counter` after 15min grounds-quiet. Drives the daytime warning→information downgrade. |
| `input_number.perimeter_open_escalation_minutes` | number | 1–60 | Escalation timeout |
| `input_number.house_entry_escalation_minutes` | number | 1–60 | Escalation timeout |
| `input_number.door_warning_escalation_minutes` | number | 1–240 | Door alert escalation |
| `input_datetime.last_security_event` | datetime | — | Cooldown reference |
| `input_datetime.last_intruder_event` | datetime | — | Cooldown reference |
| `input_datetime.last_visitor_event` | datetime | — | Cooldown reference |
| `input_datetime.security_alerts_morning_reset` | datetime (time only) | — | **Added 2026-09-20 (BUG-S85).** Time of day (default 06:00, `initial:` deliberately kept — rarely-tuned setting) at which `security_alerts_mute_morning_reset` restores the three mute toggles. |
| `input_datetime.security_event_start` | datetime | — | Event lifecycle tracking |
| `input_text.security_event` | text | 255 | Last event description |
| `input_text.security_last_motion_camera` | text | 255 | Last camera entity_id |
| `input_text.security_last_motion_image` | text | 255 | Path to latest snapshot |
| `input_text.door_alert_last_open` | text | 255 | Alerts domain helper |
| `input_text.security_motion_sequence` | text | 255 | Camera ID path (append-only, capped 5) |
| `input_text.security_last_path` | text | 255 | Zone name path (append-only, capped 5) |
| `input_text.security_event_images` | text | 255 | Image buffer, 3 entries max |
| `input_text.security_event_active_id` | text | 50 | Active event timestamp ID |
| `input_text.security_event_session` | text | 255 | Pipe-delimited session (overflows) |
| `input_text.cam04_car_port_front_images` | text | 255 | Per-cam image buffer |
| `input_text.cam05_inside_garage_images` | text | 255 | Per-cam image buffer (renamed 2026-05-17 from cam05_front_driveway_images) |
| `input_text.cam07_front_kitchen_images` | text | 255 | Per-cam image buffer |
| `input_text.cam09_back_bedroom_images` | text | 255 | Per-cam image buffer |
| `input_text.cam12_back_pond_images` | text | 255 | Per-cam image buffer |
| `input_text.cam14_lounge_images` | text | 255 | Per-cam image buffer |
| `input_text.cam15_passage_images` | text | 255 | Per-cam image buffer |
| `input_text.ipcam01_street_driveway_up_images` | text | 255 | Per-cam image buffer |
| `input_text.ipcam02_street_driveway_down_images` | text | 255 | Per-cam image buffer |
| `input_text.ipcam03_driveway_images` | text | 255 | Per-cam image buffer |
| `input_text.ipcam04_pool_bar_images` | text | 255 | Per-cam image buffer |
| `input_text.ipcam05_back_boundary_images` | text | 255 | Per-cam image buffer |
| `input_text.cam04_car_port_front_history` | text | 255 | Per-cam snapshot history |
| `input_text.cam05_inside_garage_history` | text | 255 | Per-cam snapshot history (renamed 2026-05-17 from cam05_front_driveway_history) |
| `input_text.cam07_front_kitchen_history` | text | 255 | Per-cam snapshot history |
| `input_text.cam09_back_bedroom_history` | text | 255 | Per-cam snapshot history |
| `input_text.cam12_back_pond_history` | text | 255 | Per-cam snapshot history |
| `input_text.cam14_lounge_history` | text | 255 | Per-cam snapshot history |
| `input_text.cam15_passage_history` | text | 255 | Per-cam snapshot history |
| `input_text.ipcam01_street_driveway_up_history` | text | 255 | Per-cam snapshot history |
| `input_text.ipcam02_street_driveway_down_history` | text | 255 | Per-cam snapshot history |
| `input_text.security_image_perimeter_front` | text | 255 | **Added S8 2026-05-19.** Last snapshot from ipcam01/02 — router reads this for visitor/perimeter_threat events |
| `input_text.security_image_perimeter_rear` | text | 255 | **Added S8 2026-05-19.** Last snapshot from ipcam05 (rear boundary) |
| `input_text.security_image_grounds_front` | text | 255 | **Added S8 2026-05-19.** Last snapshot from ipcam03/cam04/cam07 — router reads for arrival/departure events |
| `input_text.security_image_grounds_rear` | text | 255 | **Added S8 2026-05-19.** Last snapshot from ipcam04/cam09/cam12 |
| `input_text.security_image_inside_garage` | text | 255 | **Added S8 2026-05-19.** Last snapshot from cam05 (garage interior) |
| `input_text.security_image_inside_main` | text | 255 | **Added S8 2026-05-19.** Last snapshot from cam14 (lounge) |
| `input_text.security_image_inside_bedrooms` | text | 255 | **Added S8 2026-05-19.** Last snapshot from cam15 (passage) |

### Condition / Context Sensors (security_core.yaml)

| Entity | Purpose | Note |
|--------|---------|------|
| `binary_sensor.boundary_permissive_window` | True during maid/guest window | ✅ Fixed S1.3 2026-05-17 — now uses `low_trust_present OR guest_mode OR boundary_permissive_override` |
| `binary_sensor.security_visibility_poor` | Weather poor visibility | 10min delay_on/off (BUG-L25) + PV-corroboration veto (BUG-S81), both 2026-09-17 |
| `binary_sensor.security_weather_low_light` | Weather low light — `fog` only, not plain `cloudy` (narrowed 2026-09-17, BUG-S84 — was "somewhat overcast", now genuinely "poor visibility from fog/mist") | 10min delay_on/off (BUG-L25) + PV-corroboration veto (BUG-S81), both 2026-09-17 |
| `binary_sensor.security_weather_corroborated_clear` | Actual PV output tracking Solcast's forecast closely (>60% of `solcast_pv_forecast_power_now`, above a 200W floor) — genuine sun regardless of what the weather API claims | **New 2026-09-17 (BUG-S81)** — veto-only input to the two rows above |
| `binary_sensor.security_weather_corroborated_dark` | Daytime sky genuinely dark per our own PV: forecast >800W → PV <15% of forecast AND SOC <98% (curtailment guard); forecast ≤800W → hold-only while PV <300W; `night_early` on → off. 10min delay_on/off | **New 2026-11-18 (BUG-S88)** — the positive mirror of corroborated_clear. Independent of OWM, so it also counts when the API is limited/stale. Feeds `security_lighting_required`, `security_lighting_allowed`, `boundary_security_on` (trigger + reason text) and `entrance_down_lights_daytime_low_light`. Doesn't come back after a reload/restart in the middle of a storm (the hold branch needs `this.state`=on) until PV is <15% of forecast again with forecast >800W |
| `binary_sensor.security_lighting_required` | Lighting should be on | |
| `binary_sensor.security_lighting_allowed` | Lighting permitted (night/bad weather) | ✅ Fixed 2026-04-15 (Issue #4, doc-drift corrected 2026-09-17 — this row still said "BROKEN" three years after the fix) |
| `binary_sensor.security_lighting_suppressed` | Guest/entertaining mode active | |
| `binary_sensor.security_low_trust_active` | Maid/gardener/contractor present | |
| `binary_sensor.security_lounge_family_session` | ON while a lounge (cam14) walk started in the bedroom passage (cam15 fired first); latches while cam14 keeps firing, drops 5 min after the last cam14/cam15 activity | **New 2026-09-20 (BUG-S85)** (`security_logic.yaml`). Consumed by classifier RUNG 2.5 and threat_level rule 1b only — both already require family home, so it never affects the nobody-home path. Not "direction": NVR channels give no direction data. |

---

### Access Control — Main Gate + Garage Door (added 2026-10-03)

Sonoff smart switches (eWeLink custom integration, LAN+cloud) wired as dry-contact push
buttons into the motor controllers. Relays carry no position — position comes from the
contact sensors. **Every relay pulse goes through `script.security_access_operate`;
never call the `switch.*` entities directly from new code.**

| Entity | Role |
|---|---|
| `switch.smart_switch_main_gate` | Main gate trigger (CK-BL602-4SW-AY). Inching (auto-off ~0.2–1 s) confirmed from history 2026-10-03. WiFi RSSI −98 dBm — marginal. |
| `switch.smart_switch_main_gate_ped` | Main gate pedestrian trigger (CK-BL602-4SW-HS). Inching confirmed. RSSI −92 dBm. |
| `switch.smart_switch_garage` | Garage door trigger (CK-BL602-4SW-HS). Added 18:26 2026-10-03, **never pulsed yet** — relay inching unconfirmed (verify script releases it if still on 12 s after a pulse). RSSI −44 dBm. **Garage motor settings** (motor app, user screenshot 2026-10-03): trigger TRG2 on IO 5, Standard mode, open position 4.24 m, 26 m/min open/close, **Autoclose ON, delay 00:08** (door closes itself 8 s after fully open), pre-open/pre-close delays disabled, PIRAC off. Consequences: the "left open" alerts rarely fire for the garage; a verify check for "open" relies on the DW2 sensor reporting during the short open window. |
| `select.smart_switch_*`, `switch.smart_switch_*_detach`, `_led`, `sensor.smart_switch_*_{rssi,action,connection,host,bssid,stamac}` | Integration extras: power-on state (`off`/`on`/`stay` — keep `off`), relay-detach mode (`unknown`, unused), LED, diagnostics. Not used by logic except RSSI in the failure message. |
| `binary_sensor.main_gate_sensor` / `binary_sensor.garage_door_sensor` | Position source (gate sensor flips ~0.1 s after a pulse; closes ~13 s later). |
| `script.security_access_operate` | Fields `target` (gate/pedestrian/garage), `command` (open/close/stop/toggle), `source`. **Motor is a toggle sequence (open → stop → close), motor autocloses 8 s after fully open (motor setting, not relay inching).** Refuses: close when already closed, open when already open *unless* it is a follow-up tap, relay unavailable, sensor not on/off, <2 s since the last pulse for the group (debounce; gate+pedestrian share one, garage has its own — 2026-10-03 revision replaced the original 8 s cooldown, which blocked the same phone from tapping again to stop/close). **Follow-up rule:** an `open` while the sensor already reads open and the last pulse was ≤ `input_number.security_access_repeat_window_seconds` (15 s) ago is sent as another pulse — same notification button tapped again = stop, again = close. `stop`/`toggle` always pulse. Pedestrian `close`/`stop` use the main trigger (the two inputs are independent triggers into one controller and work on each other's movement). Faults (relay offline, sensor unknown) push a warning; already-open/closed/cooldown are logbook only. mode: queued. |
| `script.security_access_verify` | Fire-and-forget after each pulse. First releases the relay if still on 12 s later (safety net for a switch without inching — only if no newer pulse). Then waits 20 s (gate open) / 45 s (gate close) / 30 s (garage open) / 60 s (garage close) for the sensor; an open counts as confirmed if the sensor reads open OR has changed at all since the pulse (garage motor autocloses 8 s after fully open — ~18 s open window — so a slow DW2 sensor can report open→closed before the check looks); on timeout snapshots (ipcam03 / cam04) and pushes "⚠️ … didn't open/close" with a Close button. Stops/follow-up pulses are not verified, and a newer press (compared via the `security_access_last_pulse_*` timestamp) suppresses the warning. A close sent while the motor is still opening usually stops it — the message says to send Close again. |
| `script.security_manual_gate_pedestrian` | One-tap pedestrian open (dashboard / CarPlay / Siri). |
| `cover.main_gate` (device_class gate), `cover.garage_door` (device_class garage) | Template covers — state from the sensor, open/close via the engine. Intended for the HA app, CarPlay, widgets, Watch, Assist. Unavailable if relay or sensor unavailable. |
| `input_boolean.security_gate_alert_control_enabled` | "Allow Gate Control from Alerts" — gates the gate buttons on notifications AND refuses stale taps. No `initial:` (Rule 5b). Turned ON 2026-10-03. |
| `input_boolean.security_garage_alert_control_enabled` | Same for garage (user turned it on 2026-10-03). |
| `input_boolean.security_pedestrian_alert_control_enabled` | "Allow Pedestrian Gate Control from Alerts" (added 2026-10-03; user turned it ON the same day). Visitor alerts show Open Main Gate / Open Pedestrian Gate according to which toggles are on. Close Gate needs either gate toggle. |
| `input_number.security_access_repeat_window_seconds` | Follow-up tap window, 5–60 s, default 15 (setting — `initial:` OK). |
| `input_datetime.security_access_last_pulse_gate` / `_garage` | Last pulse timestamp per group — debounce + verify supersession. Live state, no `initial:`. |
| `automation.security_access_control_from_notification` | Handles phone actions `OPEN_GATE`, `OPEN_GATE_PEDESTRIAN`, `CLOSE_GATE`, `OPEN_GARAGE`, `CLOSE_GARAGE` and Telegram `/open_gate`, `/open_gate_pedestrian`, `/close_gate`, `/open_garage`, `/close_garage`. Checks the permission toggle; refused taps get a warning push + Telegram callback answer. |

**Where the buttons appear** (built by `script.notify_security_event` from live state at
send time — field `access_controls`, or legacy `gate_control: true` = `["gate"]`):
- Visitor at gate / Activity on front perimeter / Gate open — vehicle in driveway
  (`security_event_router`, `gate_control: true`) → Open Gate + Pedestrian (gate closed) or
  Close Gate (gate open).
- Notify Gate Opened, Route Door Alert Repeat Reminder → Close Gate (while open).
- Route Door Sustained-Open Escalation, House Secured Check (bedtime + everyone-left) →
  Close Gate and/or Close Garage for whichever is open.
- Buttons only on warning/critical pushes (info pushes carry no actions). iOS buttons set
  `authenticationRequired: true` (Face ID before a lock-screen tap runs). Android tablets
  show at most 3 buttons; caller buttons (Cancel Alert) come first.

**Dashboard:** Operations → Security, cards "🚪 Main Gate Control" (cover with open/stop/close,
Pedestrian OPEN, gate sensor, gate + pedestrian permission toggles) and "🚗 Garage Control" (cover,
garage door + garage security gate sensors, permission toggle). Switch WiFi rows are `conditional`
rows — shown only when RSSI < −85 dBm or unavailable. Home dashboard (`dashboard-overview` → Home,
under "Physical Entry Status"): "🚪 Gate & Garage Control" tiles — tap = `cover.toggle` (with
confirmation), hold = `cover.stop_cover`; Pedestrian tile tap = pedestrian open, hold = stop gate;
conditional weak-WiFi tile. Replaced the "(Future)" placeholders 2026-10-03 (the old "Gate Control" toggle was
bound to `input_boolean.arrival_detected`, the old gate row to the nonexistent
`switch.smart_gate_switch`).

**Not built (deliberately):** no auto-open on arrival and no auto-close on departure —
both actuate a gate with nobody confirming the driveway is clear.
`input_boolean.arrival_gate_control_enabled` (presence_helpers.yaml, added 2026-02-05 with
`arrival_camera_capture_enabled`) was **DELETED 2026-10-03**: an exhaustive file scan found only its
definition, one row on the Operations Presence view "Presence Controls" card, and registry/restore
entries — never read by any automation, template, script, pyscript or label enumeration. Arrival
detection never used it: `security_gate_vehicle_stage1` / `security_arrival_stage2_confirm` (gate
sensor + ipcam01 direction + AP roaming) and `presence_boundary_resolver` (sets
`input_boolean.arrival_detected`) run regardless. (`arrival_camera_capture_enabled` is likewise
unread by code — dashboard row only — left in place, not asked to remove.)

## Section 4: Data Flow Map

### Snapshot Capture Flow (Currently Broken — Dual Path)

```
binary_sensor.camXX_motion_valid → on
         │
         ├── [Path A] security_capture_each_camera_motion
         │   mode: parallel (fires for ALL cameras simultaneously)
         │   1s delay
         │   camera.snapshot → /config/www/cam05_front_driveway_TIMESTAMP.jpg
         │   → input_text.cam05_front_driveway_history (appends "cam05_TIMESTAMP")
         │
         └── [Path B] sensor.security_trigger_camera changes
             (picks BEST active camera by priority+recency)
             │
             └── security_capture_best_snapshot
                 mode: restart
                 2s delay
                 camera.snapshot → /config/www/security_cam05_front_driveway_TIMESTAMP.jpg  ← ORPHAN (nothing reads this)
                 camera.snapshot → /config/www/security_latest.jpg  ← global latest
                 → input_text.security_last_motion_image = "/local/security_latest.jpg?v=TIMESTAMP"
                 → input_text.cam05_front_driveway_history (appends "cam05_TIMESTAMP")  ← DUPLICATE write to same entity
                 → input_text.security_event_images (3-entry rolling buffer)
                 → input_text.security_event_session (session entries: "cam05,/local/cam05_TIMESTAMP.jpg,HH:MM:SS")
                 → input_text.security_last_motion_camera = "camera.cam05_front_driveway"
                 → input_text.security_motion_sequence (cam ID path, capped 5)
```

**Result:** Two snapshot files per event. `security_cam*` files are unreferenced orphans.
History entities receive duplicate writes. `security_event_session` stores paths to files
created by Path A (`cam05_TIMESTAMP.jpg`), NOT Path B (`security_cam05_TIMESTAMP.jpg`).

### Notification Flow

```
Motion event → zone aggregation → security_correlation sensor
                                           │
              ┌────────────────────────────┼──────────────────────────┐
              ▼                            ▼                          ▼
  security_grounds_motion        security_rear_grounds_motion   security_house_motion
  (trigger: correlation==intruder) (trigger: correlation==intruder)  (trigger: correlation==intruder)
         │                                 │                          │
         ALL THREE fire simultaneously → TRIPLE NOTIFICATIONS for same event
         │
         └── script.notify_security_event (severity from sensor.security_threat_level)
              → notify.STD_Information / STD_Warning / STD_Critical
              → notify.telegram_bot_5527

SOLE PATH after S3 (2026-05-17) + S7 (2026-05-18) + S8 (2026-05-19):
  security_event_router (trigger: sensor.security_event_classification state change)
    → dispatches by classifier output:
        arrival/departure     → logbook only (stage1/stage2 own notifications)
        service_person        → logbook only, silent (staff/grounds/inside motion, AND staff
                                 passing straight through the gate without loitering — S17 2026-07-02)
        visitor               → script.notify_security_event (critical, ALWAYS — S17 2026-07-02,
                                 BUG-S54 — was conditional on allhome/anyhome; flat 30s cooldown)
        perimeter_threat      → script.notify_security_event (warning)
        intruder              → script.notify_security_event (critical)
        critical_intrusion    → script.notify_security_event (critical)
    → severity: 'information'/'warning'/'critical' (NOT 'info')
    → image: zone-aware lookup via zone_label attribute (S8 BUG-S22/S23 fix):
        'perimeter front' → input_text.security_image_perimeter_front
        'perimeter rear'  → input_text.security_image_perimeter_rear
        'grounds'         → input_text.security_image_grounds_front
        'gate'            → input_text.security_image_grounds_front
        'garage'          → input_text.security_image_inside_garage
        'main house'      → input_text.security_image_inside_main
        'bedroom passage' → input_text.security_image_inside_bedrooms
        fallback          → input_text.security_last_motion_image (global)

Two-stage arrival/departure (S11b — updated 2026-05-22):
  security_gate_vehicle_stage1 (arrival) → fires on binary_sensor.main_gate_sensor ON
    condition: ipcam01 fired within 180s (vehicle from street = arrival) [extended 120→180s 2026-05-23]
  security_arrival_stage1 FALLBACK trigger (added 2026-07-01): ipcam01_street_driveway_up_entrance_valid → on
    condition: gate_recent (gate opened < 60s ago) AND NOT exit_recent (ipcam03 exit_valid NOT recent)
    mode: single → silently dropped if gate trigger already running Stage1
    handles car-fires-after-gate scenario (remote opened before camera zone detected approach)
  security_gate_vehicle_stage1 (departure) → fires on ipcam03_driveway_exit_valid
    condition: gate opened without recent ipcam01 (car reversing = departure)
  security_arrival_stage2_confirm  → 3.5min delay, AP delta confirms who arrived
  security_departure_stage2_confirm → 3.5min delay, AP delta confirms who left

  Note: ipcam03 Region Entrance disabled (2026-05-22). ipcam03 entrance_valid NOT a Stage1 trigger.
  ipcam03 line crossing set to driveway→gate direction (departure only).

  **Severity (updated 2026-07-06):** all 4 Stage1/Stage2 arrival/departure
  `script.notify_security_event` calls (Stage1 gate-open arrival, Stage1 gate-open departure,
  Stage2 arrival confirmed, Stage2 departure confirmed) changed from `severity: "information"`
  to `"warning"` — always audible (bypasses quiet hours, gets the shared warning-tier sound
  per NOTIFICATIONS_CONTRACT.md), per explicit user request. The separate "Dogs home alone?"
  departure prompt is unaffected and stays `critical`.
  ipcam01 entrance_valid IS a Stage1 fallback trigger (added 2026-07-01 — see above).

Deleted in S3: security_grounds_motion, security_rear_grounds_motion,
security_house_motion, security_visitor, security_arrival_detected.
```

### Event Lifecycle

```
sensor.security_trigger_camera changes (any camera fires)
    │
    ▼
security_event_start
  condition: security_event_active_id is empty
  → sets input_text.security_event_active_id = timestamp
  → sets input_datetime.security_event_start = now()

[event in progress — snapshots, notifications fire]

sensor.security_threat_level == "low" for 2 minutes
    │
    ▼
security_event_end
  → clears input_text.security_event_active_id = ""
  → clears input_text.security_event_session = ""
```

---

## Section 5: Cross-Domain Interface

### What Security CONSUMES (inputs from other domains)

| From Domain | Entity | Used For |
|-------------|--------|---------|
| Presence | `binary_sensor.anyone_connected_home` | Classification: intruder vs family |
| Presence | `binary_sensor.low_trust_present` | Suppress intruder alerts during staff hours |
| Presence | `binary_sensor.staff_on_site` | Trust filtering (maid/gardener) |
| Presence | `input_boolean.guest_mode` | Suppress alerts, permissive window |
| Presence | `input_boolean.holiday_mode` | Escalate to intruder_high (but no automation for this state) |
| Presence | `input_boolean.entertaining_mode` | Ignore grounds motion |
| Presence | `input_boolean.contractor_on_site` | Trust filtering |
| Presence | `input_boolean.arrival_detected` | Written TO by security (see outputs) |
| Context | `binary_sensor.security_night_mode` | Threat score +20 at night |
| Context | `binary_sensor.night_confirmed` | Security mode = night |
| Context | `binary_sensor.night_early` | Lighting allowed gate |
| Context | `input_boolean.openweathermap_api_limited` | Weather API health fallback |
| Context | `sensor.weather_api_health` | Weather API health check |
| Context | `input_datetime.low_trust_start` | No longer used — boundary permissive window rebuilt 2026-05-17 (ISSUE 3) |
| Context | `input_datetime.low_trust_end` | No longer used — same as above |
| Power | `sensor.inverter_pv_power` | PV-vs-forecast weather corroboration (`corroborated_clear` BUG-S81 2026-09-17, `corroborated_dark` BUG-S88 2026-11-18) — first Power→Security dependency, see SYSTEM_CONTRACT.md |
| Power | `sensor.solcast_pv_forecast_power_now` | Forecast-for-right-now denominator for the same two corroboration sensors |
| Power | `sensor.inverter_battery_soc` | `corroborated_dark` curtailment guard (BUG-S88, 2026-11-18) — a full battery throttles PV to load, which otherwise reads as false darkness in bright sun |
| Hardware | `binary_sensor.main_gate_sensor` | Arrival/visitor detection, correlation |
| Hardware | `weather.home` | Visibility sensors (MISSING per Watchman) |
| Notifications | `script.notify_security_event` | All outbound notifications |

### What Security PROVIDES (public API to other domains)

| To Domain | Entity | Meaning |
|-----------|--------|---------|
| Lighting | `sensor.security_lighting_intent` | ignore / perimeter / area / full |
| Lighting | `sensor.security_movement_path` | Current active zone |
| Lighting | `binary_sensor.security_lighting_required` | Lighting should be on |
| Lighting | `binary_sensor.security_lighting_allowed` | Lighting permitted (night/weather) |
| Lighting | `binary_sensor.security_weather_corroborated_dark` | PV-confirmed dark daytime sky (BUG-S88, 2026-11-18) — read directly by `lighting_boundary.yaml`, not just via the two rows above |
| Lighting | `sensor.security_threat_level` | Drives lighting reset after event |
| Alerts | `input_boolean.security_alert_active` | Alert active flag |
| Presence | `input_boolean.arrival_detected` | Security writes ON when arrival gate+camera event fires |
| Any | `binary_sensor.security_perimeter_motion` | Someone at the street |
| Any | `binary_sensor.security_grounds_motion` | Someone in the grounds |
| Any | `binary_sensor.security_inside_house_motion` | Someone inside |
| Any | `sensor.security_threat_level` | Current threat level |
| Any | `sensor.security_event_classification` | Event type classification |

---

## Section 6: Known Issues (Prioritised)

---

### ISSUE 1 — Duplicate snapshot files (confirmed)
**Priority: HIGH | Risk to fix: LOW | ✅ FIXED (Option A) — doc-drift correction 2026-08-21**

**Confirmed live:** `security_capture_best_snapshot`'s `filename_cam` in
`security_automations.yaml` is now `/config/www/{{ cam_id }}_{{ timestamp }}.jpg` — no
`security_` prefix. The old `security_{{ cam_id }}...` lines are present only as
commented-out remnants. `ls www/ | grep -c '^security_cam'` → **0** live — the orphan
duplicate-file class this issue was about no longer exists. This was Option A from the
Fix section below, not Option B. The retention/cleanup follow-up ("Also needed") is
tracked separately as ISSUE 10 — fixed 2026-09-25 (see that entry).

**Symptom:** Every motion event creates two snapshot files:
- `security_cam05_front_driveway_TIMESTAMP.jpg` (security_ prefix)
- `cam05_front_driveway_TIMESTAMP.jpg` (no prefix)

Total in www/: 1,178 `security_*` files + 693 plain `camXX_*` files = 1,871 files, no cleanup.

**Root cause:** Two automations both fire on every motion event:
1. `security_capture_each_camera_motion` — triggers on `*_motion_valid → on`, writes `cam05_TIMESTAMP.jpg`
2. `security_capture_best_snapshot` — triggers on `sensor.security_trigger_camera` change, writes `security_cam05_TIMESTAMP.jpg`

The `security_cam*` files are **unreferenced orphans** — nothing reads `security_cam*.jpg` paths.
Session entries and history use the plain `cam*` naming. The `security_` prefix on the saved file
is a code bug (leftover from a prior naming migration).

**Fix:**
Option A (minimal): Remove the `security_` prefix from `filename_cam` in `security_capture_best_snapshot`,
making it `filename_cam: "/config/www/{{ cam_id }}_{{ timestamp }}.jpg"`. Then the file matches
what `security_capture_each_camera_motion` also saves — still two saves, but same name, so second
write overwrites with slightly fresher frame (the +1s benefit).

Option B (correct): Remove `security_capture_best_snapshot` entirely. Let
`security_capture_each_camera_motion` handle all per-camera saves. Add a separate
"best camera" automation that only writes `security_latest.jpg` and updates
`input_text.security_last_motion_image`. Remove the history/session writing from
the best-snapshot automation since `security_capture_each_camera_motion` already
writes history.

**Also needed:** A retention/cleanup script to remove snapshots older than N days.
Current 1,871 files will grow without bound.

---

### ISSUE 2 — Triple notification on `sensor.security_correlation == "intruder"`
**Priority: HIGH | Status: ✅ RESOLVED 2026-05-17 (S3)**

**Symptom:** When grounds motion fires with `correlation = intruder`, three automations
fired simultaneously: `security_grounds_motion`, `security_rear_grounds_motion`, and
`security_house_motion`. All three sent separate notifications for the same event.

**Root cause:** All three automations triggered on `sensor.security_correlation to: "intruder"`.

**Band-Aid applied 2026-04-16:** Dedup gate via `binary_sensor.security_intruder_active`
(`delay_off: 30s`) + zone conditions on each automation. This eliminated the simultaneous
triple-fire but the three automations were still parallel notification paths.

**Architectural fix applied 2026-05-17 (S3):** All three automations deleted. Notification
now solely through `security_event_router` which reads `sensor.security_event_classification`
(S2 presence-first classifier). Two-stage arrival/departure automations replace
`security_arrival_detected`. Visitor branch absorbed into router.

*Automations deleted: security_grounds_motion, security_rear_grounds_motion,
security_house_motion, security_visitor, security_arrival_detected.*

---

### ~~ISSUE 3~~ — `binary_sensor.boundary_permissive_window` always false
**Priority: HIGH | Risk to fix: LOW | ✅ FIXED 2026-05-17 (S1.3 rebuild)**
**Doc-drift correction 2026-07-08:** this entry, the Section 7 Watchman notes for
`low_trust_start`/`low_trust_end`, and the Sprint 1 checklist line below were all left
unmarked after the fix actually shipped — found and closed out during an unrelated
PRESENCE_CONTRACT.md BUG-P17 session. The Section 2 and Section 5 entity tables already
had this correct (see `binary_sensor.boundary_permissive_window` there).

**Was:** The sensor always returned `false` unless `guest_mode` was on — read from
`input_datetime.low_trust_start`/`low_trust_end`, both commented out in
`context_presence.yaml`, so the maid/staff window was never recognised.

**Fix applied:** Not either of the two options originally proposed below (restoring the
two datetimes, or swapping to maid/gardener start/end) — a full rebuild instead, per
PRESENCE_CONTRACT.md BUG-P03: `security_core.yaml` now defines it as
`binary_sensor.low_trust_present OR input_boolean.guest_mode OR
input_boolean.boundary_permissive_override`. `low_trust_start`/`low_trust_end` are not
referenced anywhere in `packages/` anymore — the design no longer needs them, they are
not merely "restored."

<details>
<summary>Original (superseded) fix proposal, kept for history</summary>

**Root cause:** The sensor in `security_core.yaml:31` reads from
`input_datetime.low_trust_start` and `input_datetime.low_trust_end`, but these are
commented out in `context_presence.yaml:60-67`. Watchman confirms both are missing.

**Fix:** Either:
A) Uncomment `low_trust_start` and `low_trust_end` in `context_presence.yaml`
B) Rewrite `boundary_permissive_window` to use `input_datetime.maid_start`/`maid_end`
   and `input_datetime.gardener_start`/`gardener_end` which DO exist
</details>

---

### ISSUE 4 — `binary_sensor.security_lighting_allowed` always false
**Priority: HIGH | Risk to fix: LOW | ✅ FIXED 2026-04-15**

**Symptom:** Security lighting triggers never fire via the allowed-gate because
`security_lighting_allowed` returns false (except at night).

**Root cause:** `security_core.yaml` referenced:
- `binary_sensor.security_poor_visibility` (doesn't exist)
- `binary_sensor.security_low_light_weather` (doesn't exist)

The actual entity IDs are:
- `binary_sensor.security_visibility_poor`
- `binary_sensor.security_weather_low_light`

**Fix:** Two string replacements applied in `security_core.yaml` (D1 — Group D).

---

### ISSUE 5 — `sensor.cam06_entrance_last_event` reads cam09
**Priority: MEDIUM | Risk to fix: LOW | ✅ FIXED 2026-04-15**

**Symptom:** `sensor.cam06_entrance_last_event` (unique_id: cam06_last_event) in
`cameras_processing.yaml` read from `binary_sensor.cam09_back_bedroom_motion_valid`
instead of `binary_sensor.cam06_front_entrance_motion_valid`. Copy-paste error.

**Fix:** Changed `cam09_back_bedroom_motion_valid` → `cam06_front_entrance_motion_valid`
in `cameras_processing.yaml` (D2 — Group D).

---

### ISSUE 6 — cam10 history entity naming mismatch
**Priority: MEDIUM | Risk to fix: LOW | ✅ FIXED 2026-04-15**

**Symptom:** The cam10 snapshot image entity was never updated. Automations write to
`input_text.cam10_pool_bar_images` but the entity was defined as
`input_text.cam10_pool_bar_motion_images` (extra `_motion_` in key).
Note: `cam10_pool_bar_history` was already correctly named.

**Fix:** Renamed `cam10_pool_bar_motion_images` → `cam10_pool_bar_images`
in `security_helpers.yaml` (D3 — Group D).

---

### ISSUE 7 — No `from:` constraints on motion triggers
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-10**

`security_visitor` and `security_arrival_detected` deleted in S3 — no longer applicable.
`security_arrival_stage1_vehicle` and `_departure_stage1_vehicle` use `from: "off"` ✓.
The three remaining triggers, deferred since S3, are now fixed:
- `security_capture_each_camera_motion` — added `from: "off"` to the shared multi-camera
  `to: "on"` trigger.
- `security_track_movement_path` — same fix, same trigger shape.
- `security_event_start` — this one has no `to:`/`from:` at all (fires on any state change
  of `sensor.security_trigger_camera`, a camera-name-valued sensor, not a binary on/off), so
  the applicable guard is `not_from: ["unknown", "unavailable"]` instead — added, preventing
  a fake event start when the sensor recovers from a restart.

---

### ISSUE 8 — Trust model disabled — security runs blind
**Priority: MEDIUM | Risk to fix: MEDIUM**  
**Status:** ✅ Doc-drift correction 2026-07-10 — the S2/S3 classifier rebuild this entry
calls out as "the fix" has shipped. Confirmed live: zero matches repo-wide for
`# disable for testing`; `security_automations.yaml` actively checks
`binary_sensor.staff_on_site`, `input_boolean.guest_mode`, and `binary_sensor.low_trust_present`
in the intruder-response conditions (see PRESENCE_CONTRACT.md ~~BUG-P04~~). This entry was
stale, left open in this file even after the underlying work merged.

**Symptom:** Security notifications fire even when maid, gardener, or contractor is on
site — no suppression occurs.

**Root cause:** The presence/trust conditions in the intruder detection automations
(`security_grounds_motion`, `security_rear_grounds_motion`, `security_house_motion`)
are all commented out. The comments read `# disable for testing` but were never
re-enabled.

`sensor.security_event_classification` does check `low_trust_present` for
`service_person` classification, but only if the event router fires on that classification
path. The individual motion automations bypass the event router.

**S1 session note (2026-05-17):** Uncommenting the old conditions is NOT the fix.
The commented code references `input_boolean.staff_on_site` (now a deprecated
display-only helper). The proper fix is the S2/S3 classifier rebuild: trust filtering
moves into `sensor.security_correlation` and `security_event_router`, so individual
motion automations become thin triggers only. Uncommenting old code would restore
a broken trust path and is explicitly out of scope for S1.

**Fix (S2/S3):**
Trust filtering to be handled structurally via classifier rebuild — individual
motion automations become thin triggers; `security_event_router` applies trust
gate using `binary_sensor.low_trust_present` before dispatching notifications.

---

### ISSUE 9 — `input_text.security_event_session` overflows 255 chars
**Priority: MEDIUM | Risk to fix: HIGH**

**Symptom:** Event session logs are truncated after ~3 entries. Session format stores
`cam_id,/local/cam_id_TIMESTAMP.jpg,HH:MM:SS|...` per entry. Each entry is ~50 chars.
After 5 entries the 255-char limit is hit.

**Root cause:** `input_text` max is 255 chars. The session is currently capped to 3
entries in the automation (good), but even 3 entries can exceed 255 chars if camera IDs
are long.

**Fix:** Replace `input_text.security_event_session` with a pyscript-managed state
object or split into 3 discrete fixed-size `input_text` entities
(e.g., `security_session_slot_1/2/3`). See CODING_STANDARDS.md Rule 5.

---

### ISSUE 10 — www/ snapshots accumulate without cleanup
**Priority: MEDIUM | Risk to fix: LOW | ✅ FIXED 2026-09-25 — daily retention purge live (see "Fixed" block below)**

**Symptom:** 1,871 snapshot files in `/config/www/`. No retention policy. Disk will fill
over time.

**Root cause:** Neither automation deletes old files. `security_event_end` only clears
`input_text` state, not disk files.

**Fix:** Add a pyscript or shell_command that runs daily to delete snapshot files older
than 7 days from `/config/www/`, excluding `avatars/` and static images.

**Re-verified 2026-08-21:** `ls www/*.jpg | wc -l` → **31,812 files**, ~17x the 1,871
count this issue was originally filed against. Confirmed no cleanup mechanism exists
anywhere in `packages/` (`security/`, `core/`, `backup/`) — grep for
`shell_command`/pyscript snapshot-cleanup patterns found nothing. Still open, and the
growth trend argues for prioritizing it over its current MEDIUM label.

**Fixed 2026-09-25** (count had reached 46,321 files / 6.6 GB): new
`packages/security/security_snapshot_retention.yaml` + `scripts/purge_www_snapshots.sh`.
`automation.security_snapshot_retention_purge` runs daily 03:30 and calls
`shell_command.purge_www_snapshots`, deleting epoch-stamped snapshots
(`<camera>_<10-digit epoch>.jpg`) in `/config/www` older than **14 days**. It **skips any file still
referenced** by an `input_text` helper (per-camera `*_history`, `security_event_images`,
`security_event_session`, `security_image_*`, `security_last_motion_image`) or
`sensor.security_last_image_url` — rarely-triggered cameras (ipcam02, ipcam04, ipcam05) keep pointing
at snapshots months old and a plain age purge would have broken their dashboard images. The protect
list is built in the automation from a strict `[A-Za-z0-9_.-]` regex match on the helpers' `/local/`
URLs, so helper contents can't inject shell syntax. `*_latest.jpg` and other non-epoch names never
match the purge pattern. Retention (14) is a variable in the automation, deliberately not an
`input_number` (a helper without `initial:` would default to its minimum on first load). Failure
(non-zero return) notifies via `script.notify_system_event`; success writes a logbook line
(`deleted=N kept_protected=M`). First run: **46,321 → 7,589 files, 6.6 GB → 1.0 GB**, 3 protected
files kept, referenced snapshots verified present. BusyBox note: `touch -d 'N days ago'` is not
supported in the add-on shell — use `touch -t` when testing the script (`WWW_DIR=<dir>` overrides
the target directory for tests).

---

### ISSUE 11 — Duplicate condition check in `security_capture_best_snapshot`
**Priority: LOW | Risk to fix: LOW | ✅ FIXED — doc-drift correction 2026-08-21**

**Confirmed live:** `security_capture_best_snapshot`'s `condition:` block in
`security_automations.yaml` now has exactly one
`{{ trigger.to_state.state != trigger.from_state.state }}` check, not two — no code
change needed this session, only this entry was stale. (The automation gained two more
conditions since this issue was filed — system-enabled + confidence gating — unrelated
to the duplicate that was here.)

**Symptom:** The same condition appears twice at lines 57–60 of `security_automations.yaml`:
```yaml
- condition: template
  value_template: >
    {{ trigger.to_state.state != trigger.from_state.state }}
- condition: template  # ← exact duplicate
  value_template: >
    {{ trigger.to_state.state != trigger.from_state.state }}
```

**Fix:** Remove one duplicate condition block.

---

### ISSUE 12 — `sensor.security_correlation` has no `unique_id`
**Priority: LOW | Risk to fix: LOW | ✅ FIXED 2026-04-15**

**Symptom:** Could not be managed via UI entity registry.

**Fix:** Added `unique_id: security_correlation` to sensor definition in
`security_logic.yaml` (D4 — Group D).

---

### ISSUE 13 — `sensor.security_intruder_level` has no `unique_id` and is redundant
**Priority: LOW | Risk to fix: LOW | ✅ FIXED (removed) — doc-drift correction 2026-08-21**

**Symptom:** Partially duplicates `sensor.security_threat_level` (critical/warning/info/none
vs critical/warning/elevated/low). Nothing appears to consume `security_intruder_level`
in any automation.

**Fix:** ~~Add unique_id, or remove if unused after confirming no dashboard dependency.~~
Confirmed live 2026-08-21: the sensor was removed outright at some point (not present in
`security_logic.yaml` or anywhere else in `packages/`, no consumers repo-wide) — the
"remove if unused" branch of this fix was taken, just never reflected here. Section 3's
Entity Reference table corrected to match.

---

### ISSUE 14 — `intruder_high` state produced but never consumed
**Priority: LOW | Risk to fix: LOW | ⚠️ PARTIALLY FIXED — re-verified 2026-08-21**

**Symptom:** `sensor.security_correlation` produces `intruder_high` when `holiday_mode`
is on, but no automation has a trigger or condition for this state.

**Fix:** Add a condition branch in `security_event_router` to handle `intruder_high`
with escalated notification (critical severity), OR escalate threat score when holiday_mode
is on (change threat scoring to add bonus points).

**Status as of 2026-08-21:** `intruder_high` IS now consumed —
`binary_sensor.security_intruder_active` (security_logic.yaml) treats
`security_correlation in ['intruder', 'intruder_high']` identically, so it does feed the
intruder dedup gate and downstream automations/notifications. What's still missing is the
*escalation* this issue asked for: `intruder_high` gets no distinct treatment from a plain
`intruder` anywhere downstream — same severity, same notification. Also found: the
`security_automations.yaml` header comment block (top of file, "Toggles" table) still
claimed `holiday_mode` "❌ DOES NOTHING — BROKEN" and `entertaining_mode` "❌ NOT USED —
DEAD" — both stale (both are read in `sensor.security_correlation`, lines ~520/535); fixed
that comment this session. Downgrading this issue from "not consumed" to "consumed but not
escalated" — leaving open, not closing, since the original ask (distinct critical-severity
treatment) is still unimplemented.

---

### BUG-S14 — No presence-first logic in classifier (new events classified as threats)
**Priority: HIGH | Status: ✅ FIXED 2026-05-17 (S2)**

Family arriving at their own gate classified as intruder because presence-check happened
after threat-check. Rebuilt `sensor.security_event_classification` as a 9-rung
presence-first ladder. Gate + AP arrival = `arrival` before any threat rung is reached.

---

### BUG-S15 — No two-stage arrival model (AP transition not used for arrival detection)
**Priority: HIGH | Status: 🔧 Partially fixed S2 / S3 completes**

`family_arriving` binary sensor now feeds the classifier. Full two-stage model (gate
event + AP transition + ipcam03 entrance confirmation) wired in S3 router.

---

### BUG-S16 — `security_inside_house_motion` has no zone split (bedroom/main/garage)
**Priority: MEDIUM | Status: ✅ FIXED 2026-05-17 (S2)**

Three zone sensors added: `security_inside_garage_motion`, `security_inside_main_motion`,
`security_inside_bedrooms_motion`. Zone arming gates: `binary_sensor.inside_*_armed`
backed by `input_boolean.inside_*_armed_manual`. Bedrooms armed in away only (bathroom
trips suppressed at night stay). `security_inside_house_motion` updated to be a backward-
compatible raw union of the three.

---

### BUG-S17 — Garage camera not in an inside zone (cam05 classified as grounds)
**Priority: MEDIUM | Status: ✅ FIXED 2026-05-17 (S2)**

cam05 physically inside garage since 2026-05-07 but classified as `grounds_front`.
`security_inside_garage_motion` now also reads `cam05_front_driveway_motion_valid`.
cam05 remains in `grounds_front` group for backward compatibility; classifier zones
disambiguate via the arming gate.

---

### BUG-S18 — False CRITICAL INTRUDER when family home at night
**Priority: HIGH | Status: ✅ FIXED 2026-05-18 (S7)**  
See Sprint 7 in Section 9.

---

### BUG-S19 — Staff on site spam (cam09 — no cooldown)
**Priority: HIGH | Status: ✅ FIXED 2026-05-18 (S7)**  
See Sprint 7 in Section 9.

---

### BUG-S20 — Arrival spam (3-5 duplicate "Family arriving" notifications)
**Priority: HIGH | Status: ✅ FIXED 2026-05-18 (S7)**  
See Sprint 7 in Section 9.

---

### BUG-S39 — RUNG 2.5 false critical at 5am (no time gate, zero cooldown)
**Priority: CRITICAL | Status: ✅ FIXED 2026-05-23 (S13)**

**Symptom:** At 05:03am on 2026-05-23, family got up early (5am). Received 1 blank CRITICAL INTRUDER notification followed by 5 more all showing the same stale cam14_lounge image (05:03:58 timestamp). Notification details: `home: all | zones: Main+Beds | gate: closed | arriving: no | departing: no | staff: no | conf: none | cam: cam14_lounge`.

**Root causes (three combined):**
1. **No time gate on RUNG 2.5:** Condition fires at 5am because `is_late_night = (h >= 23 or h < 6)` is still true at 05:03. Family got up but RUNG 2.5 has no floor — it fires right down to 05:59:59.
2. **AP location delay:** `all_family_in_bedrooms` uses AP association (15s RAW + up to 5min confidence delay). Family walking to lounge triggers cam14 before APs roam → bedrooms still true at moment of trigger.
3. **Zero cooldown on critical_intrusion in router:** `security_event_router` has explicit bypass for critical_intrusion (no 300s cooldown). ext_recent stays ON for 5min. cam14 fires repeatedly → 5 queued router dispatches all fire with no gate.
4. **Blank first image:** `security_capture_best_snapshot` has 2s delay. Router fires immediately after classifier changes → first image lookup hits empty/stale slot before snapshot writes.

**Fix plan:**
- Add `and (now().hour >= 23 or now().hour < 5)` to RUNG 2.5 (hard 5am floor) in security_logic.yaml
- Add 90s cooldown to critical_intrusion branch in security_event_router (separate input_datetime.last_critical_event)
- Add 3s delay before image slot lookup in router critical_intrusion branch

---

### BUG-S37 — ipcam03_driveway_exit_valid missing linedetection (departures missed)
**Priority: HIGH | Status: ✅ FIXED 2026-05-23 (S13)**

**Symptom:** Multiple missed departure detections. Gate opens for departure but Stage 1 never fires. AP-based departure confirmation also not triggered because Stage 1 (ipcam03_driveway_exit_valid) never goes ON.

**Root cause:** In S11b, ipcam03 Line Crossing was configured in the camera to driveway→gate direction (departure direction only). The `ipcam03_driveway_exit_valid` binary sensor in cameras_processing.yaml (line 156) only watches `binary_sensor.ipcam03_driveway_regionexiting`:
```yaml
state: "{{ is_state('binary_sensor.ipcam03_driveway_regionexiting','on') }}"
```
The `ipcam03_driveway_linedetection` entity fires for the departure direction line crossing but is NOT included in exit_valid. Result: departure line crossing signal is completely ignored by Stage 1.

**Fix plan:** cameras_processing.yaml — change exit_valid state to:
```yaml
state: "{{ is_state('binary_sensor.ipcam03_driveway_regionexiting','on') or is_state('binary_sensor.ipcam03_driveway_linedetection','on') }}"
```

---

### BUG-S43 — security_lighting_required references non-existent entity (boundary lights never trigger on weather)
**Priority: HIGH | Status: ✅ FIXED 2026-05-23 (S13)**

**Symptom:** Security boundary lights did not turn on during poor-visibility evening (2026-05-23). Primary trigger (night_early: sun elevation < 2°) should have fired regardless, but the bug prevents the weather/low-light fallback path from ever working.

**Root cause:** In security_core.yaml (line 78), `security_lighting_required` uses:
```yaml
{% set low = is_state('binary_sensor.security_visibility_low','on') %}
```
Entity `binary_sensor.security_visibility_low` does NOT exist. The correct entity (defined 5 lines above in the same file) is `binary_sensor.security_weather_low_light`. The template always evaluates `low = false` → weather condition never contributes to lighting_required.

**Secondary issue:** `boundary_security_on` automation (lighting_boundary.yaml) has no `continue_on_error` on switch.turn_on calls and mode:single — if Sonoff integration is slow to respond, the action fails silently with no retry and no alert.

**Fix plan:**
- security_core.yaml: change `security_visibility_low` → `security_weather_low_light` — ✅ done (the `continue_on_error: true` half of this was also added at some point before 2026-09-06, confirmed present live)
- lighting_boundary.yaml: add `continue_on_error: true` to switch.turn_on sequence; add retry automation after 2min + warning notification if lights still off — the `continue_on_error` half shipped earlier, but the retry-automation half sat undelivered for 3.5+ months until **2026-09-06 (LIGHTING_CONTRACT.md BUG-L21)**, built for an unrelated user report ("why didn't the street light turn on") rather than as a resumption of this bug. Not identical to the original plan (15-min interval, not 2-min; a proactive periodic watchdog rather than a one-shot post-failure retry) but closes the same gap — see `boundary_security_watchdog` in `lighting_boundary.yaml`.

---

### BUG-S40 — Staff/gardener visitor spam (30s cooldown insufficient for morning garden work)
**Priority: MEDIUM | Status: ⚠️ Marked FIXED 2026-05-23 (S13) but never actually shipped —
found stale during a 2026-08-31 doc-drift sweep, ~3 months after the "fix" date, when the
exact same symptom recurred live (BUG-S77 below). ACTUALLY fixed 2026-08-31, see BUG-S77.**

**What happened:** the 2026-05-23 session log (`PROJECT_STATE.md`) and this contract's own
Section 9 Implementation Checklist both recorded this as done ("visitor cooldown 1800s when
staff_on_site ON") — but the **Fix plan below was never applied to the code.**
`security_automations.yaml`'s visitor branch condition stayed a flat `> 30` with no
staff/`gate_loitering` awareness all the way through 2026-08-29, when a gardener working at
the gate for 30+ minutes produced the identical repeated-critical-alert symptom, screenshots
and all. Root cause of the doc drift itself: the checklist item and session-log line were
written when the fix was *planned*/committed to, not verified against a code diff — same
"contract says fixed, code doesn't match" failure class flagged generally by
`SESSION_CHECKLIST.md`'s drift patterns, just never caught by a sweep until now.

**Symptom:** Saturday morning gardener worked outside front gate for ~2hrs (08:00–10:00). Repeated visitor notifications every ~30s. Screenshot confirmed: `staff: yes | conf: medium | cam: ipcam01_street_driveway_up` with gardener and plants visible at gate.

**Root cause:** S10 correctly removed `not staff` from RUNG 5 (visitor must fire even when maid on site, so maid-at-gate is visible). But Saturday gardener does sustained work outside front gate — continuous ipcam01 motion triggers → visitor fires → 30s cooldown expires → fires again. Staff flag is shown in notification but cooldown is flat 30s regardless of staff_on_site state.

**Fix plan (this is what was never applied until BUG-S77):** security_automations.yaml visitor branch: extend cooldown to 1800s (30min) when `binary_sensor.staff_on_site` is ON at time of visitor fire (use separate input_datetime or check elapsed since last_visitor_event).

---

### BUG-S41 — Stage 2 arrival notification shows carport NVR image (cam04 overwrites driveway slot)
**Priority: MEDIUM | Status: ✅ ACTUALLY FIXED 2026-06-20 — previous "FIXED 2026-05-23 (S13)" status was stale/incorrect; cam04 still outranked ipcam03 in code until this session.**

**Symptom:** Stage 2 arrival confirmations consistently show a dark NVR carport image (cam04) instead of the driveway approach image (ipcam03). Screenshot confirmed: Arrival Stage 1 and "Arrival confirmed Ryan" both showed cam04 carport frame. Same pattern recurred 2026-06-20 with carport flagged for "Perimeter activity" and kitchen images appearing for grounds events.

**Root cause (two factors):**
1. **Shared slot overwritten:** ipcam03/cam04/cam07 all write to `input_text.security_image_grounds_front`; ipcam04/cam09/cam12 all write to `security_image_grounds_rear`. Whichever camera fires last wins the slot, with no IP-over-NVR precedence.
2. **`security_trigger_camera` was recency-based, not priority-based:** the template `sort(attribute='last_changed', reverse=True)` over all active cameras picked whichever camera most recently turned on, regardless of list order. The list order existing in the code (and the misleading comment claiming priority) had zero effect on selection. So a flickering NVR camera (cam04 pixel-diff motion, cam07) firing after the real IP camera would become the trigger camera.

**Fix applied 2026-06-20 (security_logic.yaml `sensor.security_trigger_camera`):** Rewrote as a true first-match priority list (`cams | select('is_state','on') | list`, take first match) instead of sort-by-recency. All 5 IP cameras now rank above their NVR zone counterpart: ipcam03 > cam04/cam07; ipcam04/ipcam05 > cam12/cam09. Inside cameras with no IP equivalent (cam14 lounge, cam15 passage, cam05 garage) keep their original top/bottom priority since they're the sole signal for those zones. NVR cameras are only selected when no IP camera in that zone is currently active.

**Not yet addressed:** the shared zone-image input_text slots (`security_image_grounds_front`/`_rear`) themselves still have no IP/NVR precedence baked in at the write step (`security_capture_best_snapshot`) — they rely entirely on `security_trigger_camera` picking the right camera upstream. If an NVR camera fires alone (no simultaneous IP signal), it still legitimately writes the shared slot — this is correct/expected behavior, not a bug.
- security_logic.yaml trigger camera priority: promote ipcam03 above cam04

---

### BUG-S38 — Stage 1 arrival ipcam01 window too narrow + camera-fires-after-gate scenario
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-01 (extended + fallback trigger added)**

**Symptom (original 2026-05-23):** First gate open missed; ipcam01_recent window (120s) expired before gate opened. Fixed 2026-05-23: extended 120→180s.

**Symptom (2026-07-01):** Arrival missed when car remote-opens gate *before* the camera zone detects it (no approach phase — car already at gate). Gate trigger fires but ipcam01_recent = false (ipcam01 hasn't fired yet). Camera fires *after* gate is already open, so the gate trigger's ipcam01_recent condition fails and Stage1 doesn't register arrival.

**Fix (2026-07-01):** Added `binary_sensor.ipcam01_street_driveway_up_entrance_valid` as a second trigger for `security_arrival_stage_1`. When entrance_valid fires, the condition checks:
- `gate_recent`: gate opened within the last 60s (car that just opened it)
- NOT `exit_recent`: `ipcam03_driveway_exit_valid` NOT recent — departure not in progress
Both must be true for the fallback to proceed. `mode: single` means if the gate trigger already ran Stage1, the entrance_valid trigger is silently dropped. ipcam01_recent window confirmed at 180s.

---

### BUG-S42 — Delivery person opening gate = false "Arrival — vehicle entering"
**Priority: LOW | Status: ✅ PARTIAL FIX 2026-05-23 (S13) — softer message; structural limitation remains**

**Symptom:** Delivery person rings at gate → user remotely opens gate → delivery walks through → Stage 1 fires "Arrival — vehicle entering" and Stage 2 "Arrival confirmed — Unknown home".

**Root cause:** Stage 1 detects gate open + ipcam01_recent → classifies as vehicle from street → arrival. A pedestrian (delivery, visitor on foot) also triggers ipcam01 and opens the gate. There is no pedestrian vs. vehicle distinction available from NVR/IP cameras at this point in the pipeline.

**Structural limitation:** HA cannot distinguish person-entering from car-entering using the current camera layout. True fix requires vehicle-only detection at street camera (Frigate with vehicle class, or dedicated vehicle detector).

**Partial fix plan:**
- Soften Stage 1 message: change "Arrival — vehicle entering" to "Gate event — someone entering" (less alarm-y for deliveries)
- Stage 2: if nobody newly arrived (delta = nobody), change "Unknown home" → "Visitor/delivery — nobody added to home" (better context)

---

### BUG-S36 — Departure misclassified as arrival (entrance_valid fires for departing car)
**Priority: HIGH | Status: ✅ FIXED 2026-05-21 (S10)**

**Symptom:** At 06:55 on 2026-05-21, family departed but Telegram showed "Arrival — vehicle entering" and "Arrival confirmed — Unknown home at 06:59." Gate event detected correctly, but Stage 1 classified as arrival and Stage 2 confirmed Unknown (nobody newly home).

**Root cause:** `ipcam03_driveway_entrance_valid` fires when a departing car backs through the gate-mouth region (entrance detection zone positioned at top of frame, gate side). Old logic: entrance_valid → always arrival. A departing car reversing through the gate triggers entrance_valid exactly as an arriving car does.

**Fix:** Stage 1 `cam_dir` now inlines ipcam01 (street-up) recency check:
- `entrance_valid` + ipcam01 fired within 120s → arrival (car came from street)
- `entrance_valid` + ipcam01 NOT recent → departure (car was already inside, backing out)
- `exit_valid` → always departure

Also added mutual 120s suppression condition to Stage 1: the second sensor of a traversal (arrival: exit fires after entrance; departure: entrance fires after exit) is blocked, preventing double Stage 1 notifications per vehicle movement.

---

### BUG-S29 — ipcam03 regionentrance and regionexiting zones overlap (direction confusion)
**Priority: HIGH | Status: ✅ Resolved 2026-05-20 — HA workaround (S9) + camera zones repositioned in iVMS**

**Symptom:** Vehicle departing triggers "Arrival — vehicle entering" notification. Vehicle arriving triggers both arrival and departure Stage 1 simultaneously, or just the wrong one. Both `ipcam03_driveway_entrance_valid` and `ipcam03_driveway_exit_valid` fire for any vehicle movement in the driveway regardless of actual direction.

**Root cause:** Camera zone configuration — the Region Entrance and Region Exiting detection zones on ipcam03 were positioned in overlapping areas (both mid-driveway near gate). Any vehicle traversing the driveway crossed both zones. Confirmed from iVMS camera web UI (10.10.1.12) 2026-05-20.

**HA workaround (applied S9):** Merged Stage 1 automation (`security_gate_vehicle_stage1`) replaces separate arrival/departure Stage 1s. Waits 90s after ipcam03 trigger, then reads `family_arriving`/`family_departing` (AP snapshot-delta) to determine direction. Only the correct branch fires. `mode: single` prevents dual-fire when both sensors trigger together.

**Camera fix (applied 2026-05-20 — see Section 1 "Updated ipcam03 config"):**
- Region Entrance: repositioned to gate-mouth area (upper-right of frame, small zone) — no longer overlapping
- Region Exiting: repositioned to lower driveway near garage end (larger zone) — separate from entrance zone
- Line Crossing: kept A↔B, positioned between the two zones
- Intrusion (Field): threshold reduced 2s→1s; Vehicle NOT added — entrance/exit cover vehicles
- ipcam01: Region Exiting disabled; Line Crossing changed A↔B → A→B

---

### BUG-S21 — ipcam05 (rear boundary) triggers VISITOR classification
**Priority: HIGH | Status: ✅ FIXED 2026-05-19 (S8)**

**Symptom:** When ipcam05 (back boundary wall, outside property) detected motion at night,
the classifier returned `visitor` and sent a critical "Visitor at gate" alert. ipcam05 is
outside the rear wall — there is no gate there. It is never visitor territory.

**Root cause:** RUNG 5 (visitor) used `perim` (combined perimeter_front OR perimeter_rear).
Any perimeter camera firing = visitor if gate closed and not arriving. ipcam05 feeds
`security_perimeter_rear_motion`, which feeds `perim`.

**Fix:** Split `perim` into `perim_front` (ipcam01/02) and `perim_rear` (ipcam05) in the
classifier. RUNG 5 now only fires on `perim_front`. `perim_rear` falls through to RUNG 6
(perimeter_threat). `zone_label` attribute updated to return `'perimeter front'` or
`'perimeter rear'` separately.

---

### BUG-S22 / BUG-S23 — Wrong-camera image in security notifications
**Priority: HIGH | Status: ✅ FIXED 2026-05-19 (S8)**

**Symptom:** "Visitor at gate" alert showed carport image. "Intruder on property" alert
showed an unrelated camera's image from a few seconds earlier.

**Root cause:** Single global `input_text.security_last_motion_image` overwritten by
`security_capture_best_snapshot` whenever any camera fires at medium/high confidence.
Router reads this at action-start time — if another camera fired between classifier
evaluation and router execution, the image is stale/wrong-zone.

**Fix:** 7 per-zone `input_text.security_image_*` helpers added. `security_capture_best_snapshot`
writes the zone-appropriate slot (based on `sensor.security_trigger_camera` entity_id).
Router `img` variable does a zone-map lookup on `zone_label` attribute, falling back to
global `security_last_motion_image` if the zone slot is empty.

---

### BUG-S24 / BUG-S25 — Stage 2 "who" is a snapshot not a delta
**Priority: HIGH | Status: ✅ FIXED 2026-05-19 (S8)**

**Symptom:** "Arrival confirmed — Ryan, Vicky, Luke" when only Luke arrived (Ryan and Vicky
were already home). Stage 2 departure showed people who had been Away all day, not who
just left.

**Root cause:** Stage 2 `who` template iterated all 4 people and collected everyone
currently in a home zone. No before/after comparison — no delta logic.

**Fix:** Stage 1 arrival now writes `input_text.arrival_who_was_home` (comma-joined names
of everyone home at Stage 1 fire time). Stage 1 departure writes `input_text.departure_who_was_home`.
Stage 2 computes the delta: arrival = home_now AND NOT in before-snapshot; departure =
away_now AND WAS in before-snapshot. These helpers live in `presence_helpers.yaml` and
are kept separate from the rolling `who_was_home_snapshot` so the 60s automation doesn't
overwrite the Stage 1 snapshot during the 3.5-minute Stage 2 delay.

---

### BUG-S26 — family_arriving fires on intra-home AP roaming
**Priority: HIGH | Status: ✅ FIXED 2026-05-19 (S8)**

**Symptom:** Ryan walks from Lounge to Kitchen. `sensor.ryan_ap_location` `last_changed`
updates. `binary_sensor.family_arriving = ON` for 600 seconds. During that window, any
gate opening (delivery, dog walk) classifies as `arrival` not `visitor`.

**Root cause:** `family_arriving` logic: `st in home_zones AND changed <= 600s`. This fires
for any home-zone AP change, not just transitions from Away → home.

**Fix:** `family_arriving` rewritten to snapshot-delta: ON only if person is in a home zone
AND their label is NOT in `input_text.who_was_home_snapshot`. The snapshot is updated every
60 seconds by `presence_snapshot_who_home` automation. Once the person is in the snapshot
(after 60s), `family_arriving` turns OFF. `family_departing` updated same way.

---

### BUG-S27 — Visitor branch has no cooldown (duplicate notifications)
**Priority: MEDIUM | Status: ✅ FIXED 2026-05-19 (S8)**

**Symptom:** Sustained presence at the gate (person standing at intercom for 2+ min) produces
3-4 visitor notifications as the ipcam01 debounce cycle (30s delay_off) pulses the
classifier `idle → visitor → idle → visitor`.

**Root cause:** Router visitor branch had no cooldown check — fired on every classifier
transition to `visitor`.

**Fix:** 60-second cooldown added using `input_datetime.last_visitor_event`. Short enough
for a genuine second visitor within the hour; long enough to suppress the debounce pulse.

---

### BUG-S44 — cam14 / cam15 NVR false motion from go2rtc reconnect replay
**Priority: HIGH | Status: ✅ FIXED 2026-05-26 (S14)**

**Symptom:** cam14 (lounge) and cam15 (passage) fire motion events in HA that have NO
corresponding entry in the Hikvision NVR app. Two patterns observed:
1. "Old image" in notification — snapshot shows an image from hours earlier.
2. "Repeated" alerts — multiple critical_intrusion events within minutes.

**Root cause:** go2rtc NVR timeout instability (documented in contract). When go2rtc
reconnects after a timeout, HA's hikvision integration briefly replays the last-known
state of `cam14_lounge_motiondetection` / `cam15_passage_motiondetection` as "on".
This is an instantaneous state replay (<1s) — the NVR never raised a new motion event,
so nothing appears in the Hikvision app.

The "old image" confirms this: `security_capture_best_snapshot` requires `medium/high`
confidence before writing `security_image_inside_main` — but cam14 alone is confidence
"none" (inside cameras excluded from the confidence score). So the zone slot holds the
last real image from a previous event hours earlier.

The "repeated" pattern: cam12 (pond) fires legitimately → provides `ext_recent = ON` →
go2rtc reconnects → cam15 replays "on" immediately → both satisfy RUNG 2.5 / RUNG 8
conditions → critical_intrusion.

**Fix:** Added `delay_on: "00:00:03"` to `cam14_lounge_motion_valid` and
`cam15_passage_motion_valid` in `cameras_processing.yaml`. A go2rtc state replay is
instantaneous (< 1s) and will not survive the 3s hold-on filter. Genuine human motion
(person walking through lounge or passage) stays ON for multiple seconds. This
eliminates the false-positive without any risk of missing real events.

---

### BUG-S45 — ipcam04 pool camera alarm fires independently of HA (camera-side linkage)
**Priority: HIGH | Status: 🔧 PARTIAL FIX — requires camera-side config change**

**Symptom:** Turning on `input_boolean.security_dogs_out` did not stop the pool camera
alarm from sounding. HA's `security_pool_alarm_trigger` correctly conditions on
`security_dogs_out = off`, so the alarm should have been suppressed.

**Root cause (two parts):**
1. **Camera-side alarm linkage:** ipcam04 almost certainly has Smart Event → Intrusion
Detection → Linkage Method → "Alarm Output" checked in the camera web UI
(http://10.10.1.13). This means the CAMERA ITSELF triggers the alarm output whenever
AcuSense detects a person/vehicle in the field detection zone — completely independently
of HA. HA's `dogs_out` flag has zero effect on this camera-side linkage.
2. **No deactivation command:** HA's `rest_command.ipcam04_trigger_alarm` only activates
the alarm output. Once activated (either by HA or by the camera's own linkage), there was
no HA command to CANCEL it before the camera's configured alarm duration expired.

**Fix applied in S14 (2026-05-26):**
- `rest_command.ipcam04_deactivate_alarm` added (security_helpers.yaml) — sends
  `outputState: inactive` to immediately cancel the alarm output.
- `security_dogs_out_cancel_alarm` automation added (security_automations.yaml) — fires
  when `security_dogs_out` turns ON, calls deactivate immediately to silence any active alarm.

**Remaining action required (camera web UI):**
To give HA full control, disable the camera's own alarm output linkage:
- Open http://10.10.1.13 → Configuration → Event → Smart Event → Intrusion Detection
- In "Linkage Method", uncheck "Alarm Output"
- Repeat for any other Smart Event types (Line Crossing etc.) that have Alarm Output linked.
- After this change: the alarm can ONLY be triggered by HA's `rest_command.ipcam04_trigger_alarm`.

---

### BUG-S46 — cam15_passage triggers critical_intrusion during family arrival (AP transition)
**Priority: MEDIUM | Status: ✅ FIXED 2026-05-26 (S14)**

**Symptom:** Critical security event showing cam15_passage as trigger camera, occurring
during the day / early evening when family is (or appears to be) home. Often coincides
with cam12_back_pond motion firing.

**Root cause:** RUNG 8 was missing a `not arriving` guard. During arrival (AP transitioning
from Away → home, phone connects within seconds of entering property), `anyone_connected_home`
can briefly be OFF (2-min delay_off window). At that moment:
- `inside_armed_active` = ON (arming schedule activated on departure, not yet disarmed)
- `not anyhome` = true (AP not yet connected)
- cam12 provides `ext_recent`
- cam15 go2rtc replay fires → RUNG 8 → `critical_intrusion`

Adding `and not arriving` to RUNG 8 prevents this: `family_arriving = on` when the person
is transitioning to home (snapshot-delta), providing the correct suppression window.

**Fix:** Added `and not arriving` to RUNG 8 condition in `security_logic.yaml`.

---

### BUG-S47 — Stale image in critical_intrusion and visitor notifications
**Priority: HIGH | Status: ✅ FIXED 2026-05-27 (S15)**

**Symptom:** Critical intrusion notifications (RUNG 2.5) and visitor notifications show
images timestamped hours or days before the notification. Examples from screenshots:
- 01:44 critical_intrusion notification shows cam14_lounge image timestamped 04:08 previous morning
- 03:04 critical_intrusion shows cam14_lounge image timestamped 02:14 (50min stale)
- 07:00 visitor notification shows ipcam01 image timestamped 21:32 previous night

**Root cause (two separate paths):**

**Path 1 — Inside camera (RUNG 2.5):**
`security_capture_best_snapshot` gates on `confidence in ['medium','high']`. Inside cameras
(cam14, cam15, cam05) are excluded from confidence scoring. cam14 alone = confidence "none".
cam12 (rear NVR, LOW confidence) + cam14 = still "low". So `security_image_inside_main` is
NEVER updated during RUNG 2.5 events. The critical_intrusion router reads a slot that was
last written during a much earlier medium/high confidence outdoor event — hours or days stale.
`security_capture_each_camera_motion` was capturing per-camera snapshots and writing history
but NOT writing the per-zone slot (`input_text.security_image_inside_main`).

**Path 2 — Visitor (timing race):**
The router fires immediately when `security_event_classification` → `visitor`. The top-level
`variables:` block reads `input_text.security_image_perimeter_front` at that instant — before
`security_capture_best_snapshot` (which has a 2s delay + snapshot time) has written a fresh
image. The router sends the notification with the stale slot value.

**Fix — Path 1:**
Added a zone-slot write step at the end of `security_capture_each_camera_motion` for inside
cameras (cam14 → `security_image_inside_main`, cam15 → `security_image_inside_bedrooms`,
cam05 → `security_image_inside_garage`). This runs after the 1s snapshot delay, so the slot
is written ~2s before the router's 3s delay expires. Slot is now guaranteed fresh on any valid
inside camera motion, regardless of confidence.

**Fix — Path 2:**
Added `delay: "00:00:04"` before image read in visitor branch, plus a local `visitor_img`
re-read (same pattern as `critical_intrusion` branch). The 4s wait gives
`security_capture_best_snapshot` (2s delay + snapshot ≈ 3–4s) time to write the fresh slot.
`security_automations.yaml` modified.

---

### BUG-S48 — Arrival image shows cam07 (kitchen) instead of ipcam03 (driveway)
**Priority: MEDIUM | Status: ✅ FIXED 2026-06-14 (S16)**

**Symptom:** Stage 1 "Gate opened — vehicle entering" notification shows Front Kitchen camera image (cam07) instead of the driveway approach image (ipcam03). BUG-S41 fix (S13) was supposed to lock the driveway image, but kitchen images still appear.

**Root cause:** `input_text.security_image_grounds_front` is a SHARED slot written by three cameras: ipcam03 (driveway), cam04 (carport), AND cam07 (kitchen side). The BUG-S41 lock at T+5s reads this shared slot. If cam07 fires in the 5-second window between gate-open and the lock (car pulls in, cam07 sees the side approach), the slot holds a kitchen image and that gets locked.

**Fix:** Stage 1 arrival lock now reads `input_text.ipcam03_driveway_history` (the per-camera snapshot history written exclusively by ipcam03) preferentially, falling back to `security_image_grounds_front` only if the ipcam03 history is empty. `security_automations.yaml` modified.

---

### BUG-S49 — Departure confirmed time is +3.5min after actual departure
**Priority: LOW | Status: ✅ FIXED 2026-06-14 (S16)**

**Symptom:** Stage 2 "Departure confirmed — Ryan left at HH:MM" shows the time when the confirmation fires, not when the car actually left. 3.5 minute Stage 2 delay means the time is consistently wrong by ~3-4 minutes (e.g., "left at 17:55" when car left at 17:52).

**Root cause:** Stage 2 used `now().strftime('%H:%M')` for the message timestamp, which reflects the moment Stage 2 fires (after its 3.5min delay).

**Fix:** Stage 1 captures `depart_time: "{{ now().strftime('%H:%M') }}"` at T=0 (trigger time, before the 5s delay). Passes it in the event data as `left_at`. Stage 2 captures `left_at` from `trigger.event.data.left_at` in a variables block BEFORE its delay, then uses `{{ left_at }}` in the notification message. `security_automations.yaml` modified.

---

### BUG-S50 — RUNG 2.5 lounge false critical_intrusion from cam12 pond noise
**Priority: HIGH | Status: ✅ FIXED 2026-06-14 (S16)**

**Symptom:** Multiple CRITICAL INTRUDER — INSIDE (main house) notifications at night (~00:17, ~04:17) with `home: all`. Family all asleep. `zones: Grounds+Main` in reason — cam12 (back pond) fires first, then cam14 (lounge) fires from any light change.

**Root cause:** RUNG 2.5 required `ext_recent` (any outdoor camera fired within 5min) as outdoor corroboration. `ext_recent` includes ALL outdoor cameras including cam12 (back pond, NVR, no AI, fires for frogs/moonlight/wind). cam12 fires → ext_recent ON for 5min → cam14 catches any light change from TV/monitor → RUNG 2.5 → critical_intrusion even with `home: all`. cam12 is NOT on any credible approach path to the lounge.

**Fix:** New binary_sensor `binary_sensor.security_front_approach_recent` (delay_off: 5min) added to `security_logic.yaml`. Watches only front/side/rear-side cameras: `ipcam01/02` (street), `ipcam03` (driveway), `cam04` (carport), `cam07` (kitchen/side), `cam09` (rear bedroom side), `ipcam05` (rear boundary). Explicitly excludes cam12 (pond) and ipcam04 (pool bar). RUNG 2.5 now uses `front_approach_recent` instead of `ext_recent`. A genuine intruder reaching the lounge MUST cross at least one of these cameras. `ext_recent` (all-outdoor) retained for RUNG 8 (empty house — wider net appropriate when nobody home). `security_logic.yaml` modified.

---

### BUG-S51 — Inside alerts fire when Luke home (AP roaming drops anyone_connected_home)
**Priority: HIGH | Status: ✅ FIXED 2026-06-14 (S16)**

**Symptom:** cam15 (passage) critical_intrusion fires at 17:55 with Luke physically visible in the passage (and the dog). cam12 also fired at 17:55. Notification classified as `home: no`. Family confirmed home.

**Root cause:** Luke's phone drops AP connection briefly (roaming between APs, switching to mobile data). With 2min delay_off on `anyone_connected_home`, a brief drop causes:
1. AP drops → `anyone_connected_home` goes OFF after 2min
2. Arming schedule fires → passage arms
3. cam12 (pond) fires → ext_recent ON
4. Luke/dog walks through passage → cam15 fires
5. RUNG 8: `not anyhome AND ext_recent AND inside_armed_active` → critical_intrusion

**Fix:** Increased `anyone_connected_home` delay_off from 2min to 5min in `presence_core.yaml`. Gives enough tolerance for AP roaming/handoff/mobile-data switching without immediately triggering nobody-home logic. Trade-off: arming delayed by an extra 3min after true departure — acceptable. `presence_core.yaml` modified.

**Ongoing note:** If dogs are left home alone without `input_boolean.dogs_inside` being set to ON, a similar false alarm path exists (dog in passage = cam15 = RUNG 8). Always set `dogs_inside` before leaving dogs home alone.

---

### BUG-S28 — ipcam02 AcuSense sensors absent (firmware incompatibility)
**Priority: MEDIUM | Status: OPEN — awaiting firmware resolution**

**Symptom:** `ipcam02_street_driveway_down_motion_valid` does not fire from AcuSense events. All ipcam02 fielddetection/linedetection/regionentrance entities do not exist in HA. Only `scenechangedetection` is discovered.

**Root cause:** ipcam02 firmware V5.8.13 branch H13U incompatible with hikvision_next Smart
Event ISAPI discovery. See Section 10.9 for full troubleshooting history.

**2026-05-28 re-attempt:** Camera fully restarted, Smart Events reconfigured (Intrusion/Line Crossing/Region Entrance — Notify Surveillance Center enabled), deleted from HA entity + device registry, re-added fresh. Result: still only scenechangedetection. AcuSense ISAPI incompatibility confirmed persistent across factory-equivalent reconfigure.

**Impact:** Perimeter front effectively ipcam01-only for AcuSense detection. Requires firmware rollback to V5.7.19 G5 branch or camera replacement.

**Mitigation (2026-05-27):** `scenechangedetection` added as OR fallback in `ipcam02_street_driveway_down_motion_valid`. Provides partial signal (scene-level changes, not person/vehicle AI). Perimeter_front zone still primarily ipcam01-driven.

---

### BUG-S52 — Classifier catch-all mislabelled grounds events as "Perimeter activity"; notification "Camera" field showed automation name, not the camera
**Priority: HIGH | Status: ✅ FIXED 2026-06-28**

**Symptom:** User received "⚠️ Perimeter activity" notifications whose body correctly said
`zones: Grounds` but whose image was cam04 (carport, inside boundary) or ipcam03 (driveway,
inside the gate, with a car plainly stopped at an OPEN gate). Notification footer also showed
`Camera: Security Event Router` instead of the actual camera.

**Root cause 1 (title/zone mismatch):** `sensor.security_event_classification`
(security_logic.yaml) is an 8-rung presence-first ladder; any grounds/driveway event that
didn't match a specific rung fell all the way through to the bottom catch-all
(`{% else %} perimeter_threat {% endif %}`), and the router (security_automations.yaml)
hardcodes the title `"⚠️ Perimeter activity"` for every `cls == 'perimeter_threat'` event —
regardless of which zone actually fired. Two concrete gaps fed the catch-all:
- RUNG 7 (`intruder`) requires `ip_cam or high_conf`. cam04 is an NVR pixel-diff camera with
  no AI — a lone cam04 trigger at low/medium confidence never clears that bar.
  *(Superseded 2026-09-20, BUG-S85: RUNG 7 now requires `grounds_ai` — an AI camera in the
  grounds — so NVR-only pairs can't reach `high_conf` → `intruder` either.)*
- RUNG 7 also requires the gate to be CLOSED. A car sitting at an open gate (ipcam03 fired,
  `family_arriving` not yet confirmed by AP roaming) failed every rung — RUNG 1 needs
  `arriving=on`, RUNG 7 needs gate closed, RUNG 8c needs grounds to be off — and dropped to
  the same catch-all.

**Fix (`security_logic.yaml`):** Added two rungs before the catch-all:
- RUNG 5c `gate_activity` — `gate and grounds and not arriving and not departing` (gate open,
  driveway/carport camera fired, not yet AP-confirmed). Reuses the existing gentle
  "Activity at gate — arrival or visitor?" router branch.
- RUNG 7b `grounds_low_confidence` — same guards as RUNG 7 minus the `ip_cam/high_conf`
  requirement, so a lone low-confidence grounds trigger gets its own zone-correct
  classification instead of borrowing the perimeter name.

**Fix (`security_automations.yaml`):** Added a dedicated router branch for
`grounds_low_confidence` titled `"⚠️ Activity in grounds"` (same severity/cooldown pattern as
`perimeter_threat`).

**Root cause 2 (wrong camera name):** `notify_security_events.yaml`'s `cam_entity` variable
read `{{ source }}`, and every router branch passes `source: "security_event_router"` (the
automation's own name, not a camera). The correct line —
`states('input_text.security_last_motion_camera')` — was present but commented out.

**Fix:** Restored `cam_entity` to read `input_text.security_last_motion_camera`.

---

### IMPROVEMENT — AcuSense IP camera debounce cut 30-45s → 5s (NVR cameras unchanged)
**Status:** ✅ DONE 2026-06-28 (user request, follow-up to BUG-S52)

Notification latency investigation (BUG-S52 follow-up) found the single largest
contributor to notification delay was the `delay_off` debounce on
`*_motion_valid` sensors in `cameras_processing.yaml` — 30-45s, inherited
uniformly from when all cameras were raw NVR pixel-diff motion (needed a long
hold to avoid false-positive flicker). The 5 AcuSense IP cameras
(ipcam01/02/03/04/05) use AI-filtered Smart Events (fielddetection/
linedetection/regionentrance) and are already far less prone to false triggers
than the NVR feed, so the long hold is mostly dead latency for them.

**Change:** `delay_off` cut from 30s/45s to 5s on all 5 ipcam motion_valid
sensors only. NVR cameras (cam04/05/07/09/12/14/15) and the ipcam
entrance_valid/exit_valid debounce sensors (still 30s — different mechanism,
drive arrival/departure stage1 direction logic, not raised by this
investigation) were left unchanged.

---

### BUG-S54 — Visitor at gate downgraded to warning (or silently suppressed) when only "some" family home
**Priority: HIGH | Status: ✅ FIXED 2026-07-02 (S17)**

**Symptom:** A real visitor at ipcam01 (09:34–09:37, 2026-07-02) generated two
`warning`-severity pushes ("🔔 Activity at gate — arrival or visitor?" then
"⚠️ Activity on front perimeter") instead of critical, and a third repeat event
5 minutes later produced no notification at all.

**Root cause:** RUNG 5a (`visitor`, critical) only fired when `allhome or not
anyhome` — i.e. only when the classifier was *certain* no family member could
be the person at the gate. With "some" family home (a common daytime state),
the event fell to the neutral RUNG 5b (`gate_activity`), hard-capped to
`warning` severity outside night hours. Separately, `input_boolean.maid_on_site`
had been manually toggled on at 08:00 (two hours before the scheduled 10:00
window) — `binary_sensor.staff_on_site` being on stretched the router cooldown
from 30s to 1800s, silently swallowing the third event.

**User directive:** false "arrival" noise (e.g. can't find your keys) is
acceptable; missing a real visitor is not. Visitor-at-gate should always be
critical and fast (<15s), with staff-hours filtering based on movement
pattern (loitering), not who's home.

**Fix (`security_logic.yaml`):** RUNG 5a/5b collapsed into one RUNG 5 —
`perim_front and entrance_valid and not gate and not arriving` → `visitor`
(critical) always, UNLESS `staff` is on AND the person is NOT loitering, in
which case → `service_person` (silent). New `binary_sensor.security_gate_loitering`
(`cameras_processing.yaml`) — `delay_on: 7s` on ipcam01 regionentrance, so
only sustained presence counts, not a quick pass-through.

**Fix (`security_automations.yaml`):** Visitor/gate_activity router cooldowns
simplified from `1800s if staff_on_site else 30s` to a flat 30s — staff
filtering now happens upstream in the classifier, so the long cooldown was
redundant and could mask a genuine new visitor arriving mid-staff-shift.
RUNG 5c (`gate_activity` for gate+grounds ambiguity, unrelated) still shares
the same router branch; its title/message/image corrected from stale
perimeter-front wording to grounds-based wording since RUNG 5b (the only
other rung that used to reach that branch) no longer exists.

**Latency:** non-staff visitor ≈4-5s end to end; staff-hours loitering case
≈11-12s (7s loiter threshold + 4s snapshot delay). Both under the 15s target.

---

### BUG-S55 — Stage1 misclassified an arrival as a departure (ipcam01 never fired)
**Priority: HIGH | Status: ✅ FIXED 2026-07-02 (S17)**

**Symptom:** Vicky's arrival at 12:50 pushed "🚗 Departure — vehicle leaving".
Stage 2 (AP-based confirm) found no family member's phone had disconnected,
logged "Unknown left", and suppressed it as likely staff — the correct
"🏠 Arrived (via WiFi) — Vicky home" only appeared 4 minutes later via an
unrelated presence pipeline (WiFi AP arrival detection). Same pattern also
occurred at 09:23 the same morning.

**Root cause:** `security_gate_vehicle_stage1`'s exit_valid branch only checks
`binary_sensor.ipcam01_street_driveway_up_motion_valid` recency to rule out a
false departure-on-arrival (BUG-S36, 2026-05-21). The street camera simply
never fired for this arrival. The real tell was available on-site:
`binary_sensor.ipcam03_driveway_entrance_valid` fired 35s *before* the gate
even opened — direct evidence a vehicle was already at the gate mouth — but
Stage1 never looked at it.

**Fix (`security_automations.yaml`):** exit_valid branch now also treats
`ipcam03_driveway_entrance_valid` recency (state=on OR age<90s) as arrival
corroboration, OR'd with the existing `ipcam01_recent` check. Uses the
earliest available on-site evidence instead of relying solely on the street
camera, which had missed the approach both times it happened this session.

---

### BUG-S56 — Notification "Camera:" field showed an unrelated camera, not the one in the attached image
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-02 (S17)**

**Symptom:** Gate/arrival notifications carrying an `ipcam03_driveway` snapshot
were labelled "Camera: Passage" (cam15).

**Root cause:** `notify_security_events.yaml`'s `cam_name` read
`input_text.security_last_motion_camera` — a GLOBAL tracker updated by
whichever camera fired most recently anywhere on the property, decoupled from
the image actually attached to that specific notification call. cam15_passage
happened to fire around the same moment as the gate event elsewhere in the
house.

**Fix:** `cam_name` now derives from the snapshot filename passed in `image`
first (every per-camera snapshot embeds the camera slug —
`ipcam03_driveway_<ts>.jpg`, `cam07_front_kitchen_<ts>.jpg` — matched against
the live `camera.<slug>` entity's `friendly_name`), falling back to the old
`security_last_motion_camera` behaviour only for slug-less images
(`security_latest.jpg`) or when no image is passed at all.

**Follow-up — this fix was incomplete, see BUG-S58.**

---

### BUG-S57 — RUNG 3 (family_movement) shadowed a genuine visitor at the gate
**Priority: HIGH | Status: ✅ FIXED 2026-07-03 (S17b)**

**Symptom:** A real visitor in the ipcam01 gate-approach zone at 07:27
(2026-07-03) produced no notification at all — not even a warning — despite
BUG-S54 (the previous day's fix making visitor-at-gate always critical).

**Root cause:** RUNG 3 — `(grounds or inside_any) and anyhome and not staff`
→ `family_movement`, silent — does not look at the perimeter at all. In the
05:25–05:29 UTC window, routine household motion (cam15 passage, cam12 pond,
cam04 carport) was active concurrently with the person genuinely standing in
ipcam01's gate-approach zone (`perim_front and entrance_valid`). RUNG 3 comes
before RUNG 5 in the "first match wins" ladder, matched on the ambient
household motion alone, and the classifier never reached RUNG 5. Concurrent
ambient grounds/inside motion is the normal condition of an occupied house —
this isn't a rare edge case.

**Verified separately:** the Hikvision app's 07:27 timestamp is accurate —
`binary_sensor.ipcam01_street_driveway_up_motion_valid` fired in HA at the
identical second, so this was not a camera/NVR logging delay.

**Fix (`security_logic.yaml`):** RUNG 3 gains a
`and not (perim_front and entrance_valid)` guard. Family/staff moving around
the grounds or inside the house is still silent as before; a concurrent,
specific gate-approach signal now falls through to RUNG 5 instead of being
absorbed.

---

### BUG-S58 — BUG-S56 fix incomplete: gate/arrival/visitor notifications mostly use per-ZONE images, not per-camera ones
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-03 (S17b)**

**Symptom:** After BUG-S56 was fixed (2026-07-02), a gate notification the
next morning still showed "Camera: Passage" for an `ipcam03_driveway` image.

**Root cause:** BUG-S56's fix derived `cam_name` from the camera slug embedded
in the snapshot filename passed via `image`. But gate/arrival/departure/
visitor notifications (the majority of calls) pass a per-ZONE rolling file —
`security_grounds_front_latest.jpg` — not a per-camera timestamped one, so the
slug lookup almost never resolved and fell through to the pre-existing
fallback: a raw regex on `cam_entity` (`input_text.security_last_motion_camera`)
that mangled `ipcam03_driveway` → `Ipdriveway` (`cam[0-9]+_` matches the
`cam03_` substring *inside* `ipcam03_driveway`, not just genuine NVR-style
`camNN_` prefixes).

**Fix (`notify_security_events.yaml`):** Added a middle tier — `cam_entity` is
already a full `camera.xxx` entity_id, so look up its own live `friendly_name`
via `state_attr()` directly before ever falling back to the regex. Regex path
now only used when `cam_entity` isn't a resolvable camera entity at all.

---

### BUG-S59 — Notification images rendering as a plain link instead of inline (malformed double query-string URL)
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-03 (S17b)**

**Symptom:** Notification images stopped opening inline in the push and
instead showed as a plain clickable `https://...` link — e.g.
`.../security_grounds_front_latest.jpg?v=1783057773?v=1783057777`.

**Root cause:** Every per-zone image path (`input_text.security_image_grounds_front`
etc.) is written WITH a `?v=<write-time-timestamp>` already appended
(`security_automations.yaml` zone-image write). `notify_security_events.yaml`'s
`img` variable unconditionally appended a SECOND `?v=<send-time-timestamp>`
on top, producing a malformed double-query URL that iOS could no longer parse
as an inline image attachment.

**Fix:** `img` now strips any query string the incoming `image` already
carries (`image.split('?')[0]`) before appending a single fresh cache-buster —
also more correct, since the write-time timestamp can be several seconds
stale by send time.

---

### BUG-S60 — Info/warning notifications structurally could never carry an image (notify.send_message rejects `data:`)
**Priority: HIGH | Status: ✅ FIXED 2026-07-03 (S17c)**

**Symptom:** Even after BUG-S56/S58/S59, info- and warning-severity
notifications still showed a plain text link instead of an inline image.

**Root cause:** The BUG-S59 fix only cleaned up the URL — it didn't address
that `notify.send_message` (used for info/warning per the 2026-07-01 rewrite,
see IMPROVEMENT note below Section 6's BUG-S52) genuinely cannot carry a
`data:` sub-field on this HA version (2026.6.4). Live-reproduced the error:
`extra keys not allowed @ data['data']` — the exact class of failure that
caused the 2026-06-28 outage. Worse: this aborts the ENTIRE script run, so
nothing downstream (Telegram mirror, etc.) executed either whenever an
info/warning notification tried to attach an image.

**Fix (`notify_security_events.yaml`):** Migrated info/warning off
`notify.send_message` onto the same 4 legacy `notify.mobile_app_<device>`
action calls the CRITICAL branch already used successfully. That path takes
an arbitrary `data:` sub-block, `image` included. Live-tested all three
severities end-to-end post-fix — all 4 devices fire cleanly with real image
attachments.

**Also added:** distinct warning-severity presentation — iOS gets
`push.interruption-level: time-sensitive` (breaks through Focus modes, one
tier below critical's DND-bypassing alarm channel); Android devices get a
new `channel: security_warning` (needs one-time on-device sound assignment —
Android can't accept a sound file over the wire the way iOS's `push.sound`
can).

---

### BUG-S61 — Telegram mirror for CRITICAL alerts silently crashing (inline_keyboard rejected the same way)
**Priority: HIGH | Status: ✅ FIXED 2026-07-03 (S17c)**

**Symptom:** Discovered while testing BUG-S60 — sending a critical-severity
test alert threw `extra keys not allowed @ data['inline_keyboard']` from the
Telegram mirror step. Phone push notifications were unaffected (they run in
an earlier step), but the Telegram copy of every critical alert — including
the "Acknowledge" button — has very likely been silently failing since the
2026-07-01 rewrite (predates this session).

**Root cause:** Same structural issue as BUG-S60 — `notify.send_message`
targeting the `notify.telegram_bot_5527` entity doesn't pass through
`inline_keyboard` either, for the same reason it won't pass `data`.

**Fix:** Switched both Telegram mirror branches (critical and non-critical)
from `notify.send_message` to the native `telegram_bot.send_message` action —
the same integration `telegram_bot.send_photo` (three steps later in the same
script) already used successfully. `inline_keyboard` and `parse_mode` are
native fields on that action; no wrapper involved. No `target:` needed,
mirroring `send_photo`'s reliance on the integration's configured default
chat. Live-tested: Telegram message + Acknowledge button now arrive
correctly.

**Separately found, NOT fixed (infra, not YAML):** `telegram_bot.send_photo`
fails with "Failed to load URL: All connection attempts failed" for
`https://ha.dunners.tech/...`. This was very likely masked until this session
because the inline_keyboard crash above was aborting the script before
execution ever reached the send_photo step.

**2026-08-21 — root-cause theory retracted, still genuinely open.** The
original "`ha.dunners.tech` resolves to `10.10.1.5`, nothing listening"
diagnosis is stale: live DNS lookup now resolves to a Cloudflare anycast
address, and the user confirmed local + public + VPN access all work
correctly today — the network/DNS layer is not the problem, and PROJECT_STATE
guesses building on the old theory were wrong. **This bug needs re-diagnosis
from a fresh live occurrence** (exact HA log error text at the moment
`telegram_bot.send_photo` next fails) rather than more theorizing from stale
notes — not attempted this session.

---

### BUG-S62 — Visitor/gate-activity/departure notifications could show the wrong camera's image
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-09**
**File:** `packages/security/security_automations.yaml` (`security_event_router`, `presence_departure_stage1` or equivalent departure automation)

**Symptom:** Three related but distinct image-selection bugs, all sharing the
root cause that a shared/general-purpose image slot was read instead of the
zone- or camera-specific one:

**Bug 1 — RUNG 5 (visitor) image via `zone_label` instead of the perimeter-front
slot directly.** RUNG 5 (`security_logic.yaml`) is unconditionally
`perim_front and entrance_valid` — always a street/gate-approach event — but
the router looked up its image via `zone_label`, a general-purpose "most
relevant zone right now" ladder that checks inside zones (garage/main house/
bedroom passage) FIRST. If any inside camera happened to be active at the same
moment (common in an occupied house), `zone_label` reported that unrelated
inside zone instead of "perimeter front" — and the old `zone_img` map didn't
even have inside-zone keys, so it silently fell back to whatever camera fired
last anywhere on the property. **Fix:** read `input_text.security_image_perimeter_front`
directly, matching the "Activity on front perimeter" branch's pattern (which
never had this bug). Message text also corrected from `"Person approaching
gate on {{ zone }}"` (misleading when `zone` was an unrelated inside zone) to
a fixed "Person confirmed in the gate approach zone."

**Bug 2 — RUNG 5c (gate_activity) image from the shared grounds-front slot.**
This branch requires `gate and grounds` — per the code's own comment,
"grounds" here means ipcam03 driveway / cam04 carport — but read straight
from `input_text.security_image_grounds_front`, a slot written by THREE
cameras (ipcam03 driveway, cam04 carport, AND cam07 kitchen — see BUG-S48). If
cam07 fired during the 4s capture delay, the shared slot held a kitchen image
instead of the driveway one. BUG-S48's fix (prefer the exclusive
`ipcam03_driveway_history` slot) was only ever applied to Arrival Stage 1.
**Fix:** mirrored the same preference here — read `ipcam03_driveway_history`
first, fall back to the shared slot only if empty.

**Bug 3 — Departure notification, same gap as Bug 2.** Departure is confirmed
via `ipcam03_driveway_exit_valid` (same camera as arrival), but the departure
branch read the raw shared `security_image_grounds_front` slot instead of the
BUG-S48 pattern already applied to the arrival branch immediately above it in
the same file — a car leaving could show a stale cam04/cam07 image if either
fired in the same window. **Fix:** same `ipcam03_driveway_history`-preferred
lookup as Bug 2.

---

### BUG-S63 — "Perimeter activity" false positive on every HA restart
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-09**

**Symptom:** User received a "⚠️ Perimeter activity" push notification
("Activity outside boundary, no presence explanation... home: no | arriving: no
| departing: yes...") shortly after every HA restart/reload, even when family
was actually home.

**Root cause:** `binary_sensor.anyone_connected_home` (presence_core.yaml)
builds its "anyone home" list from each family member's AP-location sensor,
rejecting members in `unavailable`/`unknown`/etc — it has a 5min `delay_off`,
but that only smooths a transition *from* "on"; at boot there's no prior "on"
state, so if UniFi hasn't repopulated the AP sensors yet the binary sensor
computes straight to `off` with no grace at all. Separately,
`binary_sensor.family_departing` (presence_confidence.yaml) treats
`unavailable` as "away", so anyone who was home before the restart (per the
restored `who_was_home_snapshot`) reads as departing the instant their AP
sensor is `unavailable`. Together these fed RUNG 6 (`perimeter_threat` in
`security_logic.yaml`: `perim and not arriving and not anyhome and med_conf`)
a `home: no` reading that was wrong, not stale-but-absent — the router's
existing `not_from: [unknown, unavailable]` guard (`security_automations.yaml`)
can't catch this because the classifier's output is a normal-looking string,
never literally `unknown`.

**Existing mechanism, not wired up:** `suppress_security_after_restart`
(presence_boundary.yaml) already forces `input_boolean.guest_mode` ON for 2min
after every `homeassistant: start` event, specifically to cover "HA restart /
UniFi reconnect / AP reload / Sensor reload" per its own header comment. RUNG
7 (intruder) and RUNG 8 (grounds_low_confidence) already exclude `guest_mode`
in their conditions — RUNG 6 (perimeter_threat) was simply never wired to
check it, an inconsistency rather than a missing mechanism.

**Fix:** Added `and not guest` to RUNG 6's condition in `security_logic.yaml`,
matching RUNG 7/8. No new infrastructure — reuses the existing
`suppress_security_after_restart` 2-minute post-restart window.

**Cross-reference:** Same class of bug as POWER_CONTRACT.md Issue 18's
follow-up fix and NETWORK_CONTRACT.md BUG-NET05, fixed in the same session —
all three were "valid-looking-but-wrong value defeats a not_from guard" cases
triggered by restart/reload timing.

---

### BUG-S64 — `input_text.security_last_path` missing `max: 255`, silently dropping writes over 100 chars
**Priority: LOW | Status: ✅ FIXED 2026-07-10**

**Symptom:** Log-review session found repeated `WARNING ... [homeassistant.components.
input_text] Invalid value: <zone chain> (length range 0 - 100)` entries in `ha core logs`,
e.g. `"Rear Left — Pond → Street Upper (outside) → Driveway (inside gate) → Carport →
Driveway (inside gate)"`.

**Root cause:** `security_track_movement_path` (`security_automations.yaml`) builds a
5-zone rolling path string (`path[-5:] | join(' → ')`) and writes it to `input_text.
security_last_path`. With the current zone name lengths (e.g. "Street Upper (outside)",
"Driveway (inside gate)"), a full 5-zone path regularly exceeds 100 characters. The helper
definition in `security_helpers.yaml` never set `max:` on this field, leaving it at HA's
default of 100 — this entity's own row in this contract's entity table (Section on input_
text inventory) already documented `max: 255`, but the YAML never matched it. Every write
over 100 chars was silently rejected by `input_text.set_value`, so the tracked path simply
stopped updating whenever it grew past 5 short zone names.

**Fix:** Added `max: 255` to `input_text.security_last_path` in `security_helpers.yaml`,
matching the documented spec and its `max: 255` siblings (`security_motion_sequence`,
`security_event_images`, `door_alert_last_open`) in the same file.

---

### BUG-S65 — Grounds-rear zone image + global "last camera"/"last image" trackers stuck on stale medium/high-confidence events (pool/pond notifications + dashboard mismatch)
**Priority: HIGH | Status: ✅ FIXED 2026-07-17**

**Symptom:** User received a "⚠️ Activity in grounds" push at 15:36 (2026-07-15)
correctly reporting `cam: cam12_back_pond, conf: low`, but the attached image was
timestamped 07-11 22:12 (4 days stale) and showed IPCam04-Pool-Bar, while the
notification's own "Camera:" field said "Cam04-Car-Port-Front" — three different
camera identifiers in one notification, none matching the actual trigger. Separately,
the Overview dashboard's Security Status card showed the correct real-time trigger
camera next to the same stale image, "not lining up" with the push.

**Root cause:** Same structural gate as BUG-S47, never extended to this zone/layer.
`security_capture_best_snapshot` (`security_automations.yaml`) only writes zone/global
image-tracking entities when `sensor.security_movement_confidence` is `medium`/`high`.
Per the movement-confidence engine (`security_logic.yaml`), cam12 (pond) and cam09
(back bedroom) are NVR/no-AI and structurally can never reach medium/high alone —
cam09 isn't even in the confidence engine's `rear` set, so it caps at `low`/`none`.
RUNG 7b (`grounds_low_confidence`, added BUG-S52) exists specifically to still notify
on these low-confidence-only events — but three downstream trackers were never told
about that design decision and kept the gate:
1. `input_text.security_image_grounds_rear` (cam12/cam09/ipcam04 zone slot) — read by
   the router for any `grounds rear` notification image.
2. `input_text.security_last_motion_camera` (GLOBAL, all zones) — read by
   `notify_security_events.yaml`'s `cam_name` for the "Camera:" field.
3. `input_text.security_last_motion_image` (GLOBAL, all zones) — read by
   `sensor.security_last_image_url`, which feeds the Overview dashboard's "Latest
   Image". The dashboard's "Camera:" line uses `sensor.security_trigger_camera`
   instead (real-time, ungated) — pairing a live-accurate camera name with a
   potentially days-stale global image is exactly why they stopped lining up.

**Fix:** `security_capture_each_camera_motion` (fires on every `*_motion_valid`
off→on transition, unconditional of confidence — already proven safe by the BUG-S47
inside-camera fix) now also writes: `security_image_grounds_rear` for cam12/cam09/
ipcam04, and both global trackers (`security_last_motion_camera`,
`security_last_motion_image`) for every camera. These entities now genuinely mean
"last motion", not "last medium/high-confidence motion". `security_automations.yaml`
modified.

---

### BUG-S66 — Dashboard "Event Timeline" card silently skipped low-confidence-only events
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-17**

**Symptom:** Found investigating BUG-S65 — the security-control dashboard's "🎞️ Event
Timeline" card (`lovelace.dashboard_operations`) reads `input_text.security_event_session`.
That entity was only appended to inside `security_capture_best_snapshot`, gated on
medium/high confidence — so an event like the cam12 pond trigger from BUG-S65, despite
generating a real push notification, would never appear in the timeline at all.

**Fix:** Moved the "EVENT SESSION APPEND" step from `security_capture_best_snapshot` to
`security_capture_each_camera_motion` (unconditional of confidence), same pattern as
BUG-S65. Left in the original automation it would have double-appended for every
medium/high event (both automations fire together in that case), filling the 2-entry
rolling buffer with near-duplicate consecutive entries instead of distinct events.
`security_automations.yaml` modified. (`security_motion_sequence` and
`security_event_images` have the same gate but are not read by any dashboard —
left as-is, out of scope.)

---

### IMPROVEMENT-S67 — Daytime `grounds_low_confidence` severity downgrade with corroboration escalation
**Priority: MEDIUM | Status: ✅ SHIPPED 2026-07-17 (user request, not a bug)**

**Context:** RUNG 7b (`grounds_low_confidence`) has no time-of-day gate by design — see
its comment in `security_logic.yaml` — because it exists specifically so genuine
low-confidence grounds motion (cam04/cam07/cam09/cam12, all NVR/no-AI pixel-diff) isn't
silently dropped. But with nobody home, daytime shadows/glare/insects on these cameras
generate frequent full-"warning" pushes with no way for the classifier to tell noise
from a real event.

**Change:** `security_event_router`'s `grounds_low_confidence` branch now downgrades a
single, uncorroborated daytime occurrence to `information` severity (quieter push, no
Telegram/Vicky mirror per the severity table in `notify_security_events.yaml`) instead
of `warning`. It escalates back to `warning` if any of: it's a repeat within the same
15-minute window (new `counter.security_grounds_low_confidence_count`, reset by new
automation `security_reset_grounds_low_confidence_counter` after 15 min of grounds
quiet), more than one grounds camera is active at once, or it's nighttime
(`binary_sensor.night_confirmed` — unchanged full-warning behavior). New counter helper
in `security_helpers.yaml`; branch logic in `security_automations.yaml`.

---

### BUG-S68 — `dogs_inside_prompt` action buttons never actually existed; departure prompt was ON-only with no tap target at all
**Priority: LOW | Status: ✅ FIXED 2026-07-17**

**Symptom / doc-drift found:** NOTIFICATIONS_CONTRACT.md's `script.notify_security_event`
"Extended Fields" entry (dated 2026-06-14) claimed `dogs_inside_prompt: true` "replaces gate
action buttons with `DOGS_INSIDE_ON` / `IGNORE` in all severity levels." That was never true.
`notify_security_events.yaml` had no mechanism to attach a mobile action button at all —
`dogs_inside_prompt` only ever controlled quiet-hours bypass and Telegram suppression. The
departure "🐕 Dogs home alone?" push (`security_automations.yaml`, Stage 1 departure sequence)
was pure text with no tappable button for its entire life. Same root-cause class as BUG-A12
(garden `TURN_OFF_POND_PUMP`) — a handler automation (`dogs_inside_from_notification`) existed
and was correctly listening for the `DOGS_INSIDE_ON` event, but nothing ever emitted it.

**Fix (bundled with ALERTS_CONTRACT.md BUG-A13, same session):** added `actions` (mobile) and
`telegram_action` (Telegram) passthrough fields to `script.notify_security_event`, mirroring the
proven `notify_system_event` pattern from BUG-A12. The departure dogs-prompt call site now passes
two real buttons — **"🐕 Yes, Inside"** (`DOGS_INSIDE_ON`, existing handler unchanged) and
**"🚫 Not Inside"** (`DOGS_INSIDE_OFF`, new handler `dogs_inside_off_from_notification`, turns
`input_boolean.dogs_inside` off) — making it a genuine two-way toggle instead of ON-only. Per
user request ("turn on or off"). Telegram remains suppressed for this prompt specifically
(unchanged, deliberate — phone-action-only design).

**Tested:** YAML/`ha core check` clean. Not yet live-verified against a real departure event —
next vehicle-leaving-alone scenario should confirm both buttons render and both handlers fire.

---

### BUG-S69 — `security_event_classification`'s `reason` attribute used a derived/lagging `perim` aggregate, disagreeing with its own title
**Priority: HIGH | Status: ✅ FIXED 2026-07-17**

**Symptom:** Live push: title "⚠️ Perimeter activity" / "Activity outside boundary, no
presence explanation", but body read `zones: Beds | ... | cam: cam15_passage` — cam15 is
an inside passage camera, not a perimeter one, so the body flatly contradicted its own
title and made it look like an inside camera had been mislabelled as a perimeter event.

**Root cause:** The classifier's `state:` block (which produced the `perimeter_threat`
title) computes `perim` directly: `is_state(security_perimeter_front_motion,'on') or
is_state(security_perimeter_rear_motion,'on')`. The `reason` attribute — same sensor,
rendered in the same pass — instead read `binary_sensor.security_perimeter_motion`
(`security_zones.yaml`), a *derived* template sensor built from those exact same two
entities one hop removed. Derived/chained template sensors in this codebase lag a render
cycle behind their inputs (same class as BUG-NET05/06/S63) — so at the instant a real
perimeter camera fired, the fast path (`state:`) saw it immediately and correctly titled
the event "Perimeter activity", while the slow path (`reason`, via the aggregate) hadn't
caught up yet and only reflected the concurrently-active cam15 passage motion.

**Fix:** `reason`'s `perim` now computed identically to `state:`'s — directly from
`security_perimeter_front_motion`/`security_perimeter_rear_motion`, no aggregate hop.
`security_logic.yaml` modified.

---

### BUG-S70 — Notification "Camera:" field still wrong after BUG-S65 (regression risk introduced by that fix)
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-17**

**Symptom:** Live push for a `grounds_low_confidence` (cam15_passage) event showed
"Camera: Cam12-Back-Pond" while the attached image was correctly Cam15-Passage.

**Root cause:** `cam_name`'s fallback tier reads `input_text.security_last_motion_camera`
— a GLOBAL "whoever fired most recently anywhere on the property" tracker (see BUG-S58).
BUG-S65 (earlier today) made this tracker update on *every* motion event instead of only
medium/high-confidence ones, to fix stale images — but for notifications using a per-ZONE
image file (the common case: gate/arrival/departure/visitor/grounds_low_confidence/
perimeter_threat), that same change made the "Camera:" field *more* likely to drift,
since now any camera firing anywhere on the property in the few seconds between
classification and delivery overwrites it, even though the image itself stays correctly
zone-locked. Confirmed live: cam12 fired a few seconds after the cam15 event classified,
flipping the global tracker before the notification actually sent.

**Fix:** `notify_security_events.yaml`'s `cam_name` now has a new top-priority tier —
`reason_cam`, extracted via regex from the message text's own `cam: <slug>` (present in
every branch whose message embeds `{{ reason }}`, i.e. exactly the branches that also use
a per-zone image). This text is generated by `security_event_classification`'s `reason`
attribute at classification time, from the same `trigger.to_state` the image's
`zone_label` was derived from — guaranteed consistent with the attached image, unlike the
volatile global tracker. Falls through to the pre-existing slug/entity/regex tiers
unchanged for branches that don't embed `reason` in their message (fully backward
compatible). `notify_security_events.yaml` modified.

---

### BUG-S71 — Plain "Main Gate" opened/closed ping showed an unrelated camera + duplicated the vehicle-classifier notification
**Priority: MEDIUM | Status: ✅ FIXED 2026-07-27**

**Symptom:** Live pushes: "Main Gate — Main gate closed — Camera: Cam09-Back-Bedroom" and
"Main Gate — Main gate opened — Camera: Cam12-Back-Pond" — both showing cameras with no
relation to the gate (back bedroom, pond). Same underlying gate-open events also produced
a second, differently-formatted push — "🚗 Gate opened — vehicle entering" — with the
correct `IPCam03-Driveway` camera, from a completely separate automation.

**Root cause 1 (wrong camera):** `notify_gate_opened`/`notify_gate_closed`
(`alerts_doors.yaml`) never embedded a `cam:` hint in their message text and their fixed
snapshot filename (`gate_alert_main_gate_latest.jpg`) doesn't match the camera-slug pattern
`notify_security_events.yaml`'s `cam_name` resolver looks for (see BUG-S56/58/70) — every
tier before the volatile global `input_text.security_last_motion_camera` tracker missed, so
`cam_name` fell through to whichever camera fired most recently ANYWHERE on the property,
unrelated to this gate event. Only these two automations were ever exposed to this gap —
every branch fixed by BUG-S70 embeds `reason`/`cam:` in its message and was unaffected.

**Root cause 2 (duplicate notification):** `notify_gate_opened` fires on
`binary_sensor.main_gate_sensor` off→on with no further gating — the same trigger
`security_gate_vehicle_stage1` (`security_automations.yaml`) uses for its own arrival
branch (`ipcam01` seen recently = vehicle from street). The two automations were never
coordinated, so every vehicle arrival produced both the plain ping and the richer
classifier push for the same physical event. Departure has the same shape: `notify_gate_
closed` fires on gate close with no awareness that `security_gate_vehicle_stage1`'s
departure branch (triggered independently by `ipcam03_driveway_exit_valid`) already sent
"🚗 Departure — vehicle leaving" for the same car.

**Fix:**
1. `notify_security_events.yaml` — added an optional `camera_override` script field.
   When set, its `friendly_name` wins the `cam_name` resolution outright, above even the
   `reason_cam` tier from BUG-S70. Existing calls that don't pass it are unaffected.
2. `alerts_doors.yaml` — both `notify_gate_opened` and `notify_gate_closed` now pass
   `camera_override: camera.ipcam03_driveway` (the correct, physically-relevant gate
   camera for both events).
3. `alerts_doors.yaml` — both automations gained a `condition:` mirroring
   `security_gate_vehicle_stage1`'s own gating booleans exactly (`ipcam01` recent < 180s
   for open; `ipcam03_driveway_exit_valid` recent < 120s for close). Each plain ping now
   only fires when the smart classifier will NOT — i.e. pedestrian/domestic-staff gate
   events, or genuinely ambiguous cases the classifier's own `default` branch silently
   logs. Vehicle events now produce exactly one notification.
4. `notify_gate_closed` also gained its own fresh `camera.snapshot` (mirroring
   `notify_gate_opened`'s existing one) plus `image:`, since it now only fires for the
   non-vehicle case and a real photo is worth attaching.

**Not addressed / lower-risk residual:** the 180s/120s recency windows reused here are the
same values `security_gate_vehicle_stage1` already relies on (180s tuned live via BUG-S38
2026-05-23, widened after a real missed arrival — human/intercom response time, not camera
detection lag). No new thresholds were invented. Live-verify with a real vehicle
arrival/departure and a real pedestrian gate-open to confirm the suppression lines up in
practice — not yet observed live post-fix.

---

### BUG-S72 — Arrival image lock could inherit a stale frame with no age check
**Priority: HIGH | Status: ✅ FIXED 2026-07-27**

**Symptom:** Live push: "🏠 Arrival confirmed — Vicky, Tayla home at 14:43" carried a photo
of a domestic worker with a bucket, timestamped 09:49 — over 4 hours stale, unrelated to
the actual arrival.

**Root cause:** The Stage 1 arrival-image lock (`security_automations.yaml`, BUG-S41/S48)
reads whatever is currently in `input_text.ipcam03_driveway_history` at T+5s after gate-
open and treats it as "the arrival photo" — but never checked how OLD that entry was. If
ipcam03 hadn't fired a fresh AI event in that exact 5s window (gate opened by remote, car
slow/quiet to cross the driveway zone), the lock silently inherited whatever frame was
already sitting in history from an earlier, unrelated motion event. Stage 2 then reused
that same locked (and stale) image unchanged 3.5 minutes later for the "Arrival confirmed"
push.

**Fix (`security_automations.yaml`, arrival branch of `security_gate_vehicle_stage1`):**
Before locking, now extracts the `?v=<timestamp>` already embedded in the history entry's
own filename and checks it's under 20s old. If fresh, locks it as before (per-camera slot,
still preferred over the shared `security_image_grounds_front` per BUG-S48 — no change to
that priority). If stale or empty, takes a real `camera.snapshot` of `camera.ipcam03_
driveway` right then instead of trusting the old frame, and locks that fresh capture.

**Not addressed:** the identical stale-lookup pattern (read `ipcam03_driveway_history`'s
last entry with no age check) is still present verbatim in the departure branch's inline
image (`security_automations.yaml` ~line 1643) and in the RUNG 5c `gate_activity` router
branch (~line 838, BUG-S62 Bug 2). Both are the same bug class as this one, just not yet
observed live and not in scope for this fix — flagging for a follow-up pass if a stale
departure/gate_activity image turns up.

---

### BUG-S73 — Critical/intruder inside-zone notifications could carry an hours-stale image (arming-gate + no-fresh-edge race)
**Priority: HIGH | Status: ✅ FIXED 2026-08-04**

**Symptom:** Live push: "🚨 INTRUDER — INSIDE (main house)" fired at 23:00 (`home: all`,
`conf: none`, `cam: cam14_lounge`) carrying a photo timestamped 05:04 that same day — nearly
18 hours stale.

**Root cause (two factors, both in `security_automations.yaml`):**
1. **Arming stop-guard skips the BUG-S47 fix too.** `security_capture_each_camera_motion`
   (the automation BUG-S47 patched to write `security_image_inside_main/_garage/_bedrooms`
   unconditionally of confidence) has an earlier guard (~L292-320) that does `stop:` —
   halting the *entire* automation run, including everything after it — whenever
   `input_boolean.inside_cameras_armed` / `_passage_armed` is off. Those booleans are only
   auto-armed when nobody's home or at the bedtime schedule, so every real cam14/cam05/cam15
   motion event that happens while the family is home skips the image write entirely. The
   BUG-S47 fix was never actually unconditional for the case it was written to fix.
2. **RUNG 2.5 can classify off a stale edge.** RUNG 2.5 (`security_logic.yaml`, stay-mode
   lounge intrusion) requires `inside_cameras_armed` = on, which auto-arms at 23:00 bedtime.
   Confirmed live via logbook: cam14_lounge fired at 22:54 and 22:58 (unarmed — writes
   skipped per #1), then at exactly 23:00:00 — the instant the arming boolean flipped —
   `critical_intrusion` fired off the already-latched motion state. No *new* motion_valid
   rising edge occurred at that instant, so `security_capture_each_camera_motion` never
   re-triggered and no fresh snapshot was taken at all. The router then read whatever was
   last in the slot: 05:04am, the last time cam14 fired while the zone happened to already
   be armed (before anyone was up).

The router's image lookup (`img`/`critical_img` variables) had no freshness check on the
zone slot it read — same defect class as BUG-S72, just never applied to this path.

**Fix (`security_automations.yaml`, `security_event_router`):** Consolidated the router's
two separate, duplicated zone→slot lookups (the shared `img` variable used by
perimeter_threat/grounds_low_confidence/intruder, and critical_intrusion's own inline
`critical_img`) into one. For the three inside zones only (main house/garage/bedroom
passage — the ones gated by the arming stop-guard), it now extracts the slot's embedded
`?v=<timestamp>` and checks it's under 60s old; if stale (or empty), takes a real
`camera.snapshot` of the correct camera (cam14/cam05/cam15) to
`/config/www/inside_zone_locked_latest.jpg` right before notifying, same live-snapshot-
fallback pattern as BUG-S72's arrival-lock fix. critical_intrusion now reuses the shared
`img` variable instead of recomputing its own (unfixed) copy — removes the duplication that
let this fix drift out of sync with BUG-S72's pattern in the first place. Perimeter/grounds
zones are untouched — their slots aren't gated by the arming stop-guard and were not
observed stale.

**Not addressed (deliberately, in scope for a follow-up if it surfaces live):** the arming
stop-guard itself (~L292-320) still skips writing `security_last_motion_camera`/
`security_last_motion_image`/`security_event_session`/history for cam14/cam05/cam15 while
unarmed — this fix only guarantees the *notification* image is fresh, not the dashboard's
per-camera history/timeline entries for those three cameras during unarmed hours.

---

### BUG-S74 — grounds_low_confidence push showed the wrong camera name AND a 25-minute-stale, wrong-zone image (trigger_camera propagation race)
**Priority: HIGH | Status: ✅ FIXED 2026-08-13**

**Symptom:** Live push at 07:26 (2026-08-13): "⚠️ Activity in grounds" — `zones: Grounds |
gate: closed | home: no | arriving: no | departing: no | staff: no | conf: none | cam:
none`. "Camera:" field said "Cam09-Back-Bedroom". Attached photo was `security_grounds_
front_latest.jpg`, timestamped 07:00:55 — showing ipcam03_driveway and a car leaving
through the gate, 25 minutes stale and from an unrelated earlier departure event.
Confirmed via `home-assistant_v2.db` that the actual, real-time trigger was `camera.
cam12_back_pond` firing at 07:26:21 (`group.security_grounds_rear_cameras` → on,
`sensor.cam12_back_pond_last_event` and `input_text.cam12_back_pond_history` both updated
at 07:26:21-22) — a grounds-**rear** event, not front, and neither cam09 nor the driveway.

**Root cause (two related propagation races, both starting from the same fact:
`sensor.security_trigger_camera` is a template sensor derived FROM the `*_motion_valid`
sensors one hop removed, and can still read `'none'` for a render cycle after a fresh
trigger before it catches up — same lag class as BUG-S63/BUG-NET05/06):**
1. **Zone/image misroute (`security_logic.yaml`).** `zone_label`'s grounds branch chose
   `'grounds rear'` vs `'grounds front'` by checking `trig_cam in rear_cams`, where
   `trig_cam = states('sensor.security_trigger_camera')`. On this event `trig_cam` was
   still `'none'` when `zone_label` rendered (proven by `reason`'s own `cam_s`, built from
   the same value, literally embedding `cam: none` in the delivered message) — so it fell
   to the `else` branch, `'grounds front'`. The router (`security_automations.yaml`
   `security_event_router`) maps `'grounds front'` → `input_text.security_image_grounds_
   front`, which hadn't been touched since ipcam03's 07:00:55 departure snapshot — the
   BUG-S65 fix (unconditional-of-confidence write) only applies to whichever slot the zone
   *actually* resolves to, so a front/rear misroute bypasses it entirely.
2. **Camera-name misroute (`notify_security_events.yaml`).** With `reason_cam` = `'none'`
   (per #1), `cam_name` fell through to the volatile global tracker `input_text.security_
   last_motion_camera`. `security_capture_each_camera_motion` (`security_automations.yaml`)
   is the automation that keeps this tracker current on every camera unconditionally
   (BUG-S65) — but it does so *after* a deliberate `delay: "00:00:01"` (added for the NVR
   snapshot to be ready). The classification→router→notify path has no equivalent delay
   and reads the tracker within the same second the triggering `motion_valid` sensor turns
   on, so it read the tracker's previous value — `cam09_back_bedroom`, last written ~10
   minutes earlier at 07:16:01 — instead of the write already queued behind cam12's delay.

**Fix:**
1. `security_logic.yaml` (`sensor.security_event_classification`) — `zone_label`'s grounds
   branch and `reason`'s `cam_s` both gained a direct fallback: when `sensor.security_
   trigger_camera` reads `'none'`, scan the 6 grounds `*_motion_valid` sensors directly
   (same hop as `binary_sensor.security_grounds_motion` itself, no extra propagation lag)
   instead of trusting the laggy derived sensor. Fixes both the misleading `cam: none` text
   and the front/rear zone misroute at the source.
2. `security_automations.yaml` (`security_capture_each_camera_motion`) — hoisted the
   `input_text.security_last_motion_camera` write to happen immediately after the arming
   guards, *before* the 1s snapshot-settle delay, so it wins the race against the notify
   pipeline. The image-path writes (which genuinely need the snapshot file to exist first)
   are untouched and still happen after the delay.

**Not addressed:** the same `trig_cam`-derived pattern is still used as-is for perimeter/
gate zone_label branches (not observed misrouting live — perimeter/gate cameras use 5s
AcuSense debounce, not the 30-45s NVR debounce that gave this race room to matter) and for
`img_slot`'s inside-zone map (already covered by BUG-S72/S73's own freshness checks). Flag
for a follow-up if a perimeter/gate equivalent turns up live.

**Correction — this fix was incomplete, caught live the same day (2026-08-14), see
BUG-S75.** The `cam_s` fallback above only fired when `sensor.security_trigger_camera`
read `'none'`. It missed the far more common failure: that sensor is a single GLOBAL
"any active camera anywhere" value on a fixed priority list (cam14 lounge / cam15 passage
rank above every outdoor camera) — so whenever an inside camera happened to be active for
any unrelated reason, it won that global slot and got embedded in the reason text
regardless of which zone the notification was actually about. Observed live: a genuine
front-perimeter event (ipcam01/02, correct zone/title) carried `cam: cam15_passage` because
cam15 was active at the same moment — and that wrong name then fed straight into
`notify_security_events.yaml`'s highest-priority `reason_cam` tier, putting
"Camera: Cam15-Passage" on a front-perimeter push. Rewritten (`security_logic.yaml`) to
never read the global `sensor.security_trigger_camera` for this text at all — `cam_s` now
scans only the cameras belonging to the same zone the block already determined
(garage/main/bedrooms/grounds/perimeter-front/perimeter-rear), mirroring `zone_label`'s own
zone logic instead of a separate, zone-agnostic global sensor. Verified via `ha core check`
+ live `template.reload`; `sensor.security_event_classification` confirmed rendering
cleanly post-reload.

---

### BUG-S75 — Four more instances of the BUG-S65/S72/S73 confidence-gate/no-freshness-check pattern, found auditing the rest of the pipeline after BUG-S74
**Priority: HIGH | Status: ✅ FIXED 2026-08-13**

Not a live symptom — found by auditing the rest of `security_automations.yaml` for the same
defect class as BUG-S74 immediately after fixing it, on request. All four were real, open
gaps; none had been exercised live yet at the time of the fix.

**Gap 1 — `security_image_grounds_front` / both perimeter slots had no unconditional-write
path.** BUG-S65 (2026-07-17) fixed this exact confidence gate for `security_image_grounds_
rear` only (`security_capture_each_camera_motion` writes it unconditional of confidence).
The front-zone slot and both perimeter slots were never given the equivalent — they still
relied solely on `security_capture_best_snapshot`, gated on medium/high confidence. A lone
low-confidence trigger from `cam04`/`cam07` (front) — the same NVR/no-AI cameras that made
BUG-S65 necessary for the rear zone — would show a stale front photo, the same failure mode
BUG-S74 was called in for, just not misrouted to the wrong zone anymore.
**Fix:** added matching unconditional-write blocks for `security_image_grounds_front`,
`security_image_perimeter_front`, and `security_image_perimeter_rear` alongside the
existing grounds-rear block.

**Gap 2 — the router's freshness check (`img_fresh`) only ever covered the 3 inside zones.**
`inside_zone_cam == ''` short-circuited `img_fresh` to always `true` for every grounds/
perimeter zone — i.e. `perimeter_threat`, `grounds_low_confidence` (the exact branch BUG-S74
fired on), and `intruder` had **zero staleness protection** on their `{{ img }}`, even after
BUG-S74's zone-routing fix. This is the actual mechanism that let this morning's 25-minute-
old photo through in the first place, and it was still open for the front/perimeter case.
**Fix:** generalized `inside_zone_cam` → `zone_snapshot_cam`, naming a live-snapshot camera
for every zone the classifier produces (not just the inside three): grounds front→ipcam03,
grounds rear→ipcam04, perimeter front→ipcam01, perimeter rear→ipcam05, gate→ipcam03. The
60s freshness check and live-snapshot fallback (previously inside-only) now apply uniformly.
Fallback file renamed `inside_zone_locked_latest.jpg` → `security_zone_locked_latest.jpg`
to reflect the wider scope (only reference to the old name was this same code).

**Gap 3 — two branches read `ipcam03_driveway_history`'s last entry with no age check.**
Flagged explicitly as unaddressed in BUG-S72's writeup and never closed: the `gate_activity`
branch's `ga_img` and the `departure` push's inline image both took the last history entry
unconditionally, however old, with no live-snapshot fallback — unlike the arrival branch
immediately above them, which got the age-check+live-snapshot treatment in BUG-S72.
**Fix:** mirrored the arrival branch's exact pattern (check embedded `?v=<timestamp>`, must
be <20s old, else take a real `camera.snapshot` of `camera.ipcam03_driveway`) onto both.

**Gap 4 — arming stop-guard blocked the camera-name tracker too, not just images/history.**
BUG-S73 explicitly deferred this: `security_capture_each_camera_motion`'s arming guards
(cam14/cam05 need `inside_cameras_armed`, cam15 needs `inside_cameras_passage_armed`) `stop:`
the *entire* automation run — including BUG-S74's newly-hoisted `security_last_motion_camera`
write — whenever the family is home. So a notification's "Camera:" field could still fall
back to a stale/wrong name sourced from one of these three cameras during normal at-home
hours. **Fix:** moved the `security_last_motion_camera` write (name only — a plain string,
no snapshot dependency) above both arming guards, so it's unconditional except for the
master `security_system_enabled` kill switch. The snapshot itself, per-cam history, zone
image slot, and event-session entries for cam14/cam05/cam15 remain deliberately gated by
arming — that gate exists on purpose to cut snapshot churn while the family is home, and
forcing it open would reintroduce the churn BUG-S73's guard was added to prevent. Removed
the now-redundant duplicate `security_last_motion_camera` write further down the same
automation (same value, same run — harmless but dead code once hoisted).

**Verification:** `ha core check` valid; `template.reload` + `automation.reload` via the
Supervisor API confirmed `security_capture_each_camera_motion`, `security_capture_best_
snapshot`, `security_event_router`, `security_gate_vehicle_stage_1_direction_check`,
`security_arrival_stage_2_confirm_who_arrived`, and `security_departure_stage_2_confirm_
who_left` all came back `on` post-reload; `sensor.security_event_classification` confirmed
still rendering correctly post-reload (`cam: cam15_passage` on a live cam15 event).

---

### BUG-S76 — `sensor.security_event_classification` title/body/camera could disagree; ladder fallback mislabelled non-perimeter events as "Perimeter activity"
**Priority: HIGH | Status: ✅ FIXED 2026-08-23**

**Symptom:** Live push: title "⚠️ Perimeter activity" / "Activity outside boundary, no
presence explanation" with the attached photo/camera actually `Cam15-Passage` (bedroom
passage — an inside camera, zero perimeter signal). Body read `zones: Beds | gate: closed
| home: no | arriving: no | departing: yes | staff: no | conf: none | cam: cam15_passage`.
Same symptom class as the already-fixed BUG-S69/S70/S74/S75, recurring because those fixes
each patched one manifestation without changing the underlying architecture.

**Root cause 1 (architecture):** `sensor.security_event_classification` was a legacy
`state:` + `attributes:` template sensor. `state:` (the classification/title),
`attributes.reason` (the body text + embedded `cam:` slug), and `attributes.zone_label`
(which image slot / live-snapshot camera the router uses) were three **independently
rendered Jinja templates**, each re-deriving "which zone is this event about" from raw
entity state on its own. BUG-S69 fixed one specific disagreement (an aggregate sensor
lagging behind `reason`'s direct read); BUG-S74/S75 fixed `zone_label`/`reason`'s camera
picker defaulting to a GLOBAL "any active camera" value instead of a zone-scoped one. But
the three-independent-renders architecture itself remained, so new disagreements (this one)
could still appear.

**Root cause 2 (ladder gap — same class as BUG-S52):** `reason`'s camera-picker
(`zone_cam_list`, since removed) checked zones in a fixed order — garage → main → beds →
grounds → perimeter — with no awareness of which rung actually produced the classification.
Separately, the classification ladder's bottom fallback (`elif anyhome: family_movement /
else: perimeter_threat`) could be reached by a grounds/inside-only event whenever a
`departing`/`guest`/`staff` combination excluded it from every dedicated rung above (RUNG
7/7b for grounds, RUNG 8d for inside all explicitly guard on `not departing`, and RUNG
7/7b also guard on `not guest` — deliberately, so a departing car briefly in grounds or a
family member walking through the house on the way out doesn't escalate to intruder/
critical). Excluding an event from those rungs just pushed it further down the ladder with
nothing left to claim it correctly, and it fell into `else: perimeter_threat` — the exact
same failure BUG-S52 closed for the plain `grounds + anyhome:false` case, just never closed
for the `departing`/`guest`-excluded variants. Confirmed live: `ib` (Beds/cam15) true,
`perim` false, `departing` true (a presence-sensor flap during a `template.reload` at the
same moment — see chat investigation 2026-08-23), `anyhome` false → fell through RUNG 8d's
`not departing` guard straight to the `perimeter_threat` fallback.

**Fix — rebuilt as a TRIGGER-based template sensor (`packages/security/security_logic.yaml`):**
1. Converted from `state:`/`attributes:` platform to `trigger:` + `variables:` + `sensor:`.
   Trigger-based template entities render their `variables:` block **once** per trigger
   firing and share the results across `state:` and every `attributes:` key — so
   classification, `zone_label`, and the embedded camera name are now set TOGETHER in the
   same branch of one ladder pass (packed as `cls|zone|cam` and split back out), and can
   never describe three different events again. This also permanently forecloses the whole
   BUG-S69/S70/S74/S75 bug *class*, not just today's instance of it.
2. Replaced the old fixed-order `zone_cam_list`/`zone_label` re-derivations with per-zone
   helper variables (`inside_zone`/`inside_cam`, `grounds_zone`/`grounds_cam`,
   `perim_front_cam`/`perim_rear_cam`) computed once and referenced by whichever rung
   actually matches — the camera/zone shown is now always the one the classification is
   actually about, including the case where an unrelated inside camera is genuinely active
   at the same moment as a real perimeter/grounds event (the S17b concurrent-motion
   scenario) — that case now correctly keeps the perimeter/grounds camera instead of being
   overridden by the inside one.
3. Closed the ladder gap generally rather than case-by-case: the bottom fallback is now
   `elif anyhome: family_movement (zone-aware) / elif grounds or inside_any: family_movement
   (zone-aware) / else: perimeter_threat` — the last branch can now ONLY be reached when
   `perim` is actually true, regardless of which guard (`departing`, `guest`, `staff`, or
   any future one added to RUNG 7/7b/8d) excluded the event from its dedicated rung.
4. All rung conditions/order/comments preserved verbatim from the original ladder — this
   was a rendering-architecture and fallback fix, not a reclassification-logic change. No
   rung's trigger conditions changed.

**Verification:** `ha core check` → `{"result":"ok"}`. `homeassistant.reload_all` via the
Supervisor API applied live (a plain `template.reload` was not sufficient to hot-swap the
entity from the legacy platform to the trigger-based one — needed the fuller reload).
Confirmed live post-reload with real motion active (Perim+Grounds+Beds, family home):
`state: family_movement`, `reason: "zones: Perim+Grounds+Beds | gate: closed | home: all |
... | cam: cam15_passage"`, `zone_label: "bedroom passage"` — title/body/camera all
consistent, correctly silent (family home explains it) rather than misfiring perimeter.
`automation.security_event_router` fired cleanly off the change (`last_triggered` matches),
no template errors in the core log, no duplicate `sensor.security_event_classification`
entity created by the platform migration. Manually traced the original bug's exact inputs
(`ib:true, perim:false, departing:true, anyhome:false, gate:false`) through the new ladder:
now resolves to `family_movement` / `bedroom passage` / `cam15_passage` — silent, correctly
zoned — instead of the old `perimeter_threat` / `cam15_passage` mismatch.

---

### BUG-S77 — Visitor branch's flat 30s cooldown never actually got the staff-aware extension BUG-S40 planned (3 months later, same symptom recurred); no way to mute or cancel the push at all
**Priority: MEDIUM | Status: ✅ FIXED 2026-08-31**

**Symptom:** Live incident 2026-08-29 (Saturday) — gardener working at/near the front gate
generated a "🚨 Visitor at gate" critical push every ~30s–6min for over half an hour (5
stacked notifications visible in the phone's notification centre, `staff: yes` shown in
every one). User tried the iOS **Snooze 5/15/60min** menu — no effect, because that's a
phone-OS notification snooze, not an HA action; it never touches
`sensor.security_event_classification` or `input_datetime.last_visitor_event`, so the next
real classifier trigger fires normally regardless. User then tried toggling
`input_boolean.security_alert_notify` ("Security Alert Notify") off — also no effect,
because that boolean only gates the separate repeat-reminder pipeline in
`alerts_security.yaml` (`binary_sensor.security_alert_active` → periodic "still active"
nags) and is never referenced anywhere in `security_automations.yaml`/`security_logic.yaml`
— it has zero connection to this push. Only `input_boolean.security_system_enabled` (the
router's master kill switch) actually stopped it, and that also silences arrival/departure/
intruder/perimeter_threat detection — not a usable "let staff work at the gate" control.

**Root cause 1 (BUG-S40 never shipped):** see corrected BUG-S40 entry above — the
2026-05-23 "1800s staff cooldown" fix was recorded as done but the code was never changed;
the flat 30s cooldown (`security_automations.yaml` visitor branch) persisted untouched.

**Root cause 2 (no scoped mute existed):** no `input_boolean` gated the visitor branch at
all before this fix. `security_alert_notify`/`security_alert_active`
(`alerts_security.yaml`) are a same-named-sounding but functionally unrelated pipeline
(repeat-reminder nag for a *sustained* `sensor.security_threat_level`, not the one-shot
classifier-transition push this branch sends). `security_system_enabled` is the only real
gate, and it's all-or-nothing across the whole router.

**Root cause 3 (no HA-side cancel):** unlike the doors/gates/power/water/etc. repeat-reminder
streams (BUG-A13/BUG-A19, `alerts_*.yaml`), the visitor push had no `actions:`/
`telegram_action:` at all — nothing to tap that HA could act on.

**Fix (`security_logic.yaml`, `security_helpers.yaml`, `security_automations.yaml`):**
1. **Staff-aware cooldown, finally implemented:** `sensor.security_event_classification` now
   exposes a real `staff` boolean attribute (was previously only embedded inside the `reason`
   string). The visitor branch reads it via `trigger.to_state.attributes.staff` and picks the
   cooldown window per-event: **30s for a genuine non-staff visitor** (unchanged — safety-
   critical, must not be throttled), **1800s (30min) for a staff-loitering event** (same
   window already used by the perimeter_front/RUNG 5b branch) — one critical ping per staff
   work session at the gate, not one per gate-zone crossing. Note: this keys off
   `binary_sensor.low_trust_present` (RUNG 5's own `staff` variable), a related but distinct
   entity from BUG-S40's originally-planned `binary_sensor.staff_on_site` — see
   PRESENCE_CONTRACT.md for the low_trust_present/staff_on_site distinction.
2. **New scoped dashboard toggle:** `input_boolean.security_visitor_alerts_suppressed`
   ("Visitor Alerts Suppressed (Gate)") — manual, persistent, mutes only the `visitor`
   router branch. Arrival/departure/intruder/perimeter_threat/service_person are unaffected.
   Distinct from (and now documented as distinct from) `security_alert_notify`.
3. **Real "Cancel Alert" action button**, following the exact BUG-A13/BUG-A19 pattern used
   elsewhere in the repo (`alerts_security.yaml`'s `security_alert_snoozed`, and the vacuum
   fault-alert pipeline): the visitor push now carries a `CANCEL_VISITOR_ALERT` phone action
   + a `/cancel_visitor_alert` Telegram inline button. Tapping either sets
   `input_boolean.visitor_alert_snoozed` (per-cycle mute, checked as a router condition).
   Auto-resets — whichever comes first — 10 minutes after
   `binary_sensor.ipcam01_street_driveway_up_entrance_valid` goes quiet, or immediately when
   `binary_sensor.staff_on_site` turns off (added same session, closes the gap where an
   unrelated visitor arriving inside that 10min quiet window would otherwise have inherited
   the mute) — new automations `security_visitor_alert_cancel_from_notification` and
   `security_visitor_alert_snooze_reset`. Naming deviates slightly from the BUG-A19
   convention (`security_visitor_alert_*` vs plain `visitor_alert_*`) to match the existing
   `security_*`-prefixed automation IDs already in this file.

**Not done — deferred, user's explicit call:** `gate_activity` (RUNG 5c) shares the same
`last_visitor_event` cooldown timestamp and the same "someone/something at the gate,
arrival not yet confirmed" nuisance class, but was NOT given the suppress/snooze/staff-
cooldown treatment this session ("leave gate for now"). If it recurs as a separate
complaint, extend the same three mechanisms to that branch.

**Verification:** `security_logic.yaml`/`security_helpers.yaml`/`security_automations.yaml`
parsed clean (`yaml.safe_load`, all 3 files). Not yet exercised against a live gate event
(no gardener visit since the fix shipped) — functional confirmation is open, see
`docs/Testing/Alert_Test_Plan.md` flag below.

**Follow-up 2026-09-02 — dashboard gap found and fixed:** item 2's own write-up above calls
`security_visitor_alerts_suppressed` a "scoped dashboard toggle," but it was never actually
added to any dashboard — checked every saved dashboard JSON
(`dashboard_operations`/`_system`/`_overview`/`_testing`, `operations_debug`) and it was
absent from all of them, found only because the user asked where it was. Added to the
Operations → Security dashboard's "Camera System Control" entities card. `visitor_alert_
snoozed` (item 3) has the same gap — its own helper comment even claims "dashboard entry
exists for visibility," which was never true — left unfixed this session since it's an
auto-managed per-cycle mute, not meant to be hand-toggled, and the user only asked about
the persistent override.

---

### BUG-S78 — `security_grounds_motion` read raw, undebounced NVR motion signals for cam04/cam07/cam09/cam12, despite properly-debounced versions already existing — caused an hours-long false alert storm
**Priority: HIGH | Status: ✅ FIXED 2026-09-07**

**Reported by:** user — "have had a lot of alerts and don't think all warranted."

**Symptom:** `binary_sensor.security_alert_active` flipped ~2118 times (1056 on-cycles) over
a ~16h overnight window (confirmed via `/api/history/period`), and `sensor.security_threat_
level` cycled `low → elevated → warning → critical` roughly once a minute for hours — not a
real, sustained threat, a rapid oscillation. This would have generated a very large number
of push notifications from the repeat-reminder pipeline (`alerts_security.yaml`) — most of
them false.

**Root cause:** `security_grounds_motion` (`security_zones.yaml`) is built from `expand()`
over `group.security_grounds_front_cameras` / `group.security_grounds_rear_cameras`
(`cameras_core.yaml`). Those two groups listed the **raw** `binary_sensor.camXX_..._
motiondetection` entities for the 4 NVR analog cameras (cam04 car port, cam07 kitchen, cam09
back garden/bedroom, cam12 back pond) — the unfiltered hardware signal, no debounce at all.
`cameras_processing.yaml` already defines a `*_motion_valid` sensor for every one of these
with a tuned `delay_on`/`delay_off` (cam04: 4s/30s, cam07: 6s/30s, cam09: 2s/45s, cam12:
2s/45s) specifically because these cameras have "a known high false-positive rate" (own code
comment: "washing line, headlights, cats") — but the grounds-motion aggregation simply wasn't
using them. Any single-frame flicker on any of these 4 cameras propagated straight through
to `security_threat_level` with zero smoothing. Circumstantially the storm coincided with a
multi-day period of continuous rain (`weather.forecast_home` stuck `rainy`) — rain on a lens
or pond ripples (cam12 is separately documented, see this file's own BUG-S50 above, as
already known to fire for "frogs/moonlight") is a textbook trigger for exactly this class of
camera. Could not forensically confirm which camera(s) fired the actual overnight storm —
`binary_sensor.*_motiondetection`/`*_motion_valid`/`security_*_motion` are all deliberately
excluded from the recorder (`configuration.yaml`, "high-frequency transient, no historical
value"), and it had already gone quiet again (confirmed stable `low`/`off` over a live
60s+ poll) by the time this was investigated.

**Not affected — already correct:** `binary_sensor.cam05_inside_garage_motion_valid`/
`cam14_lounge_motion_valid`/`cam15_passage_motion_valid` (garage/lounge/passage) — the
inside-house pipeline (`security_inside_garage_motion`/`_main_motion`/`_bedrooms_motion` in
`security_zones.yaml`) already reads their debounced `_motion_valid` versions directly, not
a group of raw entities. User asked to check these three too; no code change was needed
there. Also unaffected, deliberately: `security_perimeter_motion` (ipcam01/02/05 only — all
AI/AcuSense) and the `ipcam03`/`ipcam04` entries inside the two groups above, which are dead
weight left in place on purpose (see inline comments) — their real, already-debounced signal
is the explicit `is_state('binary_sensor.ipcam0X_..._motion_valid','on')` check already
present in `security_grounds_motion`'s own template. **AI cameras were deliberately left
completely untouched per user request** — they're relied on for real visitor/vehicle
detection and don't share this NVR false-positive problem, so adding debounce there would
only risk delaying/missing a genuine arrival.

**Fix:** `security_grounds_front_cameras` and `security_grounds_rear_cameras`
(`cameras_core.yaml`) repointed at `cam04_car_port_front_motion_valid`, `cam07_front_
kitchen_motion_valid`, `cam09_back_bedroom_motion_valid`, `cam12_back_pond_motion_valid` —
reusing the debounce values that already existed rather than inventing new ones. No change
to `security_perimeter_motion`, the inside-house pipeline, or any AI/AcuSense camera.

**Deployed live:** `check_config` clean, `group.reload` called, both groups' membership
confirmed via REST (`group.security_grounds_front_cameras`/`_rear_cameras` now list the
`_motion_valid` entities), `binary_sensor.security_grounds_motion` confirmed still computing
correctly post-reload (stable `off`, matches live camera states).

**Not done — deferred:** actually root-causing which camera(s) drove that specific overnight
storm (blocked by the recorder exclusion above) and confirming the fix holds through a real
rain event live (weather was already clearing by the time this was fixed) — flagged for a
follow-up check next time it rains for an extended period.

**⚠️ Correction 2026-09-09 (BUG-S79):** this entry's rain-correlation evidence
("`weather.forecast_home` stuck `rainy`") leaned on the same wrong weather entity
BUG-S79 (below) fixed — `weather.forecast_home` is Met.no, not OpenWeatherMap, and
has since been shown to disagree with real conditions. Doesn't undo the actual fix
here (the debounce repointing to `_motion_valid` sensors is correct regardless of
what caused the storm), but the "rain-correlated" hypothesis is now weaker
circumstantial evidence than presented — it may have been raining, or `weather.
forecast_home` may have simply been wrong about that too. Not re-investigated.

**See also (2026-09-15):** a related but distinct gap in the same downstream alert
pipeline — `alerts_security.yaml`'s `binary_sensor.security_alert_active` had no presence
check of its own and pushed/repeated on ordinary daytime `elevated`-tier grounds motion
(dogs, leaves) even while the family was home, despite the classifier's own RUNG 3
(`family_movement`) already suppressing the equivalent case in the main router. Fixed as
ALERTS_CONTRACT.md BUG-A25 — no `security_logic.yaml`/`security_automations.yaml` change,
since the fix lives entirely in the separate alerts-domain pipeline this bug's own
Root Cause section describes. Same-day follow-up on the same BUG-A25: that pipeline's
"Camera:" field also read the unrelated global `input_text.security_last_motion_camera`
instead of `sensor.security_trigger_camera` (the sensor this contract's own Section 1
pipeline diagram already documents as the canonical real-time trigger camera, sibling to
`sensor.security_movement_path`) — a BUG-S69/S76-class mismatch-potential in a pipeline
those two fixes never touched. Now reads the same sensor `security_movement_path` reads.

---

### BUG-S79 — `security_visibility_poor`/`security_weather_low_light` read `weather.forecast_home`, which is Met.no, not OpenWeatherMap as BUG-S43 assumed — boundary lights stuck on for hours on a genuinely clear/sunny afternoon
**Priority: MEDIUM | Status: ✅ FIXED 2026-09-09**

**Reported by:** user — "Very much not cloudy and hasn't been for awhile this afternoon
actually sunny - look at solar output," after the previous day's session (BUG-L21/L22)
explained boundary-light weather activation without questioning the weather data itself.

**Symptom:** `switch.boundary_street_light`/`main_entrance_light` stayed on through a
sunny early afternoon. `weather.forecast_home` showed `cloudy`, 99.2% cloud coverage.

**Root cause:** BUG-S43 (2026-09-04) repointed these two sensors at `weather.
forecast_home`, asserting in its own comment that this was "the live OpenWeatherMap
entity" — **never actually verified**. Checked live this session: `weather.
forecast_home`'s `attribution` reads "Weather forecast from met.no, delivered by the
Norwegian Meteorological Institute" — it's HA's built-in **Met.no** integration (config
entry "Home"), not OpenWeatherMap. The real OpenWeatherMap entity is `weather.
openweathermap` (config entry "OpenWeatherMap"), confirmed live showing `sunny`, 0%
cloud cover, 21.1°C — matching reality and the user's own observation, cross-verified
against `sensor.inverter_pv_power` reading ~5kW at the same moment (not remotely
consistent with 99% cloud cover). `security_core.yaml` was the **only** place in the
entire codebase using `weather.forecast_home` — `weather_core.yaml`, `power_helpers.
yaml`, and `geyser_automations.yaml` all already correctly use `weather.openweathermap`.
Met.no is itself a forecast model (not a live observation), which is a poor fit for "is
it dark right now" decisions even when it's accurate — this instance just happened to
be visibly wrong too.

**Fix:** both sensors in `security_core.yaml` repointed to `weather.openweathermap`.

**Deployed live:** `check_config` clean, `template.reload` via Supervisor API.
Confirmed immediately: `security_visibility_poor`/`security_weather_low_light`/
`security_lighting_required`/`security_lighting_allowed` all flipped to `off` the
moment the reload landed, matching real conditions. `main_entrance_light` left to
clear via `boundary_security_off`'s existing 5-min hysteresis rather than force-cleared
manually.

**Not done:** did not audit whether Met.no's "Home" config entry (`weather.
forecast_home`) is used or needed anywhere else in the house, or whether it should be
removed entirely now that nothing references it — out of scope for this session.

**See also (2026-09-17):** a related but distinct gap in these same two sensors — no
`delay_on`/`delay_off` at all, so they re-render on every `weather.openweathermap` poll
(~10min) with nothing to smooth a condition oscillating near a boundary. Fixed as
LIGHTING_CONTRACT.md BUG-L25 (10min hysteresis added both ways) — filed under Lighting
since the visible symptom (entrance/boundary lights flip-flopping) and both affected
consumers live there, same convention as this file's BUG-S78 cross-reference to
ALERTS_CONTRACT.md BUG-A25.

**Second follow-up (2026-09-17, same day, filed in THIS contract as BUG-S81):** the
mirror image of this very bug — OpenWeatherMap (the provider BUG-S79 switched TO)
confirmed wrong in the opposite direction, reporting 95% cloud cover during genuine,
PV-confirmed sunshine. Neither provider is reliable enough alone; see BUG-S81 below for
the PV-corroboration fix.

---

### BUG-S80 — `sensor.security_threat_level`'s catch-all "elevated" rule was the only rule in the sensor that didn't exclude `trusted` (staff/guest/dogs_out) — staff on site could keep boundary lights on indefinitely

**Priority: MEDIUM | Status: ✅ FIXED 2026-09-17, live-verified**

**Reported by:** user — follow-up to a "why are boundary lights still on?" question,
answered live via direct HA API access this session (`SUPERVISOR_TOKEN`, confirmed
working — SSH-direct session, not a github-clone sandbox; see PROJECT_STATE.md session
log for the access-method correction).

**Symptom, confirmed live:** `weather.openweathermap` = `partlycloudy` (genuinely clear),
`binary_sensor.security_visibility_poor`/`security_weather_low_light`/`security_
lighting_required`/`security_lighting_allowed` all correctly `off` post-reload (BUG-L25
working) — yet `switch.main_entrance_light`/`front_house_security_light` stayed on.
`sensor.security_threat_level` read `elevated` (score 45), driven by `cam07_front_
kitchen` motion (`side_entry` zone). `binary_sensor.staff_on_site` was confirmed `on` at
the same instant, and `sensor.security_event_classification` correctly read
`service_person` (silent, no push) for the identical event — two sibling sensors in the
same pipeline disagreeing about whether staff's ordinary movement is noteworthy.

**Root cause:** `security_logic.yaml`'s `sensor.security_threat_level` computes
`trusted = staff or guest or dogs_out` once, then every rung (1 through 6) explicitly
excludes it (`and not trusted`) — except the final catch-all:
```jinja
{# Any remaining perimeter or grounds activity — daytime / low confidence / family home #}
{% elif grounds or perim %}
  elevated
```
This is the same bucket behind BUG-A25 (dog/leaf motion nagging while home) — that fix
stopped the *push* for `elevated` while anyone's home, but never touched the underlying
`security_threat_level` value itself, and never considered `staff_on_site` specifically
(a different, narrower condition than `anyone_connected_home`). Downstream, `boundary_
security_off` (lighting_boundary.yaml, LIGHTING_CONTRACT.md) refuses to release **any**
boundary light while `threat_level != "low"` — so ordinary gardener/maid movement on
cam07 kept the property lit indefinitely, for as long as staff remained on site,
regardless of weather having genuinely cleared.

**Fix:** added `and not trusted` to the catch-all, matching every other rule in this same
sensor: `{% elif (grounds or perim) and not trusted %}`. Trusted activity that doesn't
match any earlier rung now correctly falls through to `{% else %} low {% endif %}`.

**Deployed and live-verified this session** (real advantage of confirmed HA API access):
reloaded via `template.reload` (Supervisor-proxied REST API), then re-queried live —
`sensor.security_threat_level` flipped from `elevated` to `low` immediately with `staff_
on_site` still `on`. `binary_sensor.security_lighting_required` was already `off`;
`boundary_security_off`'s 5-minute-off hysteresis was the only remaining wait before the
two lingering lights released on their own — confirmed structurally sound, not
independently re-checked past that point in this session.

---

### BUG-S81 — Neither weather provider is reliable alone: OpenWeatherMap reported 95% cloud cover during genuine, confirmed sunshine — added PV-output corroboration as a source-level veto

**Priority: MEDIUM | Status: ✅ FIXED 2026-09-17, live-verified (logic confirmed; full
settle pending the 10min delay_off from BUG-L25, see below)**

**Reported by:** user, directly contradicting a previous answer in the same session that
called a "cloudy" reading genuine — "it is sunny outside."

**Symptom, confirmed live:** `weather.openweathermap` = `cloudy`, `cloud_coverage: 95` —
yet `sensor.inverter_pv_power` was producing 4968W. Forced a fresh poll
(`homeassistant.update_entity`) to rule out a stale cache — returned the identical
`cloudy`/95% reading, confirming this was OpenWeatherMap's actual current API response,
not a stuck value. Cross-checked `sensor.solcast_pv_forecast_power_now` (Solcast's own
forecast for right now): 5361W — real production was 93% of forecast, about as strong a
"not much cloud is actually blocking the sun" signal as this system has internally.
`weather.forecast_home` (Met.no) read `partlycloudy`/51.6% at the same moment — closer,
but still not zero, underlining that neither provider should be trusted as sole ground
truth. This is the mirror image of BUG-S79 (2026-09-09), which found Met.no wrong in the
*opposite* direction (heavy cloud reported during genuine sun) — picking either single
provider as authoritative just relocates the same failure mode, it doesn't remove it.

**Fix:** added `binary_sensor.security_weather_corroborated_clear` (security_core.yaml) —
`sensor.inverter_pv_power / sensor.solcast_pv_forecast_power_now > 0.6`, gated on the
forecast being above a 200W floor (avoids meaningless ratios near dawn/dusk when both
numbers are naturally tiny; night is already handled separately via `night_early`/
`civil_night` elsewhere, this sensor doesn't need to reason about it). `security_
visibility_poor`/`security_weather_low_light` both now also require this NOT be `on` —
a veto only: it can suppress a false poor/low-light reading, it never invents a "definitely
clear" claim of its own. First cross-domain dependency from Power → Security in this
codebase (previously security→lighting was the only direction that mattered here); see
`docs/SYSTEM_CONTRACT.md`.

**Deployed and live-verified this session:** `template.reload` × 2 (first reload's
corroboration sensor computed ~1.3s after the two sensors that reference it, a same-batch
ordering artifact — a second reload settled it). `binary_sensor.security_weather_
corroborated_clear` confirmed `on` live, correctly detecting genuine sun despite the API.
**Not yet fully settled at time of writing:** `security_weather_low_light`'s underlying
value flipped `false` correctly, but BUG-L25's `delay_off: "00:10:00"` (added the same
day, for a different reason — see above) means the entity won't *report* `off` until 10
minutes of sustained correction have passed — expected ~13:02-13:03, cascading to
`boundary_security_off` releasing the lights ~5min after that.

**Correction, same session, ~15min later:** the paragraph above was wrong to call the
wait "correct, intentional behavior" — it never actually settled within that window, and
the real cause was a genuine bug in this fix, not just the two delays compounding. See
BUG-S82 below.

---

### BUG-S82 — BUG-S81's own corroboration sensor had no hysteresis, reintroducing the exact flapping-sensor bug class it was built to help fix, one layer downstream

**Priority: MEDIUM | Status: ✅ FIXED 2026-09-17, same session as BUG-S81, live-verified**

**Reported by:** user — "Still not off?", following up ~15 minutes after BUG-S81 was
deployed and expected to settle.

**Symptom, confirmed via live history:** `binary_sensor.security_weather_corroborated_
clear` (new in BUG-S81) flipped on/off **continuously every 15-90 seconds for over 16
minutes straight** (12:52-13:08). `sensor.inverter_pv_power` — the raw signal it's built
on — jitters ±1-2% second to second even under a genuinely steady sky (confirmed live:
5071→5069→5067→5064→5063→5064→5068W across a few seconds, no cloud involved), and it was
being compared directly against a fixed 0.6 ratio threshold with zero smoothing. Every
sub-minute dip below the threshold flipped the corroboration sensor off, which flipped
`security_weather_low_light`'s underlying value back to `true`, which **cancelled**
BUG-L25's 10-minute delay_off countdown on that sensor before it could ever complete — so
the boundary lights never actually released during the ~16-minute window where the sky
genuinely was clear enough to have earned it.

**Root cause:** built the BUG-S81 corroboration sensor with no `delay_on`/`delay_off` of
its own — the exact same missing-hysteresis defect class as BUG-L25 (this same file,
earlier the same day), reintroduced one layer downstream by the very fix meant to help
with weather-sensor reliability. A raw, high-frequency physical measurement (inverter
power) needs the same debounce discipline as a polled API value; this session didn't
apply it on the first pass.

**Fix:** added `delay_on: "00:02:00"` / `delay_off: "00:02:00"` to `binary_sensor.
security_weather_corroborated_clear`. 2 minutes absorbs the sub-minute PV jitter observed
live, while staying meaningfully faster than the 10-minute sensors it feeds — a genuine,
sustained sky change (real cloud arriving or clearing) still comes through in a couple of
minutes, not held hostage to noise.

**Deployed and live-verified:** `template.reload`, re-queried — by the time this landed,
real conditions had also genuinely changed again (`inverter_pv_power` 1440W vs.
`solcast_pv_forecast_power_now` 4634W, ratio 0.31 — legitimately more overcast than 15
minutes earlier), so `security_weather_corroborated_clear` correctly read `off` and
`security_weather_low_light` correctly stayed `on` — a real condition, not the bug. Full
settle-and-release behavior (a genuine clear stretch actually completing the 10min+5min
chain end to end) not yet observed this session — the sky kept changing before either
fix got a clean, undisturbed window to prove out fully.

---

### BUG-S83 — `sensor.security_threat_level` rules 2/5/6 had no presence check at all — ordinary evening family movement during rain scored real `warning`/`critical`, unlike rules 1/3/4 and the classifier's own family_movement exclusion

**Priority: HIGH | Status: ✅ FIXED 2026-09-17, live-verified**

**Reported by:** user — asked to confirm "what happened this afternoon/evening with
boundary as seem to come on too early and then off and on," then, once shown a second,
more serious finding in the same investigation: "yes add fix but is raining now hence
current flipping" (correctly identifying rain as the likely trigger volume, not the root
cause of the missing exclusion itself).

**Symptom, confirmed live:** while investigating the boundary-lighting question (see
BUG-S81/S82 above for the weather side of that afternoon), found `sensor.security_
threat_level` oscillating `low → elevated/warning/critical` every 1-2 minutes
continuously for 2.5+ hours that evening, including repeated genuine `critical` readings
as recently as the moment of investigation. Cross-checked what was actually happening:
`sensor.security_movement_path` = `carport`, `sensor.security_trigger_camera` =
`cam15_passage`, `binary_sensor.anyone_connected_home` = `on`, and `sensor.security_
event_classification` = **`family_movement`** — the classifier correctly, silently
recognized this as ordinary evening activity. But `security_threat_level` is a
completely separate, parallel scoring engine with no equivalent exclusion.

**Root cause:** of the six critical/warning rules, 1/3/4 all require `nobody` (nobody
home) before escalating — 2, 5, and 6 never did:
```jinja
{# 2. Grounds at night + confirmed human (AcuSense) OR both-zone high confidence #}
{% elif grounds and night and (confirmed_human or conf == 'high') and not trusted %}  {# superseded 2026-09-20 (BUG-S85): `or conf == 'high'` dropped, critical now needs confirmed_human #}
  critical
```
Same missing-exclusion defect class as BUG-S80 (found earlier the same session), just on
three much higher-severity rules this time — grounds/perimeter motion at night, with the
whole family confirmed home, scored real `critical`/`warning` purely from confidence and
time of day. Rain (confirmed by the user) explains the volume — the same rain-sensitive
NVR cameras behind BUG-S78 — but not the underlying gap: even without rain, any
sufficiently confident grounds/perimeter reading at night with family home would have
hit this same path. Consequence: `security_lighting_engine` reacting to `critical`→
`full`/`warning`→`area` very likely explains the erratic front/car-port/office light
cycling that evening, and since BUG-A25 only ever suppressed the `elevated` tier for
anyone-home, `warning`/`critical` readings here would have generated real, repeated
pushes + repeat-reminders throughout.

**Fix:** added `and nobody` to rules 2, 5, and 6, matching 1/3/4 and mirroring the
classifier's own RUNG 3 `family_movement` philosophy (comment already on rule 3 makes
the reasoning explicit: *"With family home: perimeter confirmed_human = likely arriving
visitor, falls to warning"* — same logic now applied consistently to grounds too). Rule
1b (the legitimate inside-stay-mode-at-night-fully-in-bed case) is untouched — this only
affects grounds/perimeter rules, not inside.

**Deployed and live-verified:** `template.reload`, immediately re-queried during an
active oscillation (`elevated`/`warning`/`low` flipping every 15-30s in the seconds
around the reload) — settled to `low` at 18:22:48 with no further critical/warning
transitions in the following ~30s, versus a flip every 1-2 minutes for the preceding 2.5
hours. Not watched past that short window this session.

---

### BUG-S84 — `security_weather_low_light` treated plain "cloudy" as low-light on its own; boundary-lighting notifications gave no reason or weather context

**Priority: LOW | Status: ✅ FIXED 2026-09-17, live-verified**

**Reported by:** user, directive — "Shouldn't just be cloud cover but actually misty or
rainy or truly dark conditions that turns on boundary lights - also need reason in alert
showing weather."

**Symptom / root cause 1 — plain cloud cover was enough:** `binary_sensor.security_
weather_low_light` fired on `w in ['cloudy','fog']` — a report of ordinary daytime
overcast, with no rain, no fog/mist, and no actual darkness, was on its own enough to
light up the boundary via `security_lighting_required`. `security_visibility_poor`
already covers genuine bad weather (rain/snow/storm/fog); real darkness is covered
separately by `night_early` — "cloudy" alone added nothing but false positives once
BUG-S81's PV corroboration handles the "API says cloudy but it's actually clear" case.

**Fix:** dropped `'cloudy'` from `security_weather_low_light`'s condition, leaving
`w in ['fog']` — HA's weather integration has no separate "misty" state, `fog` is used
for both. This sensor is now genuinely "poor visibility from fog/mist," not "somewhat
overcast."

**Symptom / root cause 2 — no reason in the notification:** `boundary_security_on`/`_off`
(`lighting_boundary.yaml`) sent a static "Boundary lighting activated."/"...turned off."
with no indication of whether it was night, weather, or both, or what the weather
actually was.

**Fix:** both automations now compute a `reason` string (night_early / weather condition
string / both / "manual" for the on side; "daylight, weather: X" for the off side, since
`security_lighting_required` being off implies `night_early` is already off too) and
include it in both the push notification and the logbook entry — e.g. "Boundary lighting
activated — weather: fog." instead of a bare "activated."

**Deployed and live-verified:** `template.reload` + `automation.reload`, re-queried.
`security_weather_low_light`'s underlying value correctly flipped to not-qualifying with
`weather.openweathermap`='cloudy' (not 'fog') post-reload — `binary_sensor.night_early`
was independently `on` (genuine night) at check time, so `security_lighting_required`
staying `on` is unrelated to and unaffected by this change; the narrower low-light logic
itself was confirmed correct via the underlying sensor evaluation, not by observing a
switch transition (see LIGHTING_CONTRACT.md for the reason-string cross-reference).
Notification text change not yet observed against a real on/off firing this session.

---

### BUG-S85 — Friday-night alert storm (nobody home + rain): NVR-only motion reached `critical` via "high confidence" and drove the pool siren; mute toggle didn't mute; wrong-camera images; ~04:50 lounge false criticals; gardener at gate

**Priority: HIGH | Status: ✅ FIXED 2026-09-20 (deployed via reload, ladder unit-tested, morning reset live-tested; NOT yet observed against a real rain event)**

**Reported by:** user — screenshots of two "🚨 Intruder on property" pushes (Fri 18-Sep ~19:09/19:15)
+ "why was I spammed Friday night with security alerts, mostly non-IP cameras, all non-events — had to
turn off security alerts to stop it"; muting should reset in the *morning*, not mid-night; "add a rule
when the lounge camera alerts in the morning, if it comes from the bottom-left (from inside the house)
it isn't an intruder"; "confirm cameras are firing for the right alert, got driveway for kitchen";
"seems fixes for automations have made non-IP cameras noisy again"; then mid-session: gardener at the
gate on Saturday still spammed the alerts.

**Forensics (recorder + logbook, 2026-09-18 → 09-20):**
- Nobody home 16:45 → 21:01, dark from 18:26, wet (paving visible wet in the pushed images;
  Met.no `weather.forecast_home` said `rainy` 19:04-21:52 while `weather.openweathermap` said
  `partlycloudy` all evening — same provider-disagreement as BUG-S79/S81, so weather is not a
  usable gate). Cameras named in the pushes: cam07, cam04, cam12, cam09 (all analog NVR) + one
  cam15. **No AI camera (ipcam01-05) appears as the trigger in any Friday-evening push.**
- 17:45 → 21:00: **5 critical "Intruder on property"** (`intruder`, 18:51-19:55), **33 "Activity in
  grounds"** warnings (one every ~5 min), **14 pool-siren firings** (`security_pool_alarm_trigger`, ~every
  9 min, all on `cam12_back_pond`; note the siren also stamps `last_intruder_event`, which is why that
  helper shows 21 changes), 1 "INSIDE (bedroom passage)" critical, 1 repeat reminder. Compare 28-Aug
  (4 / 29 / 3) — same signature before *any* of last week's fixes. **Not a regression from
  BUG-S78/S83/S84** — those fixed different paths (raw debounce; family-home false scoring;
  weather lighting). Friday just hit the one path none of them covered: nobody home, where every
  suppression is correctly off.
- `input_boolean.security_alert_notify` went OFF at 18:51:51 and **the pushes did not stop** (19:08,
  19:14, 19:48, 19:55 criticals after it). It stayed OFF until Sat 15:21 (20.5 h). This is the same
  trap BUG-S77 documented on 2026-08-31: that boolean only gated the separate repeat-reminder
  pipeline. The **"Snooze 5 min / 15 min / 1 hour"** menu visible in the screenshots is iOS's own
  notification snooze — it never reaches HA (also documented in BUG-S77).

**Root causes:**
1. **"High confidence" was satisfiable by NVR alone.** `sensor.security_movement_confidence` =
   `high` when any *front* camera (incl. cam04/cam07) + any *rear* camera (incl. cam12) are on.
   Two pixel-diff channels reacting to the same rain corroborate each other with zero independent
   evidence. RUNG 7 (`intruder`) accepted `ip_cam or high_conf`; `ip_cam` only tests the trigger
   camera's *name* (a street camera outside the wall counted). threat_level rule 2 accepted
   `conf == 'high'` too.
2. **The pool siren was driven by raw NVR triggers** (`cam12`, `cam09`) — a physical siren on a
   signal the repo already documents as false-positive-prone.
3. **Only a 300 s cooldown** separated NVR-only pushes → 12/hour indefinitely.
4. **The mute toggle wasn't wired to the router** (BUG-S77, above) and had no auto-reset.
5. **Images came from per-ZONE slots**, not the classified camera: `security_image_grounds_front`
   is written by ipcam03, cam04 *and* cam07, so a cam07 event carried whichever wrote last
   (seen: "cam: cam07_front_kitchen" over an ipcam03 driveway frame; another over a cam04 carport
   frame). The camera-entity → physical-view mapping itself is **correct** — verified 2026-09-20
   by pulling a live frame from each of cam04/05/07/09/12/14/15 and reading the burned-in name.
6. **Morning lounge false criticals:** RUNG 2.5 (23:00-05:00) and threat_level rule 1b fire when
   lounge motion arrives while every phone still reads "in bedrooms" (AP roaming lag) and NVR
   outdoor noise satisfies `front_approach_recent`. Recorder shows **30+** "INTRUDER — INSIDE (main
   house)" pushes 02-Sep → 18-Sep, all `home: all`, almost all 04:49-04:59 (the early riser).
7. **Gardener at the gate (Sat 19-Sep):** 15:29:57 perimeter_front warning + 15:30:08 critical
   "Visitor at gate" (inside his 08:00-16:30 window — loitering ≥7 s at the gate *is* RUNG 5's
   definition of visitor) and 16:34:15 another, 4 min after the schedule ended while he was
   finishing. Two pushes per gate event is also a pattern (Sun 14:39:58 + 14:40:06).

**Fix (`security_logic.yaml`, `security_automations.yaml`, `security_helpers.yaml`):**
- `grounds_ai` (ipcam03/ipcam04 `motion_valid`) replaces `ip_cam or high_conf` in RUNG 7. NVR-only
  grounds motion — however many NVR cameras agree — now lands in RUNG 7b `grounds_low_confidence`.
- threat_level rule 2: dropped `or conf == 'high'` (critical now needs `confirmed_human`, i.e. an
  AcuSense signal); NVR-only "high" still scores `warning` via rule 5.
- Router `grounds_low_confidence` cooldown 300 s → **3600 s** and the message now says it is
  analog-only/unconfirmed; one heads-up an hour.
- Pool siren automation: triggers narrowed to **ipcam04 + ipcam05** (AcuSense); also requires
  `security_alert_notify` on.
- **Mute is real now:** router first branch logs `MUTED (security_alert_notify off) — <class>`
  instead of pushing, for every threat class (perimeter_front, visitor, gate_activity,
  perimeter_threat, grounds_low_confidence, intruder, critical_intrusion). Arrival/departure/
  family/service classes are unaffected. Supersedes BUG-S77's "distinct from security_alert_notify".
- **`security_alerts_mute_morning_reset`** (id; entity `automation.security_alert_mute_morning_reset`):
  daily at `input_datetime.security_alerts_morning_reset` (06:00) restores `security_alert_notify` →
  on, `security_system_enabled` → on, `security_visitor_alerts_suppressed` → off, with one
  information push. A fixed morning time, **not** a countdown, so nothing re-arms at 01:00.
- Images: classifier exposes `camera` (the exact `cam_name_v` in `reason`); router takes that
  camera's own newest history entry if <60 s old, else a live snapshot of that camera into a per-
  camera file `security_event_locked_<cam>.jpg`. Zone slots remain only as the `camera == none`
  fallback. (Visitor/perimeter_front still read the perimeter slot — ipcam01/02 share it, both
  street cameras, both AI.)
- **Lounge rule:** new `binary_sensor.security_lounge_family_session` (cam15 fired ⇒ session, latched
  while cam14 keeps firing, drops 5 min after last cam14/cam15 activity). RUNG 2.5 and threat_level
  rule 1b require `not` it. **Direction ("bottom-left of the frame") is NOT observable:** cam14 is
  an analog NVR channel — HA gets one on/off pixel-diff signal, no line-crossing/region data — so
  "cam15 then cam14" is the implemented stand-in for "came from inside the house". A lounge trigger
  with no passage activity first still alerts.
- **Gardener:** a `visitor` classification while `low_trust_present` is on — or went off < 30 min
  ago — is now ONE **warning** per 30 min ("Person at gate (staff on site / just left)"), not a
  critical. `perimeter_front` is skipped for 60 s after a visitor push (double-push dedupe).
  Non-staff visitors unchanged: critical, 30 s cooldown. The window itself
  (`input_datetime.gardener_end`, currently 16:30) is a user setting, not changed.

**Verification:** `ha core check` clean; `input_datetime`/`template`/`automation` reloaded, no log
errors. Ladder unit-tested by rendering the real `ladder:` text via `/api/template` against 6
scenarios — Fri NVR-only pair → `grounds_low_confidence` (was `intruder`); ipcam03 active →
`intruder`; lounge 04:5x, family home, no passage → `critical_intrusion`; same with cam15 first →
`family_movement`; nobody-home armed lounge → `critical_intrusion` (RUNG 8 untouched). Morning reset
live-tested: muted `security_alert_notify` → trigger → restored `on` + info push.
**Dashboard + restart (same day):** `input_datetime.security_alerts_morning_reset` added to the Operations → Security
"Camera System Control" entities card via the `lovelace/config/save` WebSocket call (no restart needed for that;
live/disk read-back matched). Full HA restart then done and confirmed (uptime reset, all new entities loaded, no
log errors, classifier already exposing `camera`); it also activated the recorder exclusion for
`binary_sensor.security_lounge_family_session`. Note: `security_visitor_alerts_suppressed` is still NOT on that
card despite the 2026-09-02 BUG-S77 follow-up saying it was — the morning reset clears it, so it should be added
(offered to user, pending).
**Not verified:** a real rain night; a real 04:50 walk; router MUTED branch and per-camera image
path against a real event (router only fires on a genuine classification change).

**Known residual / watch:** (a) inside-camera criticals with nobody home still accept `ext_recent`
(any outdoor camera incl. NVR) as corroboration — one such push Fri 18:14 (cam15, `Beds`); passage
alone also fired 02-Sep 16:42 and 11-Sep three times. Left as-is (tightening it risks missing a real
entry via the unmonitored side passage); revisit if it recurs. (b) `Door/Gate Left Open` criticals
fire 4-9×/day with implausible durations ("sustained open, 574 min") — alerts domain, not touched.

---

### S18 — Notification severity/sound classification overhaul (2026-07-06)

**Priority: MEDIUM | Status: ✅ APPLIED 2026-07-06**

User requested a full run-through classifying every alert category across ALL domains
(not just security) into critical/warning/info sound tiers. Security-specific changes:

**Arrivals/departures promoted `information` → `warning`:** `security_automations.yaml`'s
4 call sites — Arrival Stage 1 (~1437), Departure Stage 1 (~1461), Arrival Stage 2 confirm
(~1561), Departure Stage 2 confirm (~1638) — now pass `severity: "warning"` instead of
`"information"`. Per user's explicit request: every arrival/departure gets the audible
warning tone (iOS time-sensitive / Android `security_warning` channel — same S17c
mechanism, now reused as the universal warning sound across all domains), always, no
quiet-hours exception. The "Dogs home alone?" departure prompt (~1487) stays `critical`,
unchanged. `notify_security_events.yaml` itself was NOT modified — it already had the
warning-tier sound built (S17c); only the severity value at each call site changed.

**Everything else in this session lived outside the security package** — universal
warning-tier sound extended to power/water/presence/system/lighting, 13 dead `alert:`
delivery domains fixed (network, device power, media, system health, water, presence,
garden, dash battery, camera health, doors, power), and two previously-silent critical-
severity bugs found and fixed in `notify_power_event.yaml`/`notify_presence_events.yaml`
(same `data.data`/`inline_keyboard` rejection class as BUG-S60/S61, just never applied
there). Full detail: NOTIFICATIONS_CONTRACT.md, ALERTS_CONTRACT.md, PROJECT_STATE.md
2026-07-06 entry.

**Live regression check performed:** after all other changes, fired a real
`script.notify_security_event` call with an `image` argument (security's script was not
touched this session) — confirmed the only error was the pre-existing, already-documented
BUG-S61 `ha.dunners.tech` photo-attachment infra issue, not a new regression. The inline-
image mobile push path itself is unaffected.

---

### BUG-S86 — "Security Alert still active" reminder showed two different cameras (and a third camera's image) when two non-IP cameras were active
**Priority: MEDIUM | Status: ✅ FIXED 2026-09-25 (deployed via Reload Automations; resolver template verified against live state; NOT yet observed on a real 5-min reminder)**

**Reported by:** user — screenshot Thu 24-Sep 09:37: `[SECURITY] ⏰ Security Alert still active (5min)`,
"Path: Side Entry", then "Camera: Cam07 Front Kitchen" and again "Camera: Cam12-Back-Pond" with a
cam12 frame attached. "still confusing cameras for alerts on the non IP cameras."

**Root cause:** `security_alert_repeat_reminder` (`alerts_security.yaml`) was never migrated to the
BUG-S85 one-camera model the router got. One push drew on three independent sources:
1. message text `Camera:` → `sensor.security_trigger_camera` — live first-match **priority** list (cam07 outranks cam12);
2. `notify_security_event`'s own appended `Camera:` → global `input_text.security_last_motion_camera` — whoever fired **last** (cam12);
3. image → global `input_text.security_last_motion_image` — also last-fired (cam12).
With two NVR cameras on at once, "priority" and "last-fired" disagree, so the text contradicted itself
and the picture. The router's initial alert was unaffected (uses the classifier's `camera` attribute).

**Fix:** the reminder now resolves ONE camera (`rem_cam_id`: classifier `camera` attribute → live
`sensor.security_trigger_camera` → `security_last_motion_camera`, first that is a real `camera.*`
entity), passes it as `camera_override`, drops its own embedded `Camera:` line (the script appends
one), and takes a fresh `camera.snapshot` of that same camera to `/config/www/security_reminder_<cam>.jpg`
(gitignored via `www/*.jpg`). If the camera is unavailable the image is that camera's own newest
`input_text.<cam>_history` entry, never another camera's. `alerts_security.yaml` only.

**Not changed (known):** the dead `alert.security_alert` `message:` (dashboard-only, still reads
`sensor.security_trigger_camera`) — editing needs an HA restart; it is never delivered. Any future
`notify_security_event` caller that embeds a `Camera:` line must also pass `camera_override`.

---

### BUG-S87 — "Open Gate" notification action targeted a switch that never existed — ✅ CLOSED 2026-10-03

`automation.gate_open_from_notification` (security_automations.yaml) turned on
`switch.smart_gate_switch` on `OPEN_GATE` — no such entity ever existed, and nothing ever
sent an `OPEN_GATE` button anyway. `gate_control: true` only added Telegram text "Reply OPEN
to open gate" with no handler. The dashboard "Access Control (Future)" card bound "Gate
Control" to `input_boolean.arrival_detected` and showed "Entity not found" for the switch.
**Fix:** removed the automation (registry entry deleted); replaced by
`security_access_control.yaml` (Section 3 "Access Control") once the real Sonoff gate/garage
switches were installed. Verified: `check_config` valid; input_boolean/script/template/
automation reloads `[]`; covers report live state (gate closed, garage open); button and
engine decision templates rendered against live state for all 8 target/command cases.
**Not yet exercised:** a real pulse through the engine, a real notification button tap,
the verify-timeout warning, and the garage relay at all.

### BUG-S88 — Rainy, genuinely dark afternoon lit nothing until `night_early`: every daytime weather input was OpenWeatherMap-only — ✅ FIXED 2026-11-18

**Symptom (user):** "with rain today why [haven't the] security boundary and inside lights
come on, especially not earlier for [the evening] run?"
**Recorder (2026-11-18, SAST):** `weather.openweathermap` was `rainy` only 05:26–06:26 (that
spell *did* work — `security_visibility_poor` on 05:36–06:02, entrance/main lights on), then
`cloudy` 08:47–15:17 and `partlycloudy` (40%) from 15:17 onward. Met.no
(`weather.forecast_home`) said `rainy` from 10:32 and again from 16:14. From ~16:20 actual
`sensor.inverter_pv_power` was 1–3% of `sensor.solcast_pv_forecast_power_now` (e.g. 30W vs
2,250W at 16:30). So `security_visibility_poor` and `security_weather_low_light` stayed off.
Plain `cloudy` no longer counts since BUG-S84 (by design), and the PV signal
(`corroborated_clear`, BUG-S81) can only veto a trigger, never add one. Result:
`security_lighting_required` stayed off until `night_early` (~18:22), and that sensor gates both
`boundary_security_on` and `lighting_evening.yaml`'s weather path.
**Fix:** new `binary_sensor.security_weather_corroborated_dark` (security_core.yaml). It
turns on from a positive PV-darkness reading, not from a weather condition string. That
matches BUG-S84's "truly dark conditions" intent without bringing back plain cloudy, and
without Met.no, which BUG-S79 dropped for false positives. It's OR'd into
`security_lighting_required` (also in its OWM limited/stale branch) and
`security_lighting_allowed`; it's also a defense-in-depth trigger plus a "dark sky (solar X W
vs Y W forecast)" reason in `boundary_security_on`, and a daytime input to
`entrance_down_lights_daytime_low_light`. Front/back/carport/office stay `night_early`-gated
(BUG-L22), unchanged.
**Design from a 14-day backtest (04–18 Nov, history API):**
- A naive ratio <0.15 with a 500W floor false-fired on 11 and 12 Nov: SOC 100%, OWM `sunny`,
  and the inverter curtailing PV down to the house load. That's why the SOC <98% guard exists.
- On clear evenings, west-horizon shading pushes the ratio to about 0.2 by 17:30–17:50, so the
  floor is 800W.
- Solcast's live "now" figure itself collapses under a storm (17 Nov 15:00 = 174W), and on
  4 and 8 Nov the sun came back late (PV 700–1,000W against a ~50W forecast). So below the
  floor the sensor only holds an existing "dark" state while PV stays under 300W, and never
  turns on from there.
- Final rule: on for 4 and 8 Nov (both release correctly when the sun returns) and for 17 and
  18 Nov (held until night_early). Zero clear-day false positives.
**Expected side effect:** on a dark storm afternoon, the indoor evening routine
(`evening_routine_on_auto`, weather trigger) can now start early (14:03 on 17 Nov in the
backtest). `evening_routine_weather_clear` undoes it if the sky clears before civil night.
**Verified:** `ha core check` passed; template + automation reload; entity registered.
**Not yet observed live:** the sensor turning on during a real dark afternoon. Next storm:
confirm onset time, that the boundary notification shows the "dark sky" reason, and the
hold/release behaviour.

## Section 7: Active Log Errors

**⚠️ Stale snapshot (flagged 2026-07-08):** this section pre-dates Sprint 1 (2026-04-15)
and the S1.3 rebuild (2026-05-17) — several entries below describe bugs already fixed
elsewhere in this same document (Section 6 ISSUE 3, ISSUE 4) and reference line numbers
that no longer match the live file. Marked inline below rather than deleted, so future
audits don't waste time re-discovering the same false positives (per SESSION_CHECKLIST.md
drift pattern #4). Only `weather.home` was re-verified live (2026-07-08, via
`.storage/core.entity_registry`) and is still genuinely missing — that one remains open.

**Note:** `home-assistant.log` is not available in the local git repository (it lives only
on the running HA instance). The following errors are inferred from Watchman report and
static analysis:

### Confirmed Missing Entities (Watchman Report)

```
✅ STALE/FIXED — see Section 6 ISSUE 3 (fixed 2026-05-17, S1.3 rebuild):
MISSING: input_datetime.low_trust_start
  Referenced in: packages/security/security_core.yaml:31
  Effect: binary_sensor.boundary_permissive_window always returns false

✅ STALE/FIXED — see Section 6 ISSUE 3 (fixed 2026-05-17, S1.3 rebuild):
MISSING: input_datetime.low_trust_end
  Referenced in: packages/security/security_core.yaml:31
  Effect: same as above

✅ FIXED 2026-05-08: binary_sensor.security_perimeter_rear_motion
  Was: referenced cam03_rear_perimeter_motion_valid (never existed) → always off
  Now: references ipcam05_back_boundary_motion_valid — first active rear perimeter sensor

✅ STALE/FIXED — see BUG-S43 (2026-09-04) then BUG-S79 (2026-09-09) below.
Was: weather.home (genuinely absent from core.entity_registry; only
weather.forecast_home and weather.openweathermap exist).
MISSING: weather.home
  Referenced in: packages/security/security_core.yaml:76,82
  Effect: security_visibility_poor / security_weather_low_light always return 
          their false-branch (weather not in list)
  History: BUG-S43 repointed this at weather.forecast_home, wrongly believing it
  was the OpenWeatherMap entity (never actually verified — it's HA's built-in
  Met.no integration). BUG-S79 corrected it again, this time to the real
  weather.openweathermap, after a genuinely sunny afternoon got stuck reading
  Met.no's incorrect 99% cloud cover for the same period.

✅ STALE/FIXED — see Section 6 ISSUE 4 (fixed 2026-04-15, D1):
MISSING: binary_sensor.security_visibility_poor (in Watchman)
  Actually defined as binary_sensor.security_visibility_poor — entity exists.
  But security_core.yaml:111 references binary_sensor.security_poor_visibility
  which does NOT exist — confirmed by Watchman.

✅ STALE/FIXED — see Section 6 ISSUE 4 (fixed 2026-04-15, D1):
MISSING: binary_sensor.security_poor_visibility (Watchman confirms)
  Referenced in: packages/security/security_core.yaml:111
  
✅ STALE/FIXED — see Section 6 ISSUE 4 (fixed 2026-04-15, D1):
MISSING: binary_sensor.security_low_light_weather (Watchman confirms)
  Referenced in: packages/security/security_core.yaml:111

DISABLED: sensor.db2c_ezviz_doorbell_last_alarm_picture_url
  Referenced in: packages/security/cameras_processing.yaml:235
  Effect: sensor.doorbell_last_image_safe returns '' always

MISSING IN DASHBOARD: sensor.cam01_last_seen_seconds (lovelace:2685)
MISSING IN DASHBOARD: sensor.cam05_last_seen_seconds (lovelace:2717)
MISSING IN DASHBOARD: sensor.cam06_last_seen_seconds (lovelace:2701)
MISSING IN DASHBOARD: sensor.cam11_last_seen_seconds (lovelace:2733)
  These entities ARE defined in cameras_processing.yaml.
  Possible cause: trigger-based template failed to load, or unique_id conflict.
```

---

## Section 8: Optimisation Recommendations

These work but could be improved. Do NOT mix with the bugs above.

### 8.1 — `sensor.security_last_active_camera` only covers 5 cameras
**Status (re-verified 2026-08-21): PARTIALLY FIXED, doc was stale on the camera set.**
The original camera names this item was filed against (cam01, cam06, cam11) predate the
ipcam* rename/cleanup and no longer exist. Live (`cameras_processing.yaml:372-398`) the
sensor now tracks 9 sources — `ipcam01/02/03/04/05` + `cam04/05/07/12` — matching Section
3's Entity Reference table. Still genuinely missing: `cam09` (rear bedroom NVR) and the
two inside-house cameras `cam14`/`cam15` — the same gap 8.4 below identifies for the
trigger-camera priority list. Worth fixing together with 8.4 in one pass.

### 8.2 — `security_event_router` reads sensor path, not stored path

`security_event_router` reads `sensor.security_movement_path` (real-time current zone)
rather than `input_text.security_last_path` (accumulated zone history). Notifications
show single zone. Consider using `security_last_path` for richer movement context.

### 8.3 — No Telegram photo attachment in notifications
**Status: ✅ FIXED — doc-drift correction 2026-08-21.** `notify_security_events.yaml` now
sends `telegram_bot.send_photo` (line ~509, `continue_on_error: true`) whenever an image
is available, guarded by `img is not none and img != 'None'`. Landed as part of the
BUG-S59/S60/S61/S62 series (Telegram image delivery bugs) — this recommendation's ask
was satisfied along the way but never marked done here.

### 8.4 — `sensor.security_trigger_camera` camera priority list excludes cam14/cam15
**Status: ✅ FIXED 2026-06-20 — doc-drift correction 2026-08-21.** Confirmed live in
`security_logic.yaml` (`security_trigger_camera`, ~line 410): cam14 (lounge) and cam15
(passage) are now items 1-2 of the priority list, ranked *above* every outdoor camera —
exactly what this item asked for, plus the file's own comment block documents the
2026-06-20 fix and cites this contract. Only this recommendation's status was never
updated to match.

### 8.5 — `security_capture_best_snapshot` mode: restart loses frames
**Status (re-verified 2026-08-21): claim is stale — the automation now uses `mode: single`
with `max_exceeded: silent`, not `mode: restart`.** That's a different trade-off than the
one this item describes (a `single`-mode retrigger while busy is dropped/logged silently
rather than cancelling an in-progress run), so the specific "restart cancels the first
frame" failure mode no longer applies — but a rapid-retrigger frame could still be
silently dropped under `single`. Leaving open with the corrected mode noted, since the
underlying "could a fast second trigger lose a frame" question is still live, just via a
different mechanism than originally described.

### 8.6 — Movement path sensors are redundant

Three parallel path tracking mechanisms exist:
1. `sensor.security_movement_path` — real-time, single current zone
2. `input_text.security_last_path` — zone history (zone names), capped 5
3. `input_text.security_motion_sequence` — camera ID history, capped 5

Items 2 and 3 are nearly identical in purpose. Consolidate to one or clearly assign
different roles (one for UI display, one for automation conditions).

### 8.7 — EZVIZ doorbell disabled

`sensor.db2c_ezviz_doorbell_last_alarm_picture_url` is disabled per Watchman. If the
EZVIZ doorbell is still in use, re-enable the integration. If removed, delete
`sensor.doorbell_last_image_safe` from cameras_processing.yaml.

**Re-verified 2026-08-21:** Still `disabled_by: "user"` in `core.entity_registry` — no
code change since this was filed. The "if removed, delete" branch no longer applies
either way: the EZVIZ doorbell hardware is confirmed still in use as of this same day —
`ezviz_main_gate_doorbell_battery` was onboarded into the new device-battery monitoring
domain (`alerts_device_batteries.yaml`, see ALERTS_CONTRACT.md). So the doorbell device
itself is live; only this one derived picture-URL sensor is deliberately disabled — a
user re-enable decision, not something to action without asking.

---

## Section 9: Implementation Checklist

Work in this order — later items depend on earlier ones.

```
SPRINT 1 — Fix Silent Failures (no risk, immediate value)
[✅] Fix Issue 4: two entity ID typos in security_core.yaml — DONE 2026-04-15
      binary_sensor.security_poor_visibility → binary_sensor.security_visibility_poor
      binary_sensor.security_low_light_weather → binary_sensor.security_weather_low_light
[✅] Fix Issue 5: cam06 last event reads cam09 — DONE 2026-04-15
[✅] Fix Issue 6: rename cam10 helper keys — DONE 2026-04-15
                  cam10_pool_bar_motion_images → cam10_pool_bar_images
[✅] Fix Issue 12: add unique_id to sensor.security_correlation — DONE 2026-04-15
[✅] D5: remove presence_test_arrival test automation from production — DONE 2026-04-15
[✅] Fix Issue 11: remove duplicate condition block in security_capture_best_snapshot
                 — doc-drift correction 2026-08-21, found already fixed live (only one
                 `trigger.to_state.state != trigger.from_state.state` check remains)
[✅] Fix Issue 3 — DONE 2026-05-17 (S1.3 rebuild, not this checklist's original A/B
                 proposal): boundary_permissive_window rewritten to use
                 low_trust_present OR guest_mode OR boundary_permissive_override.
                 Checklist item found unmarked 2026-07-08, closed out same session
                 as PRESENCE_CONTRACT.md BUG-P17.

SPRINT 2 — Snapshot Deduplication (Issue 1)
[✅] Decide on Option A or Option B (see Issue 1) — Option A chosen
[✅] Implement chosen option — DONE, doc-drift correction 2026-08-21 (found already fixed
                 live — filename_cam has no security_ prefix, 0 orphan files in www/)
[✅] Add www/ retention cleanup (daily cron via pyscript or shell_command) — DONE 2026-09-25,
                 see ISSUE 10 (fixed)
[ ] Validate no dashboard cards break — not re-validated this session (doc-only pass);
                 worth a quick dashboard check next time www/ or snapshot paths are touched

SPRINT 3 — Notification Architecture (Issues 2 + 8)
[✅] Fix Issue 2 — DONE 2026-05-17, but via a more thorough path than this checklist
                 originally planned: rather than swapping the trigger entity on
                 security_grounds_motion/security_rear_grounds_motion/security_house_motion,
                 the S3 rebuild deleted all three automations outright and replaced them with
                 security_event_router reading sensor.security_event_classification — which
                 already sources binary_sensor.security_perimeter_front_motion/
                 _perimeter_rear_motion/_grounds_motion (the dedicated zone sensors), not
                 sensor.security_correlation. Checklist line found unmarked 2026-07-08 (code
                 verified: those 3 automation IDs no longer exist anywhere in
                 security_automations.yaml or automations.yaml) — closed same session as
                 PRESENCE_CONTRACT.md BUG-P17. See Section 6 ISSUE 2 (already marked
                 RESOLVED) for the original incident writeup.
[✅] Fix Issue 7: add from: "off" to all motion triggers — DONE 2026-07-10, doc-drift
                 correction 2026-08-21 (checklist line found unmarked; Section 6 ISSUE 7
                 already documented this fix, just this checkbox never got ticked)
[✅] Fix Issue 8 — DONE via the S2/S3 classifier rebuild, not this checklist's original
                 literal ask. Doc-drift correction 2026-08-21: this line still read
                 "re-enable low_trust_present and guest_mode conditions", but Section 6
                 ISSUE 8 already explicitly rejected that literal fix back in 2026-05-17
                 (S1 session note — uncommenting the old per-automation conditions would
                 restore a broken trust path referencing a deprecated helper). The actual
                 fix routes trust filtering through sensor.security_correlation /
                 security_event_router instead — checkbox never got updated to match.

SPRINT 4 — Session State Machine (Issue 9)
[ ] Design pyscript state object for event session OR 3-slot fixed entities
[ ] Implement replacement for input_text.security_event_session
[ ] Update dashboard cards that render the session timeline

SPRINT 5 — Optimisations (Section 8)
[✅] Add cam14/cam15 to security_trigger_camera priority list (top) — DONE 2026-05-18
[ ] Add missing cameras to security_last_active_camera sensor — PARTIAL: 9/11 cameras
                 now tracked (re-verified 2026-08-21, see 8.1); cam09/cam14/cam15 still
                 missing
[ ] Add intruder_high handling in event router or threat score — PARTIAL: intruder_high
                 is consumed now (binary_sensor.security_intruder_active treats it like
                 plain `intruder`, re-verified 2026-08-21, see ISSUE 14) but still gets no
                 distinct escalated severity/notification, which was the actual ask
[✅] Resolve/remove sensor.security_intruder_level if unused — DONE (removed), doc-drift
                 correction 2026-08-21: sensor no longer exists anywhere in packages/,
                 confirmed no consumers repo-wide; see ISSUE 13

SPRINT 6 — 2026-05-10/11/12/14 changes (done)
[✅] Warning branch made zone-aware: perimeter-only events say "Perimeter Activity", not "Intruder on Property"
[✅] Warning/critical messages check actual occupancy instead of hardcoding "nobody home"
[✅] Camera health sensor made trigger-based (every 5 min) — fixes missed staleness alerts
[✅] Camera health now monitors ipcam01–05 availability + staleness (last_seen_seconds)
[✅] Camera health NVR indoor threshold: 86400 → 28800 (8h) for cam14/cam15
[✅] Smart Events migration Phase 3b complete: all ipcams motiondetection disabled, using fielddetection/linedetection/regionentrance
[✅] inside_cameras_armed split: lounge (cam14+cam05) vs passage (cam15) — separate booleans
[✅] inside_cameras_passage_armed: arms only when nobody home; passage is secure zone at night
[✅] Inside camera arming: 23:00 trigger + all_family_in_bedrooms (all 4 family) for 5min
[✅] binary_sensor.all_family_in_bedrooms: checks ALL group.family_ap_locations in "Bedroom Zone"
[✅] security_inside_house_motion zone gated on arming booleans (prevents false critical from family movement)
[✅] input_boolean.security_event_lights: suppress event-triggered lights (notifications still fire)
[✅] security_lighting_reset gated on security_lighting_required=off — boundary lights no longer killed at night
[✅] scene_kids_bedtime: back_house_security removed (stays on until full bedtime)
[✅] Confidence tiers: NVR front cameras (cam04/cam07) demoted to low when alone; AcuSense ai_front = medium alone
[✅] cam04 delay_on: 1s → 4s; cam07 delay_on: 2s → 6s (filters washing line / leaf flickers)
[✅] NVR front cameras restored to medium confidence after delay_on filtering
[✅] security_capture_best_snapshot: mode restart → mode single (was spinning Pi CPU to 91%)
[✅] Recorder: 30 new exclusions for security/camera transient sensors
[✅] last_seen_seconds trigger: every 1 min → every 5 min
[✅] zone_label derived from security_trigger_camera (not stale security_last_path)
[✅] zone_label substring bug fixed: ipcam before cam in elif chain (ipcam04 was matching cam04)
[✅] Duplicate "Camera:" line removed from messages (notify script already adds from source)
[✅] Visitor/arrival staleness filter: 10s → 30s (Pi CPU load caused queue delay > 10s)
[✅] Arrival detection: wait_for_trigger ipcam03 up to 60s after gate opens (was checking before person entered)
[✅] Arrival image: 3s delay after wait_for_trigger so snapshot pipeline completes before notification fires
[✅] Threat rule 3: perimeter + confirmed_human + evening now requires nobody_home for CRITICAL
      — family arriving home no longer triggers CRITICAL (falls to WARNING via rule 6 instead)
[✅] Visitor/arrival staleness filter: 10s → 30s (Pi queue delay was causing missed notifications)
```

SPRINT 15 — Stale image fixes + perimeter_front rung split (2026-05-27)
```
[✅] BUG-S47 (Path 1): security_image_inside_main never updated during RUNG 2.5 events.
      security_capture_best_snapshot gates on medium/high confidence; cam14 alone = none,
      cam12+cam14 = low — slot was never written. Added zone-slot write step to
      security_capture_each_camera_motion for cam14/cam15/cam05, ensuring the slot is
      always fresh when a valid inside motion occurs. security_automations.yaml modified.

[✅] BUG-S47 (Path 2): Visitor notification reads stale perimeter_front slot (timing race).
      Router fires simultaneously with security_capture_best_snapshot trigger; slot hasn't
      been written yet. Added 4s delay + visitor_img re-read in visitor router branch,
      matching the pattern already used by critical_intrusion branch. Slot is now read
      after the snapshot has been captured and written. security_automations.yaml modified.

[✅] RUNG 5 three-way split — perimeter_front / visitor / gate_activity:
      Original single RUNG 5 (all ipcam01/02 = "visitor") replaced with three rungs:

      RUNG 5a (visitor): entrance_valid + (allhome OR nobody home) + not arriving.
        - All family home → person at gate is definitively a visitor.
        - Nobody home → any gate approach is a visitor (no family to arrive).
        → "Visitor at gate" critical alert.

      RUNG 5b (gate_activity): entrance_valid + some family home (anyhome, not allhome)
        + not arriving.
        - Ambiguous: could be returning family member or genuine visitor.
        → "Activity at gate — arrival or visitor?" warning (day) / critical (night).
        Shares last_visitor_event cooldown (30s / 1800s staff) with visitor rung.
        Gate control included — family decides whether to open.

      RUNG 5c (perimeter_front): no entrance_valid, gate closed.
        Street/passing activity. Fires in ALL presence states (family being inside the
        house does NOT explain street perimeter activity). Severity varies:
        - warning: day + family home
        - critical: night OR nobody home
        Staff cooldown: 1800s when staff_on_site (gardener suppression).

      entrance_valid = binary_sensor.ipcam01_street_driveway_up_entrance_valid
      (ipcam01 AcuSense "Higher validity" gate approach zone, already calibrated).
      security_logic.yaml + security_automations.yaml modified.

[ℹ️] ipcam03 dog triggering Region Exiting: AcuSense AI misclassifying dog as "Person".
      Camera fix needed: ipcam03 Smart Events → Region Exiting → increase Minimum Target
      Size so dog-sized bounding boxes are filtered. Does NOT trigger security alerts
      (exit_valid feeds departure detection which requires gate+departing → RUNG 2).
```

SPRINT 14 — go2rtc replay filter + RUNG 8 arrival guard + alarm deactivation (2026-05-26)
```
[✅] BUG-S44: cam14/cam15 NVR false motion from go2rtc reconnect replays.
      Added delay_on: 3s to cam14_lounge_motion_valid and cam15_passage_motion_valid.
      go2rtc state replays are instantaneous (<1s) and filtered by the hold-on window.
      Genuine human motion stays ON for multiple seconds and passes through unchanged.
      cameras_processing.yaml modified.

[✅] BUG-S46: RUNG 8 missing 'not arriving' guard — critical_intrusion during arrival.
      Added 'and not arriving' to RUNG 8 condition in security_logic.yaml.
      Prevents cam15 false alert when family member is walking through house while AP
      has not yet fully connected (2-min delay_off still in effect from departure).

[✅] BUG-S45 (partial): Pool alarm not cancelable from HA when dogs_out turns ON.
      Added rest_command.ipcam04_deactivate_alarm (outputState: inactive) to
      security_helpers.yaml.
      Added security_dogs_out_cancel_alarm automation to security_automations.yaml —
      triggers when security_dogs_out turns ON, immediately calls deactivate.
      REMAINING ACTION: In ipcam04 camera web UI (http://10.10.1.13), remove "Alarm Output"
      from Smart Event Intrusion Detection linkage method. Camera-side linkage fires
      independently of HA and cannot be suppressed by dogs_out until disabled.

[ℹ️] Camera alarm output not visible in Hikvision app: EXPECTED BEHAVIOUR.
      ISAPI alarm output trigger (/ISAPI/System/IO/outputs/1/trigger) activates the
      physical alarm but does NOT create a "Motion Detection Alarm" or Smart Event.
      Hikvision app shows Motion Detection / Smart Events only — not alarm output activations.
      To verify HA trigger is working: ipcam04 camera web UI → System → Maintenance → Log
      → look for "Alarm Output" entries timestamped when HA triggered the alarm.
```

SPRINT 13 — BUG-S39/S37/S43/S40/S41/S38/S42 batch fix (2026-05-23)
```
[✅] BUG-S39: RUNG 2.5 false critical at 5am — added hard 5am floor (now().hour < 5).
      90s cooldown added to critical_intrusion router branch.
      3s delay added before critical_intrusion image lookup.

[✅] BUG-S37: ipcam03 exit_valid missing linedetection — departure misses.
      exit_valid state updated to include linedetection OR regionexiting.

[✅] BUG-S43: security_lighting_required visibility entity name wrong.
      security_visibility_low → security_weather_low_light in security_core.yaml.

[❌→✅] BUG-S40: Gardener visitor spam — this line claimed the 30s→1800s staff cooldown
      was shipped 2026-05-23; it was NOT — the code was never changed and the identical
      symptom recurred live 2026-08-29. Found during 2026-08-31 doc-drift sweep. Actually
      fixed 2026-08-31 as BUG-S77 (Section 6) — staff-aware cooldown via
      `sensor.security_event_classification`'s new `staff` attribute, plus a scoped mute
      boolean and a Cancel Alert action button neither of which this checklist item ever
      promised.

[✅] BUG-S41: Stage 2 arrival shows carport image (cam04 overwrites grounds_front slot).
      input_text.security_image_arrival_locked added. Stage 1 locks the driveway image
      at T+5s before car reaches carport. Stage 2 reads locked slot, not live grounds_front.

[✅] BUG-S38: Stage 1 arrival ipcam01 120s window too narrow.
      Extended from 120s to 180s in Stage 1 condition.

[✅] BUG-S42: Delivery person classified as "Arrival — vehicle entering".
      Stage 1 message softened to "Gate opened — vehicle entering". Stage 2 Unknown
      changed to "Visitor/delivery — nobody newly detected home".
```

SPRINT 11c — entrance_valid source changed to fielddetection (2026-05-22)
```
[✅] ipcam03_driveway_entrance_valid: regionentrance → fielddetection (cameras_processing.yaml).
      regionentrance disabled in ipcam03 camera UI — entity was always OFF.
      fielddetection (Intrusion zone) restores the "vehicle/person confirmed in driveway"
      signal for confirmed_human in security_threat_level sensor.
      entrance_valid is no longer a Stage 1 trigger (main_gate_sensor replaced it in S11b).
      No functional change to arrival/departure routing — only confirmed_human restored.

[ℹ️] ipcam04 Target Validity: confirmed already on High (no change needed).
[ℹ️] cam05 (inside garage): NVR motion sensitivity raised 20→40 (NVR web UI).
      Was triggering NVR recording but not sending ISAPI events to HA. Sensitivity 20
      was below the ISAPI reporting threshold for pixel-diff in a dark garage interior.
```

SPRINT 11b — Stage 1 rewired for new ipcam03 camera config (2026-05-22)
```
Camera changes applied by user (ipcam03 driveway, 2026-05-22):
  - Region Entrance Detection: DISABLED (was firing for departures backing through gate-mouth)
  - Line Crossing: A→B = driveway→gate direction only (departure direction)
  - Region Exiting: unchanged (lower driveway zone, departure signal)

Effect on HA: ipcam03_driveway_entrance_valid always OFF (regionentrance disabled).
Stage 1 entrance_valid trigger is now inert.

[✅] Stage 1 trigger: replaced ipcam03_driveway_entrance_valid with main_gate_sensor
      (from: "off", to: "on"). Gate opens after ipcam01 detects street approach = arrival.

[✅] Stage 1 condition: replaced S10 mutual 120s entrance/exit suppression with:
      gate trigger: proceeds only if ipcam01_recent (< 120s). If ipcam01 not recent,
        gate open = departure initiation → skip, exit_valid will handle it.
      exit_valid trigger: suppressed if gate_age < 120s AND ipcam01_recent.
        This means arrival car crossing exit zone on way to garage → blocked.
        Departure (gate opened without recent ipcam01) passes through.

[✅] Stage 1 cam_dir: simplified.
      main_gate_sensor trigger → arrival (condition already guaranteed ipcam01_recent).
      exit_valid trigger → departure (condition already suppressed arrival traversals).
      ap_dir fallback retained for unknown-trigger edge cases.
      Removed both_active check (no longer relevant — two distinct signals for arrival/departure).

New arrival flow:
  ipcam01 fires → visitor notification (immediate, S11) → family opens gate →
  gate_sensor on → Stage 1 arrival → Stage 2 confirms who (3.5min AP delta).

New departure flow:
  Car reverses → ipcam03 exit zone fires → exit_valid → Stage 1 departure →
  Stage 2 confirms who.
```

SPRINT 11 — False intruder fixes + visitor immediate + outdoor corroboration (2026-05-22)
```
[✅] anyone_connected_home: added delay_off: 2min (presence_core.yaml).
      Was: dropped to OFF the instant last AP disconnected → departing car in grounds
      triggered intruder before the gate even closed. 2-min grace covers full departure
      sequence, phone-sleep AP drop, and inter-AP roaming handoff disconnections.

[✅] RUNG 7 (intruder): added 'and not departing'.
      Departing car briefly visible in grounds after gate closes + AP disconnect was
      hitting RUNG 7 → CRITICAL intruder. family_departing=ON suppresses this window.

[✅] RUNG 8d (inside-only fallback): added 'and not departing'.
      Same departure window can briefly see inside sensors. Suppressed.

[✅] security_external_motion_recent: new binary_sensor in security_zones.yaml.
      delay_off: 5min. ON whenever any perimeter or grounds camera is active.
      Represents "outdoor camera fired in the last 5 minutes" — path corroboration
      for inside camera alerts. A genuine intruder MUST cross an outdoor zone first.

[✅] RUNG 2.5 (stay-mode lounge intrusion): added 'and ext_recent'.
      cam14 (NVR, no AI) fires constantly at night from headlights through kitchen window.
      Now requires outdoor camera fired within 5min before lounge fires = credible path.
      Without outdoor context = headlight/shadow = falls to RUNG 3 (family_movement).

[✅] RUNG 8 (critical_intrusion nobody home): added 'and (ext_recent or ip_cam or high_conf)'.
      cam14/cam15 NVR firing alone when nobody home = shadow/cat → family_movement (silent).
      ext_recent: outdoor camera fired in last 5min (intruder came from somewhere).
      ip_cam: AcuSense camera = AI-confirmed person/vehicle (credible even without outdoor).
      high_conf: multi-zone corroboration. Falls to RUNG 8d (silent) if none of these met.
      Kitchen-window blind spot covered: genuine intruder via back kitchen door would still
      trigger cam09 (rear bedroom area) or cam07 (side entry) → ext_recent ON.

[✅] zone_label: 'grounds' split into 'grounds front' / 'grounds rear' based on trigger camera.
      Rear cameras (ipcam04, cam09, cam12) → 'grounds rear' → router maps to
      security_image_grounds_rear (was always mapping to grounds_front = carport image).

[✅] Router zone_img map: added 'grounds rear' → security_image_grounds_rear entry.
      'grounds front' added as explicit key (was only 'grounds' before).

[✅] Router reason + zone: changed from live state_attr() to trigger.to_state.attributes.
      With mode:queued, router fires seconds after classification; by then all debounce
      sensors clear → live reason showed 'zones: none, conf: none'. Snapshot at trigger
      time preserves the values at the moment of classification.

[✅] Visitor branch: removed 45s grace period. Notification fires immediately.
      Cooldown reduced 60s → 30s (handles ipcam01+ipcam02 dual-fire for same vehicle).
      User priority: see gate approach immediately, then arrival Stage 1 follows if family.
      Two notifications for family arrival (visitor + arrival) is intentional and informative.
```

SPRINT 10 — Direction fix + staff muting + perimeter always active (2026-05-21)
```
[✅] BUG-S36: Departure misclassified as arrival (confirmed by Telegram 06:55 2026-05-21).
      Root: ipcam03_driveway_entrance_valid fires when a departing car backs through the
      gate-mouth zone (entrance detection strip at top of frame). Current logic treated
      ANY entrance_valid as arrival — wrong when car is already on property departing.
      Fix: entrance_valid = arrival ONLY if ipcam01 (street-up) fired within 120s.
      If ipcam01 NOT recent, the car was already inside the property = departure backing
      through the gate. exit_valid still always = departure. cam_dir variable in Stage 1
      now inlines ipcam01 recency check; ap_dir fallback retained for unknown-trigger edge cases.

[✅] Mutual suppression added to Stage 1 condition block:
      If entrance_valid triggers BUT exit_valid last_changed < 120s → suppress.
      If exit_valid triggers BUT entrance_valid last_changed < 120s → suppress.
      Prevents the arriving vehicle crossing the exit zone (on way to garage) from
      generating a spurious second departure Stage 1 event ~60s after the arrival.
      120s window comfortably covers full driveway traversal in either direction.

[✅] direction variable simplified: cam_dir if cam_dir != 'unknown' else ap_dir.
      Previously: cam_dir if NOT both_active else ap_dir.
      With ipcam01-based cam_dir, both_active ambiguity handled upstream; cam_dir is
      always arrival or departure (never unknown) when triggered by entrance/exit sensors.

[✅] RUNG 4 (service_person): removed 'perim' from zone check.
      Was: (perim or grounds or inside_any) and staff → caught ALL motion including street.
      Fix: (grounds or inside_any) and staff → perimeter falls through to RUNG 5/6.
      Effect: ipcam01/02 at street fires → visitor (RUNG 5) or perimeter_threat (RUNG 6),
      even when maid/gardener is on site. Gate/street is always active perimeter.

[✅] RUNG 5 (visitor): removed 'and not staff' condition.
      Was: perim_front and not gate and (allhome or not arriving) and not staff.
      Fix: perim_front and not gate and (allhome or not arriving).
      Effect: a genuine visitor at the front gate triggers visitor alert even when
      staff is on site. Previously fell through to family_movement (silent). Wrong.

[✅] Router service_person branch: always silent logbook (no push notification).
      Was: "👷 Staff on site" push notification with 10-min cooldown.
      Fix: logbook.log only. No push notification ever for service_person.
      Rationale: staff movement in grounds/inside is expected, not actionable.
      Perimeter/visitor/intruder paths still route through normal alert channels.

[✅] Stage 2 departure: suppress "Unknown departed" notification when staff on site.
      Was: "Unknown left at HH:MM" push notification even when maid was the one leaving.
      Fix: if who == 'Unknown' AND binary_sensor.staff_on_site == 'on' → logbook only.
      Real family departures will have named people; Unknown + staff = maid leaving.

[✅] Zone display format in reason attribute: human-readable names replace compact code.
      Was: zones: -G--- (P=perim, G=grounds, g=garage, m=main, b=beds, - = inactive).
      Fix: zones: Grounds (only active zones shown, joined with '+' e.g. 'Grounds+Main').
      'none' shown when no zone active.
```

SPRINT 9h+ — dogs_inside departure notification tap (2026-06-14)
```
[✅] automation.dogs_inside_from_notification added (security_automations.yaml):
      Trigger: mobile_app_notification_action event — action: DOGS_INSIDE_ON
      Action: input_boolean.turn_on dogs_inside + logbook
      Purpose: allows departing family member to set dogs_inside from the departure
      notification without opening the app. Tap-to-enable UX.

[✅] Departure Stage 1 sequence updated (security_automations.yaml):
      Dogs Inside prompt fires in the direction == 'departure' choose branch (triggered
      by ipcam03_driveway_exit_valid — exiting, NOT the arrival gate sensor path).
      Severity: CRITICAL (bypasses DND, full volume — must not be missed).
      Telegram: SUPPRESSED — dogs_inside_prompt notifications are phone-action-only.
      Action button: "🐕 Dogs Inside ON" (action: DOGS_INSIDE_ON) / "Dismiss" (IGNORE).
      Suppressed when: dogs_inside already ON, guest_mode ON, entertaining_mode ON,
      low_trust_present ON (maid/gardener/contractor), or other family members are still
      home at departure time (home_count >= 2 at T=0).
      Fires immediately at Stage 1 so the person sees it while still in the car.

[✅] notify_security_events.yaml updated with dogs_inside_prompt field:
      New script field: dogs_inside_prompt (bool, default false).
      When true: shows DOGS_INSIDE_ON / IGNORE action buttons in ALL severity levels.
      When true + sev == 'critical': bypasses quiet hours (already bypassed for critical).
      When true + sev == 'information': bypasses quiet hours explicitly (dogs prompt is
        time-critical regardless of sleep mode).
      Telegram suppressed when dogs = true (choose conditions use 'and not dogs').

[✅] auto-off: FIXED 2026-06-29 — `dogs_inside_midnight_clear` automation added
      (security_automations.yaml) turns dogs_inside off at 00:00 if still on, with a
      logbook entry. Was previously "no auto-off". Manual clear on return is now a
      same-day safety net, not the only mechanism.
```

SPRINT 9h — dogs_inside, auto/manual arming split, dogs_out 10min (2026-05-20)
```
[✅] Auto/manual arming boolean split:
      _manual booleans (inside_*_armed_manual) are dashboard toggles only — arming
      schedule NEVER writes them. Three new auto booleans added:
        input_boolean.inside_main_armed     — set by arming schedule (lounge/garage block)
        input_boolean.inside_garage_armed   — set by arming schedule (lounge/garage block)
        input_boolean.inside_bedrooms_armed — set by arming schedule (passage block)
      binary_sensor.inside_*_armed now = auto OR manual (either can arm the zone).
      Arming condition: nobody_home AND NOT dogs_inside (or bedtime for lounge/garage).

[✅] dogs_inside boolean added (input_boolean.dogs_inside):
      Dashboard toggle. When ON: inside cameras NOT armed by arming schedule
      → RUNG 8 cannot fire → no critical_intrusion for cam14/cam15.
      RUNG 8d: dogs_inside suppresses family_movement fallback (AcuSense + high_conf
      still escalates to intruder — outdoor cameras corroborating = real threat).
      dogs_out (outdoor pool suppression): unchanged — separate boolean, separate purpose.

[✅] dogs_out auto-off timer: 20min → 10min.

[✅] Classifier updated: dogs_inside variable added.
      RUNG 8: added `and not dogs_inside`.
      RUNG 8d: added `and not dogs_inside` to intruder escalation (AcuSense still wins).
```

SPRINT 9g — auto-arm S2 classifier booleans for empty-house inside detection (2026-05-20)
```
[✅] Inside cameras fire critical_intrusion → critical push notification when nobody home.
     Superseded by S9h (arming booleans renamed to auto/manual split).
      Root: arming schedule only set inside_cameras_armed + inside_cameras_passage_armed
      (snapshot capture guards). RUNG 8 in classifier reads inside_main_armed_manual,
      inside_garage_armed_manual, inside_bedrooms_armed_manual (S2 booleans) — these were
      NEVER auto-set, so RUNG 8 never fired for empty-house inside motion.
      Fix: arming schedule now sets ALL six booleans in sync:
        Lounge block (nobody home OR bedtime): arms inside_cameras_armed +
          inside_main_armed_manual + inside_garage_armed_manual
        Passage block (nobody home ONLY): arms inside_cameras_passage_armed +
          inside_bedrooms_armed_manual
      Result: nobody home → all S2 booleans ON → cam14/cam15 fire → RUNG 8 →
      critical_intrusion → router → critical push + Telegram + HA dashboard alert.
      Family returns → arming schedule turns all six OFF → cam14/cam15 → RUNG 3 →
      family_movement (silent).
      Dog caveat: dogs left inside with nobody home will trigger cam14/cam15 →
      critical_intrusion. Use guest_mode to suppress when dogs are home alone.
```

SPRINT 9f — threat_level rule 1 false critical (2026-05-20)
```
[✅] BUG-S35: sensor.security_threat_level rule 1 fired critical for cam15 (passage)
      at night when family IS home. Old: `inside and (nobody OR night)`. The OR night
      clause made any inside camera firing at night = critical regardless of occupancy.
      This fed binary_sensor.security_alert_active → HA dashboard showed 1 Critical Alert
      while push notifications (classifier-based) correctly said family_movement.
      Two pipelines out of sync: classifier said family_movement (silent), threat_level
      said critical (dashboard alert).
      Fix: rule 1 split into:
        1.  inside + nobody home → critical (property unoccupied)
        1b. inside + not nobody + night + all_family_in_bedrooms + inside_cameras_armed
            → critical (stay-mode, mirrors RUNG 2.5)
      Family at home + night + NOT all settled in bedrooms → rule 1 and 1b both fail
      → falls to low/elevated → no false dashboard critical alert.
      Stay-mode (bedtime, lounge fires) → rule 1b fires → critical, consistent with
      RUNG 2.5 push notification.
```

SPRINT 9e — stay-mode lounge intrusion + cam14/15 health alert fix (2026-05-20)
```
[✅] RUNG 2.5 added — stay-mode lounge intrusion:
      When: im=on (lounge fires) AND anyhome=on (family home, stay mode) AND night
            AND all_family_in_bedrooms=on (everyone settled in beds, AP-confirmed)
            AND inside_cameras_armed=on (auto-arming active at 23:00+).
      Result: critical_intrusion → critical push notification + Telegram.
      Placed BEFORE RUNG 3 so family_movement doesn't swallow this case.
      Trade-off: NVR cam14 has no AI — headlights/shadows may trigger.
      Mitigation: requires AP-confirmed bedrooms settled (all 4 family in Bedroom Zone).
      Re-added at user request 2026-05-20 (was removed in BUG-S18 fix).

[✅] Camera health false alert for cam14/cam15 fixed:
      Old: staleness fired for cam14/cam15 when sec_on AND daytime AND last_seen > 8h,
           regardless of occupancy. Triggered during day when nobody home (expected: no motion).
      Fix: added `and (i not in [8,9] or someone_home)` guard in all three template blocks
           (state, devices attribute, summary attribute). Indoor cameras (cam14=index 8,
           cam15=index 9) only flag as stale when someone_home=True. When nobody's home,
           zero motion in passage/lounge is correct — not a fault.

[✅] Passage arming confirmed correct (no change):
      inside_cameras_passage_armed armed when nobody_home ONLY.
      Will NOT arm at bedtime when family is home (bathroom trip protection).
      HA alerts seen at night = camera health issue (now fixed above), not arming issue.
```

SPRINT 9d — reload filter + inside-only fallback rung (2026-05-20)
```
[✅] BUG-S33: cam15 (passage, inside_bedrooms) classified as perimeter_threat on
      template reload when nobody home and zone not armed.
      Root: classifier final else→perimeter_threat was reached because:
      inside_any=True, anyhome=False, inside_bedrooms_armed=False → RUNG 8 fails
      (zone not armed) → fell to else: perimeter_threat.
      Fix 1: RUNG 8d added — inside_any + nobody home + not armed →
      family_movement (silent) unless IP cam or high confidence → intruder.
      Passage camera is NVR, low conf → family_movement. No notification fired.
      Fix 2: Router condition filters unknown→X transitions on reload/restart.
      classifier goes unknown→X every time template entities reload. Adding
      `trigger.from_state.state not in ['unknown','unavailable']` prevents the
      router from firing on the initial state population after a reload.

[✅] BUG-S34: Double visitor notification — cooldown check ran before last_visitor_event
      was set, allowing two simultaneous visitor events both to pass the 60s gate.
      Fix: last_visitor_event now set at START of visitor sequence (before the 45s delay),
      not at the end. Second visitor within 60s is now blocked at condition check time.
```

SPRINT 9c — gate-only idle rung, arrival snapshot fix, visitor grace 45s (2026-05-20)
```
[✅] BUG-S30: Gate-open-alone classified as perimeter_threat.
      Root: gate=on exits idle check; if no RUNG 1-8b matches and anyhome=off,
      classifier falls through to perimeter_threat. Happens when family presses
      remote from street (AP not connected yet, no cameras fired yet).
      Fix: RUNG 8c added — gate AND no perim AND no grounds AND no inside → idle.
      Gate alone (no camera signal) is never a threat, regardless of AP state.

[✅] BUG-S31: Arrival Stage 2 "Unknown" — phone connects to WiFi before ipcam03 fires.
      Root: Stage 1 before-snapshot (arrival_who_was_home) captured at T=0 AP state.
      ipcam03 entrance_valid has 2s delay_on; by the time it fires and Stage 1 runs,
      the phone is already showing as connected to home AP → included in snapshot →
      excluded from Stage 2 delta → "Unknown".
      Fix: Stage 1 arrival now writes who_was_home_snapshot (60s rolling, taken before
      car was in WiFi range) to arrival_who_was_home, not the instantaneous T=0 AP state.
      Fallback to who_home_now if snapshot is empty.

[✅] BUG-S32: Visitor grace period insufficient (20s) — slow gate openers (intercom,
      slow motor, fumbling for remote) take 25-45s to open gate after ipcam01 fires.
      Visitor notification fired before gate opened → false visitor on family arrival.
      Fix: grace period extended 20s→45s. Suppression condition strengthened:
      suppresses if gate currently open OR gate.last_changed < 90s OR
      ipcam03_entrance_valid.last_changed < 120s (vehicle confirmed entered driveway).
```

SPRINT 9b — Stage 1 delay removed + per-ipcam latest files + visitor grace (2026-05-20)
```
[✅] Stage 1 delay 90s→5s: ipcam03 zones now non-overlapping; direction comes from
      trigger entity (entrance_valid=arrival, exit_valid=departure) — no AP settle needed.
      Both-sensor ambiguity fallback still uses family_arriving/departing AP state.

[✅] Per-ipcam latest files: security_capture_each_camera_motion now saves
      /config/www/ipcamXX_latest.jpg for ipcam01-05 (not NVR cameras).
      NVR cameras recorded natively via NVR; ipcams are not on NVR, so this fills the gap.
      Served as /local/ipcamXX_latest.jpg for dashboard use.

[✅] Visitor grace period 20s: router visitor branch waits 20s then checks gate.
      If gate opened during grace period → suppress visitor notification (family arriving).
      Prevents "Visitor at gate" + "Arrival confirmed" false double-notification when
      ipcam01 fires as family car approaches before gate opens.
      Real visitors (gate stays closed for 20s+) still get immediate notification.

[✅] Camera config changes documented: ipcam01 (exit disabled, line A→B),
      ipcam03 (entrance at gate mouth, exiting at driveway bottom, intrusion Human/1s).
      Street-down camera recommendations added to Section 1.
      HA limitation on human vs vehicle separation documented in Section 1.
```

SPRINT 9 — BUG-S29 camera zone overlap + per-zone files (2026-05-20)
```
[✅] BUG-S29: ipcam03 regionentrance + regionexiting zones overlap — both fire
      for any vehicle movement in driveway regardless of direction.
      HA fix: merged security_gate_vehicle_stage1 automation replaces the two
      separate security_arrival_stage1_vehicle + security_departure_stage1_vehicle.
      New automation: triggers on either sensor, captures AP state at T=0,
      waits 90s for AP to settle and family_arriving/departing snapshot-delta to
      update, then reads direction from those sensors and fires one branch only.
      mode:single prevents dual-fire if both entrance+exit trigger together.
      Camera fix still recommended: reposition zones to non-overlapping areas
      (entrance at gate mouth, exiting at mid-driveway). See Section 1 camera table.

[✅] BUG-S22/S23 REAL FIX: per-zone snapshot files on disk.
      Previous fix (2026-05-19) wrote zone paths all pointing to security_latest.jpg
      — a later camera could overwrite the file content even though the path stored
      in the per-zone input_text was different.
      New fix: security_capture_best_snapshot saves a third snapshot to a
      zone-specific file (security_grounds_front_latest.jpg etc). Per-zone
      input_text stores the zone-specific path. Router reads a file that cannot
      be overwritten by a different zone's camera.
      Zone files: security_perimeter_front/rear_latest.jpg,
      security_grounds_front/rear_latest.jpg, security_inside_garage/main/bedrooms_latest.jpg

[✅] ipcam01 + ipcam03 camera zone configuration documented in Section 1
      with specific per-rule recommendations. Camera changes are physical
      (requires access to Hikvision web UI) and are the permanent fix for BUG-S29.
```

SPRINT 8 — BUG-S21–S27 structural fixes (2026-05-19)
```
[✅] BUG-S21: ipcam05 (rear boundary) firing as VISITOR — RUNG 5 now restricted to
      perim_front only. perim variable split into perim_front + perim_rear in
      security_event_classification. ipcam05 only feeds perim_rear; RUNG 6
      (perimeter_threat) handles rear boundary activity instead. BUG-S28 documented:
      ipcam02 dead — firmware V5.8.13 H13U incompatible with hikvision_next
      Smart Event discovery; perimeter_front = ipcam01 only until firmware fix.

[✅] BUG-S22/S23: Wrong-camera image in visitor/intruder alerts — global
      security_last_motion_image overwritten by any camera, not zone-specific.
      Fix: 7 per-zone input_text helpers added (security_image_perimeter_front etc.).
      security_capture_best_snapshot now writes the zone-appropriate slot in addition
      to the global security_latest.jpg. security_event_router reads zone-matched slot
      based on classifier zone_label attribute; fallback to global if slot empty.

[✅] BUG-S24/S25: Stage 2 "who" logic was a snapshot, not a delta — listed everyone
      currently home/away, not the people who newly arrived/departed.
      Fix: Stage 1 arrival writes input_text.arrival_who_was_home before-snapshot.
      Stage 1 departure writes input_text.departure_who_was_home before-snapshot.
      Stage 2 arrival computes: home_now AND NOT in arrival_who_was_home = new arrivals.
      Stage 2 departure computes: away_now AND WAS in departure_who_was_home = who left.

[✅] BUG-S26: family_arriving fired on intra-home AP roaming (Lounge→Kitchen triggers
      AP location last_changed → family_arriving=ON for 600s). Poisoned RUNG 1 with
      false arrival signals. Fix: family_arriving rewritten to snapshot-delta logic
      (compares current home set vs input_text.who_was_home_snapshot updated every 60s).
      Also: family_departing updated with same approach. Rolling snapshot automation
      presence_snapshot_who_home added to presence_boundary.yaml (1-min time_pattern +
      homeassistant:start trigger).

[✅] BUG-S27: Router visitor branch had no cooldown — fired on every classifier state
      change to visitor during a sustained gate approach (ipcam01 30s debounce cycle
      caused idle→visitor pulses). Fix: 60s cooldown added using last_visitor_event.

[✅] Stage 1 arrival/departure: now pass image: security_image_grounds_front (ipcam03
      driveway) instead of global security_last_motion_image. Same for Stage 2.

[✅] zone_label attribute updated: now returns 'perimeter front' vs 'perimeter rear'
      instead of generic 'perimeter'. Router zone_map updated to match new label strings.
```

SPRINT 7 — Notification spam + false intruder fixes (2026-05-18)
```
[✅] BUG-S18: False CRITICAL INTRUDER — INSIDE when family home at night
      Root cause: RUNG 3 excluded `inside_armed_active`, so cam14 firing after 23:00
      (lounge armed, family in bedrooms) bypassed family_movement and hit RUNG 8.
      NVR cam14 has no AI — headlights through kitchen window trigger cam04+cam14
      simultaneously, producing false critical_intrusion with `home=all`.
      Fix: RUNG 3 removes `not inside_armed_active` — when `anyhome=true`, ALL
      inside/grounds motion → family_movement regardless of arming state.
      RUNG 4 extended to cover `inside_any` for staff (maid legitimately inside).
      RUNG 8 now requires `not anyhome AND not staff`.
      Tradeoff: armed lounge camera while family sleeps no longer escalates to
      critical_intrusion. Accept until AcuSense inside cameras replace NVR.

[✅] BUG-S19: Staff on site spam — cam09 firing continuously with no cooldown
      Root cause: service_person branch in security_event_router had no cooldown.
      Every cam09 debounce cycle (25s) during maid work → separate notification.
      Fix: 10-minute cooldown added using last_visitor_event datetime.
      On fire: sets last_visitor_event. Next service_person skipped until 600s elapsed.

[✅] BUG-S20: Arrival spam — 3-5 "Family arriving home" notifications per arrival
      Root cause: security_event_router fired for each camera trigger during an
      arrival event (idle→arrival transition per camera). Stage1/stage2 already
      handle arrival notifications more accurately.
      Fix: arrival and departure branches in event_router now log-only (no notify).
      Stage1 fires "vehicle entering" on ipcam03_entrance_valid.
      Stage2 confirms who arrived 3.5min later via AP location.
      habiesie_arrival_detected still fired by security_arrival_stage1_vehicle (not router).

[✅] OPT-8.4: cam14/cam15 added to security_trigger_camera priority list at top.
      Fixes trig=none when only inside cameras fire (RUNG 8 critical_intrusion
      notification had no image). Inside cameras are highest priority — if they
      fire, that IS the event of interest.

[✅] FMT-01: reason attribute reformatted — equals → colons, flat string → 3 lines.
      Old: `zones=PG--- gate=open home=some arriving=yes departing=no staff=yes conf=medium trig=camera.ipcam01...`
      New: `zones: PG--- | gate: open | home: some\narriving: yes | departing: no | staff: yes\nconf: medium | cam: ipcam01_street_driveway_up`
      iOS/Android notification renders as 3 separate lines.

[✅] BUG-S88: Rainy, genuinely dark afternoon lit nothing until night_early — every
      daytime weather input was OpenWeatherMap-only. New binary_sensor.security_
      weather_corroborated_dark (PV vs Solcast forecast, SOC-curtailment-guarded) OR'd
      into security_lighting_required/_allowed — DONE 2026-11-18.
```

---

## Section 10: Design Decisions (Locked)

The following MUST NOT change without full review — dashboards and automations in other
domains depend on these exact values.

### 10.1 — Camera entity naming (LOCKED)

```
camera.camXX_location_description
binary_sensor.camXX_location_motiondetection   ← NVR raw
binary_sensor.camXX_location_motion_valid      ← debounced
```

Renaming any camera entity breaks: snapshot references, history entity keys, UI cards,
the trigger camera priority list, and presence boundary automations.

### 10.2 — Core sensor entity IDs (LOCKED)

```
sensor.security_trigger_camera
sensor.security_event_classification
sensor.security_threat_level
sensor.security_threat_score
sensor.security_movement_confidence
input_text.security_event_session
input_text.security_last_path
input_text.security_last_motion_camera
input_text.security_last_motion_image
input_datetime.security_event_start
input_datetime.last_security_event
input_datetime.last_intruder_event
input_datetime.last_visitor_event
input_boolean.security_alert_active
input_boolean.security_system_enabled
```

### 10.3 — Snapshot path convention (LOCKED for UI)

Dashboard cards reference `/local/security_latest.jpg?v=TIMESTAMP` for the global latest.
This MUST remain. Per-camera references use `cam05_front_driveway_TIMESTAMP` image names
(without `security_` prefix). The `security_cam*` prefixed files are unreferenced orphans
and can be cleaned up.

### 10.4 — Notification script interface (LOCKED)

All security notifications go through `script.notify_security_event` with fields:
`severity`, `title`, `message`, `image`, `source`, `gate_control`. Do not bypass this
with direct `notify.*` calls.

`access_controls` field added 2026-10-03 (Access Control, Section 3): list of `gate`,
`gate_close`, `garage`, `garage_close` — adds state-aware Open/Close buttons (phone +
Telegram). `gate_control: true` is now shorthand for `["gate"]`; its old "Reply OPEN to
open gate" Telegram text (never had a handler) was removed.

`camera_override` field added 2026-07-27 (BUG-S71): optional explicit `camera.xxx`
entity_id whose `friendly_name` wins the "Camera:" field outright, above every other
`cam_name` resolution tier including BUG-S70's `reason_cam`. Use for callers that fire on
a fixed, known camera but whose message text never embeds a `cam:` hint (e.g. the plain
gate open/close pings) — without it, `cam_name` falls through to the volatile global
`input_text.security_last_motion_camera` tracker.

### 10.5 — Zone naming (LOCKED)

```
Perimeter  = outside property boundary (cam01 + future cam03)
Grounds    = inside property, outside house (cam04–cam11)
Inside     = inside house (cam14, cam15)
```

### 10.6 — www/ snapshot serving path

`/config/www/` → served as `/local/` in HA. All snapshot paths stored in input_text
entities use the `/local/` prefix. Do not change.

### 10.7 — Warning threshold: 75% (LOCKED 2026-04-15)

`sensor.security_threat_level` warning fires at score ≥ 75 (not 50).
Rationale: analog NVR cameras have no AI classification — dogs, rain, wind produce
frequent low-confidence motion. The 75% floor requires either night + grounds + medium
confidence, or perimeter + grounds + nobody + high confidence. Reducing this threshold
produces notification spam from the analog system.
Do not lower below 75 without confirming AI cameras are in use.

### 10.8 — Event router cooldown: 300s (LOCKED 2026-04-15)

`security_event_router` enforces a 5-minute minimum between warning/elevated notifications
via `input_datetime.last_security_event`. Critical events (score ≥ 80, inside house) bypass
the cooldown to ensure immediate notification.
Visitor/arrival info events are also outside the cooldown.
**Amended 2026-09-20 (BUG-S85):** the 300s window is unchanged for every class except
`grounds_low_confidence` (analog-camera-only, by definition), which now uses **3600s** — one
heads-up an hour, not one per 5 min. `perimeter_front` is additionally skipped for 60s after a
`visitor` push (double-push dedupe).
Architecture preserved for new AI camera integration — cooldown is in the router only,
not in the classification sensors, so new camera triggers flow through unchanged.

### 10.9 (new) — ipcam02 Smart Event incompatibility with hikvision_next

**Camera:** IPCam02-Street-Driveway-Down, model DS-2CD2047G3-LI2UY, firmware V5.8.13 branch B-R-H13U-0  
**Compared to ipcam01:** DS-2CD2087G2H-LI, firmware V5.7.19 branch B-R-G5-0

**Symptom:** hikvision_next only discovers `scenechangedetection` for ipcam02.
`fielddetection`, `linedetection`, `regionentrance`, `regionexiting` are never created
even after full device delete + re-add + HA restart.

**Root cause:** Firmware branch H13U (V5.8.13) presents Smart Events via a different
ISAPI structure than branch G5 (V5.7.19). hikvision_next's ISAPI query finds Smart Events
for the G5 branch but not H13U. All other cameras are G5 firmware; ipcam02 is H13U.

**Troubleshooting attempted (2026-05-11):**
- Smart Event rules configured (Intrusion, Line Crossing, Region Entrance, Region Exiting) ✅
- Notify Surveillance Center ticked on all rules ✅
- Alarm server: 10.10.1.5:8123/api/hikvision — alarm server TEST passes ✅
- Full device delete + HA restart + re-add → still only scenechangedetection discovered ✅
- Admin user "Remote: Notify Surveillance Center" permission ticked → no change ✅
- New user created with Notify Surveillance Center permission → still no events reach HA ✅
- Physical walk-in-front test → zero snapshot files created, zero entity state changes ✅
- Bonjour enabled on ipcam02 → no change ✅

**Conclusion:** Not a permissions or config issue. Firmware branch H13U (V5.8.13) fundamentally
incompatible with this version of hikvision_next. Installer contacted for assistance 2026-05-11.

**Current HA state (updated 2026-05-28):** Camera alive and connected. `scenechangedetection` active — added as OR condition in `ipcam02_street_driveway_down_motion_valid` (2026-05-27). AcuSense sensors (fielddetection/linedetection/regionentrance) still absent. Camera fully restarted, reconfigured with Smart Events, deleted from HA, and re-added 2026-05-28 — still only scenechangedetection discovered by hikvision_next.

**ipcam02 current signal:** Contributes scenechangedetection-based events only (camera tamper/scene-shift signal — not AcuSense person/vehicle AI detection). Unreliable as perimeter sensor; better than zero. `security_perimeter_front_motion` still primarily ipcam01-driven.

**Pending:** Firmware rollback to V5.7.19 G5 branch or replacement camera. No further HA-side config changes until root cause confirmed at hardware/firmware level.

### 10.10 — Pool alarm tiered threat gate (UPDATED 2026-05-10)

`security_pool_alarm_trigger` fires ipcam04's physical alarm output for rear property events.

**Triggers (amended 2026-09-20, BUG-S85):** `ipcam04_pool_bar_motion_valid` and
`ipcam05_back_boundary_motion_valid` **only** (AcuSense). `cam12_back_pond` / `cam09_back_bedroom`
(analog NVR pixel-diff) were removed as triggers — cam12 alone fired the siren 14× on Fri 18-Sep
(rain/fog, nobody home). Also requires `input_boolean.security_alert_notify` ON (muting alerts
mutes the siren).

**Time window:** Arms from 20:00 (`security_night_mode` ON OR `now().hour >= 20`).
Old behaviour was night_mode only (~22:30+) — missed the 20:00–22:30 early-evening window.

**Threat logic (tiered):**
| Threat | Family home | night_mode | Fires? |
|--------|-------------|-----------|--------|
| critical | any | any | ✅ always |
| warning | away | any | ✅ nobody home |
| warning | home | OFF (20:00–22:30) | ✅ early deterrent |
| warning | home | ON (asleep) | ❌ suppressed |

Rationale: critical always justifies waking the house; warning while asleep is likely dogs/wind
on analog NVR (no AI) — alarm would cause unnecessary disturbance.

Also gated by: `security_dogs_out` OFF + `guest_mode` OFF + `security_alert_notify` ON + 5-min cooldown on `last_intruder_event`.

---

*Updated 2026-07-03 (S17c): BUG-S60 — info/warning migrated off notify.send_message*
*  (confirmed live it structurally can't carry data:) onto the same legacy*
*  notify.mobile_app_<device> pattern CRITICAL already used; images now attach for all*
*  three severities. Warning gets distinct sound/channel (iOS time-sensitive,*
*  Android security_warning channel). BUG-S61 — Telegram mirror for CRITICAL was*
*  silently crashing on inline_keyboard (same root cause); switched to native*
*  telegram_bot.send_message. Separately flagged (not fixed, infra): send_photo can't*
*  reach ha.dunners.tech (10.10.1.5:443 connection refused). Section 6 (BUG-S60/61)*
*  updated.*
*Updated 2026-07-03 (S17b): BUG-S57 — RUNG 3 (family_movement) gained a*
*  `not (perim_front and entrance_valid)` guard; concurrent household motion was shadowing*
*  a genuine visitor at the gate and the classifier never reached RUNG 5. BUG-S58 —*
*  BUG-S56's cam_name fix was incomplete for the common per-zone-image case (added*
*  state_attr(cam_entity, 'friendly_name') middle tier). BUG-S59 — notify_security_event*
*  img no longer double-appends "?v=" (was producing a malformed URL that broke inline*
*  image rendering in the push, falling back to a plain link). Section 6 (BUG-S57/58/59)*
*  updated.*
*Updated 2026-07-02 (S17): BUG-S54 — RUNG 5a/5b collapsed, visitor-at-gate always critical*
*  (new binary_sensor.security_gate_loitering, 7s delay_on, gates staff-hours filtering by*
*  movement pattern instead of who's-home); BUG-S55 — Stage1 exit_valid direction check now*
*  also trusts ipcam03_driveway_entrance_valid recency, not just ipcam01, fixing a wrong*
*  "Departure" push on a real arrival; BUG-S56 — notify_security_event cam_name now derived*
*  from the snapshot filename in `image` (matched to camera.<slug> friendly_name) instead of*
*  the unrelated global input_text.security_last_motion_camera. Section 3 (new entity),*
*  Section 6 (BUG-S54/55/56) updated.*
*Audit completed: 2026-04-13*
*Updated 2026-05-28: BUG-S28 — ipcam02 full reconfigure + HA re-add attempted; AcuSense still absent. Section 10.9 + BUG-S28 + camera table updated. scenechangedetection fallback documented.*
*Updated 2026-05-27 (S15): BUG-S47 stale image fix; RUNG 5 three-way split (perimeter_front / visitor / gate_activity);*
*  ipcam03 dog AcuSense misclassification noted; security_logic.yaml + security_automations.yaml modified.*
*Updated 2026-05-26 (S14): BUG-S44 go2rtc replay filter (delay_on cam14/cam15); BUG-S46 RUNG 8 arriving guard;*
*  BUG-S45 partial: ipcam04 alarm deactivate REST command + dogs_out cancel automation;*
*  camera alarm Hikvision app visibility explained (expected behaviour, ISAPI output ≠ motion event).*
*Updated 2026-05-21 (S10): BUG-S36 departure/arrival direction fix (ipcam01 recency in Stage 1 cam_dir);*
*  mutual 120s suppression on Stage 1; RUNG 4 perim removed (perimeter always active); RUNG 5 not-staff*
*  removed; service_person router always silent; departure Stage 2 Unknown suppressed when staff on site;*
*  zone display format human-readable.*  
*Audited by: Claude Code deep audit*  
*Updated 2026-04-15: Sprint 1 bugs resolved (D1/D2/D3/D4/D5 — Issues 4/5/6/12 fixed)*  
*Updated 2026-04-15: Classification audit — warning threshold 75%, 5-min cooldown,*
*  cam04 carport added to movement path, event router fires on to:"on" only.*
*Updated 2026-05-07: cam01/cam10 deprecated; cam05 moved inside garage; ipcam01/02 wired in*  
*Updated 2026-05-08: cam06 removed (uninstalled); all 5 IP cameras wired and renamed to ipcam01–ipcam05*
*  (was mixed camip/ipcam — single-pass rename across 7 config files); perimeter_rear fixed;*
*  elevated branch added to event_router (Root Cause 1); cam07 added to confidence front tier*
*  (Root Cause 2); AcuSense entrance/exit debounce sensors added; visitor logic corrected*
*  (street cameras only — ipcam03 = driveway = inside gate = arrival, not visitor);*
*  cam05 garage moved to grounds_front (garage ≠ living space — was causing false critical_intrusion);*
*  notification spam fixed (event_router sole notifier); critical message now contextual.*
*Updated 2026-05-10: Warning branch in event_router made context-aware — title/message now distinguish*
*  perimeter-only events ("⚠️ Perimeter Activity" / "outside boundary") from grounds events, and*
*  check actual occupancy (nobody_home vs at_night) instead of hardcoded "nobody home" string.*
*  Camera health alert extended to monitor ipcam01–05 availability — IP cameras have no videoloss*
*  sensor so camera entity state is checked instead (unavailable = offline fault).*
*Updated 2026-05-10: security_pool_alarm_trigger tiered threat gate — arms from 20:00. Section 10.9 added.*
*Updated 2026-05-10/11: Sprint 6 complete — see checklist. Key changes: warning branch zone-aware;*
*  camera health trigger-based + ipcam staleness; inside cam arming split (lounge/passage);*
*  all_family_in_bedrooms sensor; security_event_lights toggle; lighting reset night guard;*
*  kids bedtime front-only; NVR confidence tiers + delay_on; capture mode:single; recorder exclusions;*
*  arrival wait_for_trigger; staleness filter 30s; zone_label from trigger cam; substring bug fixed.*
*  ipcam02: DS-2CD2047G3-LI2UY firmware V5.8.13 H13U branch incompatible with hikvision_next Smart Events.*
*  Remote:Notify permission missing on admin user — fix pending; motiondetection fallback TBD.*
*Updated 2026-05-12/14: Perimeter threat rule 3 — nobody gate added. Arrival image 3s delay.*
*  cam_label removed from variables; logbook.log elevated branch updated to use cam.split('.')[-1].*
*  Overview dashboard Firefox crash: html-template-card (load shedding 48 timeslots) + power-flow-card-plus*
*  + pulseCritical infinite CSS animation combined to freeze Firefox render thread. Fixed: animations*
*  changed to 3-cycle (was infinite); html-template-card and power-flow disabled pending investigation.*
*Arrival/exit/visitor flow redesign — see Section 11 (IMPLEMENTED S2/S3 2026-05-17, classifier hardened S7 2026-05-18).*
*Next: Arrival/visitor redesign (Section 11); restore disabled overview cards; ipcam02 installer*

---

## Section 11: Arrival / Exit / Visitor Flow — Presence-First Classifier

> **Status:** ✅ IMPLEMENTED 2026-05-17 (S2 + S3). Core classifier rebuilt. Router wiring complete (S3 2026-05-17). Classifier hardened 2026-05-18 (S7 — RUNG 3/4/8 false-intruder fix).
> **Triggered by:** Repeated false CRITICAL alerts for family arriving home; missed arrivals;
> no departure detection; presence not integrated into threat classification.

### Problem Statement

The current system treats all gate/street activity as a security event first, presence second.
A family member pulling up to their own gate at 19:00 triggers CRITICAL INTRUDER because:
- ipcam01 fires regionentrance (→ confirmed_human = true)
- evening = true, nobody_home = true (family just arrived, not yet home)
- Rule 3: perim + evening + confirmed_human + nobody → CRITICAL

The correct classification should be: gate + AP approaching = ARRIVAL, not INTRUDER.

### Desired Classification Table

| Scenario | Key Signals | Target Classification | Notification |
|---|---|---|---|
| Family arriving | Gate opens + ipcam03 fires + AP connects ≤5min | **Arrival** | 🏠 info, no alert |
| Family departing | Gate opens + family AP disconnecting | **Departure** | 👋 info, no alert |
| Known visitor | Street cam + gate closed + no family AP | **Visitor** | 👤 warning + gate button |
| Delivery/service | Street cam + no AP + daytime | **Visitor** | 👤 info + gate button |
| Intruder grounds | Grounds motion + no AP + no gate + night | **Threat** | 🚨 critical/warning |
| Intruder perimeter | Street cam + no AP + no gate + confirmed_human + nobody_home | **Perimeter Threat** | ⚠️ warning |

### Design Principles

1. **Presence-first:** check `anyone_connected_home` and `group.family_ap_locations` BEFORE
   classifying gate/perimeter events as threats.
2. **Gate = trusted action:** if the family opened the gate (AP within range), treat as
   arrival/departure, not a security event.
3. **Visitor vs intruder:** street cam without gate open = visitor (offer gate control).
   Only escalate if grounds penetration confirmed without gate event.
4. **Departure detection:** gate opens + AP signal weakening/disconnecting = departure;
   useful for presence engine and for not firing arrival false positives on the way out.

### Entities Available for Redesign

```
binary_sensor.anyone_connected_home         ← anyone on home AP
group.family_ap_locations                    ← per-person AP zone (Home/Away/Bedroom Zone/etc)
binary_sensor.main_gate_sensor              ← gate open/closed
binary_sensor.ipcam01_street_driveway_up_*  ← street upper approach
binary_sensor.ipcam02_street_driveway_down_* ← street lower (currently non-functional)
binary_sensor.ipcam03_driveway_entrance_valid ← confirmed inside gate (AI-filtered)
binary_sensor.ipcam03_driveway_exit_valid    ← confirmed departure from gate
sensor.security_threat_level               ← current threat state
input_datetime.last_visitor_event          ← cooldown reference
input_datetime.last_security_event         ← cooldown reference
```

### Known Edge Cases to Resolve in Design

- Family member arrives home while others already home (anyone_connected_home = on throughout)
- Gate opens but nobody enters (opened remotely for a delivery, ipcam03 may not fire)
- Guest/visitor arrives when family is home (gate_sensor + no AP = visitor, not arrival)
- Staff/domestic arrives (low_trust_present flow — should NOT trigger arrival)
- False gate open (sensor bounce, wind) with no camera corroboration
- Multiple back-to-back arrivals within cooldown window
- Departure immediately followed by arrival (school run — out and back within minutes)

### Current Partial Fixes in Place (2026-05-14)

- Threat rule 3: perimeter critical now requires `nobody_home` ← reduces false CRITICALs
- Arrival: `wait_for_trigger` ipcam03 up to 60s after gate ← catches most arrivals
- Visitor: ipcam01/02 + gate closed → visitor notification + gate button
- Visitor staleness filter: 30s ← handles loaded Pi queue delay

### Next Steps

1. Design full state machine in Claude chat (use this section as the brief)
2. Agree on edge case handling
3. Implement in: `security_logic.yaml` (threat level), `security_automations.yaml`
   (visitor/arrival/departure automations), `security_core.yaml` (new sensors if needed)
4. Test with controlled gate open/close scenarios before enabling at night
