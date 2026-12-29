# Gapjumper Charisma — Official Releases

Official installers, portable archives, and SHA-256 verification checksums for **Charisma** by **Gapjumper** ([gapjumper.com](https://gapjumper.com)).

> **Note:** Charisma is commercial software and its source code is proprietary. This public repository exists solely to host downloadable release artifacts and checksums under **[Releases](https://github.com/nick-ian-hill/charisma-releases/releases)**.

## Download & Verify

Download the latest release from [gapjumper.com](https://gapjumper.com/#download) or from the [Releases](https://github.com/nick-ian-hill/charisma-releases/releases) page.

### macOS 12+ Universal (Apple Silicon & Intel)
- **Package:** `Charisma-1.4.1-macOS-Universal.pkg`
- **Formats:** VST3, Audio Unit (AU), CLAP, Standalone Application, and optional `CharismaMCP` local bridge (`Charisma` & `CharismaFX`)
- **Security:** Developer ID signed and Apple-notarized
- **Verify SHA-256:**
  ```bash
  shasum -a 256 -c Charisma-1.4.1-macOS-Universal.pkg.sha256
  ```

### Windows 10 / 11 (64-bit)
- **Package:** `Charisma-1.4.1-Windows-Portable.zip` (self-contained portable archive, zero external runtime DLLs)
- **Formats:** VST3 (`Charisma.vst3` & `CharismaFX.vst3`), CLAP (`Charisma.clap` & `CharismaFX.clap`), Standalone Applications (`Charisma.exe` & `CharismaFX.exe`), and optional `CharismaMCP.exe`
- **Install:** Right-click the `.zip` -> **Properties** -> check **Unblock** -> **OK** (prevents SmartScreen prompts), extract, and copy `Charisma.vst3` and `CharismaFX.vst3` into `C:\Program Files\Common Files\VST3\` (and optionally `Charisma.clap` and `CharismaFX.clap` into `C:\Program Files\Common Files\CLAP\`). See `README_WINDOWS_INSTALL.txt` inside the archive or [gapjumper.com/#windows-install](https://gapjumper.com/#windows-install) for full steps.
- **Verify SHA-256 (PowerShell):**
  ```powershell
  Get-FileHash .\Charisma-1.4.1-Windows-Portable.zip -Algorithm SHA256
  ```
  Compare against `Charisma-1.4.1-Windows-Portable.zip.sha256` or [gapjumper.com/changelog](https://gapjumper.com/changelog).

## Support & Documentation
- Website & Store: https://gapjumper.com
- User Guide: https://gapjumper.com/guide
- Offline Activation Portal: https://gapjumper.com/activate
- Changelog: https://gapjumper.com/changelog
- Support Email: nick.hill@gapjumper.com
