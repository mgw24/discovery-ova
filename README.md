# Discovery-OVA

A self-hosted network and infrastructure discovery, monitoring, diagnostics, packet capture and remote-access appliance built on Ubuntu Server Minimal.

**Candidate installer:** v0.8.3 (2026-12-11). Ubuntu Server 24.04 or 26.04 LTS amd64, targeting Linux-compatible hypervisors and bare metal. This is an untested portability candidate; main remains v0.7.3 until merged.

## Quick start

Install Ubuntu Server Minimal and run from SSH in tmux or from the VM console. The existing management configuration is preserved. Configure the second NIC persistently without IP addresses or routes before installation.

```bash
curl -fL \
  https://raw.githubusercontent.com/mgw24/discovery-ova/refs/heads/main/discovery-ova-bootstrap.sh \
  -o discovery-ova-bootstrap.sh
chmod +x discovery-ova-bootstrap.sh
GITHUB_REF=release/v0.8.0 ./discovery-ova-bootstrap.sh
```

The bootstrap downloads the current installer from the selected branch, displays its SHA-256, checks it against SHA256SUMS when a matching entry is available, and prompts before running. A missing checksum is a warning, not a hard failure in this bootstrap version.

## Current release

- [Current installer](discovery-ova-install.sh)
- [Versioned v0.8.3 installer](discovery-ova-install-v0.8.3.sh)
- [SHA256SUMS](SHA256SUMS)

Both installer files have the same SHA-256:

```text
7649e8a254b083816f0e7051c5b4738a2e5a80cdd64204fc1201e13ea42d6b63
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
