# Discovery-OVA

A self-hosted network and infrastructure discovery, monitoring, diagnostics, packet capture and remote-access appliance built on Ubuntu Server Minimal.

## AI-assisted development disclaimer

Discovery-OVA is experimental software developed with significant assistance from AI, including OpenAI's ChatGPT. AI assists with architecture, code, troubleshooting, configuration and documentation. The software may contain errors, vulnerabilities or unintended behavior and has not undergone independent security auditing. Review the source, test in an isolated non-production environment, keep backups and console access, and use appropriate credentials and network security controls. Provided as-is, without guarantees of functionality, reliability, security or suitability. This is not an official OpenAI product and is not endorsed or supported by OpenAI.

**Current published installer:** v0.8.6 (2026-12-11). Ubuntu Server 24.04 or 26.04 LTS amd64, targeting Linux-compatible hypervisors and bare metal. Experimental release; full VM acceptance testing remains pending.

## Quick start

Install Ubuntu Server Minimal and run from SSH in tmux or from the VM console. The existing management configuration is preserved. For simple Netplan/networkd Ethernet configurations, v0.8.4 can disable capture DHCP automatically after verifying the SSH path. Other configurations require manual capture preparation. Preserve SSH_CONNECTION when using sudo; use a direct SSH session or a fresh tmux session launched from the intended management connection.

```bash
curl -fL \
  https://raw.githubusercontent.com/mgw24/discovery-ova/refs/heads/main/discovery-ova-bootstrap.sh \
  -o discovery-ova-bootstrap.sh
chmod +x discovery-ova-bootstrap.sh
./discovery-ova-bootstrap.sh
```

The bootstrap downloads the current installer from main by default, displays its SHA-256, checks it against SHA256SUMS when a matching entry is available, and prompts before running. A missing checksum is a warning, not a hard failure in this bootstrap version.

## Current release

- [Current installer](discovery-ova-install.sh)
- [Versioned v0.8.6 installer](discovery-ova-install-v0.8.6.sh)
- [SHA256SUMS](SHA256SUMS)

Both installer files have the same SHA-256:

```text
77f0149696f48742dfde367ca06746439ad8e229f0446e7241d11723b6df2a42
```

## Recommended deployment

| Resource | Recommendation |
| --- | --- |
| CPU | 12 vCPU |
| Memory | 24 GB |
| Storage | 300 GB thin-provisioned virtual disk, single root filesystem |
| Network | Two Linux-supported Ethernet NICs: management and capture |

The management NIC carries normal IP traffic and the default route. The capture NIC is addressless and promiscuous; connect it to a correctly configured mirror/SPAN destination. The guest does not configure hypervisor mirroring. Initial installation requires internet access for package and image downloads. The browser-facing dashboard uses the management IP rather than requiring external DNS; internal Docker service discovery is still used.

## Features

- LibreNMS, SmokePing, LibreSpeed and ntopng
- Prometheus, Grafana, Loki, Alloy and remote syslog
- Network scanner, packet capture, LLDP and iperf3 diagnostics
- Blackbox probes and optional vSphere, Redfish and Pure monitoring
- Apache Guacamole remote access
- Local Keycloak and OAuth2 Proxy SSO
- Network controls, backups, appliance status and template preparation

Open `https://<management-IP>/` after installation. The installer prompts for the application username (default `chili`) and password. Existing installations preserve their configured username. Passwords require at least four characters and at most 72 bytes, with no composition rules. Use a strong password in production.

## Appliance commands

```bash
sudo discovery-ova-installer validate
sudo discovery-ova-installer discover
sudo discovery-ova-installer rekey
```

To prepare a reusable template, validate first, then run `sudo discovery-ova-installer seal` and power off without rebooting before export. Sealing preserves application credentials and data; rekey deployed clones as appropriate.

## v0.7.3 changes

- Create the custom web service runtime directory using systemd and improve startup diagnostics.
- Add explicit LibreNMS/Redis networking and DNS preflight checks.
- Add backend and custom endpoint readiness checks.
- Increase LibreSpeed's Nginx request-body limit to 100 MB.

These changes address observed v0.7.2 failures; a full post-fix VM acceptance test has not been confirmed.

## v0.8.0 portability changes

- Detect virtualization with systemd-detect-virt; install optional VMware or QEMU guest agents where appropriate. Hyper-V uses native Linux drivers. Other platforms need no mandatory guest agent.
- Select Ethernet interfaces by current IPv4 default route and operator-confirmed capture role; display MAC addresses. Management must use the current default-route interface; existing DHCP or static settings are preserved. Wireless and software-only adapters are excluded.
- Show virtualization in login banner, discovery and appliance status.
- Use host-native template export and mirroring instructions. Interface names may change between hypervisors; restore management from console and rerun installation if needed. This is not a universal disk image or automatic cross-hypervisor clone migration.

| Platform | Suggested adapter | Guest integration |
| --- | --- | --- |
| VMware | VMXNET3 | open-vm-tools |
| Proxmox / KVM / QEMU | VirtIO | qemu-guest-agent (host channel required) |
| Hyper-V | Synthetic Ethernet | Native kernel drivers |
| VirtualBox / Xen / other | Linux-supported Ethernet | No mandatory extra agent |
| Bare metal | Linux-supported wired Ethernet | None |

All platforms require host-side SPAN/TAP/mirroring for passive capture. Cross-platform VM acceptance, including SSO and all endpoints, remains pending.

## v0.8.1 changes

- Configurable application username at initial installation; preserve existing usernames during repair.
- Four-character minimum for operator passwords, no composition rules; hidden entry and confirmation retained.
- NTP preflight and bounded APT update retries without disabling timestamp verification.
- Remove duplicate hardware warnings.
- Shell, Compose and application acceptance tests remain pending. Existing rekey does not rotate Keycloak credentials.

## v0.8.2 changes

- Repair truncated Bash conditional in password prompt. v0.8.1 is superseded.
- Full installer syntax and VM acceptance still require verification.

## v0.8.3 changes

- Preserve existing management network backend and configuration; do not apply Netplan or convert renderers.
- Require a persistently addressless dedicated capture NIC; only enable promiscuous mode and bring it up. Wired fallback and network rollback actions are disabled because this candidate makes no management network changes.
- Preserve UFW rules and add configured SSH listener allowances. An inactive firewall remains inactive: configure a firewall before exposing the appliance.
- Remove mandatory NetworkManager dependency; update network status, metrics and validation.
- SSH installation is a design goal, not a tested guarantee. Use tmux and retain console access. Full Bash syntax and VM acceptance remain pending.

## v0.8.4 changes

- Detect SSH destination and return path before attempting capture changes.
- Support simple interface-named Netplan/networkd capture definitions with DHCP enabled; write a capture-only override, compare non-capture configuration, regenerate and reconfigure with networkctl.
- Arm independent 180-second rollback, require interactive YES confirmation within 60 seconds, and verify capture addresses/routes and management path before cancelling rollback.
- Reject unsupported topology and addressed capture interfaces when the SSH path cannot be verified. No automatic NetworkManager conversion. Retain console access; networkctl reload can affect network state, and rollback is not a guarantee against disconnection or reboot.
- Add AI-assisted development disclaimer. Automated Bash syntax and checksum validation passed; integration, SSH and reboot testing remain pending.

## Release policy

The default bootstrap tracks `main`. Retain immutable versioned installers and their SHA-256 entries for rollback. Publish future versions through pull requests only after the `Validate installer / validate` CI job succeeds. Do not treat passing syntax and checksum checks as runtime acceptance.

## v0.8.5 changes

- Fix UFW invalid rule insertion position on fresh or inactive firewalls; append SSH allowances when no active numbered rules exist.
- Retain priority insertion on active nonempty firewalls and existing policies. Back up IPv4 and IPv6 user rules.
- Stop adding obsolete wired-fallback allowances on the capture NIC. Existing rules on upgraded hosts are not removed automatically.
- Preserve v0.8.4 capture configuration and SSH rollback logic. UFW activation remains unchanged; an inactive firewall remains inactive.

## v0.8.6 changes

- Explicit management-IP SSO redirect allowlist for ports 443 and 8443–8447, preserve forwarded host/port, and forward preferred username instead of OIDC subject UUID.
- Remove Guacamole explicit MariaDB JDBC driver override; allow autodetection. Configure LibreNMS external URL, secure cookies and trusted Docker bridge gateway. The dedicated LibreNMS bridge is now externally managed by the installer.
- Give fresh realm operator an email identity; Keycloak Account Console still requires browser testing.
- Add bounded 180-second GET readiness retries and container diagnostics for Guacamole, LibreNMS and Loki. Correct exact private-key archive member detection. Replace misleading Basic Auth portal validation with explicit manual SSO acceptance warning.
- Clean installation recommended for this release. In-place repair action deferred; no existing VM migration guarantee. SSH networking, firewall behavior and AI disclaimer retained. Browser and live VM validation remain pending.
