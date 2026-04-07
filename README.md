# MacBook 6,2 Wake Resume UX Fix

PowerShell scripts for a narrow Windows sign-in UX tweak on the Mid-2010 15-inch MacBook Pro (`MacBookPro6,2`) running Boot Camp.

## Purpose

This repo is for the lid-open wake behavior only.

On the validated machine, sleep/resume itself was stable, but opening the lid after sleep could land on a black screen with a visible cursor until keyboard input advanced Windows to the sign-in UI.

These scripts do not touch:

- NVIDIA or GT 330M stability settings
- Apple keyboard, Bluetooth, or other Boot Camp drivers
- firmware, BIOS, or bootloader configuration

They only change two Windows sign-in UX policies:

- `NoLockScreen = 1`
- `DisableAcrylicBackgroundOnLogon = 1`

## Files

- `scripts/Apply-WakeResumeUxFix.ps1`
- `scripts/Restore-WakeResumeUxFix.ps1`

## Usage

Apply the tweak:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\scripts\Apply-WakeResumeUxFix.ps1
```

That script saves the prior policy state into a timestamped `backup-*-wake-resume-ux` folder beside the repo before changing anything.

Restore the previous behavior:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\scripts\Restore-WakeResumeUxFix.ps1
```

By default, the restore script uses the most recent `backup-*-wake-resume-ux` folder. You can also pass `-SourceBackupPath`.

## Notes

- Administrative privileges are required.
- This is a UX tweak, not a graphics stability fix.
- If you are comparing behavior, test at least one real sleep/lid-open resume cycle after applying or restoring it.

## License

This repository is available under the MIT License.
