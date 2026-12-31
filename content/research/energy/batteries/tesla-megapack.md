---
title: "Tesla Megapack"
date: 2026-04-03
lastmod: 2026-12-23
draft: false
description: "Utility-scale LFP battery energy storage system; world's largest or #2 global BESS integrator by shipments; manufactured at Lathrop Megafactory; Western market price benchmark against which Chinese BESS suppliers are measured. Includes the Powercore solid-state transformer."
research_area: "energy/batteries"
source_urls:
  - "https://www.sec.gov/Archives/edgar/data/0001318605/000162828026064366/exhibit991111111.htm"
  - "https://www.tesla.com/megapack"
  - "https://www.tesla.com/megapack/design"
  - "https://www.woodmac.com/press-releases/tesla-remains-the-top-global-producer-of-battery-energy-storage-systems-in-2024-but-sungrow-narrows-the-gap/"
  - "https://www.ess-news.com/2025/02/11/tesla-begins-production-at-shanghai-megapack-factory-amid-intensifying-bess-price-war/"
  - "https://www.batterytechonline.com/battery-manufacturing/tesla-to-open-lfp-battery-plant-in-us-with-catl-equipment-report/"
  - "https://www.teslarati.com/tesla-megapack-pge-monterey-ca-moss-landing/"
  - "https://www.tesla.com/support/energy/tesla-software/autobidder"
  - "https://www.datacenterdynamics.com/en/news/tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers/"
  - "https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/"
  - "https://www.energy-storage.news/teslas-solid-state-transformer-got-everybodys-attention-how-does-it-compare-to-other-ssts/"
last_reviewed: 2026-10-26
stale_after_days: 90
related:
  - "energy/batteries/_index.md"
  - "datacenters/power-infrastructure/solid-state-transformers.md"
---

> **⚠ Disclaimer:** This entry may be incomplete, out of date, or inaccurate. It is AI-maintained on a best-effort basis. Do not rely on it as a sole source — verify claims independently using the sources listed below.


## Summary

Tesla Megapack is a utility-scale battery energy storage system (BESS) manufactured and deployed by Tesla Energy, a division of NASDAQ-listed Tesla (TSLA). The Megapack product line uses LiFePO4 (LFP) chemistry arranged in container form factors ranging from 2–6 hour durations; the current flagship is the Megapack 2 XL (3.9 MW / 15.6 MWh per unit). Manufactured at Tesla's Megafactory in Lathrop, California, with additional production now ramping in Shanghai and planned for Texas, Megapack is the world's largest or #2 global BESS integrator by shipment volume, competing directly with Chinese suppliers Sungrow and BYD. Megapack is significant not as a chemistry innovator but as the Western market price benchmark: its manufacturing scale, LFP transition, domestic U.S. content strategy under the Inflation Reduction Act, and pricing relative to Chinese competitors are critical context for evaluating global BESS cost competitiveness.

## Key Facts

- **Product:** Tesla Megapack (division product; not a separate ticker)
- **Parent company:** Tesla, Inc. (NASDAQ: TSLA)
- **Type:** Utility-scale battery energy storage system (BESS) integrator; pack assembly from Chinese-sourced LFP cells
- **Megapack 2 XL specs:** 3.9 MW power / 15.6 MWh energy (standard 4-hour configuration); 28-foot shipping container form factor; configurable 2–6 hour duration
- **Chemistry:** LiFePO4 (LFP) prismatic cells — transitioned from NMC in early 2025; sourced from CATL (China) and LG Energy Solution
- **Manufactured:** Megafactory, Lathrop, CA (40 GWh/year target capacity = ~10,000 units/year)
- **Additional plants:** Shanghai Megafactory (10,000 units/year, production began Q1 2025); Brookshire, Texas Megafactory (planned ramp late 2026, 50 GWh/year target)
- **Global market position:** #1 or #2 BESS integrator globally; 15% market share (2024, Wood Mackenzie); 39% market share in North America (2024)
- **2024 financial:** Tesla Energy division: \$10.086B revenue; 31.4 GWh deployed; 31.4% operating margin
- **2025 performance:** 32.5 GWh deployed through Q3 2025 (tracking for >60 GWh annual run-rate); \$3.415B revenue in Q3 2025 (+44% YoY)
- **Key projects:** Moss Landing CA (730 MWh, operational 2022); Elkhorn CA (182.5 MW upsize option to 6-hour duration); Cernay-lès-Reims France (480 MWh, target 2026)
- **Software:** Autobidder (real-time market optimization and grid dispatch software integrated into all utility-scale deployments)

## What It Is / How It Works

Tesla Megapack is a containerized BESS system targeting utility-scale and commercial grid applications. Each unit integrates:

- **Battery modules:** LiFePO4 prismatic cells in stacked prismatic format (not pouch or cylindrical). Tesla transitioned from NMC to LFP in 2024–2025 to improve cost and cycle life; cells are sourced from CATL (China's largest battery manufacturer) and increasingly from LG Energy Solution to reduce tariff exposure as U.S. import duties on Chinese batteries escalated in 2025.
- **Battery management system (BMS):** Cell-level and pack-level monitoring, balancing, and thermal management.
- **Power conversion system (PCS):** Inverter hardware converting DC battery voltage to AC grid voltage (480V in standard container form factor).
- **Thermal management:** Liquid-cooled or air-cooled heat rejection systems depending on configuration.
- **Containerized form factor:** Standard 20-foot or 28-foot ISO shipping containers, enabling rapid on-site installation and reducing civil engineering requirements.

**Autobidder software** is Tesla's proprietary real-time dispatch and market optimization layer. It uses machine learning and demand forecasting to:
- Participate in wholesale energy markets (energy arbitrage, frequency regulation, reserve services)
- Optimize revenue from time-of-use arbitrage
- Provide grid voltage and frequency support services
- Aggregate responses across multiple Megapacks at a single utility-scale site or across distributed behind-the-meter resources

This software-hardware integration is a material competitive differentiator: while Chinese BESS competitors offer low hardware cost, Autobidder enables Megapack operators to recoup deployment cost through grid services and market participation that less-optimized systems cannot capture.

**Manufacturing:** Tesla's Megafactory in Lathrop, California, is a conversion of a former JCPenney distribution center, achieving rapid manufacturing ramp-up (groundbreaking 2021, first units 2022, 15,000+ units by 2024). The facility targets 40 GWh annual output, equivalent to ~10,000 Megapack 2 XL units. Shanghai Megafactory began production in Q1 2025 with similar capacity, and Texas Megafactory (Brookshire) will ramp in late 2026 at 50 GWh/year, supporting faster production scaling to serve global demand.

## Powercore Solid-State Transformer

Announced on November 17, 2026, Powercore combines a medium-voltage [solid-state transformer]({{< relref "../../datacenters/power-infrastructure/solid-state-transformers.md" >}}), inverter and solid-state breaker in one enclosure. Tesla targets solar, battery storage and 800 VDC data centers, with first units operating in 2027.

| Item | Tesla specification |
|------|---------------------|
| Continuous rating | 7.4 MW / 9 MVA at 34.5 kV AC |
| Grid-forming peak | 10 MVA |
| AC voltage | 10–34.5 kV |
| DC voltage | 800–2,000 V |
| Peak efficiency | 98.86% |
| Operating range | -40°C to 55°C |
| Warranty | Up to 25 years |
| Manufacturing | United States |

- **With Megapack:** Megapack connects on the DC bus, replacing the separate inverter-output and transformer step used in a Megapack-plus-transformer layout, and provides the stored energy for grid-forming.
- **Data centers:** Powercore converts medium voltage directly to 800 VDC. Tesla says it is working with NVIDIA on 800 VDC designs; NVIDIA DSX Ready certification was reported as in progress.
- **Protection and service:** The built-in breaker clears faults in about 100 µs, the unit contains no flammable oil, and components are field-serviceable.
- **Not stated:** Price, named customers and an explicit bidirectional rating for the data center configuration were not found. Published availability figures differ between sources (99.9% to 99.99% system guarantees).

## Notable Developments

- **2026-11:** Tesla unveils Powercore, with units operating from 2027. ([DCD](https://www.datacenterdynamics.com/en/news/tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers/))

- **2026-Q3:** Tesla reports 13.7 GWh of energy storage deployed in the quarter. ([Tesla Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0001318605/000162828026064366/exhibit991111111.htm))
- **2025-Q4 (planned):** Cernay-lès-Reims France facility (240 MW / 480 MWh) grid commissioning targeted; March 2026 commercial operation date.
- **2025-Q3:** Tesla Energy division deployed 32.5 GWh year-to-date; reported \$3.415B quarterly revenue with 44% YoY growth. CFO noted tariff impact (~\$200M in Q3 alone) accelerating shift from CATL to domestic LG Energy Solution cells.
- **2025-Q1:** Shanghai Megafactory production began, targeting 10,000 units/year.
- **2025:** Tesla LFP cell manufacturing facility in North America neared completion; shift from CATL-only sourcing toward dual sourcing (CATL + LG Energy Solution) to mitigate U.S. import tariffs.
- **2024:** Tesla Energy division revenue: \$10.086B; 31.4 GWh deployed globally; maintained #1 market position globally (15% share) and North America (39% share, per Wood Mackenzie). Megapack 3 introduced with increased AC energy capacity (up to 5 MWh vs. 3.9 MWh prior generation).
- **2024-06:** Moss Landing facility (182.5 MW / 730 MWh, with 6-hour upsize option to 1.1 GWh) operating since 2022, demonstrating long-duration capability. One of the largest single BESS installations in North America.
- **2023:** Tesla took #1 global BESS position from Sungrow (Wood Mackenzie ranking).
- **2022-06:** Moss Landing and Elkhorn battery projects (PG&E partnership) commissioned; 256 Megapacks total, 182.5 MW / 730 MWh.
- **2021:** Megafactory acquisition (former JCPenney distribution center, Lathrop CA) announced; groundbreaking began.

## Why It's Worth Tracking

Megapack is the Western market price benchmark and proof point that **U.S. domestic utility-scale BESS manufacturing is viable at scale**. Understanding Megapack's specs, pricing, and production capacity is essential context for evaluating whether Chinese BESS manufacturers (Sungrow, BYD, GSL Energy, Orient Power) are price-competitive or if the Chinese cost advantage is narrowing.

**Key benchmarks:**

1. **Pricing differential:** Tesla's Megapack cost fell from CNY 4.56/Wh (early 2024) to CNY 2.23/Wh (early 2025), a 51% reduction. However, Chinese competitors offer complete BESS systems at CNY 0.6/Wh or lower, with EPC costs below CNY 1.2/Wh, placing Tesla at a 2–3× cost disadvantage on hardware. Despite this, Tesla retains 15% global market share, suggesting non-price factors (software integration, grid services, U.S. domestic content under IRA) drive purchasing decisions in Western markets.

2. **Market leadership volatility:** Sungrow narrowed Tesla's lead from 4 percentage points (2023) to 1 percentage point (2024), with quarterly leadership shifting between the two suppliers depending on project timing. This signals that Chinese competitors are now at engineering and operational parity with Tesla; the remaining gap is geography and regulatory advantage (IRA domestic content credits, U.S. grid operator relationships).

3. **Manufacturing scale:** Tesla's Lathrop facility demonstrates that a Western BESS manufacturer can achieve 40 GWh/year output at a single site, matching or exceeding Chinese competitors' per-facility capacity. Shanghai and Texas ramps indicate Tesla can sustain multi-facility scaling.

4. **Supply chain dependency paradox:** Tesla's shift from NMC to LFP chemistry, combined with CATL sourcing, illustrates that even Western BESS suppliers remain dependent on the Chinese cell ecosystem. Tesla's move toward dual-sourcing (CATL + LG Energy Solution) and domestic LFP manufacturing reflects tariff-driven urgency but does not resolve the underlying cost asymmetry with Chinese competitors who source cells from the same suppliers.

5. **Software as moat:** Autobidder's ability to capture grid-service revenues and market arbitrage is a non-hardware moat that Chinese competitors have not fully replicated. This allows Megapack to command higher system prices in Western markets where wholesale electricity markets and ancillary service fees are mature and liquid.

Tracking Megapack pricing, production volume, and deployment mix (North America vs. Europe vs. Asia) is essential for assessing whether the U.S. domestic BESS cost advantage narrows or widens relative to Chinese suppliers.

## Key People

Tesla Energy leadership is not prominently featured in public disclosures. The division operates as part of Tesla's broader energy and storage portfolio. Known roles:

- Tesla Energy is led by executives within Tesla's Energy division, but specific VP or General Manager titles and LinkedIn profiles are not consistently published in English-language sources.

<!-- TODO: locate Tesla Energy VP/General Manager LinkedIn profile; update when publicly available -->

### Key People — Last Reviewed: 2026-10-26

## Supply Chain Position

Tesla Megapack operates at the **Systems Integration and Pack Assembly** layer of the battery supply chain.

**Cell sourcing:** Tesla sources LiFePO4 prismatic cells from:
- **CATL (Contemporary Amperex Technology Co., Ltd.)** — China's largest battery manufacturer; primary supplier through 2024–early 2025
- **LG Energy Solution (LGES)** — South Korean manufacturer with facilities in South Korea and U.S.; increasingly used from 2025 onward to reduce U.S. import tariff exposure

**⚑ Shared supplier — critical dependency:** Tesla Megapack's cell sourcing is intertwined with the same Chinese battery ecosystem it competes against at the system level. CATL supplies cells to:
- Orient Power (Chinese BESS integrator, documented in this research section)
- GSL Energy (Chinese BESS integrator, documented in this research section)
- Sungrow (primary competitor)
- BYD Energy (competitor)

This means Tesla and its Chinese BESS competitors bid against one another for CATL cell allocation. Tariff escalation in 2025 (U.S. raising duties on Chinese batteries) created urgency for Tesla to diversify to LG Energy Solution, but CATL remains a material supplier. For other Western and non-Chinese BESS integrators (e.g., Fluence Energy), this same supplier dependency applies.

**Manufacturing inputs:** Megapack also integrates:
- Power conversion hardware (inverters, transformers) — sourced from established industrial manufacturers
- Containerized enclosures — standard ISO containers, commodity sourcing
- Thermal management components — cooling systems from OEM industrial suppliers

## Claim Verification

### Claim: Powercore reaches 98.86% peak efficiency
**Status:** Unverified

**Supporting sources:**
- [Electrek](https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/) — Tesla specification

**Refuting / questioning sources:**
- No independent measurement found; a peak figure is not comparable with typical-load efficiency

**Summary:** Company specification for a product not yet in operation.

---

### Claim: Tesla Megapack is the world's largest BESS integrator by shipments (2024)

**Status:** Verified

**Supporting sources:**
- [Wood Mackenzie press release, Aug 2025](https://www.woodmac.com/press-releases/tesla-remains-the-top-global-producer-of-battery-energy-storage-systems-in-2024-but-sungrow-narrows-the-gap/) — "Tesla remains the top global producer of battery energy storage systems in 2024" with 15% market share
- [Solar Power World Online, Aug 2025](https://www.solarpowerworldonline.com/2025/08/latest-bess-rankings-show-teslas-global-dominance/) — "Tesla's global dominance" in BESS rankings
- [pv magazine USA, Oct 2025](https://pv-magazine-usa.com/2025/10/27/tesla-energy-up-84-43-5-gwh-deployed-last-12-months-breakout-q4-quarter-coming/) — Tesla Energy deployed 43.5 GWh over 12 months (latest data)

**Summary:** Tesla held 15% global market share in 2024, narrowly ahead of Sungrow (14%). Leadership quarters, but market dynamic is competitive.

---

### Claim: Megapack 2 XL delivers 3.9 MW / 15.6 MWh in 4-hour configuration

**Status:** Verified

**Supporting sources:**
- [Tesla Megapack Design Configurator](https://www.tesla.com/megapack/design) — official specs listing 3.9 MW / 15.6 MWh for 4-hour model
- [California Energy Commission filing (Megapack 2 XL Datasheet)](https://efiling.energy.ca.gov/GetDocument.aspx?tn=243445&DocumentContentId=77253) — regulatory filings confirming 3.9 MW, 15.6 MWh
- [Connecticut Public Utilities Commission filing](https://portal.ct.gov/-/media/csc/3_petitions-medialibrary/petitions_medialibrary/mediapetitionnos1601-1700/pe1607/petitionersubmissions/supplement-attachment-a---megapack_2_xl_datasheet.pdf) — official datasheet

**Summary:** Specifications verified across multiple regulatory and company sources.

---

### Claim: Tesla transitioned Megapack from NMC to LFP chemistry in 2024–2025

**Status:** Verified

**Supporting sources:**
- [Battery Tech Online, 2025](https://www.batterytechonline.com/battery-manufacturing/tesla-to-open-lfp-battery-plant-in-us-with-catl-equipment-report/) — Tesla transitioning BESS to LFP prismatic cells; CATL sourcing
- [Tesmanian, 2024](https://www.tesmanian.com/blogs/tesmanian-blog/tesla-has-released-a-new-megapack-xl-with-lfp-batteries-50-more-powerful-than-the-previous-one) — Megapack XL using LFP batteries
- [BobIsTheOilGuy forum, 2025](https://bobistheoilguy.com/forums/threads/tesla-transitions-grid-storage-to-lfp-prismatic-cells-made-in-china.377221/) — Tesla grid storage transitioning to LFP prismatic cells from Chinese manufacturing

**Summary:** Verified; transition reflects cost optimization and cycle-life requirements for stationary storage.

---

### Claim: Lathrop Megafactory has 40 GWh/year capacity (~10,000 units/year)

**Status:** Verified

**Supporting sources:**
- [Teslarati, 2023](https://www.teslarati.com/tesla-10000-megapack-california-megafactory/) — Lathrop facility capable of producing 10,000 Megapacks annually, representing 40 GWh capacity
- [Tesla Oracle, 2023](https://www.teslaoracle.com/2023/01/31/teslas-megafactory-in-lathrop-with-a-capacity-of-40-gwh-is-ramping-up-production/) — "40 GWh is quickly ramping up production"
- [Inside EVs, 2023](https://insideevs.com/news/618643/tesla-megapack-factory-lathrop-california/) — Tesla's Lathrop Megafactory detailed capacity

**Summary:** Verified; facility represents single-site utility-scale BESS manufacturing at scale comparable to Chinese competitors.

---

### Claim: Megapack pricing fell 51% from early 2024 to early 2025, but Chinese competitors remain 2–3× lower cost

**Status:** Verified (pricing dynamic confirmed; cost gap documented)

**Supporting sources:**
- [ESS News, Feb 2025](https://www.ess-news.com/2025/02/11/tesla-begins-production-at-shanghai-megapack-factory-amid-intensifying-bess-price-war/) — "Tesla begins production at Shanghai Megapack Factory amid intensifying BESS price war"; Chinese systems as low as CNY 0.6/Wh vs. Tesla CNY 2.23/Wh
- [Soltec Power World Online, Aug 2025](https://www.solarpowerworldonline.com/2025/08/latest-bess-rankings-show-teslas-global-dominance/) — pricing pressure and competitive landscape documented
- [pv magazine USA, Jul 2024](https://pv-magazine-usa.com/2024/07/03/tesla-battery-deployment-up-157-megapack-pricing-down-44/) — "Megapack pricing down 44%" (earlier data point in same trend)

**Summary:** Verified; Tesla's significant price reductions not sufficient to match Chinese competitors on hardware cost alone. Non-price factors (software, grid services, IRA credits) sustain market position.

---

### Claim: Tesla Energy division achieved \$10.086B revenue in 2024 and 31.4 GWh deployment

**Status:** Verified

**Supporting sources:**
- [ESS News, Jan 2025](https://www.ess-news.com/2025/01/30/teslas-2024-energy-storage-revenue-surpasses-10-billion/) — "Tesla's 2024 energy storage revenue surpasses \$10 billion"
- [Energy Storage News, Jan 2025](https://www.energy-storage.news/tesla-reports-record-energy-storage-deployments-and-profit-ahead-of-vote-on-musks-monster-pay-proposal/) — Record deployments; financial disclosures
- [Statista, 2024](https://www.statista.com/statistics/821998/revenue-of-tesla-energy-generation-and-storage/) — Tesla Energy revenue figures

**Summary:** Verified from multiple financial and trade sources.

## Sources

- [DCD: Tesla unveils Powercore](https://www.datacenterdynamics.com/en/news/tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers/)
- [Electrek: Powercore specifications](https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/)
- [Energy-Storage.news: SST comparison](https://www.energy-storage.news/teslas-solid-state-transformer-got-everybodys-attention-how-does-it-compare-to-other-ssts/)
- [Tesla Megapack Official Product](https://www.tesla.com/megapack)
- [Tesla Megapack Design Configurator & Specs](https://www.tesla.com/megapack/design)
- [Wood Mackenzie Global BESS Integrator Rankings (Aug 2025)](https://www.woodmac.com/press-releases/tesla-remains-the-top-global-producer-of-battery-energy-storage-systems-in-2024-but-sungrow-narrows-the-gap/)
- [ESS News: Tesla Shanghai Production (Feb 2025)](https://www.ess-news.com/2025/02/11/tesla-begins-production-at-shanghai-megapack-factory-amid-intensifying-bess-price-war/)
- [Battery Tech Online: Tesla LFP Transition (2025)](https://www.batterytechonline.com/battery-manufacturing/tesla-to-open-lfp-battery-plant-in-us-with-catl-equipment-report/)
- [Tesla Support: Autobidder Software](https://www.tesla.com/support/energy/tesla-software/autobidder)
- [Teslarati: Moss Landing Project](https://www.teslarati.com/tesla-megapack-pge-monterey-ca-moss-landing/)
- [Teslarati: Lathrop Production Milestone (2024)](https://www.teslarati.com/tesla-10000-megapack-california-megafactory/)
- [pv magazine USA: Tesla Energy Growth (Oct 2025)](https://pv-magazine-usa.com/2025/10/27/tesla-energy-up-84-43-5-gwh-deployed-last-12-months-breakout-q4-quarter-coming/)
- [Statista: Tesla Energy Revenue](https://www.statista.com/statistics/821998/revenue-of-tesla-energy-generation-and-storage/)
