# Windows Installation and Security

When you download a program that is not signed by a well-known publisher, Windows will very probably get in the way on the first run. This does not mean anything is wrong with the program: an unsigned, newly published executable is simply something Windows has never seen before.

Two different mechanisms may complain, and they look quite different. Keep reading to find the one that matches what you see.

---

## Dialog 1: "Windows protected your PC"

A blue full-screen box appears, saying that *Microsoft Defender SmartScreen prevented an unrecognized app from starting*.

**Why does Windows block the app?**

Windows tags every file downloaded from the internet with a hidden marker called the **Mark of the Web** (technically an alternate data stream named `Zone.Identifier`). When you launch such a file, **SmartScreen** checks whether the executable is digitally signed by a publisher it knows and whether many other people have already run it safely. An unsigned program that was published a few days ago fails both checks, so SmartScreen blocks it.

Signing an application for Windows requires a code-signing certificate from a commercial certificate authority (a few hundred euros per year, and, since 2023, a hardware token or an HSM). Most open-source and research tools skip this step, which is why you see this dialog.

**To run it anyway (and if you trust the software!):**

1. Click **More info** — a line saying "Unknown publisher" and the file name appears.
2. Click **Run anyway**.

You only need to do this once per downloaded file.

**A cleaner alternative — unblock before extracting.** If the program came inside a `.zip`, deal with the Mark of the Web on the archive rather than on the executable:

1. **Right-click** the downloaded `.zip` → **Properties**.
2. At the bottom of the **General** tab, tick **Unblock**, then click **OK**.
3. *Only then* extract the archive.

The marker propagates to extracted files, so unblocking the archive first means none of the extracted files carry it, and SmartScreen stays quiet.

If you have already extracted the files, you can do the same on the `.exe` itself (right-click → Properties → **Unblock**), or, from PowerShell:

```powershell
Unblock-File .\myapp.exe
```

---

## Dialog 2: Microsoft Defender Antivirus quarantines the file

More rarely, the file disappears right after download and Defender reports it as a trojan, with a generic name such as `Trojan:Win32/Wacatac.B!ml` or `Program:Win32/Wacapew.C!ml`.

**This is a well-documented false positive.** The `!ml` suffix means the verdict came from a machine-learning heuristic rather than from a real signature. These heuristics key on characteristics shared by *all* programs compiled with certain toolchains — Go and PyInstaller are the usual victims — and not on anything specific to the program you downloaded.

**To restore the file (and if you trust the software!):**

1. Open **Windows Security** → **Virus & threat protection**.
2. Click **Protection history**.
3. Find the entry for the blocked file, click it, and choose **Actions** → **Restore** (or **Allow on device**).

If Defender quarantines the file again on the next download, you can add the containing folder to the exclusion list: **Virus & threat protection** → **Manage settings** → **Add or remove exclusions**. Do this only for a folder you control and only for software you trust — an exclusion turns off scanning for everything placed there.

---

### Summary

| Situation | Fix |
| :--- | :--- |
| Blue "Windows protected your PC" box | **More info** → **Run anyway** |
| Same, but you still have the `.zip` | Right-click the zip → Properties → **Unblock** → *then* extract |
| File vanishes, reported as a trojan | Windows Security → Protection history → **Restore** |

If you would rather not be annoyed by any of this, build the program yourself from its source code: a locally compiled executable is never marked as coming from the internet, and no gatekeeper complains about it.

---

## For Developers

### The two mechanisms, and what actually silences them

| Level | Cost | User experience |
| :--- | :--- | :--- |
| **Not signed** | Free | SmartScreen "Windows protected your PC" on every downloaded copy |
| **Signed, standard OV certificate** | ~€200–400/year + hardware token | SmartScreen warning until the certificate builds up reputation (weeks, or hundreds of downloads) |
| **Signed, EV certificate** | ~€300–600/year + hardware token | Immediate SmartScreen reputation — no warning |

Unlike macOS, Windows offers **no free equivalent of ad-hoc signing**: a self-signed certificate does not help at all, because SmartScreen only trusts certificates chaining to a CA in the Windows trust store. For an unfunded open-source project, the realistic options are to document the workaround (this page) or to have users build from source.

### What you *can* do for free

- **Ship a `.zip` and tell users to Unblock it before extracting.** This is the single most effective piece of advice: it removes the warning entirely, costs nothing, and is one right-click.

- **Publish checksums** next to your release so users can verify the file they got is the file you built:

  ```powershell
  Get-FileHash .\myapp.exe -Algorithm SHA256
  ```

- **Build in CI, in the open.** A GitHub Actions build gives a public, reproducible log connecting a git tag to the published binary. It does not silence SmartScreen, but it is the strongest trust signal an unsigned project can offer.

- **Report Defender false positives.** If your binary is being quarantined, submit it to Microsoft at <https://www.microsoft.com/en-us/wdsi/filesubmission> as a *software developer* requesting analysis. Turnaround is typically a few days, and the fix propagates to all users through a definition update. This is worth doing for every release that gets flagged.

- **For Go binaries specifically**, a few things reduce (but do not eliminate) heuristic detections: avoid UPX or any other packer, build with the standard toolchain rather than obscure flags, and keep `CGO_ENABLED=0` builds plain.

### If you do buy a certificate

Signing itself is one command, using the `signtool` shipped with the Windows SDK:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /a myapp.exe
```

The `/tr` timestamp is important: it makes signatures remain valid after the certificate expires. Verify with:

```powershell
signtool verify /pa /v myapp.exe
```

Note that since June 2023 all new code-signing certificates must have their private key on a hardware token or in a cloud HSM, which makes signing inside a CI runner considerably more involved — cloud signing services (Azure Trusted Signing, DigiCert KeyLocker, SignPath) exist to solve exactly that, and SignPath has a free tier for open-source projects.

---

## For more information

Official Microsoft documentation on these topics:

- [Microsoft Defender SmartScreen overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) — how SmartScreen decides what to block.
- [Mark of the Web and its effects](https://learn.microsoft.com/en-us/deployedge/mark-of-the-web-effect) — what the download marker is and how it propagates through archives.
- [Submit a file for malware analysis](https://www.microsoft.com/en-us/wdsi/filesubmission) — where to report a Defender false positive.
- [Add an exclusion to Windows Security](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26) — Microsoft Support article on exclusions.
- [SignTool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool) — reference for the signing tool, if you have a certificate.

See also the companion page: [note about unsigned macOS apps](https://chrplr.github.io/note-about-macos-unsigned-apps/).
