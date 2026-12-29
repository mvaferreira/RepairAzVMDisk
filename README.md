# Repair-AzVMDisk

Offline Azure VM disk repair and diagnostic script for use on a Hyper-V rescue VM.

Repair-AzVMDisk attaches the OS disk of a broken Azure VM to a Hyper-V rescue VM and performs offline repairs **without booting the guest**. It can mount offline registry hives, run chkdsk/SFC/DISM, rebuild BCD, fix RDP/NLA settings, manage drivers and services, reset credentials, collect diagnostic information, and much more.

> **⚠️ Disclaimer**
>
> The sample scripts are not supported under any Microsoft standard support program or service. The sample scripts are provided AS IS without warranty of any kind. Microsoft further disclaims all implied warranties including, without limitation, any implied warranties of merchantability or of fitness for a particular purpose. The entire risk arising out of the use or performance of the sample scripts and documentation remains with you. In no event shall Microsoft, its authors, or anyone else involved in the creation, production, or delivery of the scripts be liable for any damages whatsoever (including, without limitation, damages for loss of business profits, business interruption, loss of business information, or other pecuniary loss) arising out of the use of or inability to use the sample scripts or documentation, even if Microsoft has been advised of the possibility of such damages.

## Download

[Download the latest release ZIP](https://github.com/mvaferreira/RepairAzVMDisk/releases/latest/download/Repair-AzVMDisk.zip)
and extract it before running the script. The ZIP contains `Repair-AzVMDisk.ps1`,
this README, and the license.

The download URL stays the same across versions, so it can be used as the destination
of a short URL. Each tagged release publishes an asset named `Repair-AzVMDisk.zip`;
GitHub serves the asset from the release marked **Latest**.

The [standalone script](https://github.com/mvaferreira/RepairAzVMDisk/releases/latest/download/Repair-AzVMDisk.ps1)
and [latest release page](https://github.com/mvaferreira/RepairAzVMDisk/releases/latest)
are also available at fixed URLs.

## Prerequisites

- Must be run **as Administrator** on the Hyper-V rescue VM.
- The broken VM's OS disk must be attached to the rescue VM (either as a disk passthrough or via Hyper-V).
- Rescue host: Windows 10/11 or Windows Server 2016 / 2019 / 2022 / 2025 with the Hyper-V role/feature enabled.
- Supported target (broken) guest OS: Windows Server 2012 R2 and later (2012 R2 / 2016 / 2019 / 2022 / 2025) or Windows 10/11, including Server Core and Gen1/Gen2 disks.
- PowerShell 5.1 or later.

## Quick Start

Run without arguments to show help and the available disks without mounting a target:

```powershell
.\Repair-AzVMDisk.ps1
```

You can also identify the disk number of the attached broken VM disk with:

```powershell
Get-Disk
```

Then run a full diagnostic check:

```powershell
.\Repair-AzVMDisk.ps1 -DiskNumber 3
```

You can also target a Hyper-V VM by name instead of disk number:

```powershell
.\Repair-AzVMDisk.ps1 -VMName "BrokenVM"
```

When a target is supplied without an action option, the script defaults to `-SysCheck`.
Explicit action options run as requested without adding a system check. Keep specifying
`-SysCheck` when using its sub-options, such as `-BootOnly` or `-SaveOutput`.

## Usage Examples

### Diagnostics & Analysis

```powershell
# Full system check — inspects disk health, boot config, RDP/NLA, Windows Update/CBS,
# credential guard, network bindings, Azure VM agent, and more
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -SysCheck

# Faster, focused check: limit -SysCheck to one or more areas. The other areas'
# checks are skipped, not just hidden. Disk/file-system, control-set and OS
# information are always reported.
#   -BootOnly          BCD, ESP/UEFI, hives, boot files and boot drivers
#   -RDPOnly           listener, NLA/CredSSP, certificate, firewall
#   -ConnectivityOnly  TCP/IP, bindings, DNS, proxy, Azure VM agent
#   -UpdateOnly        pending operations, Windows Update / CBS servicing
#   -SecurityOnly      signatures, Secure Boot, LSA, AppLocker
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -SysCheck -BootOnly
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -SysCheck -BootOnly -RDPOnly

# Also save the full -SysCheck output to Repair-AzVMDisk_SysCheck.txt next to
# the script (overwritten on each run) - handy for sharing the results
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -SysCheck -SaveOutput

# Check disk health (SMART-like status)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CheckDiskHealth

# Analyze boot path and report on all boot-critical files
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeCriticalBootFiles

# Get a boot path report showing every component in the boot chain
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetBootPathReport

# Analyze BCD store consistency
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeBcdConsistency

# Analyze the component store (WinSxS) for corruption
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeComponentStore

# Analyze Windows servicing state (pending operations, reboot flags)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeServicingState

# Check Hyper-V synthetic drivers (storvsc, netvsc, vmbus, etc.)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeSyntheticDrivers

# Analyze proxy configuration
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeProxyState

# Analyze domain trust state
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeDomainTrustState

# Check registry hive health
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CheckRegistryHealth
```

### Boot Repair

```powershell
# Rebuild BCD (Boot Configuration Data)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBoot

# Check and repair boot storage settings for migration/0x7B scenarios
# This checks the active offline ControlSet for boot storage Start and StartOverride values.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBootStorageDrivers

# Fix boot sector (MBR/VBR repair)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBootSector

# Recreate the entire boot partition (Gen1 or Gen2/UEFI)
# Gen2: a missing ESP is recreated with its original partition GUID and GPT slot when
# the guest's Measured Boot logs identify them.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RecreateBootPartition

# Gen2: check whether the VM's saved UEFI 'Windows Boot Manager' entry still matches the ESP.
# Trusted Launch and Confidential VMs keep that entry and only boot when the ESP has the
# original partition GUID and GPT slot (start offset and size do not need to match).
# When the logs record the ESP under more than one GPT slot (for example after the disk was
# booted once on nested Hyper-V), the slot the firmware recorded most often is used.
# Also reports which Secure Boot CA signed the ESP boot manager (Windows Production PCA 2011
# or Windows UEFI CA 2023) and whether the Secure Boot db in the newest log trusts it.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetUefiBootEntry

# Gen2: give the ESP back its original GUID and GPT slot, as read from the Measured Boot logs.
# Both GPT copies are backed up first; no partition is moved, resized or reformatted.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixUefiBootEntry
# Override the detected values when the logs are missing or ambiguous
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixUefiBootEntry -EspGuid 11111111-2222-3333-4444-555555555555 -EspSlot 3

# Full Gen2 / UEFI boot repair
# -RecreateBootPartition exits without deleting/recreating if the EFI System Partition already exists.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RecreateBootPartition
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBoot
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixSecureBootCodeIntegrity

# Back up and quarantine (or replace) an enforced App Control (WDAC) policy blocking boot
# (boot-critical binaries, session-init executables, or Boot/System drivers). Refuses
# Microsoft-signed inbox policies and guards UEFI tamper-protected signed base policies.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixAppControlBootPolicy
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixAppControlBootPolicy -AppControlPolicyId '{11111111-2222-3333-4444-555555555555}'
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixAppControlBootPolicy -AppControlPolicyReplacementPath C:\Temp\ApprovedPolicy.cip
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixAppControlBootPolicy -AllCustomPolicies

# Full Gen1 / BIOS-MBR boot repair
# -RecreateBootPartition exits without deleting/recreating if a valid Active boot partition already exists.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RecreateBootPartition
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBoot
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBootSector

# Select the existing control set recorded in Select\LastKnownGood
# -TryLGKC remains supported as a legacy alias.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -TryLKGC

# Cycle existing control sets numerically, wrapping at the end: 001 -> 002 -> 003 -> 001
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -TryOtherBootConfig

# Boot into Safe Mode on next start
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -TrySafeMode

# Remove Safe Mode flag (return to normal boot)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RemoveSafeModeFlag

# Enable boot logging (ntbtlog.txt)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableBootLog

# Disable/enable automatic startup repair
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableStartupRepair
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableStartupRepair
```

Both control-set switches update **Current and Default** so the selected configuration
is used by subsequent offline operations and the next normal boot. They export `Select`
to `Windows\Temp\RepairAzVMDisk\BootControlSet_Select_*.reg` on the offline disk,
write only changed values, and preserve `Failed`, `LastKnownGood` and control-set contents.
`-TryOtherBootConfig` skips gaps, handles `ControlSet010` numerically, and refuses a missing
alternate. `-TryLKGC` refuses a missing or invalid LastKnownGood target and performs no
writes when both selectors already match. Do not combine the two switches.

This is offline selection of Windows' recorded configuration, not a restoration of files
or updates or a simulation of all F8 boot-time bookkeeping. Confirmation is required
unless `-Force` is supplied. Cold-boot the guest rather than resuming saved memory.

### File System & Component Store Repair

```powershell
# Run chkdsk on a specific partition
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixFileSystem -DriveLetter H:

# Repair NTFS metafile attribute list entries that carry a non-canonical name offset.
# Symptom: the volume fails to mount and the guest boot loops with bugcheck
# 0x24 (NTFS_FILE_SYSTEM). chkdsk does not correct this — it discards the whole
# attribute list instead of fixing the field — so -FixFileSystem refuses to run
# chkdsk while these entries are present and points here first.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixNtfsAttributeList

# Repair a single volume instead of every NTFS volume on the disk.
# The original bytes of every modified region are written to a restore manifest
# next to the action log before anything is changed.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixNtfsAttributeList -DriveLetter H:

# Run SFC (System File Checker) offline
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RunSFC

# Repair component store (DISM RestoreHealth offline)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore

# Repair component store using a known-good source image
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -RepairSource "D:\sources\install.wim"

# Repair a system file using architecture-validated WinSxS/DriverStore candidates.
# A bare name is placed where Windows keeps it - System32\drivers, System32,
# \Windows or System32\wbem, then the registry (SubSystems, KnownDLLs, service
# ImagePath/ServiceDll) - so win32k.sys lands in System32, not drivers. Pass a
# path relative to \Windows (System32\win32k.sys, SysWOW64\x.dll) when a name
# is ambiguous.
# Candidates also come from the Windows Resource Protection backup store
# (WinSxS\Backup), which holds independent copies of inbox binaries; a candidate
# that is a hard link to the damaged target, or whose content is not a real
# binary, is rejected. Sources are tried in this order:
#   1. a copy of the exact installed version
#   2. offline "sfc /scanfile" (reverting pending servicing and retrying once if
#      SFC reports a pending system repair)
#   3. outside sources, each checked for exact version, architecture and image
#      trust against the guest's catalogs before use (a rebuilt file must carry
#      a valid Microsoft signature):
#      a. (1809+) the guest's own forward differential (WinSxS\...\f\) applied
#         to an older copy of the same build still in its store
#      b. a donor disk named with -RepairSystemFileDonorDisk
#      c. the guest's cumulative update: -RepairSystemFileMsu, or downloaded from
#         the Microsoft Update Catalog when it is reachable (-SkipMsuDownload to
#         never try). The catalog is probed first (DNS, TCP 443, HTTPS, each
#         with a short timeout, through the system proxy if set), so a VNet
#         without internet costs seconds and falls through to donor disks.
#         Packages that carry the file only as a differential (null or forward
#         delta) are rebuilt, not rejected.
#      d. other attached disks and the rescue VM's own Windows. On 1809+ a donor
#         of the same build at ANY update level works (its file is rebuilt to the
#         exact version with the forward differential). Donor disks whose disk
#         signature/GUID collides with the guest (e.g. from the same Marketplace
#         image) are detected and handled without touching the guest disk.
#      If none has it, the KB link and the az commands to create and attach a
#      Marketplace donor disk are printed; attach it and re-run.
#   4. last resort, with consent only (Yes at the prompt, or
#      -AllowSystemFileDowngrade; -Force alone never approves it): another
#      revision of the SAME build (e.g. a superseded copy left in WinSxS), only if
#      its static imports resolve against the installed modules and every
#      installed module importing it still resolves. It is installed with a
#      DOWNGRADE warning, a .replaced.bak and an undo hint; run
#      DISM /RestoreHealth + sfc /scannow (or the latest CU) after boot.
# If nothing passes, the repair is refused with a -RepairSystemFileSource hint.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "ntoskrnl.exe","ci.dll"
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "win32k.sys"

# Use a donor disk created from a Marketplace image of the same build and
# attached to the rescue VM (disk 4), and never go to the internet
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "win32k.sys" -RepairSystemFileDonorDisk 4 -SkipMsuDownload

# Extract the file from a cumulative update you downloaded yourself
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "win32k.sys" -RepairSystemFileMsu D:\Updates\windows10.0-kb5058383-x64.msu

# Unattended run that may fall back to a same-build revision
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "win32k.sys" -AllowSystemFileDowngrade -Force

# Disable offline SFC and fail with a donor hint instead
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "winload.efi" -SkipOfflineSfc

# Supply your own known-good binaries instead of searching the guest.
# An explicit source is authoritative: the component-store scan, offline SFC
# and the version-change guard are all skipped.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairSystemFile "filecrypt.sys" -RepairSystemFileSource C:\Temp\KnownGood

# Report on the guest's catalog store — use this before replacing any driver that
# fails with 0xc0000428. If the store cannot resolve well-known inbox binaries, the
# named driver is a symptom and replacing it will not help.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetCatalogStoreReport

# Repair a damaged catalog store by merging catalogs from a healthy donor of the
# SAME build and UBR. Catalogs are added, never replaced, so machine-specific
# catalogs in the guest survive.
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairCatalogStore D:\Windows\System32\CatRoot

# Fix registry corruption
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRegistryCorruption

# Restore a validated, timestamp-consistent registry hive set from RegBack
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RestoreRegistryFromRegBack
```

### RDP & Remote Access

```powershell
# Reset RDP to Windows/Azure defaults — listener, port, keep-alive, pinned
# listener certificate, and core networking service startup types
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRDP

# Disable NLA (Network Level Authentication) — useful when certs/trust are broken
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableNLA

# Re-enable NLA
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableNLA

# Fix RDP certificate issues
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRDPCert

# Fix RDP private key and certificate store permissions
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRDPPermissions

# Fix RDP authentication settings
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRDPAuth

# Check all RDP-related policies
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CheckRDPPolicies

# Enable WinRM HTTPS
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableWinRMHTTPS

# Enable Serial Console access
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableSerialConsole
```

### Credentials & User Management

```powershell
# Reset a local administrator password
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ResetLocalAdminPassword

# Create a temporary admin user for emergency access
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AddTempUser

# Create a temporary admin user via Setup CmdLine for domain-joined VMs
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AddTempUser2

# Fix user rights assignments
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixUserRights
```

### Drivers & Services

```powershell
# Disable a named driver or service when directed by diagnostics
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableDriverOrService "driver1","service2"

# Re-enable a previously disabled driver or service
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableDriverOrService "driver1" -DriverStartType System

# Disable all third-party (non-Microsoft) drivers for isolation testing
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableThirdPartyDrivers

# Re-enable previously disabled third-party drivers
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableThirdPartyDrivers

# Get a report of all services and drivers (filter to issues only)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetServicesReport -IssuesOnly

# Include Win32 services in the services/drivers report
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetServicesReport -IncludeServices

# Repair the specific RPC service-host ImagePath mismatch reported by -SysCheck
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixRpcHostSplit

# Ensure Hyper-V synthetic drivers are enabled (storvsc, netvsc, etc.)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnsureSyntheticDriversEnabled

# Disable/enable Driver Verifier
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableDriverVerifier
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableDriverVerifier "nt*"
```

`-SysCheck` compares **RpcSs and RpcEptMapper** in the active offline control set.
It expands Windows environment variables using the guest's settings, compares complete
command lines case-insensitively, and preserves quotes and whitespace during comparison.
A quoting mismatch can split these shared-host services and cause startup timeouts or a
black screen before sign-in; equivalent unquoted paths and case-only differences are not flagged.

`-FixRpcHostSplit` exports the RpcEptMapper key and changes only its `ImagePath` to match
the standard RpcSs value, retaining `REG_EXPAND_SZ`. It requires the expected service
configuration, executable and matching arguments, including `-p` when present.
Unsupported configurations are refused even with `-Force`; matching paths cause no writes.
It does not change TLS, RpcSs, protection arguments, boot selectors or other control sets.
**Do not remove quotes from service paths globally.** After repair, cold-boot the guest
and confirm the RPC services share a process.

### Security & Policy

```powershell
# Disable Credential Guard
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableCredentialGuard

# Enable Credential Guard
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableCredentialGuard

# Disable Memory Integrity / HVCI offline for code integrity boot failures
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableMemoryIntegrity

# Disable AppLocker when policy may be interfering with boot or login
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableAppLocker

# Get AppLocker configuration report
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetAppLockerReport

# Reset Group Policy to defaults
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ResetGroupPolicy

# Disable Windows Firewall
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableFirewall

# Enable/disable test signing
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableTestSigning
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableTestSigning
```

### Networking

```powershell
# Scan network adapter bindings for orphaned entries
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ScanNetBindings

# Fix orphaned network bindings
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixNetBindings

# Disable or re-enable Base Filtering Engine
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableBFE
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableBFE

# Reset the full network stack
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ResetNetworkStack

# Reset all interfaces to DHCP
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ResetInterfacesToDHCP

# Clear proxy settings
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ClearProxyState
```

### Azure-Specific

```powershell
# Fix Azure Guest Agent configuration
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixAzureGuestAgent

# Install Azure VM Agent offline
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -InstallAzureVMAgent

# Fix SAN policy (make attached disks online)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixSanPolicy

# Copy ACPI settings from rescue VM to broken disk
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CopyACPISettings
```

### Windows Update

For a failed update with `0x800f081f` (`CBS_E_SOURCE_MISSING`), start with
`-AnalyzeComponentStore`. It reports both component-store corruption and files
the update requested that are still missing from the offline image. A clean
DISM scan does not rule out the second problem.

```powershell
# Diagnose the offline image without modifying Windows
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -AnalyzeComponentStore

# Repair component-store corruption without installing an update
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -AutoRepairSource

# Retry the specific failed update (use the original Catalog filename)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 `
    -RepairServicingUpdate 'D:\Updates\Windows11.0-KB1234567-x64.msu' `
    -ServicingSource 'D:\DonorCabs'
```

`-AutoRepairSource` can source exact payloads, component manifests, and package
metadata for offline DISM. If automatic sourcing is incomplete, provide a
matching serviced Windows folder or image via `-RepairSource`. This path
does not install an update on the guest. The script verifies the store with a
fresh DISM scan. Servicing can re-encode a compressed manifest, so its on-disk
hash can change even when its decoded XML is identical.

`-RepairServicingUpdate` is a separate, experimental action. It changes the
guest's update level and requires confirmation unless `-Force` is specified.
Test on a disk copy first. It uses recent offline `CBS.log` and uncompressed
`CbsPersist_*.log` files to match missing content to the selected KB. It does
not download packages or repair unrelated updates.

Lab validation covered component-store repairs on Windows 10, Windows 11,
and Windows Server 2016, 2019, 2022, and 2025. It also covered a Windows 11
checkpoint update recovered after store repair and a Server 2016 update
that installed successfully but still needed missing files repaired.

- `-ServicingSource` is required. Pass one or more matching Microsoft-signed
  CABs or folders containing them, such as CABs from the matching Languages
  and Optional Features media. Loose files are accepted only when they match
  a SHA-256 entry in a Microsoft-signed CAB index. If any identified file is
  unavailable, the script does not retry the update.
- `-ServicingCheckpoint` accepts the original Microsoft-signed prerequisite
  MSUs when the Update Catalog lists checkpoints for the target update,
  for example `-ServicingCheckpoint 'D:\Updates\Windows11.0-KB1234566-x64.msu'`.
  Do not include unrelated MSUs. DISM decides which prerequisites apply.
- If DISM does not expose a matching scratch folder, the script cannot offer
  the files. DISM may still stage the selected update; the script reports
  the repair as unverified. It does not write directly into the guest's
  Windows component store. The rescue host retains the DISM log and offline
  registry hive backups.
- If adding the update fails because the component store is corrupt, the
  script first runs offline `RestoreHealth` with the verified source. It
  retries the update once, only if the identified files are restored and no
  servicing action is pending. If DISM actually installed the update but
  left the identified files missing, the script repairs those files without
  reinstalling the update.
- Finish existing pending servicing before running this action. If DISM stages
  the update for the next boot, boot the repaired guest. If Windows offers
  **Update and restart** in the guest, use it and then verify the installed
  KB or build. This action never restarts the rescue host.

```powershell
# Fix pending/stuck Windows Updates
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixPendingUpdates

# Disable Windows Update service
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableWindowsUpdate

# List installed updates
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ListInstalledUpdates

# Uninstall a specific update by KB number
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -UninstallWindowsUpdate "KB5012345"
```

### Miscellaneous

```powershell
# Review and repair device class filters (UpperFilters/LowerFilters)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixDeviceFilters

# Strict device filter cleanup: keep only inbox safe-list entries
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixDeviceFilters -KeepDefaultFilters

# Fix Session Manager boot execute entries
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixSessionManager

# Fix Winlogon shell/userinit
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixWinlogon

# Fix broken user profile loading
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixProfileLoad

# Configure full memory dump for crash analysis
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -SetFullMemDump

# Collect event logs from the broken disk
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CollectEventLogs

# Collect minidump files
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -CollectMinidumps

# List startup programs
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -ListStartupPrograms

# Disable all startup programs
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -DisableStartupPrograms

# Enable RegBack automatic backups (affects FUTURE backups only - it cannot
# retroactively create a hive to restore, so it will not repair the current VM)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -EnableRegBackup

# Prepare recovery diagnostics package
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -PrepareRecoveryDiagnostics
```

### Combining Multiple Fixes

Multiple switches can be combined in a single run:

```powershell
# Rebuild BCD, fix RDP, and disable NLA in one pass
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixBoot -FixRDP -DisableNLA

# Full repair pass: chkdsk + SFC + DISM + BCD rebuild
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -FixFileSystem -DriveLetter H: -RunSFC -RepairComponentStore -FixBoot
```

### Manually Loading Registry Hives

For advanced troubleshooting, you can load offline registry hives to inspect them manually:

```powershell
# Load SYSTEM and SOFTWARE hives (mounted as HKLM\BROKENSYSTEM and HKLM\BROKENSOFTWARE)
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -LoadHive SYSTEM,SOFTWARE -LeaveDiskOnline

# When done, unload them
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -UnloadHive SYSTEM,SOFTWARE
```

### Session Logging

All actions are logged to a JSON-line audit file (`Repair-AzVMDisk_actions.log`) alongside the script.

`-SysCheck -SaveOutput` additionally writes the complete console output of the check to
`Repair-AzVMDisk_SysCheck.txt` alongside the script, replacing the previous file. Under Windows
PowerShell 5.1 the file starts with the standard PowerShell transcript header, which includes the
computer and user name - review it before sharing.

```powershell
# Review the last repair session
.\Repair-AzVMDisk.ps1 -ShowLastSession

# Detailed view of the last session
.\Repair-AzVMDisk.ps1 -ShowLastSession -Detailed

# View all sessions
.\Repair-AzVMDisk.ps1 -ShowLastSession -All

# View a specific session by ID
.\Repair-AzVMDisk.ps1 -ShowLastSession -SessionId "00000000-0000-0000-0000-000000000000"

# Export sessions to HTML
.\Repair-AzVMDisk.ps1 -ShowLastSession -All -ExportTo C:\Temp\repair_log.html
```

## Symptom → Fix mapping

This section maps **what you observe** — an on-screen Windows stop/boot error code, or a behavior such as
"no boot", "black screen", "can't RDP", or "stuck on Windows Update" — to the script actions most likely to
address it. The listed switches *attempt* to repair the condition; they are not guaranteed fixes, and the
underlying fault may have more than one cause.

> **Always diagnose first.** Run `-SysCheck` (and, for boot problems, `-GetBootPathReport`) before applying any
> repair. These read-only scans inspect the offline disk and print the **exact switch to run** for each finding,
> so the tables below are a reference for the recommendations the script already surfaces.
>
> ```powershell
> .\Repair-AzVMDisk.ps1 -DiskNumber 3 -SysCheck
> .\Repair-AzVMDisk.ps1 -DiskNumber 3 -GetBootPathReport
> ```

### By observable behavior

| Symptom / behavior | Likely cause | Try these actions (in order) | Reference |
|---|---|---|---|
| VM never reaches the sign-in screen; cause unknown | Mixed boot/registry/driver fault | `-SysCheck` → `-GetBootPathReport` → the specific suggested fix | [Boot errors][be] |
| Stop **0x7B** / inaccessible boot device after migration or disk swap | Boot storage driver `Start` values, missing synthetic/inbox storage drivers, or unsafe class filters | `-SysCheck` → `-FixBootStorageDrivers` → `-EnsureSyntheticDriversEnabled` → `-FixDeviceFilters` → `-FixSanPolicy` | [INACCESSIBLE_BOOT_DEVICE][7b], [After HW change][7bhw] |
| "Checking file system on C:" loop, or **UNMOUNTABLE_BOOT_VOLUME** | NTFS / file-system corruption on the boot volume | `-CheckDiskHealth` → `-FixFileSystem -DriveLetter H:` | [Check-disk boot error][chk], [Disk corruption][dsk] |
| Stuck on **"Getting Windows ready. Don't turn off your computer"** or update reboot loop | Pending CBS / servicing transaction won't complete | `-AnalyzeServicingState` → `-FixPendingUpdates` → `-DisableWindowsUpdate` → `-UninstallWindowsUpdate <KB>` → `-RepairComponentStore` | [Stuck updating][upd], [Getting Windows ready][gwr] |
| Continuous reboot / automatic-repair loop | Failed update, bad driver, or startup-repair churn | `-SysCheck` → `-FixPendingUpdates` → `-DisableStartupRepair` → `-TrySafeMode` | [Reboot loop][rbl] |
| Black screen before sign-in with an RPC host-split ImagePath finding | RpcSs and RpcEptMapper command lines differ and may start in separate hosts | `-SysCheck`, then `-FixRpcHostSplit` only when the reported configuration is supported | See Drivers & Services above |
| Black screen after logon (no desktop) | Winlogon Shell/Userinit changed, or `explorer.exe` missing | `-FixWinlogon` → `-RepairSystemFile explorer.exe` | [Critical service failed][csf] |
| **"CRITICAL SERVICE FAILED"** blue screen | Boot-critical driver/service disabled or missing binary | `-SysCheck` → `-GetServicesReport -IssuesOnly` → `-EnsureSyntheticDriversEnabled` → `-FixBootStorageDrivers` | [Critical service failed][csf] |
| Random driver blue screens (0x7E, 0xD1, 0x50, 0x1E) or Driver Verifier crashes | Faulty third-party driver or active Driver Verifier | `-CollectMinidumps` → `-DisableDriverVerifier` → `-DisableThirdPartyDrivers` / `-DisableDriverOrService <name>` → `-TrySafeMode` | [Common blue screen][bsod] |
| Boot blocked after enabling HVCI / Memory Integrity, or unsigned-driver block | Code-integrity / Secure Boot policy rejects a driver | `-DisableMemoryIntegrity` → `-FixSecureBootCodeIntegrity` → `-RepairSystemFile <driver>` | [Invalid image hash][cih], [Disabling Secure Boot][sb] |
| Can't RDP — connection reaches the VM but authentication fails | NLA / certificate / auth-policy or RDP listener misconfig | `-FixRDP` → `-DisableNLA` → `-FixRDPAuth` → `-FixRDPCert` → `-FixRDPPermissions` | [Can't RDP][rdp], [RDP connection][rdpc], [Detailed RDP][rdpd] |
| RDP "internal error" / "general error" | Broken RDP self-signed cert, key permissions, or a SYSTEM **Deny** on the `Remote Desktop` certificate store | `-FixRDPCert` → `-FixRDPPermissions` → `-FixRDP` | [Internal error][rdpi], [General error][rdpg] |
| No network after boot / NIC bindings broken | Orphaned network bindings, missing `netvsc`, or stuck stack | `-ScanNetBindings` → `-FixNetBindings` → `-EnsureSyntheticDriversEnabled` → `-ResetNetworkStack` → `-ResetInterfacesToDHCP` | [Boot errors][be] |
| Locked out / forgot the local admin password | Lost credentials | `-ResetLocalAdminPassword` → `-AddTempUser` (or `-AddTempUser2` for domain-joined) | [Reset password offline][rpw], [Reset RDP][reset], [VMAccess][vma] |
| Boot or logon blocked by policy | AppLocker, Credential Guard / LSA, or bad Group Policy | `-DisableAppLocker` → `-DisableCredentialGuard` → `-ResetGroupPolicy` → `-FixUserRights` | [Boot errors][be] |
| Corrupted / temporary user profile | `.bak` profile keys or temp-profile flag | `-FixProfileLoad` | [Boot errors][be] |
| Azure VM Agent shows **"Not ready"** / extensions fail | Guest Agent broken or missing | `-FixAzureGuestAgent` → `-InstallAzureVMAgent` | [Guest Agent][aga], [VM assist][vmw], [Slow start / failed ext.][sext] |
| Corrupted system files (general) | WinSxS / component-store damage | `-RunSFC` → `-RepairComponentStore` (add `-RepairSource <wim>` if offline store is broken) | [Boot errors][be] |
| Need live triage from outside the OS | No console access | `-EnableSerialConsole` → `-EnableBootLog` → `-SetFullMemDump` → `-PrepareRecoveryDiagnostics` → `-CollectEventLogs` | [Serial Console][sac] |

### By Windows stop code / boot error code

The codes below are the on-screen values shown in **boot diagnostics** screenshots or on the SAC/Serial Console.
"Try these actions" lists the switches that *attempt* to repair the most common cause; confirm with `-SysCheck`
first.

| Code | Name / on-screen text | Likely cause | Try these actions | Reference |
|---|---|---|---|---|
| **0xC0000001** | STATUS_UNSUCCESSFUL — generic boot failure | Missing/corrupt boot files, BCD, or boot-critical hive | `-SysCheck` → `-FixBoot` → `-RecreateBootPartition` → `-RestoreRegistryFromRegBack` | [Boot errors][be] |
| **0xC000000F** | "couldn't read the Boot Configuration Data" | BCD or a required boot file missing/unreadable | `-FixBoot` → `-RecreateBootPartition` → `-FixBootSector` (Gen1) | [0xC000000F][c00f] |
| **0xC0000011** | Boot error 0xC0000011 | Boot file/BCD read error | `-FixBoot` → `-RecreateBootPartition` | [0xC0000011][c011] |
| **0xC0000034** | STATUS_OBJECT_NAME_NOT_FOUND | Pending update left a missing BCD/registry object | `-FixPendingUpdates` → `-FixBoot` | [Stuck updating][upd] |
| **0xC0000098** | "BCD file doesn't contain a valid OS entry" | BCD has no/invalid Windows loader entry | `-FixBoot` → `-RecreateBootPartition` | [0xC0000098][c098] |
| **0xC0000102** | STATUS_FILE_CORRUPT | Corrupt file or hive on the boot volume | `-FixFileSystem` → `-RunSFC` → `-RepairComponentStore` → `-RestoreRegistryFromRegBack` | [0xC0000102][c102] |
| **0xC0000225** | "boot selection failed; a required device is inaccessible" | Missing boot partition / BCD device mismatch | `-FixBoot` → `-RecreateBootPartition` → `-FixBootSector` | [Boot errors][be] |
| **0xC0000359** | "Critical system driver is missing or corrupt" | A 32-bit system driver was installed on the x64 Windows guest | `-RepairSystemFile <driver.sys>` | [0xC0000359][c359] |
| "An operating system wasn't found" / **0xC000000E** | Boot manager finds no bootable OS | Inactive/missing boot partition or empty BCD | `-FixBoot` → `-RecreateBootPartition` → `-FixBootSector` | [OS not found][osnf] |
| "Unknown Device – The boot loader did not load an operating system" (Gen2) | UEFI firmware cannot resolve the saved 'Windows Boot Manager' entry | ESP was recreated or moved, so its partition GUID or GPT slot no longer matches the entry Trusted Launch / Confidential VMs keep | `-GetUefiBootEntry` → `-FixUefiBootEntry` (or `-RecreateBootPartition` when no ESP exists) | — |
| "The boot loader failed" (Gen2, Secure Boot on) | Secure Boot rejects the boot manager's signature | The ESP boot manager is signed by Windows UEFI CA 2023, but the platform's Secure Boot `db` (for example an older Hyper-V Gen2 VM) does not contain that CA | `-GetUefiBootEntry` / `-SysCheck` to confirm the signing CA → boot on a platform whose `db` has CA 2023 (for example a newly created Hyper-V Gen2 VM on an updated host) | — || **0x0000007B** | INACCESSIBLE_BOOT_DEVICE | Storage driver `Start`/filters/SAN policy after migration | `-FixBootStorageDrivers` → `-EnsureSyntheticDriversEnabled` → `-FixDeviceFilters` → `-FixSanPolicy` | [INACCESSIBLE_BOOT_DEVICE][7b], [Server 2012 R2 / platform update][2012] |
| **0x000000ED** | UNMOUNTABLE_BOOT_VOLUME | File-system corruption on boot volume | `-CheckDiskHealth` → `-FixFileSystem` | [Check-disk boot error][chk] |
| **0x00000074** / **0xC000014C** | BAD_SYSTEM_CONFIG_INFO / STATUS_REGISTRY_CORRUPT | Corrupt SYSTEM/SOFTWARE hive | `-CheckRegistryHealth` → `-FixRegistryCorruption` → `-RestoreRegistryFromRegBack` | [Fix corrupted hive][hive] |
| **0xC0000218** | STATUS_CANNOT_LOAD_REGISTRY_FILE | Registry hive missing, 0-byte, or unreadable | `-RestoreRegistryFromRegBack` → `-FixRegistryCorruption` | [0xC0000218][c218], [Fix corrupted hive][hive] |
| **0xC000021A** | STATUS_SYSTEM_PROCESS_TERMINATED | winlogon/csrss/lsass crash after bad update or file/registry mismatch — or smss failing to load `win32k.sys`/`win32kbase.sys`/`win32kfull.sys` (0xC000021A with 0xC0000428) | `-SysCheck` (flags a win32k image or SubSystems `Kmode` failing trust) → `-RepairSystemFile win32k.sys` → `-FixWinlogon` → `-RestoreRegistryFromRegBack` → `-FixPendingUpdates` → `-RunSFC` → `-RepairComponentStore` | [0xC000021A][c21a] |
| **0x000000EF** | CRITICAL_PROCESS_DIED | Critical system process missing/corrupt | `-RepairSystemFile <proc>.exe` → `-FixWinlogon` → `-RunSFC` → `-RepairComponentStore` | [Critical service failed][csf] |
| **0x00000067** | CONFIG_INITIALIZATION_FAILED | Stale IMC hive entries in BCD | `-FixBoot` | [Boot errors][be] |
| **0x0000006B** / **0x0000005A** / **0x0000007B** / **0xC000021A** (App Control / **0xC0E90002**) | Early boot blocked by App Control (WDAC) policy | Enforced custom App Control policy explicitly or implicitly blocks a boot-critical binary, session-init image, or Boot/System driver | `-SysCheck` (detects boot-blocking App Control policies and Code Integrity 3077 boot blocks offline without a dump; ignores non-boot app denies) → `-FixAppControlBootPolicy` (or `-AppControlPolicyId`, `-AppControlPolicyReplacementPath`, `-AllCustomPolicies`) | [Boot errors][be] |
| **0xC0000428** | "Windows cannot verify the digital signature" / Invalid Image Hash | Unsigned/corrupt boot driver — **or a damaged catalog store**, which looks identical | `-GetCatalogStoreReport` **first** → if the store is `Unusable`, `-RepairCatalogStore <donor CatRoot>`; if the store is healthy, `-RepairSystemFile <driver or System32 image, e.g. win32k.sys>` → `-FixSecureBootCodeIntegrity` → `-DisableMemoryIntegrity` | [Invalid image hash][cih], [Disabling Secure Boot][sb] |
| **0x0000005A** | CRITICAL_SERVICE_FAILED (commonly with 0xC0000428) | A boot/system-start driver failed signature verification | Same as 0xC0000428. If disabling the named driver just moves the bugcheck to a different driver, the store is at fault, not the binaries | [Critical service failed][csf], [Invalid image hash][cih] |
| **0xc0430001** | winload.efi Code Integrity error (Gen2) | Stale EFI boot manager / Code-Integrity policy payloads | `-FixSecureBootCodeIntegrity` (optionally `-CodeIntegrityPolicySourcePath`) | [Invalid image hash][cih] |
| Directory Service init failure (DC) | "directory service initialization failure" | AD DS database (ntds.dit) / boot dependency | `-SysCheck` → `-RestoreRegistryFromRegBack` (DC database repair is out of scope) | [DS init failure][dsi] |

## References — Microsoft Learn

All links are public Microsoft documentation.

- [Troubleshoot Azure VM boot errors (hub)][be]
- [INACCESSIBLE_BOOT_DEVICE in an Azure VM][7b]
- [Stop 0x7B after reconfiguring hardware devices][7bhw]
- [Windows Server 2012 R2 startup failure after platform update][2012]
- [Boot error 0xC000000F][c00f]
- [Boot error 0xC0000011][c011]
- [Boot error 0xc0000098][c098]
- [Boot error 0xc0000359][c359]
- [Stop error 0xC0000102 (Status File Corrupt)][c102]
- [Windows boot error: an operating system wasn't found][osnf]
- [Repair the boot configuration data (BCD)][bcd]
- [Check-disk boot error ("checking file system")][chk]
- [Data corruption and disk errors guidance][dsk]
- [VM startup stuck at Windows update][upd]
- [Stuck on "Getting Windows ready"][gwr]
- [Windows reboot loop on an Azure VM][rbl]
- [Fix registry hive corruption][hive]
- [Bug Check 0xC0000218: STATUS_CANNOT_LOAD_REGISTRY_FILE][c218]
- [Stop error 0xC000021A (Status System Process Terminated)][c21a]
- [CRITICAL SERVICE FAILED blue screen][csf]
- [Common blue screen errors when booting an Azure VM][bsod]
- [Boot manager error 0xC0000428 (Invalid Image Hash)][cih]
- [Disabling Secure Boot][sb]
- [Directory service initialization failure][dsi]
- [Can't connect via RDP to an Azure VM][rdp]
- [Troubleshoot RDP connections][rdpc]
- [Detailed RDP troubleshooting][rdpd]
- [RDP internal error][rdpi]
- [RDP general error][rdpg]
- [Reset local Windows password offline][rpw]
- [Reset Remote Desktop Services / admin password][reset]
- [VMAccess extension for Windows][vma]
- [Troubleshoot Azure Windows VM Agent issues][aga]
- [VM assist (guest agent tool)][vmw]
- [Slow VM start when extensions are failed][sext]
- [Azure Serial Console overview][sac]
- [Windows Server doesn't start after updates (disk corruption)][wsd]

[be]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/boot-error-troubleshoot
[7b]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-boot-failure
[7bhw]: https://learn.microsoft.com/troubleshoot/windows-server/performance/inaccessible-boot-device-stop-error
[2012]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-server-2012r2-boot-failure-platform-update
[c00f]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/boot-error-0xc000000f
[c011]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/boot-error-0xc0000011
[c098]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/boot-error-0xc0000098
[c359]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/boot-error-0xc0000359
[c102]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/error-code-0xc0000102-status-file-corrupt
[osnf]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/os-not-found
[bcd]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/virtual-machines-windows-repair-boot-configuration-data
[chk]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-check-disk-boot-error
[dsk]: https://learn.microsoft.com/troubleshoot/windows-server/backup-and-storage/troubleshoot-data-corruption-and-disk-errors
[upd]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-stuck-updating-boot-error
[gwr]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-vm-boot-configure-update
[rbl]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-reboot-loop
[hive]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/virtual-machines-windows-fix-corrupted-hive
[c218]: https://learn.microsoft.com/windows-hardware/drivers/debugger/bug-check-0xc0000218--status-cannot-load-registry-file
[c21a]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-stop-error-system-process-terminated
[csf]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-critical-service-failed-boot-error
[bsod]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-common-blue-screen-error
[cih]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-boot-error-invalid-image-hash
[sb]: https://learn.microsoft.com/windows-hardware/manufacture/desktop/disabling-secure-boot
[dsi]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-directory-service-initialization-failure
[rdp]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/cannot-connect-rdp-azure-vm
[rdpc]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection
[rdpd]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/detailed-troubleshoot-rdp
[rdpi]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-internal-error
[rdpg]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-general-error
[rpw]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/reset-local-password-without-agent
[reset]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/reset-rdp
[vma]: https://learn.microsoft.com/azure/virtual-machines/extensions/vmaccess-windows
[aga]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-azure-guest-agent
[vmw]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/windows-azure-guest-agent-tools-vmassist
[sext]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/slow-vm-start-extensions-troubleshooting
[sac]: https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/serial-console-overview
[wsd]: https://learn.microsoft.com/troubleshoot/windows-server/performance/disk-corruption-prevents-windows-server-update-restart

## Author

Marcus Ferreira — marcus.ferreira[at]microsoft[dot]com
