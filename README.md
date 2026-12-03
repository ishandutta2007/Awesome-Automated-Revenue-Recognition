# Awesome-Automated-Revenue-Recognition

# Awesome Automated Revenue Recognition [![Awesome](https://awesome.re)](https://awesome.re)

Top Automated Revenue Recognition (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source automated revenue recognition (ASC 606 / IFRS 15) software, open-source ERP & deferred revenue accounting suites (ERPNext / Odoo / BigCapital / Akaunting alternatives), usage-based billing & metering engines (Lago / Kill Bill / Flexprice alternatives), double-entry financial ledger engines (Formance / TigerBeetle / Blnk), contract & document parsing tools, and commercial SaaS revenue recognition platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Open-Source ERP & Accounting Suites with Deferred Revenue & Accrual Schedules](#open-source-erp--accounting-suites-with-deferred-revenue--accrual-schedules)
  - [Subscription, Usage-Based Metering & Billing Engines (Chargebee / Zuora Alternatives)](#subscription-usage-based-metering--billing-engines-chargebee--zuora-alternatives)
  - [Programmable Double-Entry Financial Ledgers & Sub-Ledger Engines (Leapfin Alternatives)](#programmable-double-entry-financial-ledgers--sub-ledger-engines-leapfin-alternatives)
  - [Plain-Text Accounting, Amortization & Automated Accrual Tools](#plain-text-accounting-amortization--automated-accrual-tools)
  - [Contract Parsing, AI Document Extraction & Billing-to-GL Data Pipelines](#contract-parsing-ai-document-extraction--billing-to-gl-data-pipelines)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Open-Source ERP & Accounting Suites with Deferred Revenue & Accrual Schedules

* [ERPNext Accounting](https://erpnext.com) - Comprehensive open-source ERP featuring built-in Deferred Revenue and Deferred Expense accounting, automated monthly/daily revenue recognition schedules, subscription management, and general ledger journal entries. ([Source Code](https://github.com))
* [Odoo Accounting (Community & OCA Revenue Recognition Modules)](https://odoo.com) - Modular open-source ERP and accounting suite backed by the Odoo Community Association (`account_cutoff_accrual_subscription`, `account_cutoff_prepaid`) for automating deferred revenue cutoffs and accrual schedules. ([Source Code](https://github.com))
* [BigCapital](https://bigcapital.ly) - Modern open-source core accounting and financial reporting application designed with real-time double-entry ledgers, automated accrual tracking, and financial statements. ([Source Code](https://github.com))
* [Akaunting](https://akaunting.com) - Free, open-source online accounting software supporting recurring invoicing, unearned revenue tracking, and extensible double-entry reporting modules. ([Source Code](https://github.com))
* [iDempiere](https://idempiere.org) - Mature open-source Java ERP platform featuring configurable revenue recognition rules, performance obligation schedules, and multi-currency accounting. ([Source Code](https://github.com))
* [Dolibarr ERP & CRM](https://dolibarr.org) - All-in-one open-source ERP/CRM suite with recurring contract billing, invoicing, and double-entry accounting exports. ([Source Code](https://github.com))

### Subscription, Usage-Based Metering & Billing Engines (Chargebee / Zuora Alternatives)

* [Lago](https://getlago.com) - Open-source metering and usage-based billing API (open-source Stripe Billing / Chargebee alternative) capturing real-time consumption events, prepaid credits, and subscription lifecycle states for downstream RevRec. ([Source Code](https://github.com))
* [Kill Bill](https://killbill.io) - Enterprise-grade open-source subscription billing and payments platform tracking subscription phases, entitlements, prorations, credits, and financial analytics. ([Source Code](https://github.com))
* [Flexprice](https://flexprice.io) - Open-source usage-based billing and metering infrastructure for AI and SaaS companies tracking credit burn, tiered pricing, and earned vs. unearned balances. ([Source Code](https://github.com))
* [OpenMeter](https://openmeter.io) - Open-source cloud metering and usage collection engine built on ClickHouse and Kafka for high-throughput event-driven revenue accounting. ([Source Code](https://github.com))

### Programmable Double-Entry Financial Ledgers & Sub-Ledger Engines (Leapfin Alternatives)

* [Formance Ledger (Numary)](https://formance.com) - Open-source programmable financial ledger and sub-ledger orchestration platform ideal for tracking deferred-to-recognized revenue state transitions at scale. ([Source Code](https://github.com))
* [Blnk](https://blnkfinance.com) - Open-source financial ledger engine written in Go for building high-precision sub-ledgers, escrow/unearned balances, and automated accounting postings. ([Source Code](https://github.com))
* [TigerBeetle](https://tigerbeetle.com) - Mission-critical, high-throughput distributed financial accounting database engineered for extreme safety and auditability in high-volume transaction clearing. ([Source Code](https://github.com))
* [Medici](https://github.com) - High-performance open-source double-entry accounting ledger library for Node.js and MongoDB supporting custom journal entries and balance queries.

### Plain-Text Accounting, Amortization & Automated Accrual Tools

* [Beancount & Fava](https://github.io) - Open-source double-entry plain-text accounting system featuring plugins (`amortize`, `forecast`) for automatically spreading multi-month SaaS subscriptions across monthly revenue periods. ([Source Code](https://github.com))
* [hledger](https://hledger.org) - Cross-platform plain-text accounting software supporting periodic/forecasted journal rules for clean accrual and deferred revenue reporting. ([Source Code](https://github.com))
* [GnuCash](https://gnucash.org) - Mature open-source double-entry accounting software supporting scheduled recurring accrual journal entries and GAAP-style income/balance reporting. ([Source Code](https://github.com))

### Contract Parsing, AI Document Extraction & Billing-to-GL Data Pipelines

* [Docling (IBM Research)](https://github.com) - Open-source document parsing toolkit converting complex PDF customer contracts, order forms, and SOWs into structured JSON/Markdown to identify ASC 606 performance obligations.
* [dbt-core (Data Build Tool)](https://getdbt.com) - Industry-standard open-source SQL transformation framework widely used by data and finance teams to build auditable ARR, waterfall, and revenue recognition models on data warehouses. ([Source Code](https://github.com))
* [Airbyte](https://airbyte.com) - Leading open-source ELT data integration platform syncing Stripe, Chargebee, Salesforce, and NetSuite billing data into warehouses for automated RevRec sub-ledgers. ([Source Code](https://github.com))
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform with native Stripe, PostgreSQL, ERPNext, Odoo, and AI Agent nodes for automating month-end revenue journal syncs. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Stripe Revenue Recognition](https://stripe.com) - Automated accrual accounting and ASC 606 / IFRS 15 compliance engine built into Stripe that transforms transactions, subscriptions, refunds, and disputes into audit-ready waterfall reports.
* [Zuora Revenue (formerly RevPro)](https://zuora.com) - Enterprise automated revenue recognition platform handling complex multi-element arrangements, Standalone Selling Price (SSP) allocations, and ASC 606 / IFRS 15 compliance.
* [RightRev](https://rightrev.com) - Automated revenue recognition software built natively on Salesforce and cloud architectures to handle high-volume contracts, consumption billing, and contract modifications.
* [NetSuite Advanced Revenue Management (ARM)](https://netsuite.com) - Enterprise ERP module automating revenue forecasting, allocation, recognition schedules, and compliance with ASC 606 and IFRS 15 standards.
* [Chargebee RevRec](https://chargebee.com) - Automated revenue recognition platform built for subscription and hybrid B2B SaaS businesses syncing CRM, billing, and ERP systems.
* [Maxio (formerly Chargify & SaaSOptics)](https://maxio.com) - B2B SaaS financial operations platform combining subscription/usage billing with automated GAAP/ASC 606 revenue recognition and SaaS metrics.
* [SOFTRAX](https://softrax.com) - Enterprise revenue management and billing software automating complex multi-element revenue recognition, SSP allocations, and lease/contract accounting.
* [Sage Intacct Dynamic Allocations & Revenue Management](https://sage.com) - Cloud financial management platform automating ASC 606/IFRS 15 revenue schedules, unbilled/deferred revenue tracking, and continuous close.
* [Tabs](https://tabs.inc) - AI-powered revenue automation platform that ingests commercial contracts, automates billing schedules, and generates compliant ASC 606 revenue recognition entries.
* [Leapfin](https://leapfin.com) - Finance data platform and automated revenue sub-ledger transforming raw payment, billing, and order events into auditable journal entries at massive scale.
* [Rillet](https://rillet.com) - AI-native general ledger and ERP built for SaaS businesses with built-in automated ASC 606 revenue recognition synced directly to Stripe and Salesforce.
