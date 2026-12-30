# Switch VirtualBox between VT-x and Hyper-V modes

This PC can run VirtualBox in one of two host modes. Windows owns the CPU virtualization hardware, so VirtualBox either gets native VT-x or has to borrow Hyper-V.

Use this guide on the current machine:

- Host: Windows 11 Pro, VirtualBox 7.2.24
- VM: `Ubuntu Development`
- Docker Desktop uses WSL2, which needs the Windows hypervisor

Run every command below in **Administrator PowerShell**. A reboot is required after each mode change.

## What the two modes mean

| Mode | Windows hypervisor | VirtualBox engine | Docker / WSL2 | Typical guest result on this PC |
| --- | --- | --- | --- | --- |
| **VT-x mode** | Off | Native VT-x | Does not work | Faster VM, guest network around 120–130 Mbps |
| **Hyper-V mode** | On | NEM fallback, snail execution | Works | Docker works, VM is slower |

Native VT-x log line:

```text
HM: HMR3Init: VT-x w/ nested paging and unrestricted guest execution hw support
```

Hyper-V fallback log lines:

```text
HM: HMR3Init: Attempting fall back to NEM: VT-x is not available
NEM: NEMR3Init: Snail execution mode is active!
```

The VM log is:

```text
C:\Users\Administrator\VirtualBox VMs\Ubuntu Development\Logs\VBox.log
```

## Check the current mode

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
bcdedit /enum "{current}" | Select-String hypervisorlaunchtype
Get-WindowsOptionalFeature -Online |
  Where-Object { $_.FeatureName -match "Hyper-V-All|VirtualMachinePlatform|Microsoft-Windows-Subsystem-Linux|HypervisorPlatform" } |
  Format-Table FeatureName, State -AutoSize
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" |
  Select-Object Enabled
wsl -l -v
Select-String -Path "C:\Users\Administrator\VirtualBox VMs\Ubuntu Development\Logs\VBox.log" -Pattern "HMR3Init|Snail execution|HM: Using VT-x"
```

How to read the result:

- **VT-x mode:** `HypervisorPresent` is `False`, `hypervisorlaunchtype` is `Off`, Virtual Machine Platform and WSL are Disabled, and the VM log shows native VT-x.
- **Hyper-V mode:** `HypervisorPresent` is `True`, `hypervisorlaunchtype` is `Auto`, Virtual Machine Platform and WSL are Enabled, and the VM log shows NEM / snail mode.

As of 30 Dec 2026 21:23 this PC is in **Hyper-V mode**:

- `HypervisorPresent`: True
- `hypervisorlaunchtype`: Auto
- Virtual Machine Platform: Enabled
- Windows Subsystem for Linux: Enabled
- full Hyper-V role: Disabled
- Memory Integrity / HVCI: 0
- Docker Desktop: running
- Ubuntu VM log: NEM fallback, snail execution

Docker Desktop on this PC needs WSL2 and Virtual Machine Platform. The full Hyper-V Windows feature is not required.

## Before every switch

1. Save work in Windows, Docker, and the Ubuntu guest.
2. Shut down or save the VM. Do **not** leave a saved VM state across a mode change.

A session saved in VT-x mode cannot be restored in Hyper-V mode, and the reverse is also unsafe. This PC already hit that failure:

```text
apic#0: Config mismatch - uApicMode: saved=3 config=2
Power up failed (vrc=VERR_SSM_LOAD_CONFIG_MISMATCH)
```

If that happens, discard the saved state and cold-boot the VM. The disk is kept; unsaved RAM is lost.

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "Ubuntu Development" acpipowerbutton
# wait until the VM is powered off, or:
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "Ubuntu Development" savestate
```

If the saved state is already incompatible:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" discardstate "Ubuntu Development"
```

## Switch to VT-x mode

Use this when VirtualBox needs native VT-x and Docker / WSL2 can stay off.

```powershell
# Stop WSL / Docker Desktop backend
wsl --shutdown

# Keep Memory Integrity off so the hypervisor can fully unload
New-Item -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" -Force | Out-Null
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" -Name "Enabled" -Value 0 -Type DWord

# Do not start the Windows hypervisor at boot
bcdedit /set hypervisorlaunchtype off

# Disable the features that pull Hyper-V back in
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -NoRestart

Restart-Computer
```

After reboot, verify VT-x mode:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
bcdedit /enum "{current}" | Select-String hypervisorlaunchtype
wsl --status
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" startvm "Ubuntu Development"
Select-String -Path "C:\Users\Administrator\VirtualBox VMs\Ubuntu Development\Logs\VBox.log" -Pattern "HMR3Init|HM: Using VT-x|NEM:"
```

Expected:

- `HypervisorPresent` = `False`
- `hypervisorlaunchtype` = `Off`
- WSL reports that Virtual Machine Platform is not enabled
- VM log shows native VT-x and no NEM fallback

Docker Desktop will fail in this mode with **Virtual Machine Platform is not enabled**.

## Switch to Hyper-V mode

Use this when Docker Desktop / WSL2 must work. VirtualBox will run through Hyper-V fallback.

```powershell
# Allow the Windows hypervisor to start at boot
bcdedit /set hypervisorlaunchtype auto

# Docker Desktop WSL2 needs these two features
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All -NoRestart
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -All -NoRestart

# Leave the full Hyper-V role disabled unless you actually need Hyper-V Manager / Hyper-V VMs
# Leave Memory Integrity off unless you want Core Isolation back on

Restart-Computer
```

After reboot, start Docker Desktop, then verify Hyper-V mode:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
bcdedit /enum "{current}" | Select-String hypervisorlaunchtype
wsl -l -v
docker version
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" startvm "Ubuntu Development"
Select-String -Path "C:\Users\Administrator\VirtualBox VMs\Ubuntu Development\Logs\VBox.log" -Pattern "HMR3Init|Snail execution|NEM:"
```

Expected:

- `HypervisorPresent` = `True`
- `hypervisorlaunchtype` = `Auto`
- `docker-desktop` WSL distro can run
- `docker version` shows both client and server
- VM log shows NEM fallback because VT-x is not available

## Optional extras

These are not required for the basic switch, but they affect the same hypervisor:

| Setting | VT-x mode | Hyper-V / Docker mode |
| --- | --- | --- |
| `bcdedit /set hypervisorlaunchtype` | `off` | `auto` |
| Virtual Machine Platform | Disabled | Enabled |
| Windows Subsystem for Linux | Disabled | Enabled |
| Microsoft Hyper-V | Disabled | Disabled is enough for Docker Desktop |
| Windows Hypervisor Platform | Disabled | Optional |
| Memory Integrity / HVCI | Off | Can stay off |
| WSL / Docker Desktop | Stopped / unavailable | Running |

To turn Memory Integrity back on later:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" -Name "Enabled" -Value 1 -Type DWord
Restart-Computer
```

Memory Integrity can keep virtualization-based security active even when you are trying to reach a clean VT-x state.

## Common failures

**Docker says Virtual Machine Platform is not enabled**  
The PC is in VT-x mode. Switch to Hyper-V mode and reboot.

**VirtualBox says VT-x is not available, or the turtle / snail icon appears**  
The Windows hypervisor is on. Switch to VT-x mode and reboot if you want native VirtualBox speed.

**Ubuntu VM stays in Aborted-Saved after a mode change**  
The saved session was created under the other CPU mode. Discard the saved state and cold-boot.

**Features show DisablePending or EnablePending**  
The change is not finished. Reboot.

**`bcdedit` or `Enable-WindowsOptionalFeature` fails**  
PowerShell is not elevated. Re-run as Administrator.

## Quick choice

- Need the Ubuntu VM as fast as possible, and Docker can stay off: use **VT-x mode**.
- Need Docker Desktop on the Windows host: use **Hyper-V mode**.
- Need both at the same time: stay in **Hyper-V mode** and accept VirtualBox NEM / snail performance.
