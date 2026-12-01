# VPS with /48 IPv6: Is the Prefix Actually Routed, What Does It Cost, and How Do You Split It Into /64s? (Plan Table + Pre-Order Checklist)

A /48 is the easy part. FranTech's Miami Ryzen KVM line puts one in every plan, starting at **$3.00/month** for the 512 MB slice, next to a dedicated IPv4 address, 10 GB of NVMe and 1 Gbps unmetered bandwidth. Around the market, WebHorizon SG lists a routed /48 at $3/month, Glitch Servers starts at £4.99/month and only hands over a /48 on request, and Scaleway gives Dedibox customers a free /48 that has to be ordered as its own step in the console.

The word that decides whether any of that is useful to you is **routed**, and most plan tables never print it. A routed /48 gives you 65,536 /64s you can hand to separate VLANs, each one a real subnet with SLAAC and its own PTR records. An on-link /64 gives you one network and a `ndppd` daemon babysitting neighbour discovery. This article covers how to tell the two apart before you pay, what each provider in this price range actually allocates, and the routing trap that makes a correctly delegated /48 look broken.

> **Short answer for most readers:** the FranTech Miami Ryzen KVM 512 MB at $3.00/month is the cheapest entry in this lineup that includes a /48, an IPv4 address and unmetered 1 Gbps, which is enough for a home or office relay serving a handful of /64s. Ask support to confirm in writing that the /48 is routed to your instance before you build on it.
>
> 👉 [Check the Miami Ryzen KVM 512 MB plan](https://my.frantech.ca/aff.php?aff=7343)

## The full FranTech Miami Ryzen KVM lineup

Every plan below ships with **1 IPv4 + /48 IPv6**, 1000 Mbit unmetered bandwidth and access to BGP sessions. The differences are RAM, core count and NVMe size.

| Plan | RAM | vCPU | NVMe | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- | --- |
| MIA RYZEN KVM 512MB | 512 MB | 1 | 10 GB | $3.00 | [Order 512 MB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 1GB | 1 GB | 1 | 20 GB | — | [Order 1 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 2GB | 2 GB | 1 | 40 GB | $10.00 | [Order 2 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 4GB | 4 GB | 1 | 80 GB | $20.00 | [Order 4 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 8GB | 8 GB | 2 | 160 GB | $38.00 | [Order 8 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 12GB | 12 GB | 3 | 240 GB | $56.00 | [Order 12 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 16GB | 16 GB | 4 | 320 GB | — | [Order 16 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 20GB | 20 GB | 5 | 400 GB | — | [Order 20 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 24GB | 24 GB | 6 | 480 GB | $115.00 | [Order 24 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 28GB | 28 GB | 7 | 560 GB | $130.00 | [Order 28 GB](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 32GB | 32 GB | 8 | 640 GB | — | [Order 32 GB](https://my.frantech.ca/aff.php?aff=7343) |

Sizes marked “—” were listed in the cart without a starting price displayed. All cores are quoted at 3.9 GHz or higher.

Two details worth pulling out of the cart copy. The 512 MB entry is the only plan in the list that does not show DDoS protection as an available option, so if the box is going to face the public internet, budget for the next size up. And every plan says “BGP Sessions Available”, which matters later if you want to announce your own prefix instead of using the one that comes attached.

## “1 IPv4 + /48 IPv6” does not tell you whether the block is routed

The cart copy is one line, and that line is the whole IPv6 story it gives you: `/48 IPv6`. No mention of routed, no mention of on-link, no mention of how many subnets you may carve out. That single missing word is worth one support ticket before you deploy anything.

There is a real difference behind it. When a provider **routes** a prefix to your instance, the upstream gateway has a route pointing your /48 at your VPS, and you are free to slice it into /56s or /64s and put each one behind a different interface, VLAN or tunnel. When a provider instead hands you an **on-link /64**, the whole /64 terminates on your NIC. You cannot subnet it further, and if you want your home LAN to use those addresses you end up running `ndppd` on the VPS to proxy neighbour discovery across a tunnel. It works, but every new VLAN means another proxy rule, and your entire address plan is one /64.

The test costs nothing. Open the network panel after provisioning and read what the IPv6 allocation says. If it reads “routed /48” or “routed /56”, you are done. If the block you were given is a different /48 from the transport subnet on your public interface, that also means it is routed. If all you see is a single /64 that matches the interface address, you have an on-link setup and no room to plan.

A forum thread from early 2025 makes the point about trusting the panel too early. A user reported a VirtFusion-based VPS showing a /48 that would not route, and the resolution was a ticket asking for the full /48 to be routed properly. The panel said /48 the whole time. Some providers conflate “we assign a /48” with “we route a /48 to your VM”, and the two are not the same thing.

## The /48 connected route that silently eats your return traffic

This is the part almost nobody writes down, and it is the reason people conclude their /48 “doesn’t work” when it does.

Providers that route a /48 to your instance often configure one address from that block directly on the public NIC with a **/48 mask**, for example `2401:4520:110b::a/48` on `enp3s0`. The kernel turns that into a connected route covering the entire /48 on the public interface. Now you build a WireGuard tunnel and route your LAN /64s through it. Two routes claim the same prefix, the public NIC wins on metric, and return traffic for your LAN clients leaves the wrong interface. Neighbour discovery for those addresses fails upstream, and the packets vanish without an ICMP error to tell you why.

The fix is to make the tunnel routes more specific than the public one. In the VPS’s WireGuard config, list **every /64 you actually serve** in the peer’s `AllowedIPs`:


[Peer]
PublicKey  = <MT_PUBKEY>
AllowedIPs = 2001:db8:0::2/128, 2001:db8:1::/64, 2001:db8:10::/64, 2001:db8:11::/64
PersistentKeepalive = 25


Longest prefix match does the rest: a /64 beats the /48 connected route, so `wg-quick` installs a more specific route that wins. Listing `2001:db8::/48` as one entry does nothing at all, because it has the same prefix length as the public route and the metric tie breaks the wrong way. Add a VLAN later and you must add its /64 to `AllowedIPs` and run `wg-quick down wg0 && wg-quick up wg0`.

Verification is one command. Run `ip -6 route get` against a client address inside one of your LAN /64s:


ip -6 route get 2001:db8:10::42


You want the answer to end in `dev wg0`. If it says `dev enp3s0`, the /48 connected route is still winning and that client’s return traffic is being dropped somewhere upstream while looking perfectly configured on both ends.

The address plan that falls out of a routed /48 is the reason to bother. One /48 becomes `:0::/64` for the tunnel transit, `:1::/64` for the main LAN, `:10::/64` for guest, `:11::/64` for IoT, and you still have 65,532 /64s left.

## How the rest of the market allocates /48s

Prices and policies below are as published by each provider, and the numbers do not line up into a single rule. Some give a /48 free by default, some charge for it, some only give it on request.

| Provider | Base allocation | How a /48 arrives | What to watch |
| --- | --- | --- | --- |
| FranTech (BuyVM) | /48 IPv6 + 1 IPv4 on every Miami Ryzen KVM plan, from $3.00/mo | Listed as standard in the cart | Cart does not use the word “routed” |
| Mythic Beasts | One /48 per account, shared by all your servers | Default allocation | Each server gets a single address inside it, not its own /64; self-installed OS needs manual static config |
| Scaleway Dedibox | Free /48 per account, splittable into /56 and /64 | Order from the console, delivered within 30 minutes | Activating SLAAC assigns one /128, not the /48, and not every model supports it |
| Glitch Servers | /64 per VPS | /48 available on request; larger blocks need RIPE justification | From £4.99/mo, PTR records self-service |
| Servitro | /64 per VPS, including the $1/mo plan | Bring your own /48 and announce it over BGP for $10/mo | Standard plans do not include a /48 |
| WebHorizon SG | Routed /48 | Included | $3/mo, 1 TB, $2.50/TB overage (figures from a third-party tutorial) |
| Hetzner Cloud | /64 per server | Not offered on Cloud | Gateway NDP-proxies the /64, transparent to you |
| Linode / Akamai | /64 default | Request a routed /64 or /56 by ticket, free | You do not get a /48 by default |
| Oracle Cloud | /56 routed to your VCN | Not applicable | Always-Free tier is usable for this |
| Vultr | On-link /64 | Reserved IPv6 costs $3/mo extra | No subnetting; needs `ndppd` |

The Scaleway case is the one most likely to mislead. The free /48 is real and it is splittable, but the “Activate IPv6 SLAAC” button in the server page assigns exactly **one /128** to that machine, and it is not available on every model. If you ordered a Dedibox expecting the button to attach the /48, you will spend an hour debugging something that was never supposed to happen.

Mythic Beasts runs the opposite model: the /48 belongs to your account rather than to a server, and new servers get individual addresses inside it. That is tidy for a fleet of small machines and awkward if what you wanted was a dedicated /64 per box. They also warn against firewalling ICMP, since auto-configuration depends on it, and they offer free NAT64/DNS64 plus an IPv4-to-IPv6 reverse proxy for IPv6-only servers. NAT64 only solves outbound traffic; the proxy is what lets IPv4-only visitors reach an IPv6-only host.

## What a /48 actually costs per month

The sticker price is not the cost. A widely cited third-party tutorial that builds the same setup two ways puts the difference at **$8/month versus $3/month** for identical functionality, and the gap comes from line items that do not appear in the headline plan price.

On the on-link /64 route (Vultr), the VPS is $5/month and the reserved IPv6 is another $3/month, for $8 fixed. Bandwidth overage runs $0.01/GB, you run `ndppd` on the VPS, and your LAN still only has one /64. On the routed /48 route (WebHorizon SG), the VPS is $3/month, the prefix is already routed so there is no reserved-IPv6 line, overage is $0.0025/GB, and there is no extra daemon. Those figures are the tutorial author’s own measurements on his setup, not a provider’s published rate card, so treat them as an illustration of the structure rather than a quote.

FranTech sits at $3.00/month for the 512 MB with the /48 included and **unmetered** bandwidth, which changes the arithmetic in a way that matters for a relay box. A relay carrying your household or office traffic around the clock is exactly the workload where per-GB overage quietly turns a cheap plan into an expensive one. Unmetered on 1 Gbps removes that variable entirely, at the cost of a Miami location and a 512 MB slice you may outgrow.

The optional BGP + BFD failover path adds its own running cost. The same tutorial measures BFD heartbeat traffic at roughly 3.4 GB/month, about $0.0085 at $2.50/TB, and reports sub-second failover (around 600 ms) against roughly 30 seconds for RouterOS’s `check-gateway=ping`. If your plan is metered tightly enough that quota null-routes are a routine event, that trade is worth considering. If 30 seconds of stalled IPv6 is tolerable, skip the extra daemon.

## Which slice to buy for which job

**One machine, one network, no subnetting.** A /64 is enough and a /48 buys you nothing. The FranTech 512 MB at $3.00/month still includes the /48, so there is no reason to hunt for a provider that withholds it, but do not pay a premium for prefix size you will never split.

**Multiple VLANs behind a router, SLAAC on each.** You need a routed /48 or routed /56, and anything on-link is disqualified. At $3.00/month with unmetered bandwidth and a /48 on every plan, FranTech is the cheapest thing in this comparison that plausibly fits, subject to the routed question below.

**Your own prefix, announced over BGP.** You need a provider offering BYOIP or BGP sessions. FranTech lists BGP sessions as available on every plan, Servitro charges $10/month to announce your /48 or /24 on AS213495, and the price and terms at FranTech need confirming with sales rather than assuming.

**Reverse DNS you can set yourself.** Mythic Beasts, Glitch Servers and Servitro all expose PTR management in their control panels, with Glitch and Servitro explicitly saying no ticket is needed. For mail servers and anything doing forward-confirmed reverse DNS, this is a real operational cost if it is ticket-only.

👉 [See the full Miami Ryzen KVM plan list and current prices](https://my.frantech.ca/aff.php?aff=7343)

## What to confirm before you pay

Six questions, in the order they will bite you:

1. **Does the allocation say “routed”?** Ask support whether the /48 is routed to your instance or terminated on-link. Get it in a ticket you can point at later.
2. **Is the /48 included or an add-on?** FranTech lists it in every plan with no separate line, Scaleway gives it free on request, Glitch gives it on request, Servitro does not give it at all on standard plans.
3. **Can you split it into /56s and /64s?** A routed /48 can be carved any way you like. An on-link /64 cannot be carved at all, and a single /128 from a SLAAC button is not a subnet.
4. **Is reverse DNS self-service?** If you are running mail, a ticket queue between you and a PTR change gets old quickly.
5. **What is the bandwidth rate, and is it metered?** FranTech quotes 1000 Mbit unmetered on every plan. Metered providers range from $0.0025/GB to $0.01/GB in the comparisons above, a 4x spread that dwarfs the plan price difference over a month of real traffic.
6. **What happens when you need a second /64?** A provider that hands out extra /64s free on request (Glitch) is easier to live with than one where every additional block needs justification.

If you already know you need a routed prefix and more than one /64 on the wire, the decision comes down to the cheapest plan that includes one without a separate line item. On the numbers above, that is FranTech’s $3.00/month 512 MB for a light relay, moving up the lineup once 512 MB of RAM or the missing DDoS option becomes a problem.

👉 [Start with the $3.00/month Miami Ryzen KVM 512 MB](https://my.frantech.ca/aff.php?aff=7343)
