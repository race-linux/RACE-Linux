# RACE Linux ISO Verification Guide

## 1. Purpose

This document explains how to verify the integrity of RACE Linux ISO files.

ISO verification helps users detect incomplete downloads or files that differ from the published release.

## 2. Why ISO Verification Is Important

Verifying an ISO helps:

- Detect corrupted downloads.
- Confirm file integrity.
- Reduce the risk of using a modified file.
- Check whether a downloaded file matches the published checksum.

## 3. SHA-256 Checksum

RACE Linux releases should publish a SHA-256 checksum alongside the ISO file.

Example:

```bash
sha256sum RACE-Linux.iso
```

The generated hash must match the SHA-256 value published by the official RACE Linux release.

The example filename should be replaced with the actual downloaded ISO filename.

## 4. Verification on Linux

1. Download the ISO and its official checksum.
2. Open a terminal.
3. Navigate to the download directory.
4. Run the SHA-256 command.
5. Compare the generated hash with the published value.

Example:

```bash
cd ~/Downloads
sha256sum RACE-Linux.iso
```

## 5. Verification on Windows

Open PowerShell and run:

```powershell
Get-FileHash .\RACE-Linux.iso -Algorithm SHA256
```

Compare the displayed hash with the official release checksum.

## 6. Checksum Verification Result

- **Match:** The ISO matches the published SHA-256 checksum.
- **Mismatch:** Do not use the ISO. Download it again from the official release source and verify it.

## 7. Release Publishing Requirements

For every official RACE Linux release:

- Publish the ISO through an approved download location.
- Generate its SHA-256 checksum.
- Publish the checksum alongside the ISO.
- Clearly identify the release version.
- Keep release files and checksum information consistent.

## 8. Important Security Note

A matching checksum confirms that the downloaded file matches the file represented by the published checksum.

It does not independently prove that the ISO is safe or authentic. Users should obtain the checksum from a trusted official source. Cryptographic signature verification may also be introduced in future releases.

## 9. Verification Status

Status: Planned.

This process must be tested with an actual RACE Linux ISO before the first release.
