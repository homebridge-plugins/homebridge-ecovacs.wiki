Some Ecovacs accounts now require a one-time **device verification** step before a new device (or app) can log in. Without it, the login fails with error code `1013`. This page explains how the plugin handles it.

## Do I need this?

- Only if the plugin log shows a message saying Ecovacs requires this device to be verified (error `1013`)
- Most accounts never see this - if your plugin logs in normally, there is nothing to do
- You need plugin v8.5.0 or later. The plugin does the verification for you - all you do is copy the code from the email into the settings

## How it works

1. On startup, the plugin tries to log in as normal
2. If Ecovacs asks for verification, the plugin requests a verification code **once** and stops with a clear message in the log
3. Ecovacs emails the code to your account's email address
4. Enter the code into the plugin's **Verification Code** setting and restart Homebridge
5. The plugin logs in, submits the code, and completes the login - you will see a success message
6. After that, the plugin **saves its login session** (from plugin v8.1.2), so future restarts skip the login entirely - no new codes, no new emails - and you can remove the code from the setting

The plugin deliberately does **not** request a new code while one is saved in the setting, so restarting Homebridge to apply the setting does not invalidate the code you were emailed. A code that has already been used is recognised and never resubmitted.

The saved session lasts about a week. While Homebridge is running, the plugin quietly renews it a day before it expires (from plugin v8.2.2), so you should not normally need another code. Only if Ecovacs rejects the saved session does the plugin log in freshly - and if Ecovacs asks for verification again at that point, the same email-code steps repeat once.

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

Your account needs the one-time verification step. With plugin v8.5.0 or later, the log explains this and walks you through it. Older versions can no longer complete the verification and fail with `0003: Parameter error` - update the plugin.

## How does it work under the hood?

The plugin runs on the stable version of the underlying ecovacs-deebot library, which cannot do this verification. So the plugin makes the verification requests itself, in the same way as the current Ecovacs app, and then carries on as normal. There are no settings to change; the only thing you ever enter is the code from the email.
