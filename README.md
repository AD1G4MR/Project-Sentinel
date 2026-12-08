# Project-Sentinel

This Unreal Engine project keeps its configuration and any source code in this
repository. Its complete project, including assets, is provided separately in
the [release downloads](https://github.com/AD1G4MR/Project-Sentinel/releases/latest).
Cloning this repository alone does not download the assets.

## Download the complete project on Windows

1. Download every `project.zip.partNNN` file from the release into one folder.
2. Download `restore-project.ps1` from this repository into that same folder.
3. In PowerShell, run `.\restore-project.ps1`.
   The script checks the archive's SHA-256 before extracting it into a new
   `project` folder. This process requires space for both the archive and the
   extracted project.
4. Open `project\ProjectSentinel.uproject` in Unreal Engine.

The split archive contains 5 parts. Its SHA-256 is `afcb824bb269782af824a626f0a052724872d9b6383b10a61682194f612c3954`.
