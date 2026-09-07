# PXYAPPS 貔貅元量化项目体验站

[English](README.en.md) · [在线项目目录](https://pxy.xyz.hr/apps) · [生态架构](docs/ECOSYSTEM.md) · [接入规范](docs/APP_ONBOARDING.md)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Catalog](https://img.shields.io/badge/catalog-online-brightgreen.svg)](https://pxy.xyz.hr/apps)
[![Contact](https://img.shields.io/badge/QQ-4036157-5865f2.svg)](#联系与定制开发)

PXYAPPS 是貔貅元量化项目的公开介绍与在线体验目录。这里展示经过筛选、部署适配和二次开发的量化、投研、回测、订单流与 AI 交易项目；业务源码、账户数据、运行配置和服务器信息分别保存在对应项目与私有运维系统中。

> 项目目录可以公开浏览。需要用户身份、个人配置或计算资源的功能会先进入统一登录。每个入口的开放状态、体验范围和额度以在线页面显示为准。

## 项目矩阵

| 项目 | 主要能力 | 当前形态 | 入口 |
| --- | --- | --- | --- |
| DAA 智能 A 股 | A 股行情、选股、回测、估值与监控 | 在线体验 | [打开](https://pxy.xyz.hr/apps/daa/) |
| 股票投研 | A 股、美股、港股行情、财务、资讯、持仓、研报与 AI 研究 | 在线体验 | [打开](https://pxy.xyz.hr/apps/gupiaotouyan/) |
| 智能期货 | 国内期货多周期均线、趋势、行情状态与提示 | 在线体验 | [打开](https://pxy.xyz.hr/futures-app/) |
| 订单流 | Footprint、DOM、Tape、CVD、回放与受控交易工作流 | 开发预览 | [打开](https://pxy.xyz.hr/apps/orderflow/) |
| 预测市场量化终端 | 预测市场行情、模拟做市、模拟成交与模型统计 | 只读 PAPER 体验 | [打开](https://pxy.xyz.hr/apps/plmk/) |
| AI 交易 | NOFX 策略、模型配置和测试网络交易工作流 | Testnet 在线体验 | [打开](https://pxy.xyz.hr/apps/nofx/) |
| 氛围交易 | AI 多市场研究、策略分析、会话与券商连接工作台 | 在线体验 | [打开](https://pxy.xyz.hr/apps/pxyvt/) |
| PXYQA 因子挖掘 | 自然语言研究方向、因子假设、演化与量化验证 | 在线研究体验 | [打开](https://pxy.xyz.hr/apps/pxyqa/) |
| 独立回测 | MT5 式可视化回测、任务隔离、事件回放与结果分析 | 平台内功能 | [打开](https://pxy.xyz.hr/backtest) |

状态含义：

- **在线体验**：入口已接入统一平台，具体功能仍受登录、额度、行情和运行状态约束。
- **开发预览**：用于查看当前实现和确认需求，界面、数据与功能可能继续调整。
- **只读 PAPER**：展示模拟行情或策略状态，不接收访客交易凭据和真实订单。
- **平台内功能**：属于主平台工作区，不作为独立体验应用重复部署。

## 近期扩展

2026 年 9 月项目目录完成了一轮扩展：

- 增加 NOFX「AI 交易」和 Vibe-Trading「氛围交易」体验。
- 增加 PXYQA 因子挖掘工作区，并接入 RD-Agent、Qlib 和 PXYDATA 研究链路。
- 将回测计算拆成独立任务服务，平台保留统一创建、进度和结果界面。
- 订单流继续作为独立体验与研发项目，同时将通用 Footprint/CVD 能力接入生产 K 线规划。
- DAA、股票投研、智能期货继续复用统一登录和数据服务，项目之间保持独立发布与回滚。

## 项目关系

```mermaid
flowchart TB
    U["统一登录与项目目录"]
    U --> DAA["DAA 智能 A 股"]
    U --> RES["股票投研"]
    U --> FUT["智能期货"]
    U --> OF["订单流"]
    U --> PM["预测市场"]
    U --> NOFX["AI 交易"]
    U --> VT["氛围交易"]
    U --> QA["PXYQA 因子挖掘"]
    U --> BTUI["独立回测界面"]

    DATA["PXYDATA<br/>标准化数据与研究快照"] --> DAA
    DATA --> RES
    DATA --> QA
    DATA --> BT["PXYBACKTEST<br/>隔离回测执行"]
    RD["RD-Agent<br/>研究工作流"] --> QA
    QLIB["Qlib<br/>因子与模型验证"] --> QA
    QA --> BT
    BTUI --> BT
```

这张图描述产品职责，不代表项目共享同一个进程或数据库。应用按仓库、运行实例、用户数据和发布版本隔离；公共目录不保存内部地址、密钥或生产配置。详细边界见[生态架构说明](docs/ECOSYSTEM.md)。

## 重点项目

### DAA 智能 A 股

[立即体验](https://pxy.xyz.hr/apps/daa/) · [项目仓库](https://github.com/Q4036157/DAA)

![DAA 智能 A 股市场看板](assets/daa-dashboard.png)

覆盖市场看板、自选股、条件选股、回测、个股与行业分析、估值研究、涨停梯队和监控中心。在线实例用于体验；每日额度和当前可用能力以页面提示为准。

### 订单流

[打开预览](https://pxy.xyz.hr/apps/orderflow/) · [公开仓库](https://github.com/Q4036157/PXYORDERFLOW)

订单流项目提供价格梯子、Footprint、CVD、Tape、盘口同步、历史回放和下单交互研究。独立应用承担体验、回放与研发；生产图表按可插拔图层方式复用通用能力，账户、订单、风控和交易状态仍由主交易系统统一管理。

### AI 交易与多市场工作台

- [AI 交易](https://pxy.xyz.hr/apps/nofx/) 基于 NOFX 上游项目持续跟踪，在线体验限定测试网络和隔离的用户配置。
- [氛围交易](https://pxy.xyz.hr/apps/pxyvt/) 基于 Vibe-Trading 扩展，是面向多市场研究、策略分析和券商连接的 AI 工作台；会话、任务和个人模型配置按用户隔离。

### PXYQA 因子挖掘

[进入研究工作区](https://pxy.xyz.hr/apps/pxyqa/)

PXYQA 将研究方向、因子假设、实验演化、Qlib 验证和独立回测组织成可追踪流程。研究任务和结果按用户隔离；实验结果用于研究和软件功能验证，不代表未来收益。

## 开源项目与独立部署

部分体验基于公开上游项目进行独立部署或二次开发：

- DAA：[TickFlow Stock Panel](https://github.com/shy3130/tickflow-stock-panel)
- 股票投研：[Vibe-Research](https://github.com/simonlin1212/Vibe-Research)
- AI 交易：[NOFX](https://github.com/NoFxAiOS/nofx)
- 氛围交易：[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- 研究工作流：[RD-Agent](https://github.com/microsoft/RD-Agent)
- 量化研究运行时：[Qlib](https://github.com/microsoft/qlib)

PXYAPPS、PIXIUYUAN 与第三方上游项目不存在官方隶属或授权运营关系。上游名称、商标、源码和素材归各自权利人所有，并继续适用各自许可证和服务条款。详见 [NOTICE](NOTICE)。

## 联系与定制开发

可提供量化策略、数据治理、回测、交易所与券商接口、MT4/MT5、监控报表、AI 研究工作流、开源项目改造及独立部署：

- QQ：`4036157`
- 邮箱：`4036157@qq.com`
- 模型 API 中转：[zmx.xyz.hr](https://zmx.xyz.hr)

描述需求时建议附上目标市场、数据范围、核心流程、预期交付形式和预算区间。开发阶段可按约定提供账号范围内的[共享预览](docs/DEVELOPMENT_PREVIEWS.md)。

## 仓库内容

- [`catalog/apps.json`](catalog/apps.json)：机器可读的公开项目目录
- [`docs/ECOSYSTEM.md`](docs/ECOSYSTEM.md)：项目关系、职责和状态边界
- [`docs/APP_ONBOARDING.md`](docs/APP_ONBOARDING.md)：在线体验项目接入检查表
- [`docs/FRONTEND_DESIGN_SYSTEM.md`](docs/FRONTEND_DESIGN_SYSTEM.md)：公共界面设计规范
- [`templates/app-profile.yaml`](templates/app-profile.yaml)：新增项目资料模板
- [`DISCLAIMER.md`](DISCLAIMER.md)：使用与风险声明

## 风险与许可证

本站用于软件体验、技术研究和开发能力展示，不构成投资建议、收益承诺、代客交易或资金托管。行情、指标、AI 输出和回测结果可能存在延迟或误差，历史表现不能保证未来结果。完整说明见 [DISCLAIMER.md](DISCLAIMER.md)。

本仓库原创目录、文档和展示材料采用 [Apache License 2.0](LICENSE)。第三方项目及素材不因本仓库许可证而改变其原有许可条件。
