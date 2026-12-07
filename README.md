# Building a Rooted Android Security Lab on Windows (avdroot + Magisk + Burp + Frida)

*Last tested 7 December 2026 · Windows 11 · Android Studio emulator*

This is the setup I actually built and ran: a rooted `Pixel_9` emulator, Burp Suite intercepting HTTPS, Frida 17 for instrumentation, and JADX, Apktool and Ghidra for static work. Every step marked ✅ below produced the output shown. Anything I haven’t run is marked ❌ or ⚠️ and listed at the end, so you know where this guide stops being proven.

> **Legal & scope notice:** Only inspect, intercept, modify or test apps that you own, are explicitly authorized to assess (an active bug bounty or pentest scope), or that are intentionally vulnerable lab targets.

## What I tested, and what I didn’t

| Component | Status | Evidence |
| --- | --- | --- |
| Root `Pixel_9` (API 35, `google_apis`, x86\_64) with avdroot + Magisk 31.0 | ✅ | `uid=0(root) context=u:r:magisk:s0` |
| Chrome HTTPS traffic decrypted in Burp (`trust-chrome`) | ✅ | 104 HTTPS requests captured in about 30 seconds, all from Chrome |
| frida-server on x86\_64, `frida-ps -U`, REPL attach, `Java.perform` in a spawned app | ✅ | Frida 17.31.0 |
| frida-server auto-start via Magisk `service.d` | ✅ | Server was running after a cold boot; `frida-ps` needed one restart first |
| Pull an APK with `adb` | ✅ | 13 MB APK pulled |
| Apktool 3.0.3 and uber-apk-signer 1.3.0 launch | ✅ | Version output only; I did not decode, rebuild or sign anything yet |
| JADX, Ghidra | ⚠️ | Installed; no walkthrough run for this guide |
| avdroot binary (prebuilt release or build from source) | ✅ | Either works; rooting succeeded with my source build |
| Burp listener restricted to loopback | ⚠️ | Recommended, but I did not verify my own binding |
| System CA store trust (non-Chrome apps) | ❌ | Not done |
| SSL-pinning bypass into Burp | ❌ | Not done |
| OWASP UnCrackable Level 1 walkthrough | ❌ | Not done |

**Versions:** Windows 11, Burp Suite 2026.8, Magisk 31.0 (31.1 breaks avdroot, see section 3), Frida and frida-server 17.31.0, frida-tools 14.13.2, objection 1.12.5, Apktool 3.0.3, uber-apk-signer 1.3.0.

## 1. Prerequisites

- Windows 10/11 (64-bit) with virtualization enabled
- Android Studio with the SDK, `platform-tools` and `emulator`
- Python 3 with `pip`
- JDK 21+ (64-bit) on `PATH`. Ghidra needs 21; Apktool and the signer run on it too. Open a **new** terminal after installing so `PATH` refreshes.
- Burp Suite (Community or Pro)
- Only if you build avdroot from source: Go 1.24+ and `make`

Use **PowerShell** for everything. Define this once per window; every command below uses it:

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
python --version
pip --version
java -version
& $adb version
```

## 2. Create the emulator

1. **Android Studio > Device Manager > Create Device**, pick **Pixel 9**.
2. Choose an **API 35, x86\_64** image whose Target says **Google APIs** (not Google Play).
3. Name it `Pixel_9`, start it once and let it reach the home screen.

Play Store images: avdroot listed my Play Store images as “Magisk patched” from an earlier attempt, so it can patch them, but I only validated `google_apis`. I stay on `google_apis` because it is the path I know works.

**x86\_64 caveat:** apps that ship only ARM native libraries (`arm64-v8a` / `armeabi-v7a`) may crash or behave differently under the emulator’s ARM translation layer, especially with heavy JNI or anti-tampering code. For those targets use a physical rooted ARM64 device.

## 3. Root the emulator with avdroot

[avdroot](https://github.com/ejfkdev/avdroot) is a young, single-binary Go tool that patches the AVD’s `ramdisk.img` with Magisk from the host. Pin the version you use. The more established alternative is [rootAVD](https://gitlab.com/newbit/rootAVD).

**Get the binary.** Windows binaries are published under the repo’s Releases. You can either download the prebuilt Windows binary from Releases (put avdroot.exe in your working folder and skip the build commands) or build it from scratch. I built mine from source:

```powershell
cd C:\code-projects\avdroot
make build
Rename-Item .\avdroot avdroot.exe
```

`make build` produces a file with no `.exe`, so the rename is required. Don’t use `make all`; it cross-compiles with Unix shell syntax and fails on Windows.

**Root it** (emulator running):

```powershell
.\avdroot.exe list
.\avdroot.exe root Pixel_9 --yes
.\avdroot.exe verify Pixel_9
```

Success looks like this:

```text
ok Magisk 31.0:MAGISK:R is running
ok su grants root
root: uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```

**Gotcha: Magisk 31.1.** avdroot downloads the latest Magisk by default. With 31.1 it failed for me:

```text
err  the downloaded archive is not usable: reading assets/stub.apk from archive: assets/stub.apk not found in archive
```

Magisk 31.1 removed the stub app, which avdroot expects. Pin 31.0 and re-run (check avdroot’s releases first in case 31.1 is now supported):

```powershell
.\avdroot.exe magisk fetch --version v31.0
.\avdroot.exe magisk info
.\avdroot.exe root Pixel_9 --yes
```

Notes:

- avdroot cold-boots the emulator for you (`-no-snapshot`). A saved snapshot would restore the unpatched ramdisk, so never boot from an old snapshot.
- `.\avdroot.exe install` installs the Magisk app and takes **no arguments** (no AVD name).
- Revert to stock any time: `.\avdroot.exe restore Pixel_9`.
- The shell user (uid 2000) is granted `su`, so `su -c id` works from `adb shell`.

## 4. Burp Suite and Chrome trust

Inside the emulator, `10.0.2.2` is your Windows host’s loopback.

**4.1 Burp listener and CA.** In **Proxy > Proxy settings**, run a listener on `127.0.0.1:8080`. Don’t bind all interfaces; an open proxy on your LAN lets anyone route traffic through your machine. Export the CA as **DER** and save it as `C:\code-projects\avdroot\burpsuite_cert.der`.

**4.2 Point the emulator at Burp.** The Wi-Fi proxy screen is sometimes hidden or greyed out on emulators, so set it with `adb`:

```powershell
& $adb shell settings put global http_proxy 10.0.2.2:8080
& $adb shell settings get global http_proxy
```

When Burp is closed, clear it or the emulator’s network will stall:

```powershell
& $adb shell settings delete global http_proxy
```

**4.3 Trust the CA in Chrome.** Run this from the folder that contains the cert:

```powershell
.\avdroot.exe trust-chrome --cert .\burpsuite_cert.der
```

Expected: the certificate subject, an SPKI fingerprint, `ok wrote 8 flag files`, and Chrome is stopped so reopen it. This writes Chromium startup flags that make **Chrome only** accept certificates signed by that one key (and skip Certificate Transparency). If Burp regenerates its CA, run it again. `--clear` undoes it.

**4.4 Verify.** Open any HTTPS site in Chrome on the emulator and watch **Proxy > HTTP history**. My first capture: 104 HTTPS requests in about 30 seconds, every one decrypted (200/204/30x), every one from Chrome’s mobile user agent. No other app’s traffic appeared, which is exactly what Chrome-only trust predicts.

> Burp exports contain cookies and session identifiers. Never publish a raw export; screenshot the table and crop it.

**4.5 Heads-up on other apps (background, not a tested recipe).** On Android 14+ system certificates are served from the Conscrypt APEX (`/apex/com.android.conscrypt/cacerts`), so copying a file into `/system/etc/security/cacerts` is not enough, and the device has no `openssl` binary. Installing the cert through Settings puts it in the *user* store, which most modern apps ignore by default. Trust for non-Chrome apps is still open in this lab (see the last section).

## 5. Frida

The client and `frida-server` versions must match.

**5.1 Install the client in a virtual environment.** I installed globally and `pip` downgraded `websockets` to 13.1, which broke another package’s requirement. A venv avoids that:

```powershell
python -m venv C:\tools\frida-venv
C:\tools\frida-venv\Scripts\Activate.ps1
pip install frida-tools objection
frida --version
```

If activation is blocked, run `Set-ExecutionPolicy -Scope Process Bypass` first.

**5.2 Push and start frida-server.** Download `frida-server-<version>-android-x86_64.xz` for the exact version `frida --version` printed, extract it with 7-Zip so you have a file named `frida-server` in the avdroot folder, then:

```powershell
& $adb push .\frida-server /data/local/tmp/frida-server
& $adb shell "su -c 'chmod 755 /data/local/tmp/frida-server && /data/local/tmp/frida-server -D'"
frida-ps -U
```

**5.3 The REPL takes JavaScript only.** Attach with `frida -U -p <PID>` or spawn with `frida -U -f <package>`. Pasting PowerShell into it gives `SyntaxError: unexpected token`. Type `exit` to get back to PowerShell.

Frida 17 no longer bundles the Java, ObjC and Swift bridges into its core runtime, but the `frida` REPL and `frida-trace` still ship with them, so plain `Java.perform(...)` works there. It only bites if you drive Frida from your own Python or Node tooling.

**5.4 Auto-start on boot (Magisk `service.d`).** Nested quoting between PowerShell, `adb` and the device shell breaks easily (`no closing quote`); piping a here-string avoids it:

```powershell
$script = @'
#!/system/bin/sh
/data/local/tmp/frida-server -D &
'@.Replace("`r`n", "`n")
$script | & $adb shell "su -c 'mkdir -p /data/adb/service.d && cat > /data/adb/service.d/start-frida.sh && chmod 755 /data/adb/service.d/start-frida.sh'"
```

After a cold boot the server was already running, but `frida-ps -U` threw `NullPointerException ... PackageManager.queryIntentActivities`, a boot-timing problem. Wait for boot to finish, restart the server, retry:

```powershell
& $adb shell getprop sys.boot_completed
& $adb shell "su -c 'pkill frida-server'"
& $adb shell "su -c '/data/local/tmp/frida-server -D'"
frida-ps -U
```

(I used a one-line `pkill -f ...; frida-server -D` that printed `Terminated` but worked. Splitting it, as above, is safer.)

## 6. Static analysis tools

Put standalone tools under `C:\tools`.

- **JADX:** download the Windows bundle from [skylot/jadx releases](https://github.com/skylot/jadx/releases) (the `with-jre-win` zip includes Java), extract to `C:\tools\jadx`, run `bin\jadx-gui.bat`.
- **Apktool and uber-apk-signer:** put both jars in `C:\tools\apk-re`, then verify:

```powershell
java -jar C:\tools\apk-re\apktool_3.0.3.jar -version
java -jar C:\tools\apk-re\uber-apk-signer-1.3.0.jar --help | Select-Object -First 5
```

I got `3.0.3` and the signer’s usage text with `Version: 1.3.0`. Use Apktool 3.0.2 or newer: 3.0.2 fixed an arbitrary-file-write issue (CVE-2026-39973) triggered by untrusted APK contents during disassembly.

- **Ghidra:** download from [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra/releases), extract to `C:\tools\ghidra`, run `ghidraRun.bat` (JDK 21 required).

## 7. Walkthrough: pull an app and inspect it live

This is what I ran end to end, against a harmless test app (Root Checker Basic, `com.joeykrim.rootcheck`). Use apps you own or intentionally vulnerable ones, get APKs from official sources and verify hashes.

**1. Find the package name:**

```powershell
& $adb shell pm list packages -3
```

**2. Pull the APK for static analysis:**

```powershell
$apkPath = (& $adb shell pm path com.joeykrim.rootcheck).Trim() -replace "^package:", ""
& $adb pull $apkPath .\rootcheck.apk
```

Split-APK apps return several `package:` lines; pull each one separately.

**3. Spawn it under Frida and confirm the Java runtime:**

```powershell
frida -U -f com.joeykrim.rootcheck
```

```javascript
Java.perform(() => { console.log("ART runtime ready:", Java.available); });
```

Expected: `ART runtime ready: true`.

**4. List the app’s own classes** (a broad `"root"` filter mostly returns Android framework classes, so filter on the package prefix):

```javascript
Java.perform(() => {
  Java.enumerateLoadedClassesSync()
    .filter(c => c.startsWith("com.joeykrim"))
    .forEach(c => console.log(c));
});
```

**5. Dump a class’s methods:**

```javascript
Java.perform(() => {
  const cls = Java.use("com.joeykrim.rootcheck.MainActivity");
  cls.class.getDeclaredMethods().forEach(m => console.log(m.toString()));
});
```

I got the `MainActivity` method signatures back (`onCreate`, `onResume` and so on).

**6. Next:** open `rootcheck.apk` in JADX to find the exact classes and methods worth hooking, then write targeted `.implementation` hooks.

## 8. Daily cheat sheet

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"

# Emulator and root
& $adb devices
.\avdroot.exe verify Pixel_9

# Burp proxy on / off
& $adb shell settings put global http_proxy 10.0.2.2:8080
& $adb shell settings delete global http_proxy

# Frida
frida-ps -U
frida -U -f <com.example.app>

# Pull an APK
$apkPath = (& $adb shell pm path <com.example.app>).Trim() -replace "^package:", ""
& $adb pull $apkPath .\target.apk

# Decode, rebuild, sign
java -jar C:\tools\apk-re\apktool_3.0.3.jar d .\target.apk -o .\decoded_app
java -jar C:\tools\apk-re\apktool_3.0.3.jar b .\decoded_app -o .\rebuilt.apk
java -jar C:\tools\apk-re\uber-apk-signer-1.3.0.jar -a .\rebuilt.apk
```

## 9. Troubleshooting (real errors I hit)

| Symptom | Cause | Fix |
| --- | --- | --- |
| `make (e=2): The system cannot find the file specified` | Go isn’t on `PATH` | Install Go 1.24+, open a new terminal |
| `make all` fails with `'os' is not recognized` | Makefile uses Unix shell syntax | Use `make build` |
| Built `avdroot` won’t run | No `.exe` extension | `Rename-Item .\avdroot avdroot.exe` |
| `assets/stub.apk not found in archive` | Magisk 31.1 removed the stub app | `magisk fetch --version v31.0` |
| `avdroot install takes no arguments` | Wrong usage | Run `.\avdroot.exe install` alone |
| `adb : The term 'adb' is not recognized` | `platform-tools` isn’t on `PATH` | Use the `$adb` variable |
| `trust-chrome`: `not found locally or on the device` | Wrong cert path | Run from the cert’s folder with `--cert .\burpsuite_cert.der` |
| `adb: error: cannot stat '.\frida-server'` | Not extracted or wrong folder | Extract the `.xz`, run from that folder |
| `NullPointerException ... PackageManager` after boot | `frida-server` started before Android finished booting | Wait for `sys.boot_completed`, restart the server |
| `SyntaxError: unexpected token in expression: '&'` | PowerShell pasted into the Frida REPL | `exit` first |
| `/system/bin/sh: no closing quote` | Nested quoting | Use the here-string pipe in 5.4 |
| `'java' is not recognized` | JDK missing from `PATH`, or terminal opened before install | New terminal; stay in PowerShell (`Get-ChildItem` doesn’t exist in `cmd.exe`) |
| `pip` dependency conflict on `websockets` | Global install downgraded it | Use a venv |

## 10. Not done yet

These are the gaps between this lab and a complete one, in the order I plan to close them:

1. **System-wide CA trust on Android 14+** so non-Chrome apps trust Burp (APEX-aware bind mount or a maintained Magisk module).
2. **An SSL-pinning bypass** (Frida script or `objection ... android sslpinning disable`) with a pinned app’s traffic appearing in Burp.
3. **OWASP MASTG UnCrackable Level 1** as a full JADX + Frida walkthrough.
4. **Apktool decode → rebuild → sign** on a real APK.

If you spot a mistake or a version that has moved on, tell me and I’ll update the guide.

## License and disclaimer

Released under the [MIT License](LICENSE). This guide is provided as-is for education and authorized security testing. You are responsible for how you use it; follow the law and each program's rules.
