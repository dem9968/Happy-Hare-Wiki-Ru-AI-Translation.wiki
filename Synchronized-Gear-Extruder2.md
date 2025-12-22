#### Page Sections:
<img src="Synchronized-Gear-Extruder/FilamentStatus.png" align="right" width="200" alt="Sync Feedback UI Bling">

- [Synchronized Gear and Extruder](#---synchronized-gear-and-extruder)
- [Sync Feedback Buffer types](#)
  - [Switch based types](#-switch-based-types-tocod)
    - [H/W Setup](#hw-setup-instructions)
  - [Analog/Proportional type](#-analogproportional-type-p)
    - [H/W Setup](#hw-setup-instructions-and-calibration)
  - [Setting Buffer Sensor Dimensions](#)
- [AutoTune Settings](#---autotune-settings)
  - [Two-Level Mode](#-two-level-mode-type-co-to-d)
  - [EKF Mode](#-ekf-mode-type-p)
  - [Extruder Movement Threshold](#-extruder-movement-threshold)
- [FlowGuard Clog/Tangle detection](#---flowguard-clogtangle-detection)
  - [Enable/Disable FlowGuard](#enabledisable-flowguard)
  - [FlowGuard Max Relief & Max Motion](#flowguard-max-relief--max-motion)
  - [FlowGuard with Encoder ](#flowguard-with-encoder)
  - [FlowGuard debugging](#flowguard-debugging)
  - [FlowGuard in Mainsail/Fluidd](#flowguard-in-mainsailfluidd)
  - [Interpreting Telemetry](#interpreting-telemetry)
- [How-to: Enabling telemetry logs](#---how-to-enabling-telemetry-logs)

<br clear="all">

Happy Hare allows for syncing gear motor with the extruder stepper during printing. This added functionality enhances the filament pulling torque, potentially alleviating friction and under extrusion-related problems. **It is crucial, however, to maintain precise rotational distances for both the primary extruder stepper and the gear stepper** A mismatch in filament transfer speeds between these components could lead to undue stress and make synchronized printing worse and unsynced. It can leave to filament grinding or printing artifacts.

You really have three choices:
1) Print without synchronizing to the extruder - this is only possible on type-A MMU's where the MMU can release it's grip on the filament
2) Carefully calibrate the rotational distance of the MMU gear stepper and print without feedback
3) Approximate the rotational distance and use a sync-feedback "buffer" sensor to automate the synchronization for you

If choosing option 3 (and enabling sync-feedback) then Happy Hare has a lot more features which include:
- AutoTuner - the controller for determining how to match the extruder rotation distance
- FlowGuard - a clog and tangle detection system.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Synchronized Gear and Extruder

Synchronization during printing is controlled by `sync_to_extruder` in `mmu_parameters.cfg`. If set to 1 (or MMU requires it like type-B designs), then after a tool change, the MMU will grip the filament and the gear motor will sync with the extruder for extrusion and retraction moves. It can also be selectively enabled for tip forming and purging operations if the MMU design permits.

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

### Synchronization Workflow for Type-A MMU's

When sync options are enabled, the gear stepper will automatically coordinate and follow the extruder stepper. Any MMU operation that necessitates exclusive gear stepper movement (like buzzing the gear stepper to verify filament engagement), will automatically disengage the sync. Generally, you don't need to manually manage the coordination/discoordination of the gear stepper — Happy Hare handles these actions for you.

In type-A MMU designs (with servo) if the printer enters MMU_PAUSE state (due to a filament jam or runout, for example), synchronization may be automatically disengaged and the servo lifted. Upon resuming a print synchronization will automatically resume. If you wish to enable it whilst operating the MMU during a pause, you can do so by using the `MMU_SYNC_GEAR_MOTOR` command.

The `MMU_SYNC_GEAR_MOTOR SYNC={0|1}` command functions as follows:
- Defaults to `sync=1`
- If `sync=1` it triggers the servo and executes the synchronization
- If `sync=0` it disengages sync and lifts the servo

Note you can still control the gear stepper motor separately with the `MMU_TEST_MOVE` or `MMU_TEST_HOMING_MOVE` commands.

> [!WARNING]  
> If you run the gear stepper synchronized for long prints you might find it can become very hot. You might want to consider using `sync_gear_current` to reduce the current while it is synced during print to keep the temperature down. Afterall you probably don't need full power while printing.  The current will be restored for loading and unloading operations.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Sync-Feedback "Buffer" Types

During extended periods of synchronised printing without intervening tool changes, the alignment between the extruder and gear steppers can gradually drift. Even with precise calibration, factors such as under extrusion during purging, printing at high speed near upper flow limits, friction and drag along the filament path, and the inertia of heavy spools can conspire to cause slippage in either the extruder or more commonly—the downstream gear stepper. Over time, this mismatch accumulates and can lead to print artefacts due to missed steps or suboptimal extrusion rates. Although not always apparent on well tuned systems, it is a legitimate and demonstrable issue. Fortunately Happy Hare can actively compensate for this behaviour by maintaining a balanced state through sensor based feedback mechanisms that counteract the buildup of tension or compression within the filament path. This is handled and managed by the Happy Hare AutoTune facility.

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
<hr>
<details>
<summary><strong>EXPAND</strong> for Micro-switch based Sync-Feedback Sensors...</summary>

Simply specify the single or dual GPIO switch pins in the `[mmu_sensors]` portion of `mmu_hardware.cfg`. If the sensor is not fitted just leave blank (no need to delete or comment out parameters with Happy Hare). Use the `MMU_SENSORS` command whilst manually trigging to ensure the correct oriention - **Remember** that filament **tension** will usually occur with the buffer squeezed together. Make sure you have the correct pins defined.
```yml
[mmu_sensors]
sync_feedback_tension_pin:                  # Micro-switch that triggers when the shuttle is squeezed
sync_feedback_compression_pin:              # Micro-switch that triggers when the shuttle is expanded
```

Initial configuration for micro-switch based sync-feedback sensors such as [Belay](https://github.com/Annex-Engineering/Belay), [QuattroSync](https://github.com/Batalhoti/QuattroSync), [TurtleNeck](https://github.com/ArmoredTurtle/TurtleNeck), and [EMUSync](https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor).

Sync-feedback can be disabled even if the hardware has already been configure by changing the `sync_feedback_enable` parameter (during print you can use `MMU_TEST_CONFIG sync_feedback_enable=[0|1]` to dynamically alter its state)

The current state of sync-feedback will be shown in `MMU_STATUS` and `MMU_SYNC_FEEDBACK` commands, but you can also get the raw state of the sensor switches with `MMU_SENSORS` command:
```
> MMU_SENSORS
sync_feedback_tension_switch: open
sync_feedback_compression_switch: TRIGGERED
```
</details>
<hr>

For the ultimate Gucci experience, fine resolution and precise, dynamic control — **Proportional Feedback Sensors are the way to go** if you don't already have a feedback sensor fitted.

### ![#c5f015](resources/c5f015.png) Analog/Proportional type (P)

Proportional sync-feedback sensors incorporate linear Hall Effect sensors (or similar) to provide analog positional data, allowing Happy Hare to continuously adjust and fine tune gear stepper **R**otational **D**istance (**RD**) and if fitted with a compression spring-maintain positive compression on the filament to further unburden / unload the Bowden and extruder. Unlike micro-switch based sensors, proportional sensors require an Analog-to-Digital (ADC) capable GPIO pin (often used for thermistors) rather than the more ubiquitous endstop port. Please verify you have a spare GPIO of the correct type as they won’t work otherwise. Happy Hare normalises and represents data from proportional sensors using a scale of `-1 to 1` with `-1` indicating full tension, `1` full compression and `0` as the midpoint (neutral). See [Calibration](#proportional-sensor-calibration).

Because proportional sensors allow very precise control without significant variation, the normalised value is also shown in the Mainsail/Fludd UI:
<p align="center"><img src="Synchronized-Gear-Extruder/P_Sensor_Position.png" width="140" alt="Switch-Type Sync-Feedback Buffer Compressed"></p>

### H/W Setup instructions and calibration
<hr>
<details>
<summary><strong>EXPAND</strong> for Analog Sync-Feedback Sensors setup instructions...</summary>

In the `[mmu_sensors]` portion of `mmu_hardware.cfg` specify the analog pin connected to the sensor. Leave the other settings as default for now because they will be determined when you will perform the one-time [calibration](#proportional-sensor-calibration) step later.

Set the ADC GPIO pin the proportional sync-feedback sensor is plugged into. Other settings will be updated and set after its calibrated. 
```yml
[mmu_sensors]
sync_feedback_analog_pin:                       # The ADC pin where the proportional filament pressure sensor is installed
sync_feedback_analog_max_compression: 1         # Raw sensor reading at max filament compression (buffer squeezed)
sync_feedback_analog_max_tension: 0             # Raw sensor reading at max filament tension (buffer expanded)
sync_feedback_analog_neutral_point: 0.50        # Biasing of neutral point (sensor value 0). Normally close to 0.5
```

> [!NOTE] 
> Proportional Feedback sensors must be plugged into an ADC capable GPIO port to function correctly

Once you have set `sync_feedback_analog_pin:` and restarted Klipper / Kalico, you can use the `MMU_QUERY_PSENSOR` command to verify positional data is being received from the sensor. When the sensor is configured correctly and plugged into a ADC GPIO port, `MMU_QUERY_PSENSOR` will return raw and normalised (`0-1` scale) positional sensor values. Check the ***raw value*** changes when you move the sensor shuttle and rerun the command before continuing.    
```
> MMU_QUERY_PSENSOR
PSENSOR Enabled: True  Value: -0.998  Raw Value: 0.007
```
</details>
<hr>

### Proportional sensor calibration
This is a necessary one-time operation to determine the ADC limits for your analog sensor and determines the correct settings for `sync_feedback_analog_max_compression`, `sync_feedback_analog_max_tension` and `sync_feedback_analog_neutral_point`
<hr>
<details>
<summary><strong>EXPAND</strong> for P-sensor calibration instructions...</summary>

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
<hr>

### Setting Buffer Sensor Dimensions
The Sync-Feedback "buffer" sensor physical dimensions should be entered for all sensor types in `mmu_parameters.cfg`. It is used in many circumstances to validate movement, optimize autotuning, etc. Most popular designs will be similar to the default but ensure that `maxrange` is set to the total physical movement available in the buffer and `range` to the distance between max-compression and max-tension.
```yml
# Possible buffer setups, forth option for type where neutral is when both sensors are active:
#
#   <------maxrange------>       <------maxrange------>       <------maxrange------>       <------maxrange------>
#        <--range--->                  <----range----->       <----range----->                       <> range=0
#   |====================|       |====================|       |====================|       |====================|
#        ^          ^                  ^                                     ^                       ^^
#   compression   tension        compression-only                      tension-only
#
sync_feedback_buffer_range:                 # Travel in "buffer" between compression/tension or one sensor and end (see above)
sync_feedback_buffer_maxrange:              # Absolute maximum end-to-end travel (mm) provided by buffer (see above) 
```

For type-P sensors `range` is the distance over which the ADC value changes (and typically the same as `maxrange`)
```yaml
#   <------maxrange------> 
#      <----range---->  
#   |====================|
#   ^                    ^
# compression        tension
#
sync_feedback_buffer_range:                 # Travel in "buffer" between compression/tension or one sensor and end (see above)
sync_feedback_buffer_maxrange:              # Absolute maximum end-to-end travel (mm) provided by buffer (see above) 
```

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) AutoTuner Settings

AutoTune is the heart of the sync-feedback system in Happy Hare - it intelligently monitors filament tension, compression, and positional data whenever Happy Hare is configured with a sync feedback sensor and dynamically adjusts the gear stepper's `rotational_distance` or `RD` for different sync-feedback sensors as follows:
* **CO** and **TO** (**Single-switch sensors: Tension & Compression**): Adjusts and sets `RD` bias on the sensor switch, backing off and oscillating between activated and deactivated states.
* **D** (**Dual**): Oscillates between both switches in a bang-bang control pattern (This is slightly different to previous Happy Hare sync-feedback sensor logic). 
* **P** (**Proportional**): Always attempts to maintain a neutral position based on positional data from the sensor.

By constantly measuring the extruder's RD AutoTune is able to provide an automatic calibration value but also maintain a reference for features like FlowGuard clog/tangle detection and for flowrate monitoring (flowrate monitoring requires a proportional sensor).

There are two flavors of algorithm depending on your sensor type with slightly different setup:
- Two-Level
  - Used by switch based sensors (Type-**CO**, **TO**, **D**)
  - Available for proportional sensor but not recommended
- EKF (Extended Kalman Filter)
  - Used by proportional (analog) sensors (Type-**P**)

### ![#c5f015](resources/c5f015.png) Two-Level Mode (Type-**CO**, **TO**, **D**)

This mode of operation continually switches the speed of the MMU gear stepper by a % greater or lower than the autotuner's estimation of the correct RD. Initially to ensure rapid correction of filament tension and to allow for seeking the correct RD even if the starting value is way off, the algoritm uses:<br>
`sync_feedback_speed_multiplier + sync_feedback_boost_multiplier`<br>
delta.  After the autotuner locks in on a good estimation of RD the clamping ranged is reduced to:<br>
`sync_feedback_speed_multiplier`<br>
to slow the oscillation down. The autotuner will continue to seek for a more accurate RD resulting in a balanced oscillation. If you are interested in the internals, this is demonstrated in the flowing telemeter plot (you can even do this [yourself](#---how-to-enabling-telemetry-logs).

<p align="center"><img src="Synchronized-Gear-Extruder/Type-CO_Simulation.png" width="100%" alt="AutoTune with CO Sensor"></p>

Explanation: Here the heavy blue line is the gear rotation distance and the orange the sensor input of a Type-CO sensor. The initial gear RD is 20, but the extruder is actually 20.5. You can see the wide rapid oscillations until the AutoTuner latches on to the correct extruder RD, then reduces oscillation and centers around the correct value.

#### Speed & Boost Multipliers
The default values of the speed and boost multipliers are almost certainly good but now you know what adjusting them will do.
```yml
sync_feedback_speed_multiplier: 3       # % "twolevel" gear speed delta to keep filament neutral in buffer (recommend 3%)
sync_feedback_boost_multiplier: 3       # % "twolevel" extra gear speed boost for finding initial neutral position (recommend 3%)
```

> [!NOTE]
> Unlike earlier Happy Hare **Dual** micro-switch logic, with Flowguard, all three micro switch based sensor types (**TO**, **CO**, and **D**) now operate by continuously oscillating between activated and deactivated states in a bang bang control pattern. Do not be alarmed, this is by design and expected behaviour. It allows for continuous seeking of the correct RD and is fundmental to the "two-level" logic. It in no way effects your print quality!

### ![#c5f015](resources/c5f015.png) EKF Mode (Type-**P**)

This mode of operation is available with analog type-P sensors and is very accurate. The autotuner employes an adaptive Extended Kalman Filter (EKF) to correlate sensor feedback data with extruder demands and motion, allowing it to continuously estimate the effective `rotation_distance` for the gear (follower) stepper. The EKF models how tension, compression, or positional signals evolve in response to extruder movement and uses this information to infer `rotation_distance` and adjustments needed to keep the following gear stepper synchronised—either increasing to catch up or decreasing to avoid overshooting the extruder.

Happy Hare's EKF tuning was developed and tested using two of the more commonly available proportional options: the standalone [FPS board](https://github.com/OpenAMSOrg/filament-buffer) from OpenAMS Project, and [PFS Sensor](https://github.com/kashine6/Proportional-Sync-Feedback-Sensor) with ADC GPIO's fitted with and without pull-up resistors. However it is designed to work with all analog sensors - let us know if it doesn't!

If you are interested, a Kalman filter is "an algorithm for estimating and predicting the state of a system in the presence of uncertainty, such as measurement noise or unknown influences of external factors. The Kalman Filter is an essential tool in areas like object tracking". It is extremely applicable to motor synchronization in a 3D-printer context as can be seen by this, rather uneventful plot:

<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_Simulation.png" width="100%" alt="AutoTune with P Sensor"></p>

Explanation: Similar to the Type-CO plot earlier, the gear steppers intial RD is 20, then the extruder is 20.5. The blue plot shows how Happy Hare dynamically modifes the gear's RD to very quickly lock in on the correct (AutoTune) value. This setup is extremely tolerant to noise and results in almost perfect synchronization even as the extruder changes, for example as a result of infill-underextrusion.

### ![#c5f015](resources/c5f015.png) Extruder Movement Threshold

There is just one more setting that you may want to tweak and this is how much extruder movement is allowed before the AutoTuner runs and this is applicable to all senser types. Note that regardless of this setting the AutoTuner will run when the sensor is an an extreme limit to be as reactive as possible to filament tension issues.

This setting specified in mm the distance the extruder moves between checks. The default 5mm has been found to be a good value but it should be larger than the largest retraction distance but not too large. Also below 5mm is probably uncessary and potentially could increase the chances for TTC (Timer Too Close) errors by adding uncessary rpi load.

```yaml
sync_feedback_extrude_threshold: 5      # Extruder movement (mm) for updates (keep small but set > retract distance)
```

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) FlowGuard Clog/Tangle detection

FlowGuard is Happy Hare's filament monitoring system. It is capable of detecting and handling filament **runouts**, extruder **clogs**, MMU spool **tangles**. In a nutshell many sensors can contribute to FlowGuard including:
- pre-gate, post-gear, gate, extruder (entry) and toolhead sensors and **Encoder** can all trigger **Runout**
- Sync-Feedback sensor and Encoder can detect and trigger **Clog**
- Sync-Feedback sensor and Encoder can detect and trigger **Tangle**

With the Sync-Feedback "buffer" sensor, FlowGuard intelligently monitors filament tension, compression, and positional data, coordinating stepper synchronisation actions, including enhanced detection of extruder clogs and MMU tangles. All Flowguard options are configured and managed in the same way, regardless of the type of sync-feedback sensor fitted.


### Enable/Disable FlowGuard
Flowguard can be enabled for disabled in `mmu_parameters.cfg` with:
```yaml
flowguard_enabled: 0        # 0 = Flowguard protection disabled, 1 = Enabled
```

Flowguard clog / tangle detection can also be dynamically `enabled` | `disabled` using the following arguments.  
Execute `MMU_FLOWGUARD` without arguments to display the current status. 

```yaml
MMU_FLOWGUARD: Enable/disable FlowGuard (clog-tangle detection)
└ HELP           = [1]   display help & options
└ ENABLE         = [1|0] enable/disable FlowGuard clog/tangle detection

MMU_FLOWGUARD 
FlowGuard monitoring feature is enabled (not currently active)
```

<br>
Dynamically control sync-feedback behaviour as below. Post filament load, Flowguard will automatically attempt to adjust filament tension and centre and / or move the sync-feedback sensor shuttle back from either extreme to prevent issues and triggering clogs / tangles when the print resumes. `MMU_SYNC_FEEDBACK ADJUST_TENSION=1` is also called from the optional `MMU_PURGE` and `BLOBIFIER` macros post purging / blobbing.

Execute without arguments to display the current status.

<br>

### FlowGuard Max Relief & Max Motion
TODO .. advice on setting, reference to debugging
```yaml
# The flowguard_max_relief is the amount of relief movement (mm) that Happy Hare will wait until triggering a clog or runout.
# A smaller value is more sensitive to triggering. Since the relief depends on 'sync_feedback_speed_multiplier' and
# 'sync_feedback_buffer_range'. It is generally a good starting point if using 5% sync_feedback_speed_multiplier to use
# about the same distance as sync_feedback_buffer_range. Note that one sided switches (Compression-only and Tension-only)
# can generally be lower.
flowguard_max_relief: 8

# The max_motion is the absolute max permitted extruder movement while the sensor is in an extreme state. Consider this
# added protection on top of the primary max_relief amount. Again a smaller value is more sensitive to triggering.
# Note that this will have to increase if 'sync_feedback_speed_multiplier' is decreased because of slower recovery.
flowguard_max_motion: 120
```

### FlowGuard with Encoder
TODO - mention briefly and refer to encoder page
```yml
# Encoder runout/clog/tangle detection watches for movement over either a static or automatically adjusted distance - if
# no encoder movement is seen when the extruder moves this distance runout/ clog/tangle event will be generated. Allowing
# the distance to be adjusted automatically (mode=2) will generally allow for a quicker trigger but use a static length
# (mode=1, set max_motion) if you get false triggers (see flowguard guide on wiki for more details)
# Note that this feature cannot disinguish between clog or tangle.
flowguard_encoder_mode: 2               # 0 = Disable, 1 = Static length clog detection, 2 = Automatic length clog detection

# The encoder_max_motion is the absolute max permitted extruder movement without the encoder seeing movement when using
# status mode (mode=1). Smaller values are more sensitive but beware of going too small - slack and friction in the
# bowden may cause gaps in encoder movement.
# Note that this value is overriden by any calibrated value stored in 'mmu_vars.cfg' if in automatic mode (mode=2).
flowguard_encoder_max_motion: 20
```

### FlowGuard debugging
TODO - false trips and what to do. Maybe combine with max relief / max motion

### FlowGuard in Mainsail/Fluidd
TODO
<p align="center"><img src="Synchronized-Gear-Extruder/Encoder_Meter.png" width="500" alt="Encoder Clog Meter"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Sync_Feedback_Meter.png" width="500" alt="Sync-Feedback FlowGuard Meter"></p>

### Interpreting Telemetry
TODO

<p align="center"><img src="Synchronized-Gear-Extruder/Tuning_Flowguard.png" width="600" alt="Diagnosing flowguard triggers"></p>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) How-to: Enabling telemetry logs

To help you better understand and tune Flowguard behaviour and settings, enabling this option will log detailed EKF telemetry and model data for each gate used in a print or loaded when not printing to ``sync_<gate>.jsonl`` files stored in ``~/printer_data/logs``. These files are deleted and recreated at the start of each new print job, so be sure to copy or move them elsewhere if you want to retain them for post processing.

```yaml
# If defined this forces debugging to a telemetry log file "sync_<gate>.jsonl". This is great if trying to tune clog/tangle
# detection or for getting help on the Happy Hare forum. To plot graph of sync-feedback operation, run:
#  ~/Happy-Hare/utils/plot_sync_feedback.sh
#
sync_feedback_debug_log: 0      # 0 = disable (normal operation), 1 = enable telemetry log (for debugging)
```

The `~/Happy-Hare/utils/plot_sync_feedback.sh` script is provided to process and analyse Flowguard telemetry files, generating a graphical representation of the results as a png for review. When executed on a desktop system with a graphical (non headless) environment, it will launch an interactive viewer that allows you to zoom in and inspect the data in greater detail. If not, it will simply generate a png file in the local directory where the script was executed.

Example commands to run `plot_sync_feedback.sh` to analyse the telemetry file for gate 5 and copying the png results to the printer config directory so you can view it in Mainsail or Fluidd:

```yaml
source ~/klippy-env/bin/activate
~/Happy-Hare/utils/plot_sync_feedback.sh ~/printer_data/logs/sync_5.jsonl 
Saved plot to sim_plot.png
mv sim_plot.png printer_data/config
```
![alt text](sim_plot_normal_P.png)

> [!WARNING]
> Do not attempt to execute `plot_sync_feedback.sh` on the rpi during an active print.  This is a CPU intensive process and will likely trigger TTC errors and Klipper to shutdown. If you really want to run, copy the file to your laptop, load Happy Hare on that and run from there.







========= REVIEWING vvv ==========

TODO: MOVE TO FLOWGUARD SECTION:
The algorithm also applies guardrails to help detect conditions such as clogs or MMU tangles when the EKF can no longer maintain synchronisation within a reasonable (sane) `rotation_distance` range, with behaviour depending on the type of sensor installed.  The active Flowguard state can be monitored and visualised via Mainsail and Fluidd Happy Hare dashboard tiles. 
Flowguard intelligently monitors filament tension, compression, and positional data, coordinating stepper synchronisation actions, including enhanced detection of extruder clogs and MMU tangles. All Flowguard options are configured and managed in the same way, regardless of the type of sync-feedback sensor fitted.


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
#   ^                    ^
sync_feedback_buffer_range:                 # Travel in "buffer" between compression/tension or one sensor and end (see above)
sync_feedback_buffer_maxrange:              # Absolute maximum end-to-end travel (mm) provided by buffer (see above) 
```

### mmu_hardware.cfg: 

> [!NOTE] 
> Proportional Feedback sensors must be plugged into an ADC capable GPIO port to function correctly

Set the ADC GPIO pin the proportional sync-feedback sensor is plugged into. Other settings will be updated and set after its calibrated. 

<br>

## Flowguard Configuration `mmu_parameters.cfg`:

 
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

<br><br>

#### Enable | Disable Flowguard

```yaml
# Encoder detection: This monitors encoder movement and compares to extruder (only available if encoder is fitted)
flowguard_enabled: 0            # 0 = Flowguard protection disabled, 1 = Enabled
```

<br>

### Sync Feedback Debugging


### Interpreting Flowguard Telemetry
To be completed

<p align="center"><img src="Synchronized-Gear-Extruder/Switch_Based_Sensor_Compressed.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-D_Simulation_Tangle.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-D_Simulation.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_All_Sensors.png" width="250" alt="XXX"></p>
<p align="center"><img src="Synchronized-Gear-Extruder/Type-P_Simulation_Tangle.png" width="250" alt="XXX"></p>
