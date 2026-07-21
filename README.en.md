# PXYAPPS Quant Open-Source Demo Hub

[中文](README.md) | [Project catalog](https://pxy.xyz.hr/apps) | [DAA](https://pxy.xyz.hr/apps/daa/) | [Prediction markets](https://pxy.xyz.hr/apps/plmk/) | [Futures](https://pxy.xyz.hr/futures-app/) | [Stock research](https://pxy.xyz.hr/apps/gupiaotouyan/)

PXYAPPS hosts selected and adapted open-source quantitative trading applications. The live instances demonstrate deployment, data integration, secondary development, and custom engineering capabilities.

DAA, the prediction-market terminal, the futures moving-average dashboard, and the stock-research workspace are currently available. Registration is required before launching an application. Each account receives three free daily actions for cost-bearing DAA analysis and backtesting features.

Selected custom projects may also provide a shared preview to authorized clients. The developer and authorized clients view the same preview instance, which updates as saved changes are rebuilt or reloaded. It may restart or contain unfinished interfaces. A shared preview shows implementation progress and requirement alignment; it is not a final deliverable or production service. See the [development preview guide](docs/DEVELOPMENT_PREVIEWS.en.md) for the access, update, data, and delivery boundaries.

## DAA A-Share Terminal

![DAA A-share market dashboard](assets/daa-dashboard.png)

The current demo includes market dashboards, watchlists, screening, strategy backtesting, stock and sector analysis, valuation analysis, limit-up ladders, and monitoring tools.

The shared instance is intended for evaluation and may not retain user settings or task data permanently. Dedicated deployment, longer history, custom data integrations, and business-specific features are available as custom development services.

## Prediction Market Terminal

[Try it](https://pxy.xyz.hr/apps/plmk/) · [Browse the catalog](https://pxy.xyz.hr/apps)

The public instance shows prediction-market data, paper market-making status, simulated fills, and model statistics. It is fixed to read-only `PAPER` mode. Visitor credentials, bot controls, cancellations, configuration changes, and order actions are not exposed.

## Futures Moving Averages

[Try it](https://pxy.xyz.hr/futures-app/) · [Browse the catalog](https://pxy.xyz.hr/apps)

PXYFUTURES is a PIXIUYUAN-developed dashboard for multi-timeframe moving averages and trend state in Chinese futures markets. Platform login isolates each user's contract configuration. The public gateway blocks changes to server-wide market-data credentials.

## Stock Research

[Try it](https://pxy.xyz.hr/apps/gupiaotouyan/) · [Browse the catalog](https://pxy.xyz.hr/apps)

The stock-research workspace is an independent Vibe-Research deployment for China A-shares, U.S. stocks, and Hong Kong stocks. It includes market review, quotes, valuation, financials, news, portfolios, report management, and AI-assisted research. Platform login isolates each user's portfolio, reports, and research records.

## Custom Development

Quantitative trading software development covers strategies, screeners, backtesting, market and financial data pipelines, exchange or broker integrations, MT4/MT5, monitoring, alerts, reporting, AI analysis, and independent deployment of adapted open-source projects.

When agreed for a custom project, an account-scoped preview can be provided during development. Preview access is authorized per project rather than protected only by an unlisted URL. Scope, acceptance criteria, delivery, and maintenance remain governed by the separately agreed written terms.

- QQ: `4036157`
- Email: `4036157@qq.com`
- Model API relay: [zmx.xyz.hr](https://zmx.xyz.hr)

## Attribution and Independence

The DAA demo is an independent deployment and adaptation based on [TickFlow Stock Panel](https://github.com/shy3130/tickflow-stock-panel) and related TickFlow components. The prediction-market demo is independently deployed from related open-source components and a locally extended build. PXYAPPS and PIXIUYUAN are not affiliated with or operated by third-party upstream projects. Names and trademarks belong to their respective owners.

This repository contains only the public catalog, presentation assets, and documentation. It does not include business source code, private data services, infrastructure configuration, credentials, or user data. Third-party projects remain governed by their own licenses and attribution requirements.

## Risk Notice

The demos are provided for software evaluation, technical research, and engineering demonstrations only. They do not constitute investment advice, return guarantees, managed trading, or custody of funds. Historical data and backtests do not guarantee future results.

See [DISCLAIMER.md](DISCLAIMER.md) for the complete notice.

## License

Original catalog content, documentation, and presentation material in this repository are licensed under the [Apache License 2.0](LICENSE). Third-party projects retain their original license terms.
