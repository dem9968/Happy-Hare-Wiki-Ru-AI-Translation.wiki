#### Page Sections:

- [Supported Placeholders](#---supported-placeholders)
  - [!referenced_tools!](#placeholder-referenced_tools)
  - [!total_toolchanges!](#placeholder-total_toolchanges)
  - [!filament_names!](#placeholder-filament_names)
  - [!materials!](#placeholder-materials)
  - [!colors!](#placeholder-colors)
  - [!temperatures!](#placeholder-temperatures)
  - [!purge_volumes!](#placeholder-purge_volumes)
- [Next Toolhead Position](#---next-toolhead-position)


Happy Hare now provides a moonraker gcode preprocesser that parses uploaded gcode files prior to storage and can insert useful metadata that can then be passed into your `START_PRINT` macro to provide useful functionality.

This support is added to Moonraker configuration during installation but can be added manually by inserting the following lines into your `moonraker.conf` file and restarting Moonraker. Setting `enable_file_preprocessor: False` will disable this functionality.

```yaml
[mmu_server]
enable_file_preprocessor: True
```

The functionality is similar to the "placeholder" substitution that many slicers do.  For example if you use `{first_layer_bed_temperature}` in PrusaSlicer, it will substitute this placeholder with the actual bed temperature for the first layer.  When used in conjunction with a call to your `START_PRINT` macro you can pass parameters to use at print time. E.g. by defining your "start" G-Code as:

```text
START_PRINT INITIAL_BED_TEMP={first_layer_bed_temperature} ....
```

Your `START_PRINT` macro thus gets the initial bed temperatures passed as an integer parameter.

<br>

The Happy Hare pre-processor implements similar functionality but runs when the file is uploaded to Moonraker. To distinguish from Slicer added tokens, this pre-processor delimits placeholders with `!` marks. Note that this does not duplicate all the Slicer placeholders but provides an extensible mechanism to implement anything missing in the slicer.

> [!IMPORTANT]  
> The preprocessing is quite efficient but for very large gcode files could exceed the moonraker default of 20 seconds resulting in a moonraker error. To address this, set:<br>
> ```yml
> [file_manager]
> default_metadata_parser_timeout: 120
> ```
> (with other options in the file_manager section)

> [!NOTE]  
> The `{referenced_tools}` placeholder has been submitted as a PR for PrusaSlicer (over 3 years ago!) but it has not yet been incorporated, so you can use `!referenced_tools!` instead!

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Supported Placeholders

### Placeholder: `!referenced_tools!`

This placeholder is substituted with a comma separated list of tools used in a print.  If there are no toolchanges (non MMU print) it will be an empty string. E.g. `0,2,5,6` means that T0, T2, T5 and T6 are used in the print.

__Why is this useful?__
<br>
When combined with the `MMU_CHECK_GATE TOOLS=` functionality and placed in your `START_PRINT` macro it allows for up-front verification that all required tools are present before commencing the print!

To implement incorporate into your start g-code on your Slicer:

```yaml
START_PRINT REFERENCED_TOOLS=!referenced_tools! INITIAL_TOOL={initial_tool} ...the other parameters...
```

Then in you print start macro add logic similar to:

```jinja
[gcode_macro START_PRINT]
description: Called when starting print
gcode:
    {% set REFERENCED_TOOLS = params.REFERENCED_TOOLS|default("")|string %}
    {% set INITIAL_TOOL = params.INITIAL_TOOL|default(0)|int %}

    {% if REFERENCED_TOOLS == "!referenced_tools!" %}
        RESPOND MSG="Happy Hare gcode pre-processor is disabled"
        {% set REFERENCED_TOOLS = INITIAL_TOOL %}
    {% elif REFERENCED_TOOLS == "" %}
        RESPOND MSG="Happy Hare single color print"
        {% set REFERENCED_TOOLS = INITIAL_TOOL %}
    {% endif %}

    ; other logic..

    MMU_CHECK_GATE TOOLS={REFERENCED_TOOLS}

    ; other logic..

    MMU_CHANGE_TOOL STANDALONE=1 TOOL={INITIAL_TOOL}    # Optional: load initial tool
```

> [!NOTE]  
>
> - `MMU_CHECK_GATE TOOLS=` with empty string will be ignored by Happy Hare.<br>
> - Any tool that was loaded prior to calling `MMU_CHECK_GATE` will be automatically restored at the end of the checking procedure.<br>
> - In the gcode snippet above we also pass in the slicer placeholder {initial_tool} because single color prints have no tool changes and thus `REFERENCED_TOOLS` (which counts `Tx` commands) will be empty. This code will ensure that `REFERENCED_TOOLS` will always contain the initial tool.

### Placeholder: `!total_toolchanges!`

This placeholder is substituted with a count of the number of toolchanges in a print (excluding the initial tool). Whilst some slicers support `{total_toolchanges}` as a placeholder using `!total_toolchanges!` will always work. If passed in to Happy Hare during print start as recommended, a countdown of changes will be maintained.

### Placeholder: `!filament_names!`

This placeholder is substituted with a comma separated list of filament names assigned to each extruder in the slicer. This is just informational and is persisted in the `slicer_tool_map` by the default Happy Hare startup macros.

### Placeholder: `!materials!`

This placeholder is substituted with a comma separated list of filament material type assigned to each extruder in the slicer. This is just informational and is persisted in the `slicer_tool_map` by the default Happy Hare startup macros. Note that is is used is the optional filament automap feature.

### Placeholder: `!colors!`

This placeholder is substituted with a comma separated list of extruder colors as defined in the slicer. This could be used to setup the filament colors in the MMU gate map.  Although the colors defined in the slicer have nothing to do with the actual filaments loaded in the MMU it might be convenient (if not using spoolman) to transfer over the colors from the slicer gcode file, light LEDs on the MMU and perform a visual match on the whether the correct filaments are loaded

To implement incorporate into your start g-code on your Slicer:

```yaml
START_PRINT COLORS=!colors! ...the other parameters...
```

Then in you print start macro add logic similar to:

```jinja
[gcode_macro START_PRINT]
description: Called when starting print
gcode:
    {% set COLORS = params.COLORS|default("")|string %}
    {% set colors = COLORS.split(",") %}
    {% set ttg_map = printer.mmu.ttg_map %}

    {% for color in colors %}
        {% set tool = loop.index0 %}
        {% set gate = ttg_map[tool] %}                  # Make sure map to correct gate in case of TTG map
        MMU_GATE_MAP GATE={gate} COLOR={color}          # Register the filament color against correct gate in gate map
    {% endfor %}
```

To see the colors displayed you need to enable LED support and use the `filament_color` effect. E.g. to display both on exit led and the color of current filament on the status led:

```text
MMU_LED EXIT_EFFECT=filament_color STATUS_EFFECT=filament_color
```

Note that this is used as an example only because the default [recommended](Slicer-Setup) `MMU_START_SETUP` macro will store the slicer colors in the "slicer tool map" and the slicer defined colors can simply be displayed by setting the led effect to `slicer_color` :-)  But using the above as a guide you can do other creative things with slicer defined colors.

> [!NOTE]  
> Filament colors are available in RGB float from to directly drive other leds by accessing the printer variables: `printer.mmu.gate_color_rbg` (filament colors in the gate map) and `printer.mmu.slicer_color_rgb` (filament colors defined by slicer).  These contains a list of truples contains the 0-1.0 value for each of the R,G,B pixels.  See [led doc](Led-Support) for more details.

### Placeholder: `!temperatures!`

This placeholder is substituted with a comma separated list of filament temperatures as defined in the slicer. It is used by Happy Hare to set the default temperature for that filament if a filament is changed out of a print (in print the slicer is in full control).

### Placeholder: `!purge_volumes!`

This placeholder is substituted with a comma separated list of NxN purge volumes (see [Purging](Tip-Forming-and-Purging)) used when changing from tool X to tool Y.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Next Toolhead Position
Happy Hare responds to the normal `Tx` toolhead selection commands but, in order to support advanced toolhead positioning after a toolchange, it can replace these references to a form:

```text
MMU_CHANGE_TOOL TOOL=2 NEXT_POS="26.456,156.4363" ; T2

```
This option is controlled by this option in the `[mmu_server]` section of `moonraker.conf`:

```yaml
enable_toolchange_next_pos: True
```

Note that it is harmless to always enable this option but it must be enabled to allow the ["return to next position"](Toolchange-Movement#---return-to-print-movement) functionality after a toolchange.
