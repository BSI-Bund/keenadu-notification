# Contributing

Contributions are welcome: bug reports, fixes and improvements to the documentation and the
warning texts.

## Reporting bugs

Open an issue and include:

- Android version and device model, if the problem occurred on a device
- the relevant `adb logcat -s KeenaduWarnBanner` output

Report security vulnerabilities privately as described in [`SECURITY.md`](SECURITY.md).

## Submitting changes

Fork the repository, create a branch for your change and open a pull request. Every change is
reviewed by a maintainer before it is merged.

## Quality expectations

The plugin runs inside `system_server`. An uncaught exception there restarts the device, and a
repeated one makes it bootloop. Changes to `WarnBannerPlugin.java` must therefore:

- catch `Throwable` in every entry point and callback and never let it escape
- never block or touch `system_server`'s main looper; UI work stays on the plugin's own
  `HandlerThread`
- fail open: no error may leave a banner that the user cannot close
- keep the plugin free of runtime dependencies besides the Android framework

Also:

- Keep the German and English texts in step: change both or explain why only one changed.
- Do not add `@SuppressWarnings` without a comment that explains why.
- Write code comments and documentation in English.

## License

By contributing, you agree that your contribution is licensed under the EUPL v1.2
(see [`LICENSE`](LICENSE) and [`LICENSE.en`](LICENSE.en)).
