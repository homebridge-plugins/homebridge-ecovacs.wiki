The plugin supports Ecovacs Deebot (and Yeedi) robot vacuums via the [ecovacs-deebot.js](https://github.com/mrbungle64/ecovacs-deebot.js) library. In general: **if your model works in the Ecovacs Home (or Yeedi) app, it is worth trying with this plugin** - most models released in the last several years work, including the T8, T9, T10 and X1 series. Newer models (for example the T20, T30, X2 and X5) are not on the library's list, but may still work.

For a detailed per-model list, see the library's own [supported models list](https://github.com/mrbungle64/ecovacs-deebot.js#models).

## What the plugin exposes (HomeKit)

- A **Clean** switch (start/stop auto cleaning)
- A **Go Charge** switch (send the Deebot back to its dock)
- Battery level (with a configurable low-battery alert)
- An optional **Attention** motion sensor which triggers when the Deebot needs help, has a message, or is low on battery
- A **Max Speed** button, visible in the Eve app - see [[Speed Control]]
- Optional extras per model/configuration: air-drying switch, TrueDetect toggle, [[Predefined Areas]] cleaning, and a battery-as-humidity-sensor display

## Matter

If Matter is turned on for the bridge that runs this plugin (Homebridge v2), each device is added as a Matter **Robot Vacuum** instead. The HomeKit switches and sensors above are not created.

The Matter robot vacuum offers:

- Run modes: **Idle**, **Cleaning** and **Mapping**
- Clean modes: **Vacuum** and **Max Clean** (mop modes are not offered)
- Pause, resume and go back to the dock
- Battery level
- Room cleaning - the rooms are read from the vacuum's own map, so there is nothing to set up

These HomeKit-only features are not available in Matter mode: the Attention motion sensor, the battery humidity sensor, the Air Drying switch, TrueDetect, the Eve Max Speed button and [[Predefined Areas]].

A Matter vacuum refreshes its status every 120 seconds unless you set a different `pollInterval` (`0` turns this off). See [[Installation]] for the Matter pairing tools.

## Models confirmed working by users over the years

- Deebot N79 series, N7, N8 series, N3 MAX
- Deebot 500, 600/601/605, 710/711, 900/901, 907
- Deebot Slim 2, M88, U2 series
- Deebot OZMO 610, 900/905, 920/950, 930, Slim 10/11
- Deebot OZMO T5, T8 series, T9 series
- Deebot T10, T20 series, X1 series

If your model does not work as expected, please [create an issue](https://github.com/homebridge-plugins/homebridge-ecovacs/issues/new/choose) with the model name and any log output.
