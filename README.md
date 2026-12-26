# Awesome-Financial-Risk-Management

# Top Financial Risk Management Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Quantitative Risk & Value-at-Risk (VaR) Modeling, Credit Scoring & Basel/IFRS 9 Analytics, AML/Sanctions Screening & Entity Resolution, Regulatory Reporting (XBRL/FINREP/COREP), Governance Risk & Compliance (GRC) & Fraud Decision Engines*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Risk Management**. These quantitative pricing engines, AML/sanctions screeners, entity-resolution graphs, regulatory reporting validators, and GRC workbenches help banks, FinTechs, insurers, and corporate treasury teams model market/credit/liquidity risk, detect money laundering and fraud rings, enforce risk registers, and automate statutory filings.

**Examples** include Intuit Risk Management (QuickBooks/Intuit Enterprise Fraud & Risk), Moody's Analytics, SAS Risk Management, Kamakura Risk Manager (SAS), AxiomSL (Adenza / Nasdaq), MetricStream, LogicManager, Resolver (Kroll), Riskonnect, and Quantexa (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, quantitative risk & derivatives pricing libraries (QuantLib, OpenRisk/transitionMatrix, Riskfolio-Lib, PyPortfolioOpt, OpenBB), AML/sanctions screening & entity resolution graphs (OpenSanctions, Moov Watchman, Senzing/Splink, Neo4j Community), financial GRC & risk registers (CISO Assistant, Eramba, SimpleRisk), and real-time fraud rules & XBRL regulatory engines (GoRules ZEN, Apache Flink, Arelle) — ideal for Chief Risk Officers (CROs), quantitative analysts (quants), FinTech risk engineers, and AML/compliance officers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Intuit Risk Management (Intuit Enterprise Fraud, Compliance & Credit Risk)](https://intuit.com)**  
  AI-driven payment fraud prevention, merchant underwriting, and cash-flow credit risk scoring embedded across QuickBooks, TurboTax, and Intuit payment rails.

- **[Moody's Analytics (RiskConfidence, CreditLens & ImpairmentStudio)](https://moodys.com)**  
  Global benchmark suite for credit risk modeling, IFRS 9 / CECL expected credit loss calculations, Basel III/IV capital adequacy, and KYC/AML entity intelligence.

- **[SAS Risk Management (with Kamakura Risk Manager)](https://sas.com)**  
  Enterprise risk analytics platform uniting Asset-Liability Management (ALM), credit stress testing, market risk Value-at-Risk (VaR), and regulatory capital governance.

- **[Kamakura Risk Manager (by SAS)](https://sas.com)**  
  Integrated enterprise risk system covering credit risk, market risk, liquidity risk, transfer pricing, and multi-currency balance-sheet simulation for financial institutions.

- **[AxiomSL (Nasdaq Regulatory Reporting & ControllerView)](https://nasdaq.com)**  
  Industry-standard regulatory reporting and risk data aggregation platform automating Basel, COREP/FINREP, CCAR, SEC, and central-bank statutory disclosures across 50+ jurisdictions.

- **[MetricStream](https://metricstream.com)**  
  Enterprise Governance, Risk, and Compliance (GRC) platform delivering operational risk management, quantitative cyber/financial risk modeling, internal audit, and regulatory compliance.

- **[LogicManager](https://logicmanager.com)**  
  Enterprise Risk Management (ERM) software connecting financial controls, vendor/third-party risk, incident management, and board-level risk taxonomy reporting.

- **[Resolver (by Kroll)](https://resolver.com)**  
  Risk intelligence, financial crime investigation, internal audit, and enterprise risk register platform designed for banking, insurance, and corporate security teams.

- **[Riskonnect](https://riskonnect.com)**  
  Integrated Risk Management (IRM) software uniting enterprise risk registers, treasury/insurable risk, business continuity planning, and third-party vendor risk.

- **[Quantexa](https://quantexa.com)**  
  Decision Intelligence platform using Contextual Entity Resolution and graph analytics to detect complex AML money-laundering networks, fraud rings, and credit concentration risk.

## Open-Source GitHub Projects

- **[QuantLib (`lballabio/QuantLib`)](https://github.com)**  
  Flagship open-source C++ quantitative finance library (with Python, R, Java, and C# bindings) for derivatives pricing, yield-curve bootstrapping, interest-rate/credit risk modeling, and Monte Carlo VaR simulations.

- **[Riskfolio-Lib (`dcajasn/Riskfolio-Lib`) & PyPortfolioOpt (`robertmartin8/PyPortfolioOpt`)](https://github.com)**  
  Leading open-source Python libraries for quantitative portfolio optimization and risk budgeting—implementing Conditional Value-at-Risk (CVaR), Expected Shortfall, Entropic Drawdown-at-Risk, and Hierarchical Risk Parity (HRP).

- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com)**  
  Comprehensive open-source AML/KYC sanctions and Politically Exposed Persons (PEP) intelligence graph consolidating global watchlists, corporate ownership registries, and debarment lists.

- **[Moov Watchman (`moov-io/watchman`)](https://github.com)**  
  Ultra-fast open-source HTTP service and Go library for real-time OFAC and international sanctions list screening, entity fuzzy matching, and wire/ACH compliance checks.

- **[Splink (`moj-analytical-services/splink`) & Zingg (`zinggAI/zingg`)](https://github.com)**  
  High-scale open-source probabilistic entity resolution and record-linkage engines (Quantexa entity-resolution core) deduplicating counterparties, beneficial owners, and shell companies across millions of records.

- **[Neo4j Community Edition (`neo4j/neo4j`) & Memgraph (`memgraph/memgraph`)](https://github.com)**  
  Premier open-source property graph databases powering real-time financial fraud ring detection, circular transaction tracing, and multi-hop counterparty exposure graphs.

- **[CISO Assistant (`intuitem/ciso-assistant-community`) & Eramba (`eramba/eramba`)](https://github.com)**  
  Full-featured open-source Governance, Risk, and Compliance (GRC) platforms (MetricStream/LogicManager/Resolver alternatives) managing financial risk registers, SOX/ISO/DORA controls, and internal audits.

- **[SimpleRisk (`simplerisk/bundles`)](https://github.com)**  
  Accessible open-source Enterprise Risk Management system allowing risk officers to log financial/operational risks, score likelihood-vs-impact matrices, and track mitigation plans.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  Blazing-fast open-source business rules engine written in Rust empowering credit and fraud risk teams to author and execute decision tables, velocity limits, and underwriting scorecards in sub-milliseconds.

- **[OpenRisk `transitionMatrix` (`open-risk/transitionMatrix`) & `concentrationMetrics`](https://github.com)**  
  Specialized open-source Python packages for credit rating migration matrices, IFRS 9 / CECL stage transitions, Herfindahl-Hirschman portfolio concentration indices, and credit stress testing.

- **[Arelle (`Arelle/Arelle`)](https://github.com)**  
  Industry-standard open-source XBRL and iXBRL validation and reporting engine written in Python (AxiomSL regulatory filing core) used by central banks and institutions for EBA COREP/FINREP and SEC filings.

- **[Apache Flink (`apache/flink`) & RisingWave (`risingwavelabs/risingwave`)](https://github.com)**  
  High-throughput open-source stateful stream processing engines computing real-time sliding-window transaction velocity, intraday liquidity positions, and anomalous payment alerts.

- **[OpenBB (`OpenBB-finance/OpenBB`)](https://github.com)**  
  Premier open-source financial analytics and market intelligence workspace integrating macroeconomic yield curves, FX volatility, equity fundamentals, and custom risk models.

- **[TheHive (`TheHive-Project/TheHive`) & Shuffle (`Shuffle/Shuffle`)](https://github.com)**  
  Scalable open-source incident case-management and SOAR automation platforms adaptable for AML Suspicious Activity Report (SAR) investigations and fraud alert triage.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`) & Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Mission-critical, strictly serializable open-source financial accounting databases enforcing real-time balance limits, atomic two-phase holds, and deterministic auditability to eliminate settlement risk.

- **[Scorecardpy (`ShichenXie/scorecardpy`) & Scikit-Learn (`scikit-learn/scikit-learn`)](https://github.com)**  
  Standard open-source Python toolkits for building traditional Weight-of-Evidence (WoE) / Information Value (IV) banking credit scorecards, Probability of Default (PD), and Loss Given Default (LGD) models.

- **[Fairlearn (`fairlearn/fairlearn`) & SHAP (`shap/shap`)](https://github.com)**  
  Essential open-source model explainability and algorithmic fairness libraries providing adverse-action reason codes and bias audits required by banking regulators for credit and risk models.

- **[DuckDB (`duckdb/duckdb`) & ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**
