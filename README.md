<div align="center">

# Hi 👋, I'm Yang He (贺洋) · `@wang-builds`

**AI Workflow Automation · ERP & Document Reconciliation · Native macOS/iOS & Web Tooling**  
**AI 自动化工作流 · 业务系统与表格自动核账 · 轻量原生 macOS / iOS / Web 工具交付**

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-在线工程作品集-10b981?style=for-the-badge)](https://wang-builds.github.io/portfolio/)
[![Freelance](https://img.shields.io/badge/Custom_Build_%26_Remote-Available_(可接定制与远程)-0284c7?style=for-the-badge)](mailto:3152557994@qq.com)
[![DocAudit](https://img.shields.io/badge/Serverdex_%231-DocAudit_Sandbox_(在线查错)-2563eb?style=for-the-badge)](https://wang-builds.github.io/docaudit-agent/)
[![App Store](https://img.shields.io/badge/App_Store-4_Live_iOS_Apps_(Yang_He)-0f172a?style=for-the-badge&logo=apple)](https://apps.apple.com/app/id6837347918)

</div>

---

## 🎯 What I Solve / 我能帮你解决什么实际问题

> **Working Demo Same Day · Zero-Bloat Delivery · Immediate Availability (`UTC+8`)**  
> **当天可出可点击交互 Demo 先验方向 · 离职随时到岗（支持远程 / 驻场 / 项目定制）**

- **📄 Contract, Bid & Excel Reconciliation（标书合同排雷与多表自动核账）**  
  Stop losing money or bids over mismatched amounts, broken table totals, duplicate SKU orders, or margin inversions. Deterministic Python + SQL rules pre-screen 100% of arithmetic/structural errors before calling LLMs (`-70%` manual checking time, `-45%` token cost).  
  *专治标书合同金额大小写不符、表格加总算错、多平台导出订单重复发货与毛利倒挂；Python + SQL 硬规则前置兜底 + Dify/n8n 工作流自动标红告警。*
- **🔌 Production MCP Servers, Scrapers & APIs（企业级 MCP 智能体工具与数据管道）**  
  Zero-retention `.docx` / ERP / App Store intelligence MCP servers, Cloudflare Workers edge APIs, and automated data pipelines.  
  *承接公开商业数据采集、竞品价格监控、内部业务系统 API 串联与标准 MCP 工具封装。*
- **🍎 Native macOS / iOS & Web Mini-Tools（轻量原生桌面/iOS 应用与免安装网页工具）**  
  Pure Swift / SwiftUI native utilities (2.2 MB offline video editor, 4 live App Store apps across 174 regions) and WeChat/Alipay dual-merchant mini-programs.  
  *承接口播批量快剪工具、交互式着陆页/网页沙盒、三端小程序（微信/支付宝双商户闭环）与苹果应用开发上架。*

📬 **Direct Contact / 合作与求职直联**：  
- **Fast Reply (国内快速响应)**: [3152557994@qq.com](mailto:3152557994@qq.com)  
- **Global / Dev**: [a3152557994@gmail.com](mailto:a3152557994@gmail.com)  
- **Studio Org & Portfolio**: [**@wang-builds**](https://github.com/wang-builds) · [**wang-builds.github.io/portfolio**](https://wang-builds.github.io/portfolio/)

---

## 🚀 Flagship Open-Source & Live Sandboxes / 点开即测的代表作品

### 1. [DocAudit-Agent](https://github.com/wang-builds/docaudit-agent) — Deterministic `.docx` Contract Auditor & MCP Server
- **👉 [Try Zero-Upload Browser Sandbox (免安装拖入 Word 秒查错)](https://wang-builds.github.io/docaudit-agent/)** · Ranked **#1 / 2,442** in [Serverdex Legal & Gov](https://serverdex.io/server/io-github-a3152557994-ship-it-bid-docx-checker) · **86/100** Security A on `mcptry`
- **EN**: Parses raw OOXML paragraphs, cross-page tables, headers, and comments to catch 6 classes of hard financial/date errors (`1.84 ms` P95, `39/39 pytest`, `100%` recall on 48-doc suite) before sending pruned slices to LLMs (`-45%` tokens).
- **中文**：先拆解 Word 底层 XML 100% 拦下大小写金额不符、表格加总算错、旧项目编号串档与日期倒挂，再交大模型复核风险条款，省约 45% Token 成本。

### 2. [CrossFlow-Agent](https://github.com/wang-builds/crossflow-agent) — Cross-Border ERP SQL Reconciler & Alert Workflow
- **👉 [Open Interactive Reconciliation Dashboard (在线核账看板)](https://wang-builds.github.io/crossflow-agent/)**
- **EN**: Standard SQL reconciliation engine + Dify/n8n alert flows catching duplicate orders, unmapped SKUs, negative promo margins, dimensional-weight freight leaks, refund-still-shipped, and oversells (`12/12 pytest`).
- **中文**：针对多仓订单表、SKU 成本表与物流账单，秒级揪出重复导单、毛利倒挂、抛重运费虚高、退款仍出库等 6 类漏钱异常，配 Dify/n8n 飞书告警流。

### 3. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB Native macOS Offline Talk-Video Editor & CLI
- **Install**: `brew install --cask --no-quarantine wang-builds/tap/cutword` · **[Download Latest DMG (60+ Downloads)](https://github.com/wang-builds/cutword/releases/latest)**
- **EN**: Pure Swift 6 (`AVFoundation` + on-device speech recognition) — removes dead air, filler words (`um/uh`), and NG retakes 100% offline, exporting subtitled MP4, `.srt`, and `FCPXML`.
- **中文**：仅 **2.2 MB** 的 macOS 原生离线口播剪辑软件与 CLI，断网自动切掉静音气口、口癖与重录废句，「像删文字一样剪视频」。

### 4. Live Multi-Platform Ecosystem / 在架苹果应用与在线工具矩阵
- **Apple App Store (4 Live Apps · 174 Regions · Developer: `Yang He`)**:  
  [**PureScan · 配料照妖镜**](https://apps.apple.com/app/id6837347918) · [**CleanShield · 净盾**](https://apps.apple.com/app/id6836843272) · [**WaitCam · 等片相机**](https://apps.apple.com/app/id6837624010) · [**CupSnap · 贴一杯**](https://apps.apple.com/app/id6837625024)
- **Live Developer & Business Web Tools (零登录在线工具与商业 API)**:  
  [**Store Radar MCP**](https://a3152557994-ship-it.github.io/store-radar-mcp/) ([Repo](https://github.com/a3152557994-ship-it/store-radar-mcp)) · [**GEO Doctor (AI Search Visibility)**](https://a3152557994-ship-it.github.io/geo-doctor/) ([Repo](https://github.com/a3152557994-ship-it/geo-doctor)) · [**PredTax & RuleGuard**](https://a3152557994-ship-it.github.io/predguard-radar/) · [**Edge Table Cleaner**](https://a3152557994-ship-it.github.io/edge-table-cleaner/) · [**Apify Store (`radarlabs_dev` · 4 Live Actors)**](https://apify.com/radarlabs_dev)

---

<div align="center">
  <sub>Built & Maintained by <b>Yang He (贺洋)</b> · Verified across GitHub <a href="https://github.com/wang-builds">@wang-builds</a> & Apple App Store (Yang He)</sub>
</div>
