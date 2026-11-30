# Hong Kong KVM VPS: Which BageVM Plan Do You Need, What Will It Really Cost, and What Does the Port 22 Block Break? (Full Plan Table)

BageVM's Hong Kong KVM VPS starts at **$3.99/month** for 1 vCPU, 1 GB RAM, 20 GB SSD, 2 TB of transfer on a 1 Gbps port, plus one IPv4 and one IPv6 address. Two things about that price matter more than the number itself: every Hong Kong plan bills monthly only, and every plan blocks outbound port 22 by default.

That second point decides whether BageVM works for you at all. If your setup needs to push backups to a remote server over SSH, pull a Git repo over SSH, or run a relay that talks to other machines on port 22, the default firewall will stop it.

This page covers the full current plan list for both BageVM locations, why the marketing price table and the checkout disagree, what a year actually costs at monthly billing, and where a Hong Kong box fits against the rest of the market.

> **Quick pick:** most readers should start with **Hong Kong STARTER at $6.99/month** (1 vCPU, 2 GB RAM, 30 GB SSD, 4 TB on a 2 Gbps port). It has the lowest cost per TB of transfer in the Hong Kong lineup and double the port speed of TINY. Take TINY at $3.99 only if 2 TB is genuinely enough and you want the smallest possible bill.
> 👉 [Check current Hong Kong plan availability on BageVM](https://www.bagevm.com/aff.php?aff=71)

## BageVM Hong Kong plans, full table

All five Hong Kong entries are KVM, run on AMD EPYC 7663 with DDR4 and NVMe storage, and include 1 IPv4 plus 1 IPv6. Prices below are what the order page shows at checkout.

| Plan | vCPU / RAM | Storage | Transfer & port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 / 1 GB | 20 GB SSD | 2 TB @ 1 Gbps | **$3.99/mo** | [Order TINY](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 1 / 2 GB | 30 GB SSD | 4 TB @ 2 Gbps | **$6.99/mo** | [Order STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 / 4 GB | 40 GB SSD | 6 TB @ 3 Gbps | **$10.99/mo** | [Order MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 / 4 GB | 50 GB SSD | 10 TB @ 5 Gbps | **$20.99/mo** | [Order LARGE](https://www.bagevm.com/aff.php?aff=71) |
| Custom | 4 / 4 GB | 50 GB SSD | 10 TB @ 5 Gbps | **$20.99/mo** | [Order Custom](https://www.bagevm.com/aff.php?aff=71) |

Plan-card restrictions that appear on the order page: **no refunds** (stated on TINY), **outbound port 22 blocked by default**, and **port 25 blocked**. The networking is listed as PCCW, Telstra, NTT, Lumen, RETN, Cogent, HE, HKIX and EIE.

Two oddities in that table are worth pointing out instead of glossing over. STARTER doubles your RAM and storage over TINY but does not add a core, so the extra $3 buys memory, disk, transfer and port speed, not CPU. LARGE and Custom show identical specs at an identical price, which suggests Custom is the configurable version of the same tier rather than a bigger machine.

## BageVM Los Angeles plans, for comparison

The pricing overview page also lists four Los Angeles plans. These are shown separately because only the Hong Kong carts were checked at order-page level.

| Plan | vCPU / RAM | Storage | Transfer | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 / 1 GB | 10 GB SSD | 1 TB | $1.99/mo | [Order LA TINY](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 / 2 GB | 20 GB SSD | 2 TB | $3.99/mo | [Order LA STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 / 4 GB | 30 GB SSD | 5 TB | $5.99/mo | [Order LA MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 / 8 GB | 50 GB SSD | 10 TB | $10.99/mo | [Order LA LARGE](https://www.bagevm.com/aff.php?aff=71) |

Los Angeles is cheaper at every tier and, on the overview page's own numbers, gives you more RAM and cores per dollar. If your users are not in Asia, paying a Hong Kong premium buys you nothing.

## Why $2.99 appears on one page and $3.99 in the cart

BageVM's pricing overview lists Hong Kong TINY at $2.99, STARTER at $5.99, MEDIUM at $8.99 and LARGE at $15.99. The order page lists $3.99, $6.99, $10.99 and $20.99, and the specs differ too: the overview says STARTER is 2 vCPU with 20 GB and 2 TB, while the cart says 1 vCPU with 30 GB and 4 TB.

The overview page carries its own disclaimer that products and prices in the table may not be updated in time and are for reference only. The cart is where the charge is actually calculated. Treat **$3.99 / $6.99 / $10.99 / $20.99** as the real Hong Kong prices and the lower set as stale marketing copy. Independent write-ups of BageVM quote the $3.99 and $6.99 figures, which lines up with the cart.

This matters because a lot of what gets published about budget VPS pricing is copied off the marketing table without anyone opening a cart. If you saw a $2.99 figure somewhere else, that is where it came from.

## What twelve months actually costs

BageVM Hong Kong has no annual billing option on the order page. Every plan is monthly. So the year-one and year-two numbers are the same, which is simple and also means there is no annual discount to chase:

| Plan | Monthly | 12 months |
| --- | --- | --- |
| TINY | $3.99 | $47.88 |
| STARTER | $6.99 | $83.88 |
| MEDIUM | $10.99 | $131.88 |
| LARGE | $20.99 | $251.88 |

Measured per TB of included transfer, STARTER is the cheapest tier at roughly $1.75 per TB. MEDIUM sits at about $1.83, TINY at $2.00, LARGE at $2.10. If transfer volume is your main reason for buying, STARTER wins and LARGE is the worst value of the four on that single metric, though LARGE is the only tier that gets you four cores.

Against the rest of the Hong Kong market, BageVM is not the cheap end. There are Hong Kong KVM plans selling for $12 and $22 per year; $47.88 for the smallest BageVM tier is two to four times that. You are paying for the port speed, the transfer allowance, and the clean-IP positioning rather than for the lowest possible entry price.

👉 [See BageVM's Hong Kong plans and current monthly pricing](https://www.bagevm.com/aff.php?aff=71)

## The limits that decide whether it works for you

**Outbound port 22 is blocked by default.** This is the one to read twice. Inbound SSH to your own server works, so you can log in. What does not work is your server opening outbound connections to other machines on port 22. That breaks rsync/SSH backup targets, `git clone` over SSH, deploying to another host over SSH, and any tool that relays through port 22. A LowEndTalk thread from October 2024 describes exactly this: the poster hit the block, asked support to lift it, was refused, and had the service terminated and refunded minus transaction fees. One complaint from one user is not a pattern, but the block itself is stated plainly on BageVM's own order page, so plan around it. Use a different SSH port on the remote end, or tunnel over a port that is open.

**Port 25 is blocked.** Standard for budget providers. Do not buy this expecting to send mail directly; use a relay on a permitted port or an external mail service.

**Refunds are not on offer.** The TINY plan card says "no refunds" outright, and no plan shows a refund window. At $3.99 the risk is small, but buy one month before committing to anything that matters.

**Windows is not mentioned anywhere on the plan cards.** No Windows licence or template is listed. If Windows is a hard requirement, ask support before paying, and expect the answer to be no on a 1 GB plan regardless.

**IPv6 is included.** One IPv6 address per plan, alongside one IPv4. That puts BageVM ahead of providers that ship IPv4 only.

**Traffic overage policy is not published.** The plans list a transfer allowance and a port speed, but nothing on the order page says what happens when you exceed the allowance. Ask support in writing before you buy if you expect to run near the limit. Do not assume the allowance is unlimited, and do not assume a specific throttle rate either.

**The DNS unlock claim is a marketing line.** The order page advertises DNS-level unlocking for Netflix, Disney+, YouTube Premium and ChatGPT. Whether that holds up on the specific streaming catalogue you care about is something only a test on your own account will tell you.

## Who a Hong Kong box is for

Hong Kong sits in the right place for audiences in Hong Kong itself, Taiwan, the Philippines, and to a lesser degree the rest of Southeast Asia. Latency to those markets is short, and international transit out of Hong Kong is well provisioned.

Mainland China is a different question, and BageVM answers it on its own order page: **"No China Mainland Optimization Guaranteed."** The carrier list includes PCCW and HKIX, which is solid international connectivity, but international connectivity is not the same as a mainland-optimized return path. KernelHost, selling Hong Kong servers at €42.99/month and up, publishes the same warning in almost the same words and tells customers who care about mainland users to buy a single month and test the route themselves first. That is the right methodology regardless of which provider you pick: buy one month, run a traceroute and an MTR from the networks your users are actually on, and only then commit.

BageVM lists a Looking Glass endpoint for its Hong Kong location on the order page, which lets you check routing before you pay. Use it.

## How BageVM compares with other Hong Kong KVM providers

The spread in this market is wide enough that comparing monthly headline prices across providers is close to meaningless. A Hong Kong KVM plan can cost $12 per year or HK$1,600 per month.

**ByteVirt** sells Hong Kong KVM from $12/year for 512 MB, $22/year for 1 GB, and $2.50/month for a 2 GB Lite plan. Its plans carry an explicit rule in the small print: port speed drops to **1 Mbps** once the monthly transfer allowance is used. Several of the cheapest tiers showed 0 available when checked, so the advertised entry price is not always purchasable; the in-stock tiers started around $10/month. That throttle rule is the single most important thing on the page and it is written in a footnote.

**KernelHost** sells Hong Kong Edge VPS from €42.99/month across 11 plans up to 32 vCPU and 128 GB. Traffic is genuinely unlimited: no monthly quota, no throttling, no per-TB charge. Every plan includes 3.2 Tbps DDoS protection and one IPv4. It does **not** include IPv6 and does **not** offer Windows, and it states plainly that mainland China connections are not optimized.

**EDIS Global** runs out of Equinix HK2 in Kwai Chung from €7.99/month for 1 GB RAM, 15 GB SSD and 1 TB of transfer. It publishes a Speedtest result from its own Hong Kong host platform dated 21 September 2026: 934.06 Mbps down, 930.23 Mbps up, 0.34 ms idle latency to a Hutchison HK node. That is the provider's own test against a single nearby server, not an independent benchmark, and the page says so itself.

**Host Hong Kong** spans HK$80 to HK$1,600/month across 10 plans. Every one is unmanaged, and support is billed hourly on top, with remote hands at HK$500/hour during working hours.

Put next to those, BageVM's position is: mid-range monthly pricing, generous transfer allowances, high port speeds, IPv6 included, monthly-only billing, and a hard port-22 block that the cheap-yearly providers in this list do not impose.

## FAQ

**How much is the cheapest Hong Kong plan?**

$3.99/month for 1 vCPU, 1 GB RAM, 20 GB SSD, 2 TB of transfer on a 1 Gbps port, with one IPv4 and one IPv6 address. That is the checkout price. The pricing overview page still shows $2.99, which appears to be out of date.

**Can I pay annually?**

No annual option appears on the Hong Kong order page. All plans bill monthly, so there is no yearly discount and no multi-year lock-in.

**What happens if I go over my transfer allowance?**

BageVM does not publish an overage or throttling policy on the order page. Ask support before you buy if you expect to run close to the limit.

**Is IPv6 included?**

Yes. Every plan includes one IPv4 and one IPv6 address.

**Can I get a refund?**

The TINY plan is marked "no refunds" and no plan shows a refund window. Buy a single month first if you are unsure.

**Can I test the network before ordering?**

Yes. BageVM publishes a Looking Glass endpoint for the Hong Kong location on the order page. Run ping, traceroute and MTR from the networks your users are on.

## How to choose

Only running a small proxy, a VPN endpoint, or a low-traffic site? TINY at $3.99 covers it, and 2 TB is more than a personal setup will move.

Running Docker containers, a few sites, or anything with real transfer volume? STARTER at $6.99 is the value point: double the RAM, double the transfer, double the port speed, still one core.

Compiling, running multiple services that each want CPU time, or pushing past 4 TB? MEDIUM at $10.99 is the first plan with a second core, which is the jump that actually matters.

Before you pay, confirm two things with support in writing: whether your workload depends on outbound SSH to any other host, and what happens when transfer runs out. Both answers change the buying decision, and neither is fully documented on the plan page.

👉 [Start with one month of BageVM Hong Kong and test the route yourself](https://www.bagevm.com/aff.php?aff=71)
