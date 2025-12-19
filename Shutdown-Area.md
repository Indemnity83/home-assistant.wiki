# 🛑 Shutdown Area Script Blueprint

A composable script blueprint that powers down selected subsystems in one or more areas.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FIndemnity83%2Fhome-assistant%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fshutdown-area.yaml)

## Overview

This script blueprint creates a callable script that can shut down various subsystems (lights, fans, media players, shades) in selected areas. It's designed to be a building block for higher-level automations like "Goodnight", "Goodbye", or "Work Time".

## Features

- **Selective shutdown**: Choose which subsystems to shut down (lights, fans, media, blinds)
- **Multi-area support**: Target one or more areas at once
- **Safe shade operation**: Won't close shades if corresponding windows are open
- **Media player cleanup**: Unjoins grouped speakers before stopping
- **Parallel execution**: Can run multiple instances simultaneously

## Installation

1. Click the import badge above
2. Create a script instance (suggested name: "Shutdown Area")
3. The script will be available as `script.shutdown_area` (or your custom name)

## Parameters

### `target_area` (required)
One or more Home Assistant areas to shut down.

### `shutdown_options` (required)
Select which subsystems to shut down:
- **lights** - Turn off all lights
- **fans** - Turn off all fans
- **media** - Unjoin and stop all media players
- **blinds** - Close all shades (with window safety check)

## Usage Examples

### From an Automation

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.shutdown_area
    data:
      target_area:
        - living_room
        - kitchen
      shutdown_options:
        - lights
        - fans
        - blinds
```

### Goodnight Routine

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.shutdown_area
    data:
      target_area:
        - living_room
        - kitchen
        - bathroom
      shutdown_options:
        - lights
        - media
        - blinds
        # Note: Excluding fans if you run them at night
```

### Goodbye (Leaving Home)

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.shutdown_area
    data:
      target_area:
        - living_room
        - bedroom
        - kitchen
        - bathroom
      shutdown_options:
        - lights
        - fans
        - media
        - blinds
```

## Window/Shade Safety Feature

The script includes a safety check to prevent closing shades when windows are open.

### Naming Convention

For each shade, the script looks for a corresponding window sensor:
- Shade: `cover.bedroom_blinds`
- Expected window sensor: `binary_sensor.bedroom_blinds`

### Behavior

- **Window sensor doesn't exist**: Shade will close (safe default)
- **Window sensor exists and is closed (`off`)**: Shade will close
- **Window sensor exists and is open (`on`)**: Shade will NOT close

### Customizing This Behavior

If your entities don't follow this convention:
1. Rename entities to match the pattern
2. Modify the script to use labels instead
3. Remove the safety check if not needed

## Requirements

- Areas properly assigned in Home Assistant
- Devices have appropriate `device_class` values:
  - Shades: `device_class: shade`
- For window safety: Window sensors named to match shade entities

## Common Patterns

### Selective Bedtime
Shut down common areas but leave bedrooms running:
```yaml
target_area:
  - living_room
  - kitchen
  - hallway
shutdown_options:
  - lights
  - media
```

### Area-Specific Control
Different areas, different subsystems:
```yaml
# First call - lights only in bedrooms
- service: script.turn_on
  target:
    entity_id: script.shutdown_area
  data:
    target_area:
      - bedroom
    shutdown_options:
      - lights

# Second call - everything in common areas
- service: script.turn_on
  target:
    entity_id: script.shutdown_area
  data:
    target_area:
      - living_room
      - kitchen
    shutdown_options:
      - lights
      - fans
      - media
      - blinds
```

## Troubleshooting

### Shades aren't closing
- Verify `device_class: shade` is set on cover entities
- Check if window sensors are preventing closure
- Review entity naming convention matches expectations

### Media players not stopping
- Ensure media players are assigned to the correct areas
- Check that `media` is included in `shutdown_options`
- Some media players may not support `unjoin` - errors are suppressed with `continue_on_error`

### Some devices not shutting down
- Verify devices are assigned to the specified areas
- Check device availability (offline devices won't respond)
- Errors are suppressed to allow partial success

## See Also

- **[Secure Area](Secure-Area)** - Companion script for locking and securing
- **[Script Blueprint Architecture](Home#-architecture)** - Understanding the design
