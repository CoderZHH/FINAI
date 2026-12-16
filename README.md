<p align="center">
  <img src="./assets/readme/hero.gif" width="100%" alt="FinAI — 多模型 AI 加密永续合约模拟交易与评测实验台，支持 5 秒双循环调度、5 家大模型与自动/人工审阅闭环">
</p>

<p align="center">
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16-111111?style=flat-square" alt="Next.js 16"></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square" alt="React 19"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-14%2B-3B5BDB?style=flat-square" alt="PostgreSQL 14+"></a>
  <a href="https://www.langchain.com/"><img src="https://img.shields.io/badge/LangChain-Zod%20Structured%20Output-4263EB?style=flat-square" alt="LangChain Structured Output"></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Worker-Node.js-16A34A?style=flat-square" alt="Node.js Worker"></a>
</p>

<p align="center">
  <a href="#产品实景">产品实景</a> ·
  <a href="#核心机制">核心机制</a> ·
  <a href="#决策与执行闭环">决策闭环</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#本地快速启动">本地启动</a> ·
  <a href="#部署说明">部署说明</a>
</p>

---

**FinAI** 是一套面向「多模型交易实验」的 AI 永续合约模拟交易系统。它不只生成行情观点，而是把 **Binance 实时行情与衍生品数据、动态提示词模板、多模型结构化决策、永续合约风控账本与 BTC Buy & Hold 基准曲线** 串成一条可观测、可人工介入的完整闭环。

> 静态矢量头图源文件保留在 [`assets/readme/hero.svg`](./assets/readme/hero.svg)（可直接编辑并由 [`hero-motion.json`](./assets/readme/hero-motion.json) 重导动图）。

---

## 产品实景

### 实时多模型交易大盘

> 同屏对比多款大模型与 `BTC Benchmark` 权益曲线，联动右侧持仓概览、成交记录、HITL 策略确认与完整 Prompt / 思维链审计流。

<p align="center">
  <img src="./finai-zhh/docs/PICTURE/大盘.png" width="100%" alt="FinAI 实时交易大盘：多模型权益曲线对比 BTC Benchmark、顶部行情 Ticker 与右侧持仓和模型对话流">
</p>

### 关键实验台界面

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/首页.png" width="100%" alt="FinAI 官网首页：展示 5 步交易闭环与系统能力">
      <br><sub><b>产品首页</b> · 闭环叙事与只读访客入口</sub>
    </td>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/模型管理.png" width="100%" alt="FinAI 模型管理页：多模型运行状态、调度周期与审核模式卡片">
      <br><sub><b>模型管理</b> · 多模型运行状态与自动/人工审阅切换</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/模型配置.png" width="100%" alt="FinAI 模型配置弹窗：接入 DeepSeek、OpenAI、Anthropic、Gemini、xAI 及交易对保证金模式">
      <br><sub><b>模型与交易对配置</b> · 5 家厂商接入与全/逐仓设置</sub>
    </td>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/提示词配置.png" width="100%" alt="FinAI 提示词配置面板：System 与 User 提示词编辑及动态占位符一键插入">
      <br><sub><b>提示词模板工程</b> · <code>{token}</code> 动态变量自动解析与注入</sub>
    </td>
  </tr>
</table>

<details>
<summary>查看更多界面截图（选币器 / 提示词管理 / 首页动效版）</summary>
<br>
<table>
  <tr>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/添加选币.png" width="100%" alt="Binance Top 200 USDT 交易对选择器，按 24 小时交易额排序支持搜索多选">
      <br><sub><b>交易对选择器</b> · Binance 24h 成交额排序与风险限额校验</sub>
    </td>
    <td width="50%" align="center">
      <img src="./finai-zhh/docs/PICTURE/提示词管理.png" width="100%" alt="提示词模板管理列表，支持新建、复制与绑定多模型">
      <br><sub><b>提示词管理</b> · 多模板版本管理与模型绑定</sub>
    </td>
  </tr>
</table>
<p align="center">
  <img src="./finai-zhh/docs/PICTURE/首页2.png" width="100%" alt="FinAI 首页动效版展示界面">
  <br><sub><b>首页动效版</b></sub>
</p>
</details>

---

## 核心机制

- **四层结构化决策约束**：通过 System Prompt 约束 → Zod Schema → LangChain `StructuredOutputParser` → 容错 JSON 解析与字段归一化确保输出可执行；同步抽取 DeepSeek 等模型的 `reasoning_content` 思维链留痕，兼顾稳定性与可审计性。
- **高保真永续合约账本**：完整核算开平仓、全仓/逐仓保证金（IMR/MMR）、Taker 手续费、8 小时资金费、强平清算、保险基金与 ADL 自动减仓，并自动初始化 `BTC Benchmark` 对照账户，避免无爆仓惩罚的失真纸面交易。
- **可控人机协同（HITL）**：按模型独立开关 `human_review_required`，待审决策挂起并支持人工修改 JSON 后批准/驳回；通过 `decision_source` 区分纯 AI 自动与人工审批记录，并内置「飞行中暂停保护」。
- **动态提示词与多模型工厂**：统一封装 DeepSeek、OpenAI Compatible、Anthropic、Gemini、xAI 5 家供应商；提示词支持 `{market_state_text}`、`{position_state_text}`、`{allowed_symbols}` 等动态占位符，零改代码横向对比不同模型。
- **多租户隔离与只读访客**：基于 `owner_user_id` 隔离各用户配置、账户与权益时序；提供 `guest` 只读镜像模式（中间件与服务端双层封锁写接口），零 API 成本体验实盘演示。

---

## 决策与执行闭环

<p align="center">
  <img src="./assets/readme/runtime-loop.svg" width="100%" alt="FinAI 6 步自治交易闭环：市场同步、动态提示词装填、多模型结构化决策、审阅开关与暂停保护、自动或人工审阅分流、永续合约仿真执行与清算、实时大盘与 BTC 基准对照">
</p>

后台 Worker 通过 PostgreSQL 会话级咨询锁（`pg_try_advisory_lock`）保护两个独立的 5 秒周期循环：

- **Market Loop（5s）**：同步 Binance 1m/4h K 线、技术指标（EMA / MACD / RSI / ATR）、资金费与风险限额，逐笔执行盯市估值、止盈止损检查、8 小时资金费结算、强平与 ADL 清算，并追加权益时间序列。
- **Dispatch Loop（5s）**：筛选到达运行周期且启用自动运行的模型，通过内存 `runningModels` 防重入并发调用 LLM；若用户在慢推理途中暂停模型，回查状态后自动丢弃过期决策。

---

## 系统架构

<p align="center">
  <img src="./assets/readme/architecture.svg" width="100%" alt="FinAI Web 与 Worker 解耦架构图：Next.js 16 前端大盘与 API、PostgreSQL 单一事实源数据库、独立 Node.js Worker 调度层连接 Binance 行情与 5 家大模型">
</p>

- **前端不直连外部服务**：浏览器仅请求同源 `/api/...`，所有行情拉取与大模型调用由服务端统一代理，避免跨域复杂度与密钥暴露。
- **零 Redis 收敛设计**：Web 与 Worker 共享单一 PostgreSQL（支持 Neon 等托管实例），用数据库咨询锁替代外部调度锁，降低部署与运维复杂度。

### 技术栈

| 层级 | 核心组件 |
| :--- | :--- |
| **前端** | Next.js 16 (App Router)、React 19、Tailwind CSS v4、ECharts 6、SWR |
| **后端与调度** | Next.js Route Handlers、独立 Node.js Worker、SSE 日志流、`technicalindicators` |
| **AI 与结构化输出** | LangChain (`deepseek` / `openai` / `anthropic` / `google-genai` / `xai`)、Zod |
| **数据与部署** | PostgreSQL (`pg`)、Vercel / Railway / 单机 Ubuntu + Nginx + PM2 |

---

## 本地快速启动

### 1. 安装依赖

```bash
cd finai-zhh
npm install
```

### 2. 配置环境变量

在 `finai-zhh/.env.local` 中配置至少以下变量（该文件已在 `.gitignore` 中排除，切勿提交到仓库）：

```env
POSTGRES_URL=postgresql://user:password@host:5432/finai
POSTGRES_SSL=true

BINANCE_API_BASE=https://data-api.binance.vision
BINANCE_FAPI_BASE=https://fapi.binance.com

NEXT_PUBLIC_BASE_URL=http://localhost:3000
INTERNAL_API_BASE_URL=http://localhost:3000

AUTO_RUNNER_TICK_MS=5000
MARKET_LOOP_INTERVAL_MS=5000
AUTO_RUNNER_DISABLED=false
```

如需调用带鉴权的 Binance 接口，可额外配置 `BINANCE_API_KEY` 与 `BINANCE_API_SECRET`。

### 3. 启动 Web 与 Worker

在两个终端中分别运行：

```bash
# 终端 1：初始化本地表结构并启动 Next.js Web（端口 3000）
npm run dev

# 终端 2：启动后台行情同步与多模型调度 Worker
npm run worker
```

> **重要提示**：`npm run dev` 默认会先执行 `scripts/reset-db.js` 重建当前所连数据库的表结构。**请勿将本地 `.env.local` 直接指向生产数据库**；如仅需初始化空库，可使用 `npm run db:init-empty`。

---

## 部署说明

- **推荐拆分部署（Serverless + 常驻进程）**：Web 部署至 Vercel（或单机 ECS），Worker 独立常驻运行于 Railway / ECS，数据库使用 Neon 或托管 PostgreSQL。
- **单机全栈部署**：已验证 Ubuntu + Nginx（反代至 `3000` 端口）+ PM2（分别托管 `finai-web` 与 `finai-worker`）+ PostgreSQL 方案。

---

## 仓库结构

```text
FINAI/
├── assets/readme/            # README 主视觉动图、静态 SVG 源文件与架构图
├── finai-zhh/
│   ├── app/                  # Next.js 页面与同源 API Route Handlers
│   ├── components/           # 大盘图表、模型/提示词管理与审批流前端组件
│   ├── lib/                  # 多模型 LLM 工厂、行情同步、仿真执行与强平/ADL 引擎
│   ├── prompts/              # 系统与用户提示词模板
│   ├── public/               # 静态图标资源
│   ├── scripts/              # 数据库初始化与独立 Worker 启动脚本
│   └── docs/PICTURE/         # 产品界面真实截图
└── README.md
```
