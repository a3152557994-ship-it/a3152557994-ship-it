# 贺洋 · Yang He

我做面向一线用户的软件工具，也在寻找**软件实施、客户培训和技术服务**岗位。可演示如何从一张订单表定位异常，再教操作员自己复核。

[联系我聊岗位](mailto:a3152557994@gmail.com?subject=%E8%BD%AF%E4%BB%B6%E5%AE%9E%E6%96%BD%E4%B8%8E%E5%AE%A2%E6%88%B7%E5%9F%B9%E8%AE%AD&body=%E5%85%AC%E5%8F%B8%E4%B8%8E%E5%B2%97%E4%BD%8D%E9%93%BE%E6%8E%A5%EF%BC%9A%0A%E5%B7%A5%E4%BD%9C%E5%9F%8E%E5%B8%82%E3%80%81%E5%87%BA%E5%B7%AE%E5%AE%89%E6%8E%92%EF%BC%9A%0A%E4%B8%BB%E8%A6%81%E5%AE%A2%E6%88%B7%E5%92%8C%E4%B8%8A%E7%BA%BF%E5%9C%BA%E6%99%AF%EF%BC%9A) · [订单核对试做](mailto:a3152557994@gmail.com?subject=CrossFlow%20%E5%AF%B9%E8%B4%A6%E8%AF%95%E5%81%9A&body=%E8%AE%A2%E5%8D%95%E6%9D%A5%E8%87%AA%E5%93%AA%E4%BA%9B%E7%B3%BB%E7%BB%9F%EF%BC%9F%0A%E5%93%AA%E4%BA%9B%E5%BC%82%E5%B8%B8%E6%9C%80%E8%B4%B9%E6%97%B6%E9%97%B4%EF%BC%9F%0A%E5%B8%8C%E6%9C%9B%E5%A6%82%E4%BD%95%E5%A4%8D%E6%A0%B8%E7%BB%93%E6%9E%9C%EF%BC%9F%0A%E5%8F%AF%E9%80%89%E9%A2%84%E7%AE%97%E8%8C%83%E5%9B%B4%E5%92%8C%E6%9C%9F%E6%9C%9B%E6%97%A5%E6%9C%9F%EF%BC%9A%0A%E8%AF%B7%E6%9A%82%E5%8B%BF%E5%8F%91%E9%80%81%E7%9C%9F%E5%AE%9E%E5%AE%A2%E6%88%B7%E8%B5%84%E6%96%99%E3%80%82) · [剪字试做](mailto:a3152557994@gmail.com?subject=CutWord%20%E8%AF%95%E5%81%9A&body=%E7%9B%AE%E5%89%8D%E6%9C%80%E8%B4%B9%E6%97%B6%E9%97%B4%E7%9A%84%E6%AD%A5%E9%AA%A4%EF%BC%9A%0A%E6%AF%8F%E5%91%A8%E6%95%B0%E9%87%8F%E3%80%81%E6%97%B6%E9%95%BF%E5%92%8C%E8%AF%AD%E8%A8%80%EF%BC%9A%0A%E4%BD%BF%E7%94%A8%E7%9A%84%E5%89%AA%E8%BE%91%E8%BD%AF%E4%BB%B6%E5%8F%8A%E4%BA%A4%E4%BB%98%E6%A0%BC%E5%BC%8F%EF%BC%9A%0A%E9%AA%8C%E6%94%B6%E6%97%B6%E5%BF%85%E9%A1%BB%E4%BF%9D%E7%95%99%E7%9A%84%E5%86%85%E5%AE%B9%EF%BC%9A%0A%E5%8F%AF%E9%80%89%E9%A2%84%E7%AE%97%E8%8C%83%E5%9B%B4%EF%BC%9A)

**技术支持案例 · 安装链接能打开，为什么找不到步骤？** [DataEase 已合并我的文档修复 #20385](https://github.com/dataease/dataease/pull/20385)

我点击安装说明里的链接，最终页面返回了 HTTP 200，显示的却是文档首页。我修正了简体和繁体中文说明里的三处链接，再逐一核对落地页标题，确认能直接打开 [1Panel 安装指南](https://docs.fit2cloud.com/dataease/installation/1panel_installation/) 和 [离线安装指南](https://docs.fit2cloud.com/dataease/installation/offline_INSTL_and_UPG/)。

## 软件实施演示 · 同一笔订单出现两次，要再发一件吗？

[打开 CrossFlow 演示](https://wang-builds.github.io/crossflow-agent/) → 选「致命」→ 点订单尾号 **009**。

同一个订单号可能对应多件商品。先核对商品、订单行、拆包记录和运单，再决定是否重复。用这组模拟数据做复测，移除已确认重复的一行后，订单仍有 **15 笔**，异常从 **8 项降到 7 项**。

[一页培训案例](https://github.com/a3152557994-ship-it/a3152557994-ship-it/blob/main/crossflow/training.pdf) · [复测用 CSV](https://github.com/a3152557994-ship-it/a3152557994-ship-it/blob/main/crossflow/recheck.csv) · [原始样本与 Python / SQL 实现](https://github.com/wang-builds/crossflow-agent)

**企业试做** · 从一个渠道的一种异常开始。先对齐字段与验收样本，再交付逐行差异、复核依据和操作员指南。用含两种商品、另有一条重复明细的订单，检查误报和漏算。首次联系请只描述流程，不附原始订单。

## 付费试做 · 让剪辑师少对一次字幕

[CutWord 剪字](https://github.com/wang-builds/cutword) 在 Mac 上做口播粗剪，按新时间轴输出字幕。一次内置合成样例从 **22.5 秒剪到 13.2 秒**，导出了 6 条字幕。真人素材需要另测。

适合有固定剪辑流程的团队。先说清每周处理量、必须保留的语句和下一步使用的软件，再商定一条样片的费用与验收标准。首封来信无需附客户素材。

**English** · Open to software implementation and customer training roles. For order reconciliation, [describe a mismatch](mailto:a3152557994@gmail.com?subject=CrossFlow%20%E5%AF%B9%E8%B4%A6%E8%AF%95%E5%81%9A&body=%E8%AE%A2%E5%8D%95%E6%9D%A5%E8%87%AA%E5%93%AA%E4%BA%9B%E7%B3%BB%E7%BB%9F%EF%BC%9F%0A%E5%93%AA%E4%BA%9B%E5%BC%82%E5%B8%B8%E6%9C%80%E8%B4%B9%E6%97%B6%E9%97%B4%EF%BC%9F%0A%E5%B8%8C%E6%9C%9B%E5%A6%82%E4%BD%95%E5%A4%8D%E6%A0%B8%E7%BB%93%E6%9E%9C%EF%BC%9F%0A%E5%8F%AF%E9%80%89%E9%A2%84%E7%AE%97%E8%8C%83%E5%9B%B4%E5%92%8C%E6%9C%9F%E6%9C%9B%E6%97%A5%E6%9C%9F%EF%BC%9A%0A%E8%AF%B7%E6%9A%82%E5%8B%BF%E5%8F%91%E9%80%81%E7%9C%9F%E5%AE%9E%E5%AE%A2%E6%88%B7%E8%B5%84%E6%96%99%E3%80%82). For a paid editing pilot, tell me which step takes the most time and which editor needs to open the result. [CutWord in English](https://github.com/wang-builds/cutword/blob/main/README.en.md) · [Discuss a paid pilot](mailto:a3152557994@gmail.com?subject=CutWord%20pilot&body=Current%20bottleneck%0AWeekly%20volume%2C%20duration%20and%20language%0AEditing%20tool%20and%20output%20format%0AWhat%20must%20be%20kept%0AOptional%20budget%20range)

## 其他作品与联系

[浏览作品集](https://wang-builds.github.io/portfolio/)

- [DocAudit 文档核查演示](https://wang-builds.github.io/docaudit-agent/) · [源码](https://github.com/wang-builds/docaudit-agent)
- **网页工具与 API**
  [**Store Radar MCP**](https://a3152557994-ship-it.github.io/store-radar-mcp/) ([Repo](https://github.com/a3152557994-ship-it/store-radar-mcp)) · [**GEO Doctor (AI Search Visibility)**](https://a3152557994-ship-it.github.io/geo-doctor/) ([Repo](https://github.com/a3152557994-ship-it/geo-doctor)) · [**PredTax & RuleGuard**](https://a3152557994-ship-it.github.io/predguard-radar/) · [**Edge Table Cleaner**](https://a3152557994-ship-it.github.io/edge-table-cleaner/) · [**Apify Store (`radarlabs_dev`)**](https://apify.com/radarlabs_dev)

[GitHub 组织](https://github.com/wang-builds) · [a3152557994@gmail.com](mailto:a3152557994@gmail.com) · [3152557994@qq.com](mailto:3152557994@qq.com)
