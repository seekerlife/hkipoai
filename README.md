# HK IPO AI MCP Server

Official remote Model Context Protocol (MCP) server for [HK IPO AI](https://www.hkipoai.com) — a free Hong Kong IPO research platform covering model scores, short-term verdicts, one-lot and multi-tier allotment forecasts, grey-market outcomes, and historical backtests.

- **Website**: https://www.hkipoai.com
- **Remote MCP Endpoint (Streamable HTTP)**: `https://www.hkipoai.com/mcp`
- **MCP Registry ID**: `com.hkipoai.www/hk-ipo-mcp`
- **Auth**: None required (free, read-only public data)

> **Disclaimer**: All scores, allotment forecasts, and historical comparisons are research references based on public information only. They are not investment advice, and official HKEX announcements are definitive.

---

## Available Tools

All tools are read-only (`readOnlyHint: true`, `idempotentHint: true`) and return structured JSON with links back to the corresponding pages on [hkipoai.com](https://www.hkipoai.com).

| Tool | Description |
| --- | --- |
| `list_hk_ipos` | List and filter Hong Kong IPOs by status (`subscribing`, `upcoming`, `listed`), short-term verdict (`关注度高`, `中性`, `需谨慎`), sector, stock code, or company name. |
| `get_hk_ipo_score` | Get the full multi-stage model score breakdown (0–100), short-term verdict, confidence, score band, and per-factor scores for a specific IPO. |
| `get_hk_ipo_allotment` | Get predicted one-lot win rate and multi-tier allotment forecasts (Pool A, A-tail, Pool B, B-head, top hammer) plus official HKEX allotment results when announced. |
| `get_hk_ipo_grey_market` | Get grey-market and first-day trading returns compared against model prediction layers for a single IPO or recent listings. |
| `get_hk_ipo_backtest_summary` | Get aggregate direction-model backtest metrics across `3m`, `6m`, `1y`, or `all` windows (hit rates, average/median returns, outcome buckets, per-layer breakdowns). |
| `get_hk_ipo_allotment_backtest` | Compare historical predicted allotment (one-lot and A-tail) against official HKEX allotment results and relative errors. |

---

## Quick Setup

Connect any MCP client that supports **Streamable HTTP** directly to `https://www.hkipoai.com/mcp`.

### Cursor / Windsurf / Generic MCP JSON Config

```json
{
  "mcpServers": {
    "hk-ipo-ai": {
      "type": "http",
      "url": "https://www.hkipoai.com/mcp"
    }
  }
}
```

### VS Code (`mcp.json`)

```json
{
  "servers": {
    "hk-ipo-ai": {
      "type": "http",
      "url": "https://www.hkipoai.com/mcp"
    }
  }
}
```

### Quick Test via `curl`

```bash
curl -X POST https://www.hkipoai.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Example Prompts

- *"List Hong Kong IPOs currently open for subscription and show their model scores and predicted one-lot win rates."*
- *"Get the full score breakdown and allotment forecast for stock code 03364."*
- *"Show the grey-market and first-day performance of recent Hong Kong IPOs and compare against the model's 1-year backtest."*

---

## 中文简介

[HK IPO AI](https://www.hkipoai.com) 的官方远程 MCP 服务，免费提供港股新股公开资料与量化参考查询：

- 新股列表筛选（招股中 / 即将上市 / 已上市、评分与短期评级如「关注度高 / 中性 / 需谨慎」、行业与关键词）
- 单只新股多阶段评分明细与各因子得分
- 一手中签率与甲组/甲尾/乙头/顶头槌配售情景预测（含官方公布配售结果对比）
- 暗盘及首日实际涨跌幅走势与方向模型历史回测统计

所有数据与预测均基于公开资料整理，仅作研究参考，不构成投资建议，请以港交所官方公告为准。

---

## Links

- Website: https://www.hkipoai.com
- Grey Market Tracker: https://www.hkipoai.com/grey-market
- Allotment Forecasts: https://www.hkipoai.com/allotment
- Historical Backtest: https://www.hkipoai.com/backtest
- Contact: support@hkipoai.com
