# Agent Instructions & UI/UX Specification: Tesla HomeAssistant Dashboards (Tessie-Inspired)

> **Note:** This file (`agents.md`) contains instructions for AI coding agents (and technical contributors) working on this repository. If you are a human looking to install and use this project, see [`README.md`](./README.md) instead.

This document provides a comprehensive, highly technical visual and structural blueprint for replicating the Tessie mobile application interface within Home Assistant. It acts as an explicit guide for frontend layout mapping, card selection, backend entity pairing, and calculation logic, tailored specifically for a programmer to implement.

## Global Design & Architecture Parameters
* **Target Environment:** Home Assistant Lovelace Dashboard
* **Architecture Layout:** 2 Separate Dashboards (`tesla_overview` and `tesla_analytics`).
* **Navigation Paradigm:** Top-row horizontal tabs across the top viewport boundary of each dashboard.
* **Layout Paradigm:** Mobile-first, fluid column scaling (recommended components: `type: grid`, `type: vertical-stack`, `type: horizontal-stack`, custom `mushroom-cards`, and `apexcharts-card`).
* **Metric System Standardization:** All values must be displayed strictly in metric units:
  * **Distance/Odometer:** `km`
  * **Speed / Charge Rate:** `km/h`
  * **Pressure:** `bar`
  * **Temperature:** `°C` (rendered as `°`)
  * **Energy/Capacity:** `kWh`
  * **Electrical Power:** `kW`, `A`, `V`
  * **Currency:** Hungarian Forint (`Ft`)
  * **Superseded:** this metric-only mandate was the *original* spec. The
    project now also supports a live **Unit System** selector
    (`input_select.tesla_unit_system` — Metric / US Imperial / UK) and a
    **Currency** selector (`input_select.tesla_currency` — HUF/EUR/USD/GBP),
    both editable from the Analytics dashboard's Settings tab. See Section
    8 ("Unit System Selector") further down for the full implementation,
    conversion constants, and a documented remaining limitation (the
    Driving/Charging analytics charts). Energy/Power (`kWh`, `kW`, `A`, `V`)
    are unaffected by the unit selector — those stay fixed regardless of
    region, matching real-world EV convention.

---

### 1. Critical Resource: `/entities-list.txt`

**MANDATORY FIRST STEP** for any Tesla-related task:

```bash
# Always start here
cat entities-list.txt
```

This file is the **single source of truth** for:
- All Tesla Fleet entities currently available in this Home Assistant instance (exact `entity_id`s, domains, friendly names).
- All custom **Helpers** (`input_boolean`, `input_number`, `input_text`, `input_datetime`, `counter`, etc.).
- Template / derived sensors created for statistics.
- Grouping and notes (e.g., "Vehicle Stats", "Charging Controls", "Climate Comfort", "Energy Site", "Safety & Security").

**When you add or modify anything Tesla-related**:
1. Read `/entities-list.txt`.
2. Make your change (new template sensor, automation, script, dashboard card, etc.).
3. **Update `/entities-list.txt`** with the new entity/helper + short description + example use case.
4. Commit both changes together.

This keeps future agents (and humans) productive.

---


### 2. Expected Project Layout

```
├── /configuration.yaml          # Current existing configuration in HomeAssistant
├── /packages/
│   └── tesla/                  # Recommended: split Tesla config here
│       ├── sensors.yaml        # template: + sensor: for derived stats
│       ├── helpers.yaml        # input_* helpers (or in separate helpers/ dir)
│       ├── scripts.yaml        # scripts + button entities if used
│       ├── automations.yaml    # Tesla-specific automations
│       └── dashboard.yaml      # (optional) raw dashboard config or include
├── /dashboards/
│   ├── tesla-overview.yaml      # Main Tesla Lovelace dashboard
│   └── tesla-analytics.yaml     # Analytics Tesla Lovelace dashboard
├── /automations/                # (if using split automations)
├── /entities-list.txt           # ← Master inventory (keep it updated)
├── /secrets.yaml.example        # Template for secrets.yaml (git-ignored); copy + fill in real values
├── /README.md                   # Human-facing setup & usage guide
└── /agents.md                   # This file (AI agent / contributor instructions)
```

If your actual layout differs, note it at the top of this file after reading the real structure.

---

### 3. Naming Conventions

#### Tesla Fleet Native Entities
Use whatever the integration creates. Typical patterns (exact IDs in `/entities-list.txt`):

**Vehicle examples**:
- `sensor.<name>_battery_level`
- `sensor.<name>_battery_range`
- `sensor.<name>_charge_rate`
- `switch.<name>_charge`
- `number.<name>_charge_limit`
- `number.<name>_charge_current`
- `climate.<name>_climate`
- `lock.<name>_lock` / `lock.<name>_charge_cable_lock`
- `cover.<name>_charge_port_door` / `cover.<name>_frunk` / `cover.<name>_trunk`
- `binary_sensor.<name>_online` / `binary_sensor.<name>_plugged_in` / `binary_sensor.<name>_user_present`
- `button.<name>_wake` / `button.<name>_flash_lights` / `button.<name>_honk_horn`
- `device_tracker.<name>_location`
- `select.<name>_seat_heater_*` / `select.<name>_steering_wheel_heater`
- `switch.<name>_sentry_mode`
- `update.<name>_update`

**Energy Site examples** (if present):
- `sensor.<site>_solar_power`, `sensor.<site>_grid_power`, `sensor.<site>_battery_power`
- `switch.<site>_storm_watch`, `switch.<site>_allow_charging_from_grid`
- `number.<site>_backup_reserve`
- `select.<site>_operation_mode`

**Wall Connector**:
- `sensor.<wc>_power`, `sensor.<wc>_state`, etc.

#### Custom Helpers & Templates (you create these)
**Prefix consistently**:
- `tesla_` for global / shared, non-Fleet-passthrough custom sensors/helpers/scripts/automations
- `vehicle_` — **reserved** for the Fleet Sensor Alias layer only (see Technical
  Appendix §5). Never use `vehicle_` for anything else, and never let a user
  name their actual vehicle `vehicle` (`input_text.tesla_car_name`).

**Good examples**:
- `sensor.tesla_estimated_range_km` (template)
- `sensor.tesla_time_to_full_charge` (template)
- `sensor.tesla_daily_energy_used` (long_term_stats or utility meter)
- `input_number.tesla_target_charge_limit` (user slider, 50–100%)
- `input_boolean.tesla_enable_scheduled_charging`
- `input_boolean.tesla_precondition_on_departure`
- `binary_sensor.tesla_is_home` (zone or location template)
- `script.tesla_smart_charge`
- `automation.tesla_notify_low_battery`

**Always set**:
- `friendly_name`
- `unit_of_measurement` + `device_class` + `state_class` (for statistics / energy dashboard)
- `icon` ( mdi:car-electric, mdi:battery-*, mdi:ev-station, etc.)

---

### 4. Workflow for Common Tasks

#### A. Adding / Improving Statistics (most frequent)
1. Read `/entities-list.txt` → find source sensors (battery_level, charge_rate, battery_range, etc.).
2. Create **template sensor(s)** (prefer `trigger` templates for efficiency in modern HA).
3. Calculate useful derived values:
   - Remaining range (ideal + rated)
   - Time-to-X% or time-to-full (accounting for charge power curve)
   - Efficiency (mi/kWh or Wh/km) over last trip / session
   - "Healthy charge window" recommendation
   - Battery precondition status
4. Expose useful ones to **Energy Dashboard** if they represent home energy impact.
5. Add nice **gauge / statistic / history-graph** cards.
6. Update `/entities-list.txt`.
7. Update `/README.md` if necessary.

#### B. Adding Controls
- **Never call Tesla services directly from dashboard** if possible — go through helpers + scripts for safety + logging.
- Recommended pattern:
  1. `input_number` or `input_boolean` for user intent.
  2. `script` that validates conditions (online? sufficient battery? user present?) then calls the appropriate entity service:
     - `number.set_value` → charge limit / current
     - `switch.turn_on/off` → charge, sentry_mode
     - `climate.set_temperature` + `climate.turn_on`
     - `button.press` for wake / flash / honk
     - `cover.open_cover` / `close_cover`
  3. Optional confirmation + notification on success/failure.
- Add the control to the Tesla dashboard as **button**, **entity**, or **custom:mushroom** card.

#### C. Automations
- Trigger on meaningful Tesla state changes (`plugged_in`, `charging`, `online` → `not_home`, charge start, etc.).
- Use `state_attr()` liberally for rich vehicle data.
- Common patterns:
  - Auto-start charge when solar surplus high + car at home + below target.
  - Precondition cabin 20–40 min before calendar event or "departure time" input.
  - Notify when charge complete or when battery drops below threshold while away.
  - Disable sentry when arriving home.
  - Wake vehicle only when really needed (expensive in battery).

#### D. Dashboards
- One main "Tesla" dashboard (or tab).
- Sections / conditional cards:
  - **Overview** — big battery gauge + range + status pills (online/plugged/charging/sentry)
  - **Charging** — limit slider (input), current power, time remaining, start/stop buttons
  - **Climate** — target temp, seat heaters (multi-select or separate toggles), defrost, precondition script
  - **Stats & History** — graphs for battery, consumption, charge sessions
  - **Location & Security** — map, last seen, lock controls, sentry toggle
  - **Energy Site** (if present) — solar production, home usage, battery flow, storm watch toggle
- Use **conditional** visibility based on `binary_sensor.*_online` and `binary_sensor.*_user_present`.
- Mobile-first design.

---

### 5. Best Practices & Gotchas

#### Tesla Fleet Specific
- The integration does smart polling. Do **not** create automations that constantly wake the car.
- Newer vehicles (late 2023+) require **command signing** (private key + virtual key in Tesla app). Make sure it's set up.
- Some commands (especially charging & climate) only work when online or recently woken.
- Energy site APIs are generous; vehicle commands have more restrictions.
- Monitor Tesla Developer Dashboard for API credit usage ($10/month personal credit usually sufficient).

#### Home Assistant YAML
- Prefer **packages** or `include_dir_list` for organization.
- Use **modern template syntax** (trigger-based where beneficial).
- Add `unique_id` to template entities and helpers so they survive config reloads / moves.
- Document complex Jinja with comments.
- Test templates in **Developer Tools → Template** before committing.

#### Safety & UX
- Charging and climate control have real-world cost → add guards (e.g. "only if battery > 20%").
- For destructive actions (unlock, open frunk) prefer scripts with confirmation.
- Show clear feedback (persistent notification or dashboard toast via `notify`).
- Respect sleep: many automations should check `binary_sensor.*_online` first.

#### Maintenance
- After Tesla or HA updates, re-validate key entities and automations.
- Keep `/entities-list.txt` in sync — it is the contract between the integration and your custom layer.
- Version control everything (including the generated Lovelace dashboard YAML if you export it).

---

### 6. Quick Reference Commands (for the AI / you)

When working on this project, typical first actions:

```bash
# 1. Understand current state
cat entities-list.txt | head -100

# 2. Find existing Tesla package / templates
grep -r "tesla_" packages/ --include="*.yaml" | head -20

# 3. Check a specific entity state (user will run in HA)
# Developer Tools → States → filter "tesla"

# 4. Test a new template
# Developer Tools → Template
```

---

### 7. References

- Official docs: https://www.home-assistant.io/integrations/tesla_fleet/
- Tesla Fleet API: https://developer.tesla.com/
- Useful community resources: Home Assistant Tesla threads, TeslaMate (for comparison), Teslamate → HA export patterns.

---

**Remember**: This project succeeds when the custom layer feels magical but stays simple and well-documented. Start every Tesla task by consulting `/entities-list.txt`.

---

### 8. Replicating the Tessie App Experience (Major Initiative)

The user wants a **beautiful, Tessie-like interface** inside Home Assistant for "Tesla" (Tesla Model X).

#### Philosophy
- One main **Tesla** dashboard with multiple **Views** (tabs) instead of many separate dashboards.
- Each major Tessie screen becomes a View: Overview, Battery, Climate, Tires, Costs & Analytics.
- Heavy use of **Mushroom cards**, `custom:button-card`, `statistics-graph`, and `custom:apexcharts-card` for modern look. Most charts type should be Bar chart. It there are SUM amounts, those shouldn't be displayed together with other data, those should be displayed just as numbers next to or under/above the chart.
- All quick actions go through **scripts** (safer + logged).

## Dashboard 1: Tesla Overview
**Dashboard ID:** `tesla_overview`  
**Navigation Layout:** Top navigation bar featuring 6 distinct tabs (tabs function as views).

### Tab 1: Dashboard (Main Hub View)
Acts as the central cockpit displaying real-time vehicle status and high-frequency operational controls.

#### 1. Header Navigation & Status Row
* **Visual Layout:** Single horizontal row spanning the top window width (`horizontal-stack`).
* **Left Element:** Text title pulling from the vehicle name entity (`sensor.tesla_vehicle_name`, e.g., "Tesla") paired with a tiny down chevron indicator representing a dropdown entity switcher. Immediately next to it, a clickable Notification Bell icon.
* **Right Element:** Battery layout cluster containing a horizontal battery outline filled proportionally to the state of charge (dynamic green/yellow/red fill), text showing exact battery state remaining range (e.g., **164 km**), and an overlaying green lightning plug glyph if connected to a charging cable.

#### 2. Charging Status Card (Conditional Visibility)
* **Logic:** Wrap this entire block inside a Lovelace `conditional` card. Only display when the binary sensor state for charging is active (`true`).
* **Visual Style:** High contrast, bright blue background or light glowing border accent.
* **Row 1 Text:** "Charging >" (Left-aligned) | Time Remaining String (Right-aligned, formatted exactly as: `4h 14m remaining > 13:16`).
* **Row 2 Text:** Detailed electrical metrics string separated by a bold mid-dot (`•`):  
  `[Current Amperage]/[Max Limit Amperage] A • [Voltage] V • [Power Output] kW • [Range Speed] km/hr`  
  *(Example Output: `5/16 A • 230 V • 3 kW • 14 km/hr`)*

#### 3. Quick Action Row
* **Visual Layout:** A single horizontal row (`horizontal-stack`) of exactly 6 uniform, minimalist square button tiles.
* **Icons & Service Calls Mapping:**
  * **Button 1 (Lock/Unlock):** Padlock icon (Dynamic state change: open/closed). Maps to `lock.toggle` on `lock.tesla_doors`.
  * **Button 2 (Climate):** Fan/HVAC blades icon. Maps to `climate.toggle` on `climate.tesla_hvac`.
  * **Button 3 (Frunk):** Front-open vehicle profile silhouette icon. Triggers service to unlatch the front trunk mechanism.
  * **Button 4 (Trunk):** Rear-open vehicle profile silhouette icon. Triggers service to unlatch the rear trunk tailgate.
  * **Button 5 (Flash):** Flashlight / Highbeam signal lines icon. Triggers vehicle exterior light flash service.
  * **Button 6 (More):** Triple horizontal dots (`...`) icon. Opens a frontend sidebar panel or browser-mod popup for secondary actions.

#### 4. Location Strip Card
* **Visual Layout:** Slim, rounded full-width banner card positioned directly below the quick actions.
* **Contents:** A blue navigation map arrow icon paired with the current geolocated street-level address string variable text (e.g., "123 Main St"). Clicking this card executes a URL redirection to Google Maps using real-time coordinates.

#### 5. Information Overview Grid
* **Visual Layout:** A balanced 2-column square card matrix layout (`type: grid`, `columns: 2`). Each tile displays an identity icon in the top corner, a large primary center title, and secondary state helper strings below.

| Card Name | Left Side (Main Text Readout) | Right Side (Icon / Context Label) |
| :--- | :--- | :--- |
| **Climate** | `29°` | Fan/HVAC Status / Clock Icon |
| **Battery** | `189 km` | Battery Fill Capacity Gauge Icon |
| **Schedule** | `09:25` | Steering Wheel + Departure Clock Icon |
| **Tires** | `Optimal` | Green Checkmark Verification Badge Icon |
| **Drives** | Time context: `20 minutes ago` | Map Navigation Path Arrow Symbol |
| **Charges** | Time context: `14 hours ago` | Lightning Bolt Cable Connector Symbol |
| **Idles** | Time context: `17 minutes ago` | Parking Monogram "P" Shield Icon |
| **Activity** | Operational State: `Charging` | Continuous Timeline Activity Loop Icon |
| **Automation**| State Toggle Status: `Off` | Magic Wand Execution Toggle Icon |
| **Profiler** | State Toggle Status: `Off` | Speedometer Performance Tracking Icon |

#### 6. Vehicle Specifications Footer
* **Visual Layout:** Centered, low-contrast small font Markdown text card aligned at the screen base.
* **Left Column Parameters:** Model Name (`Tesla Model X`), VIN Number (`5YJ12345678901234`), License Plate ID (`XXYY-123`).
* **Right Column Parameters:** Active OS Firmware version (`2026.14.6`), True Lifetime Odometer reading (`201,205 km`), Error Alert counter text (`13 recent alerts`).

---

### Tab 2: Controls
Dedicated interaction pane containing deeper hardware control parameters using standard switch and slider entities.
* **Window Venting Matrix:** Dual button stack configuration (`Vent Windows` / `Close Windows`).
* **Sentry Mode Switch:** High-visibility toggle switch bound straight to `switch.tesla_sentry_mode`.
* **Media Playback Controls:** Graphic display of current song title string, interactive volume horizontal slider, and playback track selection buttons.
* **Valet Mode & Speed Limit Constraints:** Secure toggle and numeric text entry sliders for clamping maximum allowable vehicle velocity.

---

### Tab 3: Climate
Replicates the comprehensive climate control loop, environmental metrics, and top-down cabin heating zones.

#### 1. Environmental Readings Header
* **Visual Layout:** Wide title block element. Left text title reads: "Climate" | Right text displays outdoor ambient tracking sensor levels (e.g., `23°`) flanked by a corresponding weather state badge (e.g., sun/cloud icon).
* **Hero Numeric Readout:** Center-aligned prominent heavy text block displaying interior cabin temperature: `INTERIOR 29°`.

#### 2. Spatial Seat Heating Matrix Map
* **Visual Layout:** Custom visual layout mimicking the overhead seating blueprint of a 6-seat cabin configuration.
* **Seating Elements:** 6 distinct seat buttons. Each button features an explicit seat outline graphic with three integrated vertical wavy heating paths overlayed.
* **State Logic Behavior:** Tapping an individual seat shifts its state cyclical value through 4 steps: `0 (Off/Greyed Lines)` -> `1 (Low/1 Red Line)` -> `2 (Medium/2 Red Lines)` -> `3 (High/3 Red Lines)`.
* **Steering Wheel Heat:** A separate standalone steering wheel icon centered at the top of the map grid to directly toggle steering wheel rim thermal execution status.

#### 3. Core Temperature Setpoint Adjuster
* **Visual Layout:** Large centered horizontal linear stepper block between the cabin layout and auxiliary buttons.
* **Elements:** Left arrow button (`<`), center heavy numerical temperature setpoint indicator text (`22.0°`), and right arrow button (`>`). Pressing arrows triggers a service call to shift target climate entities up or down by `0.5°C` increments.

#### 4. Auxiliary Climate Action Grid
* **Visual Layout:** 2-row, 3-column structural button array. Active states must illuminate the card background with a distinct accent color.
  * **Dog Mode:** Paw Icon (Holds cabin cooling while parked, displaying an explanatory safety note on the center screen).
  * **Camp Mode:** Tent Icon (Maintains continuous power routing and climate control while vehicle is parked).
  * **Bio Defense:** Biohazard Safety Icon (Forces max positive pressure HEPA filtration loop).
  * **Climate Switch:** Simple Fan Icon (Master HVAC state toggle).
  * **Defrost Switch:** Windshield grid lines icon (Triggers max front/rear glass defogging heaters).
  * **Cabin Protection:** Shield icon with internal thermal lines (Toggles automated background anti-overheat safety thresholds).

---

### Tab 4: Battery
Monitors deep state indicators, capacity buffers, and current limit configurations.

#### 1. Primary Battery Gauge Element
* **Visual Layout:** Large wide landscape card housing a single thick horizontal bar tracking present capacity (e.g., `46%`).

#### 2. High-Density Telemetry Table
* **Visual Layout:** Balanced 2-column key-value lookup display.

| Parameter Name | Target Mapping Sensor / String Structure |
| :--- | :--- |
| **LEVEL** | `46%` |
| **RANGE** | `189 km (164 km)` *(Official rated range, with a wheel-size-adjusted calculated range in brackets — see "Wheel Size Selector" in the Technical Appendix)* |
| **DRAIN** | `0.00%` |
| **ENERGY** | `44.90 / 100.00 kWh` |
| **TEMPERATURE** | `33.0 - 36.5°C` *(Tracks absolute cell variance minimum to maximum temperature peaks)* |
| **AMPERAGE** | `7.9 A` |
| **VOLTAGE** | `363.6 V` |
| **ENERGY USED** | `63,329.10 kWh` *(Lifetime absolute pack throughput integration calculation)* |

#### 3. Charge Limit Interactive Configurator
* **Header Label String:** `"CHARGE LIMIT 247 KM • 60%"`
* **UI Input Element:** Interlocking slider control element mapping straight onto the system's target limit configuration value helper (`input_number` helper configuration bounded between 50% and 100%).

#### 4. Action Base Row
* **Visual Layout:** 2-column wide horizontal button pairing split across the baseline row.
* **Left Button:** Context-aware lightning bolt icon command text. Displays `Stop charging` if an active connection is drawing load, else switches dynamically to `Start charging`.
* **Right Button:** Eject lock symbol icon command text labeled `Unlock port`.

---

### Tab 5: Tires
Displays real-time rolling pressure monitoring system values alongside historic line logs.

#### 1. Target Value Header Notice
* **Visual Layout:** Minimal thin notification banner layout reading: `💡 Recommended cold pressure (22" wheels): 2.9 bar` — wheel size and pressure are both user-configurable on the Settings tab (see "Wheel Size Selector" in the Technical Appendix); `2.9 bar` / `22"` are just the shipped defaults.

#### 2. Real-Time Wheel Matrix Layout
* **Visual Layout:** 2x2 grid card arrangement corresponding to physical wheelbase coordinates.
* **Card Details:** Green checkmark badge icon representing a healthy safety flag status alongside the exact location identity and numerical pressure sensor readouts:
  * **FRONT LEFT:** `3.02 bar` | **FRONT RIGHT:** `3.02 bar`
  * **REAR LEFT:** `3.00 bar` | **REAR RIGHT:** `3.02 bar`

#### 3. Multi-Band Historical Graph Component
* **Component Framework Suggestion:** `type: custom:apexcharts-card` plotting continuous rolling multi-week timeline records.
* **Y-Axis Background Zones (Horizontal Color Striping):**
  * **Zone 1 (Critical High):** Values `> 3.5 bar` -> Red fill overlay area labeled explicitly: `>3.5 BAR • UNSAFE`.
  * **Zone 2 (Warning Elevated):** Values `3.1 bar to 3.5 bar` -> Muted yellow/light-olive fill area labeled: `&gt;3.1 BAR • HARSHER RIDE & WEAR`.
  * **Zone 3 (Target Zone):** Values `2.5 bar to 3.1 bar` -> Solid deep-green translucent area overlay labeled: `OPTIMAL`.
  * **Zone 4 (Warning Low):** Values `1.9 bar to 2.5 bar` -> Orange tint warning block overlay labeled: `<2.5 BAR • REDUCED HANDLING & EFFICIENCY`.
  * **Zone 5 (Critical Low):** Values `< 1.9 bar` -> Red fill area block overlay labeled: `<1.9 BAR • UNSAFE`.
* **Data Series Line:** Plot actual wheel pressure data points as a continuous smooth trend line flowing across the time axis within the optimal green band coordinates.

---

### Tab 6: Cost Projections
Calculates financial predictions based on energy ingestion telemetry.

* **Visual Layout:** 3 stacked structural summary rows (Monthly, Annual, 5 Years). Each row holds 3 columns segmenting resource expenditures across three distinct energy destination streams.

| Temporal Scope Horizon | Home Network Ingestion Cost | Supercharger Network Cost | Other Networks Cost |
| :--- | :--- | :--- | :--- |
| **MONTHLY** | `Ft41,583` | `Ft0` | `Ft0` |
| **ANNUAL** | `Ft498,996` | `Ft0` | `Ft0` |
| **5 YEARS** | `Ft2,494,980` | `Ft0` | `Ft0` |

---
---

## Dashboard 2: Tesla Analytics
**Dashboard ID:** `tesla_analytics`  
**Navigation Layout:** Top navigation bar containing 2 tabs (`History` and `Analytics`).

### Tab 1: History (Unified Lifecycle Stream Logs)
Acts as a unified scrolling timeline database ledger. All lifecycle events (Drives, Charges, and Idles) are combined chronologically under bold, uppercase daily header blocks.

#### 1. Unified Timeline Stream Elements Layout
* **Drive Entry Row Pattern:** Displays a standard map pointer icon. Left column features active time bounds (`07:14 – 07:56`) and named route tracking text endpoints (`Home ➔ Work`). Center column displays transit distance metrics (`23.4 km`) and elapsed duration (`42 min`). Right column lists absolute battery capacity delta drop parameters in parentheses (`82% ➔ 71% (-11%)`) and average consumption efficiency rates (`176 Wh/km`).
* **Charge Entry Row Pattern:** Displays a lightning bolt wire connection symbol icon. Left column features active plug-in time bounds (`22:15 – 06:30`) and assigned location classification labels (`Home (123 Main St)`). Center column displays total bulk energy pushed into cells (`34.50 kWh`) and total connection duration (`8h 15m`). Right column lists state capacity percentage jumps (`46% ➔ 90% (+44%)`) and final calculated session billing costs in Hungarian Forints (`Ft2,070`).
* **Idle / Standby Entry Row Pattern:** Displays a parking "P" monogram or sleep "Zzz" icon. Left column features stationary time boundaries (`07:56 – 16:45`) and geolocated location descriptions (`Work (456 Office Ave)`). Center column tracks total stationary duration (`8h 49m`) and active standby profile flags (`Sentry Active` or `Asleep`). Right column captures battery tracking shifts (`71% ➔ 69% (-2%)`) and absolute lost electrical capacity (`1.50 kWh lost`).

#### 2. Sub-View: Individual Drive Detail Panel
* **Logic:** Triggered as a modal popup via a `browser-mod` configuration call when a user taps any drive log row from the timeline stream.
* **Header Row:** Features an explicit back navigation chevron (`< Back to History`), centered main route titles, and the calendar execution date stamp.
* **Integrated Interactive Map Component:** Embedded Home Assistant native `map` panel pulling structural database coordinate array points from `device_tracker` historical recorders. Renders a solid blue layout path vector line tracking route history, anchoring a green origin node dot and a red cross-line destination pin symbol.
* **Trip Metrics Summary Grid Matrix:** A 4-column by 2-row high-density key-value grid component directly tracking static segment attributes.

| Metric Box | Primary Main Text String | Metric Box | Primary Main Text String |
| :--- | :--- | :--- | :--- |
| **Distance** | `23.40 km` | **Energy Used** | `4.12 kWh` |
| **Duration** | `42m 12s` | **Avg Efficiency** | `176 Wh/km` |
| **Avg Speed** | `33.2 km/h` | **Battery Start/End**| `82.0% / 71.0%` |
| **Max Speed** | `92.0 km/h` | **Odometer Span** | `201,205 ➔ 201,228 km` |

* **Telemetry Profile Chart:** `custom:apexcharts-card` combining dual coordinate parameters over a shared duration horizontal X-axis. Y-axis Left Scale draws a solid blue trend line charting vehicle speed tracking levels (`km/h`). Y-axis Right Scale charts topographic terrain altitude variation using a shaded light grey fill area graph (`meters`).

---

### Tab 2: Analytics (Deep Metrics Sub-Panel Options)
Aggregates dynamic tracking profiles. All charts below respond dynamically to the active **Temporal Range Selector Bar** (`7 Days`, `30 Days` [Default Active], `1 Year`, `All Time`).

#### 1. Cumulative KPI Summary Component Row
A 4-column horizontal card grid matrix directly highlighting macroscopic system utilization variables based on selected category views.
* **Drives Profile view:** `Total Distance: 1,426 km` | `Total Duration: 28h 45m` | `Total Energy Spent: 263.8 kWh` | `Avg Efficiency: 185 Wh/km`
* **Charges Profile view:** `Total Grid Energy: 412.6 kWh` | `Total Cost Spent: Ft24,756` | `Est ICE Cost Baseline: Ft68,420` | `Net Savings Realized: Ft43,664`
* **Idles Profile view:** `Total Stationary Time: 512h 24m` | `Total Phantom Energy Loss: 34.2 kWh` | `Avg Standby Parasitic Speed: 66.7 Wh/h` | `Sentry Mode Uptime: 112h 10m`
* **Activity Profile view:** `Total Evaluation Window: 720h 00m` | `Moving Transit Time: 38h 12m` | `Active Charging Time: 42h 18m` | `Standby/Sleep Inactive Time: 639h 30m`

#### 2. Advanced Diagnostic Visualization Stack
A vertical sequence of advanced graphical monitoring panels using `apexcharts-card` to render charts organized by analysis module.

##### Module A: Driving Analytics Graphics
* **Chart A (Financial Comparison & Net Energy Savings):** Stacked or side-by-side vertical bar column groups. Series 1 columns show hypothetical baseline combustion fuel costs (dark grey/crimson bars) derived from system comparison settings. Series 2 columns show actual EV charging costs (bright blue bars) calculated from location rate profiles. A bright green line graph is overlayed to track cumulative net savings (`Ft`).
* **Chart B (Efficiency vs Speed Optimization Curve):** Horizontal X-axis splits logging velocities into 10 km/h speed buckets (spanning from 0 to 140 km/h). Vertical Y-axis tracks consumption indicators in `Wh/km`. Renders individual raw data scatter points alongside a smooth polynomial regression line, tracking the vehicle's optimal efficiency speed bands.
* **Chart C (Volumetric Driving Activity Matrix):** Heatmap panel tracking vehicle utilization patterns. Y-axis displays day name rows (`Mon` to `Sun`); X-axis charts 24 hourly horizontal block bins. Color intensity transitions from light neutral tints to dense primary blue to highlight peak driving times during the week.
* **Chart D (Speed Distribution Profile Histogram):** Area Curve Chart. X-axis logs velocity bins in 10 km/h increments; Y-axis measures the exact percentage allocation share of total running duration. Displays a smooth bell-shaped area curve highlighting the vehicle's historical split between stop-and-go urban transit and high-speed highway cruising.

##### Module B: Charging Analytics Graphics
* **Chart E (Charge Location & Type Distribution):** Clear circular donut chart tracking share allocation segments. Home charging is represented by a deep blue segment, Superchargers by a vibrant red segment, and work/other networks by a light grey/green segment. Legend formatting: `Home • 321.8 kWh (78%)`.
* **Chart F (Energy Added vs Financial Expenditure):** Dual-axis chart. Horizontal X-axis tracks temporal date blocks. Vertical Y-axis Left Scale measures total bulk energy delivered via vertical columns (`kWh`). Y-axis Right Scale uses a dark grey or green step-line graph to plot financial transaction tracking metrics (`Ft`).
* **Chart G (Charging Power Performance Curve):** Horizontal X-axis tracks battery state of charge increments from 0% to 100%; vertical Y-axis monitors continuous instantaneous power delivery metrics in `kW`. Plots data points alongside an automated running-average trendline to visualize thermal throttling characteristics.
* **Chart H (Monthly Charging Source Efficiency Matrix):** Stacked Column Chart. Horizontal X-axis indexes successive calendar months (`Jan` to `Dec`); vertical Y-axis tracks absolute monthly volumetric energy values in `kWh`. Each month's single column bar is divided into color-coded stacked segments mapping energy source contribution types over time.

##### Module C: Idles & Standby Drain Graphics
* **Chart I (Stationary State Allocation):** Donut chart breakdown tracking total parked vehicle states. Core tracking segments include: Deep Sleep (shaded forest green), Awake/Idle (shaded ochre yellow), and Sentry Mode active tracking (shaded crimson red). Legend matches state tags to raw duration and percentage breakdowns: `Sentry Mode • 112.2 h (21.9%)`.
* **Chart J (Standby Drain Rate vs Ambient Temperature):** Scatterplot layout chart. Horizontal X-axis tracks outside ambient temperature values (°C); vertical Y-axis monitors the continuous parasitic background power drain velocity in `Wh/h`. Plots data points alongside a central regression line.
* **Chart K (Historical Daily Phantom Drain Accumulation):** Stacked Column Chart. Horizontal X-axis indexes daily date blocks; vertical Y-axis tracks cumulative lost energy per day in `kWh`. Individual column bars are split into color-coded stacked blocks indicating the underlying cause of energy loss: Sentry Mode overhead draw (red), system awake/polling overhead (yellow), and baseline chemical leakage (green).

##### Module D: Macro Activity Tracking Graphics
* **Chart L (Macro Vehicle State Allocation):** Donut chart tracking overall vehicle utilization. Splits the total timeline into 4 core lifecycle segments: Driving (bright blue), Charging (electric cyan), Idling/Awake (ochre yellow), and Sleeping (soft muted green). Legend shows state tags alongside absolute hours and precise percentages: `Sleeping • 525.6 h (73.0%)`.
* **Chart M (Hourly State Profiles Over Weekdays):** A 7-row by 24-column heatmap matrix tracking vehicle state profiles. The Y-axis indexes the days of the week (`Mon` to `Sun`) and the X-axis indexes 24 hourly blocks (`00:00` to `23:00`). Grid intersections change color to represent the dominant operational state during that specific hour: blue blocks for driving commutes, cyan for scheduled charging window execution, and muted green/grey for deep sleep cycles.
* **Chart N (Daily Cross-Section State Composition):** Stacked Column Chart. Horizontal X-axis tracks rolling daily dates; vertical Y-axis is fixed to a 24-hour limit scale. Every daily column bar is scaled to fill the full 24-hour vertical layout. Bars are divided into stacked color blocks showing that day's state breakdown: Driving (blue), Charging (cyan), Idling (yellow), and Sleeping (green).
* **Chart O (Historic State of Charge Envelope):** Linear chronological time chart tracking long-term battery usage cycles. A single continuous blue trend line plots the battery state of charge from 0% to 100%, capturing sudden vertical charging spikes alongside slow, gradual drainage lines from driving or standby drain.

---
---

## Global System Settings Specification
This section maps the structural interface forms required to handle backend financial equations, regional timezones, variable multi-tariff utility schedules, and internal comparative profiling parameters.

### 1. Electric Costs Configuration Panel
* **UI Layout:** A clean vertical menu configuration tracking standard electrical source types.
* **Saved Locations Row Block:** Left card text info reads: *"Charging at home, work and more. Add a saved location to define rates and track costs."* Right side contains a primary execution selector button labeled: `Manage saved locations`.
* **Supercharging Status Handlers:** Block text reads: *"Supercharging. Tessie automatically syncs Supercharging costs with your Tesla account."* Accompanied by two horizontal action buttons: `Select` and `Resync`.
* **Fallback Universal Rate Row:** Label text reads: *"Default. Set a default rate when no other rate is found."* Features an interactive numeric entry box showing the fallback parameter rate value (e.g., `Ft60.00 / kWh`), mapping entries back to a central global utility entity helper: `input_number.tesla_default_electricity_cost`.

### 2. Location-Specific Rate & Schedule Customizer (Edit "Home" Location)
* **UI Layout:** Configuration form card interface containing two sub-navigation tabs labeled **Settings** and **Costs** (with **Costs** active by default). This form handles flat rates, per-minute structures, and dynamic time-of-use schedule rules.
* **Per kWh Input:** Numeric tracking box field matching flat-rate energy delivery pricing structures. Default initial state value text: `60.0`.
* **Per minute Input:** Data text block targeting infrastructure segments that calculate billing dynamically based on exact connection uptime windows. Default state: `0.00`.
* **Per session Input:** Standard base-fee access calculation tracking set baseline connection service fees. Default state: `0.00`.
* **Rate Schedules Manager:** Contains an action button tagged `[Add]` designed to initialize new custom multi-tariff rules or calendar date ranges. Below it, a timezone selection dropdown row is pinned to the target region profile identifier string: `Europe/Budapest`.
* **Schedule Rule Visual Block Card 1 (Peak / Standard Baseline Track):**
  * Display Rate Value Info Header: `Ft60.00 / kWh`
  * Active Runtime Time Constraints Block: `00:00 – 00:00` (Represents full 24-hour continuous rolling coverage loop).
  * Weekly Active Days Target Matrix: List mapping explicit daily tracking variables (`Mon Tue Wed Thu Fri Sat Sun`).
  * Active Yearly Target Track Windows: Complete multi-month seasonal execution wrapper profile (`Jan – Dec`).
* **Schedule Rule Visual Block Card 2 (Solar / Off-Peak Custom Track Optimization):**
  * Display Rate Value Info Header: `Ft0.00 / kWh` (Represents free solar overproduction or special off-peak windows).
  * Active Runtime Time Constraints Block: Midday track execution tracking hours `10:00 – 14:00`.
  * Weekly Active Days Target Matrix: List mapping active daily tracking variables (`Mon Tue Wed Thu Fri Sat Sun`).
  * Active Yearly Target Track Windows: Summer/Solar season profile bounds tracking tracker elements (`May – Sep`).
* **Footer Action Controls Row:**
  * **Update Charging History Button:** Secondary outlined action item button that loops backward across long-term stored historical records, reapplying current pricing rule modifications retroactively.
  * **Save Button:** High-visibility primary blue accent call-to-action button to commit configuration modifications into persistent memory storage files.

### 3. Fuel Comparison Profiler
* **UI Layout:** A dedicated vertical variable configuration card designed to manage parameters for generating side-by-side cost comparisons with internal combustion engine (ICE) vehicles.
* **Header Text Summary Box:** Text reads: *"Fuel costs. Instantly compare your driving and charging costs to any gas vehicle"*
* **Efficiency Type Selector:** Dropdown options box toggle element configured to default metric tracking style target value: `L/100km`.
* **Fuel Consumption Rate Input:** Precision double floating-point numeric entry field to establish the target baseline efficiency parameter. Initial default value: `6.50`. Maps straight onto backend helper configuration entity (`input_number.comparison_ice_efficiency`).
* **Cost Per Litre Price Input:** Integer input configuration tracking field to match dynamic fuel pricing structures. Initial value parameter text mapping entry state: `595.00`. Maps straight onto tracking entity variable identifier asset (`input_number.comparison_fuel_price_per_liter`).

---
---

## Technical Appendix for Programmer Implementation

### 1. Database Recording Requirements
Ensure the Home Assistant database recorder configuration (`configuration.yaml`) does not purge historical state tracking data for these critical telemetry assets for at least 365 days:
* Geolocation coordinate array structures (`device_tracker.tesla_location`)
* Exact odometer tracking steps (`sensor.tesla_odometer`)
* Absolute lifetime energy integration meters (`sensor.tesla_total_energy_used`)
* Standby state configuration flags (`sensor.tesla_sentry_mode_status`, `sensor.tesla_operational_state`)
* Ambient and interior cabin temperature values (`sensor.tesla_outside_temp`, `sensor.tesla_inside_temp`)

### 2. Core Operational & Financial Comparison Formulas
Deploy these explicit mathematical calculations within automated template sensors (`templates.yaml`) to drive the analytics dashboard metrics:

$$\text{Equivalent Gas Cost (Ft)} = \left( \frac{\text{Total Distance Driven in km}}{100} \right) \times \text{ICE Efficiency (L/100km)} \times \text{Cost per Litre (Ft/L)}$$

$$\text{Net Financial Savings (Ft)} = \text{Equivalent Gas Cost} - \text{Calculated EV Charging Cost}$$

$$\text{Instantaneous Drain Rate (Wh/h)} = \frac{\text{Energy Ingested or Lost in Watt-Hours}}{\text{Exact Elapsed Duration in Decimal Hours}}$$

$$\text{Vehicle Fleet Utilization Rate (\%)} = \left( \frac{\text{Total Driving Hours} + \text{Total Active Charging Hours}}{\text{Total Elapsed Window Timeline Hours}} \right) \times 100$$

### 3. ApexCharts Base Component Template Code Snippet
To maintain layout and visual consistency across all analytics charts, use this base layout configuration block inside your custom dashboard cards definitions:

type: custom:apexcharts-card
graph_span: 30d
header:
  show: true
  show_states: true
  colorize_states: true
apex_config:
  chart:
    height: 280
    foreColor: '#7F7F7F'
    toolbar:
      show: false
  stroke:
    curve: smooth
    width: 2
  grid:
    borderColor: '#2D2D2D'
    strokeDashArray: 4

### 4. Entity Prefix Naming & Renaming (`scripts/rename_tesla_prefix.py`)

**Why there is no YAML "global variable" for the `tesla_` prefix:** Plain YAML
has no string-interpolation feature — there's no way to define a value once
and splice it into the middle of another string (e.g. `${prefix}_odometer`).
YAML anchors (`&x` / `*x`) only substitute a whole scalar/mapping/list, not a
fragment of text inside a string. Home Assistant also does not evaluate Jinja
templates in `unique_id:`, `name:` (as a YAML key), or automation `id:`
fields — those are static and read once at config load. So the `tesla_`
prefix used across `configuration.yaml`, `packages/tesla/*.yaml`,
`dashboards/*.yaml`, and `entities-list.txt` cannot be centralized in the
YAML itself; it's a plain text convention.

**Naming convention this repo relies on:** machine identifiers always use
lowercase `tesla_...` (`unique_id: tesla_driving_time_today_raw_v1`,
`sensor.tesla_odometer`, automation `id:` fields, utility_meter/input_number
keys), while human-readable text uses capitalized `Tesla ...` (friendly
`name:` strings, markdown, comments, brand references like "Tesla Fleet
integration"). Any tooling that mass-renames the prefix must respect this
distinction to avoid corrupting prose.

**The rename tool:** `scripts/rename_tesla_prefix.py` performs a scoped
find/replace across the known project files, matching only the lowercase
`tesla_` token pattern by default (word-boundary anchored), with an opt-in
`--include-labels` flag to also rewrite the capitalized `Tesla` word in
friendly names. It's dry-run by default (prints a unified diff, changes
nothing) and only writes changes with `--apply`, after backing up originals
to `.backups/rename_tesla_prefix_<timestamp>/`. See the script's module
docstring and `README.md`'s Maintenance section for usage.

**Home Assistant side-effects of an entity_id/unique_id rename** (relevant
when advising a user who wants to run this after already collecting weeks of
history — see README FAQ for the user-facing version):
* The Recorder's `states` table history is keyed by `entity_id`. Renaming an
  entity means Home Assistant treats it as a **new** entity — old history
  rows are **not deleted** (they remain in the DB until the normal purge
  retention period), but they stay attached to the old, now-orphaned
  `entity_id` and won't show up in the new entity's history/graphs.
* Long-term statistics (`statistics` / `statistics_short_term` tables, used
  by Statistics Graph cards, the Energy dashboard, and any `apexcharts-card`
  `statistics:` series) are also keyed by `entity_id`/`statistic_id`. These
  do **not** migrate — the renamed entity starts with an empty statistics
  history.
* `utility_meter` helpers (daily/weekly/monthly accumulators like
  `tesla_daily_drive_energy`) store their current-cycle running total as
  their own entity state, restored via Recorder on restart. If you rename the
  utility_meter entity itself, its accumulated cycle value resets to 0 (it's
  effectively a new entity). If you only rename its `source:` entity, the
  meter loses its data source until you update `source:` to match.
* YAML-defined `input_number` helpers (e.g.
  `input_number.tesla_drive_energy_consumed_total_kwh`, the lifetime real-
  energy accumulator) restore their last value via Recorder's restore-state
  cache, keyed by `entity_id`. Renaming it means the new entity starts fresh
  at its configured `initial:` value — the previously accumulated total is
  orphaned unless manually copied over.
* Old (now-unreferenced) entities remain in the Entity Registry showing
  `unavailable`. Clean them up with the existing
  `scripts/cleanup_legacy_entities.py` (set `LEGACY_PREFIX` to the old
  prefix, or pass `--prefix` on the CLI) after confirming the new prefix is
  working.

**Recommended safe rename procedure:** before running with `--apply`, note
down the current value of any lifetime accumulators you care about (chiefly
`input_number.tesla_drive_energy_consumed_total_kwh` — Developer Tools →
States) so you can manually restore them via
`input_number.set_value` on the newly-named entity right after restarting HA,
if continuity matters more than a fresh start.

**Known failure mode: entities get stuck with a `_2` suffix after a bulk
delete + reapply-config cycle.** If a user deletes Tesla entities (via the
HA UI, or by running `cleanup_legacy_entities.py` against only a subset of
domains) and then reapplies/reloads the current YAML *without* also
clearing every matching entity first, some *new* template
sensors/utility_meters can end up registered as e.g.
`sensor.tesla_daily_electric_cost_2` instead of the plain
`sensor.tesla_daily_electric_cost`. This happens because, at the moment HA
assigns the entity_id, the plain name was still occupied by an old
orphaned registry entry (from a previous naming iteration or a partial
cleanup) — and once HA picks the `_2` suffix, it is **permanent**; deleting
the old blocker afterward does **not** retroactively rename the `_2`
entity back to the plain name, even after a full restart. Symptom: the
current dashboard/template YAML references the plain entity_id (e.g.
`sensor.tesla_daily_electric_cost`), Home Assistant actually created
`sensor.tesla_daily_electric_cost_2`, and `apexcharts-card` reports
`Entity not available` for the plain name — even after a genuine full
restart (Settings → System → Restart), because the plain entity_id simply
doesn't exist anywhere.

**Diagnosis:** Settings → Devices & Services → Entities → search the bare
name without a domain prefix (e.g. "daily_electric_cost") — if two rows
show up (one with a `_2` suffix), this is the cause.

**Preferred fix (surgical, no restart, no side effects):**
`scripts/fix_duplicate_entities.py` scans the entity registry + live states
via the WebSocket API, finds every `_2`/`_3`/... duplicate whose plain base
entity_id also exists, checks which one is actually live (has a real state)
vs. orphaned (state `unavailable`/`unknown`/missing), deletes the orphan,
and renames the live `_2` entity back to the clean plain slug — all in one
run, no HA restart required, and it never touches anything that isn't part
of an actual detected collision (utility_meter cycle totals, input_number
lifetime accumulators, and every other entity are left completely alone).
Ambiguous groups (e.g. both entities look live, or both look dead) are
skipped and printed for manual review rather than guessed at.
```bash
python3 scripts/fix_duplicate_entities.py --url https://your-homeassistant-url --token YOUR_TOKEN --prefix tesla_ --dry-run
# review the output, then:
python3 scripts/fix_duplicate_entities.py --url https://your-homeassistant-url --token YOUR_TOKEN --prefix tesla_
```
This is the recommended approach when many sensors are affected at once
(e.g. after several `unique_id` version bumps accumulate) — it avoids doing
each one by hand in the UI, and avoids the wider blast radius of the bulk
wipe below. **First real-world use:** confirmed 17 template sensors with
version-bumped `unique_id`s (`_v2` through `_v6`) had accumulated stale
`_2` orphans this way across several rounds of edits to
`tesla_daily_electric_cost`, `tesla_monthly_fuel_cost`,
`tesla_efficiency_kwh_per_km`, and others — this script was written
specifically to fix that batch in one pass instead of ~17 manual
delete+rename operations in the UI.

**Refinement — "orphanless" leftovers:** the first version of this script
only matched a `_2` as a duplicate if the plain-named entity *still existed*
in the registry (a true pair). In practice, if the orphan was already
deleted by hand (or by a partial cleanup pass) before the `_2` sibling was
ever renamed back, nothing blocks the plain slug anymore — but the old
logic reported "no duplicate entity_id groups found" and left the `_2`
entity stuck (this happened for real with `tesla_monthly_fuel_cost_2`).
The script now also detects this orphanless case and proposes a plain
rename with no delete step, but only when the target slug is confirmed
completely free — absent from both the entity registry and live states —
so it won't touch an entity that legitimately ends in a digit as part of
its real name.

**Manual fix (single entity, no script needed):** delete the **orphaned
plain-named entity** (the one with state `unavailable`/no live data — NOT
the `_2` one, which is the live entity with real values) from the registry
(Settings → Entities → click it → gear/Settings tab → Delete), then either
restart HA (it will recreate the plain entity_id fresh, since nothing is
squatting on it anymore) or just rename the `_2` entity directly to the
plain slug (Settings → Entities → click the `_2` entity → pencil icon next
to its entity ID → remove the `_2` → Update) for an instant fix with no
restart. (Deleting the `_2` entity instead, by mistake, does **not** fix
anything — the orphan would still occupy the plain slug, and the next
reload would just recreate a fresh `_2` duplicate again.)

**Bulk/"start clean" alternative (more destructive, rarely needed now that
`fix_duplicate_entities.py` exists):** `scripts/cleanup_legacy_entities.py`
accepts `--prefix` and `--domains` overrides so it isn't limited to the
hardcoded `LEGACY_PREFIX` constant or the sensor/binary_sensor default:
```bash
python3 scripts/cleanup_legacy_entities.py --url https://your-ha-url --token YOUR_TOKEN \
  --prefix tesla --domains sensor,binary_sensor,script,automation --dry-run
```
Deliberately omit `input_number`/`input_boolean`/`input_text`/
`input_datetime`/`input_select` from `--domains` for this use case — those
hold user-configured values (rates, tire pressure, smart-charge window,
car name, lifetime accumulator) that would reset to their YAML `initial:`
if wiped and would need to be re-entered manually. After the delete step,
a full HA restart re-creates every sensor/script/automation fresh from
YAML with correct, unsuffixed entity_ids.

### 5. Fleet Sensor Alias Layer (`vehicle_*` prefix) — vehicle-name-agnostic design

**What it is:** `configuration.yaml` defines ~29 template entities named
`sensor.vehicle_*` / `binary_sensor.vehicle_*` (e.g. `sensor.vehicle_odometer`,
`sensor.vehicle_battery_level`, `binary_sensor.vehicle_status`). These are
pure pass-through aliases — each one reads `input_text.tesla_car_name` and
dynamically looks up `sensor.<car>_odometer`, `sensor.<car>_battery_level`,
etc. from the *real* Tesla Fleet integration entity for whatever the user's
vehicle is actually named. All dashboards (`dashboards/*.yaml`) and
automations (`packages/tesla/automations.yaml`) that need a raw Fleet
attribute (odometer, battery level/range, charge rate/power/voltage/current,
charging state, inside/outside temp, shift state, speed, time to full charge,
tyre pressures + warnings, charge cable) read the `vehicle_*` alias, **never**
the literal `sensor.tesla_*` Fleet entity directly. This is what lets a user
rename their car (`input_text.tesla_car_name`) to anything — `tesla`, `x`,
`0`, `42`, `my_model_y` — without touching a single dashboard/automation file.

**Why the prefix is `vehicle_` and not `tesla_`:** this project originally
named the alias layer `sensor.tesla_*` (matching the repo's own default
`tesla_` convention). That broke the day a user's actual vehicle device was
also named "tesla" — the alias `sensor.tesla_odometer` ended up dynamically
constructing and reading `sensor.tesla_odometer` (itself), a self-reference
that gets stuck permanently on `unknown`/`unavailable`. `vehicle_` was chosen
as a fixed, structurally-separate namespace precisely so the alias's own
entity_id can never collide with the entity_id it dynamically builds from
`input_text.tesla_car_name` — **unless the user names their car exactly
`vehicle`**, which is the one remaining reserved word. A guard automation,
`tesla_reserved_car_name_guard` in `packages/tesla/automations.yaml`, fires a
`persistent_notification` if `input_text.tesla_car_name` is ever set to
`vehicle`, so this edge case fails loudly instead of silently.

**Rules for future agents when touching this layer:**
* Never let the alias layer's own fixed prefix equal a value the alias reads
  from user input. If you ever rename the alias namespace again (e.g. away
  from `vehicle_`), update `tesla_reserved_car_name_guard`'s condition to
  match the new reserved word, and update the README (Step 5) and
  `entities-list.txt` header note accordingly — all three must stay in sync.
* When adding a new raw Fleet attribute to the dashboards, add a matching
  `sensor.vehicle_*`/`binary_sensor.vehicle_*` alias in `configuration.yaml`
  first, reference the alias everywhere (not the literal `tesla_*` Fleet
  entity), and document the new alias in `entities-list.txt` under the
  "vehicle_ prefix" note near the top of that file.
* Downstream custom/derived sensors that are NOT raw Fleet pass-throughs
  (e.g. `sensor.tesla_daily_distance`, `sensor.tesla_efficiency_kwh_km`,
  `binary_sensor.tesla_driving_active`) correctly keep the `tesla_` prefix —
  only the raw alias layer uses `vehicle_`. Don't rename those.
* This is documented for end-users in `README.md` under "Step 5 — Check your
  entities" (section: *"Your vehicle's name/prefix can be anything"*) and in
  `entities-list.txt`'s header comment. Keep those three docs (`agents.md`,
  `README.md`, `entities-list.txt`) consistent whenever this layer changes —
  update all of them together, in the same commit, per the standard workflow
  in Section 1 of this file.

### 6. Writable Fleet Control Aliases (`vehicle_*` select/number domains)

**What it is:** the read-only `sensor.vehicle_*` / `binary_sensor.vehicle_*`
pattern above (Section 5) doesn't work for dashboard *controls* that need to
both display AND set a value — e.g. the Battery tab's Charge Limit slider
(`custom:mushroom-number-card`) or the Climate tab's steering wheel heater
button (`custom:button-card`). Those stock/HACS Lovelace cards can't
template their `entity:` key with Jinja/JS (unlike a button-card's `label:`,
which can), so a hardcoded `number.tesla_charge_limit` breaks the moment the
vehicle isn't literally named "tesla" — defeating the whole point of the
alias layer.

**The fix:** `configuration.yaml` also defines a small number of **writable**
template entities under `template: - select:` / `template: - number:` (not
just `- sensor:` / `- binary_sensor:`), currently:
* `number.vehicle_charge_limit` → forwards to `number.<car>_charge_limit`
* `number.vehicle_charge_current` → forwards to `number.<car>_charge_current`
* `select.vehicle_steering_wheel_heater` → forwards to `select.<car>_steering_wheel_heater`

Each one templates `state:` (and `min`/`max`/`step`/`options` where relevant)
for reads exactly like the sensor aliases, but additionally defines a
`set_value:` (for `number:`) or `select_option:` (for `select:`) action block
that re-dispatches the write to the real dynamic entity, e.g.:
```yaml
set_value:
  - action: number.set_value
    target:
      entity_id: >
        {% set car = states('input_text.tesla_car_name') %}
        number.{{ car }}_charge_limit
    data:
      value: "{{ value }}"
```
Dashboards then point `entity:` at the alias (`number.vehicle_charge_limit`),
which is safe to hardcode since it's a fixed, rename-proof name — same as the
read-only aliases.

**When to use this vs. the Section 5 pattern:** only add a writable
select/number alias when a *stock or HACS card* needs a static `entity:` for
a control (not just a label/state readout). If a `custom:button-card`'s
`label:`/`tap_action:` can already read the dynamic entity via
`states['domain.' + car + '_suffix']` (as most action buttons in this project
do, calling a `script.tesla_*` which itself resolves the car name), you don't
need a new alias — only the card's own `entity:` binding (used for the
default more-info popup / built-in color state) might still point at a
placeholder, which is a much lower-severity, cosmetic-only gap.

**Known remaining gap:** `media-control` (the Media Player card) and similar
stock cards with many templated attributes (play state, volume, track) don't
have a writable alias yet — building a full `template: media_player:` proxy
is significantly more complex (many attributes/services to forward) and was
deemed out of scope during the last audit pass. Its `entity:` still hardcodes
`media_player.tesla_media_player` with a `⚠️ update if car is renamed`
comment. Ask the user before investing in a full media_player template proxy.

### 7. Smart Charging Automation (anti-flapping off-peak window)

**What it is:** `input_boolean.tesla_enable_smart_charging` used to be a dead
toggle (no automation consumed it). It now drives two real automations in
`packages/tesla/automations.yaml`:
* `tesla_smart_charge_start` — starts charging once per day, either exactly
  at `input_datetime.tesla_smart_charge_window_start`, or immediately if the
  cable gets plugged in while already inside the window. Conditions: smart
  charging enabled, cable plugged in, not already charging, battery below
  `input_number.tesla_target_charge_limit`, and current time inside the
  configured window (overnight wrap, e.g. 23:00→06:00, handled via explicit
  `strptime`/time comparison — not just string comparison).
* `tesla_smart_charge_stop` — fires once per day at
  `input_datetime.tesla_smart_charge_window_end`; if still charging (target
  not reached in time), stops it so the rest isn't paid at peak rate.

**Anti-flapping design (explicit user requirement):** both automations use a
fixed daily `time` trigger — no polling loop, no `state`-trigger on battery
level, no repeated re-evaluation. That means **at most one start action and
one stop action per day**, satisfying the requirement that charging must not
switch on/off frequently (bad for the contactor/relay hardware). The vehicle
plugging in mid-window is the only second trigger on the start side, and it's
still gated by "not already charging" so it can't fire twice.

**Defense in depth:** before calling `script.tesla_charge_start`, the start
automation also pushes `input_number.tesla_target_charge_limit` into the
vehicle's real `number.<car>_charge_limit` via `number.set_value`. This means
the car's own onboard BMS — not this automation — is what actually caps
charging at the target %; the automation doesn't need to poll and manually
stop charging when the target is reached. `tesla_smart_charge_stop` only
exists to handle the case where the window closes *before* the target is hit.

**Full power:** the start automation also sets `number.<car>_charge_current`
to the highest current the car accepts (that entity's `max` attribute,
usually 16 A), capped at `input_number.tesla_home_charger_max_amps` (the
circuit limit, never below 5 A), before starting. Without this, a lower
current left over from Full auto following the sun, or set by hand, would
slow down the off-peak window. It only writes when the current differs.

**New helpers:** `input_datetime.tesla_smart_charge_window_start` (default
23:00:00) and `input_datetime.tesla_smart_charge_window_end` (default
06:00:00), both time-only (no date component). Exposed on the Analytics
dashboard's Settings tab (🌙 Smart Charging section) alongside the enable
toggle and target charge limit slider, so users configure this entirely via
UI — no Developer Tools needed. Deliberately new dedicated helpers rather
than parsing the existing free-text Saved Location Rate schedule strings
(e.g. `input_text.tesla_rate_home_hours`), which use human-typed en-dash
ranges too fragile to parse reliably for automation triggers.

**Full auto exception (Section 22):** while
`input_boolean.tesla_full_auto_charging` is on, both window automations have
a `not` condition and do nothing; the planner-driven `tesla_auto_charge_*`
automations take over. Those are not once-per-day: they keep at least 30
minutes between their own starts/stops, commit to a whole charging block,
and change the amps at most every 5 minutes by 2 A or more. Same goal: no
rapid on/off toggling. (Before Section 22 the gate was "Tariff D mode", for
the old threshold automations described in Section 21.)

### 8. Unit System Selector (`input_select.tesla_unit_system`)

**What it is:** a Settings-tab dropdown (Analytics → Settings → 📏 Unit
System) with three presets, not a plain Metric/Imperial toggle — because
real-world "Imperial" usage is inconsistent (US drivers use mi + °F + psi
together; UK/Ireland drivers commonly use mi + mph but *keep* °C and bar).
This mirrors the options on a real Tesla's own touchscreen, which lets you
set distance/speed, temperature, and pressure independently:
* `"Metric (km, °C, bar)"` (default)
* `"US Imperial (mi, °F, psi)"`
* `"UK (mi, °C, bar)"`

Four label-only sensors derive from it (`sensor.tesla_unit_distance`,
`_speed`, `_pressure`, `_temperature`) — these only hold the unit *string*;
they don't do any math. Energy/power/current (kWh/kW/A/V) are **not**
affected by this selector at all — that's universal across all EVs
regardless of region, so there was nothing to convert.

**Critical scope limitation — the underlying entities are NEVER
converted, only dashboard display is:** every `unit_of_measurement: "km"`
/ `"km/h"` / `"bar"` / `"°C"` you see on `sensor.vehicle_*` template
entities in `configuration.yaml` (Section 5's alias layer) is a permanent,
hardcoded static value — it does **not** read `input_select.tesla_unit_system`
and never will. This is intentional, not an oversight: these sensors have
`device_class`/`state_class` set for Home Assistant's Long-Term Statistics
(Energy dashboard, `statistics-graph` cards, history). Dynamically
templating a stats-tracked sensor's `unit_of_measurement` at runtime
triggers HA's "unit of measurement changed" repair/migration warnings and
can disrupt recorded statistics. So: **Developer Tools → States**, native
Logbook/History entries, and any plain `history-graph`/`statistics-graph`
card added outside the two custom dashboards will always show km/bar/°C,
regardless of the unit selector. Only the specific dashboard cards listed
below actually convert for display — everywhere else in Home Assistant,
these entities are metric-only by design. This distinction is documented
for the end user directly in the Settings tab's Unit System card text.

**Why this couldn't reuse the currency-selector pattern:** the currency
selector (`input_select.tesla_currency` + `sensor.tesla_currency_symbol`)
does **no math** — it only swaps a displayed symbol, because the user is
expected to type their electricity/fuel rates directly in their chosen
currency. Units are fundamentally different: the Tesla Fleet integration's
native sensors always report km/bar/°C, so switching to mi/psi/°F requires
actually multiplying the stored value, not just relabeling it. Conversion
constants used everywhere below: `km → mi` = `×0.621371` (same factor for
km/h → mph), `bar → psi` = `×14.5038`, `°C → °F` = `×9/5 + 32`.

**Correction (confirmed the hard way) — `unit_of_measurement:` can NEVER
actually be a live template, even for the currency symbol.** The paragraph
above was written assuming `sensor.tesla_currency_symbol`'s value could be
templated straight into other sensors' `unit_of_measurement:` (e.g.
`tesla_daily_electric_cost`), and for a while 10 cost/fuel sensors in this
file did exactly that:
```yaml
unit_of_measurement: >
  {{ states('sensor.tesla_currency_symbol') }}
```
This is **silently broken** — confirmed directly against HA core source
(`homeassistant/components/template/sensor.py`): `unit_of_measurement` is
declared as `vol.Optional(CONF_UNIT_OF_MEASUREMENT): cv.string` (plain
string validator), never `cv.template`, unlike `state`/`icon`/`name`/
`availability` which all use `cv.template`. HA reads the raw YAML text
as-is and never renders it — no error, no warning, it just becomes the
literal string `"{{ states('sensor.tesla_currency_symbol') }}"` as the
entity's unit, which is exactly what a user saw appended after every
number on the Analytics dashboard's cost cards. This is a hard platform
limitation, not a mistake in the template syntax — it applies identically
whether the sensor is state-based or trigger-based (same schema either
way), so there is no template-sensor-level workaround.

**Fix applied:** all 10 affected sensors (`tesla_daily_electric_cost`,
`tesla_monthly_electric_cost`, `tesla_weekly_electric_cost`,
`tesla_annual_electric_cost`, `tesla_5year_electric_cost`,
`tesla_fuel_cost_per_km`, `tesla_daily_fuel_cost_equivalent`,
`tesla_monthly_fuel_cost`, `tesla_weekly_fuel_cost_equivalent`,
`tesla_electric_cost_per_km`) now hardcode `unit_of_measurement: "Ft"` (or
`"Ft/km"` for the two per-km ones) matching the currently-selected HUF
currency — the user explicitly chose this over removing the unit label
entirely. **If you change `input_select.tesla_currency` away from HUF,
these 10 static strings must be manually updated to match**, plus the
newer `"Ft"` sensors from Sections 21 and 24 (e.g.
`tesla_projected_monthly_electric_cost` / `_fuel_cost`) (there is no
way to make this automatic without a custom component that rewrites the
entity registry's unit on every currency change — out of scope for this
project). The underlying cost *values* are unaffected by this limitation:
they already correctly use `input_number.tesla_default_electricity_cost`
etc., which the user enters directly in their chosen currency — only the
unit *label text* next to the number is static.

**General rule going forward:** never write `unit_of_measurement: >` with
a Jinja template in this file again — grep for
`unit_of_measurement:\s*>` followed by a line containing `{{` before
committing any new template sensor, since HA gives no error/warning when
this mistake is made; it just silently produces the exact literal-text bug
described above.

**Where the conversion math actually lives:** inline in each individual
dashboard card, reading `input_select.tesla_unit_system` directly — via JS
(`states['input_select.tesla_unit_system']?.state` in `custom:button-card`
labels), Jinja (`states('input_select.tesla_unit_system')` in `markdown`
cards), or `transform:` (which has `hass` access, in `apexcharts-card`
series) — **not** through a shared conversion sensor. This is deliberately
duplicated rather than centralized, because a single generic "converted
value" sensor can't exist per quantity (there's no way to template a
generic input parameter into a HA template sensor); every displayed number
needed its own small inline conversion, matching whatever card type reads
it. Converted so far: the Overview dashboard's header battery/range readout,
Charging Status row 2, Info Grid Climate/Battery cards, footer odometer,
Battery tab RANGE row, Climate tab interior/outdoor temp + target-temp
stepper (display only — the actual `climate.set_temperature` step logic in
`script.tesla_climate_temp_up/down` stays hardcoded to 0.5°C internally,
since that's what the vehicle's API expects; only the *readout* converts),
and the Tires tab (image pressure overlay + the combined pressure card,
Section 28).
Also converted: the Analytics dashboard's History tab Today/This
Week/This Month distance figures.

**Known, documented limitation (flagged to the user, not silently
skipped):** the Analytics dashboard's **Driving** and **Charging** tabs
(14 `apexcharts-card` blocks pulling long-term statistics) still always
plot in km / km/h / Wh-per-km regardless of this selector. Converting those
properly would need per-series `transform:` conversion **and** duplicating
each chart's static `yaxis` min/max + axis title (which apexcharts-card
can't template on its own). That was judged too large/risky to do untested
across 14 charts in one pass; tackle it as a following, focused task if the
user wants it. Two patterns exist: a `type: conditional` pair per unit
(static bounds in each card), or the Tires-tab pattern (Section 28): nest
the chart in a `custom:button-card` custom field so `[[[ ]]]` templates set
`transform:`, axis bounds and annotations, with `force_recreate: true`.

**Recommended tire pressure is now user-configurable, not hardcoded:** the
Tires tab's "Recommended cold pressure" banner used to hardcode `2.9 bar`
(`42 psi`) as a guess. Tesla's Fleet API does **not** expose a
manufacturer-recommended pressure — only each wheel's live reading — and
the correct value depends on wheel size (varies per vehicle/wheel combo,
printed on the driver's door placard), so it can't be derived from any
sensor. Fixed via `input_number.tesla_recommended_tire_pressure` (always
stored in bar; converted to psi for display via the same unit-system logic
as everywhere else), editable on the Analytics Settings tab ("🛞
Recommended Cold Tire Pressure"). Default 2.9 bar preserved as a
placeholder until the user enters their actual placard value.

### 9. Wheel Size Selector (`input_select.tesla_wheel_size`) & Wheel-Adjusted Range

**What it is:** a Settings-tab dropdown (Analytics → Settings → 🛞 Wheels &
Recommended Cold Tire Pressure) with options `18"`/`19"`/`20"`/`21"`/`22"`,
default `22"`. It exists to drive two other values automatically via the
`tesla_wheel_size_auto_adjust` automation (`packages/tesla/automations.yaml`),
triggered on `input_select.tesla_wheel_size` state change:

1. `input_number.tesla_recommended_tire_pressure` — set via a per-size
   lookup dict in the automation (`2.9` bar for 18"/19"/20"/22", `3.1` bar
   for 21").
2. `input_number.tesla_wheel_range_adjustment_pct` (new helper, 0–25%,
   default 14) — set via a second per-size lookup dict (`0` for 18",
   `3`/`6`/`10`/`14` for 19"/20"/21"/22").

**Both are only starting estimates, not pulled from any Tesla API** —
Tesla doesn't expose either value per wheel size via Fleet API. The
pressure defaults are commonly-cited Tesla community placard values; the
range-adjustment defaults are rough community-sourced estimates of how
much larger/heavier wheels increase rolling resistance and reduce
real-world range below the vehicle's official rated range. Both sliders
remain fully editable after the auto-set fires, so users can tune them to
their actual placard/observed values — this mirrors the same
"auto-default + user-override" pattern as the tire pressure helper itself
(never silently claim false precision for a value the Fleet API can't
supply).

**Wheel-adjusted range display, consistent everywhere:** every place in
`dashboards/tesla-overview.yaml` that shows the vehicle's range now
displays `{official} ({calculated}) {unit}` — official = raw
`sensor.vehicle_battery_range` (rated range as reported by Tesla), and
calculated = official × `(1 - tesla_wheel_range_adjustment_pct / 100)`.
Updated in 4 places for consistency: the Dashboard tab's header battery
badge, the Info Overview Grid's Battery tile, the Controls tab's hero
status card, and the dedicated Battery tab RANGE row. The Battery tab
RANGE row previously showed the vehicle's separate "ideal" range concept
(`sensor.vehicle_ideal_battery_range`) in brackets instead — that's been
replaced by the wheel-adjusted calculation per user request, since "ideal
range" isn't wheel-size-aware and was a less actionable number for this
purpose. (`sensor.vehicle_ideal_battery_range` itself is untouched and
still defined, just no longer read by this specific card.)

**Superseded wording (Section 24):** the brackets were unexplained, so the
display is now `{official} {unit} (≈{calculated} real)` in compact spots
and "≈{calculated} {unit} real-world" as a second line where there's room.
Same two numbers, same formula; only the wording changed.

### 10a. Tesla Fleet Token Refresh Script (`scripts/refresh_tesla_token.sh`)

**Root cause diagnosed:** the `tesla_windows_close` script (`packages/tesla/scripts.yaml`)
bypasses the built-in `cover.close_cover` service due to a known Tesla Fleet
integration bug (sends `lat=0, lon=0`, rejected by Tesla's API as "too far
from vehicle") and instead calls `rest_command.tesla_window_close_gps`
directly against the Tesla Fleet Cloud API, using a **static** OAuth token
stored in `secrets.yaml` (`tesla_fleet_token`). This is fundamentally
different from the official `tesla_fleet` integration's own token, which
auto-refreshes internally forever — the copy in `secrets.yaml` does not, and
expires roughly every ~8 hours (not "restart-triggered" — a user initially
suspected an HA restart caused it to stop working, but it was simply
coincidental timing; the token had already gone stale by the time of the
next window-close attempt after a restart happened to occur).

**Why it can't be fetched remotely:** the refreshed/live token lives only in
Home Assistant's own on-disk `.storage/core.config_entries` file, under the
`tesla_fleet` integration's config entry (`data.token.access_token`). This
file/value is **not** exposed through any Home Assistant REST/WebSocket API
(by design, for security) — so none of this project's existing Python
maintenance scripts (which all talk to HA over HTTP from the user's separate
dev machine) can retrieve it. It can only be read by something running
directly on the HA host itself, e.g. the "Terminal & SSH" add-on's shell.

**The fix:** `scripts/refresh_tesla_token.sh` — a bash script meant to be
copied onto the HA host (via Samba/File Editor add-on, or `scp`) and run
there, not from the dev machine. It parses `.storage/core.config_entries`
(via `python3` if available, falling back to `jq`) to find the `tesla_fleet`
domain entry's live `access_token`, then writes it into `secrets.yaml`.
Follows this project's established script conventions: dry-run by default
(masked token preview only, nothing written), `--apply` to actually write,
automatic timestamped backup of `secrets.yaml` before any edit, `--show` to
print the full unmasked token only when explicitly requested (avoids
leaving a full OAuth token sitting in shell scrollback/history otherwise),
and an optional `--restart` to also call `ha core restart` if the Supervisor
CLI is present in that shell. Documented in `README.md`'s Maintenance
section with full usage steps. Unit-verified against a synthetic
`core.config_entries` fixture (dry-run masks correctly, `--apply` backs up
and rewrites the existing `tesla_fleet_token:` line correctly, `--show`
prints the full token) before being handed to the user.

**If the user tires of periodic manual token refreshes:** the documented
fallback is switching `tesla_windows_close` back to the built-in
`cover.close_cover` service — no token needed at all, at the cost of
possibly hitting the known lat/lon=0 "too far from vehicle" bug again
depending on the installed Tesla Fleet integration version. Not done by
default since the GPS workaround was deliberately built to route around
that exact bug; only switch back if explicitly requested.

**Diagnosed real-world failure that turned out to be unrelated:** after
this script/automation existed, the user reported "Close Windows" doing
nothing with an empty log — initially suspected to still be the token. Root
cause was actually a **different** failure mode of the same REST workaround:
`rest_command` only logs when the HTTP status itself is `>=400` (the 401
token case); Tesla's Fleet API can return a plain HTTP 200/408 while still
rejecting the command inside the JSON response body (confirmed via a real
408 response: `{"response": None, "error": "vehicle unavailable: ...", ...}`
— car was asleep). This produced identical "nothing happens" symptoms with
zero HA-level errors, easily confused with a stale-token issue. Fixed by
adding `response_variable: tesla_window_close_response` to the
`rest_command` action in `tesla_windows_close` and a conditional
`persistent_notification` that only fires when `status != 200` or
`content.response.result` isn't truthy — surfacing the real rejection
reason instead of silent failure, without spamming a notification on every
successful call.

> **Superseded by Section 20:** the 6-hourly automation +
> "restart HA when notified" design below left `secrets.yaml` stale for
> hours and couldn't be fixed by a restart. The automation now runs hourly
> and calls `script.tesla_refresh_fleet_token`, which forces an integration
> token refresh, copies the token, and runs `script.reload` (no restart).
> The paragraphs below are kept as history.

**Automated periodic refresh (`tesla_refresh_fleet_token` automation):**
rather than relying on the user to notice a 401 and run the script by hand,
`packages/tesla/automations.yaml` defines a `time_pattern` trigger
(`hours: "/6"`, HA's closest equivalent to cron) that calls
`shell_command.refresh_tesla_token` (`configuration.yaml`), which runs
`bash /config/scripts/refresh_tesla_token.sh --apply`. Key realization that
simplified this vs. the original design: `shell_command` executes *inside
the Home Assistant Core container itself*, not on some separate host — and
that container mounts the exact same `/config` directory the SSH/Terminal
add-on's shell sees. This means the earlier assumption that this script
could only be run manually via SSH was incomplete; it works identically
from an automation with zero extra setup, since both execution contexts
share the same filesystem. Deliberately does **not** call `ha core restart`
automatically on this schedule (unlike the script's own optional
`--restart` flag for manual runs) — an unattended restart every few hours
regardless of whether the token even changed would be needlessly disruptive
to anyone actively using dashboards at that moment. Instead, the automation
only notifies once when the token actually changed (by checking the shell
command's `returncode` for failure, and grepping its `stdout` for the
literal string `"Updated tesla_fleet_token"` for the success/changed case),
leaving the actual restart timing up to the user.

**Made `refresh_tesla_token.sh` idempotent to support this schedule:**
originally the script unconditionally rewrote `secrets.yaml` and printed
"Updated tesla_fleet_token" on every `--apply` run, even when the fetched
token was byte-identical to what was already stored (which is the common
case, since it now runs every 6h while the token lasts ~8h — most runs see
no change). Added an early comparison against the current
`tesla_fleet_token:` value in `secrets.yaml`; if unchanged, the script exits
immediately with "Token unchanged" and makes **no backup file and no edit**.
This was required both to avoid accumulating a `secrets.yaml.bak-<timestamp>`
file every 6 hours forever, and so the automation's "notify only on real
change" logic (grepping for the literal "Updated" string) actually means
something. Verified via a synthetic fixture: first `--apply` run updates and
backs up; an immediate second run with the same token reports "unchanged"
and creates zero additional backups.

**Automatic backup pruning added (`--keep-backups N`, default 2):** the
idempotency fix above stops *new* pileup on unchanged-token runs, but every
run where the token genuinely *does* change (~every 8h in practice, since
the token's lifetime is shorter than the 6h polling interval) still created
one more `secrets.yaml.bak-<timestamp>` file forever — a user's File Editor
screenshot showed a real pile of a dozen+ of these. Added a
`ls -1t secrets.yaml.bak-* | tail -n +$((KEEP_BACKUPS+1))` + `rm -f` step
immediately after each successful token update, keeping only the
`--keep-backups` most recent (default 2, matching the user's stated
preference); `--keep-backups 0` skips creating a backup at all for that run.
This also retroactively cleans up any backlog that had already accumulated
before this feature existed, the very next time the token changes. Argument
is validated as a non-negative integer up front (`ERROR: --keep-backups must
be a non-negative integer...`) rather than letting a bad value blow up later
inside the numeric comparison.

**Bug found and fixed while testing the pruning change (pre-existing, not
introduced by it):** the idempotency check
(`CURRENT_TOKEN="$(grep '^tesla_fleet_token:' "$SECRETS_FILE" | sed ...)"`)
silently killed the entire script with **no error message** whenever
`secrets.yaml` had no `tesla_fleet_token:` line yet — e.g. a genuine
first-ever run on a fresh install. Under `set -eo pipefail`, `grep` finding
no match exits 1, `pipefail` propagates that exit code through the pipe into
`sed`, and since the pipeline's result is being assigned to a variable as a
standalone statement (not inside an `if`/`while` condition, where `set -e`
is suspended), the non-zero status terminates the script right there. This
had gone unnoticed because every prior test/production run happened to
start from a `secrets.yaml` that already had a `tesla_fleet_token:` line
(steady state) — a synthetic first-run fixture (`secrets.yaml` with no such
line, used to validate the new pruning logic end-to-end) is what surfaced
it. Fixed with a trailing `|| true` on that assignment, so a genuinely empty
match correctly falls through to an empty `CURRENT_TOKEN` (and thus proceeds
to write the token normally) instead of aborting. Re-verified the full
first-run → apply → re-run-unchanged → token-changes-again → `--keep-backups
0`/`--keep-backups N` matrix against a synthetic fixture after the fix.

### 10. Never Commit Real Personal/Private Information

**Rule:** Never hardcode a real Home Assistant URL, Long-Lived Access
Token, physical address, VIN, license plate, phone number, email, or any
other personally-identifying value into any file in this repo — scripts,
YAML, docs, commit messages, or code comments. This applies to example
usage strings in docstrings/help text too, not just active config.

**Always use placeholders instead**, consistent with the existing
convention already used across this repo:
- Home Assistant URL → `https://your-homeassistant-url`
- Access token → `YOUR_TOKEN`
- Street address → a generic placeholder like `123 Main St` or
  `Home (saved location)` — never a real address (see checkpoint history:
  "Scrubbing real addresses from repo" was a prior incident of this exact
  mistake).
- VIN / license plate → `5YJ12345678901234`-style obviously-fake example
  (the exact placeholder already used as the `input_text.tesla_vin` default
  in `configuration.yaml` — reuse it, don't invent a new "example" VIN,
  since a plausible-looking fake VIN that happens to match a real one is
  exactly how this mistake happened before)

**Why this matters:** this repo is public on GitHub. Anything committed —
even briefly — is visible to crawlers, search indexes (GitHub code
search, Sourcegraph, grep.app, etc.), and any implicit forks/clones the
moment it's pushed, regardless of whether it's later removed in a
follow-up commit. A normal `git revert` or `edit` + commit does **not**
remove the secret from history — every prior commit still contains it.

**Incident precedent:** an earlier version of `scripts/cleanup_tesla_entities.py`
shipped with a real personal HA hostname hardcoded in its docstring usage
example, present in every commit from the repo's initial commit onward.
It had to be removed after the fact via `git filter-repo --replace-text`
(for text blobs) plus `git filter-repo --path ... --invert-paths` (to
fully strip an old compiled `.pyc` cache blob that `--replace-text` can't
safely touch, since it skips binary blobs containing NUL bytes to avoid
corruption), followed by a force-push to rewrite the public remote's
history. This is disruptive (rewrites every commit hash, requires
collaborators to re-clone) and does **not** retroactively purge external
caches/crawlers that may have already indexed the exposed window — so
prevention up front is far cheaper than the cleanup.

**Second incident precedent:** the "Vehicle Specifications Footer" spec
example in this very file (`agents.md`) and its mirrored row in
`entities-list.txt` used what looked like a plausible "example" VIN
(`5YJ12345678901234`) and license plate (`XXYY-123`) — but they were
actually the user's **real** VIN and plate, copied in as a "realistic
example" early on without realizing it. This is an easy trap: a
made-up-looking value can accidentally be a real one if it was ever typed
while thinking about the user's actual vehicle. Required the same
`git filter-repo --replace-text` treatment (two more strings scrubbed
across all history) plus a force-push. **Lesson:** when writing "example"
values for VIN, plate, phone, email, coordinates, etc., either (a) reuse
an already-established fake placeholder from this file/config (e.g. the
`5YJ12345678901234` / `XXYY-123` defaults already in `configuration.yaml`),
or (b) use a value from a well-known public fictional/test source, or (c)
explicitly ask the user "is this a real value?" before committing it —
never assume a value is safe just because it "looks like an example."

**Before committing, double-check:** any `--url`, `--token`, address,
phone, or similar example/default value you write into a script, YAML
comment, or doc is a placeholder, not something copy-pasted from a real
running instance.





### 11. The `initial:` Trap — Helpers Silently Resetting on Every Restart

**Symptom:** user reported that after every Home Assistant restart, every
setting they'd configured via the Settings tab — default electricity rate,
Home/Work saved-location rate names ("addresses"), currency, unit system,
wheel size, tire pressure, smart-charge window times, etc. — reverted back
to whatever value was baked into `configuration.yaml`, as if nothing had
ever been changed.

**Root cause (confirmed against HA's own docs,
`https://www.home-assistant.io/integrations/input_number/`):**
`input_number`/`input_text`/`input_select` helpers normally use
`RestoreEntity` automatically — the platform restores the entity's
last-known state from the Recorder's restore-state cache on every restart,
with **no YAML configuration needed** for this to work. However, `initial:`
is documented as `(Optional, default: The value at shutdown)` — meaning
setting `initial:` explicitly **replaces** "restore last value" with
"always reset to this literal value," on every single restart, forever.
It is designed as a one-time seed value for brand-new installs, not a
fallback default that only applies before the entity has ever been set.

This project's `configuration.yaml` had `initial:` set on **all 33**
`input_number`/`input_text`/`input_select` helper definitions — including
every user-editable Settings-tab field — so literally every restart wiped
out anything the user had changed via the UI, silently, with no error or
warning anywhere (this is invisible in logs; the entity just "restores" to
its YAML `initial:` exactly as configured, which looks identical to normal
successful startup).

**Fix applied:** removed `initial:` from 29 of the 33 occurrences —
every user-editable setting (currency, unit system, wheel size, default
electricity cost, ICE comparison efficiency/fuel price, battery capacity,
recommended tire pressure, wheel range adjustment %, the three drive-
tracking accumulators including the lifetime `tesla_drive_energy_consumed_
total_kwh` counter, all three saved-location rate name/hours/days/season
quads for Home/Solar/Work, and the smart-charge window start/end times).
Kept `initial:` only on the 4 vehicle-identity placeholder fields
(`tesla_car_name`, `tesla_model`, `tesla_vin`, `tesla_plate`) — these are
one-time example text meant to be overwritten once during setup (Step 5 in
README), not settings a user tunes repeatedly, so resetting-to-placeholder-
if-never-changed was judged acceptably safe/expected for those four only.

**Deliberate inclusion of the three drive-tracking `input_number`s**
(`tesla_drive_start_battery_pct`, `tesla_drive_start_odometer`,
`tesla_drive_energy_consumed_total_kwh`) in the fix, despite being
automation-managed internal state rather than user-facing "settings": the
first two are transient markers written at the start of a drive and read
at the end (a restart mid-drive should preserve them so the drive-end
calculation isn't corrupted), and the third is an explicitly-documented
**lifetime accumulator** (see Section 5's entity-rename side-effects
writeup) that must never reset to 0 except intentionally — keeping
`initial:` on any of these three would have been actively harmful, not
merely a missed "nice to have."

**One-time side effect users will see after upgrading:** on the very next
restart following this fix, the 29 affected fields will show as blank/
`unknown` (no prior restored state exists yet, since they'd never
persisted correctly before) instead of their old placeholder text — this
is expected and self-resolving: re-enter each value once via the Settings
tab (or Developer Tools → States → Set state, for a one-time manual seed),
and from that point forward every value will correctly survive restarts.
Documented in `README.md`'s Troubleshooting table and Maintenance section.

**General rule going forward:** never add `initial:` to a YAML-defined
`input_number`/`input_text`/`input_select`/`input_boolean`/`input_datetime`
helper in this project unless the field is a true one-time placeholder
(like the vehicle identity fields) that's acceptable to reset if a user
somehow never customizes it. For any real user setting, omit `initial:`
entirely and let `RestoreEntity` do its job — if a genuinely sane
first-boot default is needed, prefer documenting the expected first-set
value in a comment (as already done throughout this file) rather than
forcing it via `initial:`, since the two are not interchangeable despite
looking similar in the YAML.

**Follow-up refinement — even 2 of the original "acceptable to reset"
placeholders turned out not to be:** the 4 vehicle-identity fields
(`tesla_car_name`, `tesla_model`, `tesla_vin`, `tesla_plate`) were
deliberately exempted above as "one-time example text meant to be
overwritten once during setup." In practice, a user reported VIN and Plate
specifically resetting to their placeholder values on every single config
reload — which is exactly the same `initial:` behavior described in this
section, just not caught for these two fields the first time around
because they're rarely reloaded right after being set. Removed `initial:`
from `tesla_vin` and `tesla_plate` for this reason. `tesla_car_name` and
`tesla_model` still deliberately keep `initial:` — `tesla_car_name` is the
master key every alias in Section 5 depends on and must always boot to a
sane value ("tesla"), and `tesla_model` is lower-stakes cosmetic text with
no live-data source to fall back to. VIN in particular no longer needs a
placeholder at all: `sensor.tesla_vin_live` now pulls the real VIN
directly from the Tesla Fleet integration's own device registry entry
(`device_attr(device_id('sensor.' + car + '_battery_level'), 'serial_number')`
— confirmed against `tesla_fleet`'s core `__init__.py`, which constructs
each vehicle's `DeviceInfo` with `serial_number=vin`), falling back to the
manually-typed `input_text.tesla_vin` only if that device-registry lookup
ever comes back empty. Plate has no Fleet API equivalent (Tesla doesn't
expose license plates at all), so it remains purely manual — just
persistent now instead of resetting.



### 12. Numeric Alias Sensors Logging "invalid sensor state: unknown, expected a number"

**Symptom:** HA logs (Template integration, `components/template/validators.py`)
show errors like:
```
Received invalid sensor state: unknown for entity sensor.vehicle_battery_range, expected a number
```
whenever the underlying real Tesla Fleet entity is temporarily `unknown`/
`unavailable` (typically the car is asleep or just went offline).

**Root cause (confirmed against HA core source,
`homeassistant/components/template/sensor.py` + `.../template/validators.py`):**
Any template sensor with `unit_of_measurement` set is treated as
`_numeric_state_expected = True` internally — regardless of whether
`device_class`/`state_class` is also set. When numeric validation is
expected, HA runs the rendered template result through `tcv.number(...)`,
which only auto-converts to "unknown" for a *literal Python `None`* result
(`check_result_for_none()` short-circuits on `result is None`) — it does
**not** special-case the literal *string* `"unknown"`/`"unavailable"`. Since
`{{ states('sensor.' + car + '_estimate_battery_range') }}` simply renders
whatever `states()` returns as text — including the literal string
`"unknown"` when the source entity is unavailable — that string then fails
`vol.Coerce(float)` and gets logged as an error, even though this is a
totally normal, expected condition (car asleep).

**Why rendering Jinja's bare `none` fixes it (not a typo):** Home
Assistant's template rendering auto-parses a template's output back into
native Python types when the template consists of a single output
expression — so `{{ some_condition_thats_true if ... else none }}`
doesn't literally show up as the sensor's state as the text "None"; HA's
`Template.async_render()` parses the rendered `"None"` string back into an
actual Python `None` object. That real `None` then passes
`check_result_for_none()` cleanly, and the entity's state becomes properly
`unknown` — with **no error logged** — instead of a raw, invalid string
value.

**Fix applied:** all `vehicle_*` numeric Fleet Sensor Alias templates
(Section 5) that have a `unit_of_measurement` were changed from the naive
one-line pass-through:
```yaml
state: >
  {% set car = states('input_text.tesla_car_name') %}
  {{ states('sensor.' + car + '_odometer') }}
```
to an explicit unknown/unavailable guard:
```yaml
state: >
  {% set car = states('input_text.tesla_car_name') %}
  {% set val = states('sensor.' + car + '_odometer') %}
  {{ val if val not in ['unknown', 'unavailable', ''] else none }}
```
Applied to all 18 affected templates: `vehicle_odometer`,
`vehicle_charge_energy_added`, `vehicle_battery_level`,
`vehicle_battery_range`, `vehicle_ideal_battery_range`,
`vehicle_charge_rate`, `vehicle_charger_current`, `vehicle_charger_power`,
`vehicle_charger_voltage`, `vehicle_inside_temperature`,
`vehicle_outside_temperature`, `vehicle_speed`, all 4
`vehicle_tyre_pressure_*` sensors, and the two writable `number:` control
aliases (`vehicle_charge_limit`, `vehicle_charge_current` — same
`_numeric_state_expected` logic applies to the `number:` template domain).
Left untouched: `vehicle_charging`, `vehicle_shift_state`,
`vehicle_time_to_full_charge`, and `select.vehicle_steering_wheel_heater` —
these have no `unit_of_measurement`, so they're treated as plain strings
and were never subject to this numeric-validation error in the first
place.

**No dashboard changes needed:** every dashboard card/label already treats
`'unknown'`/`'unavailable'` string states defensively in its own JS/Jinja
(e.g. `!rawRange || rawRange === 'unknown'`), so nothing downstream breaks
now that these sensors correctly *become* HA's real `unknown` state instead
of holding the literal string `"unknown"` as a (invalid) numeric value —
this fix only silences the log spam and makes the entities' state
correctly machine-readable as unknown (e.g. for `is_state(..., 'unknown')`
checks, statistics, etc.), it doesn't change what the dashboards display.

**General rule going forward:** any new `vehicle_*`-style numeric alias
sensor added to this project (i.e. anything with `unit_of_measurement` set)
must use the `{{ val if val not in ['unknown', 'unavailable', ''] else none }}`
guard pattern shown above — never a bare `{{ states(...) }}` pass-through —
to avoid reintroducing this exact log error.



### 13. `unique_id` Doesn't Control `entity_id` — the "5 Year" Cost Card Bug

**Symptom:** the Cost Projections tab's "5 YEARS" row always showed 0 Ft,
even though "MONTHLY" and "ANNUAL" (calculated the exact same way) worked
correctly, and the underlying sensor itself — checked directly via
Developer Tools / More Info — was calculating a real, correct, growing
value (e.g. 1,114,740 Ft).

**Root cause:** Home Assistant auto-generates a template entity's
`entity_id` by slugifying its **`name:`** field, not its `unique_id:`.
This sensor's `name: "Tesla 5 Year Electric Cost"` contains a space
between "5" and "Year", so HA slugified it to
`sensor.tesla_5_year_electric_cost` (with an underscore there). But the
dashboard card's JS (`dashboards/tesla-overview.yaml`, Cost Projections
tab) and `entities-list.txt` both referenced
`sensor.tesla_5year_electric_cost` (no underscore) — a plausible-looking
but entirely different, nonexistent entity_id that was silently read as
`undefined`/`0` by the dashboard's `states[...]?.state || '0'` fallback,
with **no error anywhere** (unlike the earlier `_2`-duplicate-entity bug,
this wasn't a registry collision — the "wrong" entity_id simply never
existed at all).

**Why this is easy to miss:** `unique_id: tesla_5year_electric_cost_v5`
(no underscore) looks like it should determine the entity_id, and a
human skimming the YAML naturally assumes entity_id mirrors unique_id —
but `unique_id` only guarantees registry identity/config-entry ownership
across reloads; it has no bearing on the actual `entity_id` string, which
is derived purely from `name:` at first creation (and can differ from
both `unique_id` and `name` if manually renamed later via the UI).

**Fix applied:** corrected the dashboard's JS reference and
`entities-list.txt` to read `sensor.tesla_5_year_electric_cost` (matching
the entity's real, registered entity_id). Left `unique_id:
tesla_5year_electric_cost_v5` as-is in `configuration.yaml` — changing it
would not rename the already-registered entity_id anyway, and touching it
risks triggering a fresh duplicate-registration edge case for no benefit.
Added an inline comment directly above the sensor's `unique_id:` warning
future editors not to assume entity_id matches unique_id here.

**General rule going forward:** never assume a template entity's
`entity_id` equals its `unique_id`, especially for any `name:` containing
digits adjacent to a word with a space (e.g. "5 Year", "3 Day", "30 Day")
— HA's slugifier will insert an underscore at that word boundary. When
adding a new sensor referenced elsewhere (dashboards, other templates),
either check **Settings → Devices & Services → Entities** for the actual
assigned entity_id after first creation, or avoid ambiguous
digit+space+word names in `name:` altogether (e.g. prefer "Tesla 5yr
Electric Cost" or "Tesla Five Year Electric Cost" if a predictable
entity_id matters more than the display label).

### 14. Cost Projections Tab — Page Title & "Savings vs Gas Car" Row

**What was added:** the Cost Projections tab previously had no on-page
header (only the nav-tab label "Cost Projections" itself) — a simple
`custom:button-card` header row (name + `mdi:cash-multiple` icon, matching
the style already used on other tabs) was added as the first card in the
tab's `cards:` list in `dashboards/tesla-overview.yaml`.

Each of the three existing period blocks (Monthly, Annual, 5 Years) also
gained a new "💰 SAVINGS VS GAS CAR" row, computed as
`fuel_cost_equivalent − electric_cost` for that same period — i.e. how much
cheaper charging at home was than running an equivalent ICE car over the
same distance, using the existing `input_number.comparison_ice_efficiency`
/ `comparison_fuel_price_per_liter` settings that already drive
`sensor.tesla_fuel_cost_per_km`. Per explicit user request, this new row
renders in a visibly smaller font (13px value / 9px label) than the
existing HOME/SUPERCHARGER/OTHER NETWORKS rows (20px value / 10px label),
using its own `savingsRow()` helper (kept separate from the existing
`row()` helper rather than parameterizing it, since the two need
meaningfully different markup/sizing) and a green (`#4CAF50`) accent color
to visually read as a positive/good number.

**New sensors added** (`configuration.yaml`, alongside the existing
`tesla_daily/weekly/monthly_fuel_cost` chain) — chosen over computing
purely in dashboard JS, to stay consistent with how the electric-cost side
already has real Annual/5yr sensors (`tesla_annual_electric_cost`,
`tesla_5_year_electric_cost`) rather than deriving those in JS too, and so
these values are available to any other future consumer, not just this one
card:
* `sensor.tesla_annual_fuel_cost_equivalent` — `monthly fuel cost * 12`
  (mirrors `tesla_annual_electric_cost`'s own `monthly * 12` projection).
* `sensor.tesla_5_year_fuel_cost_equivalent` — `annual fuel cost * 5`
  (mirrors `tesla_5_year_electric_cost`). **Same entity_id slugification
  gotcha as Section 13** applies here too — the `name:` is
  "Tesla 5 Year Fuel Cost Equivalent" (space between "5" and "Year"), so
  the real entity_id is `sensor.tesla_5_year_fuel_cost_equivalent`
  (underscore), not `tesla_5year_fuel_cost_equivalent`. Verified directly
  against the dashboard reference before committing, learning from the
  Section 13 incident rather than repeating it.

Both new sensors were documented in `entities-list.txt` immediately after
`sensor.tesla_monthly_fuel_cost`, matching the existing ordering convention
for this sensor family.

### 15. VIN Live-Pull, Backup Pruning, and Vehicle/Tire Image Overlays

**VIN persistence fix + live Fleet pull:** a user reported that both
`input_text.tesla_vin` and `input_text.tesla_plate` reset to their
placeholder default values on every config reload — this is the exact
`initial:` trap described in Section 11, except these two fields had
originally been judged (incorrectly, per this direct report) as acceptable
one-time placeholders alongside `tesla_car_name`/`tesla_model`. Fixed by
removing `initial:` from both, same as the 29 other fields in Section 11.
Additionally, since the Tesla Fleet integration exposes VIN in the HA
**device registry** (`serial_number`, set from `DeviceInfo(serial_number=vin,
...)` in `tesla_fleet`'s own `__init__.py`) but never as an entity
state/attribute, a new `sensor.tesla_vin_live` template was added that reads
it via `device_attr(device_id('sensor.' + car + '_battery_level'),
'serial_number')`, falling back to `input_text.tesla_vin` and finally
`'Unknown'`. The Dashboard tab footer now reads this live sensor instead of
the manually-entered `input_text.tesla_vin` — no more manual VIN entry
needed at all (Plate still has no Fleet API equivalent, so
`input_text.tesla_plate` remains manual-entry-only, now at least correctly
persisting).

**`secrets.yaml.bak-*` pileup fix:** `scripts/refresh_tesla_token.sh` now
prunes old backups down to `--keep-backups` most recent (default 2) after
every successful `--apply` run, via `ls -1t ... | tail -n +N | rm -f`;
`--keep-backups 0` skips creating a backup for that run entirely. This
matters because the token-refresh automation runs every 6h — see Section
10a for the full writeup, including a real pre-existing bug (`grep`-into-
`sed` silently killing the whole script under `set -eo pipefail` on a
brand-new `secrets.yaml` with no `tesla_fleet_token:` line yet) discovered
and fixed while building/testing this feature.

**Dashboard hero image + overlay icons (Dashboard tab):** the Charging
Status conditional card's default oversized icon (rendered by
`custom:button-card` when no icon/size override is set) and the Location
Strip card's oversized default icon (inherited from
`input_text.tesla_car_name`'s own registry `icon: mdi:car-electric`) were
both user-reported as "gigantic." Fixed two ways:
1. Added `show_icon: false` to the Charging Status card — it still shows
   its text rows (time remaining, amp/volt/power), just without the icon.
2. Added a new `picture-elements` hero card (1.1a, positioned right after
   the header row) using `media-source://media_source/local/tesla-car-
   image.png` — confirmed via HA frontend source (`hui-image.ts`) that
   Lovelace image cards resolve `media-source://` URIs natively, no manual
   conversion needed. Three `custom:button-card` overlay elements (lock
   toggle, wake, charge-port unlock) are absolutely positioned on top via
   `style: {top, left, transform}`, each reusing the same
   `states['domain.' + car + '_suffix']` JS pattern already used everywhere
   else in this file for car-name resolution — **no new template entities
   were needed**, since only the icon/color needs dynamic car-name lookup;
   each button's `tap_action` calls a fixed, already car-name-agnostic
   script (`script.tesla_lock_toggle`, `script.tesla_wake`,
   `script.tesla_unlock_port`).

**Location card icon fix:** replaced the implicit default icon with an
explicit small (`size: 28px`) JS-templated icon based on the vehicle's
current zone (`device_tracker.<car>_location`): `mdi:home` for the `home`
zone, `mdi:office-building` for any zone name containing "work"/"office",
`mdi:map-marker-question` for `not_home`, `mdi:map-marker-off` for
unknown/unavailable, and a generic `mdi:map-marker` for any other named
zone. Card layout changed to a horizontal flex row (icon + label
side-by-side) instead of the default stacked icon-above-label, to better
suit a slim banner card.

**Tires tab top-down image overlay (item 5):** replaced the previous 2x2
`type: grid` of 4 separate wheel-icon cards with a single `picture-elements`
card using `media-source://media_source/local/teslaTopDown.png`, with 4
small pill-style `custom:button-card` elements (FL/FR/RL/RR) positioned at
approximate wheel corners via `style: {top, left}`, reusing the exact same
bar/psi conversion JS the old grid cards had. No lock icon on this overlay,
per explicit user instruction (this tab is tire-pressure-only). The existing
"Target Pressure Notice" banner and "Historical Pressure Chart" (with its
dual bar/psi `conditional` pair) sections are unchanged.

**Known limitation, all 3 image/icon changes above:** the exact
top/left/transform percentages for every overlay element (hero card's 3
icons, tires card's 4 pressure pills) are best-effort placeholder positions,
not verified against the user's actual photos (only described/shown via
screenshots, not measured pixel coordinates). Both images
(`tesla-car-image.png`, `teslaTopDown.png`) are user-supplied media files
uploaded via Home Assistant's Media Source (`local` media folder) — they
are not part of this git repo and won't be present on a fresh clone; if
missing, the affected card just renders a blank/broken image while its
overlay icons keep working (they're independent elements, not clipped to
the image loading). Ask the user to verify visually after reload and adjust
the percentages in `dashboards/tesla-overview.yaml` if any icon doesn't line
up with their actual car body/wheel positions.

### 16. Tires Tab Shrunk to Thumbnail + Charge Port Repositioned (card-mod fix)

**Two follow-up refinements requested after Section 15's image overlays went
live**, both against `dashboards/tesla-overview.yaml`:

1. **Dashboard hero card**: shortened (via `aspect_ratio: "5:2"`, forcing
   HA's `hui-image` to render with CSS `background-size: cover` instead of
   the photo's natural, taller aspect ratio) and the charge-port overlay
   icon moved from a low/near-ground position to `top: 40%, left: 92%` —
   roughly tail-light height near the actual rear charge port on a Model X,
   instead of down by the rear bumper/wheel.
2. **Tires tab**: shrunk from a full-width card down to a **150px-wide
   thumbnail** (matching a smaller reference dashboard the user showed), and
   the 4 pressure overlays were rebuilt using `custom:mushroom-template-card`
   (transparent, borderless pill showing `primary` = pressure value /
   `secondary` = unit) instead of `custom:button-card`, per an idea the user
   pasted from another project's dashboard. Adapted to this project's actual
   conventions rather than copied verbatim: reads the existing
   `sensor.vehicle_tyre_pressure_*` Fleet Sensor Aliases directly (no need
   to reconstruct `sensor.<car>_tyre_pressure_*` via
   `input_text.tesla_car_name` string concatenation the way the pasted
   example did, since the alias layer already exists for exactly this), and
   the psi conversion Jinja mirrors the same `× 14.5038` factor and
   `input_select.tesla_unit_system` check already used everywhere else in
   this file (rather than the pasted example's Bar-only, no-unit-toggle
   version).

**Bug discovered and fixed while implementing this: the picture-elements
`style: {border-radius: ..., overflow: ...}` blocks added in Section 15 were
never valid syntax and were silently doing nothing.** `picture-elements`
card's own schema (confirmed against HA frontend source,
`hui-picture-elements-card.ts` → `PictureElementsCardConfig` in
`cards/types.ts`) has no `style:` property at all — only `image`,
`image_entity`, `camera_image`, `aspect_ratio`, `elements`, `theme`,
`dark_mode_image`/`dark_mode_filter`, `title`. Separately, `card-mod` (also
already a required HACS card per README) only recognizes a **CSS string**
(applied to `ha-card` by default) or an **object mapping shadow-DOM-part
selectors to CSS strings** under its own `style:`/`card_mod: style:` keys —
never a flat property-name-to-value YAML mapping like
`{border-radius: 12px, overflow: hidden}`, which is actually the
**`custom:button-card`-specific `styles: card: [...]` convention** (a list
of single-key maps), mistakenly reused here on a card that isn't
button-card. Since neither the card's own schema nor card-mod recognized
this flat mapping, HA silently ignored it — no rendering error, just no
effect (the corners were simply never rounded/clipped). Fixed on **both**
picture-elements cards (Dashboard hero + Tires overlay) by switching to the
correct `card_mod: style: | ha-card { border-radius: ...; overflow: ...; }`
CSS-string form. The Tires card's shrink-to-150px also piggybacks on this
same corrected block (`width: 150px; margin: 0 auto;` added to the same
`ha-card` CSS string) — this is also how the whole 150px-wide container
constrains its overlay elements down to matching proportions, since
`elements:` are positioned as percentages of the picture-elements card's own
rendered box, not fixed pixels; shrinking the parent shrinks everything
inside it together.

**Why `mushroom-template-card` was judged safe to introduce here**: this
project's README already lists both **Mushroom** and **card-mod** as
required HACS cards (`mushroom-number-card` is already used on the Battery
tab's Charge Limit slider and 6 places on the Analytics Settings tab) —
`mushroom-template-card` ships in the same Mushroom HACS package, so this
doesn't add any new prerequisite for users who already followed Step 2 of
the README setup.

**Known limitation carried over from Section 15, still applies:** exact
top/left/transform percentages (hero card's 3 icons, tires card's 4
pressure pills) remain best-effort placeholders not verified against pixel
measurements of the user's actual photos — ask the user to check visually
after reload and nudge further if needed.

**Immediate follow-up correction:** the green-pill treatment above
(`background: rgba(76, 175, 80, 0.85); padding: 2px 4px; border-radius: 6px;`
on each `mushroom-template-card`'s `ha-card`, combined with 10px/7px fonts
and a `width: 30%` element box) rendered as solid, illegible green squares
on the user's actual device — the small box + small font left no room to
render both the pressure value and unit label cleanly. Reverted to match
the user's originally-pasted reference far more literally: fully
**transparent, borderless `ha-card`** (`background-color: transparent;
border: none; box-shadow: none;`), **left-aligned** primary/secondary text
(not centered), bumped to 13px/9px for legibility, and added a black
`text-shadow` (not present in the user's pasted snippet, which presumably
relied on a different, more uniformly-dark background image in its
original dashboard) purely so white text stays readable against
`teslaTopDown.png`'s lighter/mixed-tone areas. Element width narrowed from
30% to 20% and repositioned slightly (`top: 15%/78%`, `left: 22%/60%`)
since left-aligned text starting at the anchor point (rather than
centered via `transform: translate(-50%, -50%)`) needed different anchor
coordinates to land over the wheel corners. The pasted snippet's
`var(--tesla-font-mm)`/`var(--tesla-font-sm)` CSS custom properties were
intentionally **not** carried over as-is — they aren't defined anywhere in
this project's theme, so using them verbatim would have silently fallen
back to the browser's default font size; explicit px values were used
instead. Data logic (unit-system-aware bar/psi conversion,
`sensor.vehicle_tyre_pressure_*` aliases) was left untouched — only the
`card_mod` visual styling changed.

**Second follow-up fix — left/right anchor percentages and a `.content`
padding bug:** per the user's own working reference (another card on their
dashboard where FL/FR sit at `left: 12%`/`90%`), all 4 elements were
repositioned from `left: 22%/60%` to `left: 12%/90%` to match. Separately,
Chrome DevTools showed Mushroom's internal `.content` wrapper div still
carrying its default `padding: 0px 10px` — visually pushing/clipping the
pressure label. The first fix attempt targeted this via `card_mod: style:
{ha-card$: | .content {...}}` — a nested-shadow-piercing selector, reasoning
that `.content` lived inside `<ha-card>`'s own shadow root. **This was wrong
and silently did nothing**: inspecting the actual DOM tree showed
`<ha-card>`'s own shadow root contains only a `<slot>` (standard HA card
wrapper behavior) — Mushroom renders `.background`/`.container`/`.row`/
`.content` as **light-DOM children** of `<ha-card>`, not inside its shadow
root. Piercing into `ha-card`'s (empty, slot-only) shadow root via
`ha-card$` therefore matched nothing. Since light-DOM descendants of
`<ha-card>` are reachable by ordinary CSS from the *outer* context
(Mushroom's own top-level shadow root — the same place `card_mod`'s default
`.` key already successfully targets `ha-card { background-color:
transparent }`), the fix was to move `.content { padding: 0px !important; }`
into that same top-level `.` block instead of the separate `ha-card$` block
— no shadow-piercing needed at all. **Lesson for future card-mod work on
Mushroom cards:** don't assume a visually-"nested-looking" element requires
a `$`-piercing selector — check DevTools first for whether the element is
actually inside the target's own shadow root (needs piercing) or is a
light-DOM/slotted child (reachable directly, no piercing).

### 17. Vehicle Hero — Tesla-app Dock (no overlay icons on the paint)

**What changed:** the Dashboard tab's 1.1 hero is no longer a
`picture-elements` card with 3 filled traffic-light circles (lock / wake /
charge-port) absolutely positioned on the car body, and the old 1.1
header row (vehicle-name card + battery/range card) is gone. Replaced
with a single `custom:button-card` 3-column grid wrapping:

1. **Hero** — nested `picture-elements` showing
   `media-source://media_source/local/tesla-car-image-2.jpg`
   (`aspect_ratio: "2:1"`). Overlays are typography only: model name +
   status caption top-left (`input_text.tesla_model`,
   `Parked · Locked` / …), battery/range top-right (same unit-system +
   wheel-adjusted formula as the old header). Overlay `ha-card` chrome
   is killed with `--ha-card-border-width: 0px` (the default theme
   border was the rounded box around "Tesla Model X"). No tap targets
   on the photo.
2. **Dock** — three labelled `custom:button-card` custom_fields
   (`lock` / `wake` / `port`) *under* the photo, equal columns. State
   is a 1.5px ring + caption, not a filled blob. Same scripts as
   before (`script.tesla_lock_toggle`, `script.tesla_wake`,
   `script.tesla_unlock_port` with the existing charge-port
   confirmation). Wake icon is `mdi:lightning-bolt` to match the
   Tesla-app preview.

Nested picture-elements inside the button-card grid keeps this as **one
card** with a single `#070708` background — no gap between photo and
dock. No new entities. card-mod is still used on the inner
picture-elements (`ha-card { border: none; box-shadow: none; }`) using
the CSS-string form from Section 16.

**`lock.toggle` is not a Tesla Fleet action.**
`script.tesla_lock_toggle` used to call `action: lock.toggle`, which HA
rejects with `Action script.tesla_lock_toggle uses action lock.toggle
which was not found`. The script now `choose`s `lock.unlock` vs
`lock.lock` based on the current `lock.<car>_lock` state. Reload
scripts after pulling this change.

**Image filename:** `tesla-car-image-2.jpg` (not the older
`tesla-car-image.png`). Users must upload that file to HA Media Source
`local`. The Tires tab still uses `teslaTopDown.png` with overlay pills;
only the Dashboard hero dropped on-paint icons.

**Climate cabin map:** original schematic `tesla-cabin-topdown.png`
(repo root + Media `local`). Tap `mdi:heat-wave` overlays on 6 seats +
wheel — scripts unchanged (`tesla_seat_heater_next_*`,
`tesla_steering_heater_next`). Do not paste Tesla-app screenshots
(copyright). Heat color: off muted, low/med/high yellow→orange→red.

**Known limitation that no longer applies to the hero:** overlay
top/left percentages for lock/wake/port on the car body. Those three
controls are in the dock now. The Tires-tab pressure-pill placeholders
from Sections 15–16 are unchanged.

### 18. CRLF Line Endings Broke `refresh_tesla_token.sh` on the HA Host

**Symptom:** the token-refresh automation (Section 10a) started failing
with `scripts/refresh_tesla_token.sh exited with code 2`, stderr:
```
/config/scripts/refresh_tesla_token.sh: line 62: $'\r': command not found
/config/scripts/refresh_tesla_token.sh: line 63: set: pipefail
: invalid option name
```

**Root cause:** the script file had been saved with **CRLF** (Windows-style)
line endings at some point — likely from an edit made on a Windows-side
editor/clipboard — even though this script only ever runs on Linux (either
directly on the HA OS host via SSH, or inside the HA Core container via
`shell_command`, per Section 10a). Bash on Linux doesn't strip the trailing
`\r` from each line; it becomes a literal part of the last token on that
line. So `set -eo pipefail\r` was parsed as `set -eo pipefail` followed by a
stray `\r` "command" (→ `$'\r': command not found`) immediately after, and
critically, the trailing `\r` glued onto `pipefail` itself made `set`
receive the option name `pipefail\r`, which isn't a valid `set -o` name →
`set: pipefail\r: invalid option name`. This is a generic Linux/CRLF
footgun, not specific to this script's logic — every line in the file had
the same trailing `\r`, but it only became visibly fatal at the `set -eo
pipefail` line since that's the first line where bash's option-name parsing
is strict about exact string matches.

**Fix applied:** stripped all `\r` characters from
`scripts/refresh_tesla_token.sh` (`sed -i 's/\r$//' ...`), verified via
`file` (now reports plain "Bourne-Again shell script... UTF-8 text
executable", no more "with CRLF line terminators") and `bash -n` (syntax
check passes), and confirmed the diff against a pre-fix backup shows only
line-ending changes — zero content/logic differences. Also scanned every
other `scripts/*.sh` file for the same issue — none were affected, this was
isolated to this one script.

**Prevention — added `.gitattributes`:** a repo-root `.gitattributes` now
declares `*.sh text eol=lf`, so Git normalizes any shell script to LF line
endings on checkout/commit regardless of the contributing machine's OS or
editor settings — this protects against the same CRLF corruption
recurring for this script or any future one, without relying on every
contributor remembering to configure their editor correctly.

**General rule going forward:** if any future shell script in this project
throws a cryptic `$'\r': command not found` or `invalid option name` error
when run on the HA host/container, immediately suspect CRLF line endings
first (`file scripts/<name>.sh` — look for "with CRLF line terminators")
before investigating actual script logic; fix with `sed -i 's/\r$//'
<file>`, never by manually rewriting the script's contents.

**Recurrence (same error, now at lines 74/75) and permanent fix:** after
the Section 20 changes were deployed, the "Tesla token refresh failed"
notification showed the same error again, at `line 74` / `line 75` (the
header had grown by 12 lines). The repo copy was LF: `git ls-files --eol`
showed `i/lf w/lf attr/text eol=lf`, and the committed blob had 0 `\r`.
So the CRLF is added **while the file is copied onto the HA host**, outside
git, and `.gitattributes` can't prevent that. **Fix:** line 2 of
`refresh_tesla_token.sh` is now a self-repair guard:
```bash
if [ -z "${REFRESH_TESLA_TOKEN_LF:-}" ] && grep -q $'\r' "$0" 2>/dev/null; then tr -d $'\r' < "$0" > "$0.lf.$$" && cat "$0.lf.$$" > "$0"; rm -f "$0.lf.$$"; REFRESH_TESLA_TOKEN_LF=1 exec bash "$0" "$@"; fi # comment
```
It works on a CRLF copy because the whole `if … fi` is on one line that
ends in a `#` comment, so the trailing `\r` lands inside the comment. It sits
right under the shebang, before any blank line (a blank CRLF line would
already print `$'\r': command not found`). `cat >` rewrites the same file
in place, keeping its permissions. The env var stops a re-exec loop if the
rewrite fails (e.g. read-only file: you get the original error, once).
Tested with a CRLF copy (repairs, runs, and the result is byte-identical to
the repo file), an LF copy, a read-only CRLF copy (no loop), and stdin
(`$0=bash`, skipped). **Rules for future agents:** keep that guard on one
line, keep its trailing comment, keep it as line 2, and add the same guard
to any new `scripts/*.sh` that runs on the HA host. A copy made before the
guard existed still needs the one-time `sed -i 's/\r$//'`.

### 19. Standing Workflow Rule — Document Every Recurring/Returning Error

**User instruction (permanent):** whenever an error from the user's running
system is diagnosed and fixed (log line, notification, shell-script exit
code, HA repair, etc.), document it in **both** places, in the same change
as the fix:

1. **`README.md` → 🛠️ Troubleshooting:** add a table row quoting the exact
   error text the user sees + a one-line fix. If the user needs commands
   (SSH console, Developer Tools steps), add a callout below the table with
   copy-paste-ready commands that use real `/config/...` paths and
   placeholders only (Section 10).
2. **`agents.md`:** add a numbered section with the symptom (exact error
   text), the confirmed root cause (cite HA core/integration source when it
   was checked), the fix, and a "general rule going forward" so future
   agents recognize the same failure.

Also update `entities-list.txt` if the fix adds or changes an entity,
script or automation (Section 1).

### 20. Close Windows `401 token expired` That a Restart Doesn't Fix

**Symptom:** notification `Tesla — Close Windows failed. Status: 401.
Response: {'error': 'token expired (401)'}`, repeating, and a Home
Assistant restart only sometimes fixed it.

**Root cause (confirmed against HA core source, `tesla_fleet/__init__.py`,
`tesla_fleet/coordinator.py`, `helpers/config_entry_oauth2_flow.py`,
`config.py`, `script/__init__.py`):**
* The integration passes `access_token=_get_access_token` (a callable) to
  `TeslaFleetApi`, so every API call runs
  `OAuth2Session.async_ensure_token_valid()`, which refreshes the token when
  `expires_at < now + 20 s`. The vehicle coordinator polls every 600 s with
  the free `api.vehicle()` call (doesn't wake the car). So the integration's
  own token in `.storage/core.config_entries` is refreshed at most ~10 min
  after it expires, and saved ~1 s later (`config_entries.SAVE_DELAY = 1`).
* `script.tesla_windows_close` gets the token from
  `!secret tesla_fleet_token`. `!secret` is resolved once, when the YAML
  loads. Copying a newer token into `secrets.yaml` does nothing until that
  YAML is loaded again.
* The old design copied the token every **6 h**. The token lives ~8 h, so
  the copy in `secrets.yaml` could be dead for up to ~6 h. The old design
  also told the user to restart HA to apply it.
* **Why a restart didn't reliably help:** a restart re-reads `secrets.yaml`
  exactly as it is, and nothing copies the integration's newer token into it
  at startup. It only "worked" when the 6-hourly copy had happened to write a
  still-valid token since the last load.

**Fix applied:**
* New `script.tesla_refresh_fleet_token` (`packages/tesla/scripts.yaml`,
  `mode: queued`, fields `quiet` and `retry_window_close`):
  1. `homeassistant.update_entity` on the **real** Fleet entity
     `sensor.<car>_battery_level` (not a `vehicle_*` alias). This forces a
     coordinator poll, so the integration refreshes its token if needed.
  2. 5 s delay so the config-entry save reaches the file.
  3. `shell_command.refresh_tesla_token`.
  4. `script.reload` if the output says `Updated tesla_fleet_token`.
     `async_hass_config_yaml` builds a fresh `Secrets` object on every
     reload, so the new value is picked up. `_async_process_config` only
     removes and re-creates scripts whose `raw_config` changed. Only
     `tesla_windows_close` embeds the secret, so only it is reloaded; the
     refresh script keeps running.
  5. Notification (`notification_id: tesla_fleet_token`): always on failure,
     on success only if not `quiet`.
* `script.tesla_windows_close`: new field `allow_retry` (default true). On
  HTTP 401 it calls `script.turn_on` (non-blocking) for the refresh script
  with `retry_window_close: true`. After reloading, the refresh script calls
  `tesla_windows_close` again once with `allow_retry: false`. **This must be
  a non-blocking hand-off:** the scripts reload removes and re-creates
  `tesla_windows_close`, which would cancel it if it were still waiting on a
  blocking call. `rest_command` returns the response for 4xx (no exception)
  when `response_variable` is set, so the 401 is detectable.
* `automation.tesla_refresh_fleet_token`: now runs hourly
  (`time_pattern minutes: 17`) and calls the script with `quiet: true`. It no
  longer tells the user to restart.
* `scripts/refresh_tesla_token.sh`: now also reads `expires_at` and prints
  `Expiry: valid for another Xh Ym.` or `Expiry: EXPIRED …`. If the
  integration's own token is already expired (or `expires_at` is 0, which the
  coordinator sets when Tesla rejects a token), `--apply` refuses with
  **exit 3** instead of copying a dead token. The script's restart hint now
  says to reload scripts. Tested on the python3 and jq paths with fake
  `core.config_entries` files: valid, unchanged, expired, invalidated (0),
  and first run.
* Manual button: Analytics → Settings → Advanced → "🔑 Tesla API Token" (moved there in Section 24)
  (`custom:mushroom-entity-card` on `script.tesla_refresh_fleet_token`).

**General rule going forward:** never tell the user to restart HA to apply
a `secrets.yaml` change used only by scripts. `script.reload` re-reads
secrets, and so does each integration's own reload (`rest_command.reload`
exists too). Never copy the token with a plain refresh-token grant outside
the integration: Tesla refresh tokens are single-use, so doing that would
log the integration out. Always let the integration refresh it (force a poll
with `homeassistant.update_entity`), then copy.

### 21. Hungarian Electricity Tariffs (Tariff A / Tariff D)

**What it is:** a tariff selector on Analytics → Settings → 🇭🇺 Hungarian
Electricity Tariff, built from the user's spec
`docs/home_assistant_tariff_plan.md`. It decides the price every charging
kWh is costed at. Price-based charging is Full auto (Section 22), which
replaced this section's first Tariff D threshold automations. All prices are final gross Ft/kWh (energy + grid fees + VAT).
User decisions behind the design: (1) costs follow the tariff — each kWh is
priced at the price active while it was charged, not re-priced later;
(2) the user can pick a lifetime grid-import kWh sensor in Settings; with
none set, quota usage is estimated as household kWh/month (without the car)
× elapsed share of the month + the car's home charging this month.

**Entities** (all in `configuration.yaml`, full list in `entities-list.txt`
under "HUNGARIAN ELECTRICITY TARIFFS"):
* Settings helpers (no `initial:`, Section 11): `input_select.tesla_tariff_mode`
  (Off / Tariff A / Tariff D), `input_boolean.tesla_use_discounted_quota`
  (boots off), `input_text.tesla_grid_import_entity`,
  `input_number.tesla_household_monthly_kwh` (also Full auto's base load).
* Price chain: `sensor.tesla_d_tariff_price` (REST) →
  `sensor.tesla_tariff_a_current_price` (holds `discounted_rate` 36.21 and
  `market_rate` = dnap.hu's above-band A1 rate, fallback 70.10, as
  attributes) → `sensor.tesla_active_charging_price` (attribute `source`).
* Quota: `sensor.tesla_discounted_quota_monthly` (2523/365 × days in month:
  193.5 / 207.4 / 214.3), `sensor.tesla_monthly_grid_import`,
  `sensor.tesla_quota_usage_monthly` (attributes `source` meter/estimate,
  `correction_kwh`, `uncorrected_kwh`),
  `sensor.tesla_quota_remaining_monthly`,
  `binary_sensor.tesla_discount_band_active`.
* Cost: `sensor.tesla_home_charging_energy_total`,
  `sensor.tesla_tariff_charging_cost_total`, utility meters
  `tesla_monthly_home_charging_energy` and
  `tesla_daily/weekly/monthly_tariff_charging_cost`, statistics sensor
  `sensor.tesla_tariff_charging_cost_7d_rolling`.
* Automations: none of its own any more (see "Tariff D smart charging
  (removed)" below).
* Dashboards: the Settings section (helpers + a Jinja "Live Tariff Status"
  markdown table) and a status card at the top of Overview → Cost
  Projections (`custom:button-card`, taps through to
  `/tesla-analytics/settings`).

**Fixed rates live in a few literals:** 36.21 (discounted band), 70.10
(A1 fallback) and 2523 (kWh/year quota). The live A1 rate normally comes
from dnap.hu. When the official rates change, grep `configuration.yaml`
and both dashboards for `36.21`, `70.10` and `2523` and update them all.

**Cost model — accumulate, don't multiply:** the old cost sensors were
`energy × one flat rate`. That can't work for a price that changes every
15 minutes. `sensor.tesla_tariff_charging_cost_total` is a trigger-based
template on `sensor.vehicle_charge_energy_added` (the per-session kWh
counter, which restarts at 0 each session). On every change it adds
`delta × price`, where price is `sensor.tesla_active_charging_price` when
`device_tracker.<car>_location` is `home`, else
`input_number.tesla_default_electricity_cost` (Superchargers etc. are not
on the home tariff). **Superseded by Section 25:** the price now comes from
`sensor.tesla_location_charging_price` (home → tariff, Work zone → Work
rate, elsewhere → default). The delta rules, kept identical in both accumulators:
* first sample ever (no `last_energy_kwh` attribute yet) → 0;
* value went up → `new − last`;
* value fell below half of `last` → a new session started → add `new`;
* small dip (≥ half of `last`) → noise → add 0, and **keep the old
  `last_energy_kwh`**. Found with a test harness: storing the dipped value
  meant the recovery back up was counted a second time. The
  `last_energy_kwh` attribute template must keep `last` on a small dip.
* `unknown`/`unavailable` (car asleep) are excluded with `not_to:`.
`state_class: total` (not `total_increasing`) on the cost total, and
`net_consumption: true` on its utility meters, because negative Tariff D
prices make the cost go down. `periodically_resetting: false` because the
source never resets.

**Rewired cost sensors keep their entity_ids** (Section 13: entity_id
comes from `name:`, so the names were left alone): daily / weekly /
monthly / 7d-rolling / previous-month electric cost and "Tesla Electric
Cost Per KM". In Off mode they used the original `energy × default rate`
formula (**superseded by Section 25:** every mode now reads the tariff
meters, because Off ignored where the car charged). In Tariff A/D mode they read the tariff meters (previous
month = the monthly meter's `last_period` attribute; per-km = this month's
average price, or the active price before 5 kWh are charged). Annual and
5-year projections follow automatically through the monthly sensor. The
tariff figures include away charging at the default rate, so they match
the existing Cost Projections "HOME" row, which already used all charging
energy. There is no back-fill: tariff costs start counting at install.

**Uncovered kWh at the default rate (fix):** the first version showed only
the tariff meter in Tariff A/D, so the install month was under-counted. It
also priced per km (and the "Electric cost · Yearly" chart) as tariff cost
since install ÷ the **whole** month's kWh. That gave ~10 Ft/kWh, e.g. a
September of ~9,500 Ft instead of ~50k. Now monthly / previous-month / yearly
cost = tariff cost + max(0, period kWh − covered kWh) × default rate.
`sensor.tesla_tariff_charging_energy_total` (same delta rules as the other two
accumulators; keep all three identical) gives the covered kWh through
monthly/yearly meters. Monthly covered = max(that meter, monthly home charging
energy): the home meter started with the tariff feature, the new one later.
Average price = `sensor.tesla_monthly_electric_cost` ÷ monthly charging
energy. **Rule:** never divide a since-install cost by a whole-period energy.

**Monthly grid import state machine** (`sensor.tesla_monthly_grid_import`,
trigger template every minute + on `input_text.tesla_grid_import_entity`
change; attributes `source_entity`, `month`, `baseline_kwh`, `offset_kwh`):
the month's count is `reading − baseline + offset`.
* Same month, same meter, reading ≥ baseline → normal count.
* Meter reading dropped (meter reset/replaced) or the source entity changed
  → new baseline = current reading, offset = the count so far, so the month
  keeps counting from where it was.
* New month → count 0 (baseline re-taken).
* Very first run, or a meter configured mid-month → offset = the household
  estimate, because the meter can't tell what was used earlier this month.
* Meter unknown → keep the last count (0 on a new month).
* No/invalid entity ID → unknown, and quota usage uses the estimate.
All templates in one update see the old `this` (HA reads it lazily from the
state machine), which is why every attribute template recomputes the same
conditions instead of reading the new state.

**dnap.hu feed:** the plan's `https://dnap.hu/api/v1/price` does not exist.
The real public endpoint is `https://dnap.hu/adatok/most.json` (no key,
CC BY 4.0, wholesale price Bundesnetzagentur | SMARD.de — keep the
attribution line on the Settings card). Fields used: `most.d_brutto_ft_kwh`
(current quarter hour, can be negative), `most.olcsobb_mint_a1`,
`legolcsobb_ora_24h.kezdet` (ISO time with timezone, valid for
`device_class: timestamp`), `a1_sav_feletti_brutto_ft_kwh`. On days without
published prices it answers **HTTP 404** `{"hiba":"Ma még nincs áradat."}`
(seen while building this; `holnap.json` had data that same day). Each REST
entity therefore has an `availability:` template (`value_json is mapping
and … is number`): a REST `value_template` always renders to a string, so
without `availability:` the 404 body would end up as a bogus state.
Everything downstream falls back to the A1 rate via `| float(70.10)`.
Polled every 300 s in every mode.

**Tariff D smart charging (removed, superseded by Section 22).** Kept as
history. The first version had three automations,
`tesla_tariff_d_charge_start` / `_stop` / `_flag_reset`. They charged
whenever the active price was at or below a threshold. They were replaced
because a single threshold can't weigh solar, the deadline or tomorrow's
prices. With a high threshold it charged in the first acceptable quarter
even when a much cheaper night or sunny midday was coming. With a low one
the car might not reach its target by morning. Helper renames (the old
entities become `unavailable` orphans; README Troubleshooting tells users
to delete them):
`input_number.tesla_d_tariff_charge_threshold` →
`input_number.tesla_auto_charge_cheap_price` (now "always charge below this
price"), `input_boolean.tesla_tariff_d_charging` →
`input_boolean.tesla_auto_charge_owned`,
`input_datetime.tesla_tariff_d_last_switch` →
`input_datetime.tesla_auto_charge_last_switch`. How the old version worked:
* Start conditions: mode is Tariff D, `tesla_enable_smart_charging` on,
  flag off, cable in, not charging, car at home, battery below
  `input_number.tesla_target_charge_limit`, active price and threshold both
  numeric and price ≤ threshold, ≥ 3600 s since
  `input_datetime.tesla_tariff_d_last_switch`. It compares the **active**
  price, so inside the discounted band it charges at 36.21 if the threshold
  allows. Actions: push the target into `number.<car>_charge_limit` (the
  car's BMS stops at the target, same as Section 7), `script.tesla_charge_start`,
  flag on, record the switch time, notify (`notification_id:
  tesla_tariff_d_charging`).
* Stop: mode D, flag on, charging, price > threshold, ≥ 3600 s since the
  last switch → `script.tesla_charge_stop`, flag off, record, notify.
* The flag means "this charge was started by the automation". Stop only
  acts with the flag on, so a charge the user started by hand is never
  stopped. `_flag_reset` clears it when charging is off and ≥ 20 min have
  passed since the last switch (checked after 5 min off and every 15 min;
  this also covers a start command that never began charging), the cable
  is unplugged, the mode leaves D, or smart charging is turned off.
* Anti-flapping: at most one switch per 60 min. Triggers include a
  `/15` minute time pattern so a start/stop blocked by the 60-min gap is
  retried later without a state change.
* Plan deviations: the plan's `charger.tesla_wallbox` (no such HA domain),
  `switch.tesla_charger` and `sensor.d_tarifa_current_price` were replaced
  with the project's car-name-agnostic scripts and `tesla_`-prefixed
  entities; home-only and smart-charging gates were added.

**Mid-month correction ("Used This Month So Far"):** the meter and the
estimate can't know what was used before the feature was installed (the
utility meter starts at 0; the estimate guesses). The user types the real
kWh into `input_number.tesla_quota_used_this_month`. Automation
`tesla_quota_usage_set` (only when `trigger.to_state.context.user_id` is
set, so a restore after a restart never fires it) stores
`entry − uncorrected_kwh` in `input_number.tesla_quota_usage_correction` and
stamps `input_datetime.tesla_quota_correction_set` with now.
`sensor.tesla_quota_usage_monthly` adds the correction only while the stamp's
month (`timestamp_custom('%Y-%m')`) equals the current month, clamped ≥ 0.
A month-stamp check was chosen over a reset automation on the 1st, so it
still ends correctly if HA was down at midnight. The stamp boots at 1970,
so a fresh install has no correction. Already-accumulated costs are not
re-priced; quota remaining, the band flag and the active price follow.

**Rules for future agents:**
* Never price charging by multiplying a period's energy by the *current*
  tariff price — always accumulate per delta at the price active then.
* Keep the accumulators' delta logic identical (now four, see Section 26);
  if you change one, change all and re-test the dip, session-restart and
  first-sample cases.
* Never give `tesla_quota_used_this_month`, `tesla_quota_usage_correction`
  or `tesla_quota_correction_set` an `initial:`; and keep the correction
  automation's `user_id` guard.
* Never give the quota toggle or `input_number.tesla_auto_charge_cheap_price`
  an `initial:`; both must boot to the safe value (off / −50) once and then
  persist.
* Price-based charging belongs in Full auto (Section 22). Don't add a
  separate Tariff D charging automation: it would fight Full auto's
  ownership flag and 30-minute gate.
* If dnap.hu changes its JSON, update the `availability:` templates along
  with the `value_template`s, and keep the `| float(70.10)` fallbacks.

### 22. Full Auto Charging (solar- and price-aware charge planner)

**What it is:** an optional mode (`input_boolean.tesla_full_auto_charging`,
boots off) where Home Assistant decides by itself when the car charges at
home. It works in every tariff mode (Off / Tariff A / Tariff D). The user
asked whether Section 21's Tariff D threshold was a sound strategy and
wanted it "full automatic": weigh current solar production, market prices,
the battery level and the weather. Their example: on a cloudy day with only
1–2 kWh of solar (the system peaks at about 5 kW), don't charge during the
day, charge at night at the best price instead. This replaced the Tariff D
threshold automations.

**User decisions behind the design:**
* Solar inputs (all optional, entity IDs typed into `input_text` helpers so
  nothing private is hardcoded, Section 10):
  `input_text.tesla_grid_power_entity` (positive = import),
  `input_text.tesla_pv_power_entity`, `input_text.tesla_solar_forecast_entity`
  (Forecast.Solar `sensor.power_production_now`). The user's inverter names
  are `sensor.inverter_grid_power` / `sensor.inverter_pv_power`.
* Exported solar is worth `input_number.tesla_solar_feed_in_price` (≈5
  Ft/kWh on Hungarian gross billing), so charging from the sun costs that
  much, not 0.
* A daily deadline `input_datetime.tesla_charge_ready_by`; an earlier
  `input_datetime.tesla_next_departure` wins.
* It takes over the car's own plug-in auto-start (the car begins charging
  as soon as it's plugged in).
* "Charge now" overrides it until unplug. The dashboard's Stop pauses it
  until unplug.
* Charger 3-phase 16 A (`input_number.tesla_home_charger_max_amps`,
  `input_select.tesla_home_charger_phases`). The Tesla minimum is 5 A, so
  the lowest charging power is 3.45 kW (3-phase) / 1.15 kW (1-phase).
* Amps change at most every 5 minutes and only by 2 A or more.
* The old threshold became "always charge below this price"
  (`input_number.tesla_auto_charge_cheap_price`, −50 = never).

**Entities** (`configuration.yaml`; inventory in `entities-list.txt` under
"FULL AUTO CHARGING"):
* Settings: the helpers above plus `input_number.tesla_auto_charge_min_soc`
  ("always charge below this battery level"). Reused:
  `tesla_target_charge_limit`, `tesla_battery_capacity_kwh`,
  `tesla_household_monthly_kwh` (base load = kWh/month ÷ 730 h, 0.3 kW if
  unset), `tesla_next_departure`, `tesla_tariff_mode`.
* Internal, automation-managed, no `initial:`:
  `input_boolean.tesla_auto_charge_owned`,
  `input_datetime.tesla_auto_charge_last_switch`,
  `input_datetime.tesla_auto_charge_block_end`,
  `input_boolean.tesla_charge_now_override`,
  `input_boolean.tesla_auto_charge_paused`.
* `rest_command.tesla_dnap_prices` + trigger template
  `sensor.tesla_d_price_forecast`. It reads dnap.hu `ma.json` /
  `holnap.json` into a `slots` attribute of compact `[unix time, gross
  Ft/kWh]` pairs, because the raw files are too big for the 16 KB recorder
  attribute limit. Today's prices are fetched on start-up and every 3 h
  while missing. Tomorrow's are fetched every 30 min from 13:00 to 16:00,
  then hourly, while missing. A miss logs one harmless rest_command 404
  warning (README Troubleshooting). `rest_command` with `response_variable`
  returns `{status, content}` for 4xx too (no exception);
  `continue_on_error: true` is set anyway.
* `sensor.tesla_solar_surplus_power` (every minute) and the statistics
  sensor `sensor.tesla_solar_surplus_power_10m` (10-minute mean). Surplus =
  the car's own draw − grid power. The car's draw (amps setpoint × phases ×
  230 V, while charging or owned at home) is added back so the car doesn't
  "see" its own load and throttle itself down. Fallback without a grid
  sensor: PV − base load.
* `sensor.tesla_auto_charge_plan`, the planner: a trigger template every 5
  minutes and on every input change (state triggers list). State = the
  reason. Attributes: `should_charge`, `amps`, `summary`, `need_kwh`,
  `solar_kwh`, `deadline`, `block_start` / `block_end` (display strings, with
  a day prefix when not today) plus `_ts` versions, `commit_until_ts`,
  `avg_price`, `avg_effective_price`, `grid_only_price`, `est_cost`,
  `price_now`, `surplus_kw`, `solar_forecast`. The icon follows the reason
  (`attributes.icon`, which the Battery tab card shows).
* Automations (`packages/tesla/automations.yaml`):
  `tesla_auto_charge_control`, `_amps`, `_adopt`, `_reset`. Scripts
  (`packages/tesla/scripts.yaml`): `tesla_charge_now`,
  `tesla_charge_stop_manual`.
* Dashboards:
  * Analytics → Settings → 🤖 Full Auto Charging: toggle, Charge now, Live
    Plan table, settings, sensor IDs.
  * Overview → Battery tab: 4.4 status card (tap = toggle, hold = plan
    details) and the 4.5 action button. The button is "Stop charging" →
    `tesla_charge_stop_manual` while charging, "Charge now" when Full auto
    is on, "Start charging" otherwise.
  * The info-grid Automation tile and a badge on the Cost Projections
    tariff card.

**Planner model** (per 15-minute quarter until the deadline):
1. **Price p.** Tariff D: the forecast slot, else the same quarter
   yesterday, else the live price (quarter 0), else the average of the known
   slots. Tariff A: the above-band rate (`market_rate` attribute of
   `sensor.tesla_tariff_a_current_price`). Off: the Default Electricity
   Rate. The discounted band is deliberately ignored. Car kWh inside the
   band push house kWh above the band later in the month, so the marginal
   cost is the above-band price.
2. **Solar.** Per quarter, minus the base load, × 0.8 to be safe. Source
   (`solar_forecast_shape` attribute): **Open-Meteo Solar Forecast** (the
   recommended integration) exposes a real 15-minute profile, attribute
   `wh_period_15m` (Wh per quarter, keyed by the quarter start) on its
   `energy_production_today` / `_tomorrow` sensors (confirmed in
   `rany2/ha-open-meteo-solar-forecast` `sensor.py`). The planner uses that
   (kW = Wh × 4 ÷ 1000) when present: "quarter-hour profile". Without it
   (**Forecast.Solar**, hourly only, no attribute, 12 requests/hour on the
   free plan) it spreads `energy_production_today_remaining` /
   `energy_production_tomorrow` as a sine between `sun.sun` rising and
   setting: "sine curve". The sibling entity IDs are derived from the
   `power_production_now` ID by string replace (a regex requires that name;
   a prefix/suffix such as `_2` is kept). Nowcast: kc = measured PV ÷
   forecast PV now, clamped to 0.3–2, fading linearly back to 1 over 3 h.
   Quarter 0 uses the measured 10-minute surplus. The weather is covered
   because both forecasts include it, and the nowcast corrects it when it's
   wrong. Open-Meteo is better for this: weather-model irradiance, 15-minute
   resolution (a cloud front at noon moves the plan to the morning), no
   request cap. Its numbers depend on the user's setup (kWp, inverter
   capacity); the user's first numbers (30.8 / 38.9 kWh/day for a ~5 kW
   system in October) were too high, so remind them to set the inverter
   capacity. Tested outside HA with a Jinja harness: sunny, cloud front at
   noon and overcast days, profile vs sine.
3. **Need.** need = (target − SoC) % × capacity ÷ 0.9 (charging losses). A
   full-power quarter holds eq = max amps × phases × 0.23 kW × 0.25 h.
   n_full = ceil(need ÷ eq) + 1 (one spare quarter).
4. **Reference ("grid only").** The average effective price of the cheapest
   n_full block. The `best_start` sliding-window macro picks it: ties go to
   the later block, and the last quarter before the deadline stays free.
   "Effective" values the forecast sun inside a full-power block at the
   feed-in price.
5. **Follow the sun.** This applies in a quarter whose surplus is at least
   30 % of the 5 A power (thr) and where p > feed-in. Charging at max(sun,
   5 A) has the blended price fb = (sun × feed-in + grid top-up × p) ÷
   energy. The quarter is followed if fb < 0.95 × reference. Followed energy
   comes off the need.
6. **Grid block for the rest.** N = ceil(rest ÷ eq) + 1, the cheapest
   block. Followed quarters count at their raw price. The block is
   lengthened by the followed energy it overlaps (capped at n_full).
7. **Deadline mode.** If n_full ≥ the quarters left, charge now at full
   power until the deadline.

Why two tiers instead of "the cheapest N quarters": a scattered quarter plan
would start and stop many times, which is flapping. It also can't see the
cloudy-day trap: weak sun with a 5 A minimum mostly means buying daytime
grid power. Comparing the blend against a continuous grid block answers the
user's real question: "is following the sun cheaper than the night block?"

**Decision order** (first match wins):
1. off
2. away (`device_tracker.<car>_location` isn't `home`)
3. unplugged
4. no_data (SoC unknown; keeps charging if owned)
5. override (Charge now, until the car's own charge limit)
6. paused
7. full (SoC ≥ target)
8. min_soc
9. committed (owned and before `block_end`)
10. deadline
11. planned (the block starts now)
12. cheap (price now ≤ cheap price)
13. solar
14. waiting

`should_charge` is true for override, min_soc, committed, deadline,
planned, cheap and solar, plus no_data while owned. `amps` = the solar amps
for solar (floor(surplus ÷ phases ÷ 230 V), between 5 and max), else max.
Solar uses hysteresis:
* Start: live surplus ≥ the 5 A power, or (≥ thr and blend ≤ 0.95 ×
  reference).
* Keep going while owned: down to 0.75 × the 5 A power, or (≥ 0.7 × thr and
  blend ≤ reference).

**Acting on the plan:**
* `_control` has three branches. It never acts on off / away / unplugged /
  no_data.
  * START (should, not owned, not charging, ≥ 1800 s since the last
    switch): owned on, last switch = now, `block_end` = `commit_until_ts`
    (the block end for planned/deadline, now otherwise). Then car charge
    limit = target (skipped for override), amps, `script.tesla_charge_start`
    and a notification (`notification_id: tesla_auto_charging`).
  * STOP (not should, owned, ≥ 1800 s): owned off, last switch, `block_end`
    = now, `script.tesla_charge_stop`, amps back to max.
  * HAND-OFF (already owned, e.g. following the sun, when the planned or
    deadline block begins): raises `block_end` so the block is committed.
* `_amps`: every 5 min (at :45 s), while owned and charging, if
  |want − have| ≥ 2 A.
* `_adopt`: charging goes off → on within 20 min of plugging in. It must
  have been off for 2+ min, to ignore restart blips. Also required: Full
  auto on, not owned, no override, at home. Then: owned on, last switch =
  now − 3600 (so it may stop the session at the next check), `block_end` =
  now.
* `_reset`: ownership ends on unplug, on Full auto off, or when not charging
  ≥ 20 min after the last switch (this also covers a start that never took).
  Unplug clears override and paused. Full auto off clears paused. When
  charging ended by itself, the amps go back to max.

**Ownership and pause:** Full auto only stops sessions it owns (it started
or adopted them). A charge started later by hand isn't stopped. If the user
stops an owned session in the Tesla app, ownership is released after 20
minutes, and the planner may start again after the 30-minute gap. That's why
the dashboard's Stop button calls `script.tesla_charge_stop_manual`, which
pauses Full auto until unplug. Automations must call plain
`script.tesla_charge_stop`; the manual script would pause.

**Anti-flapping:** at most 1 start/stop per 30 min, commitment to the whole
grid block, amps every ≥ 5 min / ≥ 2 A, solar hysteresis, and a plan
recalculated every 5 min. The fixed window automations (Section 7) are
gated off while Full auto is on.

**Testing:** the template was run outside HA in a Jinja harness (HA
filters/globals mocked, a real dnap.hu `holnap.json`) over 43 scenarios:
cloudy, sunny and partial days; Tariff A/D/Off; flat prices (the later block
wins); negative prices; deadline mode; nowcast up and down;
committed/hand-off; override/paused; min_soc; no price data; no solar
entities. Not yet run in a live HA. The main unknowns are trigger-template
`this` handling (guarded) and plan jitter from live PV (bounded by the
hysteresis and the 30-minute gate).

**Rules for future agents:**
* Keep every decision in the plan sensor. The automations only act on
  `should_charge` / `amps` / `commit_until_ts`. Don't add another charging
  automation that bypasses ownership and the 30-minute gate.
* Every new start/stop path must write
  `input_datetime.tesla_auto_charge_last_switch` and respect ≥ 1800 s.
* Never start charging away from home or unplugged.
* When you add a planner input, also add it to the plan sensor's state
  triggers.
* Jinja: loops need a `namespace`. Macro output is a string (`| trim |
  int`). Keep `slots` compact (16 KB recorder attribute limit).
* Write through `number.<car>_charge_limit` / `_charge_current` built from
  `input_text.tesla_car_name`; read through the `vehicle_*` aliases.
* Settings helpers never get `initial:` (Section 11). Fresh-install values
  are each helper's minimum (min SoC 0, cheap −50 = never, max amps 5,
  feed-in 0), the first option (3-phase) and 00:00 (ready by). The README
  tells users to set them.
* Don't drive the car's own Scheduled Charging. Tell users to turn it off in
  the Tesla app; it would fight the planner.

### 23. Analytics Driving Tab — Yearly Charts (and why not `group_by` months)

**What it is:** the Driving tab ends with four "· Yearly" charts (Distance,
Energy used, Electric cost, Fuel cost), one column per month for the last 12
months, replacing the removed Speed/Temperature efficiency charts. Each
header shows YEARLY (this year's total) and MONTHLY (this month), like the
daily cards show TOTAL and DAILY.

**Confirmed constraints (apexcharts-card README):**
* `group_by.duration` "doesn't work for months", so a first attempt with
  `duration: 1month` collapsed everything into one bar. Monthly columns use
  the series `statistics: {type, period: month}` option instead (long-term
  statistics).
* Statistics exist only for entities with a `state_class`. The two monthly
  cost sensors had none and got `state_class: measurement`. This is also the
  likely reason the removed speed/temperature charts hung on "Loading":
  their source had no statistics. Rule: before using `statistics:`, make sure
  the entity has a `state_class` (the unit is not templated, Section 8).
* Type per source: `max` for `measurement` sensors (the monthly sensors
  reset at the month start, so a month's maximum is its total); `state` for
  the `total_increasing` energy sensor (min/max/mean don't exist for it).
* No header sum exists in apexcharts-card (the header shows the last
  value), so the yearly totals are `utility_meter` `cycle: yearly` helpers
  plus template sensors (`tesla_yearly_*`), mirroring the monthly formulas.
  They count from creation, not from 1 January of a past year.

**Rules for future agents:** don't use `group_by` with month durations; never
point a `statistics:` series at a sensor without `state_class`; keep each
yearly sensor's formula in step with its monthly twin.

**Follow-up fixes (Section 23):**
* "Electric cost · Yearly" / "Fuel cost · Yearly" hung on "Loading…" forever:
  the monthly cost sensors had only just got a `state_class`, so they had no
  long-term statistics yet, and apexcharts-card never finishes when a
  `statistics:` series returns nothing (same symptom as the removed
  efficiency charts). Both charts now read sensors that already have
  statistics and calculate the cost in `transform:`. Electric cost is
  `sensor.tesla_monthly_charging_energy` (utility meter, type `state`) ×
  this month's average tariff price (Tariff A/D) or the default rate. Fuel
  cost is `sensor.tesla_monthly_distance` (type `max`) ×
  `sensor.tesla_fuel_cost_per_km`. Past months use today's prices, so they
  are estimates. The `state_class` stays on the cost sensors, because
  removing it would raise a recorder repair. Rule: a `statistics:` series
  must point at an entity that already has long-term statistics.
* "Distance · Yearly" showed August as 207,590 km. `sensor.tesla_monthly_distance`
  computes odometer − `input_number.tesla_odometer_monthly_baseline`, and
  while the baseline was still 0 (before `tesla_odometer_baseline_startup`
  set it), that made the whole odometer one month's distance. The template now
  keeps its previous value while the baseline is 0, and never accepts more
  than 20,000 km in a month. The charts also drop months over 20,000 km.
  Existing bad rows can only be removed with SQL; HA's Statistics tool only
  adjusts `sum` statistics. The README has the `DELETE` statements.
* Per-series `color:` is set on the chart columns, because a `colors:` list
  in `apex_config` didn't line up with the header-only series.

### 24. Dashboard UX + Accuracy Pass (user-friendliness audit, Nov 2026)

**Request:** the user shared screenshots of every tab and asked for a
plan to make the dashboards "100% user friendly, nothing confusing even
for a simple-minded user", then to execute it. Their own findings:
Overview/History look empty on desktop; the Driving *Distance* card
should show a daily average; *Energy efficiency* showed the same 282 for
both header numbers; and header numbers had no "current / last / daily /
monthly" label. The audit found these real bugs too (root causes
confirmed against HA core, apexcharts-card and button-card sources):

* **Range was always the SoC × 4.1 guess.** `sensor.vehicle_battery_range`
  read `sensor.<car>_estimate_battery_range`, and Tesla Fleet's
  `charge_state_est_battery_range` has `entity_registry_enabled_default=False`
  (`tesla_fleet/sensor.py`). The rated `battery_range` is enabled by
  default. The alias now reads `_battery_range` and only falls back to
  the estimate. Symptom: "~213 km" (52 × 4.1) on one card, "213 km" on another.
* **History "Last 7 days: Energy charged 1.97 kWh".** The statistics
  sensor took the 7-day `change` of `sensor.vehicle_charge_energy_added`,
  which restarts at 0 every session. It now uses
  `sensor.tesla_tariff_charging_energy_total` (all kWh, every tariff mode,
  never resets). Rule: a statistics `change` sensor's source must be a
  lifetime counter, never a per-session/per-period one.
* **Flat identical bars (Oct 12–28 on every Driving chart).**
  apexcharts-card's `group_by.fill` defaults to `last` (README: "`last`
  will replace them with the last non-empty state"), so days with no
  history repeated the previous day. Every daily bar series now has
  `fill: 'null'`. Rule: always set `fill: 'null'` on `group_by` bar series
  of daily totals.
* **Only ~10 days of history.** There was no `recorder:` block, so HA's
  default `purge_keep_days: 10` applied: the "30d" history_stats counted 10
  days and the Charging charts started ~Oct 30. The user chose **365 days**
  (Technical Appendix §1), knowing the whole database grows. Purged data
  can't come back; charts fill up over time.
* **Efficiency "average" = today on Mondays.** `sensor.tesla_efficiency_kwh_km`
  used the calendar-week meters (reset Monday 00:00), not a rolling 7 days
  as its comment claimed: on Mondays it equalled today's value, and fell
  back to 0.228 until 5 km were driven. The daily bar sensor also copied
  the average whenever the day had no real drive energy. Now: average =
  (this month + last month real drive energy) / (both months' distance),
  last month only if both values exist; daily bars = real energy only,
  else unknown (no bar). New `sensor.tesla_last_driving_day_efficiency`
  (trigger template on `sensor.tesla_daily_drive_energy`, ≥ 5 km, keeps the
  last value) is the header's second number.
* **Cost Projections far too low.** Monthly was "this month so far",
  annual = that × 12 (on the 9th: 78,864 Ft/year instead of ~625,000).
  New `sensor.tesla_projected_monthly_electric_cost` / `_fuel_cost`: cost
  per day over this month so far (fractional days, min 1) + all of last
  month (if > 0) × 365.25/12. Annual/5-year chain from them.
* **Dog / Camp Mode were fake.** The scripts only did `climate.turn_on`
  + `set_temperature` 20/18 °C. Tesla Fleet's climate entity has
  `preset_modes = ["off", "keep", "dog", "camp"]` (`set_climate_keeper_mode`).
  The scripts now toggle `climate.set_preset_mode`; tiles show On/Off and
  turn green.
* **"Cabin Protect: Not in Fleet API" was false.** `TeslaFleetCabinOverheatProtectionEntity`
  exists (hvac modes off / cool / fan_only), disabled by default. New
  `script.tesla_cabin_protect_toggle`; the tile hides itself (`display:
  none`) until the entity exists. Bio Defense (no HA entity) and Valet Mode
  (no Fleet API) placeholder tiles were removed.
* **Location tap did nothing.** The `url_path` JS called `state_attr()`, a
  Jinja function that doesn't exist in button-card JS. Rule: in `[[[ ]]]`
  use `states[id]?.attributes?.x`, never Jinja helpers.

**UX changes:**
* **Layout:** all six Overview tabs and Analytics History are now
  `type: sections` views (`max_columns` 2, Cost 3, History 3). Mobile keeps
  the exact old order (sections stack in YAML order); desktop gets columns
  instead of one 400 px strip. Custom cards default to full width / auto
  height in a grid section (`DEFAULT_GRID_SIZE = {columns: 12, rows:
  "auto"}`, frontend `compute-card-grid-size.ts`). The conversion was checked
  by loading old and new YAML and asserting the flattened card list of every
  view is identical. Driving/Charging stay masonry (already multi-column);
  Settings stays masonry, but each topic is one `vertical-stack` so a
  heading can't be split from its controls.
* **Every header number is labelled with its period:** Driving uses THIS
  MONTH + PER DAY (AVG) (or PER KM for costs, AVG/TOP THIS MONTH for
  speed, AVERAGE / LAST DRIVING DAY for efficiency); Charging uses NOW /
  THIS MONTH / TODAY; yearly charts THIS YEAR / THIS MONTH. Subtitles say
  what the bars are. New per-day/month sensors: `tesla_average_daily_*`,
  `tesla_monthly_driving_time`, `tesla_drive_sessions_month`,
  `tesla_driving_time_month_raw`, `tesla_average_speed_this_month`,
  `tesla_top_speed_this_month`. Charging "Energy added" bars now come from
  the daily meter (the old per-session max missed multi-session days).
* **Shared templates:** `button_card_templates` at the top of both
  dashboards (`tesla_cost_period`, `tesla_period_summary`) replace 8
  copy-pasted cards. Money uses `Intl.NumberFormat(locale, {style:
  'currency', currency: <input_select.tesla_currency>, min/max fraction 0})`
  everywhere ("6572 Ft", "$6,572"). The old cards mixed "Ft432", "6572 Ft".
* **Clearer tiles:** Schedule → *Next departure* ("Not set" for past/1970
  dates instead of "00:00"); Idles → *Parked for* (time since the last
  drive, `triggers_update: all` so it ticks); Activity = Driving / Charging
  / Asleep / Parked; Automation → *Auto charging* (Full auto / Time window
  23:00–06:00 / Off; tap opens Settings instead of silently toggling);
  Drives/Charges *today*; Battery tab tiles say "Not charging" instead of
  0 A / 0 V; Cost "HOME" → "Charging costs you" (it always included all
  charging) and the always-0 Supercharger / Other rows were dropped.
* **Settings:** regrouped (Currency & units, Wheels & tires, Electricity
  price, Smart Charging, Full auto, Fuel comparison) with shorter text; a
  `subview: true` page `/tesla-analytics/settings-advanced` holds the API
  token refresh, unit-system details, the Supercharging note and the
  notes-only Saved Location Rates (which affect no calculation).

**Testing done:** YAML parse of all files; every `[[[ ]]]` template
compiled and run in Node with mock states taken from the screenshots;
every new/changed Jinja template rendered with a mock HA environment (38
cases: alias fallback, efficiency with/without last month, projections on
the 1st / in March / without last month, trigger sensors keeping values,
script toggles); every `sensor.tesla_*`/`vehicle_*` referenced by the
dashboards resolved against names in `configuration.yaml` (that check
caught `tesla_average_speed_month` vs the real slug
`tesla_average_speed_this_month` — Section 13 again). Not yet run in a
live HA.

**Rules for future agents:**
* Every number in a chart header or tile must say which period it covers.
  Never show two numbers that come from the same source or fallback.
* Never let a fallback silently copy another displayed value (render
  `none` instead, Section 12).
* New `history_stats` windows need recorder history that long; keep
  `purge_keep_days` ≥ the longest window + 1 day.
* Don't add placeholder tiles for features the integration can't do; hide
  tiles whose entity may be disabled instead of showing "not available".
* When adding a Driving/Charging chart, copy an existing one: labelled
  header series (`in_chart: false`), bars with `in_header: false`,
  per-series `color:`, `float_precision`, `fill: 'null'`.
* Before referencing a new template sensor, slugify its `name:` (Section 13).

### 25. Work Zone Pricing (car parked/charging a few houses from home)

**Symptom:** the Tesla app showed the car parked at a neighbouring address
(two houses from home), but the Overview location strip said "At home". The
user had typed both addresses into the Saved Location Rates (Home / Work)
and expected those to define the locations.

**Root cause (confirmed against HA core):** the Tesla Fleet
`device_tracker.<car>_location` only has `latitude`/`longitude`
(`tesla_fleet/device_tracker.py`); there is no reverse geocoding. HA turns
the coordinates into a state with `zone.async_active_zone`: the zones that
contain the point, "sorted by radius and then by distance so that the
smallest and closest zone wins". `zone.home` has a 100 m default radius, so
a spot two houses away is "home". The Saved Location Rates are plain
`input_text`/`input_number` notes with no coordinates; nothing read them.
Side effect: charging there was priced at the home tariff and counted
against the home discounted quota, and Full auto treated it as home.

**User decision:** the car charges there on **someone else's electricity**:
price it at the Work rate and keep Full auto off there.

**Fix:**
* The user creates a small zone (15–20 m, not passive) in the HA UI.
  **Never in YAML**: its coordinates are a private address (Section 10).
  New `input_text.tesla_rate_work_zone` holds its entity ID (no `initial:`).
* New `sensor.tesla_location_charging_price`: `home` →
  `sensor.tesla_active_charging_price`; tracker state equal to the
  `friendly_name` of the Work zone → `input_number.tesla_rate_work_per_kwh`;
  else the default rate. Attribute `location` = home / work / away. A
  device_tracker in a non-home zone has the zone's *name* as state, so the
  match is on `friendly_name`, not the entity ID. `zone.home` and invalid
  IDs are ignored.
* `sensor.tesla_tariff_charging_cost_total` (state and `last_price`) prices
  each kWh with it. The delta rules are unchanged.
* The seven electric-cost sensors (daily, weekly, 7d, monthly, previous
  month, yearly, per km) and the "Electric cost · Yearly" chart no longer
  branch on tariff mode: Off used `energy × default rate`, which ignored
  location. The accumulator already ran in every mode and prices home at
  the default rate when the tariff is Off, so home/away results are
  unchanged; only Work-zone charging and default-rate changes differ (past
  kWh keep their price, as in Section 21).
* Nothing else needed changing: Full auto (plan sensor `away`, `_adopt`),
  `sensor.tesla_home_charging_energy_total` (quota) and the solar surplus
  already require `is_state(tracker, 'home')`.
* UI: the Work Zone + Work Rate fields are on Settings → ⚡ Electricity
  Price (the Work rate is no longer notes-only); "Price where the car is
  now" row in the Live Tariff Status table; the location strip shows the
  zone name plus "charging here uses the Work rate". The strip used to
  title-case zone names with `/\b\w/g`, which breaks accented names
  ("Kertész" → "KertéSz"); names are now shown as typed.

**Not changed:** the 🌙 Smart Charging window automation still doesn't
check the location (documented in the README). Past charging is not
re-priced.

**Tested** with a Jinja harness: home / Work zone / not_home / other zone;
empty, `zone.home`, missing and mixed-case Work Zone values; the
accumulator adding 10 kWh at the Work rate; all seven cost sensors giving
identical results in Off and Tariff A mode; the location label with an
accented zone name.

**Rules for future agents:**
* Location logic must use zones (`device_tracker` state), never free-text
  location names.
* Never commit zone coordinates or other address-derived values.
* Any new place-dependent price goes into `sensor.tesla_location_charging_price`,
  not into individual cost sensors.
* Don't reintroduce tariff-mode branches in cost sensors: price
  differences belong in the accumulator.

**Follow-up: "away, default rate" while parked at the Work zone.** The user
created `zone.work` (small radius, pin on the neighbour's plot) and set
**Work Zone** = `zone.work`. The car's GPS point (the Overview location strip →
Google Maps) appeared to be at the kerb, between the Home and Work circles. The Live
Tariff Status table showed "away, default rate". The template was correct.
Confirmed in HA core: `device_tracker/entity.py` `_async_update_zones` →
`zone.async_in_zones` puts a point in a zone only if distance to the centre <
radius (GPS accuracy 0 for Tesla Fleet), and picks the **smallest** non-passive
containing zone. It runs on every state write, and Tesla Fleet writes on every
600 s vehicle poll, also while the car sleeps (`tesla_fleet/entity.py`
`_handle_coordinator_update`, `coordinator.py` returns cached data). So a zone
created in the UI applies within ~10 minutes; `homeassistant.update_entity` on
the tracker forces it (the free `vehicle()` call, no wake). Fix (user side,
README Step 1 now says it): put the pin where the car stands, not on the house,
and use a radius of about 20–25 m (the original 15–20 m advice was too tight for
kerb parking and GPS drift). Keep it smaller than Home if inside the Home circle,
and off the home parking spot. README Troubleshooting has a Developer Tools
template (tracker state, `in_zones`, distance to the Work/Home centres vs radius,
passive).
**Rule:** when a zone isn't recognised, check `in_zones` and the
distance-vs-radius numbers first, before changing the price template.

### 26. Battery Tab "Charging price" Card (price here + session cost)

**Request:** show the current/session charging price and the location/zone
on the Overview → Battery tab.

**What was added:**
* `sensor.tesla_charging_session_cost`, a trigger template in the same block
  as the other `sensor.vehicle_charge_energy_added` accumulators (Section
  21). It uses the same delta rules and the same price
  (`sensor.tesla_location_charging_price`, Section 25), but restarts on a new
  session (value below half of `last_energy_kwh`). The first sample ever
  prices the whole session so far at the current price (an estimate, only
  right after installing). Attributes: `last_energy_kwh` (session kWh),
  `started`, `location` (home/work/away), `zone`. No `state_class`: it
  resets every session and isn't needed in long-term statistics. Unit
  hardcoded `"Ft"` (Section 8).
* Battery tab card "4.2b" (top of the second section): zone and price
  source (tariff source attribute at home, "Work rate", "Default rate"),
  price per kWh now, and the session cost with kWh, average price, start
  time and place ("This charging session" while charging, "Last charging
  session" otherwise). Numbers use the currency locale. Tap → Settings
  (prices); hold → more-info of the session sensor.

**Tested:** Jinja harness (first sample, rising, small dip, new session,
rising from 0, attributes) and the card's JS in four cases (home charging,
Work zone charging, away not charging, fresh install with no data).

**Rule:** if you change the delta rules, change all four accumulators on
`sensor.vehicle_charge_energy_added` together (home energy, tariff energy,
cost total, session cost), and the session split in the Analytics
"Charging sessions" chart (Section 27).

### 27. Analytics Charging Tab — "Charging sessions" Chart (last 10 sessions)

**Request:** a chart of the kWh added in each of the last ~10 charging
sessions (as many as fit without crowding).

**Design (no new entities):** the chart's first series has an async
`data_generator` (apexcharts-card runs it as an `AsyncFunction`, see
`src/graphEntry.ts` `_generateData`). It calls
`hass.callWS({type: 'history/history_during_period', …})` for the last
180 days of `sensor.vehicle_charge_energy_added` and
`device_tracker.<car>_location` (`minimal_response`, `no_attributes`,
`significant_changes_only`). With `minimal_response` HA only returns rows
where the state changed, compressed (`s`, `lu`, `lc`); the code uses
`lc ?? lu` (seconds). Sessions are split with the accumulators' rules:
first sample or a value below half of the previous one → new session;
a rise → session kWh/end time; small dip → ignored. The oldest sample
is only kept if it rises (it may be a session that ended before the
history starts), and sessions under 0.1 kWh are dropped. The start time
is the first rise, so it can be up to one poll late. Place = tracker
state at the session end (home → Home, not_home → Away, else the zone
name as typed). Reading history was chosen over a new template sensor with
a sessions attribute: it shows past sessions immediately (no back-fill
problem) and adds nothing to the recorder.

**Why the bars aren't on a time axis:** on a datetime axis apexcharts sizes
columns by the smallest gap between points, so two sessions on one day
made every bar a hairline. The bars are on 10 evenly spaced slots instead:
`xaxis.type: numeric` (apex_config is deep-merged over the card's default
`datetime`), `tickAmount: 11`, slot k at `start + (k + 1) × span / 11`.
The card sets `xaxis.min/max` to the same `start`/`end` it passes to the
generator, so ticks land on the bars. Always 10 slots (empty ones `null`),
otherwise a few sessions render as thin bars. The x-label formatter
(`EVAL:`) maps a tick back to its slot with `opts.w.globals.minX/maxX` and
returns a two-line `[day, month]` label, which fits 10 bars at phone width.
Labels and the custom tooltip (time span, place, kWh; empty for empty
slots) read `window.teslaChargeSessions`, which the generator fills.
`graph_span` (11d) only sets the slot spacing, not the period shown.

**Header:** LAST SESSION and AVERAGE (LAST 10). They're header-only series
whose generators `await window.teslaChargeSessions.ready`. apexcharts-card
starts the series in order and each generator runs synchronously up to its
first `await`, so the Bars series must stay **first** to publish the
promise before the header series read it.

**Tested** with the real apexcharts-card v2.2.3 bundle in headless Chromium
(mock `hass` + generated history: resets, noise dips, unknown gaps, work /
away places) at 400 px and 600 px: 12 sessions (oldest 2 dropped, labels
aligned, tooltips right), 2 sessions (right-aligned, normal bar width),
none (empty chart, no errors), hover on an empty slot (no tooltip).

**Rules for future agents:**
* Keep the session split in step with the accumulators (Section 26 rule).
* Keep the Bars series first, and keep its `slots` array aligned with the
  returned data points (the formatter and tooltip index into it).
* Don't switch this chart back to a datetime axis or drop the null padding.


### 28. Tires Tab — Combined Pressure Card (status grid + zoned chart)

**Request:** recreate a Tessie-style tire layout: the recommended cold
pressure, a 2×2 grid of tire tiles (round icon, label, value) whose icon
turns into a warning or danger icon by pressure, and a 30-day chart with
coloured pressure zones, all in **one card**. The top-down car image with
the pressure numbers stays as its own card.

**What was built** (`dashboards/tesla-overview.yaml`, Tires view, "5.3"):
one `custom:button-card` with three custom fields: `head` (recommended
pressure + warm-tire hint), `tires` (2×2 HTML grid) and `chart` (a nested
`custom:apexcharts-card`). The old markdown notice and the old pair of
`conditional` bar/psi line charts were removed.

**Zones** are relative to `input_number.tesla_recommended_tire_pressure`
(rec), matching the Tab 5 spec at rec = 2.9 bar: unsafe > rec + 0.6,
harsher ride rec + 0.2 … + 0.6, optimal rec − 0.4 … + 0.2, reduced handling
rec − 1.0 … − 0.4, unsafe < rec − 1.0. Axis rec − 1.3 … rec + 0.9 as soft
bounds (`~`), so a reading outside them still shows. The values live once
in the button-card `variables.tz` object; the tile icons and the chart
annotations both read it. Tile icons: `mdi:check` green, `mdi:alert` amber
(harsher or reduced), `mdi:alert-octagon` red (unsafe, or the Tesla
`binary_sensor.vehicle_tyre_pressure_warning_*` is on), `mdi:help` grey
(no reading).

**How it works / confirmed constraints:**
* button-card evaluates `[[[ ]]]` templates inside a custom field's `card:`
  config (`_objectEvalTemplate` in `button-card.ts`), and only passes a
  new config to the nested card when the evaluated config changed
  (`deepEqual`). Templates may return objects/numbers, so `annotations:`,
  `yaxis` min/max, `transform:` and `float_precision` are templated; psi
  uses `× 14.5038`.
* apexcharts-card v2.2.3 keeps the old annotations when `setConfig` is
  called again (tested), so `chart:` has `force_recreate: true`. Pressure
  updates don't change the config, so they never rebuild the chart; only a
  recommended-pressure or unit change does.
* Bands are ApexCharts `annotations.yaxis` ranges (`y`/`y2`), boundaries
  are dashed line annotations, and the centred labels are transparent line
  annotations (`label.position: center`, `offsetY: 7`); ApexCharts draws a
  label at its annotation's top edge, hence the separate label lines.
  `annotations.position: back` keeps the tire lines on top.
* The y-axis is hidden with the card-level `yaxis: - show: false` (an
  `apex_config: {show: false}` under it was ignored).
* `triggers_update` lists every entity the templates read, so the nested
  chart also gets new `hass` when a pressure changes.

**Tested** with the real button-card and apexcharts-card v2.2.3 bundles in
the VS Code browser (mock `hass`, 30 days of mock history via
`callApi('GET', 'history/period/…')`, which v2.2.3 uses) at 400 px: metric
at 2.9 bar (all checks, zones 3.5/3.1/2.5/1.9), rec 3.1 (zones 3.7/3.3/2.7/
2.1; 2.40 → warning, 3.75 → danger, Tesla warning → danger), US Imperial
(42 psi, zones 51/45/36/28), an unknown reading (`?`, "—"), and a pressure
update (same chart element, no rebuild).

**Rules for future agents:**
* Keep the zone offsets only in `variables.tz`.
* Keep `force_recreate: true` on the nested chart, and keep pressure
  values out of the nested chart config, or it rebuilds on every update.
* Add any new entity a template reads to `triggers_update`.

### 29. Home Energy Flows (W split + kWh meters) and Daily Report

**Request:** split grid/battery power into import/export and
charge/discharge, add solar and home consumption, daily kWh totals and a
midnight notification. The pasted snippet had these problems for this system:
* **Sources.** It read `sensor.grid_power`, `sensor.battery_power`,
  `sensor.pv_power` (and `inverter_pv_power` in one place). The real entities
  (see `dashboards/ha-custom-home-dash.yaml`) are `sensor.inverter_*_power`.
* **Battery sign.** The snippet assumed + = charging. The user confirmed their
  `sensor.inverter_battery_power` is **negative while charging**, so charge =
  `-p` when p < 0 and discharge = `p` when p > 0. Grid: + = import.
* **entity_id comes from `name:`** (Section 13). `name: "Grid Import"` would
  create `sensor.grid_import`, so `sensor.grid_import_power` (read by Home
  Consumption) would never exist. Names now end in "Power".
* **`utility_meter` on a W sensor sums watts, not kWh.** Meters read new
  `platform: integration` kWh sensors (`*_energy`, same pattern as the Deye
  charger). The report's `sensor.daily_*` IDs are the meter keys.
* **Midnight race.** The meters reset at 00:00:00. The report runs at
  00:00:30 and reads each meter's `last_period`.
* **`message: >` folds lines into one**; `|` is used. Markdown `**` isn't
  rendered by mobile_app notifications, so it was dropped.
* `float(0)` on a missing source reads as 0 W and skews the integrals, so
  `availability:` is used. Home consumption is clamped at 0.
* `notify.mobile_app_your_phone` is a placeholder (Section 10): replace it.

**Rules:** keep the sign conventions in the comment above the template
block; if the inverter or its entity names change, edit only those source IDs.
