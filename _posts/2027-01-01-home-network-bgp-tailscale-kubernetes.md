---
layout: post
title: Home Network Architecture with OpenWrt BGP, Tailscale, and Kubernetes
excerpt: How two Kubernetes clusters advertise Service VIPs to OpenWrt over BGP, and how Tailscale brings them to remote devices — plus the ACL, DNS, and troubleshooting notes that keep it running.
date: 2027-01-01
tags: [openwrt, kubernetes, tailscale, bgp]
comments: true
---

This post describes one home network built from three parts:

- **OpenWrt** runs Bird and acts as the LAN gateway and Tailscale subnet router.
- **Two Kubernetes clusters** run MetalLB and advertise Service VIPs to OpenWrt over BGP.
- **Tailscale** extends the LAN and the Service pools to remote devices.

Clients never speak BGP. They send traffic to their default gateway, and OpenWrt forwards it to the node that owns the VIP.

For the BGP reboot-resilience deep dive (nftables `notrack`, `ebgpMultiHop`), see [MetalLB BGP Sessions Failing After Router Reboot]({% post_url 2026-04-26-metallb-bgp-with-openwrt %}). For the proxy stack (mihomo) on the router, see [OpenWrt Network Services]({% post_url 2026-04-26-openwrt-network-services %}).

## Topology

![Home network architecture](/assets/img/network-architecture.svg)

*Solid lines are traffic paths. Dashed lines are eBGP sessions from the MetalLB speakers to the router.*

## Addressing plan

| Range or value | Purpose |
| --- | --- |
| `192.168.1.0/24` | LAN (wired and Wi-Fi). Gateway `192.168.1.1` |
| `192.168.101.0/24` | WAN uplink |
| `192.168.253.0/24` | MetalLB pool, waukeen cluster |
| `192.168.254.0/24` | MetalLB pool, tymora cluster |
| `100.64.0.0/10` | Tailscale CGNAT range |
| AS `65001` | OpenWrt (Bird) |
| AS `65009` | waukeen MetalLB speaker |
| AS `65008` | tymora MetalLB speaker |

Keep the Service pools outside the LAN range. A client then treats a VIP as off-link and sends it to the gateway. No proxy ARP is needed.

## BGP: advertising Service VIPs

### How it works

Each cluster's MetalLB speaker opens an eBGP session with Bird on OpenWrt. For every LoadBalancer Service, the speaker announces a `/32`. Bird installs it in the kernel:

```
ip route
192.168.253.4 via 192.168.1.2   dev br-lan proto bird
192.168.254.10 via 192.168.1.182 dev br-lan proto bird
```

Bird is passive. The speaker initiates the connection, so it reconnects on its own after a restart.

### Bird configuration

```
template bgp k8s {
    local 192.168.1.1 as 65001;
    graceful restart on;      # keep routes while the speaker restarts
    passive on;               # wait for the speaker to connect
    ipv4 {
        import all;           # accept /32 Service routes
        export none;          # never push routes into the cluster
    };
}

protocol bgp waukeen from k8s {
    multihop;
    neighbor 192.168.1.2 as 65009;
    bfd on;                   # direct link: BFD is stable here
    ipv4 { import filter { if net ~ [192.168.253.0/24+] then accept; else reject; }; };
}

protocol bgp tymora from k8s {
    multihop;
    neighbor 192.168.1.182 as 65008;
    bfd off;                  # see "Known issues" below
    ipv4 { import filter { if net ~ [192.168.254.0/24+] then accept; else reject; }; };
}

protocol kernel {
    ipv4 { export where source != RTS_DEVICE; };   # write BGP routes only
}
```

Three details matter:

1. **Import filters** accept only the cluster's own pool. A misconfigured speaker cannot inject other prefixes.
2. **Kernel export** excludes device routes. Writing connected routes back to the kernel conflicts with netifd.
3. **`multihop` must be set on both sides.** On the MetalLB side, set `ebgpMultiHop: true` on the `BGPPeer`.

### MetalLB configuration

Apply one `BGPPeer` per cluster. Only `myASN` differs.

```yaml
apiVersion: metallb.io/v1beta2
kind: BGPPeer
metadata:
  name: openwrt
  namespace: metallb-system
spec:
  peerAddress: 192.168.1.1
  peerASN: 65001
  myASN: 65008            # 65009 on the waukeen cluster
  ebgpMultiHop: true
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: service-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.254.200-192.168.254.250
---
apiVersion: metallb.io/v1beta1
kind: BGPAdvertisement
metadata:
  name: adv
  namespace: metallb-system
spec:
  ipAddressPools: [service-pool]   # one /32 per Service by default
```

### Verify

```bash
# OpenWrt
birdc show protocols     # both sessions: Established
birdc show route         # one /32 per Service
ip route show proto bird # same routes in the kernel

# Any LAN client
curl http://<service-vip>/
```

### Known issues

| Symptom | Cause | Fix |
| --- | --- | --- |
| Session stuck in `Passive` with `BFD session down` | Bird ties the BGP session to the BFD state. Multi-hop BFD may not interoperate with the speaker's BFD profile | Set `bfd off` on that session and rely on BGP keepalives |
| Routes missing for minutes after a node reboot | The speaker pod starts with the node | Wait for the pod to reach `Running`. It re-announces automatically |
| Route present, connection refused | The node does not handle the VIP yet (kube-proxy, IPVS, or CNI not ready) | Fix the node. The router is not involved |

## Tailscale: remote access

### Subnet router

OpenWrt advertises three routes:

| Route | Purpose |
| --- | --- |
| `192.168.1.0/24` | LAN |
| `192.168.253.0/24` | waukeen Service pool |
| `192.168.254.0/24` | tymora Service pool |

Two rules apply:

- The subnet router advertises only **statically configured** prefixes. It does not follow BGP-learned routes. Add every new pool to the advertised routes by hand.
- This router is a tagged node managed as an app connector. Local edits to `AdvertiseRoutes` are overwritten by the control plane. Change routes in the admin console.

Check the effective routes with `tailscale status --json` and read `Self.PrimaryRoutes`.

### ACL design

The policy uses grants and ipsets:

```json
"grants": [
  {
    "src": ["<tailnet-owner>"],
    "dst": ["ipset:lan", "ipset:kubernetes"],
    "ip":  ["udp:*", "tcp:*"]
  },
  {
    "src": ["<other-member>"],
    "dst": ["ipset:kubernetes"],
    "ip":  ["tcp:*"]
  }
],
"ipsets": {
  "ipset:lan":        ["add 192.168.1.0/24"],
  "ipset:kubernetes": ["add 192.168.253.0/24", "add 192.168.254.0/24"]
}
```

- The **owner** reaches the LAN and all Service pools over TCP and UDP. This covers SSH, HTTP, and DNS.
- **Other members** reach only the Service pools, and only over TCP. They cannot enter the LAN.
- The subnet router filters in user space. Traffic that matches no grant is dropped before it reaches the kernel forwarding path.

### Common pitfalls

| Pitfall | Explanation | Fix |
| --- | --- | --- |
| The router's own Tailscale IP is in no ipset | Traffic to the node's `100.x` address (LuCI, SSH) is dropped even when the LAN prefix is allowed | Add the node's Tailscale `/32` to an ipset |
| Internal hostnames do not resolve remotely | Remote devices use MagicDNS, which does not know internal names | Add a split-DNS entry for the internal domain |
| A new Service pool is unreachable remotely | The subnet router does not advertise it yet | Add it to the advertised routes and to the ipsets |

### DNS for internal names

dnsmasq on OpenWrt serves internal names. For example, `multica.dev.lan` points to the istio gateway VIP `192.168.253.4`. Two settings make this work for remote devices:

1. Disable `local-service` on dnsmasq. OpenWrt enables it by default, and it rejects queries from Tailscale source addresses.

```
uci set dhcp.@dnsmasq[0].localservice='0'
uci commit dhcp && /etc/init.d/dnsmasq restart
```

2. Add a split-DNS entry in the Tailscale admin console: internal domain → `192.168.1.1`. This address is already covered by `ipset:lan`.

Remote devices then resolve the name through the tunnel and connect to the VIP through the forwarded path.

### SSH

| Method | Status |
| --- | --- |
| Plain SSH over the tunnel to a LAN address (`ssh 192.168.1.x`) | Works. Covered by `ipset:lan` and `tcp:*`. Authentication uses each host's own sshd |
| SSH to a node's Tailscale IP | Requires adding that `/32` to an ipset |
| Tailscale's built-in SSH server | Not enabled. Plain SSH with keys is sufficient here |

Servers must stay reachable without a desktop login: enable `sshd` at boot, keep network connections system-wide in NetworkManager, and disable idle suspend.

## Kubernetes: Service pools and access paths

| Cluster | Nodes | AS | Pool | Services |
| --- | --- | --- | --- | --- |
| waukeen | Single node (control plane and workloads) | 65009 | `192.168.253.0/24` | multica (istio gateway), and others |
| tymora | Separate cluster | 65008 | `192.168.254.0/24` | Self-hosted services |

The clusters are independent. Each runs its own CNI and MetalLB. They share only the exit router.

### Access paths

```
LAN client     --> OpenWrt --(Bird route)--> node (kube-proxy/IPVS) --> Pod
Remote device  --> Tailscale --> OpenWrt --> same path (ACL must allow the pool)
```

- A LAN client sends a VIP to its gateway because the VIP is off-link.
- A remote device needs the pool in `ipset:kubernetes`.
- Return traffic follows the node's default gateway back to the router. The path is symmetric, and no SNAT is needed. The client IP is preserved.

### DNS distribution

dnsmasq on the router serves internal names to both LAN and remote clients:

```
# /etc/config/dhcp
config domain
    option name 'multica.dev.lan'
    option ip  '192.168.253.4'
```

The record points to the cluster's ingress VIP. The gateway routes by HTTP `Host` header. If every name under one domain uses the same gateway, use a wildcard instead: `address=/dev.lan/192.168.253.4`.

### Authentication without email

[Multica](https://github.com/multica-ai/multica) supports email verification codes and Google OAuth. It has no local password login. Three modes work for a private deployment:

| Mode | Configuration | Use when |
| --- | --- | --- |
| Log lookup | No mail backend. The code is printed in the backend pod log | One-off login |
| Fixed code | `backend.config.appEnv: development`, `MULTICA_DEV_VERIFICATION_CODE` in the Secret, and `backend.config.accessAllowedEmails` as an allowlist | Long-term use on a private network. Behaves like a password |
| Real email | `RESEND_API_KEY` in the Secret, or an SMTP relay via `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` | You need outbound mail |

Use the fixed-code mode only on an instance that is reachable from a private network, and always pair it with the `ACCESS_ALLOWED_EMAILS` allowlist. Disable it before exposing the instance publicly.

## Troubleshooting quick reference

| Symptom | Check |
| --- | --- |
| VIP pings, but the port is closed | Node-side Service handling (kube-proxy, IPVS, CNI) |
| VIP reachable from the LAN but not remotely, or the reverse | Tailscale ipsets and grants |
| Internal hostname does not resolve | dnsmasq record, `localservice`, split DNS |
| BGP routes disappeared | Speaker pod state, `BGPPeer` AS and `ebgpMultiHop`, `birdc show bfd sessions` |
