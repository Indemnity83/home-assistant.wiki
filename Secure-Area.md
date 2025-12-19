# 🔒 Secure Area Script Blueprint

A composable script blueprint that secures one or more areas by locking doors, closing garages, and notifying about open windows or doors.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FIndemnity83%2Fhome-assistant%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fsecure-area.yaml)

## Overview

This script blueprint creates a callable script that secures areas by locking locks, closing garage doors, and sending notifications if windows or exterior doors are open. Designed to be composed into higher-level automations like "Goodnight" or "Goodbye".

## Features

- **Multi-area support**: Secure one or more areas at once
- **Automatic lock engagement**: Locks all locks in selected areas
- **Garage door closure**: Closes all garage doors
- **Window monitoring**: Notifies if windows are open
- **Exterior door alerts**: Notifies if exterior doors are open (requires label)
- **Parallel execution**: Can run multiple instances simultaneously

## Installation

1. Click the import badge above
2. Create a script instance (suggested name: "Secure Area")
3. The script will be available as `script.secure_area` (or your custom name)

## Parameters

### `target_area` (required)
One or more Home Assistant areas to secure.

### `notify_service` (optional)
Notification service to use. Defaults to `notify.notify`.

Examples:
- `notify.notify` (default, all notification services)
- `notify.mobile_app_iphone`
- `notify.persistent_notification`

## Important: Label Requirement

**The `exterior_door` label must be applied to exterior door sensors.**

### How to Apply the Label

1. Go to Settings → Devices & Services
2. Find each exterior door sensor (front door, back door, etc.)
3. Click on the entity
4. Add the label `exterior_door`

### Which Doors Need This Label?

**Apply to:**
- Front door
- Back door
- Garage entry door
- Side gates
- Any door leading outside

**Do NOT apply to:**
- Interior doors (bedrooms, bathrooms, closets)
- Garage vehicle doors (these are `cover` entities)

## Usage Examples

### From an Automation

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.secure_area
    data:
      target_area:
        - living_room
        - bedroom
        - garage
```

### With Custom Notification Service

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.secure_area
    data:
      target_area:
        - living_room
        - bedroom
      notify_service: notify.mobile_app_iphone
```

### Goodnight Routine

```yaml
action:
  # Secure all areas
  - service: script.turn_on
    target:
      entity_id: script.secure_area
    data:
      target_area:
        - living_room
        - bedroom
        - kitchen
        - garage
        - office
      notify_service: notify.mobile_app_iphone

  # Then shut down (separate script)
  - service: script.turn_on
    target:
      entity_id: script.shutdown_area
    data:
      target_area:
        - living_room
        - kitchen
      shutdown_options:
        - lights
        - media
```

### Goodbye (Leaving Home)

```yaml
action:
  - service: script.turn_on
    target:
      entity_id: script.secure_area
    data:
      target_area:
        - living_room
        - bedroom
        - kitchen
        - garage
        - office
```

## What Gets Secured

### Locks
All `lock` entities in the selected areas will be locked.

### Garage Doors
All `cover` entities with `device_class: garage` will be closed.

### Notifications

**Windows**: All `binary_sensor` entities with `device_class: window` that are `on` (open) will trigger a notification.

**Exterior Doors**: All `binary_sensor` entities with `device_class: door` that have the `exterior_door` label and are `on` (open) will trigger a notification.

## Behavior

The script does **not** block or fail if windows/doors are open. It will:
1. Send notifications about any open windows
2. Send notifications about any open exterior doors
3. Proceed with closing garage doors
4. Proceed with locking locks

This allows you to be informed of issues while still securing what can be secured.

## Requirements

- Areas properly assigned in Home Assistant
- Devices have appropriate `device_class` values:
  - Windows: `device_class: window`
  - Doors: `device_class: door`
  - Garage doors: `device_class: garage`
- **Exterior door sensors must have the `exterior_door` label**
- A notification service configured

## Troubleshooting

### Not Getting Notifications About Open Doors

**Check the `exterior_door` label:**
1. Verify the label exists: Settings → System → Labels
2. Verify it's applied to the correct door sensors
3. Label name must be exactly `exterior_door` (lowercase, no spaces)

### Locks Not Locking

- Verify lock entities are assigned to the specified areas
- Check lock battery status (low battery can prevent locking)
- Ensure locks are online and responding
- Check Home Assistant logs for specific lock errors

### Garage Doors Not Closing

- Verify `device_class: garage` is set on garage door covers
- Ensure garage doors are assigned to the correct areas
- Check for safety sensors preventing closure
- Some garage door openers have physical overrides

### Getting Notifications for Interior Doors

**Remove the `exterior_door` label from interior doors:**
1. Go to the door sensor entity
2. Remove the `exterior_door` label
3. Interior doors without this label won't trigger notifications

## See Also

- **[Shutdown Area](Shutdown-Area)** - Companion script for powering down subsystems
- **[Script Blueprint Architecture](Home#-architecture)** - Understanding the design
