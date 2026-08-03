# VaultIndex Beta 0.4.3

VaultIndex is a local-first QNAP application that indexes existing photo folders
in place. It keeps its catalogue, thumbnails, face crops, embeddings and review
corrections separate from the original media. It does not import, duplicate,
edit or delete original photos.

This is a controlled Beta evaluation release, not a supported production release.

## Supported environment

- QNAP QTS 5.x on x86_64 hardware; the tested floor is an Intel J1900-class NAS.
- At least 2 GB RAM; 4 GB or more is recommended.
- Current desktop Chrome, Edge or Firefox.
- Trusted LAN or private VPN only. The default service uses plain HTTP.

The package is unsigned. QTS/App Center may display an unsigned-package warning
during manual installation; this is expected for this Beta.

## Install and first run

1. Download `VaultIndex_0.4.3.qpkg` from the [v0.4.3 release](https://github.com/dcaddick/VaultIndex-Beta/releases/tag/v0.4.3).
2. Verify its SHA-256 against `SHA256SUMS.txt`.
3. In QTS, open App Center and choose **Install Manually**.
4. Select the QPKG and accept the expected unsigned-package warning.
5. Wait for App Center to report VaultIndex as running, then open it.
6. On first run, complete the one-time admin password setup and store the
   password safely. This Beta has one admin account and no per-user roles.

## Add folders and scan

In **Settings**, add a folder that the QNAP service account can read, then start
the scan from the status page. A large first scan may take a long time. Progress
is stored in the application data root and interrupted work can be resumed.

Authentication protects the VaultIndex web application; it does not protect SMB
or File Station access to NAS folders. Apply the NAS filesystem permissions that
you need, especially on a multi-user NAS.

Review actions change the VaultIndex catalogue, not the original photos.

## Upgrade

Keep the existing VaultIndex data root in place. In App Center, select VaultIndex
and use **Upgrade** with the new QPKG. Wait for the service to return to running,
then sign in again if prompted. Confirm that folders, catalogue counts, people
and review corrections remain.

Do not uninstall first: uninstall/reinstall is not a genuine App Center upgrade
and has different QPKG lifecycle and data-retention semantics.

## Uninstall and data retention

Uninstalling is intended to remove the application while preserving the separate
VaultIndex data root. Confirm the retention result on your NAS before removing
data manually. Keep an independent, verified backup of the SQLite database and
derived data before lifecycle operations.

## Known limitations and safety

- Plain HTTP is the default; use a correctly configured HTTPS reverse proxy if
  encrypted access is required.
- There is one admin account and no per-user permissions.
- Face recognition results are suggestions and require human review.
- Large scans consume NAS CPU, memory and storage for derived data.
- App Center icon display may vary by QTS version and remains under validation.
- The Beta licence and third-party notices are included with the package. The
  post-Beta Apache-2.0 direction is not a present licence grant.
- Keep verified backups; Beta software is not a substitute for them.

## Feedback

Use [GitHub Issues](https://github.com/dcaddick/VaultIndex-Beta/issues) for public
Beta feedback. Include the QTS version, NAS model, VaultIndex version, approximate
library size, failed action, timestamps and a short relevant log excerpt.

Redact usernames, hostnames, IP addresses, NAS paths and personal photo names
before posting. Never post passwords, setup tokens, session cookies, database
files or private media. Do not use public Issues for undisclosed security reports
or other sensitive information.

See [RELEASE-NOTES-0.4.3.md](RELEASE-NOTES-0.4.3.md), [LICENSE](LICENSE) and
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for release and legal details.
