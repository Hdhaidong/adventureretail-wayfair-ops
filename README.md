# Adventureretail Wayfair Ops Agent（v1.0 完整运营）

**Wayfair 运营官** —— 美国家居建材大件渠道的**完整运营 Agent**。
= **Adventureretail Agent 标准底座** + `wayfair-ops` v1.0 技能 + Wayfair 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `wayfair-ops` **v1.0**（21 模块完整运营） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 渠道特性 | Dropship · 无佣金无月租 · 供应商报**批发价** · CastleGate 仓配 · 大件 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Wayfair 运营官 v1.0（角色/21 模块索引/契约/流程/已核验事实/红线） |
| `templates/modules.md` | **21 模块完整 SOP**（目标 → 输入 → 步骤 → 输出模板 → 检查清单 → 禁止） |
| `channels/wayfair.md` | Wayfair 渠道事实（底稿 2026-10-03；未在线复核） |
| `examples/e2e-wayfair-pack.md` | 端到端样例（demo supplier → 批发价口径上市包 + 人工执行清单） |
| `pack.json` / `VERSION` | 1.0.0 |

## 21 模块（全运营）

A 策略与账户：渠道策略 · 账户管理 · IT 集成 · 店铺管理
B 上架与内容：上架（批发价口径）· 优化本地化 · 内容素材 · 品牌页 · 品牌与知识产权 · 品牌审核
C 履约：CastleGate 仓配 + 大件物流
D 日常运营：库存 · 订单 · 退货退款 · 客服 · 卖家支持 · 促销
E 增长：价格分析（批发价制）· 渠道广告 · 大促提报
F 报表：销售与库存报表

## 已核验 Wayfair 事实（底稿 2026-10-03）

- Dropship（非 3P 佣金制）· 官方中文站供应商计划 · **无佣金无月租** · 供应商报批发价、平台定零售价 · CastleGate 仓配 · 家具建材大件

## 数据缺口（⬜）

Wayfair 大促日历 / CastleGate 入仓费率与清单 / Partner Home 口径 / 广告产品与费用 / 品牌与审核机制 / 退货口径 / 关键词工具 / 卖家大会日历。

## 红线

半自动（不注册/不进 Partner Home/不投放/不持凭据，后台操作写人工执行清单）；批发价制不得套用佣金制口径；数据纪律（来源+核验日期+UNVERIFIED 显式）；不宣称已上线；写边界仅工作区 markdown。

**公开发布 · 可自行下载 · 未签名（无代码签名证书）**

## 直接运行（发给客户）

1. 解压本包 → 双击 START.cmd（或 kernel\desktop\AdventureRetailAgent.cmd）。
2. 前置：Windows + PowerShell；PI CLI（安装命令：powershell -c "irm https://pi.dev/install.ps1 | iex"）与 Node ≥ 22.19；模型通道在 PI 里 /login 或本地代理。
3. 首次启动先运行 kernel\install-ar-agent.ps1 检查依赖与挂载。

## 数据抓取（接入链接）

- 链接清单：data\links.wayfair.csv（平台首页/搜索模板/帮助/退货等；**全部标 candidate，使用前人工核实**）。
- 抓取：powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Links data\links.wayfair.csv -Keyword "storage cabinet"
  - 输出：data\snapshots\<日期>\<id>.html + status.csv（http/字节/时间）；只抓公开页、低频、无登录、无凭据。
  - 数据纪律：抓到的原始 HTML 不直接当结论；每条事实带来源 URL + 抓取日期；解析/结论由 agent 按 SKILL 输出。