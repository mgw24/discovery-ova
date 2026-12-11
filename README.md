# Discovery-OVA

A self-hosted network and infrastructure discovery, monitoring, diagnostics, packet capture and remote-access appliance built on Ubuntu Server Minimal.

**Current installer:** v0.7.3 (2026-09-18). The current release targets VMware vSphere/ESXi with Ubuntu Server 24.04 or 26.04 LTS on amd64. Hypervisor-independent support is planned for v0.8.0; it has not been released or certified.

## Quick start

Install Ubuntu Server Minimal and run the bootstrap from the VM console, not solely over SSH, because the installer converts networking to NetworkManager.

```bash
curl -fL \
  https://raw.githubusercontent.com/mgw24/discovery-ova/refs/heads/main/discovery-ova-bootstrap.sh \
  -o discovery-ova-bootstrap.sh
chmod +x discovery-ova-bootstrap.sh
./discovery-ova-bootstrap.sh
```

The bootstrap downloads the current installer from main, displays its SHA-256, checks it against SHA256SUMS when a matching entry is available, and prompts before running. A missing checksum is a warning, not a hard failure in this bootstrap version.

## Current release

- [Current installer](discovery-ova-install.sh)
- [Versioned v0.7.3 installer](discovery-ova-install-v0.7.3.sh)
- [SHA256SUMS](SHA256SUMS)

Both installer files have the same SHA-256:

```text
5b493996ae81dd5ce958a1461141b9f5288946bf8a776ebd5595c98b6b516f63
```

## Recommended deployment

| Resource | Recommendation |
| --- | --- |
| CPU | 12 vCPU |
| Memory | 24 GB |
| Storage | 300 GB thin-provisioned virtual disk, single root filesystem |
| Network | Two VMXNET3 NICs: management and capture |

The management NIC carries normal IP traffic and the default route. The capture NIC is addressless and promiscuous; connect it to a correctly configured mirror/SPAN destination. The guest does not configure hypervisor mirroring. Initial installation requires internet access for package and image downloads. The browser-facing dashboard uses the management IP rather than requiring external DNS; internal Docker service discovery is still used.

## Features

- LibreNMS, SmokePing, LibreSpeed and ntopng
- Prometheus, Grafana, Loki, Alloy and remote syslog
- Network scanner, packet capture, LLDP and iperf3 diagnostics
- Blackbox probes and optional vSphere, Redfish and Pure monitoring
- Apache Guacamole remote access
- Local Keycloak and OAuth2 Proxy SSO
- Network controls, backups, appliance status and template preparation

Open `https://<management-IP>/` after installation. The operator username is `chili`; the installer prompts for its password.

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

## Roadmap

v0.8.0 is planned to make the installer hypervisor-independent, including VMware, Proxmox/KVM, Hyper-V and other Linux-compatible hosts. Guest agents, network interface selection and template instructions will be generalized. Cross-platform deployment testing remains necessary.
