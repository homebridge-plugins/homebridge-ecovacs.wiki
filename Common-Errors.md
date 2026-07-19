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
- If you have a Yeedi account, enable the **Use Yeedi** option (`useYeedi`) instead of using Ecovacs credentials
- If the log shows `Failure code 1013: Please update to the latest version to continue`, or says Ecovacs requires this device to be verified, see [[Device Verification]] - no update of the plugin or app fixes this, it is a one-time account verification step which the plugin walks you through (v8.1.0 or later)

Since v8.0.1, the plugin retries the login automatically on temporary network failures, so a brief internet outage at startup should no longer disable the plugin.

## Device Not Responding / Not Updating

- Check the device is reachable in the Ecovacs app
- The plugin polls each device on an interval, configurable per device with `pollInterval` (set to `0` to disable polling for models that push their own updates)
- If a device stops updating after a Homebridge restart, try powering the Deebot fully off and on (its cloud connection can occasionally get stuck)

## Getting More Information

If you are reporting an issue, debug logs help a lot: enable Homebridge debug mode (Homebridge UI → Settings → Log Settings → debug level), restart, and include the relevant log lines in your [issue](https://github.com/homebridge-plugins/homebridge-ecovacs/issues/new/choose).
