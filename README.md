# VTherm Sensor Watchdog

Home Assistant blueprint that pauses heating when a room temperature sensor becomes unavailable or stops reporting, and resumes it automatically once valid data returns. Built for [Versatile Thermostat](https://github.com/jmcollin78/versatile_thermostat), but works with any climate entity that supports `heat` and `off`.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcoruscant187%2Fha-vterm-sensor-watchdog%2Fblob%2Fmain%2FVterm_Sensor_Watchdog%2Fvterm_sensor_watchdog.yaml)

## Requirements

- Home Assistant 2024.10 or later.
- A climate entity supporting `heat` and `off`. For Versatile Thermostat, use the virtual thermostat, not the radiator valve.
- A room temperature sensor and a last-contact sensor (`device_class: timestamp`). With Zigbee2MQTT, set *Last seen* to `ISO_8601` and enable the device's `Last seen` entity.
- One Toggle helper (`input_boolean`) per automation, left off before first use.

## Setup

1. Import the blueprint with the button above.
2. Create a Toggle helper for the room.
3. Create an automation from the blueprint and select the sensors, thermostat and helper.
4. Set the contact timeout longer than the sensor's normal reporting interval.
5. Test shutdown and recovery.

## Behavior

Invalid or stale sensor data switches a heating thermostat off and records the pause in the helper. When valid data returns, and any selected windows are closed and extra conditions pass, heating is switched back on. Target temperature and preset are not changed. A thermostat that was already off stays off.

By default, a manual `off` during a pause does not cancel recovery. The option **Manual off cancels recovery** changes this.

This blueprint cannot detect wrong readings that keep arriving with fresh timestamps. It is an automation, not a hardware safety system.

## License

[MIT](LICENSE)
