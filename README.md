# Awesome-Sensitive-Data-Masking

## Top Sensitive Data Masking Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Static Data Masking, Dynamic Data Masking, Data Anonymization, PII Detection, Tokenization, De-identification & Synthetic Data Generation*

**Last updated: August 2026**



This repository tracks notable **SaaS/hosted and enterprise platforms** and **open-source projects** for **Sensitive Data Masking**. These tools discover, classify, mask, redact, anonymize, pseudonymize, tokenize or replace sensitive information while preserving sufficient data utility for software development, testing, analytics, AI and data sharing.



**Examples** include Delphix, K2view, Informatica Test Data Management, DataMasque, IRI FieldShield, Oracle Data Masking, IBM Optim, Perforce Delphix, Redgate Data Masker and Mage Data.



**Open-source emphasis**: This section is heavily expanded with open-source PII detection, anonymization, de-identification, synthetic-data generation, database transformation and privacy-engineering projects. While relatively few open-source products provide a complete enterprise Test Data Management platform equivalent to Delphix or Informatica TDM, a strong self-hosted solution can be assembled from open-source components.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites or GitHub repositories.



## Table of Contents



* [SaaS/Hosted Platforms](#saashosted-platforms)

* [Open-Source GitHub Projects](#open-source-github-projects)

* [Additional Strong Open-Source Options](#additional-strong-open-source-options)

* [Frameworks for Building Custom Sensitive Data Masking Systems](#frameworks-for-building-custom-sensitive-data-masking-systems)

* [How to Contribute](#how-to-contribute)

* [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Delphix](https://www.delphix.com/)** | Enterprise data platform for virtualization, test data management, masking, and automated dataset provisioning. | Starts at ~$45,000/year (or ~$3,750/month per continuous compliance engine tier on cloud marketplaces) | 30-day guided POC trial upon request (limited to 1 non-production engine and scoped pilot dataset) |
| **[Perforce Delphix](https://www.perforce.com/products/delphix)** | Enterprise Test Data Management and Continuous Compliance suite supporting automated masking and compliant data provisioning. | Starts at ~$45,000/year (capacity tier starting from ~1 TB managed data volume) | 30-day guided pilot/POC trial (scoped to 1 test environment and defined pilot data volume) |
| **[K2view Test Data Management](https://www.k2view.com/)** | Entity-based test data management platform supporting synthetic data generation and masking across distributed systems. | Starts at ~$1,000/year (base cloud connector tier) to ~$75,000/year for enterprise data product deployments | 30-day free trial on K2view Cloud / iPaaS (limited to 1 business entity and test sandbox) |
| **[Informatica Test Data Management](https://www.informatica.com/)** | Enterprise data platform supporting test data provisioning, subsetting, masking, and persistent de-identification across databases. | Starts at ~$10,980/month ($131,760/year for 120 IPU/month bundle on AWS Marketplace) | 30-day free trial on IDMC Cloud Data Integration/Quality (limited to cloud sandbox, up to 500 MB per processing job) |
| **[DataMasque](https://www.datamasque.com/)** | Database data masking platform focused on irreversibly protecting production data when creating dev/test environments. | Starts at $49/hour (or ~$2,000/month base instance license on AWS/Azure Marketplace) | 30-day free trial via AWS/Azure/Snowflake Marketplace (limited to 1,000 rows per table per masking run) |
| **[IRI FieldShield](https://www.iri.com/solutions/data-masking)** | High-performance structured data discovery, masking, pseudonymization, and encryption platform for databases and flat files. | Starts at $6,000 (first hostname perpetual license) or ~$3,500/year subscription | 14-day free evaluation license upon NDA request (includes IRI Workbench GUI; limited to test datasets) |
| **[IRI DarkShield](https://www.iri.com/products/darkshield)** | Sensitive data discovery and de-identification engine for unstructured files, documents, images, NoSQL, and semi-structured sources. | Starts at $6,000 (file/image source base license, scaling to $60,000) or ~$3,500/year subscription | 14-day free evaluation license upon NDA request (includes IRI Workbench GUI; limited to local test documents) |
| **[Oracle Data Masking and Subsetting](https://www.oracle.com/database/enterprise-edition/data-masking-and-subsetting/)** | Native Oracle Database Enterprise Edition pack for discovering sensitive data, irreversibly masking schemas, and subsetting databases. | $11,500 per Processor license or $230 per Named User Plus (NUP) license (plus 22% annual software support) | 30-day free trial on OCI ($300 cloud credits) + Always Free tier for Oracle Data Safe (includes data masking up to 1,000,000 operations/month free) |
| **[IBM Optim](https://www.ibm.com/products/optim)** | Enterprise data lifecycle and test data platform supporting privacy, masking, archiving, and test data management. | Starts at ~$1,850 per 100 PVU (Processor Value Units) / ~$18,500 base server deployment | 30-day guided POC trial upon request through IBM Passport Advantage / sales engagement (limited to 1 test database instance) |
| **[Redgate Data Masker](https://www.red-gate.com/)** | Database obfuscation and sanitization tool for SQL Server and Oracle to protect confidential information in test environments. | Starts at ~$1,795/year per database instance (or Redgate Test Data Manager capacity tier starting from ~1 TB) | 14-day free trial with full feature access (no credit card required; limited to 5 test instances/users) |
| **[Mage Data](https://www.magedata.ai/)** | Enterprise data privacy and test data platform for sensitive data discovery, static/dynamic masking, and synthetic data. | Starts at ~$30,000/year for base enterprise subscription tier | Free interactive online demo (up to 250 characters per test run) + 14-day guided sandbox trial upon request |
| **[Tonic.ai](https://www.tonic.ai/)** | Test data management, relational database masking, and synthetic data platform for engineering and analytics teams. | Starts at $29/month (Tonic Fabricate Plus tier with $25 monthly credits) or $500/month (Tonic Structural Cloud base tier) | Free forever plan with $5 monthly credits (Tonic Fabricate) / 14-day free trial for Tonic Structural Cloud (full sandbox access) |
| **[Gretel](https://gretel.ai/)** | Privacy engineering and synthetic data platform supporting PII transformation, differential privacy, and synthetic generation APIs. | Starts at $295/month (Team tier, includes pay-as-you-go at $2.20/credit) | Free forever plan ($0/month) with 15 monthly credits (up to 2 concurrent jobs, 1-hour max runtime per job) |
| **[Privitar](https://www.privitar.com/)** | Modern data provisioning and privacy engineering platform offering policy-based de-identification, tokenization, and access control. | Starts at ~$60,000/year for base enterprise deployment | 30-day guided POC trial upon request (limited to 1 test cluster and scoped data pipeline) |
| **[Protegrity](https://www.protegrity.com/)** | Enterprise data-centric security platform providing format-preserving tokenization, encryption, and anonymization. | Starts at ~$50,000/year (core gateway / server subscription tier) | Free Developer Edition (free containerized API toolkit for prototyping/local testing) / 30-day POC trial for Enterprise Edition |
| **[Immuta](https://www.immuta.com/)** | Data security and access governance platform supporting dynamic data masking, row-level filtering, and differential privacy. | Starts at ~$30,000/year (or consumption-based Immuta Units on AWS Marketplace starting at ~$2,500/month) | 14-day free trial via AWS Marketplace / Immuta cloud sandbox (limited to 5 data sources and 10 test users) |
| **[BigID](https://bigid.com/)** | Data discovery, classification, and privacy platform supporting identification and remediation of sensitive enterprise information. | Starts at ~$25,000/year for starter discovery and data protection modules | 14-day interactive test-drive trial / guided risk assessment upon request (limited to 5 connected sample data sources) |

## Open-Source GitHub Projects



### PII Detection, Redaction & Anonymization



* **[Presidio](https://github.com/data-privacy-stack/presidio)**

  Major open-source framework for detecting, redacting, masking and anonymizing PII across text, images and structured data. It supports NLP, regular expressions, custom recognizers and configurable anonymization pipelines. ([github.com](https://github.com/data-privacy-stack/presidio))



* **[Microsoft Presidio](https://github.com/microsoft/presidio)**

  Original Microsoft-hosted open-source implementation of Presidio, providing PII analysis and anonymization components for text, images and structured data.



* **[ARX Data Anonymization Tool](https://github.com/arx-deidentifier/arx)**

  Comprehensive open-source data anonymization platform supporting k-anonymity, l-diversity, t-closeness, differential privacy, suppression, generalization and re-identification risk analysis. ([github.com](https://github.com/arx-deidentifier/arx))



* **[PII SparkShield](https://github.com/rkniyer999/pii-sparkshield)**

  Open-source PySpark implementation demonstrating PII detection, masking, hashing, anonymization and synthetic data generation using Presidio and Faker. ([github.com](https://github.com/rkniyer999/pii-sparkshield))



* **[scrubadub](https://github.com/LeapBeyond/scrubadub)**

  Open-source Python library for detecting and removing personally identifiable information from text.



* **[pii-codex](https://github.com/search?q=PII+detection+anonymization+Python&type=repositories)**

  Community open-source projects and libraries for detecting, classifying and anonymizing PII.



* **[spaCy](https://github.com/explosion/spaCy)**

  Open-source NLP platform that can be trained or configured for custom sensitive-entity recognition.



* **[Hugging Face Transformers](https://github.com/huggingface/transformers)**

  Open-source NLP framework suitable for custom PII and sensitive-data detection models.



### Structured Data Anonymization & Privacy



* **[ARX](https://github.com/arx-deidentifier/arx)**

  One of the strongest open-source solutions for structured data anonymization and privacy-preserving data release, with privacy models and risk-analysis capabilities.



* **[Amnesia](https://github.com/AmnesiaProject/amnesia)**

  Open-source data anonymization platform focused on privacy-preserving publication of structured datasets.



* **[sdcMicro](https://github.com/sdcTools/sdcMicro)**

  Open-source statistical disclosure control toolkit for anonymization, risk analysis and privacy protection of microdata.



* **[OpenDP](https://github.com/opendp/opendp)**

  Open-source framework for building privacy-preserving data analysis systems using differential privacy.



* **[SmartNoise](https://github.com/opendp/smartnoise-sdk)**

  Open-source differential-privacy toolkit for privacy-preserving analytics and data transformation.



* **[Diffprivlib](https://github.com/IBM/differential-privacy-library)**

  IBM open-source Python library implementing differential privacy models and algorithms.



* **[Tumult Analytics](https://github.com/uscensusbureau/DAS_2020_DDHCA_Production_Code)**

  Open-source privacy-preserving and differential-privacy research ecosystem relevant to secure statistical data release.



### Synthetic Data Generation



* **[Synthetic Data Vault (SDV)](https://github.com/sdv-dev/SDV)**

  Major open-source synthetic-data ecosystem supporting generation of realistic single-table, relational and time-series datasets. ([sdv.dev](https://sdv.dev/))



* **[RDT](https://github.com/sdv-dev/RDT)**

  Open-source data transformation framework supporting reversible and privacy-aware transformations used within synthetic-data workflows.



* **[DeepEcho](https://github.com/sdv-dev/DeepEcho)**

  Open-source synthetic time-series data generation library.



* **[Faker](https://github.com/joke2k/faker)**

  Widely used open-source library for generating realistic fake names, addresses, phone numbers, identifiers and other test data.



* **[Mimesis](https://github.com/lk-geimfari/mimesis)**

  High-performance open-source library for generating realistic synthetic data across many categories and locales.



* **[Mockaroo-Style Open-Source Generators](https://github.com/search?q=open+source+synthetic+test+data+generator&type=repositories)**

  Community projects for generating fake and representative test datasets.



* **[ydata-synthetic](https://github.com/ydataai/ydata-synthetic)**

  Open-source synthetic-data generation library using machine-learning and generative models.



* **[SynthCity](https://github.com/vanderschaarlab/synthcity)**

  Open-source framework for synthetic-data generation and privacy evaluation using multiple statistical and machine-learning approaches.



* **[Mostly AI Synthetic Data Research Tools](https://github.com/search?q=synthetic+data+privacy+generation&type=repositories)**

  Community implementations for privacy-preserving synthetic data and generative modelling.



### Database-Level Masking & Transformation



* **[PostgreSQL Anonymizer](https://github.com/dalibo/postgresql_anonymizer)**

  Major open-source PostgreSQL extension for masking and anonymizing sensitive information using static, dynamic and anonymization-oriented techniques.



* **[PostgreSQL Data Masking Functions](https://github.com/search?q=PostgreSQL+data+masking+anonymization&type=repositories)**

  Community extensions, SQL functions and projects for anonymizing PostgreSQL datasets.



* **[Faker + SQL Test Data Projects](https://github.com/search?q=Faker+SQL+database+test+data&type=repositories)**

  Open-source database seeding and synthetic-data generation projects.



* **[DbMasker Projects](https://github.com/search?q=open+source+database+data+masking&type=repositories)**

  Community implementations of static database masking and anonymization workflows.



* **[dbt](https://github.com/dbt-labs/dbt-core)**

  Open-source data transformation framework that can implement repeatable SQL-based masking, pseudonymization and transformation pipelines.



* **[Apache Spark](https://github.com/apache/spark)**

  Large-scale distributed processing framework that can apply masking, hashing, tokenization and anonymization transformations to large datasets.



* **[PySpark](https://github.com/apache/spark)**

  Python interface for Apache Spark, commonly used to implement scalable data-masking pipelines.



### Data Quality & Transformation Frameworks



* **[Great Expectations](https://github.com/great-expectations/great_expectations)**

  Open-source data-quality framework useful for validating masked datasets and ensuring transformations preserve required schemas and data characteristics.



* **[Soda Core](https://github.com/sodadata/soda-core)**

  Open-source data-quality testing platform suitable for validating anonymized and masked datasets.



* **[Pandera](https://github.com/unionai-oss/pandera)**

  Open-source data validation framework for DataFrames and data pipelines.



* **[Apache Airflow](https://github.com/apache/airflow)**

  Open-source workflow orchestration platform for scheduling and managing repeatable masking and anonymization pipelines.



* **[Dagster](https://github.com/dagster-io/dagster)**

  Open-source data orchestration platform for building observable data transformation and privacy pipelines.



* **[Prefect](https://github.com/PrefectHQ/prefect)**

  Open-source workflow orchestration platform suitable for scheduled data-protection processes.



### Data Discovery & Sensitive Data Classification Components



* **[DataHub](https://github.com/datahub-project/datahub)**

  Open-source metadata platform that can provide data catalog and lineage infrastructure around sensitive-data classification workflows.



* **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)**

  Open-source metadata management platform supporting data discovery and governance integrations.



* **[Amundsen](https://github.com/amundsen-io/amundsen)**

  Open-source data discovery and metadata platform that can support sensitive-data inventory and governance workflows.



* **[Apache Atlas](https://github.com/apache/atlas)**

  Open-source data governance and metadata management framework useful for cataloging and classifying sensitive enterprise data.



### Security, Tokenization & Secret Protection Components



* **[HashiCorp Vault](https://github.com/hashicorp/vault)**

  Secret and key-management platform useful for protecting encryption keys and implementing controlled tokenization architectures.



* **[OpenBao](https://github.com/openbao/openbao)**

  Open-source secret-management platform and community-driven alternative suitable for privacy and key-management infrastructure.



* **[Vault Transit-Style Tokenization Projects](https://github.com/search?q=open+source+tokenization+vault&type=repositories)**

  Community projects for implementing tokenization and format-preserving protection workflows.



* **[OpenSSL](https://github.com/openssl/openssl)**

  Foundational open-source cryptographic library useful for encryption and secure transformation pipelines.



* **[Google Tink](https://github.com/tink-crypto/tink)**

  Open-source cryptographic library providing safer APIs for encryption and related protection operations.



## Additional Strong Open-Source Options



* **PII detection and redaction**: Presidio, scrubadub, spaCy and Hugging Face NLP models.

* **Structured anonymization**: ARX, Amnesia and sdcMicro.

* **Differential privacy**: OpenDP, SmartNoise and diffprivlib.

* **Synthetic data**: SDV, SynthCity, ydata-synthetic, Faker, Mimesis and DeepEcho.

* **Database masking**: PostgreSQL Anonymizer and SQL-based masking pipelines built with dbt.

* **Large-scale transformation**: Apache Spark and PySpark.

* **Workflow orchestration**: Apache Airflow, Dagster and Prefect.

* **Masked-data validation**: Great Expectations, Soda Core and Pandera.

* **Data discovery and metadata**: DataHub, OpenMetadata, Amundsen and Apache Atlas.

* **Key and secret management**: OpenBao, Vault-compatible systems and cryptographic libraries.

* **Custom AI-based detection**: spaCy, Transformers, Presidio custom recognizers and open-source NER models.



## Frameworks for Building Custom Sensitive Data Masking Systems



A practical open-source Sensitive Data Masking Platform can combine:



**Sensitive Data Discovery** → Presidio + spaCy + Custom NLP Models

**Structured Data Anonymization** → ARX / Amnesia / sdcMicro

**Database Masking** → PostgreSQL Anonymizer + SQL/dbt

**Synthetic Data Generation** → SDV + Faker + Mimesis

**Large-Scale Processing** → Apache Spark / PySpark

**Privacy Models** → OpenDP / diffprivlib

**Workflow Orchestration** → Airflow / Dagster / Prefect

**Metadata & Classification** → OpenMetadata / DataHub

**Data Quality Validation** → Great Expectations / Soda Core

**Secrets & Keys** → OpenBao / Vault-Compatible Infrastructure

**Monitoring & Analytics** → Grafana + PostgreSQL / ClickHouse



A particularly strong self-hosted stack could be:



**Presidio + PostgreSQL Anonymizer + ARX + SDV + Apache Spark + dbt + Airflow + OpenMetadata + Great Expectations + OpenBao**



This can provide a combination of:



* Automated PII discovery

* Sensitive-data classification

* Static database masking

* Dynamic masking architectures

* Text and document redaction

* Structured-data anonymization

* Synthetic test-data generation

* Privacy-risk analysis

* Large-scale transformation

* Repeatable masking pipelines

* Data-quality validation

* Metadata and lineage integration

* Auditability and workflow orchestration



## Sensitive Data Protection Lifecycle



`Data Discovery → Classification → Policy Definition → Masking Strategy → Transformation → Validation → Provisioning → Monitoring → Audit → Retention or Deletion`



A mature platform should maintain traceability between sensitive-data classification, masking rules, source datasets, transformed datasets, access policies and validation results.



## Sensitive Data Masking Workflow



```mermaid id="sdm8a1"

flowchart TD

    A[Source Database or Files] --> B[Data Discovery]

    B --> C[PII Classification]

    C --> D[Masking Policy]

    D --> E{Protection Method}

    E --> F[Static Masking]

    E --> G[Dynamic Masking]

    E --> H[Tokenization]

    E --> I[Synthetic Replacement]

    F --> J[Protected Dataset]

    G --> J

    H --> J

    I --> J

    J --> K[Data Quality Validation]

    K --> L[Development / Testing / Analytics]

```



## PII Detection and Redaction Workflow



```mermaid id="sdm8a2"

flowchart TD

    A[Structured or Unstructured Data] --> B[PII Detection]

    B --> C[NER Models]

    B --> D[Regex Rules]

    B --> E[Custom Recognizers]

    C --> F[Entity Classification]

    D --> F

    E --> F

    F --> G{Protection Action}

    G --> H[Redact]

    G --> I[Mask]

    G --> J[Hash]

    G --> K[Tokenize]

    G --> L[Replace with Synthetic Data]

    H --> M[Protected Output]

    I --> M

    J --> M

    K --> M

    L --> M

```



## Synthetic Data Workflow



```mermaid id="sdm8a3"

flowchart TD

    A[Original Dataset] --> B[Schema Analysis]

    B --> C[Relationship Detection]

    C --> D[Synthetic Data Model]

    D --> E[Train / Fit]

    E --> F[Generate Synthetic Records]

    F --> G[Privacy Evaluation]

    F --> H[Statistical Utility Evaluation]

    G --> I{Acceptable?}

    H --> I

    I -->|Yes| J[Provision Synthetic Dataset]

    I -->|No| D

```



## Sensitive Data Masking Techniques



A modern platform may support:



* Static data masking

* Dynamic data masking

* On-the-fly masking

* Redaction

* Suppression

* Hashing

* Salted hashing

* Tokenization

* Format-preserving transformation

* Encryption

* Pseudonymization

* Generalization

* Data shuffling

* Substitution

* Nulling

* Partial masking

* Synthetic replacement

* Differential privacy

* Aggregation

* Noise injection



Different techniques serve different purposes. Masking is not automatically equivalent to anonymization, and tokenization or encryption may allow controlled re-identification depending on the architecture.



## Sensitive Data Masking Data Model



A typical platform may include:



* Data Source

* Database and Schema

* Table and Column

* File and Document

* Dataset and Data Product

* Sensitive Data Category

* PII Entity Type

* Classification Rule

* Detection Confidence

* Masking Policy

* Transformation Rule

* Tokenization Key Reference

* Synthetic Data Model

* Privacy Model

* Data Subject Category

* Source-to-Target Mapping

* Job and Workflow

* Validation Rule

* Data Quality Result

* Audit Record

* Access Policy

* Retention Policy

* Lineage Record



## Sensitive Data Masking Analytics



Useful metrics include:



* Sensitive fields discovered

* PII detection confidence

* Masking coverage percentage

* Unmasked sensitive records detected

* Transformation success rate

* Data quality after masking

* Referential-integrity preservation

* Re-identification risk score

* Synthetic-data utility score

* Pipeline execution time

* Masking-policy violations

* Protected dataset usage

* Privacy incidents

* Audit completion status



## AI-Assisted Sensitive Data Protection



Potential capabilities include:



* Context-aware PII detection

* Custom entity recognition

* Sensitive document classification

* Automated masking-rule recommendations

* Schema-level sensitive-data discovery

* Privacy-risk scoring

* Detection of previously unknown sensitive fields

* Synthetic data model selection

* Data-quality anomaly detection

* Natural-language privacy policy interpretation



A typical architecture is:



`Enterprise Data → Metadata Discovery → NLP / PII Detection → Classification → Privacy Policy → Masking Pipeline → Validation → Protected Data`



AI-based classification should be validated carefully because false negatives can expose sensitive information and false positives can unnecessarily reduce data utility.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` following the existing format.

3. Include name, link, a 1–2 sentence description and whether the project is SaaS/hosted or open-source.

4. Clearly identify whether an open-source project is a complete masking platform or a component such as PII detection, anonymization, synthetic data, orchestration or validation.

5. Prefer actively maintained projects with clear licenses and documentation.

6. Submit a PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



* This is a **community-curated** list — not exhaustive and not an endorsement.

* Data masking, pseudonymization, anonymization, encryption and tokenization provide different security and privacy properties and should not be treated as interchangeable.

* Masked or anonymized data may still carry re-identification risks depending on the transformation method, auxiliary data and threat model.

* Automated PII detection can produce false positives and false negatives; sensitive-data protection requires validation and defense in depth.

* Synthetic data may unintentionally preserve sensitive statistical patterns or enable privacy attacks if models are poorly designed.

* Regulatory requirements vary by jurisdiction and may include GDPR, HIPAA, PCI DSS, GLBA, CCPA/CPRA and sector-specific rules.

* Self-hosted deployments require secure infrastructure, key management, access controls, logging, backups and regular security updates.

* Always independently assess privacy, security and compliance requirements before using masked or synthetic data outside controlled environments.



---



**Made for privacy engineers, data engineers, database administrators, security teams, compliance teams, software developers, AI teams and organizations building open data privacy infrastructure.**



Let's make sensitive-data protection more **open, automated, privacy-preserving, auditable and developer-friendly**.
