![Awesome Global Payroll Engine](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Global Payroll Engine

## 🚀 Top Global Payroll Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Embedded Payroll APIs, Multi-Country Calculation Engines & Self-Hosted Payroll Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Payroll Engines**. These tools provide the calculation, tax logic, and processing layer that payroll products and platforms embed—turning raw employee and wage data into compliant gross-to-net results, payslips, and filing artifacts without building country-specific tax engines from scratch.

**Examples** include Deel Payroll Engine, Check, Zeal, Salsa, Rippling Payroll, Papaya Global, CloudPay, Gusto Embedded, ADP, Remote, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the framework layer**, led by **Payroll Engine**—an MIT-licensed framework where payroll logic is not hardcoded but defined in configurable regulation layers that stack (base → country → industry → company) and can be overridden per tenant [citation:3][citation:9]. **PayE** provides a Go-based multi-country PAYE calculator with recursive tax brackets and minimum wage protection [citation:10]. **MultiCountryPayroll** is a production-ready Elixir/Phoenix simulation with realistic tax rules for 10+ countries and full MFA [citation:4]. The gap versus SaaS is **managed filing, remittance, and compliance liability**—Check, Salsa, and Zeal provide embedded payroll APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source frameworks calculate payroll but leave filing to you.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The core global payroll software market is valued at approximately **$13.0B–$13.8B** (2025) and is projected to reach **$28B–$29.6B** by the early 2030s (~8.8%–9.0% CAGR), with the broader HR & compliance ecosystem exceeding **$23B–$25B**. The sector exhibits a **hybrid structure**: **moderately consolidated at the enterprise top tier** (where top vendors like ADP, Workday, and SAP capture over half of core market share) yet **highly fragmented across the mid-market, SMEs, and country-specific local compliance layers**, leaving room for modern cloud-native and embedded API challengers.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[ADP](https://www.adp.com/)** | Global payroll infrastructure (GlobalView in 40+ countries, Celergo in 140+ countries; Workforce Now). Best for enterprises wanting a proven global payroll network. | Quote-based (custom per headcount, frequency, and tier; no public list price) | Promotional **3-month free trial** on RUN Powered by ADP (no permanent free tier) | ~$120B–$125B market cap ($21.95B FY26 revenue) |
| **[Deel Payroll Engine](https://www.deel.com/)** | Native payroll engine in 53 countries with instant gross-to-net calculations and real-time payroll. Best for unified global payroll, EOR, and contractor management. | **$29/employee/month** (Global Payroll) + $1,000 one-time entity setup; EOR from $599/employee/mo; Contractor from $49/mo | **Free forever HRIS** for up to **200 employees** (no time-bound free trial for paid payroll/EOR) | $17.3B valuation (~$1.4B–$1.5B ARR) |
| **[Rippling Payroll](https://www.rippling.com/)** | Global payroll across 185+ countries and 50+ currencies with automated tax filing, 100% accuracy guarantee, and unlimited off-cycle runs. Best for unified HR, IT, and payroll. | **$8/employee/month** (billed annually; $10 monthly) + ~$40/mo base fee; Global EOR from $499/mo | No free trial or free tier (live customized demos only) | $16.8B valuation ($1B+ ARR) |
| **[Gusto Embedded](https://gusto.com/)** | Embedded payroll API for platforms wanting to add US-centric payroll, tax filing, and compliance without building the engine. | Core Gusto Simple from **$35/mo base + PEPM**; Contractor-only **$0/mo base** (per-payment fees); Embedded is custom partner pricing | Free account setup; **no free trial** on core payroll (modular add-ons like Time & Attendance Plus offer limited trials) | $9.3B valuation ($1B+ TTM revenue) |
| **[Papaya Global](https://www.papayaglobal.com/)** | Global payroll and EOR platform covering 180+ countries with standardized G2N reports and AI-powered compliance. Best for flat-fee EOR with contractual termination guarantees. | **$29/employee/month** (Payroll Plus); Contractor/Workforce OS from **$20–$25/mo**; EOR from **$499–$599+/mo** | No free trial or free tier (enterprise demo/onboarding required) | $3.7B valuation ($100M+ revenue) |
| **[Remote](https://remote.com/)** | Global payroll for owned entities and EOR across 90+ countries with no setup/onboarding fees and predictable FX. Best for transparent, low-entry global payroll. | **$19/employee/month** (Global Payroll); Contractor Mgmt from **$29/mo**; EOR from **$599/mo** (annual) | Free baseline platform/admin features with $0 monthly base fee; no time-bound free trial for paid EOR/payroll | $3B valuation ($300M+ ARR) |
| **[CloudPay](https://www.cloudpay.com/)** | Global payroll and payments across 140+ countries via CloudPay Navigator with continuous payroll and AI exception management. Best for multinationals. | Quote-based (custom per headcount, country count, and payment volume) | No free trial or free tier (custom enterprise demo/consultation) | $500M–$1B+ est. valuation (~$132.5M+ est. ARR) |
| **[Check](https://www.checkhq.com/)** | Embedded payroll API with MCP Server (301 tools) for AI agents, payroll preview/approval workflows, and simulation endpoints. Best for developers building payroll products. | **$39/mo base + $5 PEPM** (publicly reported developer tier; custom enterprise volume pricing) | **Free forever tier** for up to **10 employees** + free developer sandbox account | $725M valuation (~$31M–$42M est. ARR) |
| **[Salsa](https://salsa.dev/)** | Embedded payroll API with Standard Webhooks (78 documented events) and transparent payroll run calculation across all 50 US states and Canada. | Custom partner pricing (platform access fee + volume-based per-payee fee) | No public free trial or free tier (sales/engineering onboarding required for sandbox access) | $30M total funding (Series A; valuation undisclosed) |
| **[Zeal](https://www.zeal.com/)** | Embedded payroll API for staffing, gig marketplaces, and vertical SaaS supporting Android, iOS, and web. Best for mobile-friendly embedded payroll. | Custom quote / **partner revenue-share** or usage-based transaction fees | Free developer sandbox/API access; no free production tier for live payroll | $27.6M total funding (Series B; ~$6M–$7M est. ARR) |

## 🛠️ Open-Source GitHub Projects

- **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** [![GitHub stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  **100% open-source HRMS and payroll solution** built on the Frappe Framework (Python/JavaScript)—includes salary structures, tax slabs, employee benefits, expense claims, automated salary slips, and extension packages for country-specific statutory compliance. **Best for**: organizations wanting a full-featured, self-hosted open-source HR and payroll suite.

- **[Horilla (`horilla-opensource/horilla`)](https://github.com/horilla-opensource/horilla)** [![GitHub stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  **Open-source HR and payroll software** built with Python (Django) and HTMX—features attendance tracking, leave management, recruitment, and a built-in payroll engine that calculates deductions and allowances from live attendance. **Best for**: small-to-medium organizations seeking a user-friendly self-hosted HR + payroll system.

- **[Payroll Engine (`Payroll-Engine/PayrollEngine`)](https://github.com/Payroll-Engine/PayrollEngine)** [![GitHub stars](https://img.shields.io/github/stars/Payroll-Engine/PayrollEngine?style=social&color=white)](https://github.com/Payroll-Engine/PayrollEngine/stargazers)  
  **MIT-licensed framework for building multi-country, multi-industry payroll applications**—the most complete open-source artifact for **global payroll engine** functionality [citation:3][citation:9]. **Core idea**: **payroll logic is not hardcoded**—business rules are defined in configurable **regulation layers** that stack (base → country → industry → company) and can be overridden per tenant [citation:3]. **Regulation layers** define what to calculate—cases, wage types, collectors, reports, and lookups [citation:3]. **Cases** capture all wage-relevant data as time-stamped events with validity periods—enabling **continuous payroll** (run at any time, not just month-end) with unlimited cancel/undo and automatic retrospective calculations [citation:3]. **Payrun** processes case data through wage types and collectors, producing payslips, reports, and data exports [citation:3]. **Key features**: multiple payruns per period, company divisions, forecasts, instant payrun preview without side effects, **no-code Case actions** for data-entry control, **low-code C# scripting** for custom business rules in an isolated sandboxed runtime [citation:3]. **Multi-tenant** with regulation sharing between companies [citation:3]. **Best for**: software companies, payroll service providers, and enterprises wanting to build custom multi-country payroll applications on an MIT-licensed engine—accepting that **regulation content must be authored per country** and that the engine **does not file returns or remit payments** [citation:1][citation:3].

- **[PayE (`gilbert-amo/PayE`)](https://github.com/gilbert-amo/PayE)** [![GitHub stars](https://img.shields.io/github/stars/gilbert-amo/PayE?style=social&color=white)](https://github.com/gilbert-amo/PayE/stargazers)  
  **Open-source Go-based payroll and pension management system**—multi-country support with configurable tax brackets [citation:10]. **Recursive PAYE tax calculation**: tax is calculated as a percentage of chargeable income and subtracted from basic salary recursively until salary reaches zero [citation:10]. **Automatic minimum wage protection**: minimum wage is automatically taxed at 0% before any other calculations [citation:10]. **Dynamic pension tier management**: add, remove, and update pension tiers at runtime [citation:10]. **Flexible salary calculation**: supports basic salary and piece-rate work; configurable salary splitting between basic salary and allowances [citation:10]. **Detailed payroll reporting** with step-by-step tax calculation breakdown [citation:10]. **Best for**: developers building payroll features needing a multi-country calculation engine with progressive tax brackets and minimum wage protection—accepting that it is a calculation library, not a full payroll platform.

- **[MultiCountryPayroll (`DarkShadow99875/multi-country-payroll`)](https://github.com/DarkShadow99875/multi-country-payroll)** [![GitHub stars](https://img.shields.io/github/stars/DarkShadow99875/multi-country-payroll?style=social&color=white)](https://github.com/DarkShadow99875/multi-country-payroll/stargazers)  
  **Enterprise-grade international payroll management system** built with **Elixir + Phoenix + LiveView**—a production-ready simulation showcasing advanced features for global HR and payroll operations [citation:4]. **Multi-country payroll engine**: realistic tax and contribution calculations for **10+ countries** [citation:4]. **Enterprise features**: multi-factor authentication (Microsoft Authenticator TOTP + Email OTP with method selection), background jobs (Oban) for asynchronous payroll processing, audit logging, role-based access control, analytics dashboard [citation:4]. **Employee self-service portal**: employees can view and update personal information [citation:4]. **PDF payslip generation** with ChromicPDF [citation:4]. **Tech stack**: Elixir 1.18, Phoenix 1.7, LiveView, Ecto, PostgreSQL/SQLite, Tailwind CSS [citation:4]. **Best for**: teams wanting a complete, production-ready reference implementation of a multi-country payroll system—accepting that it is a **simulation** with realistic tax rules, not a live filing platform.

- **[DOBHRAP Business Suite (`olamidebello/DOBHRAP`)](https://github.com/olamidebello/DOBHRAP)** [![GitHub stars](https://img.shields.io/github/stars/olamidebello/DOBHRAP?style=social&color=white)](https://github.com/olamidebello/DOBHRAP/stargazers)  
  **Self-hosted accounting operations, people records, tax estimates, and provider-backed financial workflows**—Python 3.11+, SQLite, responsive web GUI, Ansible, systemd, nginx [citation:7]. **Payroll**: **Check payroll creation**, tax/net-pay preview, provider result review, separate release approval, and provider status refresh [citation:7]. **Critical design**: **"No local estimate is passed off as live payroll withholding"**—employer, worker, workplace, tax, and funding onboarding happen in Check [citation:7]. **Workflow**: onboard in Check → create draft in Payroll Processing → submit for approval (different administrator reviews exact payload) → worker creates provider payroll and obtains calculated preview → separate release request → another administrator approves → worker checks provider preview timestamp and sends approval [citation:7]. **Idempotency**: Check POST requests carry stable idempotency keys; network ambiguity leaves a job `uncertain`—the worker will not automatically retry financial mutations [citation:7]. **Security**: credentials in Vault, not Git or GUI fields; Ansible generates encryption key once and never rotates automatically [citation:7]. **Best for**: teams wanting a self-hosted business suite that integrates with Check for live payroll—accepting that **live operation requires provider credentials, onboarding, permissions, and sandbox acceptance testing** [citation:7].

### Additional Strong Open-Source Options

- **Payroll Engine Regulation Examples** — The Payroll Engine repository includes **DerivedPayroll** and **ExtendedPayroll** examples demonstrating regulation inheritance and layered calculation [citation:3][citation:9]. **Best for**: developers learning how to author regulation layers for custom countries.
- **PayE Package Structure** — PayE provides a clean Go package structure (`types`, `payroll`, `pension`) for integrating its calculation engine into custom applications [citation:10]. **Best for**: Go developers wanting to embed PAYE calculation in their own payroll products.

**Frameworks for building custom systems**: For **building a multi-country payroll application with configurable regulation layers**, **Payroll Engine** provides an MIT-licensed framework with continuous payroll, no-code Case actions, and C# scripting—accepting that regulation content must be authored per country [citation:3]. For **a Go-based PAYE calculation engine with recursive tax brackets**, **PayE** provides multi-country support with minimum wage protection [citation:10]. For **a production-ready reference implementation of a multi-country payroll system**, **MultiCountryPayroll** provides a complete Elixir/Phoenix simulation with 10+ countries and full MFA [citation:4]. For **a self-hosted business suite with Check payroll integration**, **DOBHRAP** demonstrates provider-backed payroll with approval workflows and idempotency [citation:7]. **No open-source project provides managed statutory filing and remittance**—Check, Salsa, and Zeal provide embedded APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source engines calculate payroll but leave filing to you [citation:1].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Global-Payroll-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Global-Payroll-Engine&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Global Payroll Engine**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new entries via Pull Requests
- 📢 **Sharing** it with your network

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Calculation engines vs. embedded payroll APIs are distinct**: **Payroll Engine**, **PayE**, and **MultiCountryPayroll** **calculate** payroll and generate payslips—but **do not file returns with tax authorities or remit payments** [citation:1][citation:3][citation:10]. **Check**, **Salsa**, and **Zeal** are **embedded payroll APIs**—the provider handles tax filing and money movement on your behalf [citation:1][citation:2][citation:6]. Open-source gives you the engine; commercial APIs give you the compliance liability.
- **Payroll Engine requires regulation authoring**: The framework provides the engine and regulation-layer architecture—**you must author the country-specific regulation content** (cases, wage types, collectors, reports) for each jurisdiction you operate in [citation:3]. It is a framework for building payroll applications, not a turnkey global payroll product.
- **MultiCountryPayroll is a simulation**: It showcases realistic tax and contribution calculations for 10+ countries with enterprise features—but it is a **production-ready simulation**, not a live filing platform [citation:4]. Do not adopt it as a replacement for a commercial payroll provider.
- **DOBHRAP does not pass off local estimates as live payroll withholding**: Its payroll workflow delegates to **Check** for live calculation, tax, and net-pay preview—employer, worker, workplace, tax, and funding onboarding must happen in Check [citation:7]. Live operation requires provider credentials and sandbox acceptance testing.
- **Check's MCP Server is Early Access Beta**: APIs, tools, and behavior may change without notice—available to select partners [citation:13]. The hosted server runs code mode; local installs serve dynamic mode. **301 tools** wrap the Check Payroll API.
- **Salsa's webhook secret rotation requires contacting support**: The secret is returned as `signatureSecret` in the Create Webhook Endpoint response—to rotate it, contact Salsa support [citation:2]. Handlers fail closed: with the variable unset they return 500 instead of accepting anything.
- **PayE's recursive tax calculation is specific to PAYE systems**: It implements progressive subtraction where threshold amounts are progressively subtracted from basic salary—suited to jurisdictions using PAYE-style tax brackets [citation:10]. Verify applicability to your target countries before adopting.

---

**Made for payroll engineers, platform architects, and developers evaluating global payroll calculation and embedded payroll infrastructure.**  
Let's be honest about the gap between open-source payroll engines and commercial embedded payroll APIs.
