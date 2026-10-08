# Overview

This wiki describes one complete home setup and breaks it into modules you can use separately. This page shows how the modules fit together, so that you can tell which ones you need and in what order.

Example addresses and names are explained in [Conventions](Conventions); substitute your own.

To build the whole thing in order, from flashing the firmware onwards, follow [From nothing to a full deployment](Build-from-nothing).

## The whole build on one page

```mermaid
flowchart TB
  internet([Internet]) --- router
  subgraph LAN["Main LAN 192.168.50.0/24 + local IPv6"]
    router["Router: ASUS XT8 on Asuswrt-Merlin<br/>192.168.50.1"]
    node["AiMesh node: second XT8"]
    apo["Access point: Archer A7 on OpenWrt<br/>192.168.50.3"]
    aps["Access point: Archer AX21, stock<br/>192.168.50.4"]
    subgraph cluster["k3s cluster: 4 servers on embedded etcd"]
      s1["server-1 (Pi) .5"]
      s2["server-2 (Pi) .6"]
      s3["server-3 (Pi) .7"]
      s4["server-4 (Mac VM) .146"]
    end
    api(["Kubernetes API .10<br/>kube-vip"])
    pihole(["Pi-hole .11<br/>MetalLB, 3 pods"])
    traefik(["Traefik .12<br/>MetalLB: web UIs"])
    media["media-1 (Mac) .2<br/>Plex, Sonarr, Radarr, Jackett"]
    torrent["torrent-pc (Windows) .16<br/>qBittorrent behind a VPN app"]
  end
  subgraph IOT["IoT network 192.168.101.0/24 (isolated)"]
    iot["Smart plugs, switches, bulbs"]
  end
  router --- node
  router --- apo
  router --- aps
  router --- cluster
  cluster --- api
  cluster --- pihole
  cluster --- traefik
  router -. "guest Wi-Fi, and VLAN 501 on the LAN ports" .- IOT
  apo -. "second SSID from VLAN 501" .- IOT
  s1 -. "Homebridge: allowed in by 3 router rules" .-> iot
  router --- media
  router --- torrent
  torrent -. "writes downloads to the Mac's share (SMB)" .-> media
```

## What each part does

| Part | Job | Guide |
| --- | --- | --- |
| Router | Internet, DHCP, Wi-Fi, the guest/IoT network, and forcing every device's DNS to Pi-hole | [ASUS ZenWiFi XT8](ASUS-ZenWiFi-XT8-router) |
| AiMesh node | Extends the router's Wi-Fi, including the IoT network | [AiMesh node](ASUS-AiMesh-node) |
| OpenWrt access point | More Wi-Fi coverage; also broadcasts the IoT network as a second SSID | [Archer A7 on OpenWrt](Archer-A7-on-OpenWrt) |
| Stock access point | More Wi-Fi coverage, nothing else | [Archer AX21](Archer-AX21-access-point) |
| Cluster machines | Three Raspberry Pis and one Mac VM, all k3s servers | [Raspberry Pi](Raspberry-Pi-for-k3s), [Mac in a Lima VM](Mac-in-a-Lima-VM) |
| k3s | Runs the apps and restarts them elsewhere when a machine dies | [HA k3s cluster](HA-k3s-cluster) |
| kube-vip | One address for the Kubernetes API that moves between the Pis | [Load balancers](Load-balancers) |
| MetalLB | Gives services their own LAN addresses (.11, .12) | [Load balancers](Load-balancers) |
| Traefik | One address for every web UI, by host name, with HTTPS | [Load balancers](Load-balancers) |
| CoreDNS | DNS inside the cluster | [CoreDNS](CoreDNS) |
| Pi-hole | DNS and ad-blocking for the house, three copies | [Pi-hole](Pi-hole-on-k3s) |
| Homebridge | Brings non-HomeKit devices and cameras into Apple Home | [Homebridge](Homebridge-on-k3s) |
| Seerr | Media request app, reachable from outside through a tunnel | [Seerr](Seerr-and-Cloudflare-tunnel) |
| Media stack (optional, outside the cluster) | Plex streams the library; Sonarr and Radarr turn requests into downloads and file the results; Jackett or Prowlarr searches the indexers; qBittorrent downloads on a separate Windows PC bound to a VPN. Start with the overview | [Media stack overview](Media-stack-overview), [Plex Media Server](Plex-Media-Server), [Sonarr and Radarr](Sonarr-and-Radarr), [Jackett and Prowlarr](Jackett-and-Prowlarr), [qBittorrent on Windows behind a VPN](qBittorrent-on-Windows-with-a-VPN). Optional: [FlareSolverr](FlareSolverr-for-Jackett-and-Prowlarr) on the cluster, for indexers behind Cloudflare's browser check |

## The design decisions, and where each is explained

| Decision | Why | Where |
| --- | --- | --- |
| Pi-hole is the only DNS server devices are given, and the router redirects anything that tries another | One place to block, name and log | [DNS design](DNS-design) |
| Cluster nodes use outside DNS, never Pi-hole | A node must be able to start Pi-hole without Pi-hole | [DNS design](DNS-design), [Raspberry Pi](Raspberry-Pi-for-k3s) |
| IoT devices live on their own isolated network | A cheap smart plug should not be able to reach a laptop | [Isolated IoT network](Isolated-IoT-network) |
| The home-automation server may open connections into the IoT network, never the other way round | Control without exposure | [Isolated IoT network](Isolated-IoT-network), [Kasa across networks](Kasa-across-networks) |
| Local IPv6 addresses but no IPv6 default route | Local IPv6 works; internet traffic stays on IPv4 because the ISP has no IPv6 | [Local-only IPv6](Local-only-IPv6) |
| Every cluster machine is a server on embedded etcd | Any one machine can fail | [HA k3s cluster](HA-k3s-cluster) |
| k3s's built-in load balancer is off; MetalLB hands out addresses | The built-in one publishes services on every node and collides with MetalLB | [Load balancers](Load-balancers) |
| As few load-balancer addresses as possible; web apps share Traefik's | Less to track and to reserve | [Load balancers](Load-balancers) |
| Homebridge is a single pod on the node's own network | HomeKit pairs with one bridge identity; discovery needs the real LAN | [Homebridge](Homebridge-on-k3s) |
| Anything addressed by IP gets a reservation; anything carried around stays dynamic; stationary Wi-Fi devices are exempt from roaming | Names and integrations keep working, and smart plugs stop being kicked between mesh units | [Address plan](Address-plan) |
| Access points only bridge: no routing, DHCP or firewall on them | One router makes every decision | [Archer A7](Archer-A7-on-OpenWrt), [Archer AX21](Archer-AX21-access-point) |
| The media apps run natively on one Mac that holds the disks; only the downloader sits on a second PC behind a VPN | The VPN covers one machine and one program; Plex keeps a normal connection; imports stay hardlinks on one volume | [Media stack overview](Media-stack-overview) |

## The parts that cost the most time

If you are short of time, read these first. Each was a real, hard-to-find fault.

| Problem | Where it is written up |
| --- | --- |
| A server on the LAN could not reach devices on the ASUS guest network, although the firewall rules looked right. ASUS guest isolation is done in `ebtables`, not `iptables` | [Isolated IoT network](Isolated-IoT-network) |
| The router sent no IPv6 advertisements. With IPv6 disabled in the UI, the firmware's IPv6 OUTPUT policy is DROP | [Local-only IPv6](Local-only-IPv6) |
| The built-in k3s load balancer took addresses meant for MetalLB | [Load balancers](Load-balancers) |
| Nodes that used Pi-hole for their own DNS could not pull the Pi-hole image after a restart | [DNS design](DNS-design) |
| A host-network pod on a dual-stack cluster failed DNS lookups a few times an hour (`getaddrinfo ENOTFOUND`) | [CoreDNS](CoreDNS), [Homebridge](Homebridge-on-k3s) |
| Pi-hole's web UI logged in and immediately logged out with three pods | [Pi-hole](Pi-hole-on-k3s) |
| Leftover `server` folders stopped the conversion to embedded etcd | [HA k3s cluster](HA-k3s-cluster) |
| A Mac VM joined the cluster on the wrong interface and under the wrong name | [Mac in a Lima VM](Mac-in-a-Lima-VM) |
| A Cloudflare tunnel returned 502 after Traefik moved to its own address | [Seerr](Seerr-and-Cloudflare-tunnel) |
| The router log grew to 25 MB because log rotation had been failing silently every night | [Router logging](Router-logging) |
| Home names did not resolve on a laptop with a corporate VPN | [Client devices](Client-devices) |
| Imports to a second media disk were full copies instead of hardlinks, so every seeding download took its space twice | [Media stack overview](Media-stack-overview#folder-layout-and-why-one-filesystem-matters) |

## What you can leave out

| If you do not have or want | Skip | Nothing else changes except |
| --- | --- | --- |
| IPv6 | [Local-only IPv6](Local-only-IPv6) | Use an IPv4-only k3s config and drop the IPv6 pool and addresses from MetalLB and Pi-hole; the pages say where |
| An IoT network | [Isolated IoT network](Isolated-IoT-network), [Kasa across networks](Kasa-across-networks) | Homebridge reaches devices on the LAN directly |
| A mesh node or extra access points | Those hardware pages | Nothing |
| The Mac | [Mac in a Lima VM](Mac-in-a-Lima-VM) | Three servers is already a complete highly available cluster |
| A media server | The media pages, starting at [Media stack overview](Media-stack-overview) | Seerr has nothing to send requests to; skip it too |
| A cluster at all | Everything under Kubernetes and Apps, except the media pages, which run outside the cluster (FlareSolverr can run on the Mac instead) | The router, access point, IoT and logging pages still apply |
| ASUS hardware | The two ASUS pages | The ideas in [DNS design](DNS-design) and [Local-only IPv6](Local-only-IPv6) carry over, but the commands are Asuswrt-Merlin specific |

---

*This page is generated from [`docs/start-here/overview.md`](https://github.com/paullstanley/self-hosted-homelab-guide/blob/main/docs/start-here/overview.md). Edit it there, not here.*
