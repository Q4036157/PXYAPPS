# PXYAPPS Quant Project Demo Hub

[中文](README.md) · [Live catalog](https://pxy.xyz.hr/apps) · [Ecosystem](docs/ECOSYSTEM.md) · [Onboarding guide](docs/APP_ONBOARDING.md)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Catalog](https://img.shields.io/badge/catalog-online-brightgreen.svg)](https://pxy.xyz.hr/apps)

PXYAPPS is the public catalog for PIXIUYUAN quantitative projects. It presents selected and adapted applications for trading research, backtesting, order flow, market analysis, and AI-assisted workflows. Business source code, account data, runtime configuration, and infrastructure records remain in their respective projects and private operations systems.

> The catalog is publicly browsable. Features that require identity, personal configuration, or compute resources enter through the unified sign-in flow. Current availability, scope, and quotas are shown by the live platform.

## Project matrix

| Project | Main capabilities | Current form | Entry |
| --- | --- | --- | --- |
| DAA A-Share | Market data, screening, backtesting, valuation, and monitoring | Live demo | [Open](https://pxy.xyz.hr/apps/daa/) |
| Stock Research | China, U.S., and Hong Kong research, financials, news, portfolios, and AI | Live demo | [Open](https://pxy.xyz.hr/apps/gupiaotouyan/) |
| Futures | Multi-timeframe moving averages, trend state, and market alerts | Live demo | [Open](https://pxy.xyz.hr/futures-app/) |
| Order Flow | Footprint, DOM, Tape, CVD, replay, and controlled execution workflows | Development preview | [Open](https://pxy.xyz.hr/apps/orderflow/) |
| Prediction Markets | Market data, paper market-making, simulated fills, and model statistics | Read-only PAPER demo | [Open](https://pxy.xyz.hr/apps/plmk/) |
| AI Trading | AI strategy, model configuration, and testnet trading workflow | Testnet demo | [Open](https://pxy.xyz.hr/apps/nofx/) |
| Vibe Trading | AI-assisted multi-market research, strategy analysis, sessions, and broker connections | Live demo | [Open](https://pxy.xyz.hr/apps/pxyvt/) |
| PXYQA Factor Research | Natural-language research directions, factor evolution, and validation | Live research demo | [Open](https://pxy.xyz.hr/apps/pxyqa/) |
| Independent Backtesting | MT5-style visual replay, isolated jobs, and result analysis | Platform feature | [Open](https://pxy.xyz.hr/backtest) |

Status labels distinguish a checked live entry from a development preview, a read-only PAPER environment, and a native platform feature. They do not imply uninterrupted availability or unrestricted execution access.

## Recent expansion

The September 2026 catalog update adds AI Trading, Vibe Trading, PXYQA factor research, and an isolated backtest service. PXYQA connects research planning with factor validation, PXYDATA snapshots, and reproducible backtests. Order-flow work remains available as an independent preview and research project while reusable Footprint/CVD layers are prepared for the production chart workspace.

## Architecture at a glance

```mermaid
flowchart TB
    U["Unified sign-in and project catalog"]
    U --> APPS["DAA / Research / Futures / Order Flow / Prediction Markets"]
    U --> AI["AI Trading / Vibe Trading / PXYQA"]
    U --> UI["Backtest workspace"]
    DATA["PXYDATA<br/>versioned data and research snapshots"] --> APPS
    DATA --> QA["PXYQA"]
    RW["Research Workflow"] --> QA
    FV["Factor Validation"] --> QA
    QA --> BT["PXYBACKTEST<br/>isolated execution"]
    UI --> BT
```

The diagram describes product responsibilities, not a shared process or database. Applications use separate repositories, runtimes, user data, and release versions. See the [ecosystem guide](docs/ECOSYSTEM.md) for the complete boundary model.

## Selected projects

### DAA A-Share

[Try it](https://pxy.xyz.hr/apps/daa/)

![DAA A-share market dashboard](assets/daa-dashboard.png)

DAA covers dashboards, watchlists, screening, backtesting, stock and sector analysis, valuation research, limit-up ladders, and monitoring. Current quotas and available capabilities are displayed by the live application.

### Order Flow

[Open preview](https://pxy.xyz.hr/apps/orderflow/)

The order-flow project covers price ladders, Footprint, CVD, Tape, order-book synchronization, historical replay, and execution interaction research. The standalone app is used for previews and R&D; production accounts, orders, risk, and execution state remain under the main trading platform.

### AI trading and factor research

- [AI Trading](https://pxy.xyz.hr/apps/nofx/) provides AI strategy, model configuration, and testnet trading workflows with isolated user configuration.
- [Vibe Trading](https://pxy.xyz.hr/apps/pxyvt/) is an AI-assisted workspace for multi-market research, strategy analysis, and broker connections, with user-scoped sessions, jobs, and model configuration.
- [PXYQA](https://pxy.xyz.hr/apps/pxyqa/) organizes research directions, factor hypotheses, quantitative validation, and isolated backtests into a traceable workflow.

## Independent deployment and customization

PIXIUYUAN handles product requirements, deployment adaptation, account and data isolation, platform integration, runtime monitoring, and ongoing maintenance. Public pages focus on product capabilities and omit implementation sources, internal repositories, infrastructure configuration, and deployment details. Third-party components remain governed by their respective licenses and service terms; dependency records are maintained in the private operations system.

## Custom development

Services include quantitative strategy engineering, data pipelines, backtesting, exchange and broker integrations, MT4/MT5, monitoring, reporting, AI research workflows, open-source adaptation, and independent deployment.

- QQ: `4036157`
- Email: `4036157@qq.com`
- Model API relay: [zmx.xyz.hr](https://zmx.xyz.hr)

Account-scoped [development previews](docs/DEVELOPMENT_PREVIEWS.en.md) can be provided when agreed for a project.

## Repository contents

- [`catalog/apps.json`](catalog/apps.json): machine-readable public catalog
- [`docs/ECOSYSTEM.md`](docs/ECOSYSTEM.md): project relationships and status boundaries
- [`docs/APP_ONBOARDING.md`](docs/APP_ONBOARDING.md): onboarding checklist
- [`templates/app-profile.yaml`](templates/app-profile.yaml): public project profile template
- [`DISCLAIMER.md`](DISCLAIMER.md): usage and risk notice

## Risk and license

The demos are for software evaluation, technical research, and engineering demonstrations. They do not constitute investment advice, return guarantees, managed trading, or custody. Market data, indicators, AI output, and backtests may be delayed or inaccurate; historical results do not guarantee future performance. See [DISCLAIMER.md](DISCLAIMER.md).

Original catalog content and documentation are licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their original terms.
