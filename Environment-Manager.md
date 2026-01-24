#### Page Sections:

- [Hardware Config](#---hardware-config)
- [Parameter Config](#---parameter-config)
- [Drying Data Setup](#---drying-data-setup)
- [MMU_HEATER Command](#---mmu_heater-command)
- [Single-Heater Mode Operation](#---single-heater-mode-operation)
- [Per-Gate Heater Mode Operation](#---per-gate-heater-mode-operation)
  - [Power Management Queue](#-power-management-queue)
  - [Per-Gate Cancellation](#-per-gate-cancellation)
  - [Raw Per-Gate Heater Control](#-raw-per-gate-heater-control)
- [Venting Macro](#---venting-macro)
- [Spool Rotation](#---spool-rotation)
- [Status Variables](#---status-variables)
- [Troubleshooting](#---troubleshooting)

Happy Hare includes an **MMU Environment Manager** that can control one heater (shared enclosure) or multiple heaters (one per gate) and provides a managed **filament drying cycle**. Drying can terminate on time or (if the sensor supports it) humidity. During drying the manager can optionally call a **venting macro** and, if an **eSpooler** is fitted, periodically rotate spools.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Hardware Config

Two setups are supported:

1. **Single-heater / shared enclosure**  
   A single heater warms a shared chamber; a single environment sensor provides temperature (and optionally humidity).

2. **Per-gate heaters (e.g. the module EMU MMU design)**  
   Each gate has its own heater and environment sensor. A basic “power management” queue limits the number of simultaneously active heaters.

### `mmu_hardware.cfg`

#### 1) Single-heater mode (typical)

Configure a heater and an environment sensor:

```ini
# Fullname of environment sensor for MMU filament storage (displays temp and humidity in UI). Leave empty if sensor is not fitted
# Polls for "temperature" and "humidity"
# E.g. If you have a section like this: [temperature_sensor MMU_enclosure]
#      Set: environment_sensor: temperature_sensor MMU_enclosure
environment_sensor: temperature_sensor mmu_environment

# Name of filament heater if available. Leave empty if heater is not fitted
filament_heater: mmu_heater
```

#### 2) Per-gate heater mode

Configure a list of heaters and sensors, one per gate, plus a concurrency limit:

```ini
# PER-GATE heaters and environment sensors. Some modular MMU designs have per-gate control (e.g. EMU). For this type of MMU, leave
# 'environment_sensor' and 'filament_heater' empty and define a list of heaters and sensors here. Note the length of the list must
# match the number of gates. Empty entries may be left blank if a gate has no heater/sensor.

environment_sensors: temperature_sensor env_0, temperature_sensor env_1, temperature_sensor env_2, temperature_sensor env_3

filament_heaters:                      # Comma separated list of heater names

max_concurrent_heaters: 1              # Limit the number of simultaneous heaters that can operate to prevent overloading available power

filament_heaters: heater_generic mmu_heater_0, heater_generic mmu_heater_1, heater_generic mmu_heater_2, heater_generic mmu_heater_3

# Limit the number of simultaneously active heaters (power/PSU protection)
max_concurrent_heaters: 2
```

> [!NOTE]  
> - Per-gate mode requires both `filament_heaters` and `environment_sensors` to be present. If either list is missing, the manager uses single-heater mode.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Parameter Config

### `mmu_parameters.cfg`

The manager uses the following parameters. Defaults are generally good starting points.

```yaml
# Heater / Environment Management ------------------------------------------------------------------------------------
# ██╗  ██╗███████╗ █████╗ ████████╗███████╗██████╗
# ██║  ██║██╔════╝██╔══██╗╚══██╔══╝██╔════╝██╔══██╗
# ███████║█████╗  ███████║   ██║   █████╗  ██████╔╝
# ██╔══██║██╔══╝  ██╔══██║   ██║   ██╔══╝  ██╔══██╗
# ██║  ██║███████╗██║  ██║   ██║   ███████╗██║  ██║
# ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝
#
heater_default_dry_temp: 45             # Default drying temperature if filament type is not matched in drying_data
heater_default_dry_time: 300            # Default drying cycle time in minutes
heater_default_humidity: 25             # Default humidity % goal. Drying will terminate if this value is reached
heater_vent_macro: _MMU_VENT            # Name of macro to periodicaly call during drying cycle
heater_vent_interval: 0                 # Interval in minutes to call heater_vent_macro during drying cycle, 0=disable venting
heater_rotate_interval: 5               # Interval in minutes to rotate filament (requires eSpooler and filament end attached to spool)

# Drying data for MMU_HEATER DRY=1 command in form (material type is case insensitive):
#   'filament_type': (temp, drying_time_mins)
#
#   (Careful with formatting of this line - reformatting will break upgrade logic)
#
drying_data: { 'pla': (45, 300), 'pla+': (55, 300), 'petg': (60, 300), 'tpu': (55, 300), 'abs': (70, 300), 'abs+': (75, 300), 'asa': (65, 300), 'nylon': (75, 600), 'pc': (75, 600), 'pva': (75, 600), 'hips': (75, 600) }
```

> [!NOTE]  
> - Venting and rotation are only active **during a drying cycle** and not just with heater activated.
> - Venting requires the user to complete the venting macro based on the supplied template
> - Rotation is only available if eSpooler is fitted to MMU

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Drying Data Setup

The `drying_data` table defines recommended temperature and time per material. Keys are treated case-insensitively (internally normalized to uppercase). This table gives the drying functionality some power but also safeguards: Loaded filaments types are compared to this table and the optimum temperature and duration are calculated. In most MMU designs with shared enclosure this will pick the lowest common denominator but in advanced module designs like the EMU, per-gate heating can be different. Read more about this later.

### Example `drying_data`

```yaml
drying_data: "{'PLA': (45, 240), 'PETG': (55, 300), 'NYLON': (65, 480)}"
```

- Values are `(temperature_C, time_minutes)`
- Missing materials fall back to `heater_default_dry_temp` and `heater_default_dry_time`

To print the configured table at runtime:

```yaml
MMU_HEATER DRYING_DATA=1
```

You are free to extend the supplied default table if you use other filament types.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) MMU_HEATER Command

The `MMU_HEATER` command controls heater(s) and manages drying cycles.

Execute without arguments to display the current status.
<br><br>


### Syntax

```text
> MMU_HEATER HELP=1 

MMU_HEATER: Control MMU heater(s) and filament drying cycle
└ STOP            = [0|1] Turn off heater and drying cycle
└ DRY             = [0|1] Disable/enable filament heater for filament drying cycle
└ TIMER           = #(mins) Force drying time
└ TEMP            = #(degrees) Force temperature
└ HUMIDITY        = % Terminate drying when humidty goal is reached
└ GATES           = x,y Gates to control ONLY IF MMU has per-gate heaters/dryers
└ ROTATE          = [0|1] Rotate spool (requires eSpooler and explicit GATES)
└ DRYING_DATA     = [0|1] Dump configured drying data for filament types
└ VENT_INTERVAL   = #(mins) How often to call 'vent' macro in drying cycle
└ ROTATE_INTERVAL = #(mins) How often to rotate spools when drying (requires eSpooler)
└ (no parameters for status report)
```

### Parameters

- **STOP** – Stop drying and turn off heater(s). In per-gate mode, `GATES=` cancels only those gates.
- **DRY** – Start a drying cycle.
- **TEMP** – Override temperature for a cycle, or set raw heater temperature (no managed cycle).
- **TIMER** – Override drying time.
- **HUMIDITY** – End the drying cycle early once humidity <= target (if sensor supports humidity).
- **GATES** – In per-gate mode selects which gates to control or dry. Required for `ROTATE=1`.
- **VENT_INTERVAL** – Override the configured vent interval for this drying cycle.
- **ROTATE** – Enable periodic eSpooler rotation during drying (if eSpooler is fitted).

### Status report

Calling `MMU_HEATER` with no parameters prints a status report (drying state, temps/humidity, per-gate state in per-gate mode, venting/rotation state when applicable).

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Single-Heater Mode Operation

Single-heater mode is used when `filament_heater` + `environment_sensor` are configured (and per-gate lists are not).

### Start a drying cycle

```yaml
MMU_HEATER DRY=1
```

- If `TEMP` is not specified, the manager selects a recommended temperature/time from `drying_data` based on current gate materials.
- Recommended behavior is typically: **lowest safe temp** across selected materials, and **longest time** across selected materials.

Override defaults:

```yaml
MMU_HEATER DRY=1 TEMP=50 TIMER=240 HUMIDITY=12
```

### Stop a drying cycle

```yaml
MMU_HEATER STOP=1
```

### Early termination (humidity)

If the configured environment sensor supports humidity, drying can end early once `humidity <= HUMIDITY`.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Per-Gate Heater Mode Operation

Per-gate mode is used when both `filament_heaters` and `environment_sensors` lists are configured.

### Start a per-gate drying cycle

```yaml
MMU_HEATER DRY=1 GATES=0,2,3
```

- Each gate uses its own recommended temperature/time from `drying_data` unless overridden.
- If `TEMP` is specified, it overrides temperatures for all selected gates.
- Each gate monitors humidity from its own environment sensor (if available).

### Gate selection default

If `GATES` is not supplied, the manager defaults to **all non-empty gates**.

> [!NOTE]  
> - When using `ROTATE=1`, you must explicitly supply `GATES=`.

<br>

### ![rgb](resources/rgb.png) Power Management Queue

If `max_concurrent_heaters` is less than the number of gates being dried, the manager:

- Starts drying on up to `max_concurrent_heaters` gates
- Queues remaining gates
- Starts the next queued gate when an active gate completes

This means the **total wall-clock time** may be longer than a single-gate timer.

<br>

### ![rgb](resources/rgb.png) Per-Gate Cancellation

To cancel only specific gates during an active per-gate cycle:

```yaml
MMU_HEATER STOP=1 GATES=1,3
```

- Active gates: heater turned off immediately and marked done
- Queued gates: removed from queue and marked done

If all selected gates are completed/cancelled, the overall cycle ends automatically.

<br>

### ![rgb](resources/rgb.png) Raw Per-Gate Heater Control

To directly set per-gate heater targets (not a managed drying cycle):

```yaml
MMU_HEATER TEMP=45 GATES=0,1
```

Behavior when a managed cycle is running:
- If a gate is **queued**, only the target is updated; the heater is not turned on until the gate becomes active.
- If a gate is **active**, the heater is updated immediately.
- If a gate is not part of the current cycle, it is set immediately.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Venting Macro

Venting is optional and runs **only during a drying cycle**.

Enable by setting:

- `heater_vent_macro`
- `heater_vent_interval > 0`

Or override for a single run:

```yaml
MMU_HEATER DRY=1 VENT_INTERVAL=10
```

Behavior:
- Single-heater mode: macro runs with no args
- Per-gate mode: macro runs with `GATES=<currently active gates>`

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Spool Rotation

The manager can optionally rotate spools during drying if an **eSpooler** is fitted and the cycle is started with `ROTATE=1`.

### Enabling rotation

```yaml
MMU_HEATER DRY=1 ROTATE=1 GATES=1,3
```

Rules:
- `GATES=` must be explicitly provided when `ROTATE=1`
- On start, the manager **warns** if any specified gates are not EMPTY (drying still proceeds)
- Every `heater_rotate_interval` minutes, the manager:
  - re-checks the current gate status
  - rotates only gates that are EMPTY at that moment (supports dynamic transitions to EMPTY)

> [!IMPORTANT]  
> Filament must be removed from the MMU inlet and fastened to the spool. Rotation is only safe when the gate is EMPTY.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Status Variables

The manager exports structured status values for UI/clients:

- `drying_cycle` – boolean: in drying cycle or not
- `drying_per_gate` – boolean: true if per-gate heaters are configured
- `drying_active_gates` – list[int]: gates currently active (heaters on)
- `drying_pending_gates` – list[int]: gates queued
- `drying_completed_gates` – list[int]: completed/cancelled gates

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Troubleshooting

### Humidity is always missing / None
- The environment sensor may not support humidity, or humidity chip object may not be present.
- Drying will still run using time, but humidity early-termination will not occur.

### Venting does not run
- `heater_vent_macro` is blank, or `heater_vent_interval` is `0`.
- If venting is enabled, check logs for macro errors.

### Drying takes longer than expected in per-gate mode
- Gates may be queued due to `max_concurrent_heaters`.
- Total time = sum of per-gate timers when fully serialized by the queue.

### Rotation does not occur
- eSpooler not fitted (`has_espooler()` false), or
- `ROTATE=1` not used, or
- gates were not EMPTY at rotation tick (rotation only applies to EMPTY gates).
