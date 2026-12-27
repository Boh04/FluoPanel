# Security Policy

## Supported Versions

Security updates are prioritized for the latest stable
release of FluoPanel.

| Version | Platform | Supported |
| ------- | -------- | --------- |
| 1.9     | Windows x64 | ✅ Yes |
| 1.8     | Windows x64 | ✅ Yes |
| 1.7     | Windows x64 | ✅ Yes |
| 1.6     | Windows x64 | ✅ Yes |
| < 1.6   | Windows x64 | ❌ No |

The 1.9 macOS build is a preview. Please include the macOS version and chip model when reporting a preview issue.

## Reporting a Vulnerability

If you discover a potential security vulnerability in
FluoPanel, please report it privately through
GitHub's private vulnerability reporting feature.

Please include the following information:

- FluoPanel version
- Operating system version
- Description of the vulnerability
- Steps to reproduce the issue
- Potential impact

Please do not disclose security vulnerabilities
through public GitHub Issues.

Do not include confidential research data, personal
information, or unpublished experimental images.

## Official Downloads

Please download FluoPanel exclusively from the
[official GitHub Releases](https://github.com/Boh04/FluoPanel/releases).

Compare the ZIP with its entry in SHA256SUMS.txt. The Windows updater verifies the separate .zip.sig before installation. This signature covers the ZIP. The Windows executable has no Authenticode signature. The Mac preview is unsigned and unnotarized.

## General Feedback

For non-security-related bugs, feature requests,
and general feedback, please use GitHub Issues.
