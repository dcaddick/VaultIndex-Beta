# VaultIndex Beta 0.4.3

## Included

- Autoscan is gated so it does not begin before the application is ready.
- One-admin authentication and first-run password setup.
- Catalogue and review workflows that leave original media files in place.
- Beta evaluation licence and third-party notices.

## Supported environment

QNAP QTS 5.x on x86_64 hardware, with 2 GB RAM minimum and 4 GB or more
recommended. Use a current desktop Chrome, Edge or Firefox browser over a trusted
LAN or private VPN. The default service is plain HTTP.

## Package integrity

The release asset is `VaultIndex_0.4.3.qpkg`. Verify it against the SHA-256 in
`SHA256SUMS.txt` before installation. The package is unsigned, so QTS/App Center
may show an unsigned-package warning during manual installation; this is expected.

## Lifecycle validation boundary

Fresh install, genuine App Center upgrade, data and authentication preservation,
reboot persistence, autoscan behaviour and icon display are separate validation
gates on the approved test environment. Publication of this release does not
claim that those gates are complete.

## Feedback

Use the public [GitHub Issues](https://github.com/dcaddick/VaultIndex-Beta/issues)
channel. Redact usernames, hostnames, IP addresses, NAS paths and personal photo
names. Never post passwords, setup tokens, session cookies, database files or
private media.
