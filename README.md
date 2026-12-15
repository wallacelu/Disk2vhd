
<div align="center">

<!-- Disk-shaped banner (cylinder) -->
<img src="https://capsule-render.vercel.app/api?type=cylinder&color=gradient&height=230&section=header&text=Disk2vhd&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Turn%20a%20running%20PC%20into%20a%20virtual%20disk&descAlignY=62&descSize=20" width="100%" alt="Disk2vhd" />

<!-- Typing tagline -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=22D3EE&center=true&vCenter=true&width=660&height=45&lines=No+reboot.+No+install.+No+cost.;Snapshot+it+now%2C+boot+it+in+Hyper-V+later.;Your+old+PC+as+a+single+.vhdx+file.;P2V+in+one+click." alt="Typing animation" />

<br>

<!-- Conversion pipeline -->
<img src="https://img.shields.io/badge/🖥️_LIVE_WINDOWS-0F172A?style=for-the-badge" alt="Live Windows" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/📸_VSS_SNAPSHOT-0369A1?style=for-the-badge" alt="VSS snapshot" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/💿_.VHDX_FILE-0078D4?style=for-the-badge" alt="VHDX file" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/🧊_HYPER--V_VM-06B6D4?style=for-the-badge" alt="Hyper-V VM" />

<br><br>

<!-- CTAs -->
<a href="https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_FROM_MICROSOFT-0078D4?style=for-the-badge&labelColor=0F172A&logoColor=white" height="52" alt="Download from Microsoft" />
</a>
&nbsp;
<a href="https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi">
  <img src="https://img.shields.io/badge/📘_SYSINTERNALS_DOCS-0F172A?style=for-the-badge&labelColor=0F172A&logoColor=white" height="52" alt="Sysinternals docs" />
</a>

<br><br>

<!-- Trust strip -->
<img src="https://img.shields.io/badge/✓_Free-16A34A?style=flat-square" alt="Free" />
<img src="https://img.shields.io/badge/✓_Portable_single_EXE-16A34A?style=flat-square" alt="Portable" />
<img src="https://img.shields.io/badge/✓_Signed_by_Microsoft-16A34A?style=flat-square" alt="Signed by Microsoft" />
<img src="https://img.shields.io/badge/✓_GUI_+_CLI-16A34A?style=flat-square" alt="GUI and CLI" />
<img src="https://img.shields.io/badge/✓_Works_while_Windows_runs-16A34A?style=flat-square" alt="Works on a live system" />

<br><br>

<!-- Platform strip -->
<img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
<img src="https://img.shields.io/badge/Sysinternals-0F172A?style=for-the-badge" alt="Sysinternals" />
<img src="https://img.shields.io/badge/Hyper--V-06B6D4?style=for-the-badge" alt="Hyper-V" />
<img src="https://img.shields.io/badge/VHD_%2F_VHDX-0369A1?style=for-the-badge" alt="VHD and VHDX" />

</div>

<p align="center">▰▰▰▰▰▰▱▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▱▰▰▰▰▰▱▰▰▰▰▰▰</p>

<!-- Terminal window mock -->
<div align="center">

<img src="https://img.shields.io/badge/●-FF5F56?style=flat-square" alt="close" /><img src="https://img.shields.io/badge/●-FFBD2E?style=flat-square" alt="minimize" /><img src="https://img.shields.io/badge/●-27C93F?style=flat-square" alt="maximize" />&nbsp;<img src="https://img.shields.io/badge/Administrator:_Command_Prompt-1E293B?style=flat-square" alt="Command prompt" />

</div>

```text
C:\> disk2vhd * D:\vhd\workstation.vhdx

  Taking a point-in-time snapshot ......... done
  Writing virtual disk .................... in progress
  Your PC stays usable the whole time.

C:\> dir D:\vhd
  workstation.vhdx          <- boot it in Hyper-V, mount it, convert it
```

<div align="center">

<sub>Illustrative — the real tool's output text differs. The command syntax is real: <code>disk2vhd &lt;drive: [drive:]...|*&gt; &lt;vhdfile&gt;</code></sub>

</div>

<p align="center">▰▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▰</p>

## 💿 01 · The 20-second pitch

> *You have a physical Windows machine and you want it as a VM — without shutting it down, buying software, or booting a rescue disk.*

| I want to… | Disk2vhd gives me… |
|---|---|
| 🖥️ **Move an old PC into a VM** | A `.vhdx` of its disks that Hyper-V can attach and boot |
| 🧪 **Test an update on a real-world machine** | A throwaway copy to break instead of the original |
| 📂 **Pull files off a dead-ish install** | A virtual disk you can mount read-only and browse |
| 🏢 **Keep a snapshot of a server before a risky change** | A point-in-time image taken while the server keeps serving |
| 🧳 **Carry a tool, not an installer** | One portable EXE — copy to a USB stick and run |
| ⌨️ **Script it** | A command line: drive letters (or `*`) + output file |

<p align="center">▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 📸 02 · How it works

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant D as Disk2vhd
    participant V as Volume Shadow Copy (VSS)
    participant W as Running Windows
    participant F as .vhdx file

    You->>D: Pick volumes and an output path
    D->>V: Request a point-in-time snapshot
    V-->>D: Snapshot ready
    Note over W: Keeps running. You keep working.
    D->>F: Read the frozen snapshot, write the virtual disk
    F-->>You: Attach it, boot it, or convert it
```

The image is built from a **frozen snapshot**, not from files that keep changing underneath it. That is why it is safe to capture the disk Windows is currently running from.

<p align="center">▰▰▰▰▱▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⬇️ 03 · Download

<div align="center">

<a href="https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi">
  <img src="https://img.shields.io/badge/⬇_GET_DISK2VHD-0078D4?style=for-the-badge&labelColor=0F172A&logoColor=white" alt="Get Disk2vhd" height="56" />
</a>

<sub>It is free. There is no reason to download it from anywhere except Microsoft.</sub>

</div>

<br>

| What | Where | Price |
|---|---|---|
| **Disk2vhd** (ZIP from the official page) | [Microsoft Learn — Sysinternals](https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi) | **Free** |
| **Run directly from the web** | [live.sysinternals.com](https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi) | **Free** |
| **Whole toolbox** (Process Explorer, Autoruns, …) | [Sysinternals Suite](https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi) | **Free** |
| **Hyper-V documentation** | [Microsoft Learn — Virtualization](https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi) | — |

> [!NOTE]
> Page paths on Microsoft's site get reorganized from time to time. If a link above redirects, search for **"Disk2vhd Sysinternals"** on learn.microsoft.com — the official page is always the first-party one.

<p align="center">▰▰▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🚀 04 · Your first conversion

```mermaid
journey
    title Your first physical-to-virtual conversion
    section Prepare
      Download from Microsoft: 5: You
      Plug in an external drive for the output: 4: You
    section Capture
      Tick the volumes and press Create: 5: You
      Keep working while it runs: 5: You, Windows
    section Use
      Attach the VHDX to Hyper-V: 4: You
      Boot your old PC as a VM: 5: You
```

| Step | What to do |
|---|---|
| **1** | Unzip, then run `Disk2vhd` **as administrator** |
| **2** | Choose an output file on a **different physical disk** than the one you are capturing |
| **3** | Tick every volume you need — **including the small system / EFI / "System Reserved" ones**, otherwise the VM will have no boot partition |
| **4** | Keep **Use Vhdx** and **Use Volume Shadow Copy** ticked, then press **Create** |
| **5** | Wait, then attach the file to a VM (see chapter 07) |

<p align="center">▰▰▰▱▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⌨️ 05 · Cheat sheet

<details open>
<summary><strong>Command line</strong></summary>

<br>

```bat
:: Capture every volume on every disk
disk2vhd * D:\vhd\snapshot.vhdx

:: Capture only C: and D:
disk2vhd C: D: E:\vhd\two-drives.vhdx
```

Run from an **elevated** prompt. The output extension (`.vhd` / `.vhdx`) selects the format.

</details>

<details>
<summary><strong>GUI options (labels may vary slightly between versions)</strong></summary>

<br>

| Option | What it does | Recommendation |
|---|---|---|
| **Volumes to include** | Which volumes go into the image | Include boot / EFI / reserved volumes too |
| **VHD file name** | Output path | Put it on another physical disk |
| **Use Vhdx** | Writes `.vhdx` instead of `.vhd` | **On** unless the target hypervisor needs `.vhd` |
| **Use Volume Shadow Copy** | Captures a consistent snapshot | **On** |
| **Prepare for use in Virtual PC** | Legacy Virtual PC compatibility | Off — only for the old Virtual PC |

</details>

<p align="center">▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⚖️ 06 · VHD or VHDX?

| | **.vhd** | **.vhdx** |
|---|---|---|
| Maximum size | ~2 TB (2040 GB) | Up to 64 TB |
| Power-loss resilience | Basic | Better — built-in protection against corruption |
| Hyper-V | Gen 1 and Gen 2 | Windows 8 / Server 2012 and newer |
| Older tools | Wider compatibility | Not supported by Windows Server 2008 R2 Hyper-V |
| **Pick it when…** | Target software only knows VHD | Everything else (default choice) |

<p align="center">▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🧊 07 · After the capture

### Boot it in Hyper-V

| Source machine boots with… | Create the VM as… |
|---|---|
| **BIOS / MBR** | **Generation 1** |
| **UEFI / GPT** | **Generation 2** |

Choose **"Use an existing virtual hard disk"** and point it at your `.vhdx`. A wrong generation is the most common reason a freshly converted VM will not boot.

### Browse files without a VM

```powershell
# Mount read-only, browse in Explorer, then dismount
Mount-VHD -Path D:\vhd\snapshot.vhdx -ReadOnly
Dismount-VHD -Path D:\vhd\snapshot.vhdx
```

Or use **Disk Management → Action → Attach VHD**.

### Convert it for another hypervisor

```powershell
# Switch between fixed and dynamic, or VHD <-> VHDX (Hyper-V PowerShell module)
Convert-VHD -Path D:\vhd\snapshot.vhdx -DestinationPath D:\vhd\snapshot-fixed.vhd -VHDType Fixed
```

```bash
# VMware / KVM / VirtualBox users
qemu-img convert -p -O vmdk  snapshot.vhdx snapshot.vmdk
qemu-img convert -p -O qcow2 snapshot.vhdx snapshot.qcow2
```

> [!TIP]
> Moving a Windows image to a different hypervisor usually means the guest needs that platform's drivers. Install the integration tools (or VirtIO drivers for KVM) after the first boot.

<p align="center">▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▰▰▰▰</p>

## ⚠️ 08 · Gotchas worth knowing

> [!WARNING]
> **Never run the original and the VM at the same time on one network.** They share the same computer name, IP configuration and machine identity. Change the VM's name and network settings before it goes online, or keep it isolated.

> [!IMPORTANT]
> **The image contains everything on the disk** — documents, saved passwords, tokens, browser data. Even if the source volume uses BitLocker, treat the resulting `.vhdx` as readable data. Store it on encrypted storage and delete copies you no longer need.

> [!CAUTION]
> **Disk2vhd is a conversion tool, not a backup system.** There is no schedule, no retention, no restore wizard. If you need ongoing backups, use a proper backup product and use Disk2vhd for one-off conversions.

| Situation | What to expect |
|---|---|
| Output on the same disk you capture | Slow and can run out of space — use another physical disk |
| Windows reactivation prompt in the VM | Normal after a hardware change; licensing rules still apply |
| Boot loops or "inaccessible boot device" | Wrong VM generation, or the boot / EFI volume was not captured |
| Partitions Windows doesn't mount (e.g. Linux ext4) | Generally not captured — use a sector-level imaging tool for those |
| Applications with their own database engines | A snapshot is point-in-time; check that application's VSS support if you need transactional consistency |

<p align="center">▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🆚 09 · Disk2vhd vs the alternatives

<sub>Qualitative comparison. Third-party product availability and licensing change — check each vendor.</sub>

| | **Disk2vhd** | **Backup agent with VM restore** | **Converter-style tools** | **`dd` + `qemu-img`** |
|---|---|---|---|---|
| Price | ✅ Free | ⚠️ Usually paid / tiered | ⚠️ Varies | ✅ Free |
| Works on a running Windows | ✅ | ✅ | ✅ | ❌ Boot another OS first |
| Install needed | ✅ None | ❌ Agent install | ❌ Install | ✅ None, but live media |
| Scheduling / retention | ❌ | ✅ | ❌ | ❌ |
| Output for Hyper-V | ✅ Native VHD / VHDX | ✅ | ⚠️ Via conversion | ⚠️ Via conversion |
| Learning curve | ✅ Minutes | ⚠️ Moderate | ⚠️ Moderate | ❌ High |
| Best for | One-off P2V, quick snapshots | Ongoing protection | Migrating to a specific platform | Non-Windows or damaged disks |

<p align="center">▰▰▱▰▰▰▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰▰</p>

## 🔐 10 · Verify before you run

<sub>Fake "Disk2vhd Pro", "Disk2vhd cracked" and repackaged installers circulate. The real tool is free, so there is nothing to crack.</sub>

| Step | What to do |
|---|---|
| 1 | Download **only** from Microsoft Learn or `live.sysinternals.com` |
| 2 | Right-click the EXE → **Properties → Digital Signatures** — the signer must be **Microsoft Corporation** |
| 3 | Or check it in PowerShell (below) |
| 4 | If a page offers an "installer", "download manager" or "activation key" — close it |

```powershell
Get-AuthenticodeSignature .\disk2vhd*.exe | Format-List Status, SignerCertificate
# Status should be "Valid" and the subject should be Microsoft Corporation
```

<p align="center">▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🙋 11 · FAQ

<details>
<summary><strong>Is Disk2vhd really free?</strong></summary>

<br>

Yes. It is a Microsoft Sysinternals tool, distributed free of charge under the Sysinternals license terms. There is no trial and no paid tier.

</details>

<details>
<summary><strong>Do I need to shut Windows down first?</strong></summary>

<br>

No. It uses Volume Shadow Copy to freeze a snapshot, then copies from the snapshot while the machine stays in use. Run it as administrator.

</details>

<details>
<summary><strong>Which Windows versions does it support?</strong></summary>

<br>

Current Windows client and server versions, including 64-bit. The exact minimum versions are listed on Microsoft's download page.

</details>

<details>
<summary><strong>Why doesn't my VM boot?</strong></summary>

<br>

The two usual causes: the wrong **VM generation** (BIOS/MBR needs Gen 1, UEFI/GPT needs Gen 2), or the small **boot / EFI / "System Reserved"** volume was not ticked during capture. Re-run the capture with every boot-related volume included.

</details>

<details>
<summary><strong>Can it restore an image back to hardware?</strong></summary>

<br>

It does not do restores. Common routes are mounting the VHDX to copy files, running it as a VM, or using Windows boot-from-VHD scenarios (which need extra boot configuration — see Microsoft's documentation).

</details>

<details>
<summary><strong>VHD or VHDX?</strong></summary>

<br>

VHDX unless your target software only reads VHD. VHDX handles much larger disks and is more resilient to power failures.

</details>

<details>
<summary><strong>Does it work on Linux or macOS?</strong></summary>

<br>

No, Disk2vhd is Windows-only. On Linux, use `dd`, `qemu-img` or a dedicated imaging tool.

</details>

<details>
<summary><strong>Can I use the VM on VMware or VirtualBox?</strong></summary>

<br>

Yes, usually after a conversion step (see chapter 07). VirtualBox can use VHD directly; VMware generally needs a converted disk or an import tool. Expect to install that platform's guest drivers inside the VM.

</details>

<details>
<summary><strong>Is the image safe to share?</strong></summary>

<br>

Treat it exactly like the original disk. It contains the same data, including credentials stored on the machine. Don't send it anywhere you wouldn't send the physical drive.

</details>

<details>
<summary><strong>Can I script it for many machines?</strong></summary>

<br>

Yes — the command line takes drive letters (or `*`) and an output path. Run it elevated and write to a network-independent, local or attached target.

</details>

<p align="center">▰▰▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰▰</p>

<div align="center">

## Ready?

<sub>One EXE. One snapshot. Your old PC, as a file.</sub>

<br><br>

<a href="https://learn.microsoft.com/en-us/sysinternals/downloads/disk2vhd">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_DISK2VHD-0078D4?style=for-the-badge&labelColor=0F172A&logoColor=white" alt="Download Disk2vhd" height="56" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/wallacelu/Disk2vhd/blob/main/Disk2vhd.msi">
  <img src="https://img.shields.io/badge/🧰_SYSINTERNALS_SUITE-0F172A?style=for-the-badge&labelColor=0F172A" alt="Sysinternals Suite" height="56" />
</a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
<img src="https://img.shields.io/badge/Free-16A34A?style=flat-square" alt="Free" />
<img src="https://img.shields.io/badge/Portable-06B6D4?style=flat-square" alt="Portable" />
<img src="https://img.shields.io/badge/VHD_%2F_VHDX-0369A1?style=flat-square" alt="VHD / VHDX" />

</div>

<!-- Footer banner mirrors the header -->
<img src="https://capsule-render.vercel.app/api?type=cylinder&color=gradient&height=110&section=footer" width="100%" alt="" />

<div align="center">
<sub>

**Disk2vhd** · P2V · VHD · VHDX · Hyper-V · Volume Shadow Copy · Sysinternals · Windows

</sub>

<sub>

This page is an independent product overview. It is not an official Microsoft or Sysinternals page and is not affiliated with or endorsed by Microsoft.
Disk2vhd and Sysinternals are trademarks of Microsoft Corporation. Downloads and license terms are available only from Microsoft.

</sub>
</div>
