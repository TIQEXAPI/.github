<div align="center">

# TIQEX

### Global Market Data, Rebuilt for Modern Developers  
### 面向现代开发者重构的全球市场数据平台

<p>
  One API for real-time quotes, historical candles, and live market streams across crypto, equities, forex, futures, indices, commodities, and financial news.
</p>
<p>
  通过一套统一接口，接入加密货币、美股、A 股、港股、外汇、期货、指数、大宗商品与财经新闻，覆盖实时行情、历史 K 线与实时推送。
</p>

[![Website](https://img.shields.io/badge/Website-tiqex.io-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tiqex.io)
[![Developers](https://img.shields.io/badge/Developers-Docs-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white)](https://tiqex.io/developers)
[![Market API](https://img.shields.io/badge/Market-API-0f766e?style=for-the-badge&logo=icloud&logoColor=white)](https://tiqex.io/developers)

**[Get API Key](https://tiqex.io)** · **[Developer Docs](https://tiqex.io/developers)** · **[GitHub Org](https://github.com/TIQEX)**

</div>

---

## Why TIQEX  
## 为什么选择 TIQEX

TIQEX is designed for teams that want market data infrastructure without fragmented vendors, inconsistent schemas, or legacy integration friction.  
TIQEX 面向希望快速接入市场数据的团队，减少多供应商割裂、字段不统一和老旧接口带来的接入成本。

- **Unified access / 统一接入**: one key, one base URL, multiple markets  
- **Low-latency streaming / 低延迟推送**: WebSocket for live ticks and market updates  
- **Production-ready / 面向生产**: stable auth, rate-limit semantics, scalable delivery  
- **Developer-first / 开发者优先**: clear docs, runnable examples, SDK support  

---

## Quick Start  
## 快速开始

### REST API

```bash
curl "https://api.tiqex.io/api/v1/market/crypto/quote?symbols=BTCUSDT" \
  -H "X-API-Key: YOUR_API_KEY"
```

```json
{
  "succ": true,
  "data": {}
}
```

### WebSocket Stream

```text
wss://api.tiqex.io/api/v1/market/stream
```

```json
{
  "action": "subscribe",
  "market": "crypto",
  "symbols": ["BTCUSDT", "ETHUSDT"]
}
```

Use REST for snapshots, candles, metadata, and news. Use WebSocket for low-latency live feeds.  
REST 适合快照、K 线、元数据与新闻查询，WebSocket 适合低延迟实时行情流。

---

## Market Coverage  
## 覆盖市场

| Market | REST | WebSocket | Notes |
|------|:----:|:---------:|------|
| Crypto | ✓ | ✓ | Spot and futures-related data |
| US Equities | ✓ | ✓ | US stocks |
| China A-shares | ✓ | ✓ | CN market data |
| Hong Kong Equities | ✓ | ✓ | HK market data |
| Forex | ✓ | ✓ | FX quotes and candles |
| Metals | ✓ | ✓ | Precious metals |
| Energy | ✓ | ✓ | Energy contracts |
| Agriculture | ✓ | ✓ | Agricultural markets |
| Commodities | ✓ | ✓ | Broad commodity coverage |
| Indices | ✓ | ✓ | Global indices |
| Financial News | ✓ | — | Categories, list, detail, recommendations |

---

## Built for Shipping  
## 为真正上线而设计

### Consistent API Surface  
### 统一接口体验

Standardized authentication, predictable endpoint structure, and consistent response handling across products.  
统一鉴权方式、清晰的路径结构和稳定的响应格式，降低多市场接入复杂度。

### Real-Time by Default  
### 默认面向实时场景

Millisecond-level streaming helps power terminals, dashboards, alerting systems, and execution workflows.  
毫秒级实时推送可用于交易终端、行情看板、告警系统与策略执行链路。

### Flexible for Different Teams  
### 适配不同团队形态

From solo builders to trading infrastructure teams, TIQEX supports lightweight integration and scalable deployment paths.  
无论是个人开发者还是专业量化与基础设施团队，都可以基于 TIQEX 快速落地。

---

## Official Resources  
## 官方资源

| Resource | Link | Description |
|------|------|------|
| Website | [tiqex.io](https://tiqex.io) | Product, console, and account access |
| Developers | [tiqex.io/developers](https://tiqex.io/developers) | API documentation and onboarding |
| Free-TIQEX-api | [GitHub Repo](https://github.com/TIQEX/Free-TIQEX-api) | Guides, examples, and reference docs |

---

## SDKs  
## 开发语言支持

**JavaScript** · **Python** · **Go** · **Java** · **PHP**

Use the stack your team already prefers.  
使用你熟悉的技术栈完成接入。

---

<div align="center">

### Build on TIQEX  
### 在 TIQEX 之上构建你的产品

Market data infrastructure for trading, analytics, dashboards, and financial applications.  
为交易、分析、可视化和金融应用提供稳定的数据基础设施。

**[Start with Docs](https://tiqex.io/developers)** · **[Create API Key](https://tiqex.io)**

</div>
