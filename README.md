# Awesome-Global-Payroll-Engine

## Top Global Payroll Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Embedded Payroll APIs, Multi-Country Calculation Engines & Self-Hosted Payroll Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Payroll Engines**. These tools provide the calculation, tax logic, and processing layer that payroll products and platforms embed—turning raw employee and wage data into compliant gross-to-net results, payslips, and filing artifacts without building country-specific tax engines from scratch.

**Examples** include Deel Payroll Engine, Check, Zeal, Salsa, Rippling Payroll, Papaya Global, CloudPay, Gusto Embedded, ADP, Remote, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the framework layer**, led by **Payroll Engine**—an MIT-licensed framework where payroll logic is not hardcoded but defined in configurable regulation layers that stack (base → country → industry → company) and can be overridden per tenant [citation:3][citation:9]. **PayE** provides a Go-based multi-country PAYE calculator with recursive tax brackets and minimum wage protection [citation:10]. **MultiCountryPayroll** is a production-ready Elixir/Phoenix simulation with realistic tax rules for 10+ countries and full MFA [citation:4]. The gap versus SaaS is **managed filing, remittance, and compliance liability**—Check, Salsa, and Zeal provide embedded payroll APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source frameworks calculate payroll but leave filing to you.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Check](https://www.checkhq.com/)**  
  **Embedded payroll API with MCP Server for AI agents**—**$39/mo base + $5 PEPM**; **free tier: 10 employees forever** (core payroll + tax calc) [citation:1]. **MCP Server**: 301 tools wrapping the Check Payroll API—manage companies, employees, contractors, payrolls, tax configuration, and embedded components [citation:13]. **Critical capabilities**: payroll preview and approval workflow, idempotent requests, separate release approval, provider status refresh [citation:7][citation:13]. **Sandbox**: simulation endpoints (`simulate_start_processing`, `simulate_complete_funding`, `simulate_fail_payment`) let you advance payrolls through processing states without real money movement [citation:13]. **Best for**: developers building payroll products who want an embedded API with AI-agent-accessible tools—accepting that live operation requires provider onboarding and sandbox acceptance testing [citation:7].

- **[Salsa](https://salsa.dev/)**  
  **Embedded payroll API**—creates webhook endpoints via REST API and delivers events signed with **Standard Webhooks** headers (`webhook-id`, `webhook-timestamp`, `webhook-signature`) [citation:2]. **78 documented events** split into LIFECYCLE and NOTIFICATION categories: `Employer.created`, `Worker.updated`, `PayrollRun.awaitingInput`, `Notification.workerPayday`, and more [citation:2]. **Payroll run flow**: create a payroll run from a worker list (`PayrollRunCalculateFromWorkerListInput`), receive worker payments with grossPay, netPay, taxDeductions, contributions, and payment records; then confirm the payroll run [citation:12]. **Best for**: developers wanting an embedded payroll API with webhook-driven event handling and transparent payroll run calculation—accepting that secret rotation requires contacting Salsa support [citation:2].

- **[Zeal](https://www.zeal.com/)**  
  **Embedded payroll API**—ranked #11 in a 2026 payroll API comparison with a score of 6.4/10; supports Android, iOS, and web platforms; **open** (free tier available) [citation:6]. **Best for**: developers wanting a mobile-friendly embedded payroll API with a free entry point—accepting that detailed pricing is available on request [citation:6].

- **[Deel Payroll Engine](https://www.deel.com/)**  
  **Native payroll engine in 53 countries**—delivers instant gross-to-net calculations and real-time payroll; in-country partners (ICPs) used only where the engine is not yet localized. **Pricing**: **$29 per employee per month** for Deel Payroll: Global, with a **one-time setup implementation fee of $1,000 per entity**. **Best for**: companies wanting a unified platform for global payroll, EOR, and contractor management—verifying country-specific payroll availability before committing.

- **[Rippling Payroll](https://www.rippling.com/)**  
  **Global payroll across 185+ countries and 50+ currencies**—payroll priced at **$8 per employee per month billed annually** ($10 monthly) as an add-on to the core HRIS platform. **Automated tax calculation and filing** globally, with a **100% accuracy guarantee** and indemnification against penalties caused by Rippling errors. **Unlimited off-cycle runs** at no cost for bonuses, corrections, and adjustments. **Best for**: companies wanting payroll, HR, and IT in one unified system with broad country coverage and native tax filing.

- **[Papaya Global](https://www.papayaglobal.com/)**  
  **Global payroll and EOR platform** covering **180+ countries**—**Payroll Plus at $29 per employee per month** includes fully managed global payroll, standardized G2N reports, automated statutory payments, and in-country experts. **EOR** priced as a **flat fee per employee** (not percentage of salary) with a **contractual termination guarantee across 22 countries**. **Best for**: companies wanting flat-fee EOR pricing with contractual termination guarantees and AI-powered compliance tooling.

- **[CloudPay](https://www.cloudpay.com/)**  
  **Global payroll and payments across 140+ countries**—**CloudPay Navigator** is a single global dashboard replacing spreadsheets, emails, tickets, and third-party tools. **Continuous payroll**: operates payroll as a continuous process rather than disconnected tasks—AI validates data, tracks execution, and reports issues. **Best for**: multinational organisations wanting a real-time global payroll control centre with AI-driven exception management.

- **[Gusto Embedded](https://gusto.com/)**  
  **Embedded payroll API**—Gusto's embedded payroll offering for platforms wanting to add payroll capabilities without building the engine. **Best for**: platforms wanting a proven payroll engine with tax filing and compliance handled by Gusto—accepting that Gusto's API surface and country coverage are US-centric.

- **[ADP](https://www.adp.com/)**  
  **Global payroll infrastructure**—ADP GlobalView Payroll covers 40+ countries for large multinationals; ADP Celergo covers 140+ countries. **ADP Workforce Now** ranked 7.4/10 in a 2026 payroll API comparison [citation:6]. **Best for**: enterprises wanting a proven global payroll network with ADP-owned and managed partners—accepting quote-based pricing.

- **[Remote](https://remote.com/)**  
  **Global payroll starting at $19 per employee per month** for entities you own—gross-to-net computed locally, tax filings and statutory contributions remitted per country. **EOR starting at $599 per employee per month** for annual contracts across **90+ countries**. **Critical pricing advantage**: **no setup or onboarding fees**, no standard deposit, and the Remote Platform is included at no extra cost on every plan. **Best for**: teams wanting transparent, low-entry pricing with no setup fees and predictable FX.

## Open-Source GitHub Projects

- **[Payroll Engine](https://github.com/Payroll-Engine/PayrollEngine)**  
  **MIT-licensed framework for building multi-country, multi-industry payroll applications**—the most complete open-source artifact for **global payroll engine** functionality [citation:3][citation:9]. **Core idea**: **payroll logic is not hardcoded**—business rules are defined in configurable **regulation layers** that stack (base → country → industry → company) and can be overridden per tenant [citation:3]. **Regulation layers** define what to calculate—cases, wage types, collectors, reports, and lookups [citation:3]. **Cases** capture all wage-relevant data as time-stamped events with validity periods—enabling **continuous payroll** (run at any time, not just month-end) with unlimited cancel/undo and automatic retrospective calculations [citation:3]. **Payrun** processes case data through wage types and collectors, producing payslips, reports, and data exports [citation:3]. **Key features**: multiple payruns per period, company divisions, forecasts, instant payrun preview without side effects, **no-code Case actions** for data-entry control, **low-code C# scripting** for custom business rules in an isolated sandboxed runtime [citation:3]. **Multi-tenant** with regulation sharing between companies [citation:3]. **Best for**: software companies, payroll service providers, and enterprises wanting to build custom multi-country payroll applications on an MIT-licensed engine—accepting that **regulation content must be authored per country** and that the engine **does not file returns or remit payments** [citation:1][citation:3].

- **[PayE](https://github.com/gilbert-amo/PayE)**  
  **Open-source Go-based payroll and pension management system**—multi-country support with configurable tax brackets [citation:10]. **Recursive PAYE tax calculation**: tax is calculated as a percentage of chargeable income and subtracted from basic salary recursively until salary reaches zero [citation:10]. **Automatic minimum wage protection**: minimum wage is automatically taxed at 0% before any other calculations [citation:10]. **Dynamic pension tier management**: add, remove, and update pension tiers at runtime [citation:10]. **Flexible salary calculation**: supports basic salary and piece-rate work; configurable salary splitting between basic salary and allowances [citation:10]. **Detailed payroll reporting** with step-by-step tax calculation breakdown [citation:10]. **Best for**: developers building payroll features needing a multi-country calculation engine with progressive tax brackets and minimum wage protection—accepting that it is a calculation library, not a full payroll platform.

- **[MultiCountryPayroll](https://github.com/DarkShadow99875/multi-country-payroll)**  
  **Enterprise-grade international payroll management system** built with **Elixir + Phoenix + LiveView**—a production-ready simulation showcasing advanced features for global HR and payroll operations [citation:4]. **Multi-country payroll engine**: realistic tax and contribution calculations for **10+ countries** [citation:4]. **Enterprise features**: multi-factor authentication (Microsoft Authenticator TOTP + Email OTP with method selection), background jobs (Oban) for asynchronous payroll processing, audit logging, role-based access control, analytics dashboard [citation:4]. **Employee self-service portal**: employees can view and update personal information [citation:4]. **PDF payslip generation** with ChromicPDF [citation:4]. **Tech stack**: Elixir 1.18, Phoenix 1.7, LiveView, Ecto, PostgreSQL/SQLite, Tailwind CSS [citation:4]. **Best for**: teams wanting a complete, production-ready reference implementation of a multi-country payroll system—accepting that it is a **simulation** with realistic tax rules, not a live filing platform.

- **[DOBHRAP Business Suite](https://github.com/olamidebello/DOBHRAP)**  
  **Self-hosted accounting operations, people records, tax estimates, and provider-backed financial workflows**—Python 3.11+, SQLite, responsive web GUI, Ansible, systemd, nginx [citation:7]. **Payroll**: **Check payroll creation**, tax/net-pay preview, provider result review, separate release approval, and provider status refresh [citation:7]. **Critical design**: **"No local estimate is passed off as live payroll withholding"**—employer, worker, workplace, tax, and funding onboarding happen in Check [citation:7]. **Workflow**: onboard in Check → create draft in Payroll Processing → submit for approval (different administrator reviews exact payload) → worker creates provider payroll and obtains calculated preview → separate release request → another administrator approves → worker checks provider preview timestamp and sends approval [citation:7]. **Idempotency**: Check POST requests carry stable idempotency keys; network ambiguity leaves a job `uncertain`—the worker will not automatically retry financial mutations [citation:7]. **Security**: credentials in Vault, not Git or GUI fields; Ansible generates encryption key once and never rotates automatically [citation:7]. **Best for**: teams wanting a self-hosted business suite that integrates with Check for live payroll—accepting that **live operation requires provider credentials, onboarding, permissions, and sandbox acceptance testing** [citation:7].

### Additional Strong Open-Source Options

- **Payroll Engine Regulation Examples** — The Payroll Engine repository includes **DerivedPayroll** and **ExtendedPayroll** examples demonstrating regulation inheritance and layered calculation [citation:3][citation:9]. **Best for**: developers learning how to author regulation layers for custom countries.
- **PayE Package Structure** — PayE provides a clean Go package structure (`types`, `payroll`, `pension`) for integrating its calculation engine into custom applications [citation:10]. **Best for**: Go developers wanting to embed PAYE calculation in their own payroll products.

**Frameworks for building custom systems**: For **building a multi-country payroll application with configurable regulation layers**, **Payroll Engine** provides an MIT-licensed framework with continuous payroll, no-code Case actions, and C# scripting—accepting that regulation content must be authored per country [citation:3]. For **a Go-based PAYE calculation engine with recursive tax brackets**, **PayE** provides multi-country support with minimum wage protection [citation:10]. For **a production-ready reference implementation of a multi-country payroll system**, **MultiCountryPayroll** provides a complete Elixir/Phoenix simulation with 10+ countries and full MFA [citation:4]. For **a self-hosted business suite with Check payroll integration**, **DOBHRAP** demonstrates provider-backed payroll with approval workflows and idempotency [citation:7]. **No open-source project provides managed statutory filing and remittance**—Check, Salsa, and Zeal provide embedded APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source engines calculate payroll but leave filing to you [citation:1].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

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
