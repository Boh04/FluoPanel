# Security Policy

## Supported Versions

The latest stable Windows release receives priority for security fixes. Reports about older versions are welcome. Please indicate whether the issue also occurs in the latest version. Historical downloads remain available for reproducibility.

| Version | Platform | Status |
| --- | --- | --- |
| [1.9](https://github.com/Boh04/FluoPanel/releases/tag/v1.9) | Windows x64 | Current stable release |
| [1.9](https://github.com/Boh04/FluoPanel/releases/tag/v1.9) | macOS Apple Silicon | Preview |
| [1.8](https://github.com/Boh04/FluoPanel/releases/tag/v1.8) | Windows x64 and macOS preview | Historical release |
| [1.7](https://github.com/Boh04/FluoPanel/releases/tag/v1.7) and [1.6](https://github.com/Boh04/FluoPanel/releases/tag/v1.6) | Windows x64 | Historical releases |
| Earlier than 1.6 | Windows x64 | Unsupported |

For macOS reports, include the macOS version and chip model.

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
