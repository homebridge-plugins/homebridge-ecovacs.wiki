The plugin supports Ecovacs Deebot (and Yeedi) robot vacuums via the [ecovacs-deebot.js](https://github.com/mrbungle64/ecovacs-deebot.js) library. In general: **if your model works in the Ecovacs Home (or Yeedi) app, it is worth trying with this plugin** - most models released in the last several years work, including newer series like the T20, T30 and X2/X5.

For a detailed per-model list, see the library's own [supported models wiki](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Supported-models).

## What the plugin exposes

- A **Clean** switch (start/stop auto cleaning)
- A **Go Charge** switch (send the Deebot back to its dock)
- Battery level (with a configurable low-battery alert)
- An optional **Attention** motion sensor which triggers when the Deebot needs help, has a message, or is low on battery
- Optional extras per model/configuration: max speed toggle, air-drying switch, TrueDetect toggle, [[Predefined Areas]] cleaning, and a battery-as-humidity-sensor display

## Models confirmed working by users over the years

- Deebot N79 series, N7, N8 series, N3 MAX
- Deebot 500, 600/601/605, 710/711, 900/901, 907
- Deebot Slim 2, M88, U2 series
- Deebot OZMO 610, 900/905, 920/950, 930, Slim 10/11
- Deebot OZMO T5, T8 series, T9 series
- Deebot T10, T20 series, X1 series

If your model does not work as expected, please [create an issue](https://github.com/homebridge-plugins/homebridge-ecovacs/issues/new/choose) with the model name and any log output.
