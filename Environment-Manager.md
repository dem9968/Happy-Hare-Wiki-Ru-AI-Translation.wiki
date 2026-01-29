#### Page Sections:

- [Hardware Config](#---hardware-config)
- [Parameter Config](#---parameter-config)
  - [Drying Data Setup](#-drying-data-setup)
- [MMU_HEATER Command](#---mmu_heater-command)
- [Single-Heater Mode Operation](#---single-heater-mode-operation)
- [Per-Gate Heater Mode Operation](#---per-gate-heater-mode-operation)
- [Venting Macro](#---venting-macro)
  - [Example macro](#-example-macro)
- [Spool Rotation](#---spool-rotation)
- [Printer Variables](#---printer-variables)
- [Troubleshooting](#---troubleshooting)

Happy Hare includes an **MMU Environment Manager** that can control one heater (shared enclosure) or multiple heaters (one per gate) and provides a managed **filament drying cycle**. Drying can terminate based on a timer or (if the sensor supports it) humidity goal. During drying the manager can optionally call a **venting macro** and, if an **eSpooler** is fitted, periodically rotate spools -- converting your MMU into a forbidible filament dryer!

<br>

> [!WARNING]
> This functionality provides the ability to keep heaters powered for a long period of time. Always exercise caution when using to ensure no malfunction occurs - you don't want your MMU to melt or anything worse!

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Hardware Config

Two setups are supported:

1. **Single-heater / shared enclosure**  
   A single heater warms a shared chamber; a single environment sensor provides temperature (and optionally humidity).

2. **Per-gate heaters (e.g. the modular EMU MMU design)**  
   Each gate has its own heater and environment sensor. A basic “power management” queue limits the number of simultaneously active heaters.

### `mmu_hardware.cfg`

#### 1) Single-heater mode (typical)

Configure a heater and an environment sensor:

```yml
# Full name of environment sensor object for MMU filament storage (displays temp and humidity in UI).
# Leave empty if sensor is not fitted. Polls for "temperature" and "humidity"
# E.g. If you have a section like this: [temperature_sensor MMU_enclosure]
#      Set: environment_sensor: temperature_sensor MMU_enclosure
environment_sensor: temperature_sensor mmu_environment

# Full name of filament heater object. Leave empty if heater is not fitted
# E.g. If you have a section like this: [heater_generic MMU_heater]
#      Set: filament_heater: heater_generic MMU_heater
filament_heater: heater_generic mmu_heater
```

#### 2) Per-gate heater mode (e.g. EMU design)

Configure a list of heaters and sensors, one per gate, plus a concurrency limit:

```yml
# PER-GATE heaters and environment sensors. Some modular MMU designs have per-gate control (e.g. EMU). For this type of MMU, leave
# 'environment_sensor' and 'filament_heater' empty and define a list of heaters and sensors here. Note the length of the list must
# match the number of gates. Leave this settings empty if defining a single sensor/heater.
environment_sensors:                    # Comma separated list of full environment sensor object names
filament_heaters:                       # Comma separated list of full heater object names
max_concurrent_heaters: 1               # Limit the number of simultaneously active heaters (power/PSU protection)
```

> [!IMPORTANT]  
> Configure only a single heater/sensor or per-gate heater/sensor. Configuring both will result in an config error.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Parameter Config

### `mmu_parameters.cfg`

The manager uses the following parameters. Defaults are generally a good starting point.

```yaml
# Heater / Environment Management ------------------------------------------------------------------------------------
# ██╗  ██╗███████╗ █████╗ ████████╗███████╗██████╗
# ██║  ██║██╔════╝██╔══██╗╚══██╔══╝██╔════╝██╔══██╗
# ███████║█████╗  ███████║   ██║   █████╗  ██████╔╝
# ██╔══██║██╔══╝  ██╔══██║   ██║   ██╔══╝  ██╔══██╗
# ██║  ██║███████╗██║  ██║   ██║   ███████╗██║  ██║
# ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝
#
heater_max_temp: 70                     # Absolute max heater setting to protect the MMU enclosure construction (adjust to match material)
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
> - Venting and spool rotation are only active **during a drying cycle** and not just with heater activated.
> - Venting requires the user to complete the venting macro based on the supplied template
> - Rotation is only available if eSpooler is fitted to MMU

<br>

### ![rgb](resources/rgb.png) Drying Data Setup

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


### Syntax and Parameters

```text
> MMU_HEATER HELP=1 

MMU_HEATER: Control MMU heater(s) and filament drying cycle
└ STOP            = [0|1] Turn off heater and drying cycle
└ DRYING_DATA     = [0|1] Dump configured drying data for filament types
└ DRY             = [0|1] Disable/enable filament heater for filament drying cycle
└ TIMER           = #(mins) Force drying time
└ TEMP            = #(degrees) Force temperature
└ HUMIDITY        = % Terminate drying when humidty goal is reached
└ GATES           = x,y Gates to control ONLY IF MMU has per-gate heaters/dryers
└ ROTATE          = [0|1] Rotate spool (requires eSpooler and explicit GATES)
└ ROTATE_INTERVAL = #(mins) How often to rotate spools when drying (requires eSpooler)
└ VENT_INTERVAL   = #(mins) How often to call 'vent' macro in drying cycle
└ (no parameters for status report)
```

More details:
- **STOP** – Stop drying and turn off heater(s). In per-gate mode, `GATES=` cancels only those gates.
- **DRY** – Start a drying cycle. Most other parameters are to qualify this
- **TEMP** – Override automatic temperature for a cycle, or set raw heater temperature (no managed cycle).
- **TIMER** – Override automatic filament drying time.
- **HUMIDITY** – End the drying cycle early once humidity <= target (overrides `heater_default_humidity`)
- **GATES** – In per-gate mode selects which gates to control (dry or stop). Required for `ROTATE=1`.
- **ROTATE** – Enable periodic eSpooler rotation during drying (if eSpooler is fitted). `GATES` must be specified.
- **ROTATE_INTERVAL** – Override the configured `heater_rotate_interval` timer for this drying cycle
- **VENT_INTERVAL** – Override the configured `heater_vent_interval` timer for this drying cycle.

### Status report

Calling `MMU_HEATER` with no parameters prints a status report (drying state, temps/humidity, per-gate state in per-gate mode, venting/rotation state when applicable). E.g.
```
> MMU_HEATER
Not in drying cycle and heater is off
```
or if in single heater drying cycle:
```
> MMU_HEATER
MMU is in filament drying cycle:
Drying filaments in gates: 1,2,6,7
Cycle time: 4 hours (remaining: 3 hours 46 minutes)
Target humidity: 25.5% (current: 63.6%)
Drying temp: 55.0°C (current: 48.3°C)
Venting operational (runing macro _MMU_VENT every 15 minutes, next in 11 minutes)
Spool rotation enabled (every 5 minutes, next in <1 minute)
```

with per-gate heaters, additional status will be reported, for example:
```
...
Per-gate dryer mode (max concurrent heaters: 3). Humidty target 25.5%
Gate 1: (timer complete, final humidity: 22.3%)
Gate 2: Drying ABS 27.3°C (target 65.0°C), humidity 62.9%, 1 hour 1 minute remaining
Gate 5: Drying PLA 27.3°C (target 45.0°C), humidity 63.1%, 1 hour 1 minute remaining
Gate 6: Drying PETG 27.3°C (target 55.0°C), humidity 63.6%, 13 minutes remaining
Gate 7: (queued waiting for heater slot, PLA target 45.0°C)
Gate 8: (queued waiting for heater slot, ABS target 65.0°C)
```

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Single-Heater Mode Operation

Single-heater mode is used when `filament_heater` + `environment_sensor` are configured (and per-gate lists are not). This is the most common setup for MMU designs with a shared heated enclosure.

### Simple heater control

```yaml
MMU_HEATER TEMP=50
```

- This simply sets the heater temperature and if in a drying cycle it adjusts that currently in use.
- CAUTION: If not in a drying cycle there is no automatic off, so use `MMU_HEATER TEMP=0`, `MMU_HEATER STOP=0` or other heater controls to switch off.

### Start a drying cycle

```yaml
MMU_HEATER DRY=1
```

- If `TEMP` is not specified, the manager selects a recommended temperature/time from `drying_data` based on current gate materials.
  - This is the **lowest safe temp** across selected materials, and **longest time** across selected materials in gates that are **not empty**.
- If a gate is empty then filament data is ignored
- If a gate doesn't have a filament type defined in the [gate map](Tool-and-Gate-Maps#---gate-map) then the default `heater_default_dry_temp` and `heater_default_dry_time` will be assumed.

Override defaults:

```yaml
MMU_HEATER DRY=1 TEMP=50 TIMER=240 HUMIDITY=12
```

### Stop a drying cycle

```yaml
MMU_HEATER STOP=1
```

### Early termination (humidity)

If the configured environment sensor supports humidity, drying will end early once `humidity <= HUMIDITY`.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Per-Gate Heater Mode Operation

Per-gate mode is used when the MMU has a heater and senser per gate with separate spool enclosures. In this case both `filament_heaters` and `environment_sensors` lists must be configured in `mmu_hardware.cfg`.

### Start a per-gate drying cycle

```yaml
MMU_HEATER DRY=1 GATES=0,2,3
```

- Each gate uses its own recommended temperature/time from `drying_data` unless overridden.
- If `TEMP` is specified, it overrides temperatures for all selected gates.
- Each gate monitors humidity from its own environment sensor (if available).
- If `GATES` parameters is not supplied, the manager defaults to **all non-empty gates**.

> [!NOTE]  
> - When using `ROTATE=1`, you must explicitly supply `GATES=` because spool rotation is only possible if the filament tip is removed from the MMU (`MMU_EJECT`) and secured to the spool. The gate will therefore be marked empty and hence the need for the `GATES` specifcation.

<br>

### Power Management Queue

If `max_concurrent_heaters` is less than the number of gates being dried, the manager:

- Starts drying on up to `max_concurrent_heaters` gates
- Queues remaining gates
- Starts the next queued gate when an active gate completes

This means the **total wall-clock time** may be longer than a single-gate timer.

<br>

### Per-Gate Cancellation

To cancel only specific gates during an active per-gate cycle:

```yaml
MMU_HEATER STOP=1 GATES=1,3
```

- Active gates: heater turned off immediately and marked done
- Queued gates: removed from queue and marked done

If all selected gates are completed/cancelled, the overall cycle ends automatically.

<br>

### Raw Per-Gate Heater Control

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

Venting is optional and runs **only during a drying cycle**. The purpose is to allow warm humid air to be flushed from the enclosure thus decreasing drying time. Many MMU's have a passive vent system but some employ a servo actuated vent and perhaps even an extraction fan. The use of a user defined macro allows complete flexibilty for you particular setup.

The vent macro should both open and close the vent hoever it is only called once. It is not recommended to wait (M400) inside of the macro but instead queue a dealyed vent close macro. The supplied examples `_MMU_VENT` is a great template and demonstrates how this can be accomplished.

Venting functional is enabled by setting:

- `heater_vent_macro`
- `heater_vent_interval > 0`

Or override for a single run:

```yaml
MMU_HEATER DRY=1 VENT_INTERVAL=10
```

Behavior:
- Single-heater mode: macro runs with no args
- Per-gate mode: macro runs with `GATES=<list of currently active gates>`

### ![rgb](resources/rgb.png) Example Macro

You can find this skeleton macro in `config/mmu/base/mmu_heater_vent.cfg`. It demonstrates how to use `delayed_gcode` to close the vent after some time period.
<details>
<summary><img src="resources/expand.svg" width="30%" alt="skeleton vent macro..."></summary>
<br>

```
[gcode_macro _MMU_VENT]
description: Simple reference MMU enclosure venting control

gcode:
    {% set gates = (params.GATES | default('')).split(',') | map('trim') | list %}

    {% if gates == [''] %}

        MMU_LOG MSG="Opening MMU vent..."
        # Add logic to operate servo to open vent here, perhaps also turn on/up extraction fan

    {% else %}

        MMU_LOG MSG="Opening MMU vent to dry filaments in gates: {", ".join(gates)}..."
        {% for gate in range(gate) %}
            # Open vent servo_{gate}
        {% endfor %}

    {% endif %}


    # Close the vent after 10 seconds
    UPDATE_DELAYED_GCODE ID=_MMU_VENT_CLOSE DURATION=10


[delayed_gcode _MMU_VENT_CLOSE]
gcode:
    MMU_LOG MSG="Closing MMU vent..."

    # Add logic to operate servo to close vent here, perhaps also turn off/down extraction fan
```

<hr>
</details>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Spool Rotation

The manager can optionally rotate spools during drying if an **eSpooler** is fitted and the cycle is started with `ROTATE=1`.

### Enabling rotation

```yaml
MMU_HEATER DRY=1 ROTATE=1 GATES=1,3
```

Note:
- `GATES=` must be explicitly provided when `ROTATE=1`
- On start, the manager **warns** if any specified gates are not EMPTY (drying still proceeds). This is necessary because a loaded gate cannot rotate!
- Every `heater_rotate_interval` minutes, the manager:
  - re-checks the current gate status
  - rotates only gates that are EMPTY at that moment (so you can unload a gate and secure filament end whist drying is active)
  - spool rotation is a short burst in the rewind direction. The speed and duration are exactly the same as the [assist burst](Espooler-Support#-intelli-assist-trigger-based-assist-operation) but in the opposite direction and can be defined with these parameters in `mmu_parameters.cfg` (which default to their "assist" siblings:
```yml
espooler_rotate_burst_power: 80
espooler_rotate_burst_duration: 0.5
```

> [!IMPORTANT]  
> Filament must be removed from the MMU inlet and fastened to the spool. Rotation is only possible when the gate is EMPTY!

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Printer Variables

The environment manager exposes the follow print variables for UI / clients:
```yml
    drying_cycle : {bool} True if in drying cycle
```
If in drying cycle:
```yml
    drying_per_gate : {int} True if per-gate heaters are configured on MMU
```
If in drying cycle and per-gate heaters available:
```yml
    drying_active_gates : [{int}] List of gates currently active gates (heaters on)
    drying_pending_gates : [{int}] List of  gates queued for future heating/drying
    drying_completed_gates : [{int}] List of completed/cancelled gates
```

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Troubleshooting

### Humidity is always missing / None
- The environment sensor may not support humidity, or humidity chip is not supported.
- Drying will still run using time, but humidity early-termination will not occur.

### Venting does not run
- `heater_vent_macro` is blank or not available, or `heater_vent_interval` is `0`.
- If venting is enabled, check console and `mmu.log` for macro errors.

### Drying takes longer than expected in per-gate mode
- Gates may be queued due to `max_concurrent_heaters`.
- Total time = sum of per-gate timers when fully serialized by the queue.

### Rotation does not occur
- eSpooler not fitted or enabled, or
- `ROTATE=1` not specified, or
- gates were not EMPTY at rotation tick (rotation can only occure on "EMPTY" gates with filament secured to the spool).
