# Welcome to the wofea_v10_hack wiki!

## HA test config :
```
binary_sensor:
  - platform: template
    sensors:
      - ext_temp_fall:
        friendly_name: "Ext temperature will fall in 3h"
        value_template: >-
          {{ sensor.outside_temperature_now > (sensor.outside_temperature_3h - 5) }}
      - ext_temp_cold:
        friendly_name: "It cold outside"
        value_template: >-
          {{ sensor.outside_temperature_now < 12 }}


automation:
  - alias: 'StoveRegulationOn'
    trigger:
      - platform: sensor
        entity_id: stove.temperature
        under: 20
    condition:
      - condition: state
        entity_id: binary_sensor.ext_temp_fall
        state: 'on'
    action:
      service: switch.turn_on
      entity_id: stove.turn_on

  - alias: 'StoveRegulationOff'
    trigger:
      - platform: sensor
        entity_id: stove.temperature
        upper: 24
    condition:
      - condition: state
        entity_id: binary_sensor.ext_temp_fall
        state: 'off'
      - condition: state
        entity_id: binary_sensor.ext_temp_cold
        state: 'off'
    action:
      service: switch.turn_on
      entity_id: stove.turn_off

```



## Links
- https://www.home-assistant.io/components/trend/
- https://community.home-assistant.io/t/help-with-automation-trigger-when-sensor-temp-is-higher-lower-than-weather/59957
