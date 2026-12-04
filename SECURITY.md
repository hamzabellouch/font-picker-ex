# Security Policy

## Supported Versions

The following versions of **Font Picker** are currently supported with security and stability updates.

| Version | Supported |
| -------- | --------- |
| 1.0.x (latest release) | ✅ |
| < 1.0.0 | ❌ |

---

## Reporting a Vulnerability

If you discover a security vulnerability, privacy leak, or behavior that could negatively impact users or the host browser environment, please report it responsibly.

### Before Reporting

Please ensure that:

- The issue is reproducible.
- You are using the latest supported release of **Font Picker** (v1.0.0+).
- The issue is not caused by modified builds, unsupported browser forks, or conflicting third-party extensions.

### How to Report

You can report vulnerabilities through:

- **GitHub Issues:** [hamzabellouch/font-picker-ex/issues](https://github.com/hamzabellouch/font-picker-ex/issues) (for general non-sensitive bugs or security queries)
- **Email Contact:** `hamzabellouchcontact@gmail.com` (for sensitive vulnerabilities, security disclosures, or exploit details)

When submitting a report, please include:

- Browser name and version (e.g., Chrome 130+, Edge 130+)
- Operating system and version (e.g., Windows 11, macOS Sequoia, Ubuntu 24.04)
- **Font Picker** version (e.g., v1.0.0)
- Steps to reproduce the vulnerability
- Target webpage URL where the issue occurred (if applicable)
- Console error logs or debug screenshots (if available)
- A clear assessment of the potential security or privacy impact

### Response Policy

Security reports are reviewed as quickly as possible.

If a report is confirmed:

- The vulnerability will be investigated and patched promptly.
- A fix will be included in the next update release.
- Credit will be given to the reporter upon request.

If a report cannot be reproduced, lacks actionable information, or is determined not to be a security issue, it will be closed with a clear explanation.

---

## Security & Architecture Notes

**Font Picker** executes within your browser under Manifest V3 security principles:

- **Local Client-Side Execution:** All extension scripts (`background.js`, `content.js`) are bundled locally inside the extension package.
- **Safe Storage Isolation:** Local preferences and extension state are persisted within the extension's private sandboxed `storage`, inaccessible to visited webpages.
- **Scoped Activation:** The typography inspector activates only when invoked on the active tab, minimizing exposure on uninspected pages.
- **Zero Background Telemetry:** The extension contains zero tracking SDKs, analytics beacons, or advertising trackers.

Users are encouraged to:

- Keep **Font Picker** updated to the latest release.
- Install the extension only from the official repository ([hamzabellouch/font-picker-ex](https://github.com/hamzabellouch/font-picker-ex)) or verified store listings.
- Avoid installing modified, repackaged, or unofficial third-party builds.
- Report any unexpected behavior that could affect security or browsing stability.

Security, user privacy, and dependable local execution are foundational priorities for this project.
