# deploy-files

Public file repository used by TUC Technologies IT to distribute files for automated deployment.

## Purpose

This repository hosts installers, scripts, and configuration files that are downloaded by PowerShell during endpoint and server deployment. It is not a software product, and it is not intended for general use.

## Contents

| Location | What it holds |
|---|---|
| [Releases](../../releases) | Larger files such as installers and zips. Each is attached to a release as an asset. |
| Repository files | Small scripts and config files. |

## Download URLs

Latest release asset (the URL stays the same when a new release is published):

    https://github.com/TUC-Technologies-IT/deploy-files/releases/latest/download/<filename>

A specific release:

    https://github.com/TUC-Technologies-IT/deploy-files/releases/download/<tag>/<filename>

A file stored in the repository:

    https://raw.githubusercontent.com/TUC-Technologies-IT/deploy-files/main/<path>/<filename>

## PowerShell example

    $url  = "https://github.com/TUC-Technologies-IT/deploy-files/releases/latest/download/<filename>"
    $dest = Join-Path $env:TEMP "<filename>"
    Invoke-WebRequest -Uri $url -OutFile $dest

    # Verify integrity before running anything
    $expected = "<SHA256 hash>"
    if ((Get-FileHash $dest -Algorithm SHA256).Hash -ne $expected) { throw "Hash mismatch" }

## Integrity

SHA-256 hashes for each file are listed in the release notes. Always verify the hash before running a downloaded file.

## Notice

- Everything in this repository is public. No credentials, client data, or confidential material is stored here.
- Files are provided as-is for TUC Technologies IT deployments, with no support or warranty for outside use.

## Contact

Questions: IT team, TUC Technologies
