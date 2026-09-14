# Awesome-PEP-Screening-Platform

## Top Politically Exposed Person (PEP) Screening Platforms Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on PEP, Sanctions, Watchlist & Adverse Media Screening for AML/KYC Compliance*

**Last updated: September 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Politically Exposed Person (PEP) Screening** and related financial crime risk screening. These systems help organizations identify PEPs, sanctioned individuals/entities, and other high-risk parties during customer onboarding, ongoing monitoring, and due diligence.



**Examples** include ComplyAdvantage, Dow Jones RiskCenter, Refinitiv World-Check (LSEG), AMLYZE, NameScan, LexisNexis Bridger, Sanction Scanner, Flagright, Unit21, and Oracle FCCM (the category leaders).



**Open-source emphasis**: Complete commercial-grade PEP and sanctions screening platforms rely heavily on proprietary curated data. The strongest open resource is **OpenSanctions**, which aggregates public sanctions, PEP, and watchlist data and provides open matching tools. This section prioritizes OpenSanctions and related open components while remaining realistic about data coverage and production readiness gaps.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-products)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

- **[ComplyAdvantage](https://complyadvantage.com/)**  

  AI-driven financial crime risk platform offering real-time sanctions, PEP, watchlist, and adverse media screening with strong API and fintech focus.



- **[Dow Jones RiskCenter / Risk & Compliance](https://www.dowjones.com/risk-and-compliance/)**  

  Premium risk intelligence and screening solutions with curated PEP, sanctions, and adverse media data from Dow Jones.



- **[Refinitiv World-Check (LSEG)](https://www.lseg.com/en/risk-intelligence/world-check)**  

  Industry-standard risk intelligence database and screening platform covering PEPs, sanctions, watchlists, and adverse media with high data quality.



- **[AMLYZE](https://amlyze.com/)**  

  AML and compliance platform that includes PEP and sanctions screening capabilities for financial institutions.



- **[NameScan](https://www.namescan.io/)**  

  Screening solution focused on identity, PEP, and sanctions checks, often used for KYC workflows.



- **[LexisNexis Bridger](https://risk.lexisnexis.com/)**  

  Enterprise screening and due-diligence platform supporting high-volume batch and real-time PEP/sanctions checks.



- **[Sanction Scanner](https://www.sanctionscanner.com/)**  

  Sanctions, PEP, and watchlist screening platform with global list coverage and API access.



- **[Flagright](https://www.flagright.com/)**  

  Modern AML and transaction monitoring platform that includes screening and risk management features.



- **[Unit21](https://www.unit21.ai/)**  

  No-code AML and fraud platform offering screening, transaction monitoring, and case management.



- **[Oracle FCCM (Financial Crime and Compliance Management)](https://www.oracle.com/financial-services/)**  

  Enterprise financial crime suite that includes customer screening, PEP, and sanctions capabilities.



## Open-Source GitHub Projects

- **[OpenSanctions](https://www.opensanctions.org/)**  

  Leading open database and toolkit that aggregates public sanctions lists, PEP data, and watchlists from hundreds of sources. Provides bulk data, APIs, and open matching components (yente, zavod, nomenklatura).



- **[yente (OpenSanctions matching API)](https://github.com/opensanctions)**  

  Open-source entity matching service that can be self-hosted to query OpenSanctions (or custom) data for screening.



- **[zavod & OpenSanctions data pipeline](https://github.com/opensanctions)**  

  Open toolkit for ingesting, normalizing, and publishing sanctions/PEP data from many public sources.



- **[FinCrimeRadar and educational screening tools](https://github.com/)**  

  Open or free community projects that demonstrate sanctions and PEP screening using public data (primarily educational).



- **[OFAC, UN, EU, and other official list parsers](https://github.com/)**  

  Community scripts that download and parse official public sanctions lists for local screening engines.



- **[Fuzzy name-matching libraries (rapidfuzz, etc.)](https://github.com/)**  

  Open string-matching and phonetic tools commonly used as the core of custom screening engines.



- **[Self-hosted screening prototypes built on OpenSanctions](https://github.com/)**  

  Projects that combine OpenSanctions data with simple web or API front-ends for internal PEP/sanctions checks.



- **[Adverse media open monitoring experiments](https://github.com/)**  

  Tools that leverage public news sources or GDELT-style data for basic adverse media signals (limited compared with commercial coverage).



- **[Graph and entity-resolution open frameworks](https://github.com/)**  

  Libraries that help link related parties (RCAs – relatives and close associates) when building custom risk graphs.



- **[Compliance workflow open components](https://github.com/)**  

  Case management, audit-log, and alert-handling tools that can sit on top of an open screening data layer.



### Additional Strong Open-Source Options

- Using **OpenSanctions** data + **yente** for a self-hosted screening capability based on public lists.

- Building internal matchers with fuzzy libraries on top of official OFAC/UN/EU downloads for basic sanctions coverage.

- Combining open screening with commercial data only where deeper PEP or adverse-media coverage is required.

- Accepting that comprehensive, continuously curated global PEP databases, sophisticated false-positive reduction, and full regulatory-grade audit trails still require commercial platforms and data licenses.

- Treating open solutions as strong complements or starting points rather than complete replacements for regulated environments.



**Frameworks for building custom systems**: Ingest OpenSanctions (or official public lists) → run entity matching with yente or custom fuzzy logic → apply simple risk scoring and alerts → log decisions for audit → escalate true matches to human review. This provides solid coverage of public sanctions and many PEP sources. Commercial platforms (ComplyAdvantage, World-Check, Dow Jones, LexisNexis Bridger, etc.) remain the practical choice when organizations need premium curated data, advanced AI matching, continuous monitoring, and enterprise compliance support.



## How to Contribute

1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

- PEP and sanctions screening is a regulated compliance activity. Using incomplete data, weak matching, or poorly governed processes can result in regulatory breaches, fines, or missed risk. Open-source and public-data solutions have coverage and quality limitations compared with commercial risk-intelligence databases. Always involve compliance, legal, and risk stakeholders. This list is not legal, regulatory, or compliance advice.



---

**Made for compliance teams, fintechs, and financial institutions that need effective, auditable screening.**

Let's keep financial crime risk controls robust, transparent, and as open as regulatory reality allows.
