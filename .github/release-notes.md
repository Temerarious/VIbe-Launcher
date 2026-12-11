**This is the launcher only.** It does not contain the VIbe compatibility layer: the launcher sets up a VIbe folder, or uses one you already have, and updates the layer apart from itself.

Files:
- `VIbe-Launcher-<version>-x64.exe`: the launcher (Windows 10/11, 64-bit). It installs itself on its first start.
- `SHA256SUMS.txt`: the SHA-256 of the program.

The program was built on GitHub's own Windows machines from the source tagged here, by `.github/workflows/release.yml`. To check a download:
- `certutil -hashfile VIbe-Launcher-<version>-x64.exe SHA256`, and compare with `SHA256SUMS.txt`.
- `gh attestation verify VIbe-Launcher-<version>-x64.exe --repo Temerarious/VIbe-Launcher`: GitHub's record that this file was built from this repository.
- Any virus scanner (VirusTotal and the like) can scan the file.
