# Security Policy

## Reporting a vulnerability

Please do **not** report security vulnerabilities through public issues.

Report them privately instead:

- through GitHub's private vulnerability reporting: the **Security** tab of this repository →
  **Report a vulnerability**, or
- by e-mail to `botnet-mitigation@bsi.bund.de`, preferably encrypted with OpenPGP.
  The public key is in [`Botnet-Mitigation-Service_0x3C0A1FBA_public.asc`](Botnet-Mitigation-Service_0x3C0A1FBA_public.asc).
  Fingerprint: `0DBC A39E 1051 BB9A 07B0  EA89 9E77 2F33 3C0A 1FBA`

Please include:

- the affected file and version (commit or tag)
- a description of the issue and its impact
- steps to reproduce, if possible

We will confirm that we received the report and keep you informed about the fix.

## Scope

The plugin runs inside `system_server` on infected devices. Issues that could crash or
bootloop a device, leave a banner that cannot be closed, or let a third party misuse the
plugin or its delivery are in scope.

## Disclosure

Confirmed vulnerabilities are published as GitHub Security Advisories in this repository once a
fix is available. 
