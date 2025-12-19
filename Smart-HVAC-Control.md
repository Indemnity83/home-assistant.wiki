# ❄️ Smart HVAC Control Automation Blueprint

Solar-aware climate control with occupancy detection and door/window monitoring.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FIndemnity83%2Fhome-assistant%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fsmart_hvac_control.yaml)

## Overview

This blueprint intelligently manages your thermostat based on occupancy, door/window status, and solar power availability. Perfect for homes with solar panels that want to use excess energy for cooling.

## Features

- **Solar-aware cooling**: Uses excess solar power for aggressive cooling
- **Occupancy-based**: Switches to eco mode when nobody is home
- **Window/door monitoring**: Prevents cooling with windows open (5-minute grace period)
- **Load-adjusted calculations**: Accounts for A/C power draw when calculating available power
- **Automatic HVAC control**: Switches between cool, eco, and off modes

## Installation

1. Click the import badge above
2. Configure with your sensors and thermostat
3. Calibrate A/C load and power thresholds for your system

## Configuration

### Doors and Windows
Select exterior doors and windows. HVAC turns off if any remain open for 5+ minutes.

### Thermostat
Your climate device (must support cool mode and eco preset).

### Cooling Setpoint Temperature
Target temperature (°F) when abundant power is available. Default: 70°F

### Outside Temperature Sensor
Outdoor temperature sensor for comparison.

### Net Consumption Sensor
Power meter showing net consumption (W). **Negative values = exporting to grid.**

Must measure net consumption (production minus usage).

### A/C Load (Watts)
Typical power draw when your A/C is cooling. Default: 3500W

Used to calculate available power when A/C is already running.

### Abundant Power Threshold (Watts)
Minimum export surplus to consider power "abundant". Default: 500W

Example: If net consumption is -2000W (exporting 2000W) and threshold is 500W, cooling is allowed.

### Occupancy Sensor
Binary sensor or input_boolean. `on` = someone is home, `off` = nobody home.

## How It Works

### Power Calculation

The blueprint calculates "adjusted consumption" to determine if abundant power is available:

```
IF A/C is currently cooling:
  adjusted_consumption = net_consumption + A/C_load
ELSE:
  adjusted_consumption = net_consumption
```

**Abundant power is available when:**
```
adjusted_consumption <= -abundant_power_threshold
```

### Decision Logic

The automation checks conditions in this order:

1. **Any door/window open for 5+ minutes** → Turn HVAC off
2. **Nobody home** → Set to eco mode
3. **Abundant power available** → Cool to setpoint
4. **Default** → Set to eco mode

## Usage Examples

### Typical Solar Home

```yaml
Doors and Windows:
  - binary_sensor.front_door
  - binary_sensor.back_door
  - binary_sensor.living_room_window
  - binary_sensor.bedroom_window
Thermostat: climate.main_thermostat
Cooling Setpoint: 70°F
Outside Temperature: sensor.outdoor_temperature
Net Consumption: sensor.home_net_power
A/C Load: 3500W
Abundant Power Threshold: 500W
Occupancy: input_boolean.someone_home
```

### Large A/C System

```yaml
A/C Load: 5000W  # Larger system
Abundant Power Threshold: 1000W  # More conservative
Cooling Setpoint: 68°F  # More aggressive when solar is available
```

### Small Solar Array

```yaml
A/C Load: 3000W
Abundant Power Threshold: 300W  # Less surplus needed
Cooling Setpoint: 72°F  # Less aggressive to avoid import
```

## Example Scenarios

### Scenario 1: Midday, Home, Sunny
- Occupancy: On (someone home)
- Solar production: 8000W
- Home usage: 2000W
- Net consumption: -6000W (exporting)
- A/C currently: Off

**Calculation:**
```
adjusted_consumption = -6000W (A/C is off, no adjustment)
-6000W <= -500W ✓ (abundant power available)
```

**Action:** Turn on cooling, set to 70°F

### Scenario 2: Midday, Home, A/C Running
- Occupancy: On
- Solar production: 8000W
- Home usage: 2000W
- A/C usage: 3500W
- Net consumption: -2500W (exporting, but less due to A/C)

**Calculation:**
```
adjusted_consumption = -2500W + 3500W = 1000W
1000W <= -500W ✗ (not abundant)
```

**Action:** Set to eco mode (solar can't support continued cooling)

### Scenario 3: Evening, Home, No Sun
- Occupancy: On
- Solar production: 0W
- Home usage: 2000W
- Net consumption: 2000W (importing)

**Calculation:**
```
adjusted_consumption = 2000W
2000W <= -500W ✗ (not abundant)
```

**Action:** Set to eco mode

### Scenario 4: Away From Home
- Occupancy: Off

**Action:** Set to eco mode (regardless of power availability)

### Scenario 5: Window Left Open
- Front door: Open for 5+ minutes

**Action:** Turn HVAC off (regardless of other conditions)

## Calibration Tips

### Finding Your A/C Load

1. Turn off most other appliances
2. Turn on A/C and let it stabilize
3. Check your power meter
4. Note the increase in consumption
5. Use this value for "A/C Load"

Typical ranges:
- Small window units: 1000-1500W
- Single-zone mini-split: 1500-2500W
- Central air (small home): 2500-3500W
- Central air (large home): 3500-5000W

### Setting the Power Threshold

Start with 500W and adjust:
- **Too aggressive** (importing power): Raise threshold (e.g., 1000W)
- **Too conservative** (not cooling enough): Lower threshold (e.g., 300W)

Monitor your net consumption when A/C cycles on/off to find the sweet spot.

## Requirements

- Smart thermostat supporting `cool` mode and `eco` preset
- Net power consumption sensor (negative = exporting)
- Outside temperature sensor
- Door/window sensors
- Occupancy tracking (person, group, or input_boolean)

## Troubleshooting

### A/C keeps switching between cool and eco

**The power threshold is too close to your actual consumption:**
- Increase the "Abundant Power Threshold" by 200-500W
- Verify your A/C load value is accurate
- Check for clouds causing rapid solar fluctuations

### A/C turns off during sunny days

**Check occupancy sensor:**
- Verify it's reporting correctly
- Ensure it's actually detecting presence

**Check net consumption sensor:**
- Verify negative values mean export
- Some sensors report export as positive - you may need a template sensor to invert

### A/C doesn't turn off when windows open

**Check the 5-minute delay:**
- Windows must remain open for 5 minutes before triggering
- This prevents brief openings from affecting HVAC

**Check door/window sensors:**
- Verify they're reporting correctly
- Ensure they're selected in the blueprint configuration

### A/C cools too aggressively

- Raise the "Cooling Setpoint Temperature"
- Increase the "Abundant Power Threshold"
- Reduce the "A/C Load" if you overestimated

## Advanced Customization

### Time-Based Rules
Create multiple instances:
- "Daytime Solar HVAC" - Active 8am-6pm
- "Nighttime Eco HVAC" - Active 6pm-8am

### Different Setpoints by Season
Adjust cooling setpoint:
- Summer: 68°F (more aggressive)
- Spring/Fall: 72°F (less aggressive)

## See Also

- **[Whole House Fan Controller](Whole-House-Fan-Controller)** - Complementary cooling automation
- **[Motion Nightlight](Motion-Nightlight)** - Another sensor-based blueprint
