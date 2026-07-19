Some Ecovacs accounts now require a one-time **device verification** step before a new device (or app) can log in. Without it, the login fails with error code `1013`. This page explains how the plugin handles it.

## Do I need this?

- Only if the plugin log shows a message saying Ecovacs requires this device to be verified (error `1013`)
- Most accounts never see this - if your plugin logs in normally, there is nothing to do
- From plugin v8.1.0 the verification is handled automatically, whichever library version the plugin is set to use - all you do is copy the code from the email into the settings

## How it works

1. On startup, the plugin tries to log in as normal
2. If Ecovacs asks for verification, the plugin requests a verification code **once** and stops with a clear message in the log
3. Ecovacs emails the code to your account's email address
4. Enter the code into the plugin's **Verification Code** setting and restart Homebridge
5. The plugin logs in, submits the code, and completes the login - you will see a success message
6. After that, your device stays trusted - future restarts log in normally, and you can remove the code from the setting

The plugin deliberately does **not** request a new code while one is saved in the setting, so restarting Homebridge to apply the setting does not invalidate the code you were emailed.

## The verification email

- **From**: `ECOVACS Robotics` (`noreply@support.ecovacs.com`)
- **Check your spam folder** - it commonly lands there
- The code **expires after 24 hours**
- The email says you are logging into your ECOVACS HOME App account **"on a new mobile device"** - that device is this plugin, so this is expected and safe. There is no need to change your password.

The email looks like this:

> Dear user,
>
> You are logging into your ECOVACS HOME App account on a new mobile device.
>
> Your verification code is `XXXXXX`.
>
> This code will expire in 24 hours.
>
> If you did not request this verification, please ignore this email or change your password promptly.
>
> Best Regards,
> ECOVACS

## Wrong or expired code

If the code you entered is invalid or has expired, the plugin automatically requests **one** fresh code and tells you in the log. Update the **Verification Code** setting with the new code from your email and restart Homebridge again.

## What error will I see before the plugin handles it?

Ecovacs' own message for this error is misleading - it says:

```
Failure code 1013: Please update to the latest version to continue.
```

No update fixes this; your account simply needs the one-time verification step. From plugin v8.1.0 the log explains this and walks you through it (on older plugin versions the raw message above is all you get - update the plugin).

## How does this work with the Stable library?

Only the newer Alpha version of the underlying library can talk to Ecovacs' verification endpoints. When the plugin is set to the Stable library (the default) and hits error `1013`, it quietly borrows the Alpha library just for the verification step - your account and the plugin's device identity are the same either way - and then carries on with the Stable library as normal. You do not need to change any settings.
