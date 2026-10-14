# Self-hosted homelab guide: home network, k3s and a media server

A set of step-by-step guides for building and looking after a home network with an isolated IoT network, local-only IPv6, and a small highly available k3s (Kubernetes) cluster that runs Pi-hole, Homebridge and Seerr, plus an optional media server (Plex, Sonarr, Radarr and a VPN'd downloader) beside it. Every guide comes from a real build, and records what went wrong as well as what worked.

The guides are **modular**. Each page stands on its own: if you only own one of these devices, or only want Pi-hole on k3s, go straight to that page. Each one lists what it needs first.

**New here?** Read [Overview](Overview) for how the pieces fit, then [Conventions](Conventions) for the example names and addresses used everywhere. To build everything from scratch, follow [From nothing to a full deployment](Build-from-nothing).

**Something is broken?** Go to [Troubleshooting](Troubleshooting). It is organised by symptom.

## Find your page

### By hardware

| You have | Guide |
| --- | --- |
| ASUS ZenWiFi XT8 (or another ASUS router on Asuswrt-Merlin) | [ASUS ZenWiFi XT8 router](ASUS-ZenWiFi-XT8-router) |
| A second XT8 as an AiMesh node | [AiMesh node](ASUS-AiMesh-node) |
| TP-Link Archer A7 v5 (or another OpenWrt device used as an access point) | [Archer A7 on OpenWrt](Archer-A7-on-OpenWrt) |
| TP-Link Archer AX21 on stock firmware | [Archer AX21 as an access point](Archer-AX21-access-point) |
| Raspberry Pi 4 or 5 | [Preparing a Raspberry Pi for k3s](Raspberry-Pi-for-k3s) |
| An Apple-silicon Mac you want in the cluster | [Mac as a k3s server in a Lima VM](Mac-in-a-Lima-VM) |

### By what you want to do

| You want | Guide |
| --- | --- |
| Ad-blocking DNS for the whole house that survives a node failing | [Pi-hole on k3s](Pi-hole-on-k3s), [DNS design](DNS-design) |
| A k3s cluster with no single point of failure | [HA k3s cluster](HA-k3s-cluster), [Load balancers](Load-balancers), [CoreDNS](CoreDNS) |
| A firewall on the nodes that does not break k3s | [Node firewall](Node-firewall) |
| Order instead of whatever DHCP handed out: address blocks, which devices need reservations, host names, which devices to exempt from roaming | [Address plan](Address-plan) |
| Smart devices kept away from your computers, but still controllable | [Isolated IoT network](Isolated-IoT-network) |
| The same IoT network on a second, non-ASUS access point | [Isolated IoT network](Isolated-IoT-network) |
| IPv6 on the LAN although your ISP offers none | [Local-only IPv6](Local-only-IPv6) |
| HomeKit for devices that do not support it | [Homebridge on k3s](Homebridge-on-k3s) |
| Homebridge reaching Kasa devices on the IoT network | [Kasa across networks](Kasa-across-networks) |
| Axis or Wyze cameras in the Home app | [Cameras](Homebridge-cameras) |
| A request app reachable from outside without opening a port | [Seerr behind a Cloudflare tunnel](Seerr-and-Cloudflare-tunnel) |
| A media library that fills itself: requests become downloads that land in Plex, named and sorted | [Media stack overview](Media-stack-overview), then [Plex Media Server](Plex-Media-Server), [Sonarr and Radarr](Sonarr-and-Radarr), [Jackett and Prowlarr](Jackett-and-Prowlarr) |
| Indexers that fail with "Challenge detected but FlareSolverr is not configured" working again (Cloudflare browser checks only, not captchas) | [FlareSolverr for Jackett and Prowlarr](FlareSolverr-for-Jackett-and-Prowlarr) |
| A download client on its own PC, with torrent traffic forced through a VPN | [qBittorrent on Windows behind a VPN](qBittorrent-on-Windows-with-a-VPN) |
| Home names working on a laptop with a corporate VPN | [Client devices](Client-devices) |
| To understand what your router log is telling you | [Router logging](Router-logging) |
| To build the whole thing from scratch, in order, including flashing the firmware | [From nothing to a full deployment](Build-from-nothing) |

### Running it

| Task | Guide |
| --- | --- |
| Prove a build or a change works | [Verification](Verification) |
| Back everything up, and keep secrets out of Git | [Backups and secrets](Backups-and-secrets) |
| Reboots, upgrades, periodic checks | [Maintenance](Maintenance) |
| See every node, pod, Service, ingress route and Pi-hole on one page (Prometheus and Grafana) | [Monitoring with Grafana](Monitoring-with-Grafana) |
| Where each firmware and software package comes from, and how to update it | [Software and firmware](Software-and-firmware) |
| Review the router and access point settings, and export them without leaking secrets | [Security review](Security-review) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Every external document these guides cite | [References](References) |

## Build order for the whole thing

The short version is below. The full version, with downloads, flashing, first boot, Helm and a checkpoint per phase, is [From nothing to a full deployment](Build-from-nothing). Each step depends on the ones above it. Skip what you do not have.

| # | Step | Guide |
| --- | --- | --- |
| 1 | Router: settings, IoT network, scripts | [XT8 router](ASUS-ZenWiFi-XT8-router), [Isolated IoT network](Isolated-IoT-network), [Local-only IPv6](Local-only-IPv6) |
| 2 | Mesh node and extra access points | [AiMesh node](ASUS-AiMesh-node), [Archer A7](Archer-A7-on-OpenWrt), [Archer AX21](Archer-AX21-access-point) |
| 3 | Prepare the cluster machines | [Raspberry Pi](Raspberry-Pi-for-k3s) |
| 4 | Cluster | [HA k3s cluster](HA-k3s-cluster) |
| 5 | Addresses for services | [Load balancers](Load-balancers), [CoreDNS](CoreDNS) |
| 6 | DNS for the house | [Pi-hole](Pi-hole-on-k3s), then point the router at it: [DNS design](DNS-design) |
| 7 | Optional fourth server | [Mac in a Lima VM](Mac-in-a-Lima-VM) |
| 8 | Apps | [Homebridge](Homebridge-on-k3s), [Kasa](Kasa-across-networks), [Cameras](Homebridge-cameras), [Seerr](Seerr-and-Cloudflare-tunnel) |
| 9 | Optional media server (a Mac and a Windows PC outside the cluster) | [Media stack overview](Media-stack-overview), [Plex](Plex-Media-Server), [qBittorrent behind a VPN](qBittorrent-on-Windows-with-a-VPN), [Jackett and Prowlarr](Jackett-and-Prowlarr), optionally [FlareSolverr](FlareSolverr-for-Jackett-and-Prowlarr), [Sonarr and Radarr](Sonarr-and-Radarr) |
| 10 | Optional hardening and monitoring | [Node firewall](Node-firewall), [Monitoring with Grafana](Monitoring-with-Grafana) |
| 11 | Tidy up addresses and names | [Address plan](Address-plan) |
| 12 | Prove it, back it up | [Verification](Verification), [Backups and secrets](Backups-and-secrets) |

Between steps 1 and 6 there is no Pi-hole yet, so nothing on the network should be told to use it. [DNS design](DNS-design) explains how to get through that window.

## How the pages are written

Every guide has the same parts, in the same order:

| Section | What it gives you |
| --- | --- |
| Summary table | The exact hardware and versions it was done on, what it should also work for, and what you need first |
| How it works | A short plain-language model, so the steps and the traps make sense |
| Steps | Numbered. Every command block says which machine to run it on |
| Check it | Commands with the result you should see |
| Pitfalls | Each trap: what happens, why, and how to avoid or recover from it |
| Troubleshooting | Symptom, cause, fix |
| Undo | How to back the change out |
| References | The official documentation behind the page |

Two labels matter:

- **"Applies to"** means the author did it on that exact hardware and version.
- **"Not verified"** means the step, script or claim was not run or confirmed by the author. Treat it as a starting point and test it yourself. Several scripts in `files/` were only syntax-checked or run against stand-in commands; each page says which.

## What is in this repository

| Folder | Contents |
| --- | --- |
| [`docs/`](https://github.com/paullstanley/self-hosted-homelab-guide/tree/main/docs) | The guides: `start-here`, `hardware`, `network`, `kubernetes`, `apps` (apps on the cluster and client devices), `media` (the optional media server: Plex, Sonarr, Radarr, Jackett or Prowlarr, FlareSolverr, qBittorrent), `operations` |
| [`files/`](https://github.com/paullstanley/self-hosted-homelab-guide/tree/main/files) | Working configuration files and scripts the guides use: router scripts, access point scripts, k3s configs, Helm values, MetalLB, Traefik, the node firewall, the media stack health checks in [`files/media/`](https://github.com/paullstanley/self-hosted-homelab-guide/tree/main/files/media), and the FlareSolverr manifest for the cluster in [`files/flaresolverr/`](https://github.com/paullstanley/self-hosted-homelab-guide/tree/main/files/flaresolverr) |
| [`extras/`](https://github.com/paullstanley/self-hosted-homelab-guide/tree/main/extras) | Older generic templates (Portainer, Flame, Homarr, code-server, cert-manager issuers, example Ingresses). Not part of the build described here and not maintained |

The same guides are also published on this repository's **Wiki** tab, with a sidebar. The wiki is generated from `docs/` by [`files/scripts/build-wiki.py`](https://github.com/paullstanley/self-hosted-homelab-guide/blob/main/files/scripts/build-wiki.py); edit the files in `docs/`, never the wiki pages.

Run commands that mention a path such as `files/pihole/values.yaml` from the root of a clone of this repository:

```sh
git clone https://github.com/<YOUR_ACCOUNT>/self-hosted-homelab-guide.git
cd self-hosted-homelab-guide
```

## Before you copy anything

- **All names, addresses, MAC addresses, the domain and the IPv6 prefix are examples.** [Conventions](Conventions) lists them and how to swap in yours.
- **Passwords and tokens are placeholders** in angle brackets, such as `<K3S_TOKEN>`. Never commit the real ones; [Backups and secrets](Backups-and-secrets) says where they belong.
- **Read a script before you run it**, especially the ones that change a router. Take the backup the page tells you to take first.
- This is one household's build, shared as-is with no warranty. Firmware and software move on; check the versions in each page's summary table against yours.

## Contributing

Corrections, additions for other hardware, and reports of steps that no longer work are welcome as issues or pull requests. Please keep the page structure above, say exactly what hardware and versions you tested on, and never include real passwords, tokens, public IP addresses or hardware MAC addresses.

## License

[MIT](https://github.com/paullstanley/self-hosted-homelab-guide/blob/main/LICENSE). Use it, change it, share it.

---

*This page is generated from [`README.md`](https://github.com/paullstanley/self-hosted-homelab-guide/blob/main/README.md). Edit it there, not here.*
