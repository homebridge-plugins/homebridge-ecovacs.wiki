Here are some of the common errors you may experience with the plugin and how to resolve.

## Installation/Update Warnings

When installing or updating the plugin, you may see deprecation warnings like this:

```bash
npm WARN deprecated node-xmpp-client@3.2.0: this package is deprecated please use https://www.npmjs.com/package/@xmpp/client
npm WARN deprecated node-xmpp-core@5.0.9: this package is deprecated please use https://github.com/xmppjs/xmpp.js
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
```

These come from the underlying Ecovacs library, which still uses some older packages for talking to older Deebot models. They can be safely ignored - the plugin will still install and function correctly.

## Login Errors

If the plugin cannot log in:

- Check your username (email) and password are correct
- Check the **Country Code** in the plugin settings matches the country your Ecovacs account is registered in - see [[Country Codes]]
- If you have a Yeedi account, enable the **Use Yeedi Login** option (`useYeedi`) instead of using Ecovacs credentials
- If the log shows `Failure code 1013: Please update to the latest version to continue`, or says Ecovacs requires this device to be verified, see [[Device Verification]]. This is a one-time account check which the plugin walks you through. You need plugin v8.5.0 or later - older versions fail with `0003: Parameter error`

Since v8.0.1, the plugin retries the login automatically on temporary network failures, so a brief internet outage at startup should no longer disable the plugin.

## Device Not Responding / Not Updating

- Check the device is reachable in the Ecovacs app
- By default the plugin does not poll HomeKit accessories - it relies on updates pushed by the device. Set `pollInterval` (30 seconds or more) in the device settings to make it refresh regularly
- Matter vacuums refresh every 120 seconds unless you set a `pollInterval` (`0` turns this off)
- If a device stops updating after a Homebridge restart, try powering the Deebot fully off and on (its cloud connection can occasionally get stuck)

## Getting More Information

If you are reporting an issue, debug logs help a lot: turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), restart, and include the relevant log lines in your [issue](https://github.com/homebridge-plugins/homebridge-ecovacs/issues/new/choose).
