# Risk Monitor 风控数据查看

上传 RT_RISK 导出的 Excel 数据表格，解析并展示风控、收益、现金流数据。展示内容与形式参考 RT_RISK 中每个生产商的页面。

## 功能

- **Excel 上传**：支持拖拽或点击上传，格式为 RT_RISK 中「下载 Excel」导出的 `.xlsx` 文件
- **三个 Tab**：风控、收益、现金流，对应 Excel 中的三个 Sheet
- **风控**：核心指标、DPD 逾期账龄分布、Vintage 账龄分析、回收报表（如有）
- **收益**：收益概览、月度放款 vs 回收、月度净收益、月度明细
- **现金流**：12 个月预期回收、月度预期回收、月度明细

## 使用方式

1. **直接打开**：双击 `dashboard.html` 在浏览器中打开
2. **本地服务器**：`cd Risk-monitor && python3 -m http.server 8080`，访问 http://localhost:8080/dashboard.html

## 数据来源

Excel 文件需为 RT_RISK 中「下载 Excel」导出的格式，包含三个 Sheet：

- **风控**：stat_date、cumulative_disbursement、current_balance、dpd_distribution、vintage_data 等
- **收益**：month、disbursement、outstanding_balance、collection、interest_income、fee_income、net_revenue 等
- **现金流**：month、principal、interest、expected_inflow、loan_count 等

## 对外发布

### Vercel（推荐）

```bash
npm i -g vercel
cd Risk-monitor
vercel
```

### ngrok（临时链接）

```bash
cd Risk-monitor && python3 -m http.server 8080
# 另一终端
ngrok http 8080
```
