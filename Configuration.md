⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Ecovacs",
   "username": "your-ecovacs-email",
   "password": "your-ecovacs-password",
   "countryCode": "GB",
   "platform": "Deebot"
}
```

- ⚠️ The `"platform": "Deebot"` line **must not** be changed
- Your Ecovacs (or Yeedi) account credentials are required. The `countryCode` should be the two-letter code for the country your account is registered in - see the [[Country Codes|Country-Codes]] page.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `useYeedi` | `boolean` | - | Enable this for Yeedi login instead of Ecovacs. |
| `library` | `string` | `stable` | Which version of the ecovacs-deebot library the plugin uses. The stable version supports some older devices that the alpha has dropped; the alpha version supports some newer devices. Leave on stable unless a device of yours is missing. |
| `verificationCode` | `string` | - | Only needed when the plugin log asks for it: enter the verification code that Ecovacs emails to your account address, then restart Homebridge. The email comes from 'ECOVACS Robotics' (noreply@support.ecovacs.com), mentions a login on a new mobile device (that device is this plugin), and may land in your spam folder. Codes expire after 24 hours. [Read more →](https://github.com/homebridge-plugins/homebridge-ecovacs/wiki/Device-Verification) |
| `disableDeviceLogging` | `boolean` | - | Global logging setting for accessory status changes. If true then accessory status changes will not be logged. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Device Settings (`devices`)

Optional settings for your devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `deviceId` | `string` | - | Ecovacs Device ID of the device these settings apply to, can be of format E2000000000000000000 or 11111111-aaaa-bbbb-2222-cccccccccccc. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `pollInterval` | `number` | - | An interval (in seconds) in which this device will refresh with Ecovacs. Set to 0 to disable, otherwise must be 30 or more. |
| `hideMotionSensor` | `boolean` | - | If true, the motion sensor for device alerts will be hidden. |
| `motionDuration` | `number` | - | The length of time (in seconds) that the motion detector will be activated if your Deebot sends a message, needs help or has low battery (if enabled below). The message is viewable in the log. Must be 1 or more. |
| `lowBattThreshold` | `number` | - | The battery percentage at which the plugin should display a low battery status. Leave blank to match the Deebot default of 15%. Must be 1 or more. |
| `showMotionLowBatt` | `boolean` | - | If true, the motion sensor will activate when the Deebot's battery reaches the low battery threshold. |
| `showBattHumidity` | `boolean` | - | If true, a humidity sensor showing the battery percentage will be shown. |
| `showAirDryingSwitch` | `string` | - | Show Air Drying Switch |
| `supportTrueDetect` | `boolean` | - | Support TrueDetect |
| `areaType1 ... areaType15` | `string` | - | Area Type |
| `spotAreaIDs1 ... spotAreaIDs15` | `string` | - | Enter a spot area ID or multiple IDs separated by a comma. |
| `customAreaCoordinates1 ... customAreaCoordinates15` | `string` | - | Enter custom area coordinates in the format 'x1,y1,x2,y2' (decimals separated by '.' and without the inverted comma). |
| `areaNote1 ... areaNote15` | `string` | - | Enter a note for this predefined area. |
