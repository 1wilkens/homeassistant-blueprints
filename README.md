# homeassistant-blueprints

A collection of [Home Assistant](https://www.home-assistant.io/) blueprints. Click a badge to import a blueprint into your instance.

## Automations

### [standby-killer](automations/standby-killer.yaml)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F1wilkens%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fautomations%2Fstandby-killer.yaml)

Turns off a smart plug once its power draw has stayed below a threshold (default 10 W) for a set time (default 15 minutes). Useful for devices that draw a lot of power in standby, such as PCs.

### [awtrix-now-playing](automations/awtrix-now-playing.yaml)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F1wilkens%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fautomations%2Fawtrix-now-playing.yaml)

Shows a "Title - Artist" notification on one or more AWTRIX NG clocks over MQTT whenever a media player starts playing a new track. You can set the icon, colours (including rainbow), text case and number of repeats.

### [three-level-alert](automations/three-level-alert.yml)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F1wilkens%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fautomations%2Fthree-level-alert.yml)

Runs your own actions when each of three alert levels (low / medium / high) starts or clears. Each level is a binary sensor, for example one made with [hysteresis-level](#hysteresis-level). Optional resync triggers re-run the actions for the current state of all levels, for example when a display reconnects.

## Scripts

### [awtrix-indicator](scripts/awtrix-indicator.yaml)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F1wilkens%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fscripts%2Fawtrix-indicator.yaml)

A script that sets or clears one of the three indicator dots on AWTRIX NG clocks over MQTT, with colour, blink and fade options. Call it from any automation, for example from the actions of [three-level-alert](#three-level-alert).

## Templates

### [hysteresis-level](templates/hysteresis-level.yaml)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F1wilkens%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Ftemplates%2Fhysteresis-level.yaml)

A template binary sensor that turns on when a numeric sensor rises above one value and only turns off again once it drops below a lower value. This keeps it from flapping on and off around a single threshold. It also has an optional delay before turning on. It works with any numeric sensor (CO2, humidity, PM2.5, …). Create one per alert level.

## AWTRIX NG requirements

The AWTRIX blueprints find each clock's MQTT topic prefix through its Home Assistant discovery entities, so MQTT discovery must be enabled on the clocks.
