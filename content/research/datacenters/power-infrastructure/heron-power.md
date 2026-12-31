---
title: "Heron Power"
date: 2026-12-23
lastmod: 2026-12-23
draft: false
description: "Scotts Valley startup founded by former Tesla SVP Drew Baglino, building the Heron Link solid-state transformer for data centers, solar and storage."
research_area: "datacenters/power-infrastructure"
source_urls:
  - "https://heronpower.com/solution/data-centers"
  - "https://files.heronpower.com/heron-800vdc-blueprint.pdf"
  - "https://crunchbase.com/organization/heron-power"
  - "https://techcrunch.com/author/drew-baglino/"
  - "https://www.latitudemedia.com/industry-news/vantage-and-heron-power-electronics-announce-gigawatt-scale-800-vdc-agreement-to-accelerate-ai-infrastructure-delivery/"
  - "https://datacenterdynamics.com/en/news/intersect-signs-15gw-transformer-supply-deal-with-heron-power"
  - "https://www.afriwallstreet.com/news/heron-power-to-to-build-gigawatts-worth-of-solid-state-transformers"
  - "https://bessnews.com/business/2026/09/22/rwe-pilots-heron-power-solid-state-transformers-in-texas"
  - "https://technologyreview.com/2026/10/27/1147684/solid-state-transformers"
last_reviewed: 2026-12-23
stale_after_days: 90
related:
  - "datacenters/power-infrastructure/solid-state-transformers.md"
---

> **⚠ Disclaimer:** This entry may be incomplete, out of date, or inaccurate. It is AI-maintained on a best-effort basis. Do not rely on it as a sole source — verify claims independently using the sources listed below.

## Summary

Heron Power is a private power-electronics company in Scotts Valley, California, founded by former Tesla executive Drew Baglino. Its product, Heron Link, is a modular solid-state transformer that connects directly to medium voltage and, in the data center version, delivers 800 VDC with integrated battery backup. Volume production is scheduled for late 2027.

## Key Facts

- **Type:** Company (private, venture-backed)
- **Headquarters:** Scotts Valley, CA; Factory One in Morgan Hill, CA
- **Founded:** Reported as 2024 by some sources and 2025 by others
- **Product:** Heron Link with SuperBBU: 4.2 MW, 34.5 kV to 800 VDC (a 5 MW block for MV UPS use)
- **Funding:** \$38M Series A (May 2025); \$140M Series B (February 2026); debt financing led by JP Morgan and TriplePoint Capital
- **Stage:** Pre-volume production

## What It Is / How It Works

Heron Link replaces the medium-voltage transformer and much of the downstream conversion equipment. The data center configuration has 40 protected 800 VDC outputs, a claimed 98.5% efficiency from medium-voltage AC to rack, and a high-rate battery (SuperBBU) coupled directly to the DC bus. The company quotes 30 seconds of full-load backup in its blueprint and 60 seconds of holdup on its product page.

Heron also offers a medium-voltage UPS configuration (5 MW per block, 34.5 kV AC, 97% AC-to-AC) and an E-STATCOM (5.6 MVAr per block). The company lists black start, inertial response, ride-through, ramp-rate control, grid-forming capability, and compliance with IEEE 2800 and ERCOT NOGRR 282.

## Notable Developments

- **2026-10:** Vantage Data Centers reserves more than 1 GW of Heron Link capacity.
- **2026-10:** Intersect reserves 1.5 GW, with deliveries from 2028.
- **2026-09:** RWE agrees to pilot Heron Link at a battery site in Scurry County, Texas, with installation from April 2027.
- **2026-02:** Raises a \$140M Series B led by a16z American Dynamism and Breakthrough Energy Ventures.
- **2025-05:** Raises a \$38M Series A.

## Key People

**Drew Baglino — Founder and CEO**
- LinkedIn: not found
- Previous: Tesla, SVP Powertrain and Energy Engineering (2019–2024); joined Tesla as an electrical engineer in 2006
- ⚑ Overlap flag: led the Tesla organization whose products now compete with Heron Link (see [Tesla Megapack]({{< relref "tesla-megapack.md" >}}) and Powercore)

**Chris Tilton — Director of Mechanical Engineering**
- LinkedIn: not found
- Previous: Tesla, senior manager for power electronics design
- ⚑ Shared background: Tesla, with Baglino

**Johnny Gannon — Head of Products**
- LinkedIn: not found
- Previous: not found

**Zachary Kirkhorn — Board member**
- LinkedIn: not found
- Previous: Tesla, Chief Financial Officer
- ⚑ Shared background: Tesla, with Baglino and Tilton

### People — Last Reviewed: 2026-12-23

## Supply Chain Position

Heron sits at the system integration and manufacturing layer: it buys wide-bandgap semiconductors and high-frequency magnetic materials and ships a finished medium-voltage converter with battery. Component suppliers have not been identified in the sources reviewed. Its planned customers span data centers (Vantage), developers (Intersect) and utility-scale storage (RWE).

## Claim Verification

### Claim: Heron Link converts at over 98.5% efficiency
**Status:** Unverified

**Supporting sources:**
- [Heron blueprint](https://files.heronpower.com/heron-800vdc-blueprint.pdf) — company figure

**Refuting / questioning sources:**
- No independent measurement found

**Summary:** A company specification for a product not yet in volume production.

### Claim: More than 1 GW reserved by a single data center customer
**Status:** Partially verified

**Supporting sources:**
- [Latitude Media](https://www.latitudemedia.com/industry-news/vantage-and-heron-power-electronics-announce-gigawatt-scale-800-vdc-agreement-to-accelerate-ai-infrastructure-delivery/) — announced agreement with Vantage

**Refuting / questioning sources:**
- A capacity reservation is not delivered equipment, and contract terms were not disclosed in the sources reviewed

**Summary:** The agreement is announced by the parties; delivery depends on a factory still ramping.

## Sources

- [Heron Power — For Data Centers](https://heronpower.com/solution/data-centers)
- [Heron Power — 800 VDC blueprint](https://files.heronpower.com/heron-800vdc-blueprint.pdf)
- [Crunchbase — Heron Power](https://crunchbase.com/organization/heron-power)
- [TechCrunch — Drew Baglino biography](https://techcrunch.com/author/drew-baglino/)
- [Latitude Media — Vantage agreement](https://www.latitudemedia.com/industry-news/vantage-and-heron-power-electronics-announce-gigawatt-scale-800-vdc-agreement-to-accelerate-ai-infrastructure-delivery/)
- [DCD — Intersect supply deal](https://datacenterdynamics.com/en/news/intersect-signs-15gw-transformer-supply-deal-with-heron-power)
- [Funding report — Series B](https://www.afriwallstreet.com/news/heron-power-to-to-build-gigawatts-worth-of-solid-state-transformers)
- [BESS News — RWE pilot](https://bessnews.com/business/2026/09/22/rwe-pilots-heron-power-solid-state-transformers-in-texas)
- [MIT Technology Review — solid-state transformers](https://technologyreview.com/2026/10/27/1147684/solid-state-transformers)
