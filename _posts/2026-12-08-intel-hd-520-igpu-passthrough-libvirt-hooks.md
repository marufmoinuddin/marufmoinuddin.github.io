---
layout: post
title: "Giving the Host's Own GPU to a Windows VM: Intel HD 520 Passthrough with libvirt, VFIO and Two Hook Scripts"
date: 2026-12-08
category: Virtualization
tags: [igpu-passthrough, vfio, libvirt, qemu, kvm, windows, virtualization, linux, homelab]
excerpt: "An integrated GPU is the host's own screen, so passing it to a VM means giving yours up. The libvirt hook pair that makes the round trip work — and what still hangs."
read_time: 23
---

A discrete graphics card is the easy case. You pull it from the host, hand it to QEMU, and the machine keeps running on the iGPU or the BMC. Nobody's screen goes dark.

The **integrated** GPU is the opposite problem. It *is* the screen. Detaching it does not degrade the host — it removes the host's ability to show you anything at all. If the handoff then goes wrong, you are sitting in front of a black laptop with no console and no error message, and the only remaining question is whether SSH still answers.

This post is about making that round trip work anyway: an Intel HD Graphics 520 in a Hasee X426, running on CachyOS, handed to a Windows guest called `igd-test` under libvirt and returned to the host without a reboot. It is also about the second, smaller problem that appears after the big one is solved — Windows driving the physical HDMI port but the monitor sitting there blank until someone unplugs the cable.

I want to be careful about one thing up front. **This is working, and it is not proven safe.** The automated cycle completed once with the host alive. Two hard hangs happened earlier in the same session around VM launch, the guest disk needed an automatic repair after a hard stop, and the kernel writes a burst of IOMMU faults on every start and every release whose cause I still cannot explain. A single clean run is weak evidence, and I am not going to dress it up as more than it is.

Everything below — hooks, scripts, failure log — is in the repository: **[marufmoinuddin/intel-hd-520-igpu-passthrough](https://github.com/marufmoinuddin/intel-hd-520-igpu-passthrough)**.

---

## 1. Why an Integrated GPU Is the Hard Case

Four things make the iGPU different from a PCIe card in a slot.

**It is the host's display.** The HD 520 drives the laptop panel and the HDMI port. The moment `i915` lets go, the console and the desktop are gone. You need a second path into the machine that does not depend on graphics — in this case wired Ethernet, because the Wi-Fi card is *also* passed to the guest and disappears at the same time.

**It is wired into the platform.** The GPU reads a firmware region called the OpRegion through ACPI, and its HDMI audio does not live on the GPU at all — it lives in the chipset's audio controller at `00:1f.3`. That second fact is why HDMI audio never worked here, and section 5 explains why it cannot work.

**The driver does not expect to leave.** `i915` tears down an enormous amount of state when it unbinds. It warns about it — `audio power refcount 1 after unbind` — and a messy unbind can leave the hardware in a state that faults later. On this machine it does fault later, every cycle, with DMAR errors I will show you in section 11.

**The guest needs help to drive the physical port.** QEMU has Intel-specific options (`x-igd-lpc`, `x-igd-opregion`, `x-igd-legacy-mode`) plus a GOP ROM so the guest firmware can initialise the device and send a picture out of the real HDMI connector rather than a synthetic one.

None of this is impossible. All of it means the failure modes are worse than the discrete-GPU case, because the host cannot tell you what went wrong.

---

## 2. The Machine and the Stack

| Item | Value |
| --- | --- |
| Machine | Hasee X426 (SKYBAY), BIOS 5.11 dated 12/15/2016 |
| GPU passed through | Intel HD Graphics 520, Skylake-U GT2, `00:02.0`, `8086:1916` |
| Host OS and kernel | CachyOS, kernel `7.3.7-2-cachyos` |
| Virtualisation | libvirt 12.10.0, QEMU, virt-manager |
| Guest | Windows LTSC, OVMF UEFI, i440fx machine, VirtIO disk |
| Guest VM | `igd-test` (a second VM, `win10-igd`, exists and stays untouched) |
| Wi-Fi | Intel Wireless 3160 at `01:00.0`, also passed through (`managed='yes'`) |
| Wired network | Realtek `r8169`, interface `enp2s0` |
| GOP ROM | `/usr/share/vgabios/SKL_CML_GOPv9_igd.rom` |

Two platform details matter more than they look.

The BIOS reports a **bad RMRR range** — `0x8d800000-0x8fffffff` — on *every* boot, including clean ones. That is exactly where graphics memory gets reserved, which makes a firmware bug a plausible contributor to the IOMMU faults. Plausible is not confirmed: the same message appears on boots where nothing goes wrong.

The kernel command line already carries `iommu=pt`. I made no further boot-parameter changes, deliberately. There is a real temptation, once DMAR faults appear, to start rewriting the kernel command line and modprobe configuration until *something* changes. That path is how you end up unable to boot a machine whose only console is a graphical one.

---

## 3. Three Ideas That Explain Almost Everything

### 3.1 A PCI device has exactly one driver

To give a device to QEMU, the host driver must let go and `vfio-pci` must take over, because QEMU talks to hardware through VFIO. `00:02.0` is either on `i915` or on `vfio-pci`. Never both, never neither for long.

The whole procedure is: unbind `i915`, make sure `vfio-pci` grabs it, start the VM, and do the reverse afterwards.

### 3.2 `managed='yes'` versus `managed='no'`

In the VM's `<hostdev>` element, this one attribute decides who performs the handoff:

- `managed='yes'` — libvirt detaches the device when the VM starts and reattaches it when the VM stops. Convenient, and it crashed this host.
- `managed='no'` — libvirt touches nothing. Whoever starts the VM must have already moved the device to `vfio-pci`. That "whoever" is a hook.

This machine runs `managed='no'` not out of preference but out of evidence: with `managed='yes'`, starting the VM after a host reboot took the host down.

### 3.3 Hooks are synchronous, and that constrains what they may do

libvirt runs `/etc/libvirt/hooks/qemu`, which dispatches to the scripts in `/etc/libvirt/hooks/qemu.d/`. Two events matter:

- `prepare begin` — before the guest is started.
- `release end` — after libvirt has released the guest's resources.

libvirt **waits** for the hook to exit. That gives you a very useful power: a non-zero exit aborts the VM start. It also imposes a hard rule — a hook must never call back into libvirt. No `virsh nodedev-detach`, no `virsh start`, nothing. libvirt is waiting on the hook; the hook would be waiting on libvirt. Deadlock, with your GPU half-detached and your screen already dark.

So the hooks here write directly to `/sys/bus/pci`: `driver_override`, the per-driver `unbind` file, and `drivers_probe`.

---

## 4. Wiring the VM

Only the GPU-relevant settings are listed, but they are the ones that matter.

- **Firmware:** OVMF, `pc-i440fx`, UEFI loader, no Secure Boot.
- **iGPU:** `<hostdev mode='subsystem' type='pci' managed='no'>` for `0000:00:02.0`, alias `ua-igd`, GOP ROM as `romfile`, `rombar` on.
- **QEMU overrides** on that alias: `x-igd-lpc=true`, `x-igd-legacy-mode=off`, `x-igd-opregion=true`. QEMU logs `OpRegion detected on Intel display 1916` when they take effect — that log line is the cheapest possible confirmation that the guest is being told about the platform data.
- **Primary display:** a virtual QXL with SPICE, kept permanently as the recovery console. This is not decoration. When HDMI misbehaves, SPICE is how you get into Windows at all.
- **Wi-Fi:** `01:00.0` as a second hostdev, `managed='yes'` — libvirt detaches this one itself, because a dropped wireless NIC cannot blank your screen.
- **Memory:** 1.5 GiB for the test. The host is RAM-constrained.
- **Disk:** `/var/lib/libvirt/images/igd-test.qcow2` on VirtIO.

The fragment, as it appears in `virsh dumpxml --inactive igd-test`:

```xml
<hostdev mode='subsystem' type='pci' managed='no'>
  <driver name='vfio'/>
  <source>
    <address domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
  </source>
  <alias name='ua-igd'/>
  <rom bar='on' file='/usr/share/vgabios/SKL_CML_GOPv9_igd.rom'/>
</hostdev>
```

**The trap I walked into:** a copy of the XML pasted around during the session had no Wi-Fi hostdev and 4 GiB of memory. It did not match the live definition. If I had `virsh define`d that copy to "fix" the GPU entry, I would have silently dropped the Wi-Fi passthrough and changed the memory, then spent an hour wondering why the network behaved differently.

Export the live definition and edit *that*:

```bash
sudo virsh -c qemu:///system dumpxml --inactive igd-test > /tmp/igd-test.xml
```

### Why HDMI audio stays broken

Windows needs the chipset audio controller `00:1f.3` to put sound on the HDMI link. When it was added to the VM, the VM refused to start:

```
group 9 is not viable
```

IOMMU group 9 contains `00:1f.3` together with host-owned SMBus and instrumentation functions. VFIO will only pass a group whose members can all be released, and releasing those would take chipset functions away from CachyOS. Passing the whole group was not attempted — that is the kind of change that turns a working laptop into a brick with a nice kernel log.

The workaround is unglamorous: a USB audio adapter passed to the guest, or the monitor's 3.5 mm input.

---

## 5. The Handoff Lifecycle

Four phases, and one asymmetry that matters more than any other detail.

```
  [ idle ]
     │  virsh start igd-test          (wired SSH only)
     ▼
  [ detach hook — prepare begin ]     i915 → vfio-pci
     │
     ├── bind verified ──► [ running ]  Windows drives the physical HDMI port
     │                        │
     │                        ├── normal shutdown ──► [ reattach hook — release end ]
     │                        │                         vfio-pci → i915, host display back
     │                        │
     │                        └── forced stop / crash ─► GPU stranded on vfio-pci
     │                                                    reboot, or reattach by hand
     │
     └── bind failed ──► hook exits non-zero ──► libvirt refuses the start
                                                  GPU untouched, still on i915
```

**Idle.** `i915` owns `00:02.0`, the desktop runs on the iGPU, `igd-test` is shut off.

**Start.** From wired SSH: `virsh start igd-test`. libvirt fires `prepare begin`. The detach hook loads `vfio-pci`, sets `driver_override`, unbinds `i915`, writes to `drivers_probe` so `vfio-pci` binds, then **re-reads the driver symlink and refuses the start if it is not `vfio-pci`**. The host display goes dark at this point — that is expected, not a symptom. libvirt then detaches the Wi-Fi card, QEMU opens the GPU, resets it, boots OVMF.

**Running.** Windows drives the physical HDMI port. The host is reachable over Ethernet only.

**Stop.** Normal shutdown from inside Windows. libvirt fires `release end` with reason `shutdown`. The reattach hook loads `i915`, checks that its `bind` file is writable, clears `driver_override`, unbinds `vfio-pci`, binds `i915`, and verifies. The desktop may need `systemctl restart display-manager` to notice the re-created DRM device.

**The asymmetry:** a forced stop (`virsh destroy`), a guest crash or a failed start does **not** trigger the reattach logic. That is a design decision, not an oversight. If the GPU is in an unknown state, a blind rebind is how you collect the second hard hang. Recovery in those cases is a reboot.

---

## 6. The Two Hooks

Both live in `/etc/libvirt/hooks/qemu.d/`, root-owned, mode `0755`. The numeric prefixes are load order; `50` must be the detach.

### 6.1 Detach, at `prepare begin`

```bash
#!/bin/bash
set -eu

VM_NAME=${VM_NAME:-igd-test}
GPU=${GPU:-0000:00:02.0}

# libvirt invokes: <hook> <vm-name> <operation> <sub-operation>
[[ ${1-} == "$VM_NAME" && ${2-} == prepare && ${3-} == begin ]] || exit 0

pci=/sys/bus/pci
dev=$pci/devices/$GPU

[[ -d $dev ]] || {
    printf 'igd-detach: %s is not present; refusing to start\n' "$GPU" >&2
    exit 1
}

modprobe vfio-pci

cur=$(readlink "$dev/driver" 2>/dev/null || true)
cur=${cur##*/}

if [[ $cur != vfio-pci ]]; then
    printf 'vfio-pci\n' > "$dev/driver_override"
    [[ -z $cur ]] || printf '%s\n' "$GPU" > "$pci/drivers/$cur/unbind"
    printf '%s\n' "$GPU" > "$pci/drivers_probe"
fi

cur=$(readlink "$dev/driver" 2>/dev/null || true)
[[ ${cur##*/} == vfio-pci ]] || {
    printf 'igd-detach: %s is not on vfio-pci after detach; refusing to start\n' "$GPU" >&2
    exit 1
}
```

Read the last block again, because it is the most important five lines in the whole setup. If the bind did not take, the hook exits non-zero and **libvirt refuses to start the VM**. That converts a likely host hang into a clean error message on a machine you can still SSH into.

### 6.2 Reattach, at `release end`

```bash
#!/bin/bash
set -eu

VM_NAME=${VM_NAME:-igd-test}
GPU=${GPU:-0000:00:02.0}

[[ ${1-} == "$VM_NAME" && ${2-} == release && ${3-} == end ]] || exit 0
# Only reattach after a normal guest shutdown.
[[ ${4-} == shutdown ]] || exit 0

pci=/sys/bus/pci
dev=$pci/devices/$GPU

driver=$(readlink "$dev/driver" 2>/dev/null) || exit 0
[[ ${driver##*/} == vfio-pci ]] || exit 0

modprobe i915
[[ -w $pci/drivers/i915/bind ]] || {
    printf 'igd-reattach: i915 bind unavailable; leaving %s on vfio-pci\n' "$GPU" >&2
    exit 1
}

printf '\n' > "$dev/driver_override"
printf '%s\n' "$GPU" > "$pci/drivers/vfio-pci/unbind"
printf '%s\n' "$GPU" > "$pci/drivers/i915/bind"

driver=$(readlink "$dev/driver")
[[ ${driver##*/} == i915 ]]
```

Note what it does *not* do: it does not race the graphics stack, it does not restart the display manager, and it does not run when the reason is anything other than `shutdown`. The hook's job is to get the device back onto `i915`; getting your desktop back is a separate, deliberate action.

### 6.3 Installing them

The repository has an installer that bakes your VM name and PCI address into both scripts, syntax-checks the result, and verifies the substitution actually landed:

```bash
sudo ./install.sh --vm igd-test --gpu 0000:00:02.0 --dry-run   # show, change nothing
sudo ./install.sh --vm igd-test --gpu 0000:00:02.0             # install
sudo ./install.sh --vm igd-test --uninstall                    # remove
```

Two details it handles that are easy to get wrong by hand: it refuses a malformed PCI address or VM name before writing anything, and it only chowns when it is genuinely root, so a test install into a scratch directory does not leave you with a half-installed pair of hooks and a silent `set -e` exit. (I found that one by running it.)

---

## 7. The Manual Path

Automation is only trustworthy if you can do the same steps by hand and watch them. This is also the recovery path when a hook refuses a start.

**Before you begin.** Save your work. Use wired SSH from another device. Open a second pane:

```bash
sudo journalctl -kf
```

Confirm you are on Ethernet, not Wi-Fi — `wlan0` is about to vanish:

```bash
echo "$SSH_CONNECTION"                            # third value must match enp2s0's address
ip -br addr show enp2s0
sudo virsh -c qemu:///system domstate igd-test    # expect: shut off
lspci -nnk -s 00:02.0                             # expect: Kernel driver in use: i915
```

**Detach and verify:**

```bash
sudo virsh -c qemu:///system nodedev-detach pci_0000_00_02_0
lspci -nnk -s 00:02.0                            # must say vfio-pci
sudo journalctl -k --since "3 minutes ago" --no-pager | grep -Ei 'DMAR|fault|i915|vfio'
```

Expect exactly one `i915` warning from this step — `audio power refcount 1 after unbind`. Stop if the command hangs, SSH drops, or new DMAR lines appear *before* the VM has started. Those are the three signals that say "do not continue".

**Start:**

```bash
sudo virsh -c qemu:///system start igd-test
```

**Return it:** shut Windows down normally, then either trust the reattach hook or reboot. Before the hooks existed, a reboot was the *only* return path that had ever been tested.

---

## 8. The Guest Side: Making the Picture Come Back

With the host half working, a smaller and much more annoying problem showed up. After a Windows restart, the monitor sometimes stayed blank until the HDMI cable was physically replugged. The guest had the right driver, the Intel device reported `Status: OK`, and the picture arrived only after a manual kick.

The manual kick is <kbd>Win</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, which tells Windows to re-initialise the graphics stack. Two scheduled tasks replace pressing it by hand.

| Task | Runs as | Fires | Works at the sign-in screen? |
| --- | --- | --- | --- |
| Restart Intel HD 520 at Startup | SYSTEM | 30 s after Windows starts | **Yes** |
| Refresh Display at Logon | your account | 15 s after sign-in | No |

The logon task needs a desktop session, so it cannot help while the sign-in screen is blank. The startup task runs as SYSTEM before anyone signs in, which is exactly why both exist instead of just the prettier one.

### 8.1 Restarting the adapter, safely

`pnputil /restart-device` takes an instance ID, so a wrong variable means restarting the wrong device. The script refuses to act unless exactly one display adapter matches the HD 520's PCI ID (`PCI\VEN_8086&DEV_1916`):

```powershell
$gpu = @(Get-PnpDevice -PresentOnly -Class Display |
         Where-Object { $_.InstanceId -like 'PCI\VEN_8086&DEV_1916*' })
if ($gpu.Count -ne 1) {
    throw "Expected exactly one Intel HD 520; found $($gpu.Count). Nothing restarted."
}
pnputil.exe /restart-device "$($gpu[0].InstanceId)"
```

The monitor may go black for a moment while that runs. **Register the task only if the picture comes back.** The repository script enforces that workflow by making the hand test a separate run:

```powershell
.\Register-StartupGpuRestart.ps1 -RestartNow   # restart once, register nothing
.\Register-StartupGpuRestart.ps1               # register, only after the picture returned
```

### 8.2 Pressing the shortcut from a script

Four `keybd_event` calls, down in order and up in reverse:

```powershell
Add-Type -Namespace Win32 -Name Keys -MemberDefinition @'
[DllImport("user32.dll")] public static extern void keybd_event(byte bVk, byte bScan, uint dwFlags, UIntPtr dwExtraInfo);
'@
$LWIN = 0x5B; $CTRL = 0x11; $SHIFT = 0x10; $B = 0x42; $KEYUP = 0x2
foreach ($k in $LWIN, $CTRL, $SHIFT, $B) { [Win32.Keys]::keybd_event($k, 0, 0, [UIntPtr]::Zero) }
Start-Sleep -Milliseconds 100
foreach ($k in $B, $SHIFT, $CTRL, $LWIN) { [Win32.Keys]::keybd_event($k, 0, $KEYUP, [UIntPtr]::Zero) }
```

Test it in a normal desktop PowerShell window. If the screen flickers the way the real shortcut makes it flicker, it works. If nothing happens, skip the logon task entirely — an inert scheduled task that runs every logon is worse than no task, because it makes you believe the problem is handled.

The registration itself:

```powershell
$me = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$action = New-ScheduledTaskAction -Execute 'powershell.exe' `
    -Argument '-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File C:\Scripts\Refresh-Display.ps1'
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $me
$trigger.Delay = 'PT15S'
$principal = New-ScheduledTaskPrincipal -UserId $me -LogonType Interactive -RunLevel Limited
Register-ScheduledTask -TaskName 'Refresh Display at Logon' `
    -Action $action -Trigger $trigger -Principal $principal
```

`Interactive` + `Limited` is deliberate: a simulated keystroke needs the desktop session, and nothing here needs elevation.

### 8.3 Checking it actually ran

```powershell
Get-ScheduledTaskInfo -TaskName 'Restart Intel HD 520 at Startup'
Get-ScheduledTaskInfo -TaskName 'Refresh Display at Logon'
```

`LastTaskResult` is the field that matters. `0` means it ran and exited cleanly — and if the screen was still blank at that moment, the GPU was simply not ready, so re-register with a longer delay (`PT60S`). A non-zero result means the script itself failed and the delay is not your problem.

**Honesty note:** both tasks were written during this session and neither has been exercised on the VM yet. The hand-test gate above exists precisely because of that.

---

## 9. What We Ruled Out the Hard Way

The working configuration was not designed. It was the last thing standing after a series of failures, and the order matters because each one eliminated something.

| Stage | What happened | What it ruled out |
| --- | --- | --- |
| Boot-time binding | A `vfio-igd.conf` that bound the GPU to `vfio-pci` at boot stalled the boot. Recovered from an ISO; moving the file back let it boot. | Binding at boot is not safe here as configured. The file stays disabled, and the boot-time load order was never verified. |
| First live handoff | With `managed='yes'`, starting the VM logged an `i915` warning and a DMA fault, then the host connection was lost. | The live unbind is the risky step. |
| QXL/SPICE only | A VM with virtual graphics alone booted fine. | Firmware, disk and remote console are independent of the iGPU. |
| iGPU with ROM | QEMU detected the OpRegion; Windows reported the HD 520 `Status: OK` once the Intel driver was installed; HDMI later showed Windows. | The ROM and `x-igd-*` options work. |
| Monitor after restart | After a Windows restart the panel stayed blank until the cable was replugged. | A guest-side nuisance, not a host fault. |
| HDMI audio | Adding `00:1f.3` stopped the VM from starting. | Native HDMI audio is blocked by IOMMU grouping. |
| Reboot then start | With `managed='yes'`, the first start after a host reboot **crashed the host**. | libvirt's automatic handoff is not safe here. Reverted to `managed='no'`. |
| Manual detach | `virsh nodedev-detach` completed cleanly, one `i915` warning. A later start still hung the host once. | Detach alone is survivable; the launch is the trigger. |
| Disk check | QEMU rebuilt refcounts in the qcow2 on the next start. | Hard stops damage image metadata. |
| Hooks | Guard, then detach + reattach hooks. | 02:32: first fully automated cycle with the host alive. |

### The last successful runs

```
02:26:49  manual detach: i915 unbind, warning, GPU on vfio-pci, no faults
02:27:44  VM running
02:29:37  several DMAR faults at address 0x0
02:29:38  reattach hook rebinds i915 — display works afterwards
02:32:15  automated start: detach hook moves the GPU, DMAR faults at start
02:33:01  shutdown: DMAR faults, then reattach hook rebinds i915
```

That is the whole evidence base: **one** automated start-shutdown cycle that ended with a working host.

---

## 10. The Risks We Are Still Living With

**DMAR faults on every cycle.** The kernel logs `DMA Write` faults from `00:02.0` at address `0x0`, reason `0x02` — "Present bit in context entry is clear" — around start, around resets, and around release. The host survived them every time in these runs. The cause is unknown. The bad RMRR range is the leading candidate and remains unconfirmed.

**The `i915` cleanup warning.** On a manual unbind the log shows `audio power refcount 1 after unbind` plus a warning from `intel_runtime_pm_driver_release`. The hypothesis is that `snd_hda_intel` / `snd_hda_codec_intelhdmi` still hold a power reference when `i915` unbinds. The hook-driven detach did not log it in its single run — one run proves nothing. Unloading the HDMI audio modules before detaching is an untested idea, and I am not going to test it casually on a machine that can only be recovered by reboot.

**Intermittent hard hangs.** Two crashes, both around VM launch, neither reproducible on demand. The trouble with intermittency at this severity is that a clean run is *not* evidence of a fix. It is evidence that the coin landed heads.

**Disk integrity.** Hard stops damage qcow2 metadata; this VM needed an automatic repair once and had its refcounts rebuilt once. Back the image up before experiments:

```bash
sudo qemu-img check /var/lib/libvirt/images/igd-test.qcow2
```

**Wi-Fi is gone while the VM runs.** `01:00.0` belongs to the guest. Any session over `wlan0` dies at the same moment the screen goes dark. Wired SSH is not a preference here, it is the only survivable option.

**No automatic recovery after abnormal stops.** After `virsh destroy`, a guest crash or a failed start, the GPU sits on `vfio-pci` and the host has no display until you reboot or reattach by hand. The reattach hook deliberately does not guess.

**The desktop may not follow.** After reattach, the graphics device registers under a new DRM minor and a running desktop session may not pick it up. `sudo systemctl restart display-manager` fixes it and ends your graphical session, so save first.

**Kernel and driver updates can change all of this.** The host runs a very recent CachyOS build. Every kernel bump is a new experiment.

---

## 11. Troubleshooting: Symptom to Action

| Symptom | Likely meaning | What to do |
| --- | --- | --- |
| `start` fails: "is not on vfio-pci after detach; refusing to start" | The detach hook ran but the bind failed. | Read `journalctl -k` for the reason. Do not retry in a loop. Reboot if the GPU looks wedged. |
| `start` fails *after* the hook succeeded | QEMU failed; the GPU is left on `vfio-pci`. | Check `/var/log/libvirt/qemu/igd-test.log`, then reboot or reattach by hand. |
| "bound to i915, not vfio-pci; refusing to start" | The old guard hook is still installed. | Use the detach hook, or detach manually first. |
| Monitor black after Windows shutdown, SSH works | `i915` is back but the desktop is still on the old device. | `sudo systemctl restart display-manager`, or reboot. |
| GPU still on `vfio-pci` after shutdown | Reattach hook missing, not executable, or skipped (forced stop / crash). | `ls -l /etc/libvirt/hooks/qemu.d/` and `virsh domstate igd-test --reason`. Reboot to recover. |
| Host frozen | Hard hang during start. | Wait a minute; try Magic SysRq (`s`, `u`, `b`); otherwise hold power. Afterwards inspect `sudo journalctl -k -b -1 --no-pager \| tail -n 80`. |
| Windows boots, HDMI shows nothing | ROM or guest driver issue, or the panel needs a refresh. | Use SPICE; check the device status in Windows; replug HDMI or use the guest-side tasks from section 8. |
| Windows asks for repair / disk errors | qcow2 or NTFS damage from a hard stop. | Shut down, `qemu-img check`, restore from backup if needed. |
| New hook not picked up | libvirt has not noticed it. | Restart `libvirtd` with the VM off. |

The general principle in that table: **when the screen is dark, SSH is the only truth.** `lspci -nnk -s 00:02.0` tells you which driver owns the device; `virsh domstate igd-test --reason` tells you why libvirt thinks the VM stopped. Everything else is inference.

---

## 12. Where This Goes Next

The honest list, in the order I would do it:

1. **Repeat the cycle several times.** The earlier crashes were intermittent; one clean run is not a result.
2. **Test after a host reboot.** That specific sequence — reboot, then first start — is the one that crashed before.
3. **Capture the next DMAR fault properly.** If a fault coincides with a real problem, save the exact line and compare the address against `0x8d800000-0x8fffffff`.
4. **Decide about the display manager.** If a restart is needed after every shutdown, adding a non-blocking restart to the reattach hook is tempting — and it ends the desktop session every time, so it needs a decision, not a commit.
5. **Try unloading the HDMI audio modules before detach.** Deliberate experiment only, wired SSH, no other work in flight.
6. **Verify the guest tasks end-to-end** — the hand test first, then a scheduled run, then `LastTaskResult`.
7. **Leave alone:** the disabled `vfio-igd.conf`, the `win10-igd` VM, the boot parameters.

There is a pattern in that list. Almost everything still open is about *repetition* — doing the thing that worked twenty more times to find out whether it actually works. A configuration that survives one cycle on a laptop where the screen goes dark during the test is a configuration with exactly one data point.

---

## 13. The Repository

Everything in this post is at **[github.com/marufmoinuddin/intel-hd-520-igpu-passthrough](https://github.com/marufmoinuddin/intel-hd-520-igpu-passthrough)**:

```
docs/01-igpu-passthrough.md              background, VM config, failure log, risks, troubleshooting
docs/02-hdmi-refresh-at-startup.md       the two guest tasks, in detail
hooks/50-igd-detach                      prepare begin: i915 → vfio-pci, refuses on failure
hooks/90-igd-reattach                    release end (shutdown only): vfio-pci → i915
install.sh                               --vm / --gpu / --dry-run / --uninstall
guest/Refresh-Display.ps1                sends Win+Ctrl+Shift+B
guest/Register-StartupGpuRestart.ps1     SYSTEM task at boot, restarts the adapter
guest/Register-LogonRefresh.ps1          user task at logon, sends the shortcut
```

It is MIT-licensed and it is a record of an experiment on one laptop, not a supported configuration.

If you take one thing from this post, let it be the shape of the safety, not the commands: **`managed='no'` plus a hook that refuses to let the VM start on a failed detach, plus a reattach that only runs after a clean shutdown.** Everything else is configuration. Those three decisions are what keep the failure on the side of "the VM didn't start" instead of "the host is gone and I am looking at a black screen".
