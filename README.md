# Keenadu warning plugin

Code for the victim-facing warning banner plugin for the Keenadu (gen-v3 and gen-v4, `com.ak.*`) Android malware that is loaded into `system_server` through the malware's own plugin mechanism.

| File | Role |
|---|---|
| `WarnBannerPlugin.java` | The plugin. A system overlay banner in BSI style (white header with the BSI logo at the left and the wordmark at the right, red body with warning text and countdown), and a status-bar notification after dismissal that repeats the warning text. German if the device's primary language is German, English otherwise. |

## Current build

The current build as it is served to Keenadu bots can be found here: <https://github.com/BSI-Bund/keenadu-notification/releases/download/v1.1/warning.rf>

## How it works

Keenadu is an Android backdoor that runs inside `system_server` and loads plugins that its
command-and-control (C2) server announces. Each plugin is a signed
`.rf` container holding an encrypted dex file and an invocation JSON that names the class and
the `start`/`stop` methods to call.

1. The banner covers the top of the screen. It cannot be closed during a 15-second countdown;
   after that, a tap on the banner closes it.
2. On closing, a status-bar notification repeats the core advice. Tapping it does nothing;
   the user can swipe it away.

The plugin is built as one-shot.

### What it does not do

- It does **not** remove the malware or repair the device.
- It does **not** scan the device, read data from it, or send anything back.
- It does **not** ask the user for input, open links or install anything.
- It only reaches devices whose malware contacts a redirected C2 server.

## Requirements

Target system: an Android tablet whose firmware contains Keenadu. Nothing else is needed on
the device.

### Third-party components

| Component | Use | Part of the plugin |
|---|---|---|
| Android framework (`android.jar`) | Compile-time API stubs; the real classes come from the device | No |
| Android SDK `d8` | Converts `.class` files to `classes.dex` | No |
| OpenJDK (`javac`) | Compiles the plugin | No |
| BSI logo and wordmark | Banner header images, embedded as base64 PNG | Yes |

The plugin has no runtime dependencies besides the Android framework on the device.

## Building

Requires a JDK and the Android SDK (build-tools for `d8`, a platform `android.jar`).

```sh
javac -Xlint:all -Xlint:-options -Werror -source 8 -target 8 \
      -bootclasspath <android.jar> -d classes WarnBannerPlugin.java
mkdir -p dex
d8 --release --min-api 26 --lib <android.jar> --output dex classes/keenadu/warning/*.class
```

This produces `dex/classes.dex`. Packaging it for delivery to infected devices is deliberately
not published.

## Changelog

### v1.1

- Banner header laid out anew: the BSI logo sits at the left edge, the wordmark at the right
  edge. The logo keeps the protected zone that the federal style guide requires, and the
  header scales down as a whole on narrow screens.

### v1.0 (2026-12-08)

- First release.

## Reporting issues

- Bugs and questions: open an issue in this repository.
- Security vulnerabilities: do **not** open a public issue; see [`SECURITY.md`](SECURITY.md).

## License

Copyright 2026 Bundesamt für Sicherheit in der Informationstechnik (BSI)

Lizenziert unter der EUPL / Licensed under the EUPL

This project is licensed under the European Union Public Licence (EUPL) v1.2:

- [`LICENSE`](LICENSE): German version (*Open-Source-Lizenz für die Europäische Union v. 1.2*)
- [`LICENSE.en`](LICENSE.en): English version (*European Union Public Licence v. 1.2*)

All language versions are equally valid (Art. 13 EUPL). The other language versions are available at
<https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12>.

The software is provided "as is", without warranty and, to the extent permitted by law,
without liability (Art. 7 and 8 EUPL).

The BSI logo and wordmark are trademarks of the Bundesamt für Sicherheit in der
Informationstechnik and are **not** covered by the EUPL (see Art. 5 EUPL, "Rechtsschutz").
This applies to the images embedded in `WarnBannerPlugin.java`.
