#### Page Sections:
<img src="Synchronized-Gear-Extruder/FilamentStatus.png" align="right" width="200" alt="Sync Feedback UI Bling">

- [Synchronized Gear and Extruder](#---synchronized-gear-and-extruder)
- [Sync Feedback Buffer types](#)
  - [Switch based types](#)
    - [H/W Setup](#)
  - [Analog/Proportional type](#)
    - [H/W Setup](#)
  - [Setting Buffer Sensor Dimensions](#)
- [Autotune Settings](#)
  - [Speed & Boost Multipliers](#speed--boost-multipliers)
- [FlowGuard Clog/Tangle detection](#)
  - [Enable/Disable FlowGuard](#enable--disable-flowguard)
  - [FlowGuard Max Relief & Max Motion](#flowguard-max-relief--motion)
  - [FlowGuard with Encoder ](#)
  - [FlowGuard debugging](#sync-feedback-debugging)
  - [FlowGuard in Mainsail/Fluidd](#sync-feedback-debugging)
  - [Interpreting Telemetry](#intepreting-flowguard-telementry)
- [How-to: Enabling telemetry logs](#)

<br clear="all">

Happy Hare allows for syncing gear motor with the extruder stepper during printing. This added functionality enhances the filament pulling torque, potentially alleviating friction and under extrusion-related problems. **It is crucial, however, to maintain precise rotational distances for both the primary extruder stepper and the gear stepper** A mismatch in filament transfer speeds between these components could lead to undue stress and make synchronized printing worse and unsynced. It can leave to filament grinding or printing artifacts.

You really have three choices:
1) Print without synchronizing to the extruder - this is only possible on type-A MMU's where the MMU can release it's grip on the filament
2) Carefully calibrate the rotational distance of the MMU gear stepper and print without feedback
3) Approximate the rotational distance and use a sync-feedback "buffer" sensor to automate the synchronization for you

If choosing option 3 then Happy Hare has a lot more features which include Autotuning the rotation distance and FlowGuard - a clog and tangle detection system.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Synchronized Gear and Extruder

Synchronization during printing is controlled by `sync_to_extruder` in `mmu_parameters.cfg`. If set to 1 (or MMU requires it like type-B designs), after a tool change, the MMU will grip the filament and the gear motor will sync with the extruder for extrusion and retraction moves. It can also be selectively enabled for tip forming and purging operations. When a Sync Feedback Sensor is configured and Happy Hare Flowguard enabled (see below - `sync_feedback_enabled: 1`), these options are dynamically enabled.

**mmu_parameters.cfg parameters:**
```yaml
# Synchronized gear/extruder movement ----------------------------------------------------------------------------------
#
# This controls whether the extruder and gear steppers are synchronized during printing operations
# If you normally run with maxed out gear stepper current consider reducing it with 'sync_gear_current'
# If equipped with TMC drivers the current of the gear and extruder motors can be controlled to optimize performance.
# This can be useful to control gear stepper temperature when printing with synchronized motor
#
sync_to_extruder: 0                     # Gear motor is synchronized to extruder during print
sync_gear_current: 50                   # % of gear_stepper current (10%-100%) to use when syncing with extruder during print
sync_form_tip: 0                        # Synchronize during standalone tip formation (initial part of unload)
sync_purge: 0                           # Synchronize during standalone purging (last part of load)
```

### Synchronization Workflow

When sync options are enabled, the gear stepper will automatically coordinate and follow the extruder stepper. Any MMU operation that necessitates exclusive gear stepper movement (like buzzing the gear stepper to verify filament engagement), will automatically disengage the sync. Generally, you don't need to manually manage the coordination/discoordination of the gear stepper — Happy Hare handles these actions for you. If the printer enters MMU_PAUSE state (due to a filament jam or runout, for example), synchronization is automatically disengaged and the servo lifted. Upon resuming a print synchronization will automatically resume. If you wish to enable it whilst operating the MMU during a pause, you can do so by using the `MMU_SYNC_GEAR_MOTOR` command.

The `MMU_SYNC_GEAR_MOTOR SYNC={0|1} SERVO={0|1} FORCE_IN_PRINT={0|1}` command functions as follows:
- Defaults to `sync=1`, `servo=1`
- If `sync=1` and `servo=1`, it triggers the servo and executes the synchronization
- If `sync=1` and `servo=0`, it performs only the synchronization
- In either of the above cases, `force_in_print=1` performs the synchronization and sets gear stepper current to `sync_gear_current`
- If `sync=0` and `servo=1`, it disengages and lifts the servo
- If `sync=0` and `servo=0`, it only disengages the synchronization

Note you can still control the gear stepper motor with the `MMU_TEST_MOVE` or `MMU_TEST_HOMING_MOVE` commands.

> [!WARNING]  
> If you run the gear stepper synchronized for long prints you might find it can become very hot. You might want to consider using `sync_gear_current` to reduce the current while it is synced during print to keep the temperature down. Afterall you probably don't need full power while printing.  The current will be restored for loading and unloading operations.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Sync-Feedback "Buffer" Types

During extended periods of synchronised printing without intervening tool changes, the alignment between the extruder and gear steppers can gradually drift. Even with precise calibration, factors such as under extrusion during purging, printing at high speed near upper flow limits, friction and drag along the filament path, and the inertia of heavy spools can conspire to cause slippage in either the extruder or more commonly—the downstream gear stepper. Over time, this mismatch accumulates and can lead to print artefacts due to missed steps or suboptimal extrusion rates. Although not always apparent on well tuned systems, it is a legitimate and demonstrable issue. Fortunately Happy Hare can actively compensate for this behaviour by maintaining a balanced state through sensor based feedback mechanisms that counteract the buildup of tension or compression within the filament path. This is handled and managed by the Happy Hare Flowguard facility.

Happy Hare currently supports four different types of sync-feedback sensors:
* **TO** (**Tension Only**): Single switch sensor activated by tension in the filament (buffer shortened)
* **CO** (**Compression Only**): Single switch sensor activated by filament compression (buffer extended)
* **D**  (**Dual**): Two switch sensor providing independent tension and compression signals and defined neutral band
* **P**  (**Proportional**): Analog (ADC based) sensor reporting continuous position data, including degrees of tension, compression, neutrality

### ![#c5f015](resources/c5f015.png) Switch based types (TO/CO/D)

The [Belay](https://github.com/Annex-Engineering/Belay) project by Annex Engineering is a good example of **Type-TO**. It sits somewhere in the bowden path between the MMU and extruder and provides a spring loaded "gap" in the PTFE tube and triggers when the filament starts to compress (the shuttle moves away from the print head).

Many MMU projects already incorporate **Type-D** dual-switch sync-feedback sensors options. For example: [QuattroSync](https://github.com/Batalhoti/QuattroSync) from QuattroBox, [TurtleNeck](https://github.com/ArmoredTurtle/TurtleNeck) from BoxTurtle, and [EMUSync](https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor) from EMU – Expandable Multi-material Unit projects. All of these sensor options currently rely on micro-switch mechanisms.

Extreme tension or compression is indicated in the Mainsail/Fluidd UI with additional annotation:
<p align="center"><img src="Synchronized-Gear-Extruder/Switch_Based_Sensor_Compressed.png" width="250" alt="Switch-Type Sync-Feedback Buffer Compressed"></p>

### H/W Setup instructions
<details>
<summary><strong>[EXPAND] Micro-switch based Sync-Feedback Sensors</strong></summary>

Simply specify the single or dual GPIO switch pins in the `[mmu_sensors]` portion of `mmu_hardware.cfg`. If the sensor is not fitted just leave blank (no need to delete or comment out parameter). Use the `MMU_SENSORS` command whilst manually trigging to ensure the correct oriention - **Remember** that filament **tension** will usually occur with the buffer squeezed together. Make sure you have the correct pins defined.
```yml
[mmu_sensors]
sync_feedback_tension_pin:                  # Micro-switch that triggers when the shuttle is squeezed
sync_feedback_compression_pin:              # Micro-switch that triggers when the shuttle is expanded
```

Initial configuration for micro-switch based sync-feedback sensors such as [Belay](https://github.com/Annex-Engineering/Belay), [QuattroSync](https://github.com/Batalhoti/QuattroSync), [TurtleNeck](https://github.com/ArmoredTurtle/TurtleNeck), and [EMUSync](https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor).

Sync-feedback can be disabled even if the hardware has already been configure by changing the `sync_feedback_enable` parameter (during print you can use `MMU_TEST_CONFIG sync_feedback_enable=[0|1]` to dynamically alter its state)

The current state of sync-feedback will be shown in `MMU_STATUS` if active, but you can also get the raw state of the sensor switches with `MMU_SENSORS`
```
MMU_SENSORS
sync_feedback_tension_switch: open
sync_feedback_compression_switch: TRIGGERED
```
</details>

For the ultimate Gucci experience, fine resolution and precise, dynamic control — **Proportional Feedback Sensors are the way to go** if you don't already have a feedback sensor fitted.

### ![#c5f015](resources/c5f015.png) Analog/Proportional type (P)

Proportional sync-feedback sensors incorporate linear Hall Effect sensors (or similar) to provide analog positional data, allowing Happy Hare to continuously adjust and fine tune gear stepper **R**otational **D**istance (**RD**) and if fitted with a compression spring-maintain positive compression on the filament to further unburden / unload the Bowden and extruder. Unlike micro-switch based sensors, proportional sensors require an Analog-to-Digital (ADC) capable GPIO pin (often used for thermistors) rather than the more ubiquitous end-stop port. Please verify you have a spare GPIO of the correct type as they won’t work otherwise. Happy Hare normalises and represents data from proportional sensors using a scale of `-1 to 1` with `-1` indicating full tension, `1` full compression and `0` as the midpoint (neutral). See [Calibration](#proportional-sensor-calibration).

Because proportional sensors allow very precise control without significant variation, the normalised value is also shown in the Mainsail/Fludd UI:
<p align="center"><img src="Synchronized-Gear-Extruder/P_Sensor_Position.png" width="140" alt="Switch-Type Sync-Feedback Buffer Compressed"></p>

### H/W Setup instructions and calibration
<details>
<summary><strong>[EXPAND] Analog Sync-Feedback Sensors setup instructions</strong></summary>
<details>

In the `[mmu_sensors]` portion of `mmu_hardware.cfg` specify the analog pin connected to the sensor. Leave the other settings as default for now because they will be determined when you will perform the one-time [calibration](#proportional-sync-feedback-sensor-calibration) step later.
```yml
[mmu_sensors]
sync_feedback_analog_pin:                       # The ADC pin where the proportional filament pressure sensor is installed
sync_feedback_analog_max_compression: 1         # Raw sensor reading at max filament compression (buffer squeezed)
sync_feedback_analog_max_tension: 0             # Raw sensor reading at max filament tension (buffer expanded)
sync_feedback_analog_neutral_point: 0.50        # Biasing of neutral point (sensor value 0). Normally close to 0.5
```

### Proportional sensor calibration

`MMU_CALIBRATE_PSENSOR` can now be used to automatically determine the full range of sensor motion and required configuration values for `sync_fedback_max_compression`, `sync_feedback_anlog_max_tension` and `sync_feedback_analog_netural_point` for the sensor.

Before running `MMU_CALIBRATE_PSENSOR`, ensure filament is loaded. The calibration routine will advance / retract the gear stepper in 2mm increments in both directions until the extremes are reached and sensor readings stop changing. If repeated calibrations produce significantly different results and recommendations, you may need to override and increase the maximum distanced probed e.g. `MMU_CALIBRATE_PSENSOR MOVE=<distance in mm>` By default, this distance is based on `sync_feedback_buffer_maxrange` defined in `mmu_parameters.cfg` (as above).

Depending on the orientation of the sensor magnet or proportional feedback sensor design, reported values for compression and tension may be reversed or differ from the example shown below. For best fidelity, values returned for the full sensor limits should ideally be as close to 0 and 1 as possible.

```
> MMU_CALIBRATE_PSENSOR
Modifying MMU stepper_mmu_gear run current to 30% (0.36A) while calibrating sync_feedback psensor
Run Current: 0.37A Hold Current: 0.21A
Finding compression limit stepping up to 14.00mm
Seeking ... ADC compressed limit: 0.2311
Seeking ... ADC compressed limit: 0.6419
Seeking ... ADC compressed limit: 0.9831
Seeking ... ADC compressed limit: 0.9839
Backing off compressed limit
Finding tension limit stepping up to 14.00mm
Seeking ... ADC tension limit: 0.0623
Seeking ... ADC tension limit: 0.0078
Seeking ... ADC tension limit: 0.0065
Seeking ... ADC tension limit: 0.0064
Backing off tension limit
Restoring MMU stepper_mmu_gear run current to 100% (1.20A)
Run Current: 1.20A Hold Current: 0.22A
Calibration Results:
As wired, recommended settings (in mmu_hardware.cfg) are:
[mmu_sensors]
sync_feedback_analog_max_compression: 0.9839
sync_feedback_analog_max_tension:     0.0064
sync_feedback_analog_neutral_point:   0.4952
After updating, don't forget to restart klipper!
```
</details>

### Setting Buffer Sensor Dimensions
The Sync-Feedback "buffer" sensor physical diimensions should be entered for all types in `mmu_parameters.cfg`. It is used in many circumstances to validate movement, optimize autotuning, etc. Most popular designs will be similar to the default but ensure that `maxrange` is set to the total physical movement available in the buffer and `range` to the distance between max-compression and max-tension. For type-P sensors this will be the range over which the ADC value changes:
```yml
# Possible buffer setups, forth option for type where neutral is when both sensors are active:
#
#   <------maxrange------>       <------maxrange------>       <------maxrange------>       <------maxrange------>
#        <--range--->                  <----range----->       <----range----->                       <> range=0
#   |====================|       |====================|       |====================|       |====================|
#        ^          ^                  ^                                     ^                       ^^
#   compression   tension        compression-only                      tension-only
sync_feedback_buffer_range:                 # Travel in "buffer" between compression/tension or one sensor and end (see above)
sync_feedback_buffer_maxrange:              # Absolute maximum end-to-end travel (mm) provided by buffer (see above) 
```

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) AutoTune Settings

TODO

### Speed & Boost Multipliers
```yml
sync_feedback_speed_multiplier: 3       # % "twolevel" gear speed delta to keep filament neutral in buffer (recommend 3%)
sync_feedback_boost_multiplier: 3       # % "twolevel" extra gear speed boost for finding initial neutral position (recommend 3%)
```

```yaml
sync_feedback_extrude_threshold: 5      # Extruder movement (mm) for updates (keep small but set > retract distance)
```

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) FlowGuard Clog/Tangle detection

FlowGuard is Happy Hare's filament monitoring system. It is capable of detecting and handling filament **runouts**, extruder **clogs**, MMU spool **tangles**. In a nutshell many sensors can contribute to FlowGuard including:
- pre-gate, post-gear, gate, extruder (entry) and toolhead sensors and **Encoder** can all trigger **Runout**
- Sync-Feedback sensor and Encoder can detect and trigger **Clog**
- Sync-Feedback sensor and Encoder can detect and trigger **Tangle**

With the Sync-Feedback "buffer" sensor, FlowGuard intelligently monitors filament tension, compression, and positional data, coordinating stepper synchronisation actions, including enhanced detection of extruder clogs and MMU tangles. All Flowguard options are configured and managed in the same way, regardless of the type of sync-feedback sensor fitted.


### Enable/Disable FlowGuard
### FlowGuard Max Relief & Max Motion
### FlowGuard with Encoder
### FlowGuard debugging
### FlowGuard in Mainsail/Fluidd
### Interpreting Telemetry






========= REVIEWING vvv ==========

Flowguard intelligently monitors filament tension, compression, and positional data, coordinating stepper synchronisation actions, including enhanced detection of extruder clogs and MMU tangles. All Flowguard options are configured and managed in the same way, regardless of the type of sync-feedback sensor fitted.

Flowguard employs an adaptive Extended Kalman Filter (EKF) to correlate sensor feedback data with extruder demands and motion, allowing it to continuously estimate the effective `rotation_distance` for the gear (follower) stepper. The EKF models how tension, compression, or positional signals evolve in response to extruder movement and uses this information to infer `rotation_distance` and adjustments needed to keep the following gear stepper synchronised—either increasing to catch up or decreasing to avoid overshooting the extruder. The algorithm also applies guardrails to help detect conditions such as clogs or MMU tangles when the EKF can no longer maintain synchronisation within a reasonable (sane) `rotation_distance` range, with behaviour depending on the type of sensor installed.  The active Flowguard state can be monitored and visualised via Mainsail and Fluidd Happy Hare dashboard tiles. 

Happy Hare Flowguard was developed and tested using two of the more commonly available proportional options: the standalone [FPS board](https://github.com/OpenAMSOrg/filament-buffer) from OpenAMS Project, and [PFS Sensor](https://github.com/kashine6/Proportional-Sync-Feedback-Sensor) with ADC GPIO's fitted with and without pull-up resistors.

> [!NOTE]
> Unlike earlier Happy Hare **Dual** micro-switch logic, with Flowguard, all three micro switch based sensor types (**TO**, **CO**, and **D**) now operate by continuously oscillating between activated and deactivated states in a bang bang control pattern. Do not be alarmed, this is by design and expected behaviour.

<br>

## Sync-Feedback Sensor Configuration
Expand the following sections to view configuration instructions.
<details>
<summary>Micro-switch based Sync-Feedback Sensors</summary>

## ![#c5f015](resources/c5f015.png) Micro-switch based Sync Feedback Sensors
Initial configuration for micro-switch based sync-feedback sensors such as [Belay](https://github.com/Annex-Engineering/Belay), [QuattroSync](https://github.com/Batalhoti/QuattroSync), [TurtleNeck](https://github.com/ArmoredTurtle/TurtleNeck), and [EMUSync](https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor).


Sync-feedback can be disabled even if the hardware has already been configure by changing the `sync_feedback_enable` parameter (during print you can use `MMU_TEST_CONFIG sync_feedback_enable=[0|1]` to dynamically alter its state)

The current state of sync-feedback will be shown in `MMU_STATUS` if active, but you can also get the raw state of the sensor switches with `MMU_SENSORS`
```
MMU_SENSORS
sync_feedback_tension_switch: open
sync_feedback_compression_switch: TRIGGERED
```
<br>
</details>

<details>
<summary>Proportional Sync-Feedback Sensors </summary>

## ![#1589F0](resources/1589F0.png) Proportional Sync Feedback Sensors
Initial configuration for proportional sync-feedback sensors incorporating analog (ADC based) sensors that provide continuous position data, including degrees of tension, compression, and neutrality.

### mmu_parameters.cfg:

Measure and set the dimensions / movement range (in mm) for the porportional sync-feedback sensor in `mmu_parameters.cfg`. For Proportional sync-feedback sensors, both of these settings should be the same. 
```yaml
#   <------maxrange------> 
#      <----range---->  
#   |====================|
#            ^^
sync_feedback_buffer_range:                 # Travel in "buffer" between compression/tension or one sensor and end (see above)
sync_feedback_buffer_maxrange:              # Absolute maximum end-to-end travel (mm) provided by buffer (see above) 
```

### mmu_hardware.cfg: 

> [!NOTE] 
> Proportional Feedback sensors must be plugged into an ADC capable GPIO port to function correctly

Set the ADC GPIO pin the proportional sync-feedback sensor is plugged into. Other settings will be updated and set after its calibrated. 

```yaml
# Proportional sync feedback sensor configuration. Leave empty if not fitted.
# (if you have a proportional sensor the sync_feedback_tension_pin and sync_feedback_compression_pin would likely be empty)
sync_feedback_analog_pin:                   # The ADC pin where the proportional filament pressure sensor is installed
sync_feedback_analog_max_compression:       # Raw sensor reading at max filament compression (buffer squeezed)
sync_feedback_analog_max_tension:           # Raw sensor reading at max filament tension (buffer expanded)
sync_feedback_analog_neutral_point:         # Neutral point
```
Once you have set `sync_feedback_analog_pin:` and restarted Klipper / Kalico, you can use the `MMU_QUERY_PSENSOR` command to verify positional data is being received from the sensor. When the sensor is configured correctly and plugged into a ADC GPIO port, `MMU_QUERY_PSENSOR` will return raw and normalised (`0-1` scale) positional sensor values. Check the ***raw value*** changes when you move the sensor shuttle and rerun the command before continuing.    
```
$ MMU_QUERY_PSENSOR
PSENSOR Enabled: True  Value: -0.998  Raw Value: 0.007
```
<br>

### Proportional Sync-feedback Sensor Calibration

`MMU_CALIBRATE_PSENSOR` can now be used to automatically determine the full range of sensor motion and required configuration values for `sync_fedback_max_compression`, `sync_feedback_anlog_max_tension` and `sync_feedback_analog_netural_point` for the sensor.

Before running `MMU_CALIBRATE_PSENSOR`, ensure filament is loaded. The calibration routine will advance / retract the gear stepper in 2mm increments in both directions until the extremes are reached and sensor readings stop changing. If repeated calibrations produce significantly different results and recommendations, you may need to override and increase the maximum distanced probed e.g. `MMU_CALIBRATE_PSENSOR MOVE=<distance in mm>` By default, this distance is based on `sync_feedback_buffer_maxrange` defined in `mmu_parameters.cfg` (as above).

Depending on the orientation of the sensor magnet or proportional feedback sensor design, reported values for compression and tension may be reversed or differ from the example shown below. For best fidelity, values returned for the full sensor limits should ideally be as close to 0 and 1 as possible.

```
> MMU_CALIBRATE_PSENSOR
Modifying MMU stepper_mmu_gear run current to 30% (0.36A) while calibrating sync_feedback psensor
Run Current: 0.37A Hold Current: 0.21A
Finding compression limit stepping up to 14.00mm
Seeking ... ADC compressed limit: 0.2311
Seeking ... ADC compressed limit: 0.6419
Seeking ... ADC compressed limit: 0.9831
Seeking ... ADC compressed limit: 0.9839
Backing off compressed limit
Finding tension limit stepping up to 14.00mm
Seeking ... ADC tension limit: 0.0623
Seeking ... ADC tension limit: 0.0078
Seeking ... ADC tension limit: 0.0065
Seeking ... ADC tension limit: 0.0064
Backing off tension limit
Restoring MMU stepper_mmu_gear run current to 100% (1.20A)
Run Current: 1.20A Hold Current: 0.22A
Calibration Results:
As wired, recommended settings (in mmu_hardware.cfg) are:
[mmu_sensors]
sync_feedback_analog_max_compression: 0.9839
sync_feedback_analog_max_tension:     0.0064
sync_feedback_analog_neutral_point:   0.4952
After updating, don't forget to restart klipper!
```
<br>
</details>
<br>

## Flowguard Configuration `mmu_parameters.cfg`:

Flowguard intelligently monitors filament tension, compression, and positional data whenever Happy Hare is configured with a sync feedback sensor. It manages and coordinates stepper synchronisation actions, including enhanced detection of extruder clogs and MMU tangles. All Flowguard options are configured and managed in the same way, regardless of the type of sync-feedback sensor fitted.
 
Enable | disble Flowguard

```yaml
flowguard_enabled: 0            # 0 = Flowguard protection disabled, 1 = Enabled
```
<br>

When Flowguard is enabled, ``sync_to_extruder``, ``sync_form_tip`` and ``sync_purge`` options are also automatically enabled to ensure gear stepper ``rotational_distance`` is tuned and kept in sync.

Flowguard clog / tangle detection can be dynamically ``enabled`` | ``disabled`` using the following arguments.  
Execute ``MMU_FLOWGUARD`` without arguments to display the current status. 

```yaml
MMU_FLOWGUARD: Enable/disable FlowGuard (clog-tangle detection)
└ HELP           = [1]   display help & options
└ ENABLE         = [1|0] enable/disable FlowGuard clog/tangle detection

MMU_FLOWGUARD 
// FlowGuard monitoring feature is enabled (not currently active)
```

<br>
Dynamically control sync-feedback behaviour as below. Post filament load, Flowguard will automatically attempt to adjust filament tension and centre and / or move the sync-feedback sensor shuttle back from either extreme to prevent issues and triggering clogs / tangles when the print resumes. `MMU_SYNC_FEEDBACK ADJUST_TENSION=1` is also called from the optional `MMU_PURGE` and `BLOBIFIER` macros post purging / blobbing.

Execute without arguments to display the current status.
<br><br>

```yaml
MMU_SYNC_FEEDBACK: Controls sync feedback and applies filament tension adjustments
└ HELP           = [1]   display help & options
└ ENABLE         = [1|0] enable/disable sync feedback control
└ ADJUST_TENSION = [1|0] apply correction to neutralize filament tension
└ AUTOTUNE       = [1|0] allow saving of autotuned rotation distance

MMU_SYNC_FEEDBACK
// Sync feedback feature with type-P (EKF mode) sensor is enabled (not currently active)
// RD: Current:22.87, Autotune recommended:22.87, Default:22.86
// Sync feedback state: tension (flowrate: 100.0%)
```

<br><br>
## Flowguard Tuning 

[Enable | Disable Flowguard](#enable--disable-flowguard) <br>
[Speed & Boost Multipliers](#speed--boost-multipliers) <br>
[Flowguard Max Relief & Motion](#flowguard-max-relief--motion) <br>
[Sync Feedback Debugging](#sync-feedback-debugging) <br>
[Interpreting Flowguard Telemetry](#intepreting-flowguard-telementry)

Flowguard dynamically adjusts the ``rotational_distance`` for different sync-feedback sensors as follows:

* **Single-switch sensors** (**Tension & Compression**): Adjusts and sets ``rotational_distance`` bias towards configured sensor, backing off and oscillating between activated and deactivated states.
* **D** (**Dual**): Oscillates between both switches in a bang-bang control pattern (This is different to previous Happy Hare sync-feedback sensor logic). 
* **P** (**Proportional**): Attempts to maintain a neutral position based on positional data from the sensor.
<br><br>

#### Enable | Disable Flowguard

```yaml
# Encoder detection: This monitors encoder movement and compares to extruder (only available if encoder is fitted)
flowguard_enabled: 0            # 0 = Flowguard protection disabled, 1 = Enabled
```

<br>
#### Flowguard Max Relief & Motion

```yaml
# The flowguard_max_relief is the amount of relief movement (mm) that Happy Hare will wait until triggering a clog or runout.
# A smaller value is more sensitive to triggering. Since the relief depends on 'sync_feedback_speed_multiplier' and
# 'sync_feedback_buffer_range'. It is generally a good starting point if using 5% sync_feedback_speed_multiplier to use
# about the same distance as sync_feedback_buffer_range. Note that one sided switches (Compression-only and Tension-only)
# can generally be lower.
flowguard_max_relief: 8

# The max_motion is the absolute max permitted extruder movement while the sensor is in an extreme state. Consider this
# added protection on top of the primary max_relief amount. Again a smaller value is more sensitive to triggering.
flowguard_max_motion: 80
```

#### Flowguard Clog Detection

```yaml
# Encoder clog/tangle detection watches for movement over either a static or automatically adjusted distance - if no encoder
# movement is seen when the extruder moves this distance a clog/tangle event will be run. Allowing the distance to be
# adjusted automatically will generally allow for a quicker trigger but use a static length if you run into false triggers.
# Note that this feature cannot distinguish between clog or tangle.
encoder_clog_detection_mode: 2      # 0 = Disable, 1 = Static length clog detection, 2 = Automatic length clog detection
```
<br>

### Sync Feedback Debugging

To help you better understand and tune Flowguard behaviour and settings, enabling this option will log detailed EKF telemetry and model data for each gate used in a print or loaded when not printing to ``sync_<gate>.jsonl`` files stored in ``~/printer_data/logs``. These files are deleted and recreated at the start of each new print job, so be sure to copy or move them elsewhere if you want to retain them for post processing.

```yaml
# If defined this forces debugging to a telemetry log file "sync_<gate>.jsonl". This is great if trying to tune clog/tangle
# detection or for getting help on the Happy Hare forum. To plot graph of sync-feedback operation, run:
#  ~/Happy-Hare/utils/plot_sync_feedback.sh
#
sync_feedback_debug_log: 0      # 0 = disable (normal operation), 1 = enable telemetry log (for debugging)
```

The ``~/Happy-Hare/utils/plot_sync_feedback.sh`` script is provided to process and analyse Flowguard telemetry files, generating a graphical representation of the results as a png for review. When executed on a desktop system with a graphical (non headless) environment, it will launch an interactive viewer that allows you to zoom in and inspect the data in greater detail. If not, it will simply generate a png file in the local directory where the script was executed.

Example commands to run ``plot_sync_feedback.sh`` to analyse the telemetry file for gate 5 and copying the png results to the printer config directory so you can view it in Mainsail or Fluidd:

```yaml
source ~/klippy-env/bin/activate
~/Happy-Hare/utils/plot_sync_feedback.sh ~/printer_data/logs/sync_5.jsonl 
Saved plot to sim_plot.png
mv sim_plot.png printer_data/config
```
![alt text](sim_plot_normal_P.png)

> [!WARNING]
> Do not attempt to execute ``plot_sync_feedback.sh`` on the rpi during an active print.  This is a CPU intensive process and will likely trigger TTC errors and Klipper to shutdown. If you really want to run, copy the file to your laptop, load Happy Hare on that and run from there.

### Interpreting Flowguard Telemetry
To be completed

<p align="center"><img src="Synchronized-Gear-Extruder/Encoder_Meter.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Switch_Based_Sensor_Compressed.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Sync_Feedback_Meter.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Tuning_Flowguard.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-CO_Simulation.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-D_Simulation_Tangle.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-D_Simulation.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_All_Sensors.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_Simulation_Tangle.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_Simulation.png" width="250" alt="XXX"></p>
