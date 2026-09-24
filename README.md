# 🛡️ Awesome Sensitive Data Masking

<div align="center">

![Awesome Sensitive Data Masking Banner](assets/banner.svg)

### 🚀 A Curated List of SaaS Products, Enterprise Platforms & Open-Source Privacy Engineering Projects
*Focused on Static Data Masking (SDM), Dynamic Data Masking (DDM), PII Discovery, De-identification, Tokenization, Anonymization, and Synthetic Data Generation.*

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Sensitive-Data-Masking/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Sensitive-Data-Masking?style=flat-square&color=gold" alt="GitHub Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Sensitive-Data-Masking/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Sensitive-Data-Masking?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Sensitive-Data-Masking/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Sensitive-Data-Masking?style=flat-square&color=green" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Sensitive-Data-Masking/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Sensitive-Data-Masking/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Last updated: August 2026**

</div>

---

## 📖 Overview

This repository tracks notable **SaaS / hosted enterprise platforms** and **open-source tools** for **Sensitive Data Masking (SDM)**, **Dynamic Data Masking (DDM)**, and **Privacy-Enhancing Technologies (PET)**. These solutions discover, classify, mask, redact, anonymize, pseudonymize, tokenize, or replace sensitive and personally identifiable information (PII/PHI/PCI) while preserving high data utility for software engineering, non-production test environments, AI/ML training, analytics, and cross-border regulatory compliance (**GDPR**, **HIPAA**, **PCI DSS**, **CCPA/CPRA**, **GLBA**, and **ISO 27701**).

---

## 📑 Table of Contents

* [☁️ SaaS & Hosted Enterprise Platforms](#-saas--hosted-enterprise-platforms)
* [💻 Open-Source GitHub Projects](#-open-source-github-projects)
  * [🔍 PII Detection, Redaction & NLP](#-pii-detection-redaction--nlp)
  * [🔒 Structured Data Anonymization & Differential Privacy](#-structured-data-anonymization--differential-privacy)
  * [🤖 Synthetic Data Generation & Mock Test Data](#-synthetic-data-generation--mock-test-data)
  * [🗄️ Database-Level Masking & Transformation](#️-database-level-masking--transformation)
  * [✅ Data Quality & Validation Frameworks](#-data-quality--validation-frameworks)
  * [🌐 Data Discovery, Metadata & Governance](#-data-discovery-metadata--governance)
  * [🔐 Cryptography, Secrets & Tokenization](#-cryptography-secrets--tokenization)
* [🧩 Recommended Self-Hosted Stacks](#-recommended-self-hosted-stacks)
* [🔄 Sensitive Data Protection Lifecycle](#-sensitive-data-protection-lifecycle)
* [📊 Data Masking Architecture & Workflows](#-data-masking-architecture--workflows)
* [🛠️ Masking Techniques Reference](#️-masking-techniques-reference)
* [📈 Sensitive Data Masking Metrics & KPIs](#-sensitive-data-masking-metrics--kpis)
* [🤖 AI-Assisted Sensitive Data Protection](#-ai-assisted-sensitive-data-protection)
* [📈 Star History](#-star-history)
* [🤝 How to Contribute](#-how-to-contribute)
* [⚖️ Disclaimer](#️-disclaimer)

---

## ☁️ SaaS & Hosted Enterprise Platforms

> **📊 Market Size & Industry Dynamics:** The global Sensitive Data Masking, Test Data Management (TDM), and Privacy-Enhancing Technologies (PET) market is estimated at **$2.1 Billion – $3.8 Billion**, projected to reach over **$8.6 Billion by 2030** (CAGR of ~18.2%). The sector is **moderately fragmented**: legacy enterprise giants (IBM, Oracle, Informatica) maintain substantial market shares across legacy on-premise RDBMS deployments, while high-growth specialized vendors (Delphix/Perforce, BigID, Immuta, Gretel.ai, Tonic.ai) aggressively lead modern cloud-native niches including AI synthetic data, dynamic policy enforcement, Data Security Posture Management (DSPM), and developer-first data privacy.

*The table below is sorted descending by company valuation / annual revenue scale.*

| Platform | Description | Company Size / Valuation / Revenue | Starting Pricing | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM Optim](https://www.ibm.com/products/optim)** | Enterprise data lifecycle, test data management, archiving, and persistent data masking across heterogeneous databases. | IBM: ~$62 Billion Annual Revenue / ~$210B+ Market Cap | Starts at ~$1,850 per 100 PVU (Processor Value Units) / ~$18,500 base server deployment | 30-day guided POC trial upon request via IBM Passport Advantage / sales engagement (limited to 1 test database instance) |
| **[Oracle Data Masking and Subsetting](https://www.oracle.com/database/enterprise-edition/data-masking-and-subsetting/)** | Native Oracle Enterprise Edition pack for discovering sensitive data, irreversibly masking schemas, and generating test subsets. | Oracle: ~$53 Billion Annual Revenue / ~$420B+ Market Cap | $11,500 per Processor license or $230 per Named User Plus (NUP) license (+22% annual software support) | 30-day free trial on OCI ($300 cloud credits) + Always Free tier for Oracle Data Safe (includes data masking up to 1,000,000 operations/month free) |
| **[Informatica Test Data Management](https://www.informatica.com/)** | Enterprise platform for test data provisioning, subsetting, masking, and persistent de-identification across multicloud pipelines. | Informatica: ~$1.6 Billion Annual Revenue / ~$11B Valuation | Starts at ~$10,980/month ($131,760/year for 120 IPU/month bundle on AWS Marketplace) | 30-day free trial on IDMC Cloud Data Integration/Quality (limited to cloud sandbox, up to 500 MB per processing job) |
| **[Perforce Delphix](https://www.perforce.com/products/delphix)** | Enterprise Test Data Management and Continuous Compliance suite supporting automated masking and compliant data delivery. | Perforce: ~$500 Million+ Annual Revenue / ~$2.5B+ Valuation | Starts at ~$45,000/year (capacity tier starting from ~1 TB managed data volume) | 30-day guided pilot/POC trial (scoped to 1 test environment and defined pilot data volume) |
| **[Delphix](https://www.delphix.com/)** | Enterprise data virtualization and compliance platform for automated test data masking and on-demand provisioning. | Delphix: ~$150 Million+ Annual Revenue / Acquired by Perforce (~$1.2B) | Starts at ~$45,000/year (or ~$3,750/month per continuous compliance engine tier on cloud marketplaces) | 30-day guided POC trial upon request (limited to 1 non-production engine and scoped pilot dataset) |
| **[BigID](https://bigid.com/)** | AI-augmented data discovery, classification, DSPM, and automated remediation platform for sensitive enterprise estates. | $1.25 Billion Valuation ($100M+ ARR) | Starts at ~$25,000/year for starter discovery and data protection modules | 14-day interactive test-drive trial / guided risk assessment upon request (limited to 5 connected sample data sources) |
| **[Immuta](https://www.immuta.com/)** | Data security and access governance platform providing dynamic data masking, row-level filtering, and differential privacy. | $1.0 Billion Valuation ($100M+ ARR) | Starts at ~$30,000/year (or consumption-based Immuta Units on AWS Marketplace starting at ~$2,500/month) | 14-day free trial via AWS Marketplace / Immuta cloud sandbox (limited to 5 data sources and 10 test users) |
| **[Protegrity](https://www.protegrity.com/)** | Data-centric security platform providing format-preserving tokenization, encryption, anonymization, and privacy controls. | ~$500 Million Valuation (~$80M+ Annual Revenue) | Starts at ~$50,000/year (core gateway / server subscription tier) | Free Developer Edition (free containerized API toolkit for prototyping/local testing) / 30-day POC trial for Enterprise Edition |
| **[Redgate Data Masker](https://www.red-gate.com/)** | Database obfuscation and sanitization tool for SQL Server and Oracle to sanitize confidential data in non-prod environments. | Redgate: ~$400 Million Valuation (~$75M+ Annual Revenue) | Starts at ~$1,795/year per database instance (or Redgate Test Data Manager capacity tier starting from ~1 TB) | 14-day free trial with full feature access (no credit card required; limited to 5 test instances/users) |
| **[Privitar](https://www.privitar.com/)** | Data provisioning and privacy engineering platform offering policy-based de-identification, tokenization, and access control. | ~$400 Million Valuation (Acquired by Virtru) | Starts at ~$60,000/year for base enterprise deployment | 30-day guided POC trial upon request (limited to 1 test cluster and scoped data pipeline) |
| **[Gretel](https://gretel.ai/)** | Privacy engineering and synthetic data platform supporting PII transformation, differential privacy, and synthetic generation APIs. | ~$350 Million Valuation ($68M+ VC Funding Raised) | Starts at $295/month (Team tier, includes pay-as-you-go at $2.20/credit) | Free forever plan ($0/month) with 15 monthly credits (up to 2 concurrent jobs, 1-hour max runtime per job) |
| **[Tonic.ai](https://www.tonic.ai/)** | Developer-first test data management, relational database masking, and unstructured text redaction platform. | ~$250 Million Valuation ($45M+ VC Funding Raised) | Starts at $29/month (Tonic Fabricate Plus tier with $25 monthly credits) or $500/month (Tonic Structural Cloud base tier) | Free forever plan with $5 monthly credits (Tonic Fabricate) / 14-day free trial for Tonic Structural Cloud (full sandbox access) |
| **[K2view Test Data Management](https://www.k2view.com/)** | Entity-based test data management platform supporting synthetic data generation and masking across distributed systems. | ~$250 Million Valuation (~$50M+ Annual Revenue) | Starts at ~$1,000/year (base cloud connector tier) to ~$75,000/year for enterprise data product deployments | 30-day free trial on K2view Cloud / iPaaS (limited to 1 business entity and test sandbox) |
| **[Mage Data](https://www.magedata.ai/)** | Enterprise data privacy and test data platform for sensitive data discovery, static/dynamic masking, and synthetic data. | ~$80 Million Valuation (~$15M+ ARR) | Starts at ~$30,000/year for base enterprise subscription tier | Free interactive online demo (up to 250 characters per test run) + 14-day guided sandbox trial upon request |
| **[DataMasque](https://www.datamasque.com/)** | Database data masking platform focused on irreversibly sanitizing production databases for development/testing pipelines. | ~$30 Million Valuation (~$5M+ ARR) | Starts at $49/hour (or ~$2,000/month base instance license on AWS/Azure Marketplace) | 30-day free trial via AWS/Azure/Snowflake Marketplace (limited to 1,000 rows per table per masking run) |
| **[IRI FieldShield](https://www.iri.com/solutions/data-masking)** | High-performance structured data discovery, masking, pseudonymization, and encryption platform for databases and flat files. | IRI: ~$25 Million Annual Revenue (Privately Held) | Starts at $6,000 (first hostname perpetual license) or ~$3,500/year subscription | 14-day free evaluation license upon NDA request (includes IRI Workbench GUI; limited to test datasets) |
| **[IRI DarkShield](https://www.iri.com/products/darkshield)** | Sensitive data discovery and de-identification engine for unstructured files, documents, images, NoSQL, and semi-structured sources. | IRI: ~$25 Million Annual Revenue (Privately Held) | Starts at $6,000 (file/image source base license, scaling to $60,000) or ~$3,500/year subscription | 14-day free evaluation license upon NDA request (includes IRI Workbench GUI; limited to local test documents) |

---

## 💻 Open-Source GitHub Projects

*Each section below is sorted by GitHub Star count in descending order.*

### 🔍 PII Detection, Redaction & NLP

* **[Hugging Face Transformers](https://github.com/huggingface/transformers)** [![GitHub stars](https://img.shields.io/github/stars/huggingface/transformers?style=social&label=Stars&color=white)](https://github.com/huggingface/transformers/stargazers)  
  State-of-the-art Natural Language Processing library containing pretrained transformer models (BERT, RoBERTa, DeBERTa, LLMs) for Named Entity Recognition (NER), custom PII identification, and text de-identification.

* **[spaCy](https://github.com/explosion/spaCy)** [![GitHub stars](https://img.shields.io/github/stars/explosion/spaCy?style=social&label=Stars&color=white)](https://github.com/explosion/spaCy/stargazers)  
  Industrial-strength Python NLP library used for high-throughput named-entity recognition (NER), entity linking, and rule-based pattern matching to locate and isolate sensitive entities in unstructured text.

* **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&label=Stars&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Microsoft's production-ready SDK for detecting, analyzing, and anonymizing Personally Identifiable Information (PII) in text and images using NLP recognizers, regular expressions, and customizable redaction operators.

* **[Presidio (Data Privacy Stack)](https://github.com/data-privacy-stack/presidio)** [![GitHub stars](https://img.shields.io/github/stars/data-privacy-stack/presidio?style=social&label=Stars&color=white)](https://github.com/data-privacy-stack/presidio/stargazers)  
  Community organization repository for Presidio, providing integrations for PII detection, redaction, hashing, and tokenization workflows across structured, semi-structured, and image formats.

* **[scrubadub](https://github.com/LeapBeyond/scrubadub)** [![GitHub stars](https://img.shields.io/github/stars/LeapBeyond/scrubadub?style=social&label=Stars&color=white)](https://github.com/LeapBeyond/scrubadub/stargazers)  
  Clean Python library that detects and removes personally identifiable information from free-form text documents, supporting custom filers, regex detectors, and Stanford NER bridges.

* **[Brighter AI Anonymization](https://github.com/brighter-ai/anonymization)** [![GitHub stars](https://img.shields.io/github/stars/brighter-ai/anonymization?style=social&label=Stars&color=white)](https://github.com/brighter-ai/anonymization/stargazers)  
  Open-source precision de-identification and redaction toolkit for vision data, blurring and synthesizing compliant facial and license-plate obfuscations in compliance with GDPR.

* **[Presidio-Spark](https://github.com/Edan-Zimerman/presidio-spark)** [![GitHub stars](https://img.shields.io/github/stars/Edan-Zimerman/presidio-spark?style=social&label=Stars&color=white)](https://github.com/Edan-Zimerman/presidio-spark/stargazers)  
  Scalable Apache Spark connector executing Microsoft Presidio PII analysis and anonymization across petabyte-scale distributed DataFrames.

* **[PII SparkShield](https://github.com/rkniyer999/pii-sparkshield)** [![GitHub stars](https://img.shields.io/github/stars/rkniyer999/pii-sparkshield?style=social&label=Stars&color=white)](https://github.com/rkniyer999/pii-sparkshield/stargazers)  
  Open-source PySpark pipeline demonstrating automated PII detection, reversible tokenization, hashing, cryptographic masking, and synthetic replacement using Presidio and Faker.

---

### 🔒 Structured Data Anonymization & Differential Privacy

* **[ARX Data Anonymization Tool](https://github.com/arx-deidentifier/arx)** [![GitHub stars](https://img.shields.io/github/stars/arx-deidentifier/arx?style=social&label=Stars&color=white)](https://github.com/arx-deidentifier/arx/stargazers)  
  Comprehensive open-source de-identification software supporting formal privacy models: $k$-anonymity, $\ell$-diversity, $t$-closeness, $\delta$-presence, differential privacy, suppression, generalization, and empirical re-identification risk analysis.

* **[OpenDP](https://github.com/opendp/opendp)** [![GitHub stars](https://img.shields.io/github/stars/opendp/opendp?style=social&label=Stars&color=white)](https://github.com/opendp/opendp/stargazers)  
  Community-driven differential privacy library offering verified mathematical building blocks (noise addition, clipping, bounded transformations) for privacy-preserving data analysis and statistical query systems.

* **[SmartNoise SDK](https://github.com/opendp/smartnoise-sdk)** [![GitHub stars](https://img.shields.io/github/stars/opendp/smartnoise-sdk?style=social&label=Stars&color=white)](https://github.com/opendp/smartnoise-sdk/stargazers)  
  Open-source differential privacy platform built in collaboration between Microsoft and Harvard's OpenDP project, enabling differentially private SQL queries and synthetic generation.

* **[IBM Diffprivlib](https://github.com/IBM/differential-privacy-library)** [![GitHub stars](https://img.shields.io/github/stars/IBM/differential-privacy-library?style=social&label=Stars&color=white)](https://github.com/IBM/differential-privacy-library/stargazers)  
  General-purpose Python library for differential privacy in machine learning, containing DP mechanisms, statistical aggregators, and DP-compliant scikit-learn estimators.

* **[Cloak Privacy](https://github.com/cloak-privacy/cloak)** [![GitHub stars](https://img.shields.io/github/stars/cloak-privacy/cloak?style=social&label=Stars&color=white)](https://github.com/cloak-privacy/cloak/stargazers)  
  Privacy-preserving SQL query proxy executing differential privacy, noise addition, and dynamic k-anonymity over relational databases without modifying source schemas.

* **[Amnesia Data Anonymization](https://github.com/AmnesiaProject/amnesia)** [![GitHub stars](https://img.shields.io/github/stars/AmnesiaProject/amnesia?style=social&label=Stars&color=white)](https://github.com/AmnesiaProject/amnesia/stargazers)  
  Flexible open-source anonymization platform that transforms relational and complex transactional datasets into $k$-anonymous and $k^m$-anonymous compliant datasets.

* **[sdcMicro](https://github.com/sdcTools/sdcMicro)** [![GitHub stars](https://img.shields.io/github/stars/sdcTools/sdcMicro?style=social&label=Stars&color=white)](https://github.com/sdcTools/sdcMicro/stargazers)  
  R package and toolkit for Statistical Disclosure Control (SDC) applied to microdata, featuring local suppression, microaggregation, data swapping, and disclosure risk measurement.

* **[US Census Bureau Differential Privacy (DAS)](https://github.com/uscensusbureau/DAS_2020_DDHCA_Production_Code)** [![GitHub stars](https://img.shields.io/github/stars/uscensusbureau/DAS_2020_DDHCA_Production_Code?style=social&label=Stars&color=white)](https://github.com/uscensusbureau/DAS_2020_DDHCA_Production_Code/stargazers)  
  Production differential privacy disclosure avoidance codebase utilized for generating privacy-protected microdata at federal scale.

---

### 🤖 Synthetic Data Generation & Mock Test Data

* **[Faker](https://github.com/joke2k/faker)** [![GitHub stars](https://img.shields.io/github/stars/joke2k/faker?style=social&label=Stars&color=white)](https://github.com/joke2k/faker/stargazers)  
  The ubiquitous Python library for generating realistic mock and synthetic data—including names, addresses, credit cards, emails, UUIDs, dates, and localized PII tokens.

* **[Synthetic Data Vault (SDV)](https://github.com/sdv-dev/SDV)** [![GitHub stars](https://img.shields.io/github/stars/sdv-dev/SDV?style=social&label=Stars&color=white)](https://github.com/sdv-dev/SDV/stargazers)  
  Industry-leading generative ecosystem for synthesizing tabular, relational multi-table, and temporal/time-series datasets using copulas, CTGAN, TVAE, and Bayesian networks.

* **[Mimesis](https://github.com/lk-geimfari/mimesis)** [![GitHub stars](https://img.shields.io/github/stars/lk-geimfari/mimesis?style=social&label=Stars&color=white)](https://github.com/lk-geimfari/mimesis/stargazers)  
  High-performance Python synthetic data generator capable of creating massive volumes of realistic, multilingual dummy data for load testing and database anonymization.

* **[Mock Jutsu](https://github.com/altansayan/mock-jutsu-api)** [![GitHub stars](https://img.shields.io/github/stars/altansayan/mock-jutsu-api?style=social&label=Stars&color=white)](https://github.com/altansayan/mock-jutsu-api/stargazers)  
  Checksum-valid financial and identity test data generator (IBAN MOD-97, Luhn-valid card numbers, TCKN, ISIN), plus real registered BIC/SWIFT codes — unlike format-only fakers, every value passes real validation. CLI, Python SDK, Java library (Maven Central), REST API, and JMeter plugin.

* **[ydata-synthetic](https://github.com/ydataai/ydata-synthetic)** [![GitHub stars](https://img.shields.io/github/stars/ydataai/ydata-synthetic?style=social&label=Stars&color=white)](https://github.com/ydataai/ydata-synthetic/stargazers)  
  Open-source synthetic data generators utilizing Deep Learning generative architectures (WGAN, CTGAN, CramerGAN, TimeGAN) for tabular and time-series data protection.

* **[SynthCity](https://github.com/vanderschaarlab/synthcity)** [![GitHub stars](https://img.shields.io/github/stars/vanderschaarlab/synthcity?style=social&label=Stars&color=white)](https://github.com/vanderschaarlab/synthcity/stargazers)  
  Research-grade Python framework by van der Schaar Lab for synthetic data generation across modalities (tabular, survival, time-series) accompanied by rigorous privacy/utility metrics.

* **[Gretel Client SDK](https://github.com/gretelai/gretel-client)** [![GitHub stars](https://img.shields.io/github/stars/gretelai/gretel-client?style=social&label=Stars&color=white)](https://github.com/gretelai/gretel-client/stargazers)  
  Open-source Python client, CLI, and developer libraries for automating Gretel synthetic data pipelines, transforms, and privacy scoring.

* **[RDT (Reversible Data Transforms)](https://github.com/sdv-dev/RDT)** [![GitHub stars](https://img.shields.io/github/stars/sdv-dev/RDT?style=social&label=Stars&color=white)](https://github.com/sdv-dev/RDT/stargazers)  
  Python library for converting relational database columns (timestamps, categorical, text, numerical) into numeric matrices suitable for synthetic modeling and back.

* **[DeepEcho](https://github.com/sdv-dev/DeepEcho)** [![GitHub stars](https://img.shields.io/github/stars/sdv-dev/DeepEcho?style=social&label=Stars&color=white)](https://github.com/sdv-dev/DeepEcho/stargazers)  
  Synthetic data generator specialized for multi-variable time-series and sequential numerical datasets using deep generative recurrent models.

* **[Statice Synthetic Data Evaluation](https://github.com/statice/synthetic-data)** [![GitHub stars](https://img.shields.io/github/stars/statice/synthetic-data?style=social&label=Stars&color=white)](https://github.com/statice/synthetic-data/stargazers)  
  Open-source benchmarking suite and evaluation framework for measuring privacy risk, membership inference vulnerability, and statistical fidelity of synthetic datasets.

---

### 🗄️ Database-Level Masking & Transformation

* **[Apache Spark](https://github.com/apache/spark)** [![GitHub stars](https://img.shields.io/github/stars/apache/spark?style=social&label=Stars&color=white)](https://github.com/apache/spark/stargazers)  
  High-throughput unified analytics engine for large-scale distributed data processing, capable of executing vectorized masking, tokenization, hashing, and anonymization pipelines.

* **[dbt-core](https://github.com/dbt-labs/dbt-core)** [![GitHub stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&label=Stars&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Data build tool enabling data engineers to write modular, version-controlled SQL transformation and pseudonymization macros for database and data warehouse tables.

* **[Greenmask](https://github.com/Greenmask/greenmask)** [![GitHub stars](https://img.shields.io/github/stars/Greenmask/greenmask?style=social&label=Stars&color=white)](https://github.com/Greenmask/greenmask/stargazers)  
  Powerful, modern database anonymization and dumping utility for PostgreSQL written in Go, offering stateless deterministic transformations, differential backups, and referential integrity preservation.

* **[PostgreSQL Anonymizer (pg_dump_anon)](https://github.com/dalibo/postgresql_anonymizer)** [![GitHub stars](https://img.shields.io/github/stars/dalibo/postgresql_anonymizer?style=social&label=Stars&color=white)](https://github.com/dalibo/postgresql_anonymizer/stargazers)  
  Native PostgreSQL extension providing declarative dynamic masking policies, anonymized dumps (`pg_dump_anon`), static database masking, and in-place anonymization strategies.

---

### ✅ Data Quality & Validation Frameworks

* **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub stars](https://img.shields.io/github/stars/apache/airflow?style=social&label=Stars&color=white)](https://github.com/apache/airflow/stargazers)  
  Industry-standard workflow orchestration platform for scheduling, monitoring, and orchestrating recurring static data masking, ETL sanitation, and synthetic data provisioning pipelines.

* **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&label=Stars&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Python library for pipeline assertions, automated profiling, and validation, ensuring masked and synthesized datasets preserve required distribution rules and zero unmasked PII leaks.

* **[Prefect](https://github.com/PrefectHQ/prefect)** [![GitHub stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&label=Stars&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern orchestration and workflow engine for building observable, resilient privacy pipelines and scheduled data de-identification jobs.

* **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&label=Stars&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Cloud-native data asset orchestrator facilitating declarative privacy asset transformations, data lineage, and software-defined test data delivery.

* **[Pandera](https://github.com/unionai-oss/pandera)** [![GitHub stars](https://img.shields.io/github/stars/unionai-oss/pandera?style=social&label=Stars&color=white)](https://github.com/unionai-oss/pandera/stargazers)  
  Lightweight statistical data validation and schema enforcement library for Pandas, PySpark, and Polars DataFrames during masking transformation steps.

* **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&label=Stars&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Free open-source CLI and Python library that executes automated data quality checks, schema drift verification, and anomaly detection over masked relational tables.

* **[Airflow Data Masking Provider](https://github.com/datasparq/airflow-provider-data-masking)** [![GitHub stars](https://img.shields.io/github/stars/datasparq/airflow-provider-data-masking?style=social&label=Stars&color=white)](https://github.com/datasparq/airflow-provider-data-masking/stargazers)  
  Apache Airflow provider package offering specialized operators to execute masking, hashing, and tokenization as native workflow DAG tasks.

---

### 🌐 Data Discovery, Metadata & Governance

* **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&label=Stars&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  The open-source metadata platform for the modern data stack, featuring automated sensitive data tagging, data lineage tracking, and compliance auditability.

* **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&label=Stars&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified metadata platform providing automated PII classification, column-level lineage, sensitive data governance, and policy orchestration.

* **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub stars](https://img.shields.io/github/stars/apache/atlas?style=social&label=Stars&color=white)](https://github.com/apache/atlas/stargazers)  
  Scalable governance and metadata framework for enterprises to catalog, classify, and apply security labels to sensitive big data assets.

* **[Amundsen](https://github.com/amundsen-io/amundsen)** [![GitHub stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&label=Stars&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Data discovery and metadata engine indexing table descriptions, column tags, and sensitive data categorizations across enterprise warehouses.

---

### 🔐 Cryptography, Secrets & Tokenization

* **[OpenSSL](https://github.com/openssl/openssl)** [![GitHub stars](https://img.shields.io/github/stars/openssl/openssl?style=social&label=Stars&color=white)](https://github.com/openssl/openssl/stargazers)  
  Robust, commercial-grade, full-featured toolkit and cryptography library providing foundational primitives for AES encryption, HMAC, and secure pseudonyms.

* **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&label=Stars&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Enterprise secret management platform featuring a Transit Secrets Engine that handles format-preserving encryption (FPE), tokenization, and encryption keys without exposing raw data.

* **[Google Tink](https://github.com/google/tink)** [![GitHub stars](https://img.shields.io/github/stars/google/tink?style=social&label=Stars&color=white)](https://github.com/google/tink/stargazers)  
  Multi-language, cross-platform cryptographic library created by Google security engineers providing safe, misuse-resistant APIs for authenticated encryption and deterministic tokenization.

* **[OpenBao](https://github.com/openbao/openbao)** [![GitHub stars](https://img.shields.io/github/stars/openbao/openbao?style=social&label=Stars&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source community-driven fork of Vault hosted under the Linux Foundation, providing tokenization, secret management, and cryptographic transit services.

---

## 🧩 Recommended Self-Hosted Stacks

An enterprise-grade, privacy-compliant self-hosted data masking and test data provisioning ecosystem can be constructed using best-of-breed open-source tools:

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│                          1. SENSITIVE DATA DISCOVERY                           │
│                 Presidio + spaCy + Custom Transformer Recognizers              │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼─────────────────────────────────────────┐
│                    2. CLASSIFICATION & GOVERNANCE CATALOG                      │
│                         OpenMetadata / DataHub / Atlas                         │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼─────────────────────────────────────────┐
│                    3. DATA TRANSFORMATION & MASKING ENGINE                     │
│    PostgreSQL Anonymizer / Greenmask (Databases) │ Apache Spark / dbt (Big Data)│
│    ARX / OpenDP (Anonymization)                  │ SDV / Faker (Synthetic Gen) │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼─────────────────────────────────────────┐
│                    4. SECRETS, TOKENIZATION & KEY MANAGEMENT                   │
│                                OpenBao / Tink                                  │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼─────────────────────────────────────────┐
│                    5. ORCHESTRATION & QUALITY VALIDATION                       │
│                   Apache Airflow + Great Expectations / Pandera                │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Recommended Enterprise Architecture:**
* **Discovery & PII Tagging:** Microsoft Presidio + spaCy NLP models
* **Relational Database Sanitization:** Greenmask / PostgreSQL Anonymizer + dbt
* **Structured Anonymization & Differential Privacy:** ARX + OpenDP
* **Synthetic Test Data Generation:** Synthetic Data Vault (SDV) + Faker
* **Distributed Batch Processing:** Apache Spark / PySpark
* **Workflow Scheduling:** Apache Airflow / Dagster
* **Data Quality Assertions:** Great Expectations
* **Key Management & Tokenization:** OpenBao / Google Tink

---

## 🔄 Sensitive Data Protection Lifecycle

```text
Discovery ──► Classification ──► Policy Definition ──► Masking / Synthesis ──► Validation ──► Delivery ──► Audit & Deletion
```

1. **Discovery:** Automated scanning across relational databases, data lakes, object stores, and unstructured text files to locate personal and sensitive fields.
2. **Classification:** Tagging discovered fields with sensitivity classifications (PII, PHI, PCI, Financial, Confidential) and confidence scores.
3. **Policy Definition:** Aligning compliance regulations (GDPR, HIPAA, PCI DSS) to define transformation rules (masking, tokenization, redaction, synthesis).
4. **Transformation:** Executing static or dynamic obfuscation, format-preserving encryption, or AI-based synthetic data replacement.
5. **Validation:** Verifying that masked datasets preserve referential integrity, schemas, and analytical utility with zero unmasked PII leakage.
6. **Provisioning:** Delivering compliant sanitized data to developers, CI/CD pipelines, QA staging databases, and AI researchers.
7. **Audit & Monitoring:** Logging transformations, maintaining lineage in metadata catalogs, and governing access control policies.

---

## 📊 Data Masking Architecture & Workflows

### 🛡️ Sensitive Data Masking Pipeline
```mermaid id="sdm-flow-1"
flowchart TD
    A[🗄️ Source Production Database] --> B[🔍 Sensitive Data Discovery]
    B --> C[🏷️ PII / PHI Classification]
    C --> D[📋 Masking Policy Definition]
    D --> E{⚙️ Masking Strategy}
    E -->|Static In-Place| F[🔒 Static Masking SDM]
    E -->|On-The-Fly Proxy| G[⚡ Dynamic Masking DDM]
    E -->|Reversible Token| H[🔑 Format-Preserving Tokenization]
    E -->|Generative Model| I[🤖 Synthetic Data Replacement]
    F --> J[📦 Compliant Non-Prod Dataset]
    G --> J
    H --> J
    I --> J
    J --> K[✅ Data Quality Validation]
    K --> L[🚀 Dev / QA / Analytics / AI Training]
```

### 🔍 Unstructured PII Detection & Redaction
```mermaid id="sdm-flow-2"
flowchart TD
    A[📄 Documents / Logs / Free Text] --> B[🔎 Presidio / NLP Ingestion]
    B --> C[🧠 NER Deep Learning Models]
    B --> D[📜 Regex & Checksum Rules]
    B --> E[🧩 Custom Context Recognizers]
    C --> F[🎯 Entity Identification & Scoring]
    D --> F
    E --> F
    F --> G{🛡️ Action}
    G -->|Remove| H[⬛ Blackout Redaction]
    G -->|Obfuscate| I[🎭 Masking e.g., ***-**-1234]
    G -->|Hash| J[🔐 Salted Cryptographic Hash]
    G -->|Tokenize| K[🔑 Vault-Backed Token]
    G -->|Replace| L[🎲 Faker Synthetic Injection]
    H --> M[📑 Sanitized Output File]
    I --> M
    J --> M
    K --> M
    L --> M
```

---

## 🛠️ Masking Techniques Reference

| Technique | Description | Reversible? | Best For |
| :--- | :--- | :---: | :--- |
| **Static Data Masking (SDM)** | Permanently replaces sensitive data in a copy of the database. | ❌ No | Creating development, staging, QA, and training datasets. |
| **Dynamic Data Masking (DDM)** | Alters data on-the-fly during query execution based on role permissions. | ⚡ Dynamic | Production read-only reporting, support portals, call centers. |
| **Tokenization (FPE)** | Substitutes sensitive fields with non-sensitive surrogate tokens preserving format. | ✅ Yes (with Key) | Credit card (PCI DSS), SSN, financial transaction processing. |
| **Synthetic Replacement** | Replaces real records with realistic fake data matching statistical properties. | ❌ No | Machine learning training, external vendor sharing, load testing. |
| **Generalization & Binning** | Replaces specific values with broader category ranges (e.g., age 34 $\rightarrow$ 30-40). | ❌ No | Privacy-preserving demographic analysis, research release. |
| **Differential Privacy (DP)** | Injects calibrated mathematical noise into query responses or aggregations. | ❌ No | Public census release, statistical dashboards, federated analytics. |
| **Pseudonymization** | Replaces identifiers with artificial aliases/keys stored separately. | ✅ Yes (with Key) | GDPR compliance where data re-linking is authorized. |

---

## 📈 Sensitive Data Masking Metrics & KPIs

* **PII Discovery Recall & Precision:** Percentage of sensitive elements correctly detected vs. false positives.
* **Masking Coverage:** Proportion of classified sensitive database columns with active masking rules applied ($100\%$ target).
* **Referential Integrity Score:** Verification that foreign keys, primary keys, and cross-table relations remain synchronized after masking.
* **Re-identification Risk Score:** Statistical probability that an adversary can single out an individual from an anonymized dataset ($k$-anonymity threshold).
* **Statistical Fidelity (Utility):** Correlation and distribution closeness between synthetic datasets and original production distributions.
* **Pipeline Execution Throughput:** Data processing velocity (e.g., records/second, TB/hour) during automated ETL masking jobs.

---

## 🤖 AI-Assisted Sensitive Data Protection

Modern data privacy platforms leverage Generative AI and Machine Learning for:
* **Context-Aware PII Detection:** Disambiguating ambiguous terms in conversational text using LLM zero-shot prompts.
* **Generative Tabular Synthesis:** Training Diffusion models, CTGANs, and VAEs to generate synthetic records mirroring relational distributions.
* **Automated Rule Synthesis:** Analyzing database catalogs and recommending appropriate masking algorithms per column datatype.
* **Privacy Budget Optimization:** Calculating optimal $\epsilon$ (epsilon) privacy budgets for differential privacy queries.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Sensitive-Data-Masking&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Sensitive-Data-Masking&type=date&legend=top-left)

---

## 🤝 How to Contribute

We welcome community contributions! To add a new platform or open-source tool:

1. Fork the repository.
2. Ensure the entry matches the existing category schema and formatting.
3. For SaaS entries, provide specific starting prices, accurate free tier limits, and verifiable company revenue/valuation metrics.
4. For Open-Source entries, include the official GitHub star badge linking to the `/stargazers` page.
5. Submit a Pull Request with a brief summary of the proposed changes.

[![Awesome](https://img.shields.io/badge/Awesome-Community-blueviolet?style=for-the-badge&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

---

## ⚖️ Disclaimer

* This repository is a **community-curated index** and does not constitute formal legal or compliance advice.
* Data masking, anonymization, and tokenization provide distinct security properties; assess each technique against applicable regulatory frameworks (**GDPR**, **HIPAA**, **PCI DSS**, **CCPA/CPRA**, **ISO 27701**).
* Automated PII detection can produce false negatives; always perform human validation and defense-in-depth risk assessments before releasing sensitive data outside secure boundaries.

---

<div align="center">

**Made with ❤️ for Privacy Engineers, Data Engineers, Security Architects, and DevSecOps Teams.**  
*Let's build a more privacy-preserving, automated, and secure data ecosystem.*

</div>
