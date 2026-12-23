The plugin supports Ecovacs Deebot (and Yeedi) robot vacuums via the [ecovacs-deebot.js](https://github.com/mrbungle64/ecovacs-deebot.js) library. In general: **if your model works in the Ecovacs Home (or Yeedi) app, it is worth trying with this plugin** - most models released in the last several years work, including the T8, T9, T10 and X1 series. Newer models such as the T20, T30, T80, X2, X5 and X8 are supported too. From v8.4.0 the plugin also tries to support brand new models that the library does not list yet, such as the T90 MAX PRO OMNI.

For a detailed per-model list, see the library's own [supported models list](https://github.com/mrbungle64/ecovacs-deebot.js/blob/HEAD/docs/MODELS.md). It is written for a newer library version than this plugin uses, so older models marked as unsupported there can still work here.

## What the plugin exposes (HomeKit)

- A **Clean** switch (start/stop auto cleaning)
- A **Go Charge** switch (send the Deebot back to its dock)
- Battery level (with a configurable low-battery alert)
- An **Attention** motion sensor which triggers when the Deebot reports a problem. Turn on **Low Battery Motion Sensor** to also trigger it on low battery, or **Hide Motion Sensor** to remove it
- A **Max Speed** button, visible in the Eve app - see [[Speed Control]]
- Optional extras per model/configuration: air-drying switch, TrueDetect toggle, [[Predefined Areas]] cleaning, and a battery-as-humidity-sensor display

## Matter

If Matter is turned on for the bridge that runs this plugin (Homebridge v2), each device is added as a Matter **Robot Vacuum** instead. The HomeKit switches and sensors above are not created.

The Matter robot vacuum offers:

- Run modes: **Idle**, **Cleaning** and **Mapping**
- Clean modes: **Quiet**, **Standard**, **Max** and **Max+** on newer robots, or **Vacuum** and **Max Clean** on older ones (mop modes are not offered). If you added your vacuum before v8.3.0, remove it and add it again to see the new modes
- Pause, resume and go back to the dock
- Battery level
- Room cleaning - the rooms are read from the vacuum's own map, so there is nothing to set up. Some of the newest robots need Node.js 22.15 or later to list their rooms
- Play a sound to find the vacuum (v8.5.0 or later)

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
