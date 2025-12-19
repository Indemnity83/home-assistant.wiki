# 🌬️ Whole House Fan Controller Automation Blueprint

Temperature-based whole house fan automation with outdoor/indoor differential control.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FIndemnity83%2Fhome-assistant%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fwhole_house_fan_controller.yaml)

## Overview

This blueprint controls a whole house fan based on temperature differentials, door/window status, and temperature trends. It ensures efficient cooling while preventing ineffective operation.

Perfect for climates with cool evenings where you want to pull outdoor air through the house for free cooling.

## Features

- **Temperature differential based**: Only runs when outdoor < indoor
- **Requires open windows**: Won't run if all doors/windows are closed
- **Trend-aware**: Monitors temperature trends to detect diminishing effectiveness
- **Target temperature**: Stops when indoor reaches desired temp
- **Proactive notifications**: Alerts when windows should be opened
- **5-minute intervals**: Checks conditions regularly without excessive toggling

## Installation

1. Click the import badge above
2. Configure with your sensors and fan device
3. Set your target temperature
4. Enjoy automatic free cooling!

## Configuration

### Doors and Windows
Select doors/windows that should be open for the fan to operate. The fan requires at least one to be open.

### Whole House Fan
Your fan or switch entity that controls the whole house fan.

### Outside Temperature Sensor
Outdoor temperature sensor.

### Outside Temperature Trend Sensor
Binary sensor indicating outdoor temperature trend:
- `on` = rising
- `off` = falling

Create this using the [Trend integration](https://www.home-assistant.io/integrations/trend/).

### Indoor Temperature Sensor
Indoor temperature sensor (typically from thermostat or central sensor).

### Inside Temperature Trend Sensor
Binary sensor indicating indoor temperature trend:
- `on` = rising
- `off` = falling

Create this using the [Trend integration](https://www.home-assistant.io/integrations/trend/).

### Target Temperature
Desired indoor temperature (°F). Fan stops when reached. Default: 70°F

## How It Works

The automation runs **every 5 minutes** and checks conditions in this order:

### 1. Should Notify to Open Windows?
**Conditions:**
- Outdoor temp is 5°F+ cooler than indoor
- No windows/doors are open
- Outdoor temp is falling (not rising)

**Action:** Send notification suggesting opening windows

### 2. Should Turn Off (No Windows)?
**Conditions:**
- No windows/doors are open

**Action:** Turn off fan

### 3. Should Turn Off (Outdoor Warmer)?
**Conditions:**
- Outdoor temp > indoor temp
- Fan is currently on

**Action:** Turn off fan + send notification explaining why

### 4. Should Turn Off (Target Reached or Rising)?
**Conditions:**
- Fan is on
- Indoor temp is rising OR indoor <= target temp

**Action:** Turn off fan + send notification

### 5. Should Turn On?
**Conditions:**
- Outdoor temp < indoor temp
- Windows/doors are open

**Action:** Turn on fan

### 6. Default
**Action:** Turn off fan

## Usage Example

```yaml
Doors and Windows:
  - binary_sensor.front_door
  - binary_sensor.back_door
  - binary_sensor.bedroom_window
  - binary_sensor.living_room_window
Whole House Fan: fan.attic_fan
Outside Temperature: sensor.outdoor_temp
Outside Temp Trend: binary_sensor.outdoor_temp_trend
Indoor Temperature: sensor.thermostat_temperature
Inside Temp Trend: binary_sensor.indoor_temp_trend
Target Temperature: 70°F
```

## Creating Temperature Trend Sensors

Add to your `configuration.yaml`:

```yaml
binary_sensor:
  - platform: trend
    sensors:
      outdoor_temp_trend:
        entity_id: sensor.outdoor_temp
        friendly_name: "Outdoor Temperature Trend"
        sample_duration: 1800  # 30 minutes
        min_gradient: 0.0002   # Sensitivity (adjust as needed)

      indoor_temp_trend:
        entity_id: sensor.thermostat_temperature
        friendly_name: "Indoor Temperature Trend"
        sample_duration: 1800  # 30 minutes
        min_gradient: 0.0002
```

**Understanding Gradient:**
- Higher value = less sensitive (larger temp change needed)
- Lower value = more sensitive (smaller temp change detected)
- Start with 0.0002 and adjust based on your climate

## Example Scenarios

### Scenario 1: Perfect Evening Cooling
- Time: 7pm
- Outdoor: 65°F (falling)
- Indoor: 78°F
- Windows: Open
- Fan: Off

**Action:** Turn on fan (outdoor < indoor, windows open)

### Scenario 2: Target Reached
- Time: 10pm
- Outdoor: 60°F
- Indoor: 70°F (target)
- Fan: On

**Action:** Turn off fan + notify (target reached)

### Scenario 3: Should Open Windows
- Time: 8pm
- Outdoor: 62°F (falling)
- Indoor: 75°F
- Windows: Closed
- Fan: Off

**Action:** Notify to open windows (outdoor is 5°F+ cooler, trending down)

### Scenario 4: Outdoor Warming Up
- Time: 6am
- Outdoor: 72°F (rising)
- Indoor: 70°F
- Windows: Open
- Fan: On

**Action:** Turn off fan + notify (outdoor no longer effective)

### Scenario 5: Indoor Temp Rising Despite Fan
- Outdoor: 68°F
- Indoor: 71°F (rising)
- Fan: On

**Action:** Turn off fan + notify (cooling no longer effective)

## Notifications

The blueprint sends notifications in these situations:

### "Could be cooling, but windows are closed"
Outdoor temp is significantly cooler, but you haven't opened windows yet.

### "Turned off because outdoor temp is warmer"
Fan stopped because outdoor air is no longer cooler than indoor.

### "Turned off because target reached or temp rising"
Fan stopped because either:
- Indoor temp reached target, or
- Indoor temp is rising (cooling ineffective)

## Troubleshooting

### Fan keeps turning on and off rapidly

**Increase sample duration for trend sensors:**
```yaml
sample_duration: 3600  # 1 hour instead of 30 minutes
```

**Adjust gradient sensitivity:**
```yaml
min_gradient: 0.0005  # Less sensitive
```

### Fan doesn't turn on even when it should

**Check window/door sensors:**
- Verify at least one is reporting "on" (open)
- Check sensor battery/connectivity

**Check temperature sensors:**
- Ensure outdoor temp is actually lower
- Verify sensors are reporting correct values

### Fan turns on when outdoor is warmer

**Check your temperature sensors:**
- Indoor sensor might be reading incorrectly
- Outdoor sensor placement (should be in shade)

### Getting too many notifications

**Remove or customize notifications:**
You can modify the blueprint to:
- Only notify during certain hours
- Only notify once per day
- Remove certain notification types

### Fan doesn't turn off at target temp

**Check trend sensor:**
- Indoor trend sensor might not be working
- Verify it's configured correctly
- Check if indoor temp is actually falling

## Best Practices

### Window/Door Sensor Placement
Include windows/doors that:
- Are typically used for airflow
- Create cross-ventilation
- Are in living spaces (not garage, etc.)

### Temperature Sensor Placement
- **Indoor**: Central location, away from vents and windows
- **Outdoor**: Shaded location, away from heat sources

### Target Temperature
Set 2-3°F below your comfort threshold to account for:
- Sensor location differences
- Thermal mass cooling after fan stops

## Advanced Customization

### Only Run During Specific Hours
Add a time condition to the automation:
```yaml
condition:
  - condition: time
    after: "18:00:00"  # 6pm
    before: "06:00:00"  # 6am
```

### Different Target Temps by Season
Create seasonal automations:
- Summer: 70°F
- Spring/Fall: 68°F

### Integration with Smart HVAC
Coordinate with **[Smart HVAC Control](Smart-HVAC-Control)** to:
- Disable A/C when fan is running
- Prefer free cooling over solar-powered A/C when effective

## See Also

- **[Smart HVAC Control](Smart-HVAC-Control)** - Complementary climate automation
- Home Assistant [Trend Integration](https://www.home-assistant.io/integrations/trend/) - Required for trend sensors
