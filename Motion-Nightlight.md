# 🔦 Motion Nightlight Automation Blueprint

A lux-based motion-activated light automation with optional fade transitions.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FIndemnity83%2Fhome-assistant%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fmotion_nightlight.yaml)

## Overview

This blueprint turns on a light when motion is detected **and** the ambient light is below a configurable lux threshold (or the light is already on). Perfect for nightlights, hallways, and bathrooms.

Designed with the [ThirdReality Multifunction Night Light](https://amzn.to/42qSZyK) in mind, but works with any dimmable light.

## Features

- **Lux-based activation**: Only turns on when it's actually dark
- **Optional transitions**: Fade in/out over a configurable duration, or 0 for instant on/off
- **Customizable settings**: Brightness, color temperature, timeout
- **No time-based logic**: Uses ambient light sensor instead of time of day
- **Restart mode**: New motion resets the timer

## Installation

1. Click the import badge above
2. Configure the automation with your devices
3. Test and adjust lux threshold as needed

## Configuration

### Motion Sensor
Select a motion sensor (`binary_sensor` with `device_class: motion`)

### Light
Select one or more lights to control.

### Brightness (%)
Light brightness when activated (1-100%). Default: 50%

### Color Temperature
Warmth of the light. Default: Warm White (2700K)

Available options:
- Candlelight (2000K) - Very warm, orange glow
- Ultra Warm (2200K) - Warm amber
- **Warm White (2700K)** - Standard warm white
- Soft White (3000K) - Slightly cooler
- Neutral White (3500K) - Balanced
- Cool White (4000K) - Crisp white
- Daylight (5000K) - Bright, blue-tinted

### Transition Duration
How long the fade in/out takes. Default: 3 seconds. Set to 0 to turn on instantly, so the light is already on as you walk past rather than ramping up behind you.

### Wait Time After No Motion
How long to wait after motion stops before turning off. Default: 120 seconds (2 minutes)

### Illuminance Sensor
Select a light sensor (`sensor` with `device_class: illuminance`)

### Lux Cutoff
Maximum ambient light level for activation. Light only turns on if current lux is **below** this value. Default: 30 lux

## Usage Examples

### Bathroom Night Light
```yaml
Motion Sensor: binary_sensor.bathroom_motion
Light: light.bathroom_nightlight
Brightness: 30%
Color Temperature: Candlelight (1800K)
Transition: 5 seconds
Wait Time: 180 seconds
Illuminance Sensor: sensor.bathroom_light_level
Lux Cutoff: 20
```

### Hallway Guide Light
```yaml
Motion Sensor: binary_sensor.hallway_motion
Light: light.hallway_strip
Brightness: 50%
Color Temperature: Warm White (2700K)
Transition: 3 seconds
Wait Time: 120 seconds
Illuminance Sensor: sensor.hallway_light_level
Lux Cutoff: 30
```

### Kids Room Night Light
```yaml
Motion Sensor: binary_sensor.kids_room_motion
Light: light.kids_nightlight
Brightness: 40%
Color Temperature: Ultra Warm (2200K)
Transition: 4 seconds
Wait Time: 300 seconds
Illuminance Sensor: sensor.kids_room_light_level
Lux Cutoff: 25
```

## How It Works

1. Motion is detected
2. Blueprint checks ambient light level
3. If lux < cutoff threshold, **or** the light is already on:
   - Light turns on (or fades on) with specified brightness/color temp
   - Waits for motion to stop
   - Waits additional timeout period
   - Light fades off
4. If lux ≥ cutoff and the light is off: Nothing happens (room is already bright enough)

## Behavior Notes

### Restart Mode
This blueprint uses `mode: restart`. When new motion is detected while the light is on, the automation restarts, resetting the countdown timer. An already-on light skips the lux check, because the light's own glow can push a nearby sensor over the cutoff and would otherwise stop the timer from resetting.

### Color Temperature
Lights are sent `color_temp_kelvin`, so the blueprint works on Home Assistant releases that removed the old mireds-based `color_temp` option. The input keeps its original values, so existing automations continue to work after re-importing.

### Multiple Lights
You can select multiple lights. They'll all turn on/off together with the same settings.

### Lux Threshold Tuning
Start with 30 lux and adjust:
- **Too sensitive** (turns on when not needed): Lower the threshold (e.g., 20)
- **Not sensitive enough** (doesn't turn on when dark): Raise the threshold (e.g., 40)

## Requirements

- Motion sensor with `device_class: motion`
- Dimmable light(s) that support color temperature
- Illuminance sensor with `device_class: illuminance`

## Troubleshooting

### Light turns on during the day
- **Lower the lux cutoff** - Current ambient light exceeds your threshold
- Check illuminance sensor placement (should measure room light, not direct sunlight)

### Light doesn't turn on at night
- **Raise the lux cutoff** - Room may have ambient light from windows/electronics
- Verify illuminance sensor is reporting correct values
- Check motion sensor is triggering properly

### Light turns off too quickly
- Increase the "Wait time after no motion" value
- Note: Motion must stop first, then the wait time begins

### Light turns off while still moving
- Check motion sensor detection range
- Some motion sensors have a "blind time" after detecting motion
- Consider adding multiple motion sensors for better coverage

### Lights don't dim smoothly
- Verify lights support dimming
- Some lights have minimum transition times
- Non-dimmable bulbs will just turn on/off instantly

## Advanced Customization

### Different Settings Per Time of Day
Create two instances of this blueprint:
1. "Night Light" - Very dim, warm (1800K)
2. "Morning Light" - Brighter, neutral (3500K)

Then use an automation to enable/disable based on time.

### Zone-Based Activation
Use Home Assistant's zone tracking with presence detection to only enable when home.

## See Also

- **[Smart HVAC Control](Smart-HVAC-Control)** - Another sensor-based automation
- **[Whole House Fan Controller](Whole-House-Fan-Controller)** - Temperature-based automation
