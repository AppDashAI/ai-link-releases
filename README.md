# AppDash AI Link

**Desktop companion for the AppDash Forge app.** Runs locally on macOS and pairs
with your Jira / Confluence / Compass workspace.

---

## Download

[**Download the latest release →**](https://github.com/AppDashAI/ai-link-releases/releases/latest)

## System requirements

- **macOS 12 (Monterey) or newer**
- **Apple Silicon (M1, M2, M3, M4)** — Intel Macs are not supported in V1
- An Atlassian Cloud workspace (Jira, Confluence, or Compass) with the AppDash
  Forge app installed. Contact the AppDash team for pilot access if you don't
  have the Forge app yet.

## Install

1. Download `AppDash-AI-Link-<version>-arm64.dmg` from the
   [releases page](https://github.com/AppDashAI/ai-link-releases/releases/latest).
2. Open the DMG and drag **AppDash AI Link** to your `Applications` folder.
3. First launch: macOS will say *"AppDash AI Link is an app downloaded from the
   internet. Are you sure you want to open it?"* — click **Open**. The app is
   notarized by Apple, so Gatekeeper recognizes the Developer ID signature.
4. The app runs in the menu bar. Click its icon to begin pairing with your
   Atlassian workspace.

## Download verification (optional)

Every release includes a `SHA256SUMS` file. To verify your download integrity:

```sh
shasum -a 256 AppDash-AI-Link-<version>-arm64.dmg
# Compare against the matching line in SHA256SUMS.
```

The DMG and the `.app` inside are both signed with Apple Developer ID
`ZGBK53FKEQ` (AbstractStudio / AppDash) and notarized by Apple. You can verify
the signature manually:

```sh
codesign -dv --verbose=4 /Applications/AppDash\ AI\ Link.app
spctl --assess --type execute --verbose /Applications/AppDash\ AI\ Link.app
xcrun stapler validate /Applications/AppDash\ AI\ Link.app
```

## Support

For pilot access, bug reports, or questions, contact the AppDash team
(see the [latest release notes](https://github.com/AppDashAI/ai-link-releases/releases/latest)
for the current contact channel).

## About this repository

This repository is the **public distribution channel** for AppDash AI Link
desktop releases — it contains DMG downloads, SHA-256 checksums, and per-version
release notes only. The source code lives in a separate, private repository.
