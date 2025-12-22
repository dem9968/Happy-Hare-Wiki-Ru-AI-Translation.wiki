#### Page Sections:

### H/W Setup instructions
<hr>
<details>
<summary><strong>[ ⏷ EXPAND ME ⏷]</strong> for Micro-switch based Sync-Feedback Sensors... <strong>[EXPAND]</strong></summary>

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


### H/W Setup instructions
<details>
<summary><strong>![#f03c15](resources/f03c15.png)</strong> for Micro-switch based Sync-Feedback Sensors... <strong>[EXPAND]</strong></summary>

Simply specify the single or dual GPIO switch pins in the `[mmu_sensors]` portion of `mmu_hardware.cfg`. If the sensor is not fitted just leave blank (no need to delete or comment out parameters with Happy Hare). Use the `MMU_SENSORS` command whilst manually trigging to ensure the correct oriention - **Remember** that filament **tension** will usually occur with the buffer squeezed together. Make sure you have the correct pins defined.
</details>
<hr>
