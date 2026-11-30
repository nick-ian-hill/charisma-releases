# Gapjumper Charisma — Official Releases

Official installers and SHA-256 verification checksums for **Charisma** by **Gapjumper** ([gapjumper.com](https://gapjumper.com)).

> **Note:** Charisma is commercial software and its source code is proprietary. This public repository exists solely to host downloadable release installers and checksums under **[Releases](https://github.com/nick-ian-hill/charisma-releases/releases)**.

## Download & Verify

Download the latest installer from [gapjumper.com](https://gapjumper.com/#download) or from the [Releases](https://github.com/nick-ian-hill/charisma-releases/releases) page.

### macOS 12+ Universal (Apple Silicon & Intel)
- **Formats:** VST3, Audio Unit (AU), Standalone Application, and optional `CharismaMCP` local bridge
- **Security:** Developer ID signed and Apple-notarized
- **Verify SHA-256:**
  ```bash
  shasum -a 256 -c Charisma-1.0.0-macOS-Universal.pkg.sha256
  ```

### Windows 10 / 11 (64-bit)
- **Formats:** VST3, Standalone Application, and optional `CharismaMCP.exe`
- **Verify SHA-256 (PowerShell):**
  ```powershell
  Get-FileHash .\Charisma-1.0.0-Windows-Setup.exe -Algorithm SHA256
  ```

## Support & Documentation
- Website & Store: https://gapjumper.com
- User Guide: https://gapjumper.com/guide
- Offline Activation Portal: https://gapjumper.com/activate
- Changelog: https://gapjumper.com/changelog
- Support Email: nick.hill@gapjumper.com
