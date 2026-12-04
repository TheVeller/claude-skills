---
name: system-deep-clean
description: End-to-end system cleanup, performance optimization, Wi-Fi/network tuning, and Downloads-to-Cloud Second Brain organization for Windows, macOS, and Android (ADB). Use when a machine is low on storage, feels sluggish/swapping, has slow or laggy Wi-Fi, or needs Downloads/cloud files cleaned and organized safely with before/after benchmarks.
---

# System Deep Clean, Tune-Up & Cloud Organization

Run a structured, zero-data-loss tune-up across **4 pillars**: (1) Deep Storage Cleanup, (2) RAM/CPU/Startup Optimization, (3) Wi-Fi & Network Tuning, and (4) Downloads-to-Cloud Organization — plus an **Android ADB** playbook when cleaning a phone.

## Non-Negotiable Safety Rules

1. **Measure baseline first.** Record disk free space, RAM/swap/pagefile usage, load/top processes, and Wi-Fi link speed + gateway ping + DNS latency before changing anything.
2. **Never recursively scan cloud-streaming folders.** Do NOT run `du`, `os.walk` with file reads, or PowerShell content scans on Google Drive, OneDrive, or iCloud Drive mounts — use metadata-only directory listings (`os.scandir` / `Get-ChildItem -Depth 1`) to avoid stalls or triggering mass downloads.
3. **Check running processes and timestamps before deleting.** Never delete an updater/installer touched in the last 24h (e.g. `com.docker.install/in_progress`) or cache belonging to an actively running browser/VM.
4. **Tiered approval.**
   - **Tier 0 (auto-clean safe):** dead streaming caches (Stremio), updater DMGs/EXEs, package manager caches (`npm`, `bun`, `uv`, `pip`, `Homebrew`), stale logs, confirmed empty temp folders.
   - **Tier 1 (present table & ask before deleting):** browser `IndexedDB` / `File System` blobs, corrupt/bloated vector DB indices, unused Docker images, VM bundles, game engines, Mail local IMAP caches, user `Downloads`.
   - **Tier 2 (never delete without explicit item-by-item approval):** active dev repos/worktrees, local LLM/audio models recently modified, personal media/documents, `Obsidian/` vault.
5. **Reversible daemon cleanup.** Move disabled macOS LaunchAgents to `~/Library/LaunchAgents.disabled/`; on Windows, disable services/scheduled tasks rather than deleting them; on Android, use `pm uninstall -k --user 0` (reversible via `cmd package install-existing`).
6. **Verify before/after.** Always re-measure disk, RAM/swap, and Wi-Fi after applying changes.

---

## Pillar 1: Deep Storage Audit (What Standard Cleaners Miss)

Standard cleaners (Mole, PureMac, Windows Storage Sense, CCleaner) miss the biggest real hogs. Always inspect these:

### High-Value Targets (Cross-Platform)
- **Browser Site Storage (`IndexedDB` & `File System`):** Edge, Chrome, Brave, Comet — web video editors (Clipchamp, CapCut), Mega, Canva, Figma frequently leave **5–25 GB** of stale blobs from 1–2 years ago.
- **Docker / WSL2 Virtual Disks:**
  - Check `docker system df`, `docker ps -a`, `docker images`. Remove ONLY specific unused old images (`docker rmi <old>`), never blind `docker image prune -a` if an active toolchain image (e.g. `espressif/idf`) has no running container.
  - macOS: `~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw`
  - Windows: `%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx` (compact via `wsl --shutdown` + `Optimize-VHD` or `diskpart`).
- **AI & Dev Bloat:**
  - Corrupt/sparse vector DB indices (e.g. `~/.claude-mem/chroma/*/link_lists.bin` HNSW sparse bloat).
  - Desktop AI VMs (`Claude/vm_bundles/claudevm.bundle`), Electron `Cache_Data` + `Code Cache` (Notion, Notion Mail, Discord, Beeper, Slack).
  - Local LLM/audio runtimes (`~/.ollama`, `~/.lmstudio`, `~/.cache/huggingface`, VoiceStudio `.uv-cache`, Spokenly audio history) — **always check `mtime` before suggesting removal**.
- **Mail & Screenshot Archives:** Apple Mail IMAP cache (`~/Library/Mail`), Windows Outlook `.ost` / Mail cache, screenshot archives (`Xnapper/Archives`), game engines (`/Users/Shared/Epic Games`, `C:\Program Files\Epic Games`, Steam).

### Windows Commands (PowerShell)
```powershell
# 1. Baseline disk
Get-Volume | Where-Object DriveLetter | Format-Table DriveLetter, FileSystemLabel, @{n='SizeGB';e={[math]::Round($_.Size/1GB,1)}}, @{n='FreeGB';e={[math]::Round($_.SizeRemaining/1GB,1)}}

# 2. Top-level folder sizes (skipping cloud reparse points)
function Get-TopFolders($Path, $Top=20) {
  Get-ChildItem -LiteralPath $Path -Directory -Force -ErrorAction SilentlyContinue |
    Where-Object { -not ($_.Attributes -band [IO.FileAttributes]::ReparsePoint) } |
    ForEach-Object {
      $sz = (Get-ChildItem -LiteralPath $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum
      [PSCustomObject]@{ SizeGB = [math]::Round($sz/1GB, 2); Path = $_.FullName }
    } | Sort-Object SizeGB -Descending | Select-Object -First $Top
}
Get-TopFolders "$env:USERPROFILE"
Get-TopFolders "$env:LOCALAPPDATA"
Get-TopFolders "$env:APPDATA"
Get-TopFolders "C:\ProgramData"

# 3. Check Edge/Chrome IndexedDB & File System bloat
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Edge\User Data","$env:LOCALAPPDATA\Google\Chrome\User Data" -Directory -ErrorAction SilentlyContinue |
  ForEach-Object { Get-ChildItem $_.FullName -Include "IndexedDB","File System" -Directory -Recurse -Depth 2 -ErrorAction SilentlyContinue } |
  ForEach-Object {
    $sz = (Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum
    if ($sz -gt 200MB) { [PSCustomObject]@{ SizeGB = [math]::Round($sz/1GB,2); Path = $_.FullName } }
  } | Sort-Object SizeGB -Descending

# 4. Windows built-in safe deep component cleanup (Admin)
Dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase
# Check hibernation file & shadow copies
powercfg /a
vssadmin list shadowstorage
```

### macOS Commands (zsh)
```zsh
df -h /System/Volumes/Data
diskutil apfs list | grep -E "Capacity|Snapshot|Name|Volume"
tmutil listlocalsnapshots /
du -h -d 1 ~/Library/"Application Support" ~/Library/Containers ~/Library/Caches /Users/Shared 2>/dev/null | sort -hr | head -n 30
```

---

## Pillar 2: Performance, RAM/Swap & Background Daemons

### What to Hunt For
1. **Crash-looping background daemons (HUGE hidden CPU drain):**
   - Look for `launchd` high CPU or non-zero exit codes in `launchctl list | grep -v com.apple.` (e.g. duplicate gateway failing every 10s with `EADDRINUSE`).
   - On Windows, check Event Viewer (`Application` / `System` errors in last 24h) and Scheduled Tasks with `LastTaskResult != 0`.
2. **Docker / WSL2 over-allocation on 16 GB machines:**
   - Default Docker/WSL2 takes **50%+ of RAM** (8 GB on 16 GB RAM), starving the OS into heavy swap/pagefile thrashing.
   - Cap to **3–4 GB RAM and 4 CPUs** (macOS: Docker Desktop → Settings → Resources; Windows: `%USERPROFILE%\.wslconfig` with `[wsl2]\nmemory=4GB\nprocessors=4\nautoMemoryReclaim=gradual`).
   - Stop idle multi-container stacks (`docker ps -a`, stop unused Elasticsearch/Temporal/Postgres stacks).
3. **Always-on agent/third-party bloat:** Audit LaunchAgents / Startup Apps / Scheduled Tasks (Epic Games, Steam, Zoom daemons, AnyDesk, Grammarly, stacked AI gateways like OpenBase/OpenClaw/Hermes, unused VPN clients).

### Windows Commands (PowerShell)
```powershell
# 1. RAM, Pagefile & CPU baseline
Get-CimInstance Win32_OperatingSystem | Select-Object TotalVisibleMemorySize, FreePhysicalMemory, TotalVirtualMemorySize, FreeVirtualMemory
Get-CimInstance Win32_PageFileUsage | Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage

# 2. Grouped RAM & CPU by process name
Get-Process | Group-Object ProcessName | ForEach-Object {
  [PSCustomObject]@{
    App = $_.Name
    Procs = $_.Count
    RAM_MB = [math]::Round(($_.Group | Measure-Object WorkingSet64 -Sum).Sum / 1MB, 1)
    CPU_s = [math]::Round(($_.Group | Measure-Object CPU -Sum).Sum, 1)
  }
} | Sort-Object RAM_MB -Descending | Select-Object -First 25 | Format-Table -AutoSize

# 3. Startup items, non-Microsoft Scheduled Tasks, and auto-start third-party services
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location | Format-Table -AutoSize
Get-ScheduledTask | Where-Object { $_.TaskPath -notlike "\Microsoft\*" -and $_.State -ne "Disabled" } |
  ForEach-Object { $info = $_ | Get-ScheduledTaskInfo; [PSCustomObject]@{ Name=$_.TaskName; State=$_.State; LastResult=$info.LastTaskResult; Path=$_.TaskPath } } | Format-Table -AutoSize
Get-CimInstance Win32_Service | Where-Object { $_.StartMode -eq "Auto" -and $_.PathName -notlike "*\Windows\*" } | Select-Object Name, DisplayName, State, PathName | Format-Table -AutoSize

# 4. Catch crash-looping services/apps in last 2 hours
Get-WinEvent -FilterHashtable @{LogName='Application','System'; Level=2; StartTime=(Get-Date).AddHours(-2)} -MaxEvents 20 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated, ProviderName, Id, @{n='Msg';e={$_.Message.Split("`n")[0]}} | Format-Table -AutoSize
```

### macOS Commands (zsh)
```zsh
uptime; sysctl vm.swapusage; memory_pressure | tail -n 5
launchctl list | grep -v "com.apple\."
ls -la ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons
```

---

## Pillar 3: Wi-Fi & Network Optimization

### Diagnostic Checklist (Always Measure Before & After)
1. **Band & Channel (Biggest Win):** Check if stuck on congested **2.4 GHz (20 MHz)** instead of **5 GHz / 6 GHz (80/160 MHz)**. Moving from 2.4 GHz to 5 GHz regularly delivers **3x–10x throughput** and drops gateway ping from ~80 ms to ~2–15 ms with 0% packet loss.
2. **DNS (Cloudflare + Tailscale Harmony):** Switch Wi-Fi DNS from slow ISP servers to **`1.1.1.1` / `1.0.0.1` / `8.8.8.8`**. Verify Tailscale MagicDNS (`*.ts.net`) stays intact as split/supplemental DNS.
3. **Adapter Priority / Metric:** Ensure active Wi-Fi/Ethernet is priority #1 above unused USB LANs, VirtualBox/Hyper-V/WSL virtual switches, or Thunderbolt Bridge.
4. **Stacked VPNs & AV Filters:** Keep Tailscale (lightweight); disable auto-start on redundant WireGuard apps and never enable third-party VPN Antivirus/Web-Shield packet inspectors.

### Windows Commands (PowerShell)
```powershell
# 1. Wi-Fi band, channel, signal, link rate & adapter info
netsh wlan show interfaces
Get-NetIPInterface -AddressFamily IPv4 | Sort-Object InterfaceMetric | Format-Table InterfaceAlias, ConnectionState, InterfaceMetric, Dhcp
Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Format-Table InterfaceAlias, ServerAddresses

# 2. Gateway ping, 1.1.1.1 ping & DNS timing
$gw = (Get-NetRoute -DestinationPrefix "0.0.0.0/0" | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping -n 5 $gw
ping -n 5 1.1.1.1
Measure-Command { Resolve-DnsName google.com -DnsOnly } | Select-Object TotalMilliseconds
Measure-Command { Resolve-DnsName google.com -Server 1.1.1.1 -DnsOnly } | Select-Object TotalMilliseconds

# 3. Apply fixes (Admin PowerShell)
# Set Cloudflare + Google DNS on Wi-Fi (keeps Tailscale split DNS intact)
Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ServerAddresses ("1.1.1.1","1.0.0.1","8.8.8.8")
# Prioritize Wi-Fi interface metric
Set-NetIPInterface -InterfaceAlias "Wi-Fi" -InterfaceMetric 5
# Prefer 5 GHz band in Wi-Fi driver (if supported by NIC)
Get-NetAdapterAdvancedProperty -Name "Wi-Fi" | Where-Object DisplayName -match "Band|Roaming|Power|MIMO|Channel" | Format-Table DisplayName, DisplayValue
# Flush DNS
ipconfig /flushdns
# Check TCP autotuning (should be 'normal')
netsh interface tcp show global
```

### macOS Commands (zsh)
```zsh
system_profiler SPAirPortDataType | grep -A 15 "Current Network Information"
networkQuality -s
networksetup -setdnsservers Wi-Fi 1.1.1.1 1.0.0.1 8.8.8.8
networksetup -ordernetworkservices "Wi-Fi" ...
dscacheutil -flushcache
```

---

## Pillar 4: Downloads & Cloud Second Brain Organization

When migrating local `Downloads` / `Desktop` to a cloud Second Brain (Google Drive / OneDrive):
1. **Read the cloud root `_INDEX.md` (or map top-level folders first)** to match the user's canonical taxonomy (e.g. `1. Personal`, `2. Work`, `3. Resources`, `4. Downloads`, `5. Archived`).
2. **Never touch** live `Obsidian/` vaults, symlinked agent configs, or cloud app-managed folders (`Google AI Studio`, `Instinct`, `CloudStorage`).
3. **Deduplicate before moving** (compare local folders vs existing Drive folders by metadata).
4. **Present the mapping table first**, confirm ambiguous folders by peeking inside them, then execute with collision-safe `safe_move` (never overwriting existing files).

---

## Pillar 5: Android (Xiaomi / Redmi via ADB — No Root) & MCU Notes

### Android (Xiaomi / Redmi / HyperOS via ADB — No Root)
Requires **USB Debugging** (and **USB Debugging (Security Settings)** on Xiaomi/HyperOS) enabled + `adb` (`brew install android-platform-tools` on macOS, `winget install Google.PlatformTools` on Windows):
```bash
# 1. Verify connection, storage, RAM/swap, Wi-Fi & Camera2 baseline
adb devices
adb shell "df -h /data; free -h"
adb shell "du -sk /storage/emulated/0/* /storage/emulated/0/Android/media/* 2>/dev/null | sort -nr | head -n 20"
adb shell "dumpsys wifi | grep -m1 'mWifiInfo SSID:'"
adb shell "dumpsys connectivity | grep -E 'UsePrivateDns|PrivateDnsServerName|DnsAddresses' | head -n 10"
adb shell "dumpsys media.camera | grep -A 2 'supportedHardwareLevel' | head -n 8"

# 2. Layer 1: Trim app caches + clean old WhatsApp daily local DB copies (keep newest!)
adb shell pm trim-caches 999999999999
# Optional (confirm first): check /storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Databases
# (often 8+ GB of old msgstore-YYYY-MM-DD.1.db.crypt14 copies) and duplicate -1.zip files in /Download

# 3. Layer 1: Safe Xiaomi/HyperOS ad & telemetry debloat (100% reversible, user 0 only)
# Proven safe targets on HyperOS/MIUI (confirm first; restore via: adb shell cmd package install-existing <pkg>):
#   Ads/Telemetry: com.miui.msa.global, com.miui.analytics, com.miui.daemon, com.miui.bugreport,
#                  com.miui.miservice, com.mi.globalminusscreen (App Vault), com.mi.appfinder,
#                  com.miui.android.fashiongallery (Lockscreen ads)
#   Bloat stores:  com.xiaomi.mipicks (GetApps), com.xiaomi.glgm (Game Center), com.mi.global.shop,
#                  com.miui.yellowpage, com.mi.globalbrowser, com.miui.virtualsim,
#                  com.android.providers.partnerbookmarks
#   Meta stubs:    com.facebook.services, com.facebook.system, com.facebook.appmanager
# NEVER remove: com.xiaomi.finddevice, com.miui.securitycenter, com.miui.home, com.xiaomi.account, com.xiaomi.xmsf

# 4. Layer 2: Network (Wi-Fi + Mobile LTE/5G), Display & GPU Fluency
# Cloudflare Private DNS (DNS-over-TLS — accelerates BOTH Wi-Fi AND Mobile Data!)
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier one.one.one.one
# Disable constant background Wi-Fi/BLE radio scans + enable scan throttling
adb shell settings put global wifi_scan_always_enabled 0
adb shell settings put global ble_scan_always_enabled 0
adb shell settings put global wifi_scan_throttle_enabled 1
# Unlock 120 Hz AMOLED + 0.5x animations
adb shell settings put system user_refresh_rate 120
adb shell settings put system peak_refresh_rate 120
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5
# Manual phone taps required on HyperOS/Android 15:
#   a) Turn OFF "Memory Extension" (Settings -> Additional settings -> Memory extension -> Off + reboot) — eliminates UFS flash swap thrashing (kswapd0) on Snapdragon 685/mid-range devices!
#   b) Switch Wi-Fi from 2.4 GHz SSID to 5 GHz SSID and disable Auto-connect on 2.4 GHz.

# 5. Layer 3: Deep Performance (App Freezer, GPU Blurs, Background Restrictions, ART AOT Compile)
adb shell settings put global cached_apps_freezer enabled
adb shell settings put global disable_window_blurs 1
adb shell settings put global adaptive_battery_management_enabled 1
adb shell settings put global app_standby_enabled 1
# Restrict background activity on passive shopping/delivery/games/streaming apps (NEVER messaging/banks/auth/AI/wearables):
#   adb shell "cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore; cmd appops set <pkg> RUN_IN_BACKGROUND ignore; am force-stop <pkg>"
# Pre-compile Launcher, SystemUI, Camera & heaviest daily apps to native ARM64:
#   for p in com.miui.home com.android.systemui com.android.camera com.whatsapp com.instagram.android; do
#     adb shell cmd package compile -m speed-profile "$p"
#   done

# 6. Camera Upgrade (Qualcomm Snapdragon with Camera2 LEVEL_3 / FULL)
# If stock Xiaomi/MIUI camera is muddy or slow and Camera2 reports LEVEL_3 ([3]) or FULL ([1]):
# Install matched GCam port (e.g. Shamim SGCam 8.5 V16 SNAPCAM for Snapdragon Redmi Note 13) via `adb install`
# and push device-specific XML configs to `/storage/emulated/0/SGCAM/8.5.300/XML/` (double-tap beside shutter to load).
```

### Embedded Hardware (e.g. Waveshare ESP32-S3)
- Microcontrollers do **not** run a general OS (no caches, downloads, or daemons to clean).
- **Never** open `/dev/cu.usbmodem*` or `COM*` while a firmware build/monitor might be active.
- Relevant optimizations live in firmware/flash config: **ESP32-S3 is 2.4 GHz only** (cannot join 5 GHz), so optimize latency with `esp_wifi_set_ps(WIFI_PS_NONE)`, clean NVS Wi-Fi/credential namespaces, fast DNS (`1.1.1.1`), and auditing `partitions.csv` / SPIFFS / LittleFS unused assets.

---

## Output Format for Every Run

Always close each run with:
1. **Before vs After table** (Disk Free, RAM Free / Swap, Wi-Fi Mbps / Ping / DNS ms).
2. **Exact actions taken** (what was deleted, what was disabled reversibly and where backups live).
3. **Any manual/admin steps remaining** (single copy-paste block if elevation is needed).
