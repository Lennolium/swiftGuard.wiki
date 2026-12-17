# Installation

swiftGuard runs on macOS and installs an app and a separate privileged helper.
macOS 15 or newer is supported. The installer also permits macOS 14, but that
version is unsupported; macOS versions below 14 are blocked.

## Download and verify

1. Sign in to macOS as the person who will use swiftGuard. Installation also
   requires administrator authorization.
2. Open [Releases](https://github.com/Lennolium/swiftGuard/releases) and
   expand the assets for the release you want.
3. In **Apple menu > About This Mac**, check whether your Mac has an Apple chip
   or an Intel processor. Download `swiftGuard-arm64.pkg` for Apple Silicon or
   `swiftGuard-x86_64.pkg` for Intel.
4. Download the matching `SHA256SUMS` and `SHA256SUMS.asc` from the same
   release. Follow the [download verification guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#verify-the-download).
   It explains how to authenticate the signing-key fingerprint independently,
   verify the signature and check the package checksum.

Verification is strongly recommended. Without it, you cannot establish that
the package is authentic and unmodified. If verification fails or you cannot
authenticate the signing key, do not install.

## Install and open

Open the verified PKG and follow Installer's prompts. The package is not
Apple Developer ID signed or notarized; the app and helper use a self-signed
certificate. macOS may show a security warning. If you have verified the
package and decide to trust it, follow the
[macOS warning guidance](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#macos-security-warnings).
Do not override malware, revoked, damaged or modified-file warnings, and do
not disable Gatekeeper or SIP globally.

After Installer reports success, open **Applications > swiftGuard**, then
continue with [getting started](Getting-started). Python, Rust and Xcode are
not needed to run the installed package.

For the complete procedure, including the optional guided download script, see
the [installation guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md).
Check the [release notes](https://github.com/Lennolium/swiftGuard/releases) for
instructions specific to a newer release.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Home">← Previous: Home</a></td>
    <td width="9999" align="right" valign="top"><a href="Getting-started">Next: Getting started →</a></td>
  </tr>
</table>
