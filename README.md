# macos-tahoe-hyperv
Experimental notes for replicating macOS Tahoe on Hyper-V.

## Status
One experimental Hyper-V setup reached the Tahoe 26.7.5 desktop and returned to it after one guest-initiated restart. Manual typing in Notes and Weather forecasts worked. Keyboard Setup Assistant did not identify the device; About This Mac reported Display 3 MB, and the Weather map did not display. Graphics acceleration, long-term reliability and App Sandbox integration are not established.

## Observed machine
The host was an Intel Core i9-14900K with Hyper-V. The isolated Generation 2 VM had 16 GB fixed memory, 8 virtual processors, Default Switch networking and Secure Boot disabled for that VM. It used a 2 GB dynamic EFI/recovery VHDX and a separate new 127 GiB dynamic install VHDX.

## Recovery and EFI
The recovery image came from Apple's service via the official OpenCore macrecovery.py, using the Tahoe-labeled board ID and the moving latest selector. The retrieved BaseSystem was identified as Tahoe 26.6.2 build 25G83; its signature and all 92 chunklist hashes were verified. Do not assume latest will return the same build.

The boot disk was GPT with a FAT32 basic-data partition. Its root contained EFI and com.apple.recovery.boot, the latter containing BaseSystem.dmg and BaseSystem.chunklist. It booted in this experiment; this is not evidence that the partition layout is universally required.

The starting EFI was Qonfused/OSX-Hyper-V 0.4.0 64-bit RELEASE, locally migrated from OpenCore 1.0.6 to official OpenCore 1.0.8 X64 RELEASE. BOOTx64.efi, OpenCore.efi, OpenCanopy, OpenPartitionDxe, OpenRuntime, ResetNvramEntry and OpenShell were replaced; HfsPlus was retained. HideVerbose=false was added to matching LoadEarly driver entries. OpenCore 1.0.8 ocvalidate reported no schema issues.

The config used upstream Comet Lake CPUID emulation for 11th-generation-and-newer Intel CPUs. Exact bytes and the final effective configuration need a fresh audit before this is a complete reproducible recipe.

The observed successful Recovery boot enabled SSDT-HV-VMBUS, SSDT-HV-DEV and SSDT-HV-PLUG in that order. Lilu preceded MacHyperVSupportMonterey 1.0.0 DEBUG, with VirtualSMC following; the framebuffer was disabled. The Monterey entry had MinKernel 21.0.0 and boot arguments were -v keepsyms=1.

Earlier RELEASE and prior-driver attempts did not show the Recovery GUI and produced VMBS busy timeouts. The DEBUG variant reached Recovery, but this observation does not prove DEBUG alone caused the difference or that the exact kext order is uniquely required.

## Installation outline
Boot EFI (dmg) to RecovBoot EFI (dmg) to Recovery. In Disk Utility, identify only the new blank install disk and format it GUID/APFS as Macintosh HD; do not erase the EFI disk or existing data. Install Tahoe to Macintosh HD and allow the installer stages and reboots to finish. The observed post-install picker selected Macintosh HD.

## Sources and follow-up
- Qonfused/OSX-Hyper-V marks Tahoe work in progress: https://github.com/Qonfused/OSX-Hyper-V
- OpenCore and macrecovery: https://github.com/acidanthera/OpenCorePkg
- MacHyperVSupport 1.0.0 and its installation notes: https://github.com/acidanthera/MacHyperVSupport/tree/1.0.0

The installer license shown in this experiment was headed "For use on Apple-branded Systems". Review the applicable Apple and component licenses before use or redistribution. This repository does not provide Apple images, installed disks or private machine identifiers.

Follow-up: record the exact recovery command, CPUID bytes, effective EFI and component hashes after a safe disk-chain audit; independently repeat the installation before calling this a verified reproduction.
