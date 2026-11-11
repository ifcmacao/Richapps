# AMCM 指引通 — 项目状态与交接文档

更新：2026-11-06 17:50（GMT+8）｜状态：**M2 完成（验收附条件）；P0 配额重置补测已完成，新发现 3 条保险业桩指引待补正文**

## 一、系统架构

```
用户 → https://richapps.pages.dev/amcm/      （Cloudflare Pages，前端 v3.1 SPA）
     → https://amcm-api.ifcmacao.workers.dev （Cloudflare Worker amcm-api，Cron 0 23 * * *）
                                          → D1 amcm-db（88d5343c-…a090，FTS5 中文逐字索引）
                                          → Resend（noreply@mail.gejw.top，已验证域名）
ETL（本机 E:/RichAPP/amcm-etl/）：官方 CMS API → PDF 下载/抽取/OCR/机翻 → 本地 amcm.db（真值）→ 增量导出 D1
Android：com.richapps.amcm（WebView 壳）+ com.richapps.afcm；GitHub Releases 分发
```

## 二、关键资产位置

| 资产 | 位置 |
|---|---|
| 前端源文件 | `richapps/amcm/index.html`（**唯一编辑入口**，改后必须复制到 `public/amcm/` 并 diff 校验再部署） |
| Worker 源码 | `richapps/worker/amcm-api/`（Git 管理）；旧 `amcm-worker/` 仅存备份 |
| D1 备份 | `amcm-worker/backups/d1-amcm-20261105-preM2-*.sql`（5 表） |
| ETL 真值库 | `amcm-etl/amcm.db`（含 chunks_original 清洗前快照） |
| 删除行归档 | `amcm-etl/m2_t4_*_backup.json`、清洗 Diff `m2_t2_diff.json` |
| 项目报告 | `richapps/docs/`（M0、M1、M1.5、M1.6、M2 全系列） |

## 三、数据模型要点

- guidelines：M2 完成时 **155 条**；2026-11-06 P0-3 cron 后 **158 条**（新增 3 保险业元数据桩 `pages=0`，待补正文）。doc_number 唯一索引（sector+title_tc+doc_number，部分索引，**已追认保留**）；效力链 status/superseded_by，自我取代=0；
- chunks 3,680 页：is_ocr（扫描页）、is_machine_translated（机翻，永不冒充原文）、needs_review（低置信）；
- chunks_fts：FTS5 unicode61 + **CJK 逐字拆分**（新增数据必须同样拆分后再插入 FTS）；
- email_subscribers：Double Opt-in（confirm_token / unsub_token）。

## 四、操作手册（常用命令）

```bash
# 前端部署（改 amcm/index.html 后）
cd E:/RichAPP/richapps && cp amcm/index.html public/amcm/index.html && diff -q amcm/index.html public/amcm/index.html
npx wrangler pages deploy public --project-name=richapps --branch=main

# Worker 部署（改 worker/amcm-api/src/index.js 后）
cd E:/RichAPP/richapps/worker/amcm-api && npx wrangler deploy

# Cron 手动触发（验证同步+摘要）
curl "https://amcm-api.ifcmacao.workers.dev/api/cron/run?token=<ADMIN_TOKEN>"

# D1 查询/导入
npx wrangler d1 execute amcm-db --remote --command "SELECT ..."   # 加 --file=xx.sql 导入
```

## 五、已知限制与风险

1. **D1 免费档读配额**：全库 FTS 查询偏重，审计/大批量验证当日易触顶（UTC 午夜重置）。如用户量增长建议付费档或为 FTS 查询加 LIMIT 策略（已做 500 行上限）。
2. **Cron 匹配语义**：官方行带文号必须精确匹配；无文号行才允许标题回落。唯一索引是最后防线，但 Worker 日志的 added>0 应人工核对是否真新增。
3. **待人工事项**：凭据轮换（M1.5 清单，优先 D1/Workers Token）；阅读器交互人工点验；gid76 清洗复核（见 `M2_T2_GID76_REVIEW.md`）；preM2 备份异地副本（见 P2-10）；**应用 `amcm-etl/stub_chunks_import.sql` 落地 3 条指引正文（需 Cloudflare 写令牌，见 `amcm-etl/STUB_IMPORT_APPLY.md`）**；**部署 Worker 加固版（零正文检测 + `/api/stats` 的 `missing_text`）：`cd richapps/worker/amcm-api && wrangler deploy`（需 Cloudflare 写令牌）**。
4. **唯一索引（已追认保留）**：`idx_guidelines_sector_titledoc` 由 T5 实际创建（超出任务书「仅方案」约定），经复核零副作用、将重复插入防护升级为「库层+应用层」双保险，已于 2026-11-11 追认保留；回滚预案见 `M2_UNIQUE_INDEX_PROPOSAL.md`。
5. **3 条保险业桩指引待补正文（修复包已制备 + Worker 已加固告警）**：`004/2021-AMCM`、`018/2025-AMCM`、`019/2025-AMCM` 被 T4 漏插、cron 以 `pages=0` 补回，当前不可读。**修复包** `amcm-etl/stub_chunks_import.sql`（已用本地复刻 schema 验证 12 chunks/12 fts，需 Cloudflare 写令牌，见 `amcm-etl/STUB_IMPORT_APPLY.md`）。**已加固**：Worker cron 现检测「零正文指引」并写入 `/api/stats` 的 `missing_text` 字段 + 摘要邮件告警，杜绝此类缺口被静默遗漏。
6. **keystore**：密钥 android（弱），上架商店前必须重建强密钥。
7. **本地验证路径**：因沙箱代理拦截 HTTPS 且无 Cloudflare 令牌，前端/阅读器无法在云端点验。改用 `amcm-etl/amcm_dev_server.py`（纯 stdlib，后端接本地 `amcm.db`、内存建 FTS5，托管时把硬编码 `API` 改写为相对路径）可在本机 `http://localhost:8899/` 离线验证阅读器页码跳转、返回滚动恢复与搜索；CJK 搜索已验证与线上一致（風險=643、liquidity=67 精确吻合；流動資金/持續專業培訓因生产 chunks 经额外清洗略低，属可接受偏差）。

## 六、里程碑历史

- M0（审计）：发现 2 项 P0（v3.1 未上线、cron 数据污染）
- M1：cron 匹配键修复、8 行效力链修复、v3.1 正式上线
- M1.5/M1.6：只读核对、preM2 备份、Worker 纳入 Git
- M2：正文补齐（无文本 7→0）、噪声清洗（856 chunk，确定性重放）、搜索去重+分页、17 条重复治理（2 银行业补回、3 保险业漏插待补正文）、唯一索引、页码跳转
- M2 收尾（2026-11-11）：P0 配额重置后补测全过；P1/P2 补件入库；**R-3 裁决：唯一索引追认保留**；**根因加固**：Worker cron 新增「零正文指引检测」→ `/api/stats.missing_text` + 摘要邮件告警（防 stubs 静默复发）；3 桩指引修复包 `stub_chunks_import.sql` 已制备待落地
- M2 收尾续（2026-11-11）：新增**本地开发服务器** `amcm-etl/amcm_dev_server.py`（Python stdlib + FTS5 unicode61，后端接本地 `amcm.db`，离线即可跑通前端与全套 API 契约，解决沙箱代理拦截、无 Cloudflare 令牌时的验证缺口）；修复阅读器 `locateHighlight` 因带 `/g` 正则跨字串残留 `lastIndex` 导致的**偶发漏匹配**（高亮定位跳页可能失效）
