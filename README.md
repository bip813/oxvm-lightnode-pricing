# oxvm vs lightnode: Which Is Cheaper, Which Regions Actually Matter, and What the Hourly Billing Hides (Full OXVM Plan Table)

OXVM starts at **$3.39/month** for a 1 vCPU / 1 GB box in Hong Kong, Tokyo, Singapore, London, Washington or Ho Chi Minh City. LightNode's cheapest listed plan is **$7.71/month**, and for that money you get 2 GB of RAM and 50 GB of NVMe instead of 1 GB and 20 GB. So the two brands are not really fighting over the same tier: OXVM goes lower on price and smaller on specs, LightNode starts one size up.

That gap shapes everything below. If you want the absolute lowest monthly bill and can live with 1 GB of RAM, OXVM wins on price. If you want 2 GB as your floor, LightNode's Start plan is actually the cheaper of the two at that spec level. The rest of this comparison covers the parts that decide whether a server is usable six months in: real monthly cost, where the nodes are, what the network is like, and which features simply are not there.

## Quick take before the tables

> **Cheapest entry point:** OXVM at $3.39/mo (1 vCPU, 1 GB, 20 GB NVMe, 200 GB traffic) in six regions including Hong Kong, Tokyo and Singapore. Best for a proxy, a small bot, a single low-traffic site, or a test box.
>
> **Better 2 GB value:** LightNode Start at $7.71/mo gives 1 vCPU, 2 GB DDR4, 50 GB NVMe and 1 TB of traffic. OXVM's closest equivalents in Frankfurt are $9.09 (400 GB traffic) and $11.39 (1024 GB traffic). Check regional pricing before assuming that holds everywhere.
>
> **Widest geography:** LightNode, with 40+ locations (vpsbenchmarks counts 42). Asia alone accounts for 20 of them.
>
> **Billing that surprises people:** LightNode bills hourly, keeps charging while a server is stopped, and caps a single configuration at 672 billed hours per month.

👉 [Check OXVM's current entry plans and pricing](https://oxvm.io/i/QG69BML9)

## OXVM plans: the full Frankfurt price list

Frankfurt is the region where OXVM publishes its complete 13-plan table, so it works as the reference for how the lineup scales. Other regions carry 10+ configurations each with different starting prices.

| Plan (vCPU / RAM) | System disk | Port and monthly traffic | Price/mo | Order |
| --- | --- | --- | --- | --- |
| 1 vCPU / 1 GB | 40 GB NVMe | 30 Mbps, 200 GB | $6.69 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 2 GB | 40 GB NVMe | 200 Mbps, unmetered | $8.99 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 1 vCPU / 1 GB | 40 GB NVMe | 30 Mbps, 1024 GB | $9.09 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 1 vCPU / 2 GB | 40 GB NVMe | 30 Mbps, 400 GB | $9.09 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 1 vCPU / 2 GB | 40 GB NVMe | 30 Mbps, 1024 GB | $11.39 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 2 GB | 60 GB NVMe | 30 Mbps, 600 GB | $11.39 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 4 GB | 80 GB NVMe | 30 Mbps, 3072 GB | $11.49 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 4 GB | 80 GB NVMe | 30 Mbps, 800 GB | $13.59 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 2 GB | 60 GB NVMe | 30 Mbps, 2048 GB | $14.19 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 2 vCPU / 4 GB | 50 GB NVMe | 200 Mbps, unmetered | $14.29 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 4 vCPU / 4 GB | 100 GB NVMe | 30 Mbps, 3072 GB | $23.79 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 4 vCPU / 8 GB | 120 GB NVMe | 30 Mbps, 4096 GB | $28.09 | [Get this plan](https://oxvm.io/i/QG69BML9) |
| 4 vCPU / 8 GB | 100 GB NVMe | 200 Mbps, unmetered | $46.49 | [Get this plan](https://oxvm.io/i/QG69BML9) |

Two things stand out in that table. First, OXVM sells traffic and port speed as separate dimensions, so the same 1 vCPU / 2 GB box costs $9.09 on a 30 Mbps cap and appears again at $11.39 with 1024 GB of traffic. Second, the unmetered plans push the port to 200 Mbps and charge a clear premium for it: $8.99 for 2 vCPU / 2 GB unmetered versus $11.39 for 2 vCPU / 2 GB with 600 GB of metered traffic.

### Starting prices by region

| Region | From | Entry configuration |
| --- | --- | --- |
| Hong Kong, Tokyo, Singapore | $3.39 | 1C1G, 20 GB, 30M, 200 GB |
| London, Washington, Ho Chi Minh City | $3.39 | 1C1G, 20 GB, 30M, 200 GB |
| Los Angeles | $4.39 | 2C1G, 30 GB, 200M, unmetered |
| Taipei, Seoul, Bangkok, Jakarta | $4.69 | 1C1G, 40 GB, 30M, 200 GB |
| Manila, Mumbai, Dubai | $4.69 | 1C1G, 40 GB, 30M, 200 GB |
| Frankfurt, São Paulo | $6.69 | 1C1G, 40 GB, 30M, 200 GB |

Los Angeles is the odd one out. It costs a dollar more than the $3.39 tier but ships 2 vCPU, a 200 Mbps port and unmetered traffic, which makes it the best raw specs per dollar in the entire lineup if North America latency is acceptable.

👉 [Start with the $3.39 Hong Kong, Tokyo or Singapore plan](https://oxvm.io/i/QG69BML9)

## LightNode plans, for reference

| Plan | vCPU / RAM | Disk | Traffic | Price/mo |
| --- | --- | --- | --- | --- |
| Start | 1 vCPU / 2 GB DDR4 | 50 GB NVMe | 1 TB | $7.71 |
| Agency | 2 vCPU / 4 GB DDR4 | 50 GB NVMe | 2 TB | $14.70 |
| Premium | 4 vCPU / 8 GB DDR4 | 50 GB NVMe | 3 TB | $27.70 |
| Enterprise | 8 vCPU / 16 GB DDR4 | 50 GB NVMe | 4 TB | $52.70 |

LightNode lists no free plan. Hourly billing is available alongside monthly. One caveat on the top tier: vpsbenchmarks recorded Enterprise at **$54.11** in a table dated 12 November 2026, two days before the $52.70 figure above was published. Treat the Enterprise price as needing confirmation on the order page rather than a fixed number.

Every LightNode plan uses the same 50 GB NVMe disk regardless of tier, which is unusual. Going from Start to Enterprise multiplies RAM by eight and CPU by eight, but disk stays flat. For a database that grows, that is a real constraint.

## What the monthly price does not tell you

LightNode's own billing terms, as recorded from its configuration pages, contain three rules that change the arithmetic:

- Servers are settled **by the hour**, and any partial hour counts as a full hour.
- A **stopped server keeps billing**. Charges stop when the instance is released, not when it is powered off.
- A single configuration is billed for **at most 672 hours per month**.

672 hours is 28 days. For a server that runs continuously, that cap works in your favour in a 30 or 31 day month. For anyone who assumes shutting a box down pauses the meter, it does the opposite: you pay for a powered-off machine until you delete it.

The hourly rate and the monthly figure are two views of the same config. LightNode's Hong Kong page, configured as shared CPU, 1 vCPU / 2 GB, 50 GB system disk, BGP and 1000 GB metered traffic, showed **$0.016/hour** with a page estimate of about **$10.41/month**. That $10.41 is not the same number as the $7.71 Start plan: different region, different network option. Comparing them as if they were the same price is the most common mistake in LightNode write-ups.

OXVM's public material describes monthly billing with 3, 6 and 12 month terms available. No hourly option is documented, so the "spin it up for an afternoon" use case belongs to LightNode for now.

## Bandwidth: three different numbers, three different products

LightNode gets described three ways in three places, and all three are technically correct for different configurations:

- **1 Gbps unmetered** appears in an unmetered-bandwidth roundup that lists LightNode third, covering Turkey, UAE, Thailand, Vietnam, Cambodia, Hong Kong, Singapore, Japan, Germany, UK, Canada and Russia.
- **Metered, 1000 GB** is what the Hong Kong configuration page shows when you select the traffic-based network option, with overage charged by usage or speed limited depending on the plan type.
- **1 TB to 4 TB** is how the four standard plans are written up, scaling with tier.

If you buy expecting a 1 Gbps unmetered port and land on a metered 1000 GB Hong Kong plan, that is a configuration mismatch, not a billing error. Decide which network model you need before you pick a region.

OXVM splits the same decision more explicitly. Its Frankfurt table lets you pick 30 Mbps with a traffic allowance or 200 Mbps unmetered, and the price difference is visible up front rather than buried in a network-type dropdown.

## Coverage versus network quality

LightNode's selling point is breadth. 40+ locations, 20 of them in Asia, including Istanbul, Dubai, Bangkok, Ho Chi Minh City, Phnom Penh, Hong Kong, Singapore, Seoul, Tokyo, Frankfurt, London, Moscow and Toronto. Its headquarters are in Hong Kong.

Independent performance grades tell a more mixed story. vpsbenchmarks tested two LightNode plans:

| Plan | Trial date | Web perf | Raw CPU | Stability | Disk IO | Network |
| --- | --- | --- | --- | --- | --- | --- |
| Agency $14.70 | 17 Jul 2025 | C | E | A | B | F |
| Enterprise $54.11 | 10 Oct 2025 | D | C | D | C | F |

Network performance came out **F** on both. Stability went from A on one plan to D on the other, which says the experience varies by plan and by batch rather than being consistent across the brand. Both trials are from 2025, more than a year before this comparison, so treat them as history rather than a current verdict. Instance creation time was measured on only two LightNode samples at a 90 second average, which is too small a sample to conclude anything about provisioning speed.

OXVM publishes no third-party benchmark results that I could find. Its region list is 16 locations, narrower than LightNode's 40+, but it covers the ones that matter for Asia-Pacific and Gulf traffic: Hong Kong, Tokyo, Singapore, Seoul, Taipei, Bangkok, Jakarta, Manila, Ho Chi Minh City, Mumbai and Dubai. If your users are in Southeast Asia or the Middle East, both providers put a node close to them. LightNode simply has more cities to choose from in between.

## Features that are not there

LightNode's feature set, per vpsbenchmarks:

| Feature | LightNode |
| --- | --- |
| Backups | Yes |
| Block storage | Yes |
| Hourly billing | Yes |
| SSH key setup | Yes |
| Firewall | Yes |
| Object storage | No |
| Load balancer | No |
| DDoS protection | No |
| IPv6 | No |

The IPv6 omission matters more than it used to. If your application stack, monitoring or internal networking assumes IPv6, LightNode is a dead end regardless of price. No DDoS protection means you are relying on your own mitigation or a third-party proxy in front of the box. No object storage or load balancer means any architecture beyond a single server needs a different provider.

LightNode does support KVM virtualisation, full root, Linux and Windows images, custom images, snapshots, dedicated static IPs, security groups, and WordPress or BT-Panel application images.

OXVM's published feature list covers Debian, Ubuntu, Rocky Linux, CentOS and Windows Server with self-service reinstalls, a browser VNC console that supports paste, up to 10 security groups per account applicable across multiple servers, self-service start/stop/reboot/password reset/traffic monitoring/auto-renew toggles, API access for ordering and management, and passkey login. Backups, snapshots and IPv6 are not mentioned in its public material. Do not assume they exist.

## Payment and refunds

OXVM accepts cards, Apple Pay, Google Pay, Alipay and USDT (TRC20), with email-only sign-in and no identity verification. Servers are provisioned automatically, typically within a minute or two of payment.

The refund mechanism is the most concrete thing either brand publishes. Deleting a server yourself triggers an automatic refund to account balance:

- Delete within **72 hours** of the period starting, and the first month is refunded pro rata by day.
- Delete after 72 hours, and any months that have not started yet are refunded in full.
- Balance can be withdrawn on request.

That structure lets you test a region for up to three days at roughly the daily rate, which is a cheaper way to check latency from your actual users than committing to a month. LightNode's public material does not describe an equivalent refund policy, so if exit terms matter to you, ask before paying.

👉 [Open an OXVM account and test a region for 72 hours](https://oxvm.io/i/QG69BML9)

## Discounts and what they actually cover

The referral path used for the links in this article carries a **10% first-order discount** with code **QG69BML9**. Whether that applies to every plan, every billing term, or stacks with other promotions is not stated, so confirm the final number on the checkout page rather than assuming a permanent 10% off.

OXVM has also run a launch promotion giving Gmail-registered new users **$3.39 off their first month**, which makes the $3.39 plan free for month one. It was capped at 100 accounts and each Gmail address could use it once. A capped launch offer announced in late November may well be exhausted by now, so treat it as something to look for at checkout, not something to count on.

## Picking by situation

**You need the lowest possible monthly bill.** OXVM at $3.39. Nothing in LightNode's lineup comes close, because its floor is a 2 GB plan at $7.71.

**You want 2 GB of RAM as a minimum.** LightNode Start at $7.71 with 50 GB NVMe and 1 TB traffic beats OXVM's $9.09 and $11.39 Frankfurt equivalents on price and disk. Verify the regional price first, since OXVM's non-European regions start lower.

**Your users are spread across many countries.** LightNode, on location count alone. 40+ cities including Moscow, Istanbul and Phnom Penh that OXVM does not list.

**You need Windows.** Both offer Windows Server images. A 1 GB box will not run it comfortably, so budget for 2 GB or more on either platform, which puts you in LightNode's $7.71 tier or OXVM's $8.99 to $14.29 range.

**You want unmetered bandwidth at a low price.** OXVM's Los Angeles plan at $4.39 gives 2 vCPU, 1 GB, a 200 Mbps port and unmetered traffic. That is the cheapest unmetered entry in either lineup. LightNode's unmetered option is documented as a 1 Gbps port subject to fair-use throttling, but you need to confirm which plans actually carry it.

**You need IPv6, DDoS protection, object storage or a load balancer.** Neither brand is the answer. LightNode explicitly does not offer them; OXVM does not document them. Look elsewhere rather than buying and discovering the gap later.

**You want to test a region for a few days.** LightNode bills hourly, but remember that stopping the server does not stop the meter. OXVM's 72-hour pro-rata refund is the cleaner short-term exit.

👉 [See the full OXVM region and plan list](https://oxvm.io/i/QG69BML9)

## Before you pay

Four things to confirm on the order page, because published pages and checkout pages drift apart:

1. **The exact monthly total for your region and network type.** OXVM prices the same CPU and RAM differently depending on port speed and traffic allowance. LightNode prices the same plan differently depending on whether you pick metered or unmetered networking.
2. **The billing term and renewal price.** OXVM sells 3, 6 and 12 month terms. A discounted first order does not tell you what renewal costs.
3. **Whether the discount stacked.** The 10% first-order code and any launch credit may not combine.
4. **Backups and snapshots.** OXVM's public pages do not describe them. If your data matters, ask before you migrate.

The decision rule that holds up: 1 GB is enough and price is the constraint, take OXVM at $3.39. You need 2 GB or more, 50 GB of disk and a terabyte of traffic at a known monthly price, take LightNode Start. You need a city LightNode does not have, or you want a documented refund window before committing, OXVM is the one to open first.

👉 [Compare OXVM plans by region before you order](https://oxvm.io/i/QG69BML9)
