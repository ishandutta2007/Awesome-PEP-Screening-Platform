# 🛡️ Awesome Politically Exposed Person (PEP) Screening Platform

<p align="center">
  <img src="assets/banner.svg" alt="Awesome PEP Screening Platform Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-PEP-Screening-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-PEP-Screening-Platform?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-PEP-Screening-Platform/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-PEP-Screening-Platform?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-PEP-Screening-Platform/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-PEP-Screening-Platform?style=flat-square&color=orange" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-PEP-Screening-Platform/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 🧭 Overview & SEO Summary

A comprehensive, SEO-optimized curated ecosystem of top **Politically Exposed Person (PEP) screening platforms**, **anti-money laundering (AML) compliance software**, **global sanctions watchlists (OFAC, UN, EU, UK HMT)**, **relatives and close associates (RCA) detection**, and **real-time adverse media intelligence solutions**. 

Designed for compliance officers, MLROs, fintech founders, financial crime investigators, and engineers building automated Know Your Customer (KYC), Customer Due Diligence (CDD), and Enhanced Due Diligence (EDD) pipelines.

---

## 📑 Table of Contents

- [📊 Market Dynamics & Sector Overview](#-market-dynamics--sector-overview)
- [🏢 SaaS & Hosted Commercial Platforms](#-saas--hosted-commercial-platforms)
- [💻 Open-Source Screening Projects](#-open-source-screening-projects)
- [🏗️ Architectural Guidelines for Custom Screening](#️-architectural-guidelines-for-custom-screening)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Market Dynamics & Sector Overview

> **Market Size & Fragmentation:** The global Anti-Money Laundering (AML) and Politically Exposed Person (PEP) screening market is estimated at **$3.8 billion to $4.5 billion** (projected to reach **$8.2 billion+ by 2031** at a ~15.2% CAGR), and the sector is **moderately fragmented**—dominated at the high-end enterprise tier by entrenched data conglomerates (LSEG World-Check, Dow Jones, LexisNexis, Oracle) while simultaneously experiencing agile unbundling from API-first, AI-native regtech challengers (ComplyAdvantage, Flagright, Unit21, AMLYZE).

---

## 🏢 SaaS & Hosted Commercial Platforms

Below is the ranked comparison of leading commercial PEP and sanctions screening SaaS platforms, ordered by company scale (market capitalization, annual revenue, or venture valuation descending).

| Platform | Valuation / Revenue Scale | Primary Capabilities & Focus | Starting Pricing | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle FCCM](https://www.oracle.com/financial-services/)** | **~$480B Market Cap** (Oracle Corporation) | Enterprise financial crime and compliance management suite; deep core-banking batch screening, PEP/sanctions scoring, and case workflow. | **$4,000 / month** (cloud enterprise deployment baseline) | **30-day Free Trial** with $300 Oracle Cloud credits (includes infrastructure & compliance service sandbox evaluation). |
| **[Refinitiv World-Check (LSEG)](https://www.lseg.com/en/risk-intelligence/world-check)** | **~$65B Market Cap** (London Stock Exchange Group) | The global gold-standard risk intelligence database covering PEPs, RCAs, sanctions, and adverse media with auditable regulatory provenance. | **$5,000 / year** (minimum contracted annual gateway tier for small teams) | **No Free Tier**; **14-day assisted Proof-of-Concept (PoC)** / trial upon sales verification with up to 100 sample search lookups. |
| **[LexisNexis Bridger Insight XG](https://risk.lexisnexis.com/)** | **~$38B Market Cap** (RELX Group parent) | Enterprise-grade watchlist and PEP matching engine engineered for massive real-time transaction throughput and false-positive reduction. | **$6,000 / year** (entry-level base license for commercial screening) | **No Free Tier**; **14-day sandbox access** upon compliance qualification with capped manual query test batch (typically 50–100 checks). |
| **[Dow Jones RiskCenter](https://www.dowjones.com/risk-and-compliance/)** | **~$22B Market Cap** (News Corp / Dow Jones) | Premium PEP, sanctions, and adverse media intelligence built on investigative journalism data feeds and deep RCA linkage maps. | **$7,500 / year** (minimum platform subscription package) | **No Free Tier**; **14-day guided corporate trial** granted upon institutional compliance vetting (limited to ~50 live watchlist lookups). |
| **[ComplyAdvantage](https://complyadvantage.com/)** | **~$1.5B Valuation** | AI-driven AML data engine providing real-time PEP, global sanctions, watchlists, and dynamic adverse media monitoring via modern REST APIs. | **$1,000 / month** (or ~$10,000/yr starting tier for growth-stage fintechs) | **No Free Tier**; **14-day full API sandbox trial** with up to 100 screening test calls included. |
| **[Unit21](https://www.unit21.ai/)** | **~$500M Valuation** | No-code compliance operations platform unifying PEP/sanctions screening, transaction monitoring, and case management with customizable rule builders. | **$1,500 / month** (entry starter tier billed annually) | **No Free Tier**; **14-day interactive guided trial** and sandbox environment provided following an introductory demo. |
| **[Sanction Scanner](https://www.sanctionscanner.com/)** | **~$35M Valuation** | Global PEP and sanctions screening API with dynamic updates across 3,000+ watchlists, PEP hierarchies, and adverse media streams. | **$150 / month** (billed annually for entry-level monitoring tier) | **14-day Free Trial** with full API & dashboard access, capped at 50 manual or API searches. |
| **[AMLYZE](https://amlyze.com/)** | **~$20M Valuation** | Regtech SaaS platform built by former financial supervisors offering automated PEP & sanctions screening, customer risk assessment, and AML monitoring. | **€250 / month** (~$275/mo entry tier) | **14-day Free Trial** with sandbox access and up to 100 test screening requests. |
| **[Flagright](https://www.flagright.com/)** | **~$15M Valuation** | Developer-first, API-native AML infrastructure providing sub-second PEP and sanctions screening, biometric verification, and automated rules. | **$250 / month** (Developer starter tier) | **14-day Free Trial** with immediate self-serve API keys and up to 200 free API screening requests. |
| **[NameScan](https://www.namescan.io/)** | **~$8M Valuation** | Pay-as-you-go and subscription identity and PEP verification service offering Emerald, Sapphire, and AML API screening packages. | **$0.45 / check** (Pay-as-you-go starting credit pack) or **$39 / month** | **5 Free Forever Checks** upon registration; no expiry, full PEP & sanctions report generation. |
| **[secuveri](https://secuveri.com)** | **Early stage** (Swiss GmbH, founded 2026) | Swiss identity and age verification API that runs sanctions and PEP screening as part of its KYC + AML check, together with ID document checks (NFC chip reading), selfie liveness, face match and proof of address; EU hosting (Vienna). | **CHF 1.19 per KYC + AML check** incl. sanctions/PEP screening (pay per use) | **50 free verifications every month**, free sandbox, CHF 50 live credit on approval. |

---

## 💻 Open-Source Screening Projects

Curated collection of open-source entity-matching algorithms, record linkage engines, and sanctions pipelines for building self-hosted PEP/AML screening workflows. **Sorted by GitHub stargazers count (descending)**:

1. **[dedupeio/dedupe](https://github.com/dedupeio/dedupe)** [![Stars](https://img.shields.io/github/stars/dedupeio/dedupe?style=social&color=white)](https://github.com/dedupeio/dedupe/stargazers)  
   *Python library that uses machine learning to perform de-duplication and record linkage on entity databases (PEPs, companies, sanctioned individuals).*

2. **[rapidfuzz/RapidFuzz](https://github.com/rapidfuzz/RapidFuzz)** [![Stars](https://img.shields.io/github/stars/rapidfuzz/RapidFuzz?style=social&color=white)](https://github.com/rapidfuzz/RapidFuzz/stargazers)  
   *High-performance C++ and Python string matching library implementing Levenshtein, Jaro-Winkler, and token sorting algorithms essential for sub-millisecond PEP name screening.*

3. **[seatgeek/thefuzz](https://github.com/seatgeek/thefuzz)** [![Stars](https://img.shields.io/github/stars/seatgeek/thefuzz?style=social&color=white)](https://github.com/seatgeek/thefuzz/stargazers)  
   *Fuzzy string matching in Python based on Levenshtein Distance to calculate differences between sequences for KYC name resolution.*

4. **[alephdata/aleph](https://github.com/alephdata/aleph)** [![Stars](https://img.shields.io/github/stars/alephdata/aleph?style=social&color=white)](https://github.com/alephdata/aleph/stargazers)  
   *OCCRP's investigative platform for searching, cross-referencing, and graph-visualizing large datasets of PEPs, sanctions, leaked documents, and corporate filings.*

5. **[moj-analytical-services/splink](https://github.com/moj-analytical-services/splink)** [![Stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=social&color=white)](https://github.com/moj-analytical-services/splink/stargazers)  
   *Fast, scalable probabilistic record linkage and entity resolution engine using the Fellegi-Sunter model in DuckDB, Spark, and AWS Athena for large-scale customer screening.*

6. **[jamesturk/jellyfish](https://github.com/jamesturk/jellyfish)** [![Stars](https://img.shields.io/github/stars/jamesturk/jellyfish?style=social&color=white)](https://github.com/jamesturk/jellyfish/stargazers)  
   *Python library for phonetic and text-distance matching including Soundex, NYSIIS, Metaphone, Damerau-Levenshtein, and Jaro-Winkler.*

7. **[opensanctions/opensanctions](https://github.com/opensanctions/opensanctions)** [![Stars](https://img.shields.io/github/stars/opensanctions/opensanctions?style=social&color=white)](https://github.com/opensanctions/opensanctions/stargazers)  
   *Premier open-source international database combining public sanctions lists, politically exposed persons (PEPs), and persons of interest from 100+ global regulatory sources.*

8. **[alephdata/followthemoney](https://github.com/alephdata/followthemoney)** [![Stars](https://img.shields.io/github/stars/alephdata/followthemoney?style=social&color=white)](https://github.com/alephdata/followthemoney/stargazers)  
   *Data model and ontology for modeling people, companies, bank transactions, and regulatory relationships in financial crime and PEP investigations.*

9. **[opensanctions/nomenklatura](https://github.com/opensanctions/nomenklatura)** [![Stars](https://img.shields.io/github/stars/opensanctions/nomenklatura?style=social&color=white)](https://github.com/opensanctions/nomenklatura/stargazers)  
   *Entity deduplication, record linkage, and data curation engine tailored specifically for FollowTheMoney entities, PEP graphs, and sanctions registries.*

10. **[opensanctions/yente](https://github.com/opensanctions/yente)** [![Stars](https://img.shields.io/github/stars/opensanctions/yente?style=social&color=white)](https://github.com/opensanctions/yente/stargazers)  
    *Self-hosted open-source matching API and screening service for OpenSanctions data, supporting elasticsearch scoring, batch queries, and KYC integration.*

11. **[opensanctions/fingerprints](https://github.com/opensanctions/fingerprints)** [![Stars](https://img.shields.io/github/stars/opensanctions/fingerprints?style=social&color=white)](https://github.com/opensanctions/fingerprints/stargazers)  
    *String normalization and token fingerprinting utility designed to standardize multinational names, aliases, and corporate entities for fuzzy screening.*

12. **[opensanctions/zavod](https://github.com/opensanctions/zavod)** [![Stars](https://img.shields.io/github/stars/opensanctions/zavod?style=social&color=white)](https://github.com/opensanctions/zavod/stargazers)  
    *ETL crawler and data pipeline engine used to ingest, normalize, and publish sanctions, PEP, and conflict-of-interest data from public registries across the globe.*

---

## 🏗️ Architectural Guidelines for Custom Screening

When building an in-house or hybrid compliance screening engine:

1. **Data Ingestion Pipeline**: Ingest curated OpenSanctions feeds or official government publications (OFAC SDN, EU Consolidated, UN Security Council, UK OFSI).
2. **String Normalization & Phonetics**: Strip titles/honorifics, normalize non-Latin scripts (Cyrillic, Arabic, Pinyin) using `fingerprints` and `jellyfish`.
3. **Fuzzy Scoring Engine**: Execute tiered matching using token sort/set ratios (`RapidFuzz` / `thefuzz`) and probabilistic linkage models (`splink`).
4. **Relational & RCA Traversal**: Map relatives and close associates (RCAs) utilizing graph models (`followthemoney` and `nomenklatura`).
5. **Human-in-the-Loop Workflow**: Provide compliance analysts with explainable match scores, highlighted text deltas, and immutable audit logging for regulatory inspection.

---

## 🤝 How to Contribute

Contributions to expand and update this resource list are warmly welcomed!

1. 🍴 **Fork the repository** on GitHub.
2. 🌿 **Create a branch** for your feature: `git checkout -b feature/add-new-screening-tool`.
3. 📝 **Add or update entries**:
   - For SaaS: verify official starting pricing tier and exact free tier/trial limits.
   - For Open-Source: provide repository link and accurate description.
4. 🚀 **Commit your changes**: `git commit -m "Add new PEP screening platform"`
5. 📬 **Open a Pull Request** with a brief summary of the addition.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-PEP-Screening-Platform&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-PEP-Screening-Platform&type=date&legend=top-left)

---

## ⚖️ Disclaimer

- This list is **community-curated** for educational, architectural, and informational purposes only. It does not constitute legal, regulatory, or compliance advice.
- PEP and sanctions screening are mandatory regulated activities under AML/CFT frameworks (e.g., FATF recommendations, EU 5th/6th AML Directives, USA PATRIOT Act, FinCEN guidelines).
- Relying solely on raw public data or open-source prototypes without adequate data governance, false-positive adjudication, and human review may not satisfy statutory due diligence obligations. Consult qualified legal and AML compliance professionals prior to production deployment.
