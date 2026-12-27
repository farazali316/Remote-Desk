# Personal Hardened Remote-Desk Setup Guide (Windows / macOS / Raspberry Pi / iOS / Android)

This guide covers building your hardened fork for all five platforms, running a private self-hosted `hbbs`/`hbbr` server on your Raspberry Pi over your VPN, and installing without losing your existing RustDesk ID, settings, or saved devices.

---

## 1. Preserving Your Existing ID, Settings & Devices

Because this fork keeps `APP_NAME = "RustDesk"` (and `com.carriez.RustDesk` on macOS), installing your hardened build reuses your existing config directory automatically:

| OS | Config Directory to Back Up Before Upgrading |
|---|---|
| **Windows** | `%AppData%\RustDesk\config\` (and service profile: `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\` or `C:\Windows\System32\config\systemprofile\AppData\Roaming\RustDesk\config\`) |
| **macOS** | `~/Library/Preferences/com.carriez.RustDesk/` (and `/var/root/Library/Preferences/com.carriez.RustDesk/`) |
| **Raspberry Pi / Linux** | `~/.config/rustdesk/` (and `/root/.config/rustdesk/`) |
| **iOS** | Automatically migrated from `Documents/` to private `Application Support/` on first launch (copy `RustDesk*.toml` & `peers/` off via the Files app **before** replacing an official App Store build, since sideloading with a different Apple Developer signature requires uninstalling the App Store build first). |
| **Android** | Reinstalling with your own signing key over an official APK requires uninstalling the official APK first; note your server settings and peer list before reinstalling (or re-sign into your API server if used). |

> **Backward-compatible encryption upgrade:** Existing `RustDesk.toml` (`enc_id`, permanent password) and `peers/*.toml` files decrypt seamlessly via the legacy format on first load and are automatically upgraded to per-install `local.key` (`0o600`) + `machine_uid` encryption (`FORMAT_V2`) on save.

> **Upstream auto-update disabled:** Automatic upstream update checks and overwrites are disabled by default so official unpatched releases will never replace your hardened binaries.

---

## 2. Self-Hosted `hbbs`/`hbbr` on Your Raspberry Pi (Over VPN)

Running `hbbs` (ID/Rendezvous) and `hbbr` (Relay) on your Raspberry Pi bound to your VPN interface (e.g., Tailscale `100.x.y.z` or WireGuard `10.x.y.z`) keeps all signaling and fallback traffic private and off public infrastructure.

### `docker-compose.yml` (ARM64 / ARMv7 Raspberry Pi)

Replace `<RPI_VPN_IP>` with your Raspberry Pi's static VPN IP (or DNS name reachable over VPN):

```yaml
services:
  hbbs:
    container_name: rustdesk-hbbs
    image: rustdesk/rustdesk-server:latest
    command: hbbs -r <RPI_VPN_IP>:21117 -k _
    volumes:
      - ./data:/root
    ports:
      - "<RPI_VPN_IP>:21115:21115"
      - "<RPI_VPN_IP>:21116:21116"
      - "<RPI_VPN_IP>:21116:21116/udp"
    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: rustdesk-hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr -k _
    volumes:
      - ./data:/root
    ports:
      - "<RPI_VPN_IP>:21117:21117"
    restart: unless-stopped
```

### Setup Steps on Raspberry Pi
1. Start the stack:
   ```bash
   mkdir -p ~/rustdesk-server/data && cd ~/rustdesk-server
   docker compose up -d
   ```
2. Read your generated public key (`-k _` enforces mandatory key verification on every connection):
   ```bash
   cat ~/rustdesk-server/data/id_ed25519.pub
   ```
3. **Firewall:** Because the ports above are bound strictly to `<RPI_VPN_IP>`, nothing is exposed to the public internet. Ensure your Pi firewall (`ufw`/`nftables`) allows `21115-21117/tcp` and `21116/udp` only on your VPN interface (e.g. `tailscale0` or `wg0`).
4. **Configure each device (Windows, macOS, RPi, iOS, Android):**
   * **Settings -> Network -> ID/Relay server:**
     * **ID Server:** `<RPI_VPN_IP>`
     * **Relay Server:** `<RPI_VPN_IP>`
     * **Key:** *(paste contents of `id_ed25519.pub`)*
     * **API Server:** leave blank (or use `https://...` if you host a Pro/custom API server — never plaintext `http://`).
   * **Recommended hardened per-host settings:**
     * **Direct-IP (port 21118):** Only enable over your VPN interface (restrict TCP `21118` in OS firewall to your VPN subnet).
     * **Disable UDP signaling (`disable-udp = 'Y'` in `RustDesk2.toml`):** Forces encrypted TCP rendezvous signaling (`secure_tcp_required`) and avoids cleartext UDP signaling.
     * **LAN Discovery:** Off by default in this fork (`enable-lan-discovery` is opt-in).
     * **TCP Tunneling:** Off by default in this fork (`enable-tunnel` is opt-in).
     * **MCP Server:** Off by default (`allow-mcp-server`).
     * **Authentication:** Enable TOTP 2FA + permanent password (or click-to-approve on attended hosts) + IP whitelist set to your VPN subnet (never `0.0.0.0`).

---

## 3. Building Installers for All 5 Devices via GitHub Actions

1. Merge the `hardening/personal-use` branch into `master` (or run directly from the branch in GitHub Actions).
2. In your GitHub repo (`farazali316/Remote-Desk`), go to **Actions -> Personal Hardened Build (Windows / macOS / RPi / Android / iOS) -> Run workflow**.
3. Wait for the jobs to complete and download your installers from the workflow run's **Artifacts** (or the generated prerelease tag):
   * **Windows:** `rustdesk-unsigned-windows-x86_64` / `aarch64` (Flutter build)
   * **macOS:** `rustdesk-unsigned-macos-aarch64` / `x86_64` (`.dmg`; on first launch run `xattr -dr com.apple.quarantine /Applications/RustDesk.app` if unsigned)
   * **Raspberry Pi:** Linux `aarch64` `.deb` package (`sudo apt install ./rustdesk-*.deb`)
   * **Android:** `rustdesk-*-aarch64-v8a.apk` (optionally add your own `ANDROID_SIGNING_KEY` repo secret for signed release APKs)
   * **iOS:** `rustdesk-ios-unsigned-ipa` artifact (sign and install with Xcode, AltStore, SideStore, or Sideloadly using your Apple ID)
