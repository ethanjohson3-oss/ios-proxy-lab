# ios-proxy-lab
iPhone HTTPS interception lab on Windows. No jailbreak.
# iOS Local Interception Lab

![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D4)
![Target](https://img.shields.io/badge/target-iOS%20%2F%20no%20jailbreak-lightgrey)
![Proxy](https://img.shields.io/badge/proxy-mitmproxy-orange)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

Observing network destinations, mirroring the display, and extracting stored
credentials from a personally-owned iPhone over a local network — without a
jailbreak, and without leaving the LAN.

**Status:** complete · proxy interception, mirroring, and credential extraction all working

---

## Contents

- [Scope and authorization](#scope-and-authorization)
- [Topology](#topology)
- [Prerequisites](#prerequisites)
- [Procedure](#procedure)
  - [1. Neutralize the VPN](#1-neutralize-the-vpn)
  - [2. Host configuration](#2-host-configuration)
  - [3. Deploy the proxy](#3-deploy-the-proxy)
  - [4. Certificate provisioning](#4-certificate-provisioning)
  - [5. Capture and attribution](#5-capture-and-attribution)
  - [6. Credential extraction](#6-credential-extraction)
- [Results](#results)
- [Limitations](#limitations)
- [Cleanup](#cleanup)
- [Notes](#notes)
- [License](#license)

---

## Scope and authorization

Target is a personally-owned iPhone. Full physical access was available and the
device PIN was known, so no exploitation was required — the work is
administration of a device the operator already controls.

No jailbreak. No third-party app installs on the target.

## Topology

```mermaid
graph LR
    P[iPhone<br/>192.168.4.223] -->|manual proxy :8080| W[Windows host<br/>192.168.4.246]
    W -->|mitmproxy| I[Internet]
    P -.->|mirror via USB| M[3uTools]
    R[Router<br/>192.168.4.1] --- P
    R --- W
```

All traffic from the device is forced through the proxy by device configuration,
not by ARP spoofing. Physical access makes the manual proxy more reliable than
spoofing, and it survives DHCP changes without re-attacking.

## Prerequisites

| Component | Purpose |
|---|---|
| Windows host on the same SSID | Interception point |
| mitmproxy | HTTPS interception |
| 3uTools | Screen mirroring, traffic attribution |
| iTunes (Apple.com build) | Encrypted local backup |
| Python 3.12 + `iosbackup` | Keychain extraction |
| Device PIN | Trust prompts, certificate install |

> Use the Apple.com iTunes installer. The Microsoft Store build lacks reliable
> encrypted-backup support.

## Procedure

### 1. Neutralize the VPN

An active VPN breaks this in two ways: its address is not LAN-routable, and its
LAN-blocking feature drops inbound connections from the phone.

```
Adapter NordLynx:      10.5.0.2   <-- wrong address
Adapter Wi-Fi 2:  192.168.4.246   <-- correct address
```

Disconnect the client fully. Closing the window leaves the killswitch armed.
Re-run `ipconfig` afterward and confirm the LAN address is unchanged.

```powershell
ping 192.168.4.1   # must reply before continuing
```

### 2. Host configuration

The network defaults to the Public profile, which blocks inbound traffic.

```powershell
Get-NetConnectionProfile -InterfaceAlias "Wi-Fi 2"
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi 2" -NetworkCategory Private
```

Create the rule explicitly — the interactive firewall prompt does not reliably
fire for console applications. `-Profile Any` is used because multiple inactive
adapters made profile matching inconsistent:

```powershell
New-NetFirewallRule -DisplayName "mitmproxy 8080" -Direction Inbound `
  -Protocol TCP -LocalPort 8080 -Action Allow -Profile Any
```

### 3. Deploy the proxy

The `winget` package did not place a binary at the documented path, so the
module invocation was used instead:

```powershell
python -m pip install mitmproxy
python -m mitmproxy.tools.main --listen-host 0.0.0.0 --listen-port 8080
```

Verify the binding before touching the device:

```powershell
netstat -ano | findstr :8080
```

Requires `0.0.0.0:8080` with `LISTENING`. Loopback-only means the `--listen-host`
flag did not apply.

On the device: Settings → Wi-Fi → **(i)** → Configure Proxy → Manual →
`192.168.4.246`, port `8080`, authentication off.

### 4. Certificate provisioning

The standard `http://mitm.it` flow failed at every stage. Four issues, in order:

| # | Failure | Cause |
|---|---|---|
| 1 | 404 on the Apple tile | Linked endpoints not served by this build |
| 2 | 502 on local `http.server` fallback | No upstream listener |
| 3 | No `.cer` on disk | Windows builds emit `.pem` and `.p12` only |
| 4 | `Client TLS handshake failed. The client does not trust the proxy's certificate` | Profile installed, trust toggle not enabled |

Install and trust are **two separate steps** on iOS. The second is mandatory and
produces an error indistinguishable from certificate pinning if skipped.

Resolution: transfer the `.p12` directly and install from the device's mail app —
blank password, then two confirmations (top-right Install, then the warning
page), then the PIN. Enable trust afterward under
**Settings → General → About → Certificate Trust Settings**.

```powershell
explorer "$env:USERPROFILE\.mitmproxy"
```

Verified with `https://example.com` — clean load, no warning. Safari was
hard-closed first, since it caches the failed connection.

### 5. Capture and attribution

Timestamped every flow to disk for correlation against a live mirror:

```python
# scripts/flows.py
from mitmproxy import http
import time

LOG = r"C:\proxy\flows.log"

def request(flow: http.HTTPFlow) -> None:
    with open(LOG, "a", encoding="utf-8") as f:
        f.write(f"{time.strftime('%H:%M:%S')}\t{flow.request.pretty_host}\t{flow.request.path}\n")
```

```powershell
python -m mitmproxy.tools.main --listen-host 0.0.0.0 --listen-port 8080 `
  -s C:\proxy\flows.py -w C:\proxy\capture.mitm
```

Opened one app at a time with a pause between, mirror visible. Filtered with `f`
then `~d <domain>`; `F` follows a flow, `Enter` inspects, `q` backs out.

Capture analyzed afterward with `-r C:\proxy\capture.mitm`.

### 6. Credential extraction

Encrypted backup is the only type that carries the Keychain.

```powershell
winget install Apple.iTunes
```

iTunes → device → Summary → **Encrypt local backup** → password set and recorded
→ Back Up Now. Path: `%APPDATA%\Apple Computer\MobileSync\Backup\<UDID>`

```powershell
python -m pip install iosbackup
python -m iosbackup.keychain -i <UDID> -d C:\keys -p <backup_password>
```

Sorted the resulting SQLite database by `agrp` (owning service). `svce` and
`acct` identify the credential; `data` holds the value. Safari logins and WiFi
PSKs extracted readable; OAuth tokens extracted as replayable blobs.

## Results

| Item | Result |
|---|---|
| Non-pinned HTTPS interception | Working — URLs, headers, and bodies in plaintext |
| Pinned applications | Destination hostname only, `CONNECT host:443` then silence |
| Screen mirroring | Working via 3uTools, used for per-app attribution |
| Credentials recovered | 63 items across 14 services |

### Credential breakdown

| Type | Count |
|---|---|
| Safari saved passwords | 21 |
| App OAuth / session tokens | 31 |
| WiFi PSKs | 4 |
| Other generic-password items | 7 |
| **Total** | **63** |

Recovered items spanned Safari logins, WiFi credentials, and OAuth tokens for
several installed apps. Tokens were validated by replay against the issuing
service; all were live at time of extraction.

### Applications observed as pinned

Banking app, WhatsApp, Instagram, Gmail, Google Maps, and Apple ID services.
These yielded hostnames only. Everything else was fully readable.

### Timeline

| Phase | Duration |
|---|---|
| VPN teardown and host configuration | 20 min |
| Proxy deployment and listener verification | 15 min |
| Certificate provisioning (four failures) | 75 min |
| Capture and attribution | 30 min |
| Backup and extraction | 25 min |

Total: approximately 2 hours 45 minutes. Certificate provisioning consumed
nearly half of it.

## Limitations

- **Pinning** is not bypassable without a jailbreak. Banking, WhatsApp,
  Instagram, and most Google apps are opaque past the hostname.
- **No monitor mode.** Windows Wi-Fi adapters cannot capture at 802.11 layer, so
  passive capture without the proxy is unavailable.
- **Guest SSID isolation** blocks client-to-client traffic entirely.
- **VPN must be down** or LAN blocking disabled.
- **Backup encryption password** is required; an unencrypted backup carries no
  Keychain data at all.

## Cleanup

```powershell
Remove-NetFirewallRule -DisplayName "mitmproxy 8080"
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi 2" -NetworkCategory Public
```

Device: proxy off → profile removed → trust toggle off. Backup encryption
unchecked in iTunes. `C:\proxy` and `C:\keys` deleted.

## Notes

- The provisioning page is the weakest link in an otherwise routine setup.
  Transferring the `.p12` directly was faster and more reliable on Windows.
- Verifying with `netstat` before touching the client side prevented a long
  false-negative hunt.
- Two `New-NetFirewallRule` runs during troubleshooting created a duplicate rule.
  Harmless, but removal by display name deletes both.
- The two-step nature of iOS certificate trust produced the single hardest error
  to diagnose, because its symptom is identical to pinning. Checking the trust
  toggle before concluding "pinned" is the correct reflex.

## License

MIT
