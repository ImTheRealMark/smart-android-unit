# Smart Android Unit

Slim Self-Mode-only fork of **Open Headunit**
(https://github.com/andreknieriem/open-headunit) for running Android
Auto full-screen on the phone itself. Battery/performance first: no
boot autostart, no wake locks or background work when closed, exit
reminder + shortcut to stop the Android Auto headunit server.

> Status: delivered APK untested on the target phone until the owner
> reports back. Debug from the exact on-screen error.

## Features

- Android Auto full-screen on the phone itself, Self Mode only
- Made for a car with no built-in Android Auto screen
- Slim build with unneeded parts removed
- Stripped permissions where safe, including no boot autostart
- No wake locks or background work when the app is closed
- Exit reminder with shortcut to stop the Android Auto headunit server
- Battery and performance first while driving

## Why choose Smart Android Unit?

Compared with Headunit Revived / Open Headunit, this fork keeps
only the Self Mode job and removes extra modes and permissions that
are not needed for using Android Auto on the phone itself. Less
running in the background means less battery drain when closed.

Compared with AnyAuto-style app mirroring, Smart Android Unit aims
to run Android Auto directly on the phone screen instead of sending
ordinary apps into Android Auto through extra layers.

Honest limits: this is an AGPL-3.0 fork, not an official Google app.
It is untested on the target phone until the owner reports back.
Android Auto still uses noticeable battery while driving, so keep
the phone plugged in. Remember to stop the headunit server after
use; the exit reminder helps with that.

## Licence and attribution

Open Headunit is licensed under **AGPL-3.0**. This fork must keep
the AGPL-3.0 licence text, upstream copyright/attribution notices
(including the original headunit project by Michael Reid) and
corresponding source availability when published. See `LICENSE`
and `THIRD-PARTY-NOTICES.md`.

## Source

The full fork source is in this repository, with the upstream
README preserved as `README-UPSTREAM.md` and build notes in
`README_OPENSOURCE_BUILDING.txt`. Signing keystores and credential
files are deliberately excluded (see `.gitignore`): to build a
release APK, create your own keystore and `key.properties` locally
and never commit them.

## Release APK

`Smart-Android-Unit.apk` (19418557 bytes)
SHA-256 `31840029fc6aff93a41cd621b66914c2fc6b38a2e16c7210e908ad5ae6e3630c` (see `SHA256SUMS.txt`).
