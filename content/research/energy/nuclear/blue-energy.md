---
title: "Blue Energy"
date: 2026-03-25
lastmod: 2026-12-30
draft: false
description: "Edinburgh-based nuclear deployment platform; Victoria TX 2.5 GW gas-plus-nuclear project pairs GE Vernova 7HA.02 gas (~1 GW, 2030) with up to five GVH BWRX-300s (~1.5 GW from 2032); NRC accepted CPA Part 1 Nov 2026; $110M TANEO award Dec 2026; FID targeted 2027."
research_area: "energy/nuclear"
source_urls:
  - "https://blueenergy.co/"
  - "https://blueenergy.co/blue-energy-and-crusoe-partner-to-develop-advanced-nuclear-powered-ai-data-center-project-in-port-of-victoria-texas/"
  - "https://blueenergy.co/blue-energy-achieves-key-u-s-nrc-licensing-milestone-paving-the-way-for-power-in-48-months-or-less-with-natural-gas-bridge/"
  - "https://www.datacenterdynamics.com/en/news/crusoe-taps-blue-energy-to-supply-nuclear-power-for-up-to-15gw-data-center-in-port-of-victoria-texas/"
  - "https://www.blueenergy.co/news/nrc-accepts-blue-energys-construction-permit-application-for-texas-power-plant"
  - "https://www.blueenergy.co/news/blue-energy-awarded-110-million-to-build-texas-first-new-nuclear-power-plant-in-40-years"
  - "https://www.nrc.gov/licensing-applications/new-reactor-licensing/advanced-reactors/who-were-working-with/advanced-reactor-app-proj/blue-energy-center-port-victoria-nuclear-unit-1"
last_reviewed: 2026-12-30
stale_after_days: 90
related:
  - "energy/nuclear/_index.md"
  - "datacenters/design-construction/crusoe.md"
  - "datacenters/power-infrastructure/_index.md"
---

> **⚠ Disclaimer:** This entry may be incomplete, out of date, or inaccurate. It is AI-maintained on a best-effort basis. Do not rely on it as a sole source — verify claims independently using the sources listed below.


## Summary

Blue Energy is an Edinburgh, Scotland-based small modular reactor (SMR) developer founded in 2023 by Jake Jurewicz (CEO) and Matt Slotkin, emerging from MIT's Nuclear Science & Engineering Department. The company designs modular light water reactor (LWR) plants built in existing shipyards and fab yards — applying the manufacturing logic of offshore oil & gas platform construction to nuclear power. Blue Energy claims this approach cuts construction time by ~80% (3 years vs. 10+ traditionally) and cost to ~$5,000/kW (vs. $13,000+/kW for recent stick-built nuclear). The company raised $45M in Series A funding in October 2024 from Engine Ventures and At One Ventures. Its flagship **Blue Energy Center – Port of Victoria** is now a **~2.5 GW gas-plus-nuclear** project (GE Vernova gas first, then up to five GVH BWRX-300s) after the August 2026 restructuring with GE Vernova Hitachi. Blue Energy filed NRC construction-permit application Part 1 in September 2026 (accepted November 2026) and received a **$110M TANEO state award** in December 2026. Company milestones point to **gas power in 2030** and **first nuclear power in 2032**, subject to a **2027 FID**.

**⚑ Direct datacenter overlap:** Blue Energy is the power supplier for Crusoe's Port of Victoria AI datacenter campus. See [Crusoe]({{< relref "../../datacenters/design-construction/crusoe.md" >}}) and [Datacenter Power Infrastructure]({{< relref "../../datacenters/power-infrastructure/_index.md" >}}).

## Key Facts

- **Founded:** 2023
- **HQ:** Edinburgh, Scotland (US operations: San Antonio, TX)
- **Type:** Private
- **Co-Founders:** Jake Jurewicz (CEO), Matt Slotkin
- **Origins:** MIT Nuclear Science & Engineering Department
- **Total raised:** $45M (Series A, October 2024)
- **Series A investors:** Engine Ventures (lead), At One Ventures (co-lead); Angular Ventures, Tamarack Global, Propeller Ventures, Starlight Ventures, Nucleation Capital
- **Reactor type:** Light Water Reactor (LWR) — mature, proven technology; not a novel Gen IV design
- **Construction method:** Shipyard / fab yard modular prefabrication; transported to operating site
- **Cost target:** ~$5,000/kW (vs. ~$13,000/kW for recent stick-built US nuclear)
- **Build time claim:** 48 months or less (with gas bridge); nuclear power online ~36 months after gas bridge
- **NRC milestone:** Topical report BE-BOPTR-02-NP approved for construction resequencing; **CPA Part 1 for Blue Energy Center – Port of Victoria Nuclear, Unit 1 (BWRX-300) tendered Sept 15, 2026; NRC accepted for detailed review Nov 13, 2026** — Part 2 expected second half of 2027; NRC target FSER **October 2027**
- **State support:** **$110M** award from Texas Advanced Nuclear Energy Office (TANEO) **Dec 9, 2026** from the $350M Texas Advanced Nuclear Development Fund (matching funds for equipment and construction)
- **Key project:** Victoria, TX — originally 1.5 GW for the Crusoe AI datacenter campus, **now restructured as a 2.5 GW "gas-plus-nuclear" project with GE Vernova Hitachi (August 13, 2026)**
  - **⚑ Major change:** rather than Blue Energy's own modular LWR, the nuclear component is now **up to five GE Vernova Hitachi BWRX-300s** (~1.5 GW, COD from 2032), paired with **two GE Vernova 7HA.02 gas turbines** (~1 GW, COD 2030)
  - **FID targeted 2027**; the August 2026 agreement advances engineering design, licensing and safety analysis. Licensing pathway not specified in the announcement
  - Initial offtake is a nearby data center
  - Gas bridge: power delivery now targeting **2030** (previously 2028); nuclear from **2032** (previously 2031)
- **Business model:** Finance, build, own, and operate; customers purchase power via long-term PPAs (no upfront capital for the customer)

## What It Is / How It Works

> **⚑ 2026 update — read this section with the pivot in mind.** As of the August 13, 2026 agreement with GE Vernova Hitachi, the nuclear generation at Victoria, TX is planned to come from **up to five BWRX-300s**, not from Blue Energy's own modular LWR design. Blue Energy's role at that site now looks closer to project developer, financier and shipyard-construction partner than reactor vendor. The shipyard-prefabrication and construction-resequencing thesis described below remains the company's stated differentiator, but the reactor it is building at its flagship site is now [GE Vernova Hitachi's]({{< relref "ge-hitachi-bwrx300.md" >}}). Whether Blue Energy still intends to license and deploy its own 1.5 GW modular LWR elsewhere was not clarified in the August announcement.

Blue Energy's core insight is that nuclear plant cost and schedule overruns are predominantly a construction problem, not a reactor design problem. The company estimates that 93% of nuclear plant costs are in the balance-of-plant (civil works, cooling systems, turbine halls, electrical infrastructure, security systems) — not the reactor itself. Traditional nuclear builds all of this on-site with craft labor over many years. Blue Energy's approach:

**Shipyard construction:** Fab yards and shipyards are purpose-built for large, complex modular assembly under controlled conditions. Offshore oil platforms, LNG vessels, and naval ships are built this way — Blue Energy applies the same manufacturing logic to nuclear plant modules. The key advantages are: parallel manufacturing of multiple modules simultaneously, factory quality control vs. field construction variability, and reuse of the same tooling and workforce across multiple units.

**Mature LWR technology:** Unlike Kairos (fluoride salt), X-energy (pebble-bed HTGR), or TerraPower (sodium fast), Blue Energy's reactor is a light water reactor — the same fundamental design as the 440+ LWRs currently operating globally. This is a deliberate choice: LWR technology has the longest NRC licensing precedent, the deepest supply chain, the most experienced construction and operating workforce, and the broadest international deployment base. The novelty is in the construction method, not the physics.

**"Passive safety advancements" and walk-away safe design:** The reactor building is submerged in a pool, providing defense-in-depth cooling without active pumping — the pool acts as a passive heat sink. "Walk-away safe" means that in a loss-of-coolant accident, the design can maintain core cooling for 72+ hours without operator action or external power. This is an evolutionary improvement on existing LWR passive safety designs (similar to Westinghouse AP1000 principles).

**Gas-to-nuclear conversion model:** Blue Energy's NRC topical report approval specifically authorizes a construction resequencing approach. Non-nuclear, non-safety-significant infrastructure (civil works, turbine halls, power electronics, cooling towers, switchgear) can be built, financed, and put into service with natural gas generation while the nuclear components proceed through the NRC licensing and fabrication process. This is strategically important for two reasons:
1. **Time to revenue:** Gas generation in 2028 generates cash flow and proves the facility before nuclear commissioning in 2031
2. **Project financing:** The non-nuclear portion of the plant (which Blue Energy estimates represents a large fraction of total capex) can attract conventional infrastructure financing that cannot be secured for nuclear-specific construction — broadening the capital base

**Port of Victoria, Texas project:** The site is at the Port of Victoria, south of the city of Victoria in Calhoun County. The Victoria County Navigation District has formally partnered with Blue Energy on the project. The 1.5 GW capacity makes this one of the largest announced SMR projects by output. The Crusoe AI datacenter campus at this site would be powered behind-the-meter — avoiding ERCOT grid interconnection delays that affect competing datacenter power strategies.

## Notable Developments

- **2026-08-13:** **Blue Energy and GE Vernova Hitachi sign an agreement launching the next phase** of the Victoria, Texas project — restructured to **2.5 GW total**: two GE Vernova 7HA.02 gas turbines (~1 GW, COD 2030) plus **up to five GE Vernova Hitachi BWRX-300 SMRs** (~1.5 GW, COD from 2032). FID targeted 2027. ([GE Vernova](https://www.gevernova.com/news/press-releases/blue-energy-ge-vernova-hitachi-launch-next-phase-gas-plus-nuclear-project); [PRNewswire](https://www.prnewswire.com/news-releases/blue-energy-ge-vernova-hitachi-sign-agreement-to-launch-next-phase-of-texas-gas-plus-nuclear-project-302850317.html); [WNN](https://www.world-nuclear-news.org/articles/blue-energy-ge-vernova-take-gas-plus-nuclear-collaboration-to-next-stage); [POWER](https://www.powermag.com/texas-2-5-gw-gas-plus-nuclear-project-proceeds-to-engineering-licensing-phase/))
- **2026-07:** Earlier phase of the GE Vernova collaboration — two 7HA.02 gas turbines reserved for 2029 delivery for the Texas site. ([ANS Industry Update](https://www.ans.org/news/article-8165/industry-updatejuly-2026/))
- **2025 (early):** NRC approves Blue Energy's licensing topical report (BE-BOPTR-02-NP) — formally authorizes the construction resequencing approach; clarifies which project elements require prior NRC approval and which do not. ([Blue Energy](https://blueenergy.co/blue-energy-achieves-key-u-s-nrc-licensing-milestone-paving-the-way-for-power-in-48-months-or-less-with-natural-gas-bridge/))
- **2024 (late):** Blue Energy and Crusoe announce partnership to develop 1.5 GW nuclear-powered AI datacenter campus at Port of Victoria, TX; gas bridge 2028, nuclear 2031. ([Blue Energy](https://blueenergy.co/blue-energy-and-crusoe-partner-to-develop-advanced-nuclear-powered-ai-data-center-project-in-port-of-victoria-texas/)) ([Data Center Dynamics](https://www.datacenterdynamics.com/en/news/crusoe-taps-blue-energy-to-supply-nuclear-power-for-up-to-15gw-data-center-in-port-of-victoria-texas/))
- **2024-10:** Series A — $45M; Engine Ventures and At One Ventures lead. ([VC News Daily](https://www.vcnewsdaily.com/blue-energy/venture-capital-funding/xtcsftnkgn))
- **2026-12-09:** **$110M TANEO funding** for Blue Energy Center – Port of Victoria (equipment and construction activities). ([Blue Energy](https://www.blueenergy.co/news/blue-energy-awarded-110-million-to-build-texas-first-new-nuclear-power-plant-in-40-years))
- **2026-11-16:** NRC **accepts CPA Part 1** for Port of Victoria Unit 1 (BWRX-300); application ready for safety and environmental review. ([Blue Energy](https://www.blueenergy.co/news/nrc-accepts-blue-energys-construction-permit-application-for-texas-power-plant); [NRC project page](https://www.nrc.gov/licensing-applications/new-reactor-licensing/advanced-reactors/who-were-working-with/advanced-reactor-app-proj/blue-energy-center-port-victoria-nuclear-unit-1))
- **2026-09-15:** Files **CPA Part 1** with the NRC for the Victoria nuclear unit.
- **2023:** Founded by Jake Jurewicz and Matt Slotkin; emerged from MIT Nuclear Science & Engineering.

## Key People

### Jake Jurewicz — Co-Founder and CEO
- **LinkedIn:** Search "Jake Jurewicz Blue Energy nuclear"
- **Role:** Co-founder and CEO
- **Background:** MIT Nuclear Science & Engineering Department; one of the two original founders; leads company strategy and external relationships including the Crusoe partnership and NRC engagement
- **Notes:** Nuclear engineer by training; the MIT NSE origin gives Blue Energy technical credibility in LWR design and NRC engagement that purely finance-led nuclear startups lack

### Matt Slotkin — Co-Founder
- **LinkedIn:** Search "Matt Slotkin Blue Energy"
- **Role:** Co-founder
- **Background:** MIT NSE peer of Jurewicz; co-developed the shipyard construction model; specific current title not confirmed in public sources

### Antonios Zoulis — Nuclear Licensing Advisor
- **LinkedIn:** Search "Antonios Zoulis Blue Energy"
- **Role:** Senior licensing and regulatory advisor
- **Background:** 30+ years of commercial and nuclear regulatory experience; supports NRC licensing activities; critical for navigating topical report approval and construction permit process
- **Notes:** This kind of senior licensing expertise is a genuine differentiator for early-stage nuclear startups — NRC engagement requires deep institutional knowledge

### People — Last Reviewed: 2026-12-30

## Supply Chain Position

Blue Energy sits at the **Nuclear Power Plant Developer/Owner-Operator** layer — designing the plant, contracting fabrication, securing NRC licensing, and owning/operating the facility under long-term PPAs.

| Layer | Detail |
|-------|--------|
| **Fuel (upstream)** | Low-enriched uranium (LEU) — LWR fuel; multiple NRC-licensed US fabricators (Global Nuclear Fuel, Framatome, Westinghouse); less constrained than HALEU required by Gen IV designs |
| **Reactor pressure vessel** | Heavy forgings required; Japan Steel Works and Doosan are primary global sources; 3–5 year lead times |
| **Turbine-generators** | GE Vernova, Siemens Energy, Mitsubishi Power — standard steam turbine supply chain; not nuclear-specific |
| **Modular fabrication** | Shipyards/fab yards (specific contractor not disclosed) — the key manufacturing partnership Blue Energy has not yet named publicly |
| **NRC licensing** | In-progress; topical report approved; construction permit application planned 2027 |
| **EPC contractor** | Not yet publicly named |
| **Power customer (downstream)** | Crusoe (Port of Victoria, TX); PPA structure, no upfront capital for customer |

**⚑ Fabrication partner not disclosed:** The shipyard manufacturing model is Blue Energy's primary cost and schedule claim, but the specific shipyard or fab yard partner has not been named publicly. The credibility of the 3-year build time depends entirely on which fabricator is engaged, their capacity, and their experience with nuclear-grade quality assurance. This is the most important unverified element in Blue Energy's story.

**⚑ LWR fuel supply is relatively benign:** Unlike HALEU-dependent designs (X-energy, Oklo), Blue Energy's LWR design uses standard low-enriched uranium. The US LEU supply chain is well-established with multiple qualified fabricators. This is a genuine risk reduction vs. Gen IV competitors.

## Claim Verification

### Claim: 3-year build time vs. 10+ years traditionally
**Status:** Unverified; NRC topical report approval is a necessary but not sufficient precondition; no shipyard nuclear build has been completed at this scale

**Mechanism claimed:** Shipyard/modular fabrication eliminates sequential on-site construction; parallel fabrication of modules; factory QA vs. field QA. This is the same logic that reduced offshore wind platform construction times.

**Supporting:**
- NRC approval of construction resequencing topical report confirms the regulatory pathway is viable — a real milestone
- The offshore oil & gas analogy is genuinely applicable: platform jacket fabrication at shipyards has achieved remarkable scale and speed
- LWR technology eliminates the licensing novelty risk that has delayed Gen IV designs for decades

**Refuting / questioning:**
- Nuclear quality assurance (10CFR50 Appendix B) is more stringent than oil & gas quality systems; the assumption that a shipyard can simply switch to nuclear-grade QA is unproven at scale
- No modular shipyard-constructed commercial nuclear power plant exists anywhere in the world; the claim is a design-stage projection, not an operational result
- NuScale, Rolls-Royce SMR, and others have made similar cost/schedule claims at design stage; NuScale's CFPP project was cancelled due to cost overruns before it broke ground
- The specific shipyard partner has not been named; without a named, qualified fabricator, the 3-year timeline is aspirational
- The 2031 nuclear generation target was announced in late 2024; a 7-year timeline to nuclear generation is less aggressive than the "3 years" headline suggests

**Summary:** The construction resequencing approach is novel and NRC-approved — a legitimate regulatory achievement. With CPA Part 1 accepted in November 2026, track (1) Part 2 submittal (~2027), (2) NRC safety decision (target FSER October 2027), (3) FID (2027), and (4) named shipyard/fab yard partner for Blue Block delivery.

### Claim: $5,000/kW cost vs. $13,000/kW traditional
**Status:** Design-stage target; unverified; no reference plant exists

**Supporting:**
- The $13,000/kW figure is accurate for recent stick-built US nuclear (Vogtle Units 3 & 4 came in at ~$14,000–$17,000/kW)
- The $5,000/kW target is consistent with what Korean and Chinese shipyard-built reactors have achieved historically (APR-1400 in UAE at ~$5,400/kW); this is the most credible evidence that the target is achievable
- Modular manufacturing does systematically reduce costs in analogous industries

**Refuting / questioning:**
- Korean/UAE nuclear builds involved established utilities with decades of nuclear experience and lower labor costs; a startup applying the same model faces a steeper learning curve
- The NRC's more stringent quality requirements than Korean or UAE regulatory frameworks add cost that may not appear in international comparisons

**Summary:** The $5,000/kW target is credible as a design goal with historical precedent in international nuclear builds. Whether a US startup can achieve it in a US regulatory environment is unproven. Track against first construction permit costs and independent project finance underwriting assumptions when available.

## Sources

- [Blue Energy — blueenergy.co](https://blueenergy.co/)
- [Blue Energy and Crusoe Partner for Port of Victoria TX — Blue Energy](https://blueenergy.co/blue-energy-and-crusoe-partner-to-develop-advanced-nuclear-powered-ai-data-center-project-in-port-of-victoria-texas/)
- [Blue Energy Achieves NRC Licensing Milestone — Blue Energy](https://blueenergy.co/blue-energy-achieves-key-u-s-nrc-licensing-milestone-paving-the-way-for-power-in-48-months-or-less-with-natural-gas-bridge/)
- [Crusoe Taps Blue Energy for Port of Victoria Nuclear — Data Center Dynamics](https://www.datacenterdynamics.com/en/news/crusoe-taps-blue-energy-to-supply-nuclear-power-for-up-to-15gw-data-center-in-port-of-victoria-texas/)
- [Blue Energy and Crusoe Plan Texas Nuclear-Powered Data Centre — World Nuclear News](https://world-nuclear-news.org/articles/blue-energy-and-crusoe-unveil-texas-nuclear-powered-data-centre-plan)
- [Blue Energy Series A ($45M) — VC News Daily](https://www.vcnewsdaily.com/blue-energy/venture-capital-funding/xtcsftnkgn)
- [Blue Energy — Accelerating SMR Deployments — Nucleation Capital](https://nucleationcapital.com/blue-energy-accelerating-deployment-smrs)
- [Blue Energy NRC Pre-Application Activities — U.S. NRC](https://www.nrc.gov/reactors/new-reactors/advanced/who-were-working-with/pre-application-activities/blue-energy)
- [Victoria County Navigation District Partners with Blue Energy — Port of Victoria](https://www.portofvictoria.com/news-and-media/p/item/65061/victoria-navigation-district-partners-with-blue-energy-to-advance-small-modular-nuclear-power-project)
- [NRC Accepts Construction Permit Application — Blue Energy (Nov 2026)](https://www.blueenergy.co/news/nrc-accepts-blue-energys-construction-permit-application-for-texas-power-plant)
- [TANEO $110M Award — Blue Energy (Dec 2026)](https://www.blueenergy.co/news/blue-energy-awarded-110-million-to-build-texas-first-new-nuclear-power-plant-in-40-years)

## See Also

**Data center BTM context:** {{< relref "../../datacenters/behind-meter-power/_index.md" >}} — covers Blue Energy's Crusoe partnership for the Port of Victoria, Texas nuclear-powered data center (1.5 GW target, power start 2031) within the broader BTM power landscape.
