---
title: "Solid-State Transformers: Tomorrow's Choice for Powering AI"
date: 2026-12-23
draft: false
description: SSTs cost more up front and could buy AI datacenters deployment speed, but supply, price and field history say they're not ready for scale yet.
---

A conventional transformer is a big block of steel and copper that sits there for decades and does one thing. A [solid-state transformer](/research/datacenters/power-infrastructure/solid-state-transformers/) (SST) does the same job with power semiconductors and a much smaller high-frequency transformer, and for AI datacenters it can take medium-voltage AC from the utility and turn it straight into the 800 volts DC that the next generation of racks wants. A stack of transformers, low-voltage switchgear, UPS and power distribution gear goes away, or at least gets folded into one box.

I like the idea a lot but I'm not sure it's ready to scale out across the AI buildout.

<!--more-->

## What's on the parts list

To compare these fairly you have to line up everything between the utility and the rack. Here are the three designs side by side, simplified (every site's one-line is a little different).

| Component | 480V AC today | 800V DC, transformer and rectifier | 800V DC, SST |
|---|---|---|---|
| Substation transformer (transmission-fed sites) | Yes | Yes | Yes |
| Medium-voltage switchgear | Yes | Yes | Yes (some SSTs build it in) |
| Medium to low voltage transformer | Yes | Yes | No |
| Low-voltage switchgear | Yes | Some | No |
| Central rectifier | No | Yes | No |
| SST | No | No | Yes |
| Central UPS | Yes | Optional | Optional |
| Batteries | With the UPS | On the DC side | On the DC side or built in |
| AC PDUs and power panels | Yes | No | No |
| Distribution | AC busway | DC busway and protection | DC busway and protection |
| Rack power conversion | AC to DC | DC to DC | DC to DC |
| Backup generators | Yes | Yes | Yes |
| AC for cooling and lights | Yes | Yes | Yes |

The SST doesn't get rid of medium-voltage switchgear, generators or the AC side that runs the cooling plant. Against the middle column it really replaces three things: the step-down transformer, the low-voltage gear and the rectifier.

## The money

That makes the apples to apples math pretty short. [SemiAnalysis estimates](https://newsletter.semianalysis.com/p/inside-the-800vdc-revolution-part) the low-voltage equipment at about \$0.55M per MW and the rectifier at about \$0.20M, so \$0.75M of old gear. They put the SST that replaces it at \$1.0M to \$1.5M. That's a premium of \$25M to \$75M on 100 MW, with everything else on the list roughly a wash.

Heron tells a very different story. Its [own blueprint](https://heronpower.com/insight/a-blueprint-for-800-vdc-datacenters) compares a 480V AC data hall with its SST design, installation labor included (figures in \$M per MW):

| Line item | 480V AC | Heron SST |
|---|---|---|
| UPS, PDUs and power panels (my subtraction from the total) | 1.00 | none |
| Low-voltage switchgear | 0.30 | none |
| Medium-voltage transformer | 0.07 | none |
| Busway and cables | 0.23 | 0.16 |
| Electrical room, wiring and commissioning | 0.17 | not broken out |
| SST with built-in battery buffer | none | 0.26 |
| **Total** | **1.77** | **0.42** |

That's a huge gap, and if it holds up in the field I'm wrong about the cost. A few cautions. It's a vendor's paper. It compares against the old AC design and skips the rectifier option. It doesn't price generators or longer-duration storage. And its \$0.26M installed SST is about a quarter of the low end of the SemiAnalysis estimate.

As a cross-check, one [analyst's model](https://jasonagee.substack.com/p/the-grid-to-chip-dollar-per-watt) (without a published line-item list) has all three, per watt of IT load:

| Design | Cost per watt | End-to-end efficiency |
|---|---|---|
| Traditional 480V AC | \$1.06 | 92.5% |
| 800V DC with a conventional transformer and rectifier | \$0.90 | 95.9% |
| 800V DC with an SST | \$1.29 | 97.9% |

Look at the middle row. A good chunk of the efficiency gain comes from going to 800V DC, and you can get there with old-fashioned iron for less money than the AC design.

Run that on 100 MW of IT load, flat out all year, with power at \$80 per MWh (my assumption). Against the AC design the SST saves about \$4.2M a year and pays back its extra \$23M in five or six years. Against the rectifier design it saves about \$1.5M a year on an extra \$39M, which is a 26 year payback (the SemiAnalysis premium range works out to roughly 17 to 50 years). Run the site at less than full load and it gets worse.

The SST sellers have an answer to this and it isn't a dumb one. If your grid connection is capped, the roughly 2 MW you stop wasting can feed more GPUs. SolarEdge's Meir Adest (who is building an SST) figures each 1% of efficiency is worth [about \$20M a year in compute revenue](https://www.eenewseurope.com/en/solid-state-transformers-at-the-heart-of-800v-ai-datacentre-power/) on a 100 MW site. At that rate the premium pays for itself in about a year. That only works if you're out of power and can sell every extra token at today's prices, and I've [had my doubts](/posts/2026/06/future-value-gpu-compute/) about where those prices go.

McKinsey is friendlier than my math, with [15 to 18% lower capex](https://www.mckinsey.com/industries/industrials/our-insights/the-shift-to-800-volt-dc-at-data-centers-implications-for-providers) on the non-IT side and 40 to 50% less copper against AC designs. The same report says SSTs aren't commercially viable at scale yet.

## Speed

This is the pitch that gets people's attention. Large power transformers were averaging [128 weeks to deliver](https://datacentredigest.com/the-transformer-shortage-nobody-saw-coming-how-a-quiet-component-crisis-is-throttling-data-center-power-delivery/) in mid 2025, and about 80% of them are imported. If you can skip that line you can turn on a year or two sooner, and that's worth far more than any efficiency number.

The catch is that SSTs top out around 34.5 kV. A big campus connecting at transmission voltage still needs the big substation transformer in front of them, which is the one with the multi-year wait. What the SST replaces is the gear further downstream. That helps (fewer things to order, install and commission), but you still need medium-voltage switchgear, which was [running about 44 weeks](https://safeguard.sh/resources/blog/data-center-transformers-switchgear-lead-times-prices-suppliers), and it doesn't move you up the interconnection queue or get you out of the security deposits.

And you can't buy many yet. Eaton has a certified 2 MW unit available this month and Delta expects to have shipped about 100 by the end of the year. Heron doesn't hit mass production until late 2027, Tesla's first Powercore units are due in 2027, and Enphase is talking about commercial units in 2028. Vantage and Intersect have reserved gigawatts from Heron, so a lot of the early output is spoken for.

## What they're made of

A regular transformer needs grain-oriented electrical steel and a pile of copper. The US has one domestic producer of that steel, which is a big part of the current mess. An SST gets you away from most of that and hands you a different shopping list. Rectifiers and UPS systems already use power chips and capacitors, so not all of this is new exposure. The SST needs more of it, rated for harder duty, plus the high-frequency cores.

| Part | Where it comes from |
|---|---|
| Silicon carbide wafers | US and China. Wolfspeed had [27.6% in 2025, with China's SICC and TankeBlue at a combined 41.6%](https://www.trendforce.com/news/2026/06/08/news-onsemi-reportedly-plans-up-to-300-job-cuts-in-czech-plant-as-low-cost-chinese-sic-competition-intensifies/) |
| Finished power chips | US, Germany, Switzerland and Japan (onsemi, Infineon, STMicro, Rohm and others) |
| Gallium (for GaN designs like Enphase's) | China makes [99% of the primary supply](https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-gallium.pdf) |
| Nanocrystalline magnetic cores | Japan (Proterial), Germany (Vacuumschmelze) and China (Yunlu, AT&M) |
| Capacitor film | Made in several countries, with [China holding the majority](https://www.marketresearch.com/GlobalInfoResearch-v4117/Global-Polypropylene-Film-Capacitors-Supply-43314500) |

The gallium one has a date on it. China's ban on shipping it to the US is only [paused until January 27, 2027](https://casrai.org/news/china-mofcom-extends-gallium-germanium-antimony-us-export-suspension-jan-2027), about a month from now, and export licenses are still required either way. Something is moving, at least: China [shipped about half a ton of gallium to the US in November](https://en.sedaily.com/world/2026/12/21/china-ships-gallium-to-us-for-first-time-in-3-12-years), the first confirmed shipment in more than three years. Most SSTs use silicon carbide, so this doesn't sink the category. It does mean that "get off the imported transformer" can land you on a different import.

Final assembly looks better. Heron is building in California, Enphase in Texas, Eaton in North Carolina and Amperesand in Nevada, while Delta builds mainly in China today. A factory in Texas still needs all of the parts above to show up.

## Where I land

An SST has far more parts than a passive transformer, one failed part can stop a unit that wasn't built with redundancy, and nobody has 20 years of field data because the products barely exist. Protection has to be redesigned too. These are solvable problems, but they get solved by running equipment for a long time, and the AI buildout wants its power now.

So I expect the next couple of years of 800V DC to be conventional transformers feeding rectifiers and power sidecars, with SSTs in pilots and in the new campuses whose owners can stomach the risk. The places I'd watch are sites with batteries, solar or fuel cells behind the meter, where having one controllable box on a DC bus does things iron can't. If prices fall toward what transformer and rectifier cost, and a few of these run for a couple of years without drama, I'll change my mind. It's interesting tech and I want to watch how it develops once they get into operation. 
